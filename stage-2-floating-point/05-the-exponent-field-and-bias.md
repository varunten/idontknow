# 2.05 — The Exponent Field and Bias

## The Problem This File Solves

The exponent determines the float's magnitude. It must encode both positive and negative integer exponents (so we can represent very large *and* very small values). The IEEE-754 standard uses a **biased** representation rather than two's complement. This file explains why, the formulas to convert between stored and actual exponents, and the reserved exponent values that the next files build on.

---

## The Field

For `float` (32-bit), the exponent occupies bits 30 down to 23 — 8 bits.

For `double` (64-bit), it occupies bits 62 down to 52 — 11 bits.

We will focus on `float` for examples; `double` works identically with different magic numbers.

The exponent field, viewed in isolation, is an **unsigned 8-bit integer** in the range `0` to `255`. We will call its stored value `E`.

The actual exponent — the power of 2 we multiply the significand by — is:

```
actual_exponent = E - bias
```

For `float`, the bias is **127**. So:

| Stored E | Actual exponent       | Notes                                       |
|----------|------------------------|---------------------------------------------|
| 0        | -127 (or "reserved")   | Reserved for zero and denormals (file 09)   |
| 1        | -126                   | Smallest normal exponent                    |
| 127      | 0                      | Mid-range; the float `1.M × 2^0`            |
| 254      | +127                   | Largest normal exponent                     |
| 255      | reserved               | Reserved for infinity and NaN (file 08)     |

The "valid" range of stored exponents for normal numbers is 1 to 254, giving actual exponents from -126 to +127. That's 254 distinct normal exponents.

The values `0` and `255` are reserved patterns:

- `E = 0` with mantissa 0 → zero (`+0.0` or `-0.0` depending on sign bit).
- `E = 0` with mantissa nonzero → denormal number (file `09`).
- `E = 255` with mantissa 0 → infinity (`+Inf` or `-Inf`).
- `E = 255` with mantissa nonzero → NaN.

So the exponent field has special-case treatment at its extremes. Most arithmetic operates on the normal range.

---

## Why a Bias Instead of Two's Complement?

The exponent encodes a signed integer. Two natural representations:

1. **Two's complement** (Stage 1.04): the high bit is the sign, the rest is the magnitude. Range `-128` to `+127`.
2. **Biased** (offset): store `E = actual_exponent + bias`, where `bias` is chosen so that the result is always non-negative. Range `actual_exponent` is `-bias` to `(2^N - 1) - bias`.

Both are 8-bit codings of a signed integer with range `[-128, +127]` (well, `[-127, +128]` for biased — the asymmetry direction differs). The IEEE-754 standard chooses **biased**.

The reason: **biased encoding makes integer comparison of floats work correctly**.

Recall the layout: the float's bits are `S | E | M`, with `S` at the top, then `E`, then `M`. For two positive floats (`S = 0`), the bit-level comparison of the float is the same as the bit-level comparison of the unsigned integer with the same bits. Now:

- Bigger float ↔ bigger actual exponent ↔ bigger stored `E` (because the bias is monotonic).
- With same exponent, bigger float ↔ bigger mantissa.

So the unsigned integer comparison gives the same answer as the floating-point comparison, for positive operands.

If the exponent were two's complement, this wouldn't work. The two's complement of `-1` is `0xFF` (255), which is larger as an unsigned integer than the two's complement of `+1` (`0x01`). So the float with smaller exponent (`2^-1`) would compare as larger than the float with bigger exponent (`2^+1`) — wrong.

The biased exponent fixes this. The smallest actual exponent (`-126`) maps to the smallest stored E (`1`); the largest actual exponent (`+127`) maps to the largest stored E (`254`). Order is preserved.

> **[WHAT BEGINNERS ASSUME]**
>
> "The bias is just a constant offset added to the exponent. It's an arbitrary detail; the standard could have used any value or none."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> The bias is chosen specifically to make the stored exponent monotonic in the actual exponent, which preserves order under unsigned integer comparison. This enables the entire float-as-integer-comparison trick that the IEEE-754 designers built into the layout. The choice of *exactly* 127 (the midpoint of the unsigned 8-bit range minus 1) gives roughly equal exponent ranges on either side of zero. Other biases would also "work," but 127 is the one chosen for symmetry.

---

## The Range of Representable Magnitudes

The smallest normal positive `float` has:

- `E = 1` (smallest non-reserved exponent), so `actual_exponent = -126`.
- Mantissa `M = 0`, so significand `= 1.0`.
- Value: `1.0 × 2^-126 ≈ 1.175 × 10^-38`.

This is the smallest float you can get without entering the "denormal" range, where the implicit leading bit becomes 0 and precision degrades. With denormals (file `09`), the smallest positive float is even smaller — roughly `1.4 × 10^-45`.

The largest finite positive `float` has:

- `E = 254` (largest non-reserved exponent), so `actual_exponent = +127`.
- Mantissa `M = 0x7FFFFF` (all 23 bits set), so significand `≈ 2.0 - 2^-23 ≈ 1.99999988`.
- Value: `1.99999988 × 2^127 ≈ 3.4 × 10^38`.

So the range of finite positive 32-bit floats spans approximately `1.18 × 10^-38` to `3.4 × 10^38` — roughly 76 orders of magnitude. With denormals, the lower end extends another 7 orders.

For `double` (11-bit exponent, bias 1023), the range is:

- Smallest normal positive: `2^-1022 ≈ 2.2 × 10^-308`.
- Largest finite positive: ≈ `1.8 × 10^308`.

About 616 orders of magnitude. Wide enough for essentially anything.

---

## Worked Example: Encoding `+8.0` as a 32-bit `float`

Step 1: write the value in binary scientific notation.

```
8.0 = 1000 (binary) = 1.000 × 2^3
```

Step 2: identify the fields.

```
Sign S = 0  (positive)
Actual exponent = 3
Stored E = 3 + 127 = 130 = 0x82 = 10000010 (binary)
Mantissa M = 000... (the bits after the leading 1, which are all zero here)
```

Step 3: assemble the bits.

```
S: 0
E: 10000010
M: 00000000000000000000000

Full 32 bits: 0 10000010 00000000000000000000000

In hex: 0x41000000
```

You can verify by interpreting `0x41000000` as a `float` in any debugger or programming language.

---

## Worked Example: Encoding `+0.125` as a 32-bit `float`

Step 1: `0.125 = 1/8 = 2^-3 = 1.0 × 2^-3`.

Step 2:

```
S = 0
Actual exponent = -3
E = -3 + 127 = 124 = 0x7C = 01111100
M = 000...
```

Step 3: assemble.

```
0 01111100 00000000000000000000000

Hex: 0x3E000000
```

---

## Why the Reserved Exponent Values

Two of the 256 possible stored exponent values (E = 0 and E = 255) are reserved for special encodings. This costs us two exponents but enables:

- **Zero** (file `08`): A bit pattern of all zeros (with the sign bit either way) must represent the value zero. This forces `E = 0` to be reserved.
- **Denormals** (file `09`): Very small numbers below the smallest normal value. They use `E = 0` with nonzero mantissa.
- **Infinity** (file `08`): The result of overflow, or `1/0`. Encoded as `E = 255, M = 0`.
- **NaN** (file `08`): "Not a number," the result of `0/0`, `sqrt(-1)`, etc. Encoded as `E = 255, M ≠ 0`.

The 254 remaining exponents (E = 1 through 254) are sufficient to cover the dynamic range we need.

---

## Summary

| Stored E | What it means              | Actual exponent for normals |
|----------|-----------------------------|------------------------------|
| 0        | Zero or denormal            | -126 (for denormals)         |
| 1        | Smallest normal             | -126                         |
| ...      | ...                         | ...                          |
| 127      | The "1.0 × 2^0" range       | 0                            |
| ...      | ...                         | ...                          |
| 254      | Largest normal              | +127                         |
| 255      | Infinity (M = 0) or NaN (M ≠ 0) | (no actual exponent)     |

Memorize the bias values: **127 for `float`, 1023 for `double`**. These come up constantly in low-level float manipulation.

---

## Exercises

**Exercise 2.5.1** — For each value, compute the stored exponent E (as a decimal value):

```
1.0
2.0
4.0
8.0
0.5
0.25
1024.0
0.000125
```

**Exercise 2.5.2** — For each stored exponent E (decimal), give the actual exponent (i.e., the power of 2 the significand is multiplied by) for a normal-range float:

```
E = 100
E = 127
E = 150
E = 254
```

**Exercise 2.5.3** — What is the largest stored exponent value for a normal-range `float`? What is the largest value `(1.M × 2^actual_exponent)` of a normal-range `float`? Express in decimal scientific notation.

**Exercise 2.5.4** — Show that if the IEEE-754 designers had used two's complement for the exponent, then comparing two positive floats `0.5` and `2.0` as unsigned integers would give the *wrong* ordering. Compute the would-be two's-complement bit patterns and unsigned integer comparison.

**Exercise 2.5.5** — For the `double` (64-bit), the bias is 1023. The exponent field is 11 bits. What is the largest stored exponent for normal doubles? The smallest? The largest finite positive double's actual exponent?

---

Next: `06-the-mantissa-and-implicit-leading-one.md` — the 23-bit (or 52-bit) field that holds the fractional part, and the trick that gives you 24 bits of precision from 23 bits of storage.
