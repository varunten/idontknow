# 2.00 — Why Integers Are Not Enough

## The Problem This File Solves

Integers can represent any whole number in their range. They cannot represent `1.5`, `0.1`, or any non-integer value. They cannot represent `6.022 × 10²³` (Avogadro's number) or `1.6 × 10⁻¹⁹` (the electron's charge in coulombs) because the values are either too large or too small to fit any reasonable integer type. This file establishes the *requirements* for a representation of real-valued numbers in finite bits, before we examine specific schemes.

---

## Two Things Integers Can't Do

### They Can't Represent Fractions

```
What is the integer value of 1.5?
What is the integer value of 0.1?
What is the integer value of π?
```

None of these has an integer answer. The set of integers is closed under addition, subtraction, and multiplication, but not under division. Dividing 1 by 2 produces 0.5, which is not an integer.

In C, integer division truncates: `1 / 2 == 0`. This is correct integer behavior, but it is not arithmetic on the underlying numbers. To compute `0.5`, you need a different representation.

### They Can't Represent Numbers Outside Their Range

A 64-bit signed integer's maximum is approximately `9.2 × 10¹⁸`. That sounds huge, but it is six orders of magnitude smaller than Avogadro's number (`6.022 × 10²³`), which appears in any first-year chemistry problem. There is no standard integer type that can hold Avogadro's number.

At the other extreme, integers have no way to represent values *smaller* than 1. The smallest positive integer is 1; the next is 2; there is nothing between them. To represent `1.6 × 10⁻¹⁹`, you would have to invent a unit that makes the value an integer when expressed in that unit. That works for specific problems (use femtometers instead of meters), but it doesn't give you a general-purpose number type.

---

## The Requirement: Wide Range *and* Fractional Precision, in Finite Bits

We want a representation that:

1. Spans a very wide range of magnitudes — from at least `10⁻³⁰` to `10³⁰`, ideally further.
2. Allows fractional precision — represent `0.5`, `0.1`, `π`, not just whole numbers.
3. Fits in a fixed number of bits per value (32 or 64 bits, ideally matching natural machine word sizes).
4. Supports the standard arithmetic operations (add, subtract, multiply, divide) efficiently in hardware.

This is the design problem. The IEEE-754 standard, which we will develop in the rest of this stage, is the universal solution.

---

## The Fundamental Tradeoff: Range Versus Precision

You have N bits. You can spend them on representing exact values in a small range, or on representing approximate values in a wide range. **You cannot do both with the same N bits.**

Concretely:

- **Fixed-point** representations (next file) give you a fixed precision over a fixed range. They can be exact within that range. Outside it, they cannot represent values at all.
- **Floating-point** representations give you wide dynamic range — magnitudes from `~10⁻³⁸` to `~10³⁸` for 32-bit floats — by sacrificing exact precision. Most decimal fractions cannot be represented exactly. The error is bounded but always present.

A 64-bit integer has roughly 19 decimal digits of precision and a range of ±9.2 × 10¹⁸. A 64-bit `double` has roughly 16 decimal digits of precision and a range of ±1.8 × 10³⁰⁸. The double's range is twenty orders of magnitude wider; its precision is three decimal digits less. That tradeoff is the heart of floating-point.

> **[WHAT BEGINNERS ASSUME]**
>
> "`float` and `double` are just more flexible numbers. They can hold whatever value I want, the way pencil-and-paper math can."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Floating-point types hold approximations to numbers, drawn from a finite set of representable values that get sparser as the magnitude grows. The value `0.1` is not representable in IEEE-754 at all — the stored value is `0.1000000000000000055511151...`. The bit pattern stores the closest representable number to the requested value. Many of the surprises in floating-point arithmetic — `0.1 + 0.2 != 0.3`, accumulated rounding errors — come from the approximation. They are not bugs in the implementation; they are inherent to representing real numbers in finite bits.

---

## What We Will Build

The rest of Stage 2 derives IEEE-754 from the requirements above. The structure of the derivation:

1. **Fixed-point** (`01`): the simplest fractional representation. Show why its range is too narrow.
2. **Scientific notation in binary** (`02`): borrow the format `significand × 2^exponent` from decimal scientific notation. This solves the range problem.
3. **IEEE-754 layout** (`03`): the actual bit layout — sign, biased exponent, mantissa with implicit leading 1.
4. **Each field in detail** (`04`, `05`, `06`): why each field is the size and encoding it is.
5. **Decoding by hand** (`07`): take a 32-bit hex value, extract the fields, reconstruct the value.
6. **Special values** (`08`): zero, infinity, NaN — patterns that don't fit the standard interpretation.
7. **Denormals** (`09`): the small-magnitude exception.
8. **Precision and rounding** (`10`): why `0.1` is inexact, what "the nearest representable value" means.
9. **Comparison traps** (`11`): why `==` is rarely the right operator for floats.
10. **`double` vs `float`** (`12`): the same format, just wider; the practical implications.

By the end you should be able to take any decimal value, encode it as an IEEE-754 float, write out its 32 bits, and reverse the process.

---

## A Word on Where You'll See Floats

In your programs:

- Anything with a "natural" unit measured in real numbers: distances, angles, weights, money (though money should *not* use floats — use fixed-point or integer cents), times, sensor readings, percentages.
- Graphics (3D positions, colors as fractions, transformations).
- Scientific and engineering computation.
- Machine learning (vectors, gradients, activations).
- Audio and signal processing.

In your CPU:

- A separate set of floating-point registers (xmm0–xmm15 on x86-64) holding `float` or `double` values.
- A floating-point arithmetic unit (FPU) implementing IEEE-754 add, subtract, multiply, divide, square root, comparison.
- Vector instructions (SSE, AVX) that operate on multiple floats at once.

Floats are first-class hardware citizens on every modern CPU. They are not slow (the FPU is as fast as the integer ALU on most operations), and they are not avoidable for any real-valued problem.

---

## Exercises

**Exercise 2.0.1** — List three real-world numbers that cannot be represented as a 64-bit signed integer because they are too large. List three that cannot be represented because they are not whole numbers.

**Exercise 2.0.2** — Suppose you wanted to represent values from `0` to `1` with a precision of `0.001`. How many distinct values would that be? How many bits would you need to store one such value as an integer (multiplied by 1000, then stored)?

**Exercise 2.0.3** — A naive fixed-point representation uses 32 bits, with 16 bits for the integer part and 16 bits for the fractional part. What is the largest positive value it can represent? What is the smallest positive value? Both should be exact, computed by hand.

**Exercise 2.0.4** — Why can't you represent both `0.0001` and `1,000,000.0` exactly in the same 32-bit fixed-point format? Justify with the range and precision constraints.

**Exercise 2.0.5** — Without knowing IEEE-754 yet: speculate on the structure a 32-bit floating-point number might need to store both `1.6e-19` and `6.022e23`. (Hint: think about how decimal scientific notation lets you write both `1.6 × 10⁻¹⁹` and `6.022 × 10²³` in the same notation.)

---

Next: `01-fixed-point-representation.md` — the halfway solution between integers and floats, and the exact reason it isn't enough.
