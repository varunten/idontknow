# 1.00 — Unsigned Integers

## The Problem This File Solves

You can read bits. You can read bytes. You know addresses. Now: what is an *integer*, stored in memory, exactly? This file defines the simplest case — an **unsigned integer**, which is a direct binary encoding of a non-negative number — and establishes the byte-level layout of `uint8_t`, `uint16_t`, `uint32_t`, and `uint64_t`. Signed integers come in the following files; their existence is the entire reason this series spends ten files on integer representation.

---

## Unsigned Integers Are Direct Binary

An unsigned integer is the most direct interpretation of bits possible: take the bit pattern, treat it as a base-2 number, and that is the value. No tricks, no special bits.

Formally, the value of an N-bit unsigned integer with bits `b_{N-1}, b_{N-2}, ..., b_1, b_0` is:

```
value = b_{N-1} × 2^{N-1}  +  b_{N-2} × 2^{N-2}  +  ...  +  b_1 × 2  +  b_0 × 1
```

This is just positional notation in base 2 (from `0.01`). The high-order bit (also called the most significant bit, MSB) is on the left, with the largest place value; the low-order bit (LSB) is on the right.

The range is `0` to `2^N − 1`. Every bit pattern represents a distinct non-negative value; there are exactly `2^N` patterns and exactly `2^N` representable values.

| Type       | Bits | Bytes | Range                              |
|------------|------|-------|------------------------------------|
| `uint8_t`  | 8    | 1     | 0 to 255                           |
| `uint16_t` | 16   | 2     | 0 to 65,535                        |
| `uint32_t` | 32   | 4     | 0 to 4,294,967,295                 |
| `uint64_t` | 64   | 8     | 0 to 18,446,744,073,709,551,615    |

These types are defined in `<stdint.h>` and are guaranteed by C to be exactly the width their name says. Without `<stdint.h>`, C's plain types (`unsigned int`, `unsigned long`) have implementation-defined widths — `int` is at least 16 bits but commonly 32; `long` is at least 32 bits but commonly 32 on Windows and 64 on Linux. **Use the fixed-width types** when you care about layout.

> **[IMPLEMENTATION DEFINED]**
>
> The size of `int`, `long`, `short`, etc., is not specified by the C standard beyond minimum widths. The standard guarantees `sizeof(char) == 1`, `sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)`, and a few range minimums. Actual sizes depend on the compiler and the target ABI. The `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t` types from `<stdint.h>` are the only portable way to write code that depends on a specific bit width.

---

## Byte Layout of Unsigned Integers

### `uint8_t`: One Byte

```
Bit:   7   6   5   4   3   2   1   0
       ?   ?   ?   ?   ?   ?   ?   ?
```

The entire integer is exactly one byte. The MSB is bit 7, with place value 128. The LSB is bit 0, with place value 1.

Example: the value `200` in a `uint8_t`:

```
200 = 128 + 64 + 8 = 2^7 + 2^6 + 2^3

Bit:   7   6   5   4   3   2   1   0
       1   1   0   0   1   0   0   0   = 0xC8 = 200
```

```
Address    Byte (hex)   Byte (decimal)
0x1000     0xC8         200
```

Single-byte integers have no byte ordering question. The byte is the integer.

### `uint16_t`: Two Bytes

A `uint16_t` occupies two consecutive bytes in memory. The 16 bits are split into a **high byte** (bits 15–8, with place values 32768 down to 256) and a **low byte** (bits 7–0, with place values 128 down to 1).

```
Bit:  15  14  13  12  11  10   9   8     7   6   5   4   3   2   1   0
      ──── high byte ────────────       ──── low byte ─────────────
```

Example: the value `1000` in a `uint16_t`:

```
1000 = 512 + 256 + 128 + 64 + 32 + 8
     = 2^9 + 2^8 + 2^7 + 2^6 + 2^5 + 2^3
     = 0x03E8

high byte = 0x03 = 0000 0011
low byte  = 0xE8 = 1110 1000
```

The bytes can be stored in either order in memory:

**Little-endian** (x86-64, most modern desktops):

```
Address    Byte (hex)   Notes
0x1000     0xE8         low byte first (lowest address)
0x1001     0x03         high byte next
```

**Big-endian** (network protocols, some embedded, older PowerPC):

```
Address    Byte (hex)   Notes
0x1000     0x03         high byte first (lowest address)
0x1001     0xE8         low byte next
```

Same 16-bit value, two different byte orderings. The choice is **architecture-specific** and matters whenever bytes are exchanged between systems (network, file format, hardware register). We will return to endianness in detail below.

### `uint32_t`: Four Bytes

Same pattern. The 32 bits split into four bytes: byte 0 (LSB, bits 7–0), byte 1 (bits 15–8), byte 2 (bits 23–16), byte 3 (MSB, bits 31–24).

Example: the value `0x12345678` in a `uint32_t`:

```
Byte 3 (MSB): 0x12  (bits 31..24)
Byte 2:       0x34  (bits 23..16)
Byte 1:       0x56  (bits 15..8)
Byte 0 (LSB): 0x78  (bits 7..0)
```

**Little-endian layout** (LSB at lowest address):

```
Address    Byte (hex)
0x1000     0x78         ← LSB
0x1001     0x56
0x1002     0x34
0x1003     0x12         ← MSB
```

**Big-endian layout** (MSB at lowest address):

```
Address    Byte (hex)
0x1000     0x12         ← MSB
0x1001     0x34
0x1002     0x56
0x1003     0x78         ← LSB
```

### `uint64_t`: Eight Bytes

Same pattern, eight bytes. We will not draw it out — by now you can extrapolate. The MSB is in byte 7, the LSB in byte 0. The endianness rule applies the same way.

---

## Endianness

**Endianness** is the order in which the bytes of a multi-byte integer are stored in memory. There are two conventions:

- **Little-endian**: the least significant byte goes at the lowest address. The bytes are stored "small end first" (the small-place-value end). This is the convention on x86, x86-64, and most ARM systems running in little-endian mode (which is the common configuration).
- **Big-endian**: the most significant byte goes at the lowest address. "Big end first." This is the convention for network byte order (IP, TCP, UDP all use big-endian for multi-byte fields), and for some older or specialized architectures.

The name comes from a Jonathan Swift reference (the Lilliputians' war over which end of an egg to crack), originally applied to byte ordering by Danny Cohen in a 1980 paper. The choice of one over the other is largely historical accident; neither is technically superior.

The byte ordering is **invisible** as long as you stay within one machine and access integers as integers. The compiler emits load and store instructions that handle the byte order correctly. You only notice endianness when:

1. You read or write raw bytes (`fread`, `memcpy` with a byte buffer).
2. You communicate over a network.
3. You debug by looking at a memory dump or hex dump of a file.
4. You alias an integer pointer over a byte buffer.

> **[WHAT BEGINNERS ASSUME]**
>
> "Bytes are stored in the order I wrote them — MSB first, because that's how I read numbers."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> On x86-64 (and most personal computers), bytes are stored MSB-last: the value `0x12345678` is stored as the byte sequence `78 56 34 12` in memory order. If you dump those bytes to a file and read them as bytes on a big-endian machine, you would re-interpret them as the integer `0x78563412` — a completely different number. Endianness is not a quirk; it is a serialization choice that has consequences any time bytes cross a system boundary.

### Detecting Endianness in Code

The following snippet (which you should not write in production code — use the platform macros) reveals the endianness of the running system:

```c
#include <stdint.h>
#include <stdio.h>

int main(void) {
    uint32_t value = 0x01020304;
    unsigned char *bytes = (unsigned char *)&value;
    printf("Byte 0: 0x%02X\n", bytes[0]);  // 0x04 on little-endian, 0x01 on big-endian
    printf("Byte 1: 0x%02X\n", bytes[1]);
    printf("Byte 2: 0x%02X\n", bytes[2]);
    printf("Byte 3: 0x%02X\n", bytes[3]);
    return 0;
}
```

The cast to `unsigned char *` views the integer as a byte array. Reading `bytes[0]` on x86-64 yields `0x04` (the LSB), confirming little-endian. On a big-endian machine, it would yield `0x01`.

In real code, prefer the standard byte-order conversion functions (`htons`, `htonl`, `ntohs`, `ntohl` from `<arpa/inet.h>`) when serializing for network use, and `__builtin_bswap16/32/64` (GCC/Clang) or `_byteswap_ushort/_byteswap_ulong/_byteswap_uint64` (MSVC) when you need to flip byte order explicitly.

---

## Worked Example: Reading a `uint32_t` from a Byte Buffer

You receive 4 bytes from somewhere — a file, a socket — and you know they encode a little-endian `uint32_t`:

```
buffer[0] = 0x78
buffer[1] = 0x56
buffer[2] = 0x34
buffer[3] = 0x12
```

Reconstruct the integer:

```c
uint32_t value = (uint32_t)buffer[0]
               | ((uint32_t)buffer[1] << 8)
               | ((uint32_t)buffer[2] << 16)
               | ((uint32_t)buffer[3] << 24);
// value == 0x12345678
```

Each byte is shifted into its correct bit position and OR'd together. The cast to `uint32_t` *before* the shift is required: shifting an `unsigned char` value by 24 would be a shift on `int` (after promotion), and on a 16-bit `int` platform that would be undefined behavior. On 32-bit-int platforms it works, but the cast is the portable form.

This pattern — byte-by-byte reconstruction — is the portable way to read multi-byte integers from a byte buffer regardless of host endianness. It is more code than `*(uint32_t *)buffer`, but it has no alignment requirements and no endianness assumptions. Use it whenever portability matters.

---

## Exercises

**Exercise 1.0.1** — For each value below, write the byte layout for both a little-endian and a big-endian `uint16_t` stored at address `0x2000`:

```
0x00FF
0xFF00
0x1234
0xABCD
```

**Exercise 1.0.2** — A 32-bit unsigned integer at address `0x4000` on a little-endian machine has these bytes:

```
0x4000: 0x2A
0x4001: 0x00
0x4002: 0x00
0x4003: 0x00
```

What is the integer's value, in decimal and in hex?

**Exercise 1.0.3** — Same bytes as 1.0.2, but the machine is now big-endian. What is the integer's value?

**Exercise 1.0.4** — Write a function `uint16_t read_u16_le(const unsigned char *buf)` that reads two bytes from `buf` as a little-endian `uint16_t`. Then write `read_u16_be` for big-endian. Test both with the bytes `0x01 0x02`: the little-endian function returns `0x0201`, the big-endian function returns `0x0102`.

**Exercise 1.0.5** — The largest `uint32_t` is `4,294,967,295`. Confirm by computing `2^32 - 1` in hex (it should be `0xFFFFFFFF`). Why is the largest value `2^32 - 1` and not `2^32`?

---

Next: `01-the-problem-with-negative-numbers.md` — why representing negative numbers in binary is harder than it first appears, and what requirements any candidate scheme must satisfy.
