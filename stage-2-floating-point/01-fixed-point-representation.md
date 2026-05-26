# 2.01 — Fixed-Point Representation

## The Problem This File Solves

Integers can't represent fractions. The first idea to fix this: declare by convention that some of the bits are "below the decimal point." That is fixed-point. It works for some applications and fails for general numerical work. This file shows the format, its arithmetic, its strengths, and the specific failure that motivates floating-point.

---

## The Core Idea

A fixed-point number is an integer whose bits are partitioned into:

- An **integer part** (some number of bits encoding whole units).
- A **fractional part** (the remaining bits encoding fractions of a unit).

The position of the partition is fixed by convention — it does not move at runtime, and it is not stored in the value. The hardware sees only an integer. The interpretation is in software.

The naming convention "Q*m*.*n*" describes a fixed-point format: *m* bits for the integer part, *n* bits for the fractional part. So **Q16.16** means 16 integer bits and 16 fractional bits, packed into a 32-bit word.

```
Bit:  31  30  ...  17  16  15  14  ...  1   0
      ─── integer bits ───      ─── fractional bits ───
      (place values            (place values
       2^15, 2^14, ..., 2^0)    2^-1, 2^-2, ..., 2^-16)
```

The 16 integer bits cover the range `0` to `2^16 - 1 = 65535` (or `-32768` to `+32767` for signed).
The 16 fractional bits cover increments of `2^-16 = 1/65536 ≈ 0.0000153`.

---

## Encoding a Number in Q16.16

To store a value `v` in Q16.16: multiply by `2^16` and store as a 32-bit integer.

To decode: take the 32-bit integer and divide by `2^16`.

Example: encode `3.14`:

```
3.14 × 65536 = 205,820.64
              ≈ 205,821 (round to nearest integer)
```

Store the 32-bit unsigned integer `205,821`, which is `0x00032405` in hex.

To decode: `205,821 / 65,536 ≈ 3.14000...`. Not exactly `3.14`, because the encoding rounded. The error is bounded by `1 / 2^17 ≈ 0.0000076`. This is the **quantization error** of the format.

---

## Arithmetic on Fixed-Point

The fundamental insight: **fixed-point arithmetic is integer arithmetic on the stored values**, with some adjustments for the scale.

### Addition

To add two Q16.16 values, add their stored integers. The result is a Q16.16 value.

```
a = 3.14 → stored as 205821
b = 1.50 → stored as 98304     (1.5 × 65536)

a + b = 205821 + 98304 = 304125
Decode: 304125 / 65536 = 4.640014...   (the closest Q16.16 representation of 4.64)
```

Addition is exact integer addition — no scale change needed.

### Subtraction

Same as addition. Subtract the stored integers.

### Multiplication

This is where the format shows its character. Multiplying two Q16.16 values:

```
a × b = 205821 × 98304 = 20,235,231,664   (a 35-bit result!)
```

The stored values are 32-bit integers; their product is up to 64 bits. After multiplication, the implicit scale doubles (both operands had the `2^-16` scale, so the product has the `2^-32` scale). To return to Q16.16, **divide by `2^16`** (i.e., shift right by 16):

```
20,235,231,664 / 65536 = 308,757   (truncated)
Decode: 308,757 / 65536 = 4.71011...
Compare to 3.14 × 1.5 = 4.71 exactly. Close, with quantization error.
```

In practice, you do multiplication as a 64-bit integer multiply followed by a right shift:

```c
typedef int32_t q16_16_t;

q16_16_t q_mul(q16_16_t a, q16_16_t b) {
    int64_t product = (int64_t)a * (int64_t)b;
    return (q16_16_t)(product >> 16);
}
```

The cast to `int64_t` is essential — without it, the 32-bit multiply overflows.

### Division

Inverse of multiplication: scale the numerator up by `2^16` before dividing.

```c
q16_16_t q_div(q16_16_t a, q16_16_t b) {
    int64_t numerator = (int64_t)a << 16;
    return (q16_16_t)(numerator / b);
}
```

This loses precision because integer division truncates, but the result is correctly scaled.

---

## The Strengths of Fixed-Point

1. **Exact arithmetic within range.** Within the Q16.16 range, addition and subtraction are exact (no rounding). Multiplication and division have bounded errors.
2. **Fast on hardware without an FPU.** Embedded microcontrollers, DSPs, and older CPUs without floating-point hardware can do fixed-point math at integer speeds.
3. **Predictable precision.** Q16.16 has precision `2^-16 ≈ 0.0000153` *everywhere* in its range. The precision does not degrade for larger values.
4. **No special values, no rounding modes, no UB pitfalls.** It is just integer arithmetic.

This is why fixed-point is still used in financial software (often in scaled integer form: store dollars × 100 as cents), graphics for older systems, and embedded real-time signal processing.

---

## The Fundamental Failure

The range is fixed. The Q16.16 format covers values from `-32,768` to `+32,768` with precision `1/65536`. Outside this range — values larger than 32,768 or smaller than `1/65536` — it cannot represent anything.

You can shift the partition: Q4.28 has higher precision (`1/2^28 ≈ 3.7 × 10⁻⁹`) but a smaller range (`-8` to `+8`). Q28.4 has wider range (`-2^27` to `+2^27 ≈ ±134 million`) but coarse precision (`1/16 = 0.0625`). You pick *one* tradeoff at format design time, and it applies to every value of that format.

Now consider a typical scientific calculation:

- Avogadro's number: `6.022 × 10²³`
- Electron charge: `1.6 × 10⁻¹⁹`

You want to multiply these. Both must be representable. A fixed-point format that handles `6.022 × 10²³` needs roughly 79 integer bits (`2^78 ≈ 3 × 10²³`). A format that handles `1.6 × 10⁻¹⁹` needs roughly 63 fractional bits. The combined format is at least 142 bits wide just to handle these two numbers, and that doesn't include any room for precision in the middle of the range.

A 64-bit fixed-point format with the partition at the middle (Q32.32) has range `±2^31 ≈ ±2.1 × 10⁹` and precision `~2.3 × 10⁻¹⁰`. It cannot represent Avogadro's number (too large) and cannot represent the electron charge as a non-zero value (it would round to 0). One 64-bit fixed-point format cannot cover both ends of the range we care about.

> **[WHAT BEGINNERS ASSUME]**
>
> "Fixed-point is just less convenient floating-point. Why not always use floating-point?"
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Fixed-point and floating-point optimize for different goals. Fixed-point gives you *exact* arithmetic and uniform precision within a fixed range — properties you want for financial computation, where `0.10 + 0.20 == 0.30` must be true. Floating-point gives you *approximate* arithmetic with non-uniform precision but enormous range — properties you want for scientific computation, where the answer is already an approximation and you care more about being able to express `6.022 × 10²³` than about being able to add cents without rounding. Neither is universally "better."

---

## The Pivot

To represent numbers across a wide range with finite bits, we cannot fix the position of the decimal point. We need a format where the position of the decimal point **varies with the value**. That is what the word "floating" in "floating-point" means: the point floats around based on the magnitude.

Specifically, we use **scientific notation**: store a significand (the digits) and an exponent (how many places to shift the decimal point). Both fields are stored in the bit pattern, and the value is reconstructed by combining them at compute time. This is the topic of the next file.

---

## Exercises

**Exercise 2.1.1** — Encode each value as Q16.16, computing the stored 32-bit integer:

```
0.0
1.0
0.5
0.25
3.14
-3.14
100.5
```

For each, also state the decoded value (the exact value the stored integer represents).

**Exercise 2.1.2** — What is the largest positive value representable in unsigned Q16.16? What is the smallest positive non-zero value? Express both in decimal.

**Exercise 2.1.3** — Implement `q_mul` and `q_div` for Q16.16 in C. Test:

```
1.0 × 2.0 = 2.0
3.0 × 1.5 = 4.5
1.0 / 4.0 = 0.25
1.0 / 3.0 ≈ 0.333...
```

Compare your results to floating-point `1.0/3.0`. Identify which is more accurate and why.

**Exercise 2.1.4** — Design a fixed-point format for storing United States dollar amounts up to $1 million with cents precision. How many bits do you need? Justify your partition. Why is this format better than IEEE-754 `float` for money?

**Exercise 2.1.5** — Why cannot any single 64-bit fixed-point format represent both `1e-20` and `1e+20` as distinct non-zero values? Compute the bits you would need for each end of the range, then sum.

---

Next: `02-scientific-notation-in-binary.md` — borrow scientific notation from decimal and adapt it to binary. The key insight that produces IEEE-754.
