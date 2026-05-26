# 1.04 — Two's Complement

## The Problem This File Solves

You have seen sign-magnitude and ones' complement fail. Two's complement is the encoding that works. This file derives it from the requirement `n + (-n) = 0` using the existing unsigned adder, shows the byte layout for common widths, and explains the only quirk (an asymmetric range with one extra negative value).

After this file, two's complement should feel inevitable, not clever.

---

## The Derivation

We want an encoding such that `n + (-n) = 0` using the standard N-bit unsigned adder, where the adder discards the carry out. Set up the equation. We are looking for a bit pattern `[-n]` such that:

```
n + [-n] = 0   (mod 2^N)
```

That is: the unsigned sum of `n` and `[-n]` should be `0` in the lowest N bits, with the carry-out (the 2^N bit) discarded.

Solving for `[-n]`:

```
[-n] = -n  (mod 2^N)
     = 2^N - n
```

For N = 8 and n = 5:

```
[-5] = 2^8 - 5 = 256 - 5 = 251 = 0xFB = 1111 1011
```

Verify by adding:

```
   5:  0000 0101
+251:  1111 1011
       ──────────
     1 0000 0000   ← carry-out of 1, low 8 bits are zero

Discard the carry. Low 8 bits = 0. ✓
```

`5 + (-5) = 0`, using the unsigned adder, with no special cases and no end-around correction.

### The Easy Computation: Flip and Add 1

The formula `[-n] = 2^N - n` is correct but inconvenient to compute. A simpler equivalent procedure:

> **To negate a number in two's complement: flip every bit, then add 1.**

Why this is equivalent: `2^N - 1` is the all-ones pattern (8 bits of 1 is 255 = 2^8 - 1). So:

```
2^N - n = (2^N - 1) - n + 1
        = (all ones - n) + 1
        = (NOT n) + 1
```

`(2^N - 1) - n` is subtraction from all-ones, which is exactly the bitwise NOT of n. Add 1, and you have the negation.

Example: negate `5` in 8-bit two's complement:

```
   5:  0000 0101
NOT:   1111 1010
  +1:  1111 1011    ← -5

Same answer as 256 - 5 = 251 = 0xFB.
```

This "flip and +1" procedure is what the CPU actually executes for negation, because it composes cleanly from the bit operations the hardware already has.

---

## The 8-Bit Two's Complement Table

A full table for `int8_t`:

| Bit pattern | Unsigned interp | Signed interp (two's complement) |
|-------------|------------------|----------------------------------|
| `0000 0000` | 0                | 0                                |
| `0000 0001` | 1                | +1                               |
| `0000 0010` | 2                | +2                               |
| ...         | ...              | ...                              |
| `0111 1110` | 126              | +126                             |
| `0111 1111` | 127              | +127                             |
| `1000 0000` | 128              | **-128**                         |
| `1000 0001` | 129              | -127                             |
| `1000 0010` | 130              | -126                             |
| ...         | ...              | ...                              |
| `1111 1110` | 254              | -2                               |
| `1111 1111` | 255              | -1                               |

Notice:

- The MSB still indicates sign: 0 for non-negative, 1 for negative. This satisfies requirement 4 from `01-the-problem-with-negative-numbers.md`.
- There is exactly **one** zero pattern. The "negative zero" that haunted sign-magnitude and ones' complement is gone.
- The bit patterns with the MSB set are interpreted as negative numbers; specifically, the pattern that is `2^N` higher than the value `n` (unsigned) represents `n - 2^N` (signed).
- The range is **-128 to +127**, not -127 to +127. The negative end goes one further than the positive end.

---

## Why the Range Is Asymmetric

A simple counting argument. With 8 bits, there are 256 patterns. Zero takes exactly one of them (the pattern `0000 0000`). The remaining 255 must be split between positive and negative values. They cannot split evenly.

Two's complement assigns:

- 127 patterns to positive values (1 through 127).
- 128 patterns to negative values (-128 through -1).

So negative gets one extra. The pattern `1000 0000` represents -128. Negating it (flip and +1):

```
1000 0000   ← -128
NOT: 0111 1111
  +1: 1000 0000   ← back to -128!
```

Negating `-128` in 8-bit two's complement gives `-128` again. The value `+128` is not representable. This is **not** a bug in the encoding — it is an arithmetic limit. The 8-bit signed range simply does not include +128.

### Consequence: `-INT_MIN` Overflows

In C, evaluating `-INT_MIN` (or `-INT8_MIN`, `-INT16_MIN`, `-INT32_MIN`, `-INT64_MIN`) is **signed integer overflow**, which is undefined behavior. The compiler is permitted to produce any result. In practice (without optimization tricks), most compilers produce `INT_MIN` again, but you cannot rely on it.

This corner case appears in real bugs. Computing the absolute value of `INT_MIN`:

```c
int abs(int x) {
    return x < 0 ? -x : x;
}

abs(INT_MIN);   // -INT_MIN is undefined behavior
```

The standard library's `abs`, `labs`, `llabs` functions all have undefined behavior on `INT_MIN`. Workarounds: convert to `unsigned` first, or test for the edge case explicitly.

> **[COMMON MISTAKE]**
>
> Assuming `abs(INT_MIN) == INT_MAX`. This is mathematically wrong (the absolute value of -2^31 is 2^31, not 2^31 - 1) and undefined under C. Code that assumes "negate any int, get a valid int" is buggy. Real fix: range-check before negating, or use `(unsigned)x` arithmetic where overflow is defined.

---

## Byte Layout: `int8_t`

```
Bit:   7   6   5   4   3   2   1   0
       S   .   .   .   .   .   .   .
       │
       └── sign bit (also the high bit of magnitude in two's complement;
                     they are not separate)
```

An `int8_t` is a single byte. The sign bit is the MSB. Unlike sign-magnitude, the sign bit is **part of the value**, not a separate flag — it contributes a place value of `-128` to the total.

```
Value of an int8_t with bits b7..b0:
  = -128 × b7  +  64 × b6  +  32 × b5  +  16 × b4  +  8 × b3  +  4 × b2  +  2 × b1  +  1 × b0
```

The only difference from unsigned: the MSB's place value is *negative*. For unsigned, b7 contributed +128; for signed two's complement, b7 contributes -128. Every other bit is identical.

So decoding two's complement is a small twist on decoding unsigned:

```
1111 0110 as uint8_t:   128 + 64 + 32 + 16 + 4 + 2 = 246
1111 0110 as int8_t:   -128 + 64 + 32 + 16 + 4 + 2 = -10
```

Same bit pattern, two different sums depending on whether the MSB's contribution is positive or negative.

---

## Byte Layout: `int16_t`, `int32_t`, `int64_t`

The same rule scales. For `int16_t`, the MSB (bit 15) has place value -32768; for `int32_t`, the MSB (bit 31) has place value -2,147,483,648. For `int64_t`, bit 63 has place value -2^63.

Ranges:

| Type     | Bits | Range                                              |
|----------|------|----------------------------------------------------|
| `int8_t` | 8    | -128 to +127                                       |
| `int16_t`| 16   | -32,768 to +32,767                                 |
| `int32_t`| 32   | -2,147,483,648 to +2,147,483,647                   |
| `int64_t`| 64   | -9,223,372,036,854,775,808 to +9,223,372,036,854,775,807 |

Byte ordering is the same as for unsigned integers (Stage 1.00). Endianness applies. The bytes of `-1` as an `int32_t` in memory:

```
-1 in int32_t = 0xFFFFFFFF (all bits set)

Little-endian layout at 0x1000:
0x1000: 0xFF
0x1001: 0xFF
0x1002: 0xFF
0x1003: 0xFF
```

Same as `UINT32_MAX` would be stored. The bits are identical; only the interpretation differs.

---

## Sign Extension

When you assign a smaller signed integer to a larger one — say, `int16_t a = -3; int32_t b = a;` — the bits must be extended from 16 to 32. For two's complement, you cannot zero-pad: that would change `0xFFFD` (which is `-3` as `int16_t`) into `0x0000FFFD` (which is `65533` as `int32_t`). The high bits must replicate the sign bit:

```
int16_t -3:  1111 1111 1111 1101    (0xFFFD)
int32_t -3:  1111 1111 1111 1111 1111 1111 1111 1101    (0xFFFFFFFD)
```

The high 16 bits became all-ones. This is **sign extension**: copy the sign bit into all the new high bits. Hardware does this automatically; on x86-64 the instruction `movsx` (move with sign extension) is used.

For unsigned, the extension is zero-padding (`movzx`), because no sign bit needs replication.

---

## The Whole Beauty: Same Hardware

This is the payoff. The CPU's `add` instruction performs N-bit binary addition, discarding the carry-out. For two N-bit operands:

- If both operands are interpreted as unsigned, the result is the unsigned sum modulo 2^N.
- If both operands are interpreted as two's complement signed, the result is the signed sum (provided no overflow).
- The bit pattern produced is the same in both cases. **There is one instruction.**

Subtraction works the same way: `a - b` is implemented as `a + (-b)` where `-b` is the two's complement negation of `b`. One subtraction circuit (or a "negate and add" sequence).

Multiplication has small differences (you need a slightly different sign-extension behavior in the multiplier), but the basic add/subtract instructions are identical. This is why every modern CPU is built around two's complement.

The interpretation (signed vs unsigned) lives entirely in the **program's intent**, expressed through types in C and language semantics. The hardware does not know.

---

## Exercises

**Exercise 1.4.1** — Compute the 8-bit two's complement representation of each value:

```
+1
-1
+5
-5
+127
-128
+0
```

Use the "flip and +1" procedure. Show the intermediate (flipped) bits for the negative cases.

**Exercise 1.4.2** — For each 8-bit pattern, give its interpretation both as `uint8_t` and as `int8_t`:

```
0000 0000
0000 0001
0111 1111
1000 0000
1111 1111
1000 0001
```

**Exercise 1.4.3** — Verify by hand that `7 + (-3) = 4` works using the 8-bit unsigned adder on two's complement operands. Show the bit-level addition and confirm the carry-out is discarded.

**Exercise 1.4.4** — What is `-INT8_MIN`? Compute by applying flip-and-+1 to the bit pattern of `INT8_MIN = -128 = 1000 0000`. Explain why the answer is the same value you started with.

**Exercise 1.4.5** — A `uint32_t` holds the value `0xFFFFFFFF`. If you reinterpret these same 32 bits as an `int32_t`, what is the signed value? Justify by stating the MSB's contribution.

**Exercise 1.4.6** — Sign-extend the `int8_t` value `-5` (bit pattern `1111 1011`) to `int16_t`. Show the resulting 16-bit pattern. Verify that interpreting the 16-bit pattern as two's complement gives -5.

---

Next: `05-twos-complement-arithmetic.md` — addition, subtraction, multiplication walked through bit-by-bit, with the proof that one circuit handles both signed and unsigned operands.
