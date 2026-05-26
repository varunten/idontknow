# 2.06 — The Mantissa and Implicit Leading One

## The Problem This File Solves

The mantissa field is the largest part of the float and carries the actual numerical content. The clever bit: the leading `1` of the normalized significand is **not stored**. The format saves a bit by exploiting normalization. This file explains the encoding, why the implicit `1.` exists, and what 23 (or 52) bits of mantissa actually buy you in terms of decimal precision.

---

## The Field

For `float` (32-bit): mantissa is bits 22–0, 23 bits wide.

For `double` (64-bit): mantissa is bits 51–0, 52 bits wide.

The mantissa is the *fractional part* of the significand. The full significand is `1.M`, where `M` is the 23-bit (or 52-bit) bit string of the mantissa field. The `1.` is implicit — it is not stored anywhere.

So:

```
significand = 1 + (M / 2^23)     for float
            = 1 + (M / 2^52)     for double
```

Where `M` is the unsigned integer value of the mantissa field.

### Examples

If `M = 0` (all 23 bits zero):

```
significand = 1 + 0 = 1.0
```

If `M = 2^22` (only the highest mantissa bit set):

```
significand = 1 + (2^22 / 2^23) = 1 + 0.5 = 1.5
```

If `M = 2^23 - 1` (all 23 bits set):

```
significand = 1 + ((2^23 - 1) / 2^23) = 2 - 2^-23 ≈ 1.99999988
```

So the significand ranges from `1.0` (inclusive) to almost `2.0` (exclusive). It is always in `[1.0, 2.0)`.

---

## Why the Leading 1 Is Implicit

A normalized binary scientific number has exactly one `1` before the binary point (Stage 2.02):

```
0.0011 × 2^4   →  normalize: shift left twice  →  1.1 × 2^2
1.0  × 2^3     already normalized
```

For every normalized number, the digit before the binary point is `1`. It is *always* `1`. There is no information in storing it — it is determined by the format's choice of normalization.

If you stored 24 mantissa bits and required the high bit to be `1` for normalized numbers, you would always have the high bit be `1` and the remaining 23 bits would carry the actual information. The bit pattern `1_xxxx_xxxx_xxxx_xxxx_xxxx_xxxx` would always start with `1`, wasting one bit.

The IEEE-754 trick: don't store the leading `1`. Use the 23 bits for the *fractional* part. Recover the leading `1` implicitly when decoding. Result: 24 bits of significand precision from 23 bits of storage.

This is called the **hidden bit** or **implicit leading one**. It is one of the cleanest tricks in the standard. It costs nothing (the same number of bit patterns represent the same values) and gains one bit of precision for free.

### The Exception: Subnormals

There is a special case where the implicit leading bit is *not* 1. When the stored exponent is `0` (the reserved value for denormals/subnormals), the implicit leading bit becomes `0` instead. The significand is `0.M` rather than `1.M`. This is what allows the format to represent values smaller than the smallest normal number. We will cover this in `09-denormal-numbers.md`. For now, just know that the implicit-1 rule holds for *normal* numbers.

---

## Bit-by-Bit: What Each Mantissa Bit Contributes

The 23 mantissa bits, from bit 22 (highest) to bit 0 (lowest), have place values that are negative powers of 2:

```
Bit position in M:   22    21    20    ...    1     0
Place value:         2^-1  2^-2  2^-3  ...    2^-22 2^-23
                     0.5   0.25  0.125 ...    ~2e-7 ~1e-7
```

The mantissa value is the sum of `bit × place_value` over all 23 bits, plus the implicit leading 1:

```
significand = 1 + b22 × 2^-1 + b21 × 2^-2 + ... + b1 × 2^-22 + b0 × 2^-23
```

A few examples for visual intuition:

```
M = 100 0000 0000 0000 0000 0000   (only b22 set)
significand = 1 + 2^-1 = 1.5

M = 010 0000 0000 0000 0000 0000   (only b21 set)
significand = 1 + 2^-2 = 1.25

M = 110 0000 0000 0000 0000 0000   (b22 and b21 set)
significand = 1 + 2^-1 + 2^-2 = 1.75
```

This is positional notation in base 2 with the point sitting just before the highest mantissa bit. The mantissa bits, after the implicit `1.`, are the binary digits *after* the binary point.

---

## How Much Precision Does 24 Bits Buy?

A `float` has 24 bits of significand (23 stored + 1 implicit). How many decimal digits does that correspond to?

The relation: `2^N` distinct values in N bits, and one decimal digit needs `log10(10) = log2(10) ≈ 3.32` bits. So 24 bits ≈ `24 / 3.32 ≈ 7.22` decimal digits.

In practice, **`float` is reliable for about 7 significant decimal digits**. The 7th and 8th digits may differ from the mathematically correct value due to rounding.

For `double` (53 bits of significand), the same calculation: `53 / 3.32 ≈ 15.95`. **`double` is reliable for about 15–16 significant decimal digits**.

What does "reliable for N digits" mean precisely? It means: if you write a number in decimal with N digits, convert it to a `float`/`double`, and convert back to decimal, you get the same N digits. Beyond N digits, the round-trip may produce a different result. The C macros `FLT_DIG` and `DBL_DIG` give these values: 6 and 15 respectively (the conservative lower bounds).

---

## Worked Example: Encoding `+6.5` as a 32-bit `float`

Step 1: write in binary.

```
6.5 = 110.1 (binary)
```

The integer part `110` is `6`; the fractional part `.1` is `0.5`. Total `6.5`.

Step 2: normalize.

```
110.1 = 1.101 × 2^2
```

Shift right by 2 to bring the leading `1` just before the binary point; the exponent increases by 2.

Step 3: identify fields.

```
Sign: 0 (positive)
Actual exponent: 2
Stored exponent: 2 + 127 = 129 = 10000001
Mantissa bits (after the implicit 1): 101 followed by 20 zeros
   = 10100000000000000000000
```

Step 4: assemble.

```
Sign | Exponent | Mantissa
  0   10000001   10100000000000000000000

Hex: 0x40D00000
```

Verify by reverse-decoding: `0x40D00000 = 0100 0000 1101 0000 0000 0000 0000 0000`.

- Sign: 0
- E: `10000001` = 129. Actual = 129 - 127 = 2.
- M: `10100000000000000000000`. Significand: `1 + 2^-1 + 2^-3 = 1.625`.
- Value: `+1.625 × 2^2 = 6.5`. ✓

---

## Worked Example: Encoding `+0.1` (Approximately)

`0.1` in binary is a repeating fraction:

```
0.1 = 0.0001100110011001100110011... (binary, repeating "0011" forever)
```

This cannot be represented exactly in any finite bit width. The 32-bit `float` stores the best 24-bit approximation.

Normalize: shift left to get `1.` in front.

```
0.000110011001100110011001100110011...
shift left 4 to get: 1.10011001100110011001100110011... × 2^-4
```

So the actual exponent is `-4`. Stored exponent: `-4 + 127 = 123 = 01111011`.

The mantissa is the bits *after* the leading `1.`:

```
10011001100110011001100   (23 bits; the next bit would round up)
```

After IEEE-754 round-to-nearest-even, the 24th bit gets rounded up, propagating into the 23-bit field:

```
10011001100110011001101
```

So the stored mantissa is `10011001100110011001101 = 0x4CCCCD`.

Assemble:

```
Sign: 0
Exp:  01111011
Mant: 10011001100110011001101

Hex: 0x3DCCCCCD
```

Decoding:

```
significand = 1 + (0x4CCCCD / 2^23)
            = 1 + 5033165 / 8388608
            = 1.60000002384...
value = 1.60000002384 × 2^-4
      = 0.10000000149...
```

The float that "is" `0.1` is actually `0.10000000149011612...`. The error is about `1.5 × 10^-9`, well below the precision of 7 decimal digits. But it is not zero. **This is why `0.1 + 0.2 != 0.3`** — both operands are slightly off, and the sum of the slight errors doesn't equal the slight error of `0.3`.

---

## When the Mantissa Is Zero: Powers of 2

A float with mantissa `M = 0` has significand exactly `1.0`. Combined with any exponent, the value is exactly a power of 2:

```
1.0 × 2^0 = 1.0       (E = 127, M = 0)
1.0 × 2^1 = 2.0       (E = 128, M = 0)
1.0 × 2^2 = 4.0       (E = 129, M = 0)
1.0 × 2^-1 = 0.5      (E = 126, M = 0)
1.0 × 2^10 = 1024.0   (E = 137, M = 0)
```

Powers of 2 are *always* representable exactly in `float`. Same for `double`. This is why algorithms that need exact values (window sizes, hash table sizes) often use powers of 2.

---

## Exercises

**Exercise 2.6.1** — For each value, compute the mantissa M (as 23 bits) by writing the value in binary, normalizing, and stripping the leading `1.`:

```
1.0
1.5
1.75
2.5
3.0
0.75
6.5
```

**Exercise 2.6.2** — Given the mantissa bits `M = 10000000000000000000000` and exponent E = 127, what is the float's value? What if E = 130?

**Exercise 2.6.3** — How many distinct floats are in the range [1.0, 2.0)? (Hint: this range is exactly the values with exponent = 0 in IEEE-754 terms, with all 2^23 mantissa values.)

**Exercise 2.6.4** — Compute by hand the largest float that has integer value. (Hint: with 24 bits of significand, you can represent integers up to 2^24 exactly. Beyond that, gaps appear.)

**Exercise 2.6.5** — Why does the mantissa for `+0.1` have a repeating pattern that ends with a different bit (`...01101`) than the pure repeating-binary expansion (`...01100`)? Explain the rounding step.

**Exercise 2.6.6** — How many bits of mantissa does `double` have, including the implicit leading 1? How many decimal digits of precision does that give?

---

Next: `07-decoding-a-float-by-hand.md` — taking a real hex value and reconstructing the decimal value by extracting each field manually.
