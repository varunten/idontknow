# 2.10 — Precision and Rounding

## The Problem This File Solves

You now know how IEEE-754 stores a float. The next question: when a value cannot be represented exactly, what gets stored? This file establishes the rounding rules, computes the precision of `float` and `double` in decimal digits, walks through the canonical "`0.1 + 0.2 != 0.3`" surprise, and gives you a working model of when and how floating-point arithmetic loses precision.

---

## The Set of Representable Values

A `float` has 32 bit patterns: `2^32 ≈ 4.3 × 10^9`. So there are at most 4.3 billion distinct `float` values, including the special ones (NaN, Inf, +/-0).

The real numbers are uncountably infinite. The mapping from real numbers to floats is many-to-one: every real number gets mapped to a single float, and many real numbers map to the same float. The set of representable floats is finite and discrete; the gaps between adjacent floats are the source of rounding error.

The gap between adjacent normal floats is **proportional to the magnitude of the float**:

- Near `1.0`, adjacent floats are about `2^-23 ≈ 1.2 × 10^-7` apart.
- Near `1.0 × 10^6`, adjacent floats are about `0.12` apart.
- Near `1.0 × 10^38`, adjacent floats are about `2 × 10^31` apart.

This is a direct consequence of the exponent–mantissa structure. The mantissa is 23 bits of precision *relative to the exponent*. As the exponent grows, the absolute spacing grows.

The C macro `FLT_EPSILON` is the gap between `1.0` and the next representable float: about `1.19 × 10^-7`. This is the **relative precision** of `float`. Two values are distinguishable in `float` only if they differ by at least `~1e-7` *relative to their magnitude*.

For `double`, `DBL_EPSILON ≈ 2.22 × 10^-16`, the gap between `1.0` and the next double. So `double` has roughly 15-16 decimal digits of relative precision.

---

## Decimal Precision

You will often hear "float has 7 decimal digits, double has 15-16." Where do these come from?

The relation between binary precision and decimal precision: each base-2 digit is `log10(2) ≈ 0.301` decimal digits. So:

- `float`: 24 bits significand × 0.301 ≈ 7.22 decimal digits.
- `double`: 53 bits significand × 0.301 ≈ 15.95 decimal digits.

The C standard defines two related macros in `<float.h>`:

- `FLT_DIG` (= 6): the number of decimal digits such that any 6-digit decimal can be converted to `float` and back without change.
- `DBL_DIG` (= 15): the same for `double`.

And:

- `FLT_DECIMAL_DIG` (= 9): the number of decimal digits needed to round-trip *any* `float`. To uniquely represent every distinct `float` value, you need 9 decimal digits.
- `DBL_DECIMAL_DIG` (= 17): same for `double`.

These two pairs are different. `FLT_DIG = 6` means "any 6-digit decimal survives a round-trip." `FLT_DECIMAL_DIG = 9` means "9 digits are enough to uniquely identify any float." The asymmetry comes from the fact that some decimal digits could fall on rounding boundaries.

In practice:

- Print floats with `printf("%.7g", ...)` for "easy reading."
- Print floats with `printf("%.9g", ...)` for "exact round-trip."
- Print doubles with `printf("%.17g", ...)` for "exact round-trip."

---

## Rounding Modes

When a real number falls between two representable floats, the format rounds. IEEE-754 defines four rounding modes:

1. **Round to nearest, ties to even** (default, most common): pick the closer of the two adjacent floats. If exactly halfway, pick the one whose mantissa ends in an even bit (the LSB is 0). "Ties to even" avoids systematic bias.

2. **Round toward zero** (truncation): always toward zero (i.e., toward smaller magnitude). `1.7` → `1`, `-1.7` → `-1`. Same as integer truncation.

3. **Round toward +∞**: always upward.

4. **Round toward -∞**: always downward.

The default (mode 1) is also called **banker's rounding**. It is the standard for everyday arithmetic. The C runtime sets this mode at program startup.

You can change the rounding mode with `fesetround(FE_DOWNWARD)`, etc., from `<fenv.h>`, but this is rarely needed and may not propagate correctly through optimized code (the compiler may have constant-folded operations under the default mode).

### Round-to-Nearest, Ties-to-Even: Worked Example

Suppose we want to encode the value `1.0 + 2^-24` as a `float`. The mantissa has only 23 bits, so the `2^-24` is just beyond the precision. The two adjacent floats are:

- `1.0` (mantissa = `000...000`)
- `1.0 + 2^-23` (mantissa = `000...001`)

Our target `1.0 + 2^-24` is exactly halfway between them. Round-to-nearest doesn't break the tie; ties-to-even does. The even mantissa is `000...000` (LSB = 0). The odd one is `000...001` (LSB = 1). So we round to **`1.0`**.

This is why `1.0 + 2^-24 == 1.0` in `float`. The result of the addition rounds to the original value. This is called **absorption** — a small enough value gets absorbed into a larger one.

---

## The Canonical Surprise: `0.1 + 0.2 != 0.3`

Run this in any language with IEEE-754 `double`:

```c
#include <stdio.h>
int main(void) {
    double a = 0.1;
    double b = 0.2;
    double c = 0.3;
    printf("a + b = %.20f\n", a + b);
    printf("c     = %.20f\n", c);
    printf("a + b == c: %d\n", (a + b) == c);
    return 0;
}
```

Output:

```
a + b = 0.30000000000000004441
c     = 0.29999999999999998890
a + b == c: 0
```

Why?

1. `0.1` cannot be represented exactly. The closest `double` is `0.1000000000000000055511151...`.
2. `0.2` cannot be represented exactly. The closest `double` is `0.2000000000000000111022302...`.
3. The mathematical sum of the two stored values is `0.3000000000000000166533454...`. This is not a representable `double` either. The closest `double` is `0.30000000000000004441...`.
4. `0.3` separately is `0.2999999999999999888977697...`.

The two stored values differ in the bit pattern. `==` is a bit comparison; it returns false.

The cause: rounding errors do not cancel. `0.1 + 0.2` rounds in one direction; `0.3` rounds in a slightly different direction. Both are within `1 ULP` (unit in the last place) of the mathematical value, but they are not the same.

> **[WHAT BEGINNERS ASSUME]**
>
> "Floating-point math is buggy."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Floating-point math is exact according to its own rules. The rules are: every input is rounded to the nearest representable value before any operation; every operation produces the nearest representable result. There are no surprises within those rules; the rules just don't match decimal-arithmetic intuition. `0.1 + 0.2` produces *the correct float*, namely "the nearest float to the mathematical sum of (the nearest float to 0.1) and (the nearest float to 0.2)." That float is not the same as the nearest float to 0.3. The behavior is correct; the expectation that decimal arithmetic should be exact in binary is wrong.

---

## Loss of Precision in Operations

Beyond just rounding inputs, certain operations lose precision dramatically.

### Catastrophic Cancellation

Subtracting two nearly-equal numbers loses precision proportional to how close they are.

```c
float a = 1.0001f;
float b = 1.0000f;
float c = a - b;     // mathematically 0.0001
```

`a` has roughly 7 significant digits of precision. `b` has 7 digits. Their difference is `0.0001`, which has at most 3 significant digits *relative to the original precision* — the 7 high-order digits of each operand cancel out, and you are left with the noise in the low-order bits.

Formally: `a - b` has relative error roughly `epsilon / (a - b) × a`. As `a - b` shrinks, the relative error grows. This is **catastrophic cancellation** and is a leading source of numerical errors in scientific code.

Standard mitigation: rearrange the algorithm to avoid the subtraction of near-equals. For example, the quadratic formula `(-b ± sqrt(b² - 4ac)) / (2a)` has catastrophic cancellation when `b² >> 4ac` and you compute `-b + sqrt(b² - 4ac)`. The fix: use the algebraically equivalent form `(2c) / (-b - sqrt(b² - 4ac))` for the problematic root.

### Accumulated Error in Sums

Summing N floats accumulates error proportional to roughly `sqrt(N) × epsilon × max(values)` in random order. Summing in increasing order of magnitude reduces this. **Kahan summation** is an algorithm that keeps a separate error-correction term and reduces accumulated error to roughly `epsilon × max(values)`, independent of N.

```c
double kahan_sum(const double *vals, size_t n) {
    double sum = 0.0;
    double comp = 0.0;
    for (size_t i = 0; i < n; i++) {
        double y = vals[i] - comp;
        double t = sum + y;
        comp = (t - sum) - y;
        sum = t;
    }
    return sum;
}
```

For numerically sensitive code (statistics, simulations), use Kahan summation or higher-precision intermediates.

---

## When `float` vs `double` Matters

For most code, **use `double`**. The extra precision (15-16 vs 7 digits) costs nothing on modern CPUs — the FPU handles both at the same speed for scalar operations.

Use `float` when:

- Memory bandwidth matters (you're processing millions of values and the dataset doesn't fit in cache).
- SIMD throughput matters (AVX can process twice as many `float`s as `double`s per instruction).
- The application tolerates lower precision (graphics, sensor data, neural network inference).

Never use `float` for:

- Money. Use integer cents.
- Long-running iterative computations. The 7-digit precision will be exhausted.
- Anything where a 16-digit answer is needed.

---

## Estimating Float Error

A useful rule of thumb: after `K` operations on values of magnitude `M`, the accumulated absolute error is bounded by roughly `K × M × epsilon`.

For `K = 1000` operations on values around `1.0` in `float`:

```
error ~ 1000 × 1.0 × 1.19e-7 ≈ 1.2e-4
```

So you can rely on at most 4 decimal digits in the answer. If you need more, use `double` or apply Kahan summation.

This is a pessimistic bound — actual errors are often much smaller. But it's the right order-of-magnitude check.

---

## Exercises

**Exercise 2.10.1** — Print `0.1`, `0.2`, and `0.1 + 0.2` to 20 decimal digits using `printf("%.20f", x)`. Confirm the inexactness.

**Exercise 2.10.2** — For each pair, predict whether `a == b` is true in `double` arithmetic, then verify:

```
a = 0.5,      b = 1.0 / 2.0
a = 0.1,      b = 1.0 / 10.0
a = 1.0 / 3.0, b = (1.0 / 3.0) + (1.0 / 3.0) - (1.0 / 3.0)
a = 1e20 + 1, b = 1e20
```

The last one demonstrates absorption: adding 1 to 1e20 in `double` doesn't change the value.

**Exercise 2.10.3** — Compute `0.1 + 0.2 - 0.3` in `double`. What is the result? Why is it non-zero?

**Exercise 2.10.4** — Demonstrate catastrophic cancellation. Compute `(1.0f + 1e-7f) - 1.0f` and print to high precision. Compare to the mathematically correct value `1e-7`.

**Exercise 2.10.5** — Implement Kahan summation. Sum the values `[0.1, 0.1, 0.1, ..., 0.1]` (10,000 copies) using both naive summation and Kahan summation. Compare both results to the exact mathematical answer `1000.0`. Quantify the accumulated error in each case.

**Exercise 2.10.6** — Why is `1.0 == 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1` false in `double`? Compute the sum to high precision and identify the error magnitude.

---

Next: `11-float-comparison-traps.md` — the consequences of inexact representation for `==`, `<`, sorting, and how to compare floats correctly.
