# 2.11 — Float Comparison Traps

## The Problem This File Solves

You now know that `0.1 + 0.2 != 0.3` because of rounding. The next question: how do you actually compare two floats for "approximate equality"? This file collects the standard pitfalls of `==` and `<` on floats, the correct patterns for tolerant comparison, and a useful trick where bit-level integer comparison is a valid substitute.

---

## `==` and `<` Are Exact Bit Comparisons

The C `==` operator on floats compares bit patterns (modulo the `+0.0 == -0.0` special case and the `NaN != NaN` special case). It is not "approximate." If two floats have different bit patterns, they are not equal.

The trap: any non-trivial floating-point computation produces a result whose exact bit pattern depends on rounding at every step, in ways that are hard to predict. Code like:

```c
if (x == 0.5) { ... }
```

is correct only if you can prove `x` is *exactly* 0.5. If `x` was computed by any non-trivial arithmetic, the comparison probably fails for inputs that should logically produce 0.5.

Most compilers warn (`-Wfloat-equal`). Enable it and treat as an error.

---

## Tolerant Comparison: `fabs(a - b) < epsilon`

The standard pattern:

```c
#include <math.h>

bool nearly_equal(float a, float b, float epsilon) {
    return fabs(a - b) < epsilon;
}
```

This is "are `a` and `b` within `epsilon` of each other?" Choosing the right `epsilon` is the catch.

### Absolute vs Relative Tolerance

The above is **absolute tolerance**. It works when:

- The expected magnitude of `a` and `b` is known.
- `epsilon` is chosen accordingly.

It fails when:

- `a` and `b` are very large or very small.
- For very large values (e.g., `1e20`), the gap between adjacent floats is also large (`~1e13`), so `epsilon = 1e-7` is meaningless — the values either compare bit-equal or differ by far more than epsilon.
- For very small values, `epsilon = 1e-7` may be much larger than both operands, treating them all as equal.

**Relative tolerance** scales with the magnitude:

```c
bool nearly_equal_relative(float a, float b, float epsilon) {
    float diff = fabs(a - b);
    float largest = fmax(fabs(a), fabs(b));
    return diff <= largest * epsilon;
}
```

`epsilon` is now a fraction (e.g., `1e-6`). The comparison passes if `a` and `b` differ by less than `1e-6` *of their magnitude*. This works across magnitudes.

A combined approach handles small values better:

```c
bool nearly_equal_robust(float a, float b, float rel_tol, float abs_tol) {
    float diff = fabs(a - b);
    if (diff <= abs_tol) return true;   // useful for values near zero
    return diff <= fmax(fabs(a), fabs(b)) * rel_tol;
}
```

This is the form used by serious numerical libraries (NumPy's `isclose`, Python's `math.isclose`).

### Choosing Epsilon

Some rules of thumb:

- For `float`, `epsilon = 1e-6` (relative) or `1e-7 × max_magnitude` is reasonable.
- For `double`, `epsilon = 1e-12` (relative) is reasonable for everyday work; tighter values for high-precision needs.
- The right epsilon depends on **how much accumulated error your computation might have**. A long chain of operations needs a larger epsilon than a single operation.

There is no universal "correct" epsilon. It depends on the problem. The serious answer: estimate the accumulated rounding error of your computation and choose epsilon accordingly.

---

## ULP-Based Comparison

A more rigorous comparison uses **ULP (Unit in the Last Place)**: the gap between adjacent representable floats.

Near 1.0, one ULP is about `1.19 × 10^-7` (= `FLT_EPSILON`). Near `1e20`, one ULP is about `1e13`. The ULP scales with magnitude automatically.

Two floats are "N ULPs apart" if there are N representable floats between them (or N-1, depending on convention). Comparing in ULPs gives a measure of "how different are these two floats *in terms of the format's own resolution*."

The trick: **the bit-pattern integer difference between two positive floats is exactly the ULP difference**. The IEEE-754 layout was deliberately chosen to make this true: positive floats sort by bit pattern (`05-the-exponent-field-and-bias.md`).

```c
#include <stdint.h>
#include <string.h>

int32_t float_ulp_diff(float a, float b) {
    int32_t ai, bi;
    memcpy(&ai, &a, sizeof(a));
    memcpy(&bi, &b, sizeof(b));
    return (ai < bi) ? (bi - ai) : (ai - bi);
}

bool nearly_equal_ulp(float a, float b, int32_t max_ulps) {
    // Assumes both are positive and not NaN/Inf. Real code needs sign handling.
    return float_ulp_diff(a, b) <= max_ulps;
}
```

`max_ulps = 1` means "they are exactly the same or adjacent representable floats." `max_ulps = 100` means "they are within 100 representable values of each other," which gives a 100-ULP-wide tolerance band that automatically scales with magnitude.

This is the strictest and most rigorous comparison. Use it when you need to assert two computations produced "essentially the same" answer.

> Note: the simple integer difference works for two positive floats. For negative or zero-crossing comparisons, the IEEE-754 sign-magnitude representation makes the bit-level integer comparison inverted — you need to transform negative bits to a sign-magnitude-comparable form. A common trick:
>
> ```c
> int32_t bits_to_sortable(int32_t bits) {
>     return (bits < 0) ? (0x80000000 - bits) : bits;
> }
> ```
>
> The result is monotonically ordered by float value.

---

## Sorting Floats Without Floating-Point Comparison

Because positive floats sort by bit pattern when interpreted as unsigned integers, and a small transformation handles negatives, **you can sort floats using integer comparison**. This is sometimes faster than the float comparator, and it has a useful side effect: NaN values sort to one end (because NaN bit patterns have the largest exponent value and a nonzero mantissa, they appear at the high end of unsigned-int ordering).

This is a niche trick. For most code, use `qsort` with a float comparator that explicitly handles NaN.

---

## NaN: The Comparison That Always Fails

```c
float n = NAN;
n == n        // false
n != n        // true
n <  1.0      // false
n >  1.0      // false
n <= 1.0      // false
n >= 1.0      // false
```

Every comparison involving NaN (except `!=`) returns false. This means:

- `if (x <= 1.0)` does *not* enter the branch when `x` is NaN. You have to test `isnan(x)` separately.
- Sorting an array with NaN values using `<` produces unpredictable order — NaN compares equal to nothing.
- Searching `min` or `max` with `if (val < current_min)` misses NaN values.

The standard `qsort` from C, with a comparator like `a - b`, will misbehave with NaN. Real code that handles NaN:

```c
int compare_floats(const void *pa, const void *pb) {
    float a = *(const float *)pa;
    float b = *(const float *)pb;
    if (isnan(a) && isnan(b)) return 0;
    if (isnan(a)) return 1;     // NaN sorts to end
    if (isnan(b)) return -1;
    if (a < b) return -1;
    if (a > b) return 1;
    return 0;
}
```

---

## The Comparison Table

For comparing floats `a` and `b`:

| What you want to check       | Correct C expression                                          |
|------------------------------|---------------------------------------------------------------|
| Exact equality (rarely)      | `a == b`                                                      |
| Exact zero                   | `a == 0.0f` (works even though there are +0 and -0)           |
| Approximate equality (abs)   | `fabs(a - b) < epsilon`                                       |
| Approximate equality (rel)   | `fabs(a - b) <= fmax(fabs(a), fabs(b)) * epsilon`             |
| Approximate equality (ULP)   | bit-pattern difference ≤ max_ulps                             |
| Less than                    | `a < b` (false if either is NaN)                              |
| Less than or NaN-safe        | `!isnan(a) && !isnan(b) && a < b`                             |
| Is NaN                       | `isnan(a)`                                                    |
| Is finite                    | `isfinite(a)` (false for NaN and ±Inf)                        |
| Sign                         | `signbit(a)`                                                  |

---

## The `volatile` Comparison Trick That Doesn't Work

You may see code like:

```c
volatile float x = compute();
if (x == 0.5f) { ... }
```

The `volatile` is supposed to prevent the compiler from constant-folding `x` to a different precision. This is a real concern on x86 with the historical 80-bit FPU, where intermediate computations could be 80-bit but stored as 32-bit. On modern x86-64 with SSE/AVX, all floating-point is done in 32-bit or 64-bit registers; the `volatile` is no longer needed.

If your numerical code depends on `volatile` for correctness, you have a deeper problem. Investigate.

---

## Exercises

**Exercise 2.11.1** — Run a small program that computes `(0.1 + 0.2) == 0.3` and prints the result. Then compute it with `fabs((0.1 + 0.2) - 0.3) < 1e-9` and print. Compare.

**Exercise 2.11.2** — Implement `nearly_equal_relative(double a, double b, double epsilon)`. Test it on:

```
(1.0, 1.0 + 1e-10)        with epsilon = 1e-6 → should be true
(1.0, 1.0 + 1e-5)         with epsilon = 1e-6 → should be false
(1e20, 1e20 + 1e10)        with epsilon = 1e-6 → should be true
(1e-20, 1e-20 + 1e-30)     with epsilon = 1e-6 → should be true
```

**Exercise 2.11.3** — Why does `fabs(a - b) < epsilon` fail when `a` and `b` are both very large? Construct a concrete example where two `float`s differ by 1 ULP (essentially equal in representation) but their absolute difference is much larger than any reasonable epsilon.

**Exercise 2.11.4** — Implement a NaN-safe comparator for `qsort` on doubles. Verify on the array `{NAN, 1.0, NAN, 2.0, 3.0}` — confirm that NaN values sort to the end and the rest are in ascending order.

**Exercise 2.11.5** — Write a function `int float_ulp_diff_signed(float a, float b)` that returns the ULP difference of any two floats, handling both signs. Use the sign-aware bit-pattern transformation. Test on (1.0, 1.0 + 1 ULP), (-1.0, -1.0 - 1 ULP), and (0.0, smallest positive float).

**Exercise 2.11.6** — Sort the array `{0.1, 0.2, 0.3, 0.1 + 0.2, NAN, -0.0, 0.0, -INFINITY, INFINITY}` with a robust comparator. State the resulting order. Note whether `0.1 + 0.2` lands before or after `0.3`.

---

Next: `12-double-vs-float-layout.md` — the 64-bit `double` layout, the practical implications, and the rare uses of `long double`.
