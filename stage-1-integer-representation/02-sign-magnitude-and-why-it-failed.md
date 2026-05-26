# 1.02 — Sign-Magnitude and Why It Failed

## The Problem This File Solves

Sign-magnitude is the most obvious way to encode negative integers in binary. It mirrors how humans write negative numbers: a sign followed by a magnitude. It was used in some early machines (IBM 704, several pre-1970 designs). It was abandoned because two specific failures make it unusable for general-purpose hardware. This file shows both, in detail, so you understand exactly what two's complement had to fix.

---

## The Encoding

In an N-bit sign-magnitude representation:

- Bit N-1 (the MSB) is the **sign bit**: `0` for positive, `1` for negative.
- Bits N-2 down to 0 are the **magnitude**: an unsigned binary number giving the absolute value.

For 8-bit sign-magnitude:

```
Bit:   7   6   5   4   3   2   1   0
       S   m   m   m   m   m   m   m
       │   └─── magnitude (0..127) ──┘
       └── sign: 0 = positive, 1 = negative
```

The range:

- Largest positive: `0111 1111` = +127
- Smallest positive: `0000 0000` = 0
- Smallest negative: `1111 1111` = -127
- "Negative zero": `1000 0000` = -0

That is 256 patterns covering values from -127 to +127. The total count of distinct **values** is 255 (because 0 and -0 are mathematically the same number), not 256. One bit pattern is wasted.

### Examples

```
+5:   0000 0101    (sign 0, magnitude 5)
-5:   1000 0101    (sign 1, magnitude 5)
+0:   0000 0000
-0:   1000 0000    ← duplicate zero
+127: 0111 1111
-127: 1111 1111
```

---

## Failure 1: Two Representations of Zero

The patterns `0000 0000` and `1000 0000` are both interpreted as zero. There is no other value with this property in the encoding — every other value (+5 vs -5, +42 vs -42) gets two distinct patterns differing in just the sign bit, and that distinction is meaningful. But for zero, the sign bit is meaningless.

This breaks any code that tests for zero with a bit comparison:

```c
if (x == 0) { ... }
```

If the hardware's `==` operator is a bit-pattern comparison (which it must be, to be fast), then `+0 == -0` returns *false* — they are different bit patterns. To make `==` semantically correct, the hardware would need a special case: "if both operands have a magnitude of zero, return true regardless of sign bits." That is an extra circuit, slowing down every comparison.

The hardware could instead refuse to ever produce the `-0` pattern, ensuring no `-0` ever exists at runtime. But that requires extra logic in the adder to canonicalize zero — another circuit.

Either way, sign-magnitude pays a hardware cost just to handle zero. Two's complement avoids this entirely: there is exactly one zero pattern.

---

## Failure 2: Addition Does Not Work in Hardware

This is the bigger failure. Try adding `+5 + (-3)` using the unsigned adder:

```
  0000 0101    (+5)
+ 1000 0011    (-3 in sign-magnitude: sign 1, magnitude 3)
  ──────────
  1000 1000    ← unsigned adder produces this pattern

Interpreted as sign-magnitude:  sign 1, magnitude 8 = -8.
The correct answer is +2.
```

The unsigned adder produced `-8`. The correct answer is `+2`. The hardware is wrong.

The reason: the unsigned adder added the bit patterns without understanding that bit 7 has a special meaning. It treated the `1` in bit 7 as a place value of 128 (its unsigned interpretation) and added it into the sum, producing nonsense.

To compute signed addition correctly with sign-magnitude, the CPU needs a circuit that:

1. Checks both sign bits.
2. If both signs match (both positive or both negative): add the magnitudes; the sign of the result is the common sign; overflow into the sign bit indicates overflow.
3. If signs differ: compare magnitudes, subtract the smaller from the larger; the sign of the result is the sign of the larger operand; never overflows.

This is a substantially more complex circuit than unsigned addition. It includes:
- Two sign-bit XOR gates to decide which branch.
- A magnitude comparator.
- Both an adder and a subtractor (since case 3 needs subtraction).
- A multiplexer to choose between addition and subtraction results.
- Logic to determine the result's sign.

Compare to two's complement, where the unsigned adder is the entire signed adder. Sign-magnitude doubles or triples the silicon and the gate delay for signed addition.

> **[WHAT BEGINNERS ASSUME]**
>
> "Negative numbers should obviously be encoded with a sign bit and a magnitude. It's the simplest possible scheme."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Simplest to write, hardest to compute. Sign-magnitude is convenient for humans because it matches how we write negative numbers on paper. But the CPU does not read the encoding; it does arithmetic on bit patterns. Sign-magnitude addition requires a multi-stage decision circuit; two's complement addition is just unsigned addition. The "simplest" encoding to read is one of the most expensive to compute.

---

## Subtraction Has the Same Problem

Subtraction `a - b` is just addition `a + (-b)`. If addition needs a special circuit, so does subtraction — same complexity.

Two's complement gets subtraction free as well: `a - b = a + (twos_complement(b))`, where the two's complement of `b` is computed by inverting the bits and adding 1 (one tiny extra step on top of unsigned addition).

---

## Multiplication Is Also Affected

Multiplication is more involved than addition, but the same principle applies. Multiplying two sign-magnitude numbers requires:

1. Multiply the magnitudes (unsigned multiplication).
2. XOR the sign bits to determine the result's sign.

Two steps, but the second one is trivial. So multiplication is less painful than addition in sign-magnitude — but it is still two operations where two's complement is one, and the two operations must be coordinated.

The fact that multiplication is easier than addition is itself a sign that the encoding is poorly chosen. In a well-designed encoding, the easier-to-define operation should also be the easier-to-implement one.

---

## What Sign-Magnitude Got Right

To be fair: sign-magnitude has one feature two's complement lacks. The range is exactly symmetric: -127 to +127, with both bounds at exactly the same magnitude. Two's complement has -128 to +127 — the minimum is one further than the maximum.

This asymmetry in two's complement causes a real bug: `-INT_MIN` overflows (because `+128` is not representable in `int8_t`, so negating `-128` cannot fit). Sign-magnitude does not have this issue.

But this is a small price compared to the cost of building a separate signed-addition circuit, and modern systems have learned to handle the `INT_MIN` corner case in standard library functions and code-review checklists.

---

## Where Sign-Magnitude Still Appears

Two cases where sign-magnitude survives:

1. **IEEE-754 floating-point** uses a sign-magnitude-like format: one sign bit, an exponent field, and a mantissa. The sign bit is genuinely a flag separate from the magnitude (Stage 2). The same "+0 vs -0" problem appears (and IEEE-754 explicitly defines `+0.0 == -0.0` as true to paper over it).

2. **Binary-coded decimal (BCD)** and some signed BCD formats used in financial software historically used sign-magnitude. Modern hardware mostly does not.

For integer arithmetic in C, you will never see sign-magnitude on a system you actually use. It was tried and abandoned.

---

## Exercises

**Exercise 1.2.1** — Write the 8-bit sign-magnitude representation of each:

```
+1
-1
+42
-42
+127
-127
+0
-0
```

**Exercise 1.2.2** — Compute by hand, using the unsigned adder algorithm (column-by-column binary addition), each of these sign-magnitude additions. State the result the unsigned adder produces and what value it represents under sign-magnitude. Then state the mathematically correct answer.

```
( +5) + ( +3)        = ?
( +5) + ( -3)        = ?
( -5) + ( -3)        = ?
( -5) + ( +3)        = ?
```

(Hint: only the first one will give the correct answer using the unsigned adder. The others demonstrate the failure.)

**Exercise 1.2.3** — Explain in 3–4 sentences why having two representations of zero would slow down a simple test like `if (x == 0)` on hardware. Walk through what the comparison instruction would have to do.

**Exercise 1.2.4** — Draw a block diagram of a "sign-magnitude adder": the components it needs to handle the four sign combinations. Compare to an "unsigned adder," which is one component. Count the components you used.

---

Next: `03-ones-complement-and-why-it-failed.md` — the next historical attempt, which gets closer to working but still has subtle issues.
