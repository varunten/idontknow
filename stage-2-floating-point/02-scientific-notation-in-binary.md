# 2.02 — Scientific Notation in Binary

## The Problem This File Solves

Fixed-point fails because it commits one set of bits to a single range. The fix: don't commit. Store the position of the decimal point as part of the value, alongside the digits. This is the idea of scientific notation, and once translated to binary, it is essentially the IEEE-754 format. This file makes the translation explicit.

---

## Scientific Notation in Decimal: Quick Review

Scientific notation writes a number as a digit string times a power of 10:

```
6.022 × 10²³
1.6 × 10⁻¹⁹
3.14159 × 10⁰     (just 3.14159)
1.0 × 10⁻³⁰⁰      (very small)
1.0 × 10³⁰⁰       (very large)
```

The format is `significand × 10^exponent`, where:

- The **significand** (also called the **mantissa**) is a real number, usually written with one non-zero digit before the decimal point ("normalized form").
- The **exponent** is an integer, positive or negative.

The value `6.022 × 10²³` uses 4 digits for the significand and a small integer for the exponent, yet represents a number larger than any practical integer.

Compare: representing the same value as a plain decimal integer requires writing `602200000000000000000000` — 24 digits. Scientific notation is far more compact for very large or very small values, while still being precise for everyday values.

---

## The Insight: Trade Range for Precision *Dynamically*

A fixed-point format commits all its bits to a fixed precision. Scientific notation makes the precision (in *digits*) constant, but lets the *position* of those digits float to wherever the value needs it.

Two important properties of scientific notation:

1. **Precision is constant in digits, not in absolute terms.** `6.022 × 10²³` and `6.022 × 10⁻²³` both have 4 significant digits. The first is precise to `10¹⁹` (a billion billion); the second is precise to `10⁻²⁷`. Same notation, vastly different absolute precision — because precision floats with the value.

2. **Range is dictated by the exponent.** With a 3-digit exponent, you can write anything from `±10⁻⁹⁹⁹` to `±10⁺⁹⁹⁹`. That is far beyond any physical quantity. The exponent uses few bits but multiplies the range enormously.

These are exactly the properties we want from a floating-point format. The remaining work is converting from decimal to binary.

---

## Scientific Notation in Binary

The same format, base 2 instead of base 10:

```
value = significand × 2^exponent
```

Where:
- The significand is a binary fraction (e.g., `1.011010...`).
- The exponent is an integer indicating the power of 2 to multiply by.

Examples:

```
6 = 110 (binary) = 1.10 × 2²
0.5 = 0.1 (binary) = 1.0 × 2⁻¹
0.1 = 0.0001100110011... (binary, repeating!) = 1.100110011... × 2⁻⁴
```

The third example is important. `0.1` in *binary* is a repeating fraction, just as `1/3` is a repeating fraction in decimal (`0.333...`). It cannot be represented exactly in any finite number of bits. Whatever floating-point format you choose, the stored value will be an approximation of `0.1`, not the exact value. This is the root cause of `0.1 + 0.2 != 0.3` and similar surprises.

### Normalization

In decimal scientific notation, normalized form has exactly one non-zero digit before the decimal point. The same convention applies in binary, but in binary the only non-zero digit is `1`. So **a normalized binary scientific number always has `1.` before the binary point**.

Examples of normalization:

```
0.011 × 2³  =  11    →  normalize to 1.1 × 2¹
1.011 × 2⁵  =  101100   already normalized (one 1 before the point)
10.11 × 2⁰  =  10.11   →  normalize to 1.011 × 2¹
```

To normalize: shift the bits until the first `1` is just to the left of the binary point, adjusting the exponent to compensate.

This normalization is a free benefit. Because the leading bit of a normalized significand is *always* `1`, we don't need to store it. We *imply* it. This saves one bit, which we will use to extend the rest of the significand. We will see this in `06-the-mantissa-and-implicit-leading-one.md`.

---

## The Three Fields We Need to Store

To store a binary scientific number in a fixed bit pattern, we need:

1. **Sign**: positive or negative. One bit.
2. **Exponent**: an integer, possibly negative. Some number of bits.
3. **Significand**: the bits of the normalized fraction (with the leading `1` implicit). The remaining bits.

For a 32-bit floating-point number:

- 1 bit: sign.
- 8 bits: exponent.
- 23 bits: significand (with one extra "free" bit from the implicit leading 1, giving 24 bits of precision).

For a 64-bit floating-point number:

- 1 bit: sign.
- 11 bits: exponent.
- 52 bits: significand (53 bits of precision with the implicit 1).

These specific sizes are the IEEE-754 standard. The next file (`03`) lays out the bit positions; this file establishes what each field is for.

---

## Why These Sizes?

The choice of 8 bits for the 32-bit exponent and 23 bits for the significand is a deliberate engineering tradeoff. With 8 exponent bits:

- The exponent can range from approximately `-127` to `+128`.
- That gives an actual value range of roughly `2⁻¹²⁷ ≈ 10⁻³⁸` to `2¹²⁸ ≈ 10³⁸`.

With 23 significand bits + 1 implicit:

- 24 bits of binary precision ≈ 7.2 decimal digits of precision.

For most engineering and scientific calculations, both ranges are adequate. For more demanding work, the 64-bit `double` gives:

- 11 exponent bits → range `~10⁻³⁰⁸` to `~10³⁰⁸`.
- 52 + 1 = 53 significand bits → ~15.9 decimal digits of precision.

These numbers are not arbitrary. They are the result of a 1980s committee (chaired by William Kahan) balancing range, precision, hardware cost, and software portability. They have been the universal standard ever since.

---

## The Tradeoff: Range vs Precision *Within the Field Allocation*

The crucial point about the field allocation: **adding bits to the exponent costs bits from the significand, and vice versa**. They share a fixed-width word.

If you increased the exponent to 9 bits (doubling the range), you would have to drop a bit from the significand (halving the precision). You cannot get more of both from the same total budget.

The 8-bit / 23-bit split for 32-bit floats was chosen because:

- Most everyday numbers need only a few decimal digits of precision, so 7 is enough.
- Scientific values commonly span ±30 orders of magnitude, so a range of ±38 in base 10 covers all but the most extreme cases.
- Going wider in either field at the cost of the other would worsen the common case.

For most applications, the choice has held up extremely well. For special applications (high-precision finance, machine learning with low precision), specialized formats exist (`long double`, `bfloat16`, `float16`, etc.), but they are variants of the same idea.

---

## Comparing the Three Approaches

| Approach        | Range (32 bits)         | Precision         | Pros                              | Cons                                |
|-----------------|-------------------------|-------------------|-----------------------------------|-------------------------------------|
| Integer         | ±2.1 × 10⁹ (signed)     | Exact, 1.0        | Simple, exact, fast               | No fractions                        |
| Fixed-point Q16.16 | ±32,768               | Exact, 2^-16      | Exact, no rounding, simple        | Narrow range                        |
| Floating-point (IEEE-754 32-bit) | ±~10³⁸  | ~7 decimal digits | Wide range, fractional, hardware  | Inexact, rounding errors, traps     |

For the rest of Stage 2, we focus on the third row.

---

## Exercises

**Exercise 2.2.1** — Write each decimal value in *binary* scientific notation, normalized to the form `1.bbbb × 2^e`:

```
1.0
2.0
4.0
0.5
0.25
3.0
6.0
10.0
0.1     (give the first 8 bits of the repeating mantissa)
```

**Exercise 2.2.2** — Convert each binary scientific number to decimal:

```
1.0 × 2⁰
1.1 × 2¹
1.01 × 2²
1.001 × 2⁻¹
```

**Exercise 2.2.3** — Why must a normalized binary scientific number have exactly the digit `1` before the binary point? Why can't it have `0` or some other digit?

**Exercise 2.2.4** — A floating-point format uses 1 sign bit, 4 exponent bits, and 3 significand bits (with an implicit leading 1). What are its approximate range and precision? (Don't worry about the exponent bias yet — just count the possible values of the exponent and significand.)

**Exercise 2.2.5** — Argue in 3–5 sentences why the floating-point exponent's bits "buy" more range than the same bits in a fixed-point format. (Hint: an exponent bit doubles the range; an integer bit only adds one more value.)

---

Next: `03-ieee-754-layout.md` — the actual bit positions, the field boundaries, and the layout diagram for the standard 32-bit `float`.
