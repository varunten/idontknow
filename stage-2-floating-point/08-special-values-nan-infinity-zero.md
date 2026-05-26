# 2.08 — Special Values: NaN, Infinity, Zero

## The Problem This File Solves

IEEE-754 reserves four classes of bit patterns for non-finite or non-numeric values: `+0.0`, `-0.0`, `±Infinity`, and `NaN` (Not a Number). These exist so that arithmetic doesn't have to trap on every overflow or undefined operation; the format extends the real numbers to include "limits" and "errors" that can flow through computations. This file lays out the encodings, the arithmetic rules, and the tests for each.

---

## The Reservation Pattern

The IEEE-754 format reserves the extreme stored-exponent values for non-normal numbers:

| Stored E | Mantissa M | Meaning              |
|----------|------------|----------------------|
| 0        | 0          | `±0.0`               |
| 0        | nonzero    | Denormal (file `09`) |
| 255 (32-bit) / 2047 (64-bit) | 0       | `±Infinity`          |
| 255 / 2047 | nonzero  | NaN                  |

The "normal" range is `E = 1` to `E = 254` (or `1` to `2046` for `double`). Everything else is special.

---

## Zero: `+0.0` and `-0.0`

```
+0.0:  S=0, E=0, M=0   →  0x00000000
-0.0:  S=1, E=0, M=0   →  0x80000000
```

We covered this in `04-the-sign-bit.md`. Recap:

- Both patterns compare equal: `+0.0 == -0.0`.
- They behave differently in some operations: `1.0 / +0.0 = +Inf`, `1.0 / -0.0 = -Inf`.
- `signbit(-0.0)` is true; `(-0.0 < 0)` is false.

You will encounter `-0.0` rarely in practice but should know it exists.

---

## Infinity: `±Inf`

```
+Inf:  S=0, E=255, M=0  →  0x7F800000
-Inf:  S=1, E=255, M=0  →  0xFF800000
```

Infinity is produced by:

1. **Division by zero**: `1.0 / 0.0 = +Inf`, `-1.0 / 0.0 = -Inf`, `1.0 / -0.0 = -Inf`. (Not a runtime exception; the FPU produces infinity by default.)
2. **Overflow**: any operation whose mathematical result exceeds the largest finite float. `FLT_MAX * 2 = +Inf`. `exp(1000)` returns `+Inf` because `e^1000` overflows.
3. **Explicit construction**: `INFINITY` macro from `<math.h>`, `HUGE_VALF`, `HUGE_VAL`.

Arithmetic with infinities follows the limits you would expect:

```
+Inf + finite     = +Inf
+Inf + +Inf       = +Inf
+Inf + -Inf       = NaN     (the limit is indeterminate)
+Inf × +finite    = +Inf
+Inf × -finite    = -Inf
+Inf × 0          = NaN     (indeterminate)
+Inf / +Inf       = NaN
finite / +Inf     = 0
+Inf - +Inf       = NaN
```

The general rule: if the mathematical limit is determined (like `+Inf + 1`), the result is that limit. If the limit is indeterminate (like `+Inf - +Inf` or `0 × Inf`), the result is **NaN**.

Comparisons with infinity work as expected:

```
+Inf > any_finite     = true
-Inf < any_finite     = true
+Inf == +Inf          = true
+Inf > -Inf           = true
```

Test for infinity using `isinf(x)` from `<math.h>`. It returns true for both `+Inf` and `-Inf`. To distinguish, combine with `signbit`.

---

## NaN: Not a Number

```
NaN:   S=any, E=255, M=nonzero  →  e.g., 0x7FC00000
```

NaN is the "error" return value. It is produced by operations that have no mathematically meaningful result:

```
0.0 / 0.0          = NaN
+Inf - +Inf        = NaN
0 × +Inf           = NaN
sqrt(-1.0)         = NaN
log(-1.0)          = NaN
0.0 / 0.0          = NaN
```

There are billions of distinct NaN bit patterns — every nonzero 23-bit mantissa (with `E = 255`) is "a NaN." The standard distinguishes two categories:

- **Quiet NaN (qNaN)**: the high bit of the mantissa is 1 (e.g., mantissa = `100...000`). Most operations produce qNaN by default.
- **Signaling NaN (sNaN)**: the high bit of the mantissa is 0, but the rest is nonzero. Operations on sNaN are supposed to raise an FPU exception, which most software ignores. sNaN is rarely encountered in practice.

The C macro `NAN` produces a qNaN. The function `nan("")` returns a qNaN with a specific payload (used for debugging or to distinguish kinds of NaN in your own code).

### The Unique Property: NaN ≠ NaN

```c
float n = NAN;
n == n            // false!
n != n            // true!
n < 1.0           // false
n > 1.0           // false
n == 1.0          // false
```

**NaN is the only value not equal to itself.** This is by design: NaN means "the result is undefined," and undefined things should not be considered equal to anything, including themselves.

Two consequences:

1. **`x != x` is true if and only if `x` is NaN.** This is a classic NaN test, though it relies on the compiler not optimizing `x != x` to `false` (which it shouldn't, because of NaN). To be safe, use `isnan(x)` from `<math.h>`.

2. **Sorting floats with `<` or `>` is broken if NaN is present**. The standard `qsort` comparator that returns `a < b ? -1 : a > b ? 1 : 0` returns 0 for NaN compared with anything (both `<` and `>` are false), but NaN values are not equal. Your sort will produce inconsistent results. Pre-process to remove NaN, or use a comparator that handles it explicitly.

### NaN Propagation

NaN is contagious. Any operation involving NaN produces NaN:

```
NaN + anything    = NaN
NaN × anything    = NaN
NaN < anything    = false  (and same for >, <=, >=, ==)
NaN != anything   = true   (including NaN != NaN)
```

This makes NaN a useful "sticky error indicator." If your computation produced NaN somewhere along the way, the final result will be NaN, and you can detect the failure at the end rather than checking each intermediate result.

---

## Testing for Special Values

`<math.h>` provides:

| Function     | Returns true for           |
|--------------|----------------------------|
| `isnan(x)`   | NaN                        |
| `isinf(x)`   | `+Inf` or `-Inf`           |
| `isfinite(x)`| Not NaN, not Inf           |
| `isnormal(x)`| Finite, not zero, not denormal |
| `fpclassify(x)` | Returns one of `FP_NAN`, `FP_INFINITE`, `FP_NORMAL`, `FP_SUBNORMAL`, `FP_ZERO` |
| `signbit(x)` | Sign bit is 1              |

Use these. Do **not** rely on tricks like `x != x` for NaN detection — they work, but they invoke implementation-defined optimizer behavior and produce warnings.

```c
float x = compute_something();
if (isnan(x)) {
    fprintf(stderr, "compute_something returned NaN\n");
}
```

---

## Table of Special-Value Arithmetic

The full table is verbose; here are the common cases. Let `a` be any finite positive number.

| Operation      | Result        |
|----------------|---------------|
| `a / 0`        | `+Inf`        |
| `-a / 0`       | `-Inf`        |
| `a / +Inf`     | `+0`          |
| `a × +Inf`     | `+Inf`        |
| `+Inf + +Inf`  | `+Inf`        |
| `+Inf - +Inf`  | `NaN`         |
| `+Inf × 0`     | `NaN`         |
| `+Inf / +Inf`  | `NaN`         |
| `0 / 0`        | `NaN`         |
| `sqrt(-1)`     | `NaN`         |
| `log(-1)`      | `NaN`         |
| `log(0)`       | `-Inf`        |
| `log(+Inf)`    | `+Inf`        |
| `a^0`          | `1`           |
| `0^0`          | `1` (by convention, not mathematically determined) |
| `1^+Inf`       | `1`           |
| `NaN op anything` | `NaN`      |

---

## Why These Conventions Matter

The IEEE-754 special values exist so that long computations do not have to check for errors at every step. The conventions:

- **No traps by default.** Division by zero doesn't crash; it produces infinity. Overflow doesn't crash; it produces infinity. Invalid operations don't crash; they produce NaN.
- **Errors propagate.** NaN flows through everything. If your final answer is NaN, you know something undefined happened somewhere.
- **Limits are honored.** `1 / +Inf == 0` matches the mathematical limit. `+Inf + 1 == +Inf` matches the limit.

This is the alternative to "check every operation for error." For long numerical computations (matrix multiplications, neural network forward passes, scientific simulations), checking after the fact is much more efficient. The cost is that NaN and Inf can hide bugs — if you don't check, you might get a NaN final answer and wonder where it came from. Tools like `feenableexcept(FE_INVALID)` (Linux) can be used to make the FPU trap on invalid operations during debugging.

> **[COMMON MISTAKE]**
>
> Comparing a value to `NaN` with `==`:
> ```c
> if (x == NAN) { ... }       // ALWAYS FALSE — NaN is never equal to anything
> ```
> Use `isnan(x)`. Compilers warn (`-Wfloat-equal`), but the bug is common in older code and in code that defines its own NaN constants.

---

## Exercises

**Exercise 2.8.1** — Compute and predict the result of each, then run a small C program to verify:

```
1.0f / 0.0f
-1.0f / 0.0f
0.0f / 0.0f
INFINITY - INFINITY
INFINITY * 0.0f
INFINITY + 1.0f
INFINITY * INFINITY
0.0f * INFINITY
NAN + 1.0f
NAN == NAN
```

**Exercise 2.8.2** — Write a C function `bool is_nan_or_inf(float x)` using `isnan` and `isinf`. Test it on `1.0`, `-1.0`, `0.0`, `INFINITY`, `-INFINITY`, `NAN`.

**Exercise 2.8.3** — Write the same function without `<math.h>`, using bit manipulation: extract the exponent and mantissa, check whether the exponent is all-ones. Compare to the math.h version's behavior.

**Exercise 2.8.4** — Explain in 3–4 sentences why `NaN != NaN` is true rather than false. What problem would the alternative cause?

**Exercise 2.8.5** — Sort an array `{1.0, NAN, 2.0, NAN, 3.0}` using `qsort` with the natural comparator `(a < b ? -1 : a > b ? 1 : 0)`. Run it. What is the output? Why? How would you fix it?

**Exercise 2.8.6** — A computation produces `Inf` somewhere in the middle and then divides by `Inf`, producing `0`. The bug: an earlier overflow was silently absorbed. How would you detect that the computation passed through `Inf`?

---

Next: `09-denormal-numbers.md` — the small-magnitude exception that fills the gap between zero and the smallest normal float, and the performance cost it carries.
