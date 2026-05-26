# 2.07 — Decoding a Float by Hand

## The Problem This File Solves

You know the IEEE-754 layout and what each field means. Now: do the reverse of construction. Take a real 32-bit hex value, extract the three fields, and compute the decimal value. This exercise is mandatory because it is the only way to confirm you have internalized the format. Whoever can decode a float by hand can also debug floating-point code; whoever can't will misunderstand `printf("%a")` output and `gdb` register dumps.

---

## The Procedure

Given a 32-bit hex value:

1. Convert to 32 binary bits.
2. Split into S (1 bit), E (8 bits), M (23 bits).
3. Compute the sign factor: `(-1)^S`.
4. Compute the actual exponent: `E - 127`.
5. Compute the significand: `1 + (M / 2^23)`. (Or, if you prefer, sum the place values of the set bits and add 1.)
6. Combine: `value = sign × significand × 2^actual_exponent`.

Check for the reserved cases first: if `E == 0`, the number is zero or denormal; if `E == 255`, it's infinity or NaN. Those have their own decoding rules (files `08`, `09`).

---

## Worked Example 1: `0x40490FDB` (π as a `float`)

```
0x40490FDB = 0100 0000 0100 1001 0000 1111 1101 1011
```

Split:

```
Sign:     0
Exponent: 1000 0000   = 128
Mantissa: 100 1001 0000 1111 1101 1011
```

Step 3: sign factor = `(-1)^0 = +1`.

Step 4: actual exponent = `128 - 127 = 1`.

Step 5: significand. The mantissa bits are `100 1001 0000 1111 1101 1011`. Place values from bit 22 down:

```
b22 = 1 → 2^-1  = 0.5
b21 = 0
b20 = 0
b19 = 1 → 2^-4  = 0.0625
b18 = 0
b17 = 0
b16 = 1 → 2^-7  = 0.0078125
b15 = 0
b14 = 0
b13 = 0
b12 = 0
b11 = 1 → 2^-12 = 0.000244140625
b10 = 1 → 2^-13 = 0.0001220703125
b9  = 1 → 2^-14 = 0.00006103515625
b8  = 1 → 2^-15 = 0.000030517578125
b7  = 1 → 2^-16 = 0.0000152587890625
b6  = 1 → 2^-17 = 0.00000762939453125
b5  = 0
b4  = 1 → 2^-19 = 0.0000019073486328125
b3  = 1 → 2^-20 = 0.00000095367431640625
b2  = 0
b1  = 1 → 2^-22 = 0.000000238418579101562...
b0  = 1 → 2^-23 = 0.000000119209289550781...
```

Sum the contributions: `0.5 + 0.0625 + 0.0078125 + ... = 0.57079637...`.

Significand = `1 + 0.57079637... = 1.57079637...`.

Step 6: value = `+1 × 1.57079637... × 2^1 = 3.14159274...`.

Compare to π = `3.14159265358979...`. The float approximates π to about 7 decimal places. The error is `~9 × 10^-8`. This is the limit of single-precision: the next representable float above `3.14159274` is `3.14159298`, and the next below is `3.14159250`. The closest float to π is `3.14159274` — that is what `0x40490FDB` stores.

---

## Worked Example 2: `0xC0490FDB` (-π as a `float`)

Same as the previous, with the sign bit set.

```
0xC0490FDB = 1100 0000 0100 1001 0000 1111 1101 1011

Sign:     1
Exponent: 10000000 = 128
Mantissa: 10010010000111111011011
```

Sign factor = `-1`. Everything else is identical to the previous example.

Value = `-3.14159274...`.

The sign bit is the only difference. This confirms what we said in `04-the-sign-bit.md`: negation is one-bit XOR.

---

## Worked Example 3: `0x42F60000`

```
0x42F60000 = 0100 0010 1111 0110 0000 0000 0000 0000

Sign:     0
Exponent: 10000101 = 133. Actual exponent: 133 - 127 = 6.
Mantissa: 11101100000000000000000
```

Significand:

```
b22 = 1 → 2^-1   = 0.5
b21 = 1 → 2^-2   = 0.25
b20 = 1 → 2^-3   = 0.125
b19 = 0
b18 = 1 → 2^-5   = 0.03125
b17 = 1 → 2^-6   = 0.015625
b16..0 = 0
```

Sum: `0.5 + 0.25 + 0.125 + 0.03125 + 0.015625 = 0.921875`.

Significand: `1 + 0.921875 = 1.921875`.

Value: `+1.921875 × 2^6 = +1.921875 × 64 = 123.0`.

The bit pattern `0x42F60000` is exactly `123.0` as a `float`. Verify: 123 in binary is `1111011`, normalized as `1.111011 × 2^6`. Strip the leading 1: mantissa bits are `111011`, padded to 23: `11101100000000000000000`. That matches.

---

## Worked Example 4: `0x3DCCCCCD` (`0.1` as a `float`)

```
0x3DCCCCCD = 0011 1101 1100 1100 1100 1100 1100 1101

Sign:     0
Exponent: 01111011 = 123. Actual exponent: 123 - 127 = -4.
Mantissa: 10011001100110011001101
```

Significand:

```
b22 = 1 → 0.5
b21 = 0
b20 = 0
b19 = 1 → 0.0625
b18 = 1 → 0.03125
b17 = 0
b16 = 0
b15 = 1 → 0.00390625
b14 = 1 → 0.001953125
b13 = 0
b12 = 0
b11 = 1 → 0.000244140625
b10 = 1 → 0.0001220703125
b9  = 0
b8  = 0
b7  = 1 → 0.0000152587890625
b6  = 1 → 0.00000762939453125
b5  = 0
b4  = 0
b3  = 1 → 0.00000095367431640625
b2  = 1 → 0.000000476837158203125
b1  = 0
b0  = 1 → 0.000000119209289550781...
```

Sum (carefully, by groups): each "1001" pattern contributes a recognizable amount, and the trailing `1101` is the rounded-up correction. The sum works out to approximately `0.60000002384185791`.

Significand: `1.60000002384185791`.

Value: `+1.60000002384185791 × 2^-4 = +0.10000000149011612`.

This is the stored value of `0.1f` on any IEEE-754 compliant system. It is *not* `0.1` exactly. The error is `1.49 × 10^-9`. When you write `float x = 0.1f;`, the compiler stores `0.10000000149011612`, and every operation on `x` proceeds with that value.

---

## Worked Example 5: `0x00000000` (`+0.0`)

```
0x00000000 = 0000 0000 0000 0000 0000 0000 0000 0000

Sign:     0
Exponent: 00000000 = 0  ← reserved value
Mantissa: 0
```

The stored exponent is 0, which is the reserved pattern. With mantissa 0, the value is **zero**. The sign bit is 0, so it is **+0.0**.

`0x80000000` would similarly decode to `-0.0`.

We will handle the non-zero `E = 0` cases (denormals) in `09`.

---

## Worked Example 6: `0x7F800000` (`+Infinity`)

```
0x7F800000 = 0111 1111 1000 0000 0000 0000 0000 0000

Sign:     0
Exponent: 11111111 = 255  ← reserved value
Mantissa: 0
```

The reserved exponent `E = 255` with `M = 0` means infinity. Positive infinity here because the sign bit is 0.

`0xFF800000` would similarly be `-Infinity`.

---

## Worked Example 7: `0x7FC00000` (a NaN)

```
0x7FC00000 = 0111 1111 1100 0000 0000 0000 0000 0000

Sign:     0
Exponent: 11111111 = 255  ← reserved
Mantissa: 10000000000000000000000  (nonzero)
```

Reserved exponent with nonzero mantissa: this is a **NaN** (Not a Number). The specific bit pattern in the mantissa identifies different "kinds" of NaN (quiet NaN, signaling NaN), but for our purposes, any pattern with `E = 255` and `M ≠ 0` is "a NaN."

---

## Procedural Checklist

To decode any `float` hex value:

1. **Write 32 bits.** Each hex digit is 4 bits.
2. **Look at bit 31 (sign).** Set aside the sign factor.
3. **Look at bits 30–23 (exponent).** Read as an unsigned 8-bit integer E.
4. **Check for reserved E:**
   - `E == 0`, mantissa 0 → zero (sign by bit 31).
   - `E == 0`, mantissa nonzero → denormal (file `09`).
   - `E == 255`, mantissa 0 → infinity (sign by bit 31).
   - `E == 255`, mantissa nonzero → NaN.
5. **For normals:** actual exponent = `E - 127`.
6. **Look at bits 22–0 (mantissa).** Compute significand = `1 + (mantissa value / 2^23)`. Or sum the place values of set bits and add 1.
7. **Combine:** `value = sign × significand × 2^(actual exponent)`.

The first few times you do this, it will feel slow. After ten worked examples, you will be able to glance at a hex value and immediately see "exponent is around 130, so magnitude is around 8, mantissa is mostly zero so it's close to 8." That visual fluency is the goal.

---

## Exercises

**Exercise 2.7.1** — Decode each hex value to its decimal `float` value. For each, show your work: sign, stored exponent, actual exponent, mantissa significand, final value.

```
0x3F800000
0x40000000
0x3F000000
0x40400000
0x4048F5C3
0xC1A00000
```

**Exercise 2.7.2** — Decode `0x7F7FFFFF`. (Hint: this is one of the named constants from `<float.h>`.) State which named constant it is.

**Exercise 2.7.3** — Decode `0x00800000`. (Hint: this is the *smallest normal positive* float — the minimum stored exponent and minimum mantissa.) State the decimal value.

**Exercise 2.7.4** — Decode `0x80000000`. (Hint: same field structure as the previous, with one bit different.) State the decimal value.

**Exercise 2.7.5** — Write a C function `void inspect_float(float f)` that prints, in order: the sign bit, the stored exponent, the actual exponent (E - 127), the mantissa bits as a 23-bit binary string, and the value as a decimal. Use `memcpy` to view the float as a `uint32_t`; do not use a union (we will discuss why in file `11` and Stage 9.05 on strict aliasing).

**Exercise 2.7.6** — Take the `float` value `12345.678` (or as close as the format allows). Compute its 32-bit hex representation by hand. (Hint: convert 12345 to binary, then handle the .678 part as a sum of negative powers of 2, then normalize.)

---

Next: `08-special-values-nan-infinity-zero.md` — the reserved encodings, their arithmetic semantics, and when each appears.
