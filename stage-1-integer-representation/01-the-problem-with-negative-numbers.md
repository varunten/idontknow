# 1.01 — The Problem with Negative Numbers

## The Problem This File Solves

Unsigned integers were easy: bits map directly to a non-negative number. Now we want to represent negative integers in the same fixed number of bits. This file establishes the problem statement and the requirements any encoding must satisfy. Without this framing, two's complement looks like an arbitrary trick. With it, two's complement is the only sensible answer.

---

## The Naive Attempt

Take an 8-bit byte. Pick a bit pattern for `-5`. Which pattern?

The unsigned encoding of `5` is `0000 0101`. The bit pattern `1111 1011` is the unsigned encoding of `251`. The bit pattern `1000 0101` is the unsigned encoding of `133`. None of these is more obviously `-5` than the others — they are just bit patterns. The number `-5` has no canonical binary form until we *choose* one.

So the question is: **which bit pattern do we agree means `-5`?** Once we have an answer, it has to satisfy the operations we already perform on integers — addition, subtraction, comparison — in a way that produces correct results.

---

## Requirements for a Negative-Number Encoding

Any encoding of negative numbers in N bits must answer four questions. The answers, taken together, determine the encoding.

### 1. Unambiguous Mapping

Every bit pattern must encode exactly one integer, and every representable integer must have exactly one bit pattern. No two integers may share a pattern; no integer may have two patterns.

This is not negotiable. If two patterns both meant `-5`, then `==` would have to perform an arithmetic check rather than a bit comparison, which would be slow and complicate every comparison instruction. Worse, having multiple patterns for one value (like `+0` and `-0`) breaks the assumption that "equal as integers" means "equal as bit patterns."

### 2. Addition Must Use the Same Hardware as Unsigned

This is the requirement that decides everything.

The CPU already has an adder that handles N-bit unsigned addition. It takes two N-bit operands, treats each as an unsigned binary number, and produces an N-bit sum (discarding the carry-out, or storing it in a flag). The adder is a physical circuit — wires and logic gates. Adding signed numbers must use **the same circuit**.

Why? Because we want one instruction — `add` — that works on both signed and unsigned operands without distinction. The CPU has no way to know whether your byte is "signed" or "unsigned" at the hardware level; that distinction lives in your program's intent, not in the bits. If signed addition required a different circuit, the CPU would need separate `add_signed` and `add_unsigned` instructions, the compiler would need to track type information all the way through to instruction selection, and the chip would need twice the adders. Every instruction with a signed/unsigned variant would double — multiplication, comparison, division. The complexity cost is unacceptable.

The constraint: **`a + b` must produce the right answer whether `a` and `b` are interpreted as signed or unsigned**, using exactly the same addition circuit. The interpretation (signed or unsigned) is what your program does with the result, not what the hardware does to compute it.

### 3. The Range Should Cover Roughly Equal Positives and Negatives

With N bits, we have 2^N patterns. We want to split them between negatives and non-negatives. Roughly half each is the natural choice: 2^(N-1) negatives and 2^(N-1) non-negatives. With this split:

- The range is approximately `-2^(N-1)` to `+2^(N-1) - 1`.
- For N = 8: roughly `-128` to `+127`.

(There is a small asymmetry that we will explain in `04-twos-complement.md` — the negative range goes one further than the positive range, because zero takes up one of the "positive" slots.)

### 4. The Sign Must Be Easy to Test

Programs frequently ask "is this number negative?" The hardware (and compilers generating branches) needs a fast way to answer. The cheapest possible answer is: **look at one bit**. If a single bit determines the sign, the hardware can branch on it directly.

This naturally suggests using the MSB as a sign indicator. All viable signed encodings (sign-magnitude, ones' complement, two's complement) make the MSB encode the sign in some way.

---

## Why the Naive "Sign as a Separate Bit" Almost Works

The most obvious encoding: use the MSB as a sign flag (0 = positive, 1 = negative), and the remaining N-1 bits as the magnitude:

```
8-bit "sign-and-magnitude" for +5 and -5:

+5:   0  000 0101    ← sign bit 0, magnitude 5
-5:   1  000 0101    ← sign bit 1, magnitude 5
```

This satisfies requirement 1 (each value has one pattern — almost — see below), requirement 3 (roughly symmetric range), and requirement 4 (the MSB is the sign).

But it fails requirement 2 catastrophically. Try adding `5 + (-5)`:

```
  0000 0101    (+5)
+ 1000 0101    (-5)
  ──────────
  1000 1010    ← interpreted as sign-magnitude: -10. WRONG.
```

The unsigned adder added the two patterns and produced `1000 1010`, which under the sign-magnitude scheme means `-10`. The correct answer is `0`. The hardware adder is wrong; computing the right answer would require checking the signs first, branching to a different path, possibly negating an operand, then re-adding. That is a separate circuit. Failure.

This is the next file's topic in full — sign-magnitude is the first historical attempt, and showing exactly how it fails is the cleanest way to motivate the alternatives.

---

## The Punchline (Preview)

Two's complement, which we will derive in `04-twos-complement.md`, is the unique encoding (up to the symmetric variant) that satisfies all four requirements:

1. Each value has exactly one bit pattern.
2. The unsigned adder produces the correct result for signed operands without modification.
3. The range is symmetric except for one extra negative value.
4. The MSB indicates the sign.

The intervening files (`02-sign-magnitude` and `03-ones-complement`) explain why historically-prior schemes failed. We work through them because the failures sharpen the requirements — by the time you reach `04-twos-complement`, two's complement should not feel clever or surprising; it should feel inevitable.

---

## Hardware Vs Interpretation

The deepest insight in this stage, stated upfront:

> The CPU's adder does not know whether its operands are signed or unsigned. It performs the same N-bit binary addition either way. The interpretation — whether `1000 1010` means `-118` (signed) or `138` (unsigned) — exists in your program's type declarations, not in the bits.

This applies to every operation: addition, subtraction, multiplication, comparison. The hardware has one circuit per operation; the signed-or-unsigned distinction is which result the program decides is "correct." Two's complement is the encoding that makes this work — the same bits, treated as either signed or unsigned, produce results that are consistent under the relevant interpretation.

Keep this in mind through the next three files. The history is a sequence of attempts to make this property hold.

---

## Exercises

**Exercise 1.1.1** — In English, state the four requirements an encoding of signed integers in N bits must satisfy. For each requirement, in one sentence, explain why it matters for hardware or correctness.

**Exercise 1.1.2** — On an 8-bit machine, you have to design an encoding for signed integers. You propose: "use the largest unsigned value, 255, to mean -1; use 254 to mean -2; etc." Write out the encoding table for the values `-3, -2, -1, 0, 1, 2, 3`. Compute `5 + (-3)` using the unsigned adder and check whether the result is `2`. (You are reinventing two's complement here; the point is to feel why it works.)

**Exercise 1.1.3** — Without using a calculator: a hypothetical "naïve sign-magnitude" 4-bit format has bit 3 as the sign and bits 2–0 as the magnitude. List every bit pattern from `0000` to `1111` and the value it represents. Identify the two patterns that both represent zero.

**Exercise 1.1.4** — Why would having two representations of zero break C's `==` operator on integers? Be specific: describe what would happen if you wrote `if (x == 0)` and `x` happened to be the "negative zero" pattern.

---

Next: `02-sign-magnitude-and-why-it-failed.md` — the first attempt, its layout, and its specific failures.
