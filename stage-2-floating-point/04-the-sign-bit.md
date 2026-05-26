# 2.04 — The Sign Bit

## The Problem This File Solves

The sign bit is the simplest IEEE-754 field — one bit, one job. But the consequence of representing sign as a separate bit is a quirk you must know about: there are **two zeros**, `+0.0` and `-0.0`. This file establishes the simple rule and then surveys the corner cases the rule creates.

---

## The Rule

```
S = 0  →  positive
S = 1  →  negative
```

That is the entire definition. The sign bit is at bit 31 of a `float`, bit 63 of a `double`, and is the first bit you see on the left when writing the bit layout.

The other fields (exponent, mantissa) encode the *magnitude*. The sign bit just flips the sign of whatever magnitude they encode. Unlike two's complement (Stage 1), the sign bit in IEEE-754 is genuinely a separate flag — it does not contribute to the value's magnitude.

To negate a float: flip bit 31. Nothing else. The XOR with `0x80000000` produces the negation.

```c
uint32_t bits;
memcpy(&bits, &f, sizeof(f));
bits ^= 0x80000000;
memcpy(&f, &bits, sizeof(f));
// f is now -f
```

In practice, the C `-f` operator does this directly — but understanding *why* it is a single-bit XOR (and not arithmetic negation) gives you insight into the format.

---

## The Two Zeros

There are two bit patterns that represent zero:

```
+0.0:  0 00000000 00000000000000000000000   = 0x00000000
-0.0:  1 00000000 00000000000000000000000   = 0x80000000
```

The exponent is all zeros (the smallest possible biased exponent, representing "denormal or zero"). The mantissa is all zeros (the smallest possible mantissa). The only difference is the sign bit.

Mathematically, there is one zero. But the format has two patterns for it, so a question arises: should `+0.0 == -0.0` be true?

The IEEE-754 standard says **yes**. The comparison operators are required to treat `+0.0` and `-0.0` as equal:

```c
0.0f == -0.0f   // true
0.0f <  -0.0f   // false
0.0f <= -0.0f   // true
0.0f >  -0.0f   // false
0.0f >= -0.0f   // true
```

The comparison hardware (or compiler) special-cases the all-mantissa-and-exponent-zero pattern. The bits differ; the values compare equal.

### When the Two Zeros Behave Differently

Despite comparing equal, the two zeros are not interchangeable in every operation:

```c
1.0f / +0.0f      // +Infinity
1.0f / -0.0f      // -Infinity
```

Division by zero in IEEE-754 produces signed infinity. The sign of the infinity depends on the sign of the zero. So `1.0 / +0.0` is `+Inf`; `1.0 / -0.0` is `-Inf`. Two different results from "the same" operand.

```c
sqrt(-0.0f)       // -0.0 (preserves sign of zero)
1.0f * -0.0f      // -0.0
-0.0f + 0.0f      // +0.0 (the sign of the result of additive zero is +)
```

The sign of `-0.0` propagates through some operations and not others, following IEEE-754's specific rules.

### How `-0.0` Appears

You rarely write `-0.0` directly, but it shows up:

- From subtracting equal values with rounding: not usually.
- From multiplying small negative by zero: `-1e-300 * 0.0 = -0.0`.
- From negation of zero: `-(0.0)` is `-0.0` (a syntactic literal trick that depends on language).
- From computations involving the limit of negative numbers approaching zero from below.

For most programs, `-0.0` is invisible — it compares equal to `+0.0`, prints as `-0` or `0` depending on the formatter, and rarely causes bugs. It exists because the IEEE-754 committee wanted certain mathematical identities to hold (e.g., for symmetric handling of underflow and asymmetric functions like `1/x`).

> **[WHAT BEGINNERS ASSUME]**
>
> "There is one zero. Anything that compares equal to zero is the same as zero."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> There are two zero patterns, `+0.0` and `-0.0`, with identical comparison semantics but different sign-propagation behavior. `1.0 / +0.0` and `1.0 / -0.0` give different infinities. Most programs ignore this; programs that care (numerical libraries, symbolic math, libraries computing `1/x` at boundaries) handle it explicitly. The `signbit(x)` function (from `<math.h>`) is the way to distinguish them — it inspects bit 31 directly, ignoring `==`.

---

## Detecting the Sign Without Comparison

The standard `<math.h>` provides `signbit(x)`:

```c
#include <math.h>

float f = -0.0f;
if (signbit(f)) {
    // f is negative (or -0.0)
}
```

`signbit` works for `-0.0`, `-Inf`, and negative `NaN` — it inspects the sign bit, period. It does not perform `f < 0`, which would return false for `-0.0` and would invoke comparison with NaN (undefined for `NaN`).

For comparison with zero (`f < 0`, `f > 0`, etc.), use the comparison operators. `signbit` is for the cases where you need the bit, not the value.

---

## Negation and Absolute Value

In hardware, negation is implemented as XOR with the sign bit mask:

```c
float negate(float f) {
    uint32_t bits;
    memcpy(&bits, &f, sizeof(f));
    bits ^= 0x80000000;
    memcpy(&f, &bits, sizeof(f));
    return f;
}
```

Absolute value is "clear the sign bit":

```c
float fabs_f(float f) {
    uint32_t bits;
    memcpy(&bits, &f, sizeof(f));
    bits &= 0x7FFFFFFF;
    memcpy(&f, &bits, sizeof(f));
    return f;
}
```

The standard library `fabsf(f)` does this. It is one of the cheapest operations in the FPU.

These operations work uniformly on any float — including NaN. `-NaN` is just `NaN` with the sign bit flipped; it is still a NaN (file `08`). `fabs(NaN)` is `NaN` with the sign bit cleared; still NaN. The sign bit on NaN is meaningful enough to flip but not enough to change "this is NaN."

---

## A Subtle Point: Sign Bit ≠ "Less Than Zero"

You might naively expect:

```
signbit(x) ≡ (x < 0)
```

This is *almost* true, but two cases break it:

1. `x == -0.0`: `signbit(x)` is true; `x < 0` is false.
2. `x == NaN` with sign bit set: `signbit(x)` is true; `x < 0` is false (any comparison with NaN is false).

So the two predicates are distinct. Choose the one whose semantics matches what you mean: "is this value negative?" (often `x < 0` is sufficient for ordinary floats) or "does this value have its sign bit set?" (`signbit`).

---

## Why Use a Sign Bit Instead of Two's Complement?

A natural question: integers use two's complement (Stage 1.04) and don't have this two-zeros problem. Why does IEEE-754 use a separate sign bit?

Two reasons:

1. **Symmetric range.** Two's complement is asymmetric: the negative range goes one further than the positive (`INT_MIN = -INT_MAX - 1`). For floats, this asymmetry is undesirable — the format should produce equal numbers of positives and negatives for each magnitude, so that operations like negation and absolute value preserve all values. With a separate sign bit, every positive value has an exact negative counterpart.

2. **Magnitude-only fields.** The exponent and mantissa fields are designed to store *positive* values (a positive exponent of 2, a positive significand from 1 to 2). Storing magnitude separately keeps these fields simple and avoids special cases in the arithmetic hardware. The sign bit is OR'd in only at the end of each operation.

The cost is the duplicate zero. The IEEE-754 designers decided this was an acceptable trade for the symmetry and clarity.

---

## Exercises

**Exercise 2.4.1** — For each `float`, write the bit pattern (32 bits) and identify the sign bit:

```
+3.14
-3.14
+0.0
-0.0
+Inf      (don't worry about the mantissa yet; use exponent 11111111 and mantissa 0)
-Inf
```

**Exercise 2.4.2** — A 32-bit integer view of a `float` holds `0x42F60000`. What is the sign of the corresponding `float`? What is `0xC2F60000`?

**Exercise 2.4.3** — Write a C function `float my_neg(float x)` that returns `-x` without using the `-` operator. Use `memcpy` to view the bits as `uint32_t`, XOR with the sign-bit mask, and `memcpy` back. Test on `+1.0`, `-1.0`, `+0.0`, `-0.0`.

**Exercise 2.4.4** — Show that `+0.0 == -0.0` is true in C but `1.0 / 0.0` and `1.0 / -0.0` produce *different* values. Run a small program to confirm.

**Exercise 2.4.5** — Why does the IEEE-754 standard require `+0.0 == -0.0` to be true rather than letting them compare not-equal? Speculate on what would break in everyday code if `==` distinguished them.

---

Next: `05-the-exponent-field-and-bias.md` — the 8-bit (or 11-bit) field that controls the magnitude, and the bias that lets integer comparison work on floats.
