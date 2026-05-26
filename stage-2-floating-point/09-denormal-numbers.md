# 2.09 — Denormal Numbers

## The Problem This File Solves

The smallest normal positive `float` is `2^-126 ≈ 1.18 × 10^-38`. If your computation produces a value smaller than this — say, `1e-40` — what happens? Without denormals, the answer would round to zero abruptly, losing all the magnitude information at once. With denormals (also called **subnormals**), the format degrades gracefully, sacrificing precision but retaining some representable values below the normal threshold. This file explains the encoding, the gradual-underflow philosophy, and the surprising performance cost.

---

## The Gap Without Denormals

The smallest normal positive `float` has `E = 1`, `M = 0`:

```
1.0 × 2^-126 ≈ 1.175 × 10^-38
```

The next smallest positive `float` (without denormals) would be `+0.0`. There would be a sudden jump from `1.175e-38` to `0`. Numbers in between would round to zero — **underflow**.

This is unpleasant numerically. Suppose a calculation produces `1e-40`. Without denormals:

```
1e-40 → rounds to 0.0
```

Then `1e-40 + 1e-40 = 0`. Two non-zero values added produce zero. That breaks the principle that small values, when summed, accumulate.

With denormals, the format fills the gap between `0` and the smallest normal with values that, while less precise, are non-zero. The transition from "full precision" to "zero" is gradual, not abrupt. This is called **gradual underflow** and is one of the design principles behind IEEE-754.

---

## The Denormal Encoding

A denormal number has:

- `E = 0` (the reserved stored exponent)
- `M ≠ 0`

The decoding rule changes:

- The implicit leading bit becomes **0** instead of 1.
- The actual exponent is **fixed at -126**, not `E - 127 = -127`. (The standard makes this slightly unusual jump to align denormals with the smallest normal.)

So the value of a denormal is:

```
value = (-1)^S × 0.M × 2^-126
      = (-1)^S × (M / 2^23) × 2^-126
```

Where `M` is the mantissa as an unsigned integer.

### Examples

**Smallest denormal:** `M = 1`.

```
0.00000000000000000000001 × 2^-126
= 2^-23 × 2^-126
= 2^-149
≈ 1.401 × 10^-45
```

This is the smallest positive `float` of any kind. It is *much* smaller than the smallest normal float.

**Largest denormal:** `M = 0x7FFFFF` (all 23 mantissa bits set).

```
0.11111111111111111111111 × 2^-126
≈ (1 - 2^-23) × 2^-126
≈ 1.175 × 10^-38 - 1.4e-45
```

Slightly less than the smallest normal. The two ranges (denormal and normal) tile the positive number line without overlap; together they cover `2^-149` to almost `1.0 × 2^-126`.

---

## Precision Degradation

Normal floats have 24 bits of significand precision (23 stored + 1 implicit). Denormals have fewer — the implicit leading bit is now 0, and as you get smaller, more of the mantissa is leading zeros that don't carry information.

Concretely, a denormal with `M = 1` has only 1 bit of significand precision. A denormal with `M = 2^22` (only the top mantissa bit set, half the maximum) has about 1 bit of precision. A denormal closer to the smallest normal has nearly 23 bits.

So denormals provide:

- *More representable values below the normal threshold* than would otherwise exist.
- But each denormal has *less precision* than a normal number.

This is the gradual-underflow tradeoff: keep representability at the cost of precision. As your value approaches zero, the precision degrades smoothly until you finally hit the smallest denormal and then zero.

---

## The Bit Layout

```
                Sign  Exp(8)    Mantissa(23)
+0.0:           0   00000000   00000000000000000000000     (M = 0, E = 0)
smallest denorm:0   00000000   00000000000000000000001     (M = 1)
larger denorm:  0   00000000   10000000000000000000000     (M = 2^22 ≈ 5.88e-39)
largest denorm: 0   00000000   11111111111111111111111     (M = 2^23 - 1)
smallest normal:0   00000001   00000000000000000000000     (M = 0, E = 1)
```

Notice the seamless transition from the largest denormal to the smallest normal: the bit pattern just rolls over.

---

## The Performance Surprise

Denormals are mathematically elegant but **operationally expensive**. Most CPU FPU implementations are optimized for normal floats; denormals are handled by slower microcode or even by trapping to the OS. The penalty:

- **x86 / x86-64**: Operations on denormals can be 10× to 100× slower than on normal floats. The penalty depends on the CPU model and the specific operation.
- **ARM**: Better — some ARM cores handle denormals at full speed, others not.
- **GPUs**: Often flush denormals to zero by default, since GPU workloads tolerate the precision loss.

This is a real performance hazard. A scientific computation that accidentally produces denormals can slow down by orders of magnitude with no visible warning. Common scenarios:

- Filtered signals decaying toward zero in audio processing.
- Iterative computations approaching machine epsilon.
- Probability distributions over very rare events.

### Flush-to-Zero (FTZ) and Denormals-Are-Zero (DAZ)

To avoid the performance penalty, modern FPUs offer two modes:

- **FTZ** (Flush To Zero): when a result *would be* denormal, it is flushed to zero instead.
- **DAZ** (Denormals Are Zero): when an *operand* is denormal, it is treated as zero on input.

Both modes are controlled by the MXCSR register on x86 (and equivalent control registers on other architectures). The C standard does not control them directly; you set them via compiler flags or platform-specific intrinsics.

GCC and Clang: `-ffast-math` enables FTZ/DAZ as part of its broader relaxations. Use with caution — `-ffast-math` also breaks several IEEE-754 guarantees (associativity assumptions, NaN handling).

For a single computation, you can enable FTZ/DAZ on x86 with:

```c
#include <pmmintrin.h>
_MM_SET_FLUSH_ZERO_MODE(_MM_FLUSH_ZERO_ON);
_MM_SET_DENORMALS_ZERO_MODE(_MM_DENORMALS_ZERO_ON);
```

This trades the gradual-underflow guarantee for predictable performance. In audio processing and DSP, where denormal stalls can cause real-time glitches, FTZ/DAZ are standard practice.

> **[COMMON MISTAKE]**
>
> Assuming all floating-point operations have the same cost. They don't — denormals can cause silent 10–100× slowdowns. If your numeric code is mysteriously slow, check for denormals in the data with `fpclassify(x) == FP_SUBNORMAL`.

---

## Subnormal vs Denormal: Terminology

IEEE-754-1985 used the term **denormal**. IEEE-754-2008 renamed it to **subnormal**. Both terms refer to the same thing. Modern C documentation tends to use "subnormal" (`FP_SUBNORMAL` in `<math.h>`). Older C and most informal documentation use "denormal." They are interchangeable.

---

## Testing for Denormals

```c
#include <math.h>

float x = compute_something();
if (fpclassify(x) == FP_SUBNORMAL) {
    // x is a denormal
}
```

Or by hand:

```c
uint32_t bits;
memcpy(&bits, &x, sizeof(x));
uint32_t exponent = (bits >> 23) & 0xFF;
uint32_t mantissa = bits & 0x7FFFFF;
bool is_subnormal = (exponent == 0) && (mantissa != 0);
```

The hand version inspects the exponent field directly. This is what `fpclassify` does internally, plus the check for `E == 255` for NaN/Inf.

---

## Decoding a Denormal by Hand

Take the hex value `0x00000001` (the smallest positive `float`):

```
Sign:     0
Exponent: 00000000 = 0    ← reserved; this is a denormal
Mantissa: 00000000000000000000001 = 1
```

Compute the value:

```
value = (-1)^0 × (1 / 2^23) × 2^-126
      = 2^-23 × 2^-126
      = 2^-149
      ≈ 1.401 × 10^-45
```

The smallest positive `float`. Equivalent to `FLT_TRUE_MIN` from `<float.h>` (note: `FLT_MIN` is the smallest *normal* positive float, which is larger).

Take `0x00400000`:

```
Sign:     0
Exponent: 0
Mantissa: 10000000000000000000000 = 2^22

value = (2^22 / 2^23) × 2^-126
      = 0.5 × 2^-126
      = 2^-127
      ≈ 5.88 × 10^-39
```

A denormal in the middle of the denormal range.

---

## Exercises

**Exercise 2.9.1** — Compute by hand the decimal value of each denormal:

```
0x00000001    (smallest)
0x00000002
0x00400000    (a denormal halfway through the range)
0x007FFFFF    (largest denormal)
```

For the last one, also compute the smallest normal (E=1, M=0). Confirm that the largest denormal is slightly less than the smallest normal.

**Exercise 2.9.2** — Write a C function `int classify_float(float f)` that returns 0 for zero, 1 for subnormal, 2 for normal, 3 for infinity, 4 for NaN. Implement by extracting the exponent and mantissa bits manually.

**Exercise 2.9.3** — A signal processing algorithm has an exponential decay: `y[n] = 0.99 * y[n-1] + input[n]`. If `input` becomes zero and `y` is finite-nonzero, what happens to `y` over time? At what point does `y` enter the denormal range? What performance issue might appear?

**Exercise 2.9.4** — Explain in 2–3 sentences why GPU workloads typically flush denormals to zero, while scientific simulations usually keep them.

**Exercise 2.9.5** — `0x00800000` is the smallest normal float. `0x007FFFFF` is the largest denormal. Compute the *difference* between these two values. Compare to the magnitude of the smallest normal. What does this tell you about how densely the format covers values near `2^-126`?

---

Next: `10-precision-and-rounding.md` — why `0.1 + 0.2 != 0.3`, what "the nearest representable value" really means, and how to estimate floating-point error.
