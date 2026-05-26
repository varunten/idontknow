# 1.09 — Bitwise Operations

## The Problem This File Solves

Integers are just bit patterns. Sometimes you need to inspect, set, clear, or toggle individual bits — for flag fields, hardware registers, encoded data, or bit-packed structures. This file covers the six operators that work at the bit level: AND, OR, XOR, NOT, left shift, right shift. Each is defined by its per-bit truth table, then shown in use through canonical patterns.

---

## The Six Operators

| Operator | Symbol | Operates on | Result                              |
|----------|--------|-------------|-------------------------------------|
| AND      | `&`    | Two ints    | bit is 1 iff *both* input bits are 1 |
| OR       | `\|`    | Two ints    | bit is 1 iff *either* input bit is 1 |
| XOR      | `^`    | Two ints    | bit is 1 iff input bits *differ*    |
| NOT      | `~`    | One int     | every bit flipped                   |
| Left shift  | `<<` | int and count | bits move toward MSB, low bits filled with 0 |
| Right shift | `>>` | int and count | bits move toward LSB, behavior on signed depends |

The first four are **bitwise logical operators**. They take two operands of the same integer type (or one, for NOT) and apply a logical operation to each pair of bits at the same position. The two **shift operators** move bits within the integer.

Do not confuse with the **boolean operators** `&&`, `||`, `!` — those operate on the truth value of an operand as a whole and return `0` or `1`. The bitwise operators operate on every bit independently.

---

## AND (`&`): Bit is 1 Iff Both Are 1

Truth table per bit:

```
a  b  a&b
0  0  0
0  1  0
1  0  0
1  1  1
```

Example:

```
   1010 1100   (0xAC = 172)
 & 1111 0000   (0xF0 = 240)
   ─────────
   1010 0000   (0xA0 = 160)
```

Bit-by-bit, the result has a 1 only where both inputs have a 1.

**Canonical use: isolate (mask) specific bits.** To extract the high nibble of a byte, AND with `0xF0`:

```c
uint8_t byte = 0xAC;
uint8_t high_nibble = byte & 0xF0;     // 0xA0
uint8_t low_nibble  = byte & 0x0F;     // 0x0C
```

To test whether a specific bit is set:

```c
uint8_t flags = 0x05;     // 0000 0101
if (flags & 0x04) {       // 0000 0100  — test bit 2
    // bit 2 is set
}
```

The expression `flags & 0x04` is non-zero (specifically, `0x04`) iff bit 2 of `flags` is set. C treats any non-zero integer as true in a boolean context, so the test works as written.

---

## OR (`|`): Bit is 1 Iff Either Is 1

Truth table:

```
a  b  a|b
0  0  0
0  1  1
1  0  1
1  1  1
```

Example:

```
   1010 1100   (0xAC)
 | 0000 1111   (0x0F)
   ─────────
   1010 1111   (0xAF)
```

**Canonical use: set specific bits.** To set bit 2 of a value, OR with `1 << 2`:

```c
uint8_t flags = 0x01;
flags = flags | 0x04;     // flags is now 0x05
flags |= 0x10;            // shorter form; flags is now 0x15
```

Bits that were already set remain set; bits in the mask become set. Other bits are unchanged.

---

## XOR (`^`): Bit is 1 Iff Bits Differ

Truth table:

```
a  b  a^b
0  0  0
0  1  1
1  0  1
1  1  0
```

Example:

```
   1010 1100   (0xAC)
 ^ 0000 1111   (0x0F)
   ─────────
   1010 0011   (0xA3)
```

**Canonical use: toggle specific bits.**

```c
uint8_t flags = 0x05;     // 0000 0101
flags ^= 0x04;            // toggle bit 2; flags is now 0x01
flags ^= 0x04;            // toggle again; flags is back to 0x05
```

**Property: XOR is its own inverse.** `(a ^ b) ^ b == a`. This is the basis for many algorithms — simple encryption schemes, hash function mixing, swap-without-temporary tricks (though the swap trick is a curiosity, not a recommendation).

---

## NOT (`~`): Flip Every Bit

Unary. Inverts every bit.

```
   1010 1100   (0xAC)
~
   0101 0011   (0x53)
```

For signed integer types, `~x` is exactly the ones' complement of `x` (Stage 1.03). Combined with the identity `-x == ~x + 1` for two's complement, you have one reason the operator is named "complement": `~x` is the ones' complement, and two's complement adds 1 to it.

**Canonical use: clear specific bits.** To clear bit 2 of a value, AND with the inverse of the bit mask:

```c
uint8_t flags = 0x05;     // 0000 0101
flags = flags & ~0x04;    // 0x05 & ~0x04 = 0x05 & 0xFB = 0x01
flags &= ~0x10;           // shorter form
```

The `~0x04` is `1111 1011` — every bit *except* bit 2 is set. AND with this mask preserves every bit except bit 2, which is forced to 0.

---

## Left Shift (`<<`): Bits Move Toward MSB

`x << n` shifts every bit `n` positions to the left. The low `n` bits are filled with 0. The top `n` bits "fall off the end" and are discarded.

```
0010 1100         <- original value
<< 2:
1011 0000         <- result (top two bits shifted off, bottom two filled with 0)
```

Numerically: left-shifting by `n` multiplies the value by `2^n`. `5 << 3` is `40`. This is fast (one instruction) and is how compilers implement multiplication by powers of 2.

For unsigned types, `x << n` is fully defined: the result is `(x * 2^n) mod 2^N`.

For signed types, the rules are subtler:
- `x << n` where `x >= 0` is defined as long as `x * 2^n` fits in the signed type.
- `x << n` where `x >= 0` and `x * 2^n` does not fit: **undefined behavior** in C (was implementation-defined before C99).
- `x << n` where `x < 0`: **undefined behavior** in C since C++14 / C17.

Bottom line: don't left-shift signed values unless you know they are non-negative and the result fits. Use unsigned types for shift operations whenever possible.

> **[UNDEFINED BEHAVIOR]**
>
> Left-shifting a negative signed value, or a non-negative signed value where the result overflows, is undefined. Compilers may not warn. Use unsigned types or guard with explicit checks.

---

## Right Shift (`>>`): Bits Move Toward LSB

`x >> n` shifts every bit `n` positions to the right. The low `n` bits "fall off the end." The high `n` bits are filled — but with what?

For **unsigned** types, the high bits are filled with 0. This is a **logical shift**:

```
1010 1100         <- original unsigned value
>> 2:
0010 1011         <- result, high bits zero-filled
```

Numerically: `x >> n` for unsigned is `floor(x / 2^n)`. Right-shifting by `n` divides (rounded toward zero) by `2^n`.

For **signed** types, the high bits are filled with the **sign bit**. This is an **arithmetic shift**:

```
1010 1100         <- original signed value (-84 in int8_t two's complement)
>> 2:
1110 1011         <- result, high bits filled with sign bit (1)
                  Value: -21. (Equal to floor(-84 / 4) = -21.)
```

For negative signed values, arithmetic right shift preserves the sign — `-84 >> 2 == -21`, not some positive number. This is what you usually want when treating the value as a number.

But the C standard does not require arithmetic right shift for signed types. It says:

> The result of `E1 >> E2`, where `E1` has a signed type and a negative value, is implementation-defined.

> **[IMPLEMENTATION DEFINED]**
>
> Right shift of a negative signed integer. On nearly every modern compiler (GCC, Clang, MSVC on x86 and ARM), it is arithmetic shift (sign-extending). But the standard does not guarantee this. Code that depends on a specific behavior is technically non-portable. In practice, the convention is universal enough to rely on; new code that wants to be safe uses unsigned types for shifts.

In summary:

| Operand type   | `>>` behavior              |
|----------------|----------------------------|
| Unsigned       | Logical (zero-fill high bits) — defined |
| Signed positive| Logical (zero-fill high bits) — defined |
| Signed negative| Arithmetic (sign-fill high bits) — implementation-defined, but in practice always arithmetic |

### Shift Count Out of Range

`x << n` and `x >> n` are **undefined behavior** if `n` is negative or `n >= width(x)`. So for a 32-bit integer, `n` must be in `[0, 31]`. For a 64-bit integer, `[0, 63]`. Shifting by exactly the width is UB, not "shift to zero."

Common bug: `1 << 32` to "get bit 32 of a 32-bit int." This is UB. Use a 64-bit type or stay within the width.

---

## Canonical Bit Patterns

Memorize these. They show up everywhere.

### Test if bit `n` is set

```c
if (value & (1u << n)) { ... }
```

The `1u` (unsigned) avoids the signed-shift hazard. The expression `(1u << n)` is a mask with only bit `n` set. ANDing isolates that bit; the result is non-zero iff the bit was set.

### Set bit `n`

```c
value |= (1u << n);
```

### Clear bit `n`

```c
value &= ~(1u << n);
```

The `~` here is computed on the small mask, then AND with the value. The mask is "everything except bit n," and AND preserves the value's other bits while forcing bit n to 0.

### Toggle bit `n`

```c
value ^= (1u << n);
```

### Extract bits `[lo, hi]` (inclusive)

```c
uint32_t mask = ((1u << (hi - lo + 1)) - 1) << lo;
uint32_t extracted = (value & mask) >> lo;
```

`(1u << k) - 1` is the mask with `k` low bits set. Shifting it left by `lo` aligns it to the target field. AND extracts; right-shift moves the field to the LSB position.

### Round up to the nearest power of 2

Used in hash tables, allocators, anywhere you need power-of-2 sizes.

```c
uint32_t next_pow2(uint32_t v) {
    if (v == 0) return 1;
    v--;
    v |= v >> 1;
    v |= v >> 2;
    v |= v >> 4;
    v |= v >> 8;
    v |= v >> 16;
    return v + 1;
}
```

The shifts and ORs progressively fill all bits below the highest set bit with 1s. Adding 1 then turns the result into the next power of 2.

### Count the number of set bits (population count)

Used in error-correcting codes, certain optimizations.

```c
int popcount(uint32_t v) {
    int count = 0;
    while (v) {
        count += v & 1;
        v >>= 1;
    }
    return count;
}
```

Or use `__builtin_popcount(v)` (GCC/Clang), which compiles to a single instruction on x86-64 (`popcnt`).

### Check if a number is a power of 2

```c
bool is_power_of_2(uint32_t v) {
    return v != 0 && (v & (v - 1)) == 0;
}
```

Reasoning: a power of 2 has exactly one bit set. Subtracting 1 from a power of 2 flips that bit to 0 and sets all lower bits to 1. AND-ing the original with `v - 1` then produces 0 iff no other bits were set.

---

## Worked Example: Pack and Unpack Two `uint16_t`s into a `uint32_t`

```c
uint32_t pack(uint16_t high, uint16_t low) {
    return ((uint32_t)high << 16) | (uint32_t)low;
}

uint16_t unpack_high(uint32_t v) {
    return (uint16_t)(v >> 16);
}

uint16_t unpack_low(uint32_t v) {
    return (uint16_t)(v & 0xFFFF);
}
```

The cast to `uint32_t` before shifting is essential. `(uint16_t)high << 16` would shift a 16-bit value by 16 — UB. Casting to 32-bit first makes the shift defined.

---

## Exercises

**Exercise 1.9.1** — Compute each expression by hand, in 8-bit binary:

```
0xA5 & 0x0F
0xA5 | 0x0F
0xA5 ^ 0x0F
~0xA5
0x01 << 4
0x80 >> 3    (as uint8_t)
0x80 >> 3    (as int8_t)
```

**Exercise 1.9.2** — Write a function `bool test_bit(uint32_t value, int n)` that returns true iff bit `n` of `value` is set. Bounds-check `n` to be in [0, 31].

**Exercise 1.9.3** — Write `uint8_t reverse_bits(uint8_t v)` that returns `v` with its bits reversed (bit 0 becomes bit 7, bit 1 becomes bit 6, etc.). Implement it with shifts and masks. Test with `0x01` → `0x80`, `0x80` → `0x01`, `0xAA` → `0x55`.

**Exercise 1.9.4** — Pack an RGBA color into a `uint32_t`: bits 24–31 = red, 16–23 = green, 8–15 = blue, 0–7 = alpha. Write `uint32_t pack_rgba(uint8_t r, uint8_t g, uint8_t b, uint8_t a)` and the four inverse functions `unpack_r`, `unpack_g`, `unpack_b`, `unpack_a`.

**Exercise 1.9.5** — Explain why `(int)0x80000000 << 1` is undefined behavior under C17. Then explain why `(unsigned)0x80000000 << 1` is well-defined and produces `0`.

**Exercise 1.9.6** — Implement `int popcount32(uint32_t v)` that counts the number of set bits in a 32-bit integer. Test on `0x00000000` (expect 0), `0xFFFFFFFF` (expect 32), and `0xAAAA5555` (expect 16).

---

## End of Stage 1

You now understand integer representation completely:

- Unsigned integers are direct binary; signed integers are two's complement.
- Two's complement is the unique encoding that makes signed addition reuse the unsigned adder.
- The hardware adder doesn't know whether your bits are signed or unsigned — that interpretation lives in your program.
- Unsigned arithmetic wraps and is defined; signed arithmetic that wraps is undefined behavior, which the compiler exploits to optimize.
- Bitwise operations are bit-by-bit truth tables; shifts move bits within the integer with specific rules for signedness.

Stage 2 takes a step sideways into floating-point. The IEEE-754 format is built on top of binary integer representation — the sign bit, exponent field, and mantissa field are all just bit-packed unsigned integers within the float's 32 or 64 bits. Everything you learned about extracting fields with shifts and masks applies directly.
