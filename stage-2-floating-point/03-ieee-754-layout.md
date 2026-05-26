# 2.03 — IEEE-754 Layout

## The Problem This File Solves

We now know what fields a binary floating-point format needs: sign, exponent, significand. This file shows the **exact** bit layout for IEEE-754 single-precision (`float`, 32 bits) and the field boundaries you must memorize. The next several files explain each field; here we establish the geography.

---

## The 32-bit `float` Layout

```
Bit:  31  30 29 28 27 26 25 24 23   22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
      ┌──┬───────────────────────┬────────────────────────────────────────────────────────────────────┐
      │ S │       Exponent E      │                          Mantissa M                                │
      │   │       (8 bits)        │                          (23 bits)                                 │
      └──┴───────────────────────┴────────────────────────────────────────────────────────────────────┘
       └ bit 31 = sign bit
            └ bits 30..23 = exponent field (biased, see file 05)
                                  └ bits 22..0 = mantissa field (fractional bits, see file 06)
```

Three fields, totaling 32 bits exactly:

| Field    | Bit positions | Width  | Purpose                                              |
|----------|---------------|--------|------------------------------------------------------|
| Sign S   | bit 31        | 1 bit  | 0 = positive, 1 = negative                           |
| Exponent E | bits 30–23  | 8 bits | Biased exponent; actual exponent = E - 127           |
| Mantissa M | bits 22–0   | 23 bits| Fractional bits; the leading 1 is implicit (not stored) |

The total: 1 + 8 + 23 = 32 bits. No bits are wasted; no bits are padding.

The value, for the "normal" case (we will define the exceptional cases in files `08` and `09`):

```
value = (-1)^S × 1.M × 2^(E - 127)
```

Where:
- `1.M` is the mantissa with an implicit `1.` prepended, giving 24 bits of significand precision.
- `E - 127` is the actual exponent (the `127` is the *bias*; we explain why in `05`).

---

## Why This Specific Layout

Three choices the standard makes that are worth noting upfront.

### 1. Sign Bit at the Top

The sign bit is bit 31 (the MSB). This means **the float's bit pattern, interpreted as a 32-bit signed integer, has the same sign** as the float: positive floats have MSB 0, negative floats have MSB 1. This makes some sign-related operations trivial (test bit 31 to check sign).

### 2. Exponent Above Mantissa

The exponent occupies the high-order bits below the sign; the mantissa occupies the low-order bits. This is a deliberate choice that enables a powerful property:

> **For two positive floats, the integer comparison of their bit patterns gives the same ordering as the floating-point comparison.**

If you take two positive `float`s, view them as `uint32_t`s, and compare with `<`, you get the same answer as comparing them as floats. This works because: larger exponent → larger float, and the exponent is in the higher bits. The mantissa breaks ties between same-exponent values, and the mantissa is in the lower bits.

For negative floats, the comparison is reversed (more-negative floats have larger bit patterns when interpreted as unsigned integers). A simple sign-aware transformation can normalize this, enabling integer-comparison-based sorting of floats. We will mention this again in `11-float-comparison-traps.md`.

### 3. Biased Exponent

The exponent field is stored as an **unsigned integer** with a bias of 127 added. To recover the actual exponent, subtract 127. So:

- Stored exponent `0` → actual exponent `-127` (but this is reserved for denormals; see `09`).
- Stored exponent `127` → actual exponent `0`.
- Stored exponent `254` → actual exponent `+127`.
- Stored exponent `255` → reserved for infinity and NaN (see `08`).

This is biased representation (sometimes called "excess-127"), and it is chosen rather than two's complement specifically so the integer-comparison trick from the previous point works. Two's complement exponents would have negative exponents represented with high bits set, breaking the ordering.

Details in `05-the-exponent-field-and-bias.md`.

---

## A Worked Bit Layout

The value `1.0` in IEEE-754:

```
+1.0 × 2⁰ = (-1)^0 × 1.0 × 2^(127 - 127)

S = 0          (positive)
E = 127        (binary 01111111; actual exponent 0)
M = 0...0      (all 23 zeros; the mantissa is exactly 1.0)
```

Bit pattern:

```
Bit:  31  30 29 28 27 26 25 24 23   22 ............ 0
       0   0  1  1  1  1  1  1  1    0 0 0 0 ... 0 0

Hex: 0x3F800000
```

The value `2.0`:

```
+2.0 × 2¹ = (-1)^0 × 1.0 × 2^(128 - 127)

S = 0
E = 128 (binary 10000000)
M = 0...0

Bit pattern:
0 10000000 00000000000000000000000

Hex: 0x40000000
```

The value `-1.0`:

```
S = 1 (negative)
E = 127
M = 0...0

Bit pattern:
1 01111111 00000000000000000000000

Hex: 0xBF800000
```

Notice: `-1.0` is `+1.0` with the sign bit flipped. The exponent and mantissa are identical. The two values differ only in bit 31.

---

## Byte Layout in Memory

A `float` is 4 bytes. On a little-endian machine (x86-64), the bytes are stored in reverse order from the bit layout:

Value `1.0` (hex `0x3F800000`), little-endian layout at address `0x1000`:

```
Address    Byte
0x1000     0x00     ← LSB of the float
0x1001     0x00
0x1002     0x80
0x1003     0x3F     ← MSB; sign bit and high exponent bits
```

On a big-endian machine, the bytes are in their natural order:

```
Address    Byte
0x1000     0x3F
0x1001     0x80
0x1002     0x00
0x1003     0x00
```

The bit layout is **the same** in both cases — IEEE-754 specifies the format, not the byte order. Endianness only affects how the 4 bytes are laid out in memory.

---

## Visualizing the Three Fields

A useful exercise: write out a few well-known `float` values and notice the patterns:

```
Value         Hex         S  E (decimal)  M (binary, 23 bits)
+0.0          0x00000000  0  0            00000000000000000000000
-0.0          0x80000000  1  0            00000000000000000000000
+1.0          0x3F800000  0  127          00000000000000000000000
-1.0          0xBF800000  1  127          00000000000000000000000
+2.0          0x40000000  0  128          00000000000000000000000
+0.5          0x3F000000  0  126          00000000000000000000000
+0.25         0x3E800000  0  125          00000000000000000000000
+3.0          0x40400000  0  128          10000000000000000000000
+0.1          0x3DCCCCCD  0  123          10011001100110011001101
+INFINITY     0x7F800000  0  255          00000000000000000000000
NaN           0x7FC00000  0  255          10000000000000000000000
```

Observations:

- `+0.0` is all zero bits. Zero is the only value with `E == 0` and `M == 0` simultaneously.
- `+1.0` has the mantissa exactly zero (because `1.0 = 1.0 × 2⁰`, and the "1" is the implicit leading bit).
- Powers of 2 have all-zero mantissas. Each power of 2 differs only in the exponent.
- `+0.1` has a complex mantissa pattern with no zeros after a certain point — `0.1` cannot be represented exactly, so the mantissa is the best 23-bit approximation. (We will see this in `10-precision-and-rounding.md`.)
- Special values (infinity, NaN) have `E == 255`. Their mantissas distinguish them. We cover this in `08`.

---

## Why You Should Know This Layout Cold

A surprising fraction of "weird" floating-point behavior becomes obvious once you can mentally see the bit layout:

- Adding two values of very different magnitudes loses precision because the smaller value's mantissa has to be shifted right (to align exponents) before adding, and bits shifted off the end are lost.
- `0.1 + 0.2 != 0.3` because none of `0.1`, `0.2`, or `0.3` is representable exactly, and the rounding errors do not cancel.
- A subtraction of two nearly-equal values produces a result with very few significant bits ("catastrophic cancellation"), because most of the mantissa cancels and the small remainder is normalized to fill the field with low-precision bits.
- The "smallest positive float" depends on whether you allow denormals (file `09`).

These are not pathologies of floating-point — they are direct consequences of the layout.

---

## Exercises

**Exercise 2.3.1** — For each value, fill in the three fields (sign, biased exponent, mantissa) without converting to hex yet. You may use the decoder formula `value = (-1)^S × 1.M × 2^(E-127)` to verify.

```
+1.0
+2.0
+4.0
+0.5
+0.25
+1.5
+3.0
-1.0
```

**Exercise 2.3.2** — Once you have the field values from 2.3.1, assemble the 32 bits, group them into 4 bytes, and write the hex value.

**Exercise 2.3.3** — Given the hex value `0x42280000`, extract the sign, biased exponent, and mantissa fields. Do not decode to a decimal value yet (that's the topic of `07`).

**Exercise 2.3.4** — Why does the IEEE-754 standard put the sign bit at bit 31 (the MSB) rather than bit 0 (the LSB)? Give two reasons.

**Exercise 2.3.5** — On a little-endian machine, you `memcpy` 4 bytes from a network packet into a `float`. The bytes (in memory order) are `0x00 0x00 0x80 0x3F`. What value does the `float` hold? What would the same bytes mean on a big-endian machine?

---

Next: `04-the-sign-bit.md` — the smallest field, with the most peculiar consequence (`+0.0` and `-0.0`).
