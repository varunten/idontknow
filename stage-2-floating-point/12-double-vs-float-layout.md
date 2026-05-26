# 2.12 — Double vs Float Layout

## The Problem This File Solves

`double` is the workhorse floating-point type. It uses the same IEEE-754 design as `float`, just with wider fields. This file shows the side-by-side layout, summarizes the practical differences, and notes when `long double` matters (rarely).

---

## `double`: 64-bit IEEE-754 Binary

```
Bit:  63  62 ... 52   51 ............................................. 0
      ┌──┬──────────┬───────────────────────────────────────────────────┐
      │ S │ Exp(11)  │                     Mantissa (52)                  │
      └──┴──────────┴───────────────────────────────────────────────────┘
```

| Field    | Bits | Width  | Notes                                       |
|----------|------|--------|---------------------------------------------|
| Sign S   | bit 63 | 1 bit | Same as float                                |
| Exponent E | bits 62–52 | 11 bits | Biased by 1023; actual = E - 1023 |
| Mantissa M | bits 51–0 | 52 bits | Implicit leading 1; 53 bits significand |

Value (normal range):

```
value = (-1)^S × 1.M × 2^(E - 1023)
```

Where `1.M` is again the implicit-1 plus the 52 stored fractional bits, giving 53 bits of significand precision.

---

## Side-by-Side Comparison

| Property                | `float` (32-bit)   | `double` (64-bit)         |
|-------------------------|---------------------|----------------------------|
| Total bits              | 32                  | 64                         |
| Sign bits               | 1                   | 1                          |
| Exponent bits           | 8                   | 11                         |
| Mantissa bits           | 23                  | 52                         |
| Total significand precision (with implicit 1) | 24 bits | 53 bits |
| Exponent bias           | 127                 | 1023                       |
| Smallest normal positive | `~1.18 × 10⁻³⁸`    | `~2.23 × 10⁻³⁰⁸`           |
| Largest finite positive | `~3.40 × 10³⁸`      | `~1.80 × 10³⁰⁸`            |
| Smallest denormal positive | `~1.40 × 10⁻⁴⁵`  | `~4.94 × 10⁻³²⁴`           |
| Decimal precision (round-trip safe input) | 6 digits | 15 digits |
| Decimal precision (round-trip safe output) | 9 digits | 17 digits |
| Machine epsilon (`FLT/DBL_EPSILON`) | `~1.19 × 10⁻⁷` | `~2.22 × 10⁻¹⁶` |

The structural relationship: `double` has 3 more exponent bits (giving roughly `2^4` more dynamic range orders of magnitude on each side of 0 in base 2, which is about 9 in base 10) and 29 more mantissa bits (giving roughly 9 more decimal digits of precision).

---

## Encoding `+1.0` as Both

`+1.0` as `float`:

```
S = 0, E = 127 (= 0x7F), M = 0
Bits: 0 01111111 00000000000000000000000
Hex: 0x3F800000
```

`+1.0` as `double`:

```
S = 0, E = 1023 (= 0x3FF), M = 0
Bits: 0 01111111111 0000000000000000000000000000000000000000000000000000
Hex: 0x3FF0000000000000
```

The bit patterns differ because the bias differs (127 vs 1023), but the *concept* is identical: stored exponent equals bias, mantissa is zero, value is `1.0 × 2^0 = 1.0`.

---

## When `double` Is Worth the Extra Memory

For numerical code, **always start with `double`**. The reasons:

1. **Same speed.** On modern x86-64, `float` and `double` arithmetic take the same number of cycles for scalar operations. The FPU has both single- and double-precision instructions; both are fast.

2. **More precision.** 15-16 decimal digits is enough for almost any everyday calculation. 7 digits in `float` can be exhausted by a handful of operations.

3. **Wider range.** `double` reaches `10^308`, more than the number of subatomic particles in the observable universe (~10^80). `float` reaches `10^38`, which is sufficient for most physics but limiting for combinatorics.

Use `float` only when:

- **Memory bandwidth is the bottleneck.** Half the size means twice as much data fits in cache, half the bytes transferred over memory channels.
- **SIMD throughput matters.** AVX-512 processes 16 `float`s per instruction or 8 `double`s. If you can use SIMD efficiently and the precision is sufficient, `float` doubles your throughput.
- **The target platform has slow doubles.** Some embedded systems and GPUs are optimized for `float`; `double` may be emulated and far slower.

For typical desktop / server CPU code: use `double`. The "savings" of `float` are usually illusory and the cost in precision is real.

---

## `long double`: A Cautionary Note

The C type `long double` is **implementation-defined**. It can be:

- On x86 / x86-64 with GCC: 80-bit "extended precision" (a holdover from the x87 FPU). Stored as 80 bits but often padded to 128 bits in memory for alignment. ~18 decimal digits of precision.
- On ARM: typically the same as `double` (64-bit).
- On some platforms with software emulation: 128-bit "quad precision" (113 bits of significand). ~33 decimal digits.

> **[IMPLEMENTATION DEFINED]**
>
> `long double` size and precision vary by platform. On x86-64 Linux, it is the 80-bit extended format from x87, stored in 16 bytes (with padding). On Windows x64, it is the same as `double` (64-bit). On ARM64 macOS, it is the same as `double`. Code that depends on `long double` having a specific size or precision is not portable.

For portable code, **avoid `long double`**. Use `double` for most work, and a multi-precision library (MPFR, GMP, `__float128`) when you genuinely need more precision than `double` provides.

The 80-bit extended format is interesting historically: the original 8087 FPU used 80-bit internally and provided "extended precision" as a third floating-point type. The intent was to perform intermediate computations at higher precision than the source-level types to reduce rounding error. SSE/AVX abandoned this approach in favor of strict 32/64-bit operations.

---

## Memory Layout: Endianness Still Applies

`double` is 8 bytes; endianness affects how they are laid out in memory. On little-endian x86-64, the byte at the lowest address holds the LSB of the mantissa; the byte at the highest address holds the sign bit and high exponent bits.

`+1.0` as `double` in memory on little-endian:

```
Address    Byte (hex)
0x1000     0x00     ← LSB
0x1001     0x00
0x1002     0x00
0x1003     0x00
0x1004     0x00
0x1005     0x00
0x1006     0xF0
0x1007     0x3F     ← MSB (sign + high exponent bits)
```

On big-endian, the order reverses. When reading or writing doubles in binary formats (network protocols, file formats), specify endianness explicitly.

---

## Mixed-Precision Arithmetic

In C, when you mix `float` and `double` in an expression, the `float` is converted to `double` first (one of the "usual arithmetic conversions"). All intermediate computation is in `double`. The result is then assigned to whatever target type.

```c
float a = 0.1f;
double b = 0.1;
double c = a + b;     // a is converted to double, then added
```

This means: if you have a mix of `float` data and `double` constants, you may unintentionally pay for `double`-precision computation even though the final result is `float`. To force `float` semantics:

```c
float a = 0.1f;
double b = 0.1;
float c = (float)((float)a + (float)b);   // explicit
```

Most often, the right answer is: stop mixing precisions. Pick one and stick with it.

---

## Bit-Field Extraction for `double`

Same trick as `float`, scaled up:

```c
#include <stdint.h>
#include <string.h>

void inspect_double(double d) {
    uint64_t bits;
    memcpy(&bits, &d, sizeof(d));
    int sign = (bits >> 63) & 1;
    int exponent = (bits >> 52) & 0x7FF;      // 11 bits
    uint64_t mantissa = bits & 0xFFFFFFFFFFFFFULL;  // 52 bits
    int actual_exp = exponent - 1023;
    printf("sign=%d, biased_exp=%d, actual_exp=%d, mantissa=0x%013lX\n",
           sign, exponent, actual_exp, mantissa);
}
```

The masks `0x7FF` (11 bits) and `0xFFFFFFFFFFFFF` (52 bits) match the field widths. Use `uint64_t` for the integer view of a `double`, not `uint32_t`.

---

## Other IEEE-754 Variants

Beyond `float` (binary32) and `double` (binary64), the IEEE-754 standard defines:

- **binary16** (`half`): 16 bits, 1+5+10. Used in ML inference, graphics. Standard in CUDA and in some C compilers (`__fp16` in GCC).
- **bfloat16**: 16 bits, 1+8+7. Same exponent range as `float`, lower precision. Used in deep learning training.
- **binary128** (`quad`): 128 bits, 1+15+112. Software-emulated on most CPUs. Available via `__float128` in GCC/Clang or `_Float128` in newer C standards.

These are specialized formats; you will not see them in everyday C code unless you are working on ML kernels or numerical libraries.

---

## End of Stage 2

You now have a complete picture of IEEE-754 floating-point:

- **Format**: sign, biased exponent, mantissa with implicit leading 1.
- **Encoding**: every real number is rounded to the nearest representable float; the bit pattern stores the approximation.
- **Special values**: zero (two patterns), infinity (signed), NaN (many patterns).
- **Denormals**: gradual underflow at the cost of precision and (often) performance.
- **Rounding**: round-to-nearest-even by default; precision is ~7 decimal digits for `float`, ~15 for `double`.
- **Comparison**: `==` rarely correct; use tolerant comparison or ULP-based comparison.
- **Practical advice**: prefer `double` unless memory or SIMD throughput matters; never use `float` for money.

Stage 3 returns to memory: virtual memory, address spaces, and the segments where your variables, code, and allocations actually live. After Stage 3 you have the substrate needed for pointers in Stage 4.

---

## Exercises

**Exercise 2.12.1** — Encode `+1.0`, `+2.0`, `+0.5`, `+0.1` as `double` and write the 16-digit hex representation of each.

**Exercise 2.12.2** — Write a C function that takes a `double` and prints its three fields (sign, biased exponent, mantissa) using bit manipulation on a `uint64_t` view.

**Exercise 2.12.3** — Compute the smallest positive normal `double` and the largest finite positive `double`. Express both in decimal scientific notation.

**Exercise 2.12.4** — On your system, what is `sizeof(long double)`? Print it. Compute `1.0L + 1e-19L` and compare against `1.0L + 1e-20L`. Does `long double` give you more precision than `double` on your platform?

**Exercise 2.12.5** — A satellite tracking system needs to compute positions in meters across a range from `1e-15` (atomic scale) to `1e+10` (Earth-Sun distance). Can `float` handle this? Can `double`? Justify with the range/precision analysis.

**Exercise 2.12.6** — `double` has 53 bits of significand precision. The largest integer that can be represented exactly in `double` is `2^53 = 9,007,199,254,740,992`. Show by hand that `2^53` and `2^53 + 1` are both representable, but `2^53 + 1 == 2^53 + 2` in `double` (the format cannot distinguish them). What is the smallest positive integer that does *not* survive a round-trip through `double`?

---

This completes Stage 2. Stage 3 begins next.
