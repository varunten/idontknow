# 0.03 — Hexadecimal

## The Problem This File Solves

You can read binary. You can read decimal. So why do error messages, debuggers, and memory addresses constantly show numbers like `0x7ffe1234abcd`? Why not just decimal, which everyone already understands?

This file explains why programmers write byte values and addresses in **hexadecimal** (base 16), how to convert between hex, binary, and decimal in your head, and how to read raw memory dumps once you can.

By the end, you must be able to convert `0xB4` to binary and decimal without paper, and write `181` and `10110101` as hex without thinking about it.

---

## Why Hex Exists

A 32-bit address in decimal is unwieldy:

```
2,147,483,647    ← this is INT_MAX. How many bytes? 4? 5? It's hard to tell at a glance.
```

In binary it is exact but enormous:

```
01111111 11111111 11111111 11111111    ← exactly 32 bits, but who can read this?
```

In hexadecimal it is compact and aligned to bytes:

```
0x7FFFFFFF    ← 8 hex digits = 4 bytes. Each byte is 2 hex digits. Trivial to count.
```

Hex exists because **one hex digit encodes exactly four bits**, and four bits is half a byte. Two hex digits is exactly one byte. Eight hex digits is exactly 32 bits. Sixteen hex digits is exactly 64 bits. The byte boundaries are always visible — you can point to them.

This single property — hex digits align with bit groups of 4 — is the only reason hex is used. It is a notation chosen to make binary easier to read. It is not a separate number system in any meaningful sense; it is binary in a compressed form.

---

## The Hex Digits

Hex is base 16. It has 16 digits. The decimal digits 0–9 cover the first 10; the next 6 are written as letters `A` through `F` (or lowercase `a–f`). Lower and upper case are interchangeable in nearly every context; this series uses uppercase for legibility, but you will see both in real code.

| Hex digit | Decimal | Binary |
|-----------|---------|--------|
| `0`       | 0       | `0000` |
| `1`       | 1       | `0001` |
| `2`       | 2       | `0010` |
| `3`       | 3       | `0011` |
| `4`       | 4       | `0100` |
| `5`       | 5       | `0101` |
| `6`       | 6       | `0110` |
| `7`       | 7       | `0111` |
| `8`       | 8       | `1000` |
| `9`       | 9       | `1001` |
| `A`       | 10      | `1010` |
| `B`       | 11      | `1011` |
| `C`       | 12      | `1100` |
| `D`       | 13      | `1101` |
| `E`       | 14      | `1110` |
| `F`       | 15      | `1111` |

**Memorize this table.** You will use it constantly. If you do not, every hex literal you encounter will require a lookup, and you will avoid reading hex dumps because it is too slow. Spend a few minutes on it now.

Notice that the binary column on the right counts up from `0000` to `1111` — exactly the 16 values 4 bits can hold, in order. This is the structure of hex: a hex digit is just a label for a 4-bit pattern.

---

## The `0x` Prefix

C, C++, Python, Rust, and most other languages use the prefix `0x` (zero followed by lowercase `x`) to mark a hexadecimal literal. Without the prefix, the number is interpreted as decimal.

```c
int a = 16;       // decimal sixteen
int b = 0x16;     // hex one-six = 22 decimal
int c = 0x10;     // hex one-zero = 16 decimal
```

The `0x` is not part of the number's value — it is a notation tag that tells the parser "interpret these digits as base 16." Some assembly languages use a trailing `h` (`16h`) or a leading `$` (`$16`). The `0x` convention dominates in modern systems programming.

In this series, `0x42` always means hex 42 (decimal 66), and `42` always means decimal 42 (hex 0x2A).

---

## Hex ↔ Binary: Direct Translation

This is the core conversion. It is mechanical and requires only the digit table above.

### Hex to Binary

Replace each hex digit with its 4-bit binary equivalent. That's the whole algorithm.

```
0xB4
= B    4
= 1011 0100
= 10110100
```

```
0x7F
= 7    F
= 0111 1111
= 01111111
```

```
0x40490FDB    (this is π as a 32-bit float — Stage 2)
= 4    0    4    9    0    F    D    B
= 0100 0000 0100 1001 0000 1111 1101 1011
```

There is no arithmetic involved. You are just substituting symbols.

### Binary to Hex

Reverse: group the bits into chunks of 4, starting from the *right*, and translate each group.

```
10110100
→ 1011 | 0100
→ B    | 4
= 0xB4
```

If the leftmost group has fewer than 4 bits, pad it with zeros:

```
1110101
→ 0111 | 0101         (padded left to 8 bits)
→ 7    | 5
= 0x75
```

Always group from the right. Grouping from the left in `1011010` gives `1011 | 010`, and the `010` group would mistakenly be read as the *high* nibble — wrong. The lowest 4 bits are always the rightmost hex digit.

---

## Hex ↔ Decimal: Two Methods

Hex-to-decimal is positional notation in base 16. The place values are powers of 16.

```
Position:    3      2     1    0
Place:      16³   16²   16¹  16⁰
            4096  256   16   1
```

To convert `0xB4` to decimal:

```
0xB4 = B × 16¹ + 4 × 16⁰
     = 11 × 16 + 4 × 1
     = 176 + 4
     = 180
```

To convert `0x7F`:

```
0x7F = 7 × 16 + 15 × 1
     = 112 + 15
     = 127
```

### Method 1: Direct, via Powers of 16

Use the place-value formula above. Practical for 1–3 hex digit numbers; gets unwieldy for longer ones because the place values grow fast.

### Method 2: Via Binary (Recommended)

Convert hex → binary (mechanical), then binary → decimal (which you learned in `01-bits-and-binary.md`).

```
0xB4
→ binary: 10110100
→ decimal: 128 + 32 + 16 + 4 = 180
```

This is the method you will use in practice. Hex-to-binary is symbol substitution; binary-to-decimal is summing powers of 2. Both are mechanical and fast.

---

## Reading Bytes in a Memory Dump

A typical hex dump (output of the Unix `hexdump -C` or the `xxd` tool) looks like:

```
00000000  68 65 6C 6C 6F 20 77 6F  72 6C 64 0A 00 00 00 00  |hello world.....|
00000010  2A 00 00 00 7B 00 00 00  ...                       |*...{...|
```

Three columns:

1. **Offset** (the address, in hex). The first row starts at byte 0; the second row at byte 16 (= `0x10`). Each row covers 16 bytes.
2. **16 byte values**, each as 2 hex digits. They are usually grouped 8-and-8 with a wider separator in the middle for readability.
3. **Printable ASCII view** of those same bytes between `|` characters. A byte whose value is a printable character is shown; anything else is shown as `.`.

You can decode the first row:

- Bytes 0 through 4: `68 65 6C 6C 6F` = the ASCII codes for `h`, `e`, `l`, `l`, `o`.
- Byte 5: `0x20` = ASCII for space.
- Bytes 6 through 10: `77 6F 72 6C 64` = `w`, `o`, `r`, `l`, `d`.
- Byte 11: `0x0A` = ASCII for newline (`\n`). Non-printable, shown as `.` in the right column.
- Bytes 12 through 15: `00 00 00 00` = zero bytes (padding or uninitialized).

You will be doing this a lot in projects (the Hex Viewer in particular). Get used to scanning the right column for printable strings, and the left columns when you need to identify exact byte values.

---

## Why Two Hex Digits Equal One Byte

This is the property that makes hex worth the trouble. A byte is 8 bits. A hex digit is 4 bits. So one byte is exactly two hex digits. Always.

```
8 bits = 2 nibbles = 2 hex digits
```

A 32-bit integer is 4 bytes = 8 hex digits. A 64-bit pointer is 8 bytes = 16 hex digits. You can look at a hex value and immediately know its byte count by counting hex digits and dividing by 2.

Compare to decimal. The number `100` is 3 decimal digits and 1 byte. The number `1000` is 4 decimal digits and... 2 bytes? But `100000` is 6 decimal digits and still 3 bytes. There is no clean correspondence. Decimal hides the byte boundaries.

> **[WHAT BEGINNERS ASSUME]**
>
> "Hex is just a weird way to write numbers; the program could use decimal everywhere with no real cost."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Hex isn't notation chosen for show. Memory is binary; programmers need to read binary frequently; binary is unreadable for humans in large blocks; hex is the only notation that makes binary readable while preserving byte boundaries. Decimal destroys byte structure — you cannot look at a decimal number and immediately tell what its high byte is. With hex, the high byte of `0xDEADBEEF` is `0xDE`; you can read it off without computing anything.

---

## A Note on Capitalization

Most tools accept both `0xb4` and `0xB4`. Lowercase hex is more common in C source code (`0xff`, `0xdeadbeef`). Uppercase hex is more common in documentation, debugger output, and processor manuals. This series uses uppercase for readability inside prose and lowercase in code listings, matching common convention. You should be able to read both without thinking.

---

## Worked Examples

**Convert `0xCAFEBABE` to binary:**

```
C    A    F    E    B    A    B    E
1100 1010 1111 1110 1011 1010 1011 1110
= 11001010111111101011101010111110
```

This is a 32-bit value. It is the magic number at the start of Java class files. Recognizing it as such requires reading hex without the intermediate decimal step.

**How many bytes is `0x123456789ABCDEF0`?**

Sixteen hex digits ÷ 2 hex digits per byte = 8 bytes. This is a 64-bit value — a typical pointer width.

**Decode the byte sequence `48 65 6C 6C 6F`:**

Convert each to decimal: 72, 101, 108, 108, 111. Look up in an ASCII table (or recall): `H`, `e`, `l`, `l`, `o`. The bytes spell "Hello."

---

## Exercises

**Exercise 0.3.1** — Without using a calculator, convert each:

```
Hex      → binary   → decimal
0x00     ?          ?
0x01     ?          ?
0x0A     ?          ?
0x10     ?          ?
0x2A     ?          ?
0x7F     ?          ?
0x80     ?          ?
0xAB     ?          ?
0xFF     ?          ?
0x100    ?          ?
```

**Exercise 0.3.2** — Convert each decimal value to 2-hex-digit (1-byte) form. Mark any that does not fit in 1 byte:

```
0
15
16
42
100
127
128
200
255
256
```

**Exercise 0.3.3** — A 32-bit register holds the value `0xDEADBEEF`. Write out its 32-bit binary representation in groups of 4 (i.e., aligned with the hex digits). Identify the highest and lowest byte values (the most significant and least significant byte) in both hex and decimal.

**Exercise 0.3.4** — Here is a hex dump of the first 16 bytes of a file:

```
00000000  7F 45 4C 46 02 01 01 00  00 00 00 00 00 00 00 00
```

The first 4 bytes are the magic number of a particular file format. Decode bytes 1, 2, and 3 as ASCII characters — what do they spell? (This identifies the file format.)

**Exercise 0.3.5** — Compute `0x1000 + 0x0048` in hex by hand (no conversion to decimal). Then verify by converting both operands to decimal, adding, and converting back. The point of this exercise is to learn that hex addition works the same way decimal does, with carries at 16 instead of 10.

---

Next: `04-how-cpus-read-memory.md` — registers, the memory bus, the load/store cycle, and why cache exists (in one paragraph, just so the term doesn't surprise you later).
