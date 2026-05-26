# 1.03 — Ones' Complement and Why It Failed

## The Problem This File Solves

Ones' complement was the historical successor to sign-magnitude. It comes much closer to working — the unsigned adder almost gives the right answer — but a residual correction step is required, and the encoding still has two zeros. This file shows the encoding, demonstrates why it almost works, and explains why almost wasn't good enough.

---

## The Encoding

To negate a number in ones' complement, **flip every bit**. That's it.

```
+5:    0000 0101
-5:    1111 1010    (every bit flipped)

+1:    0000 0001
-1:    1111 1110

+0:    0000 0000
-0:    1111 1111    ← all ones is also zero
```

In N-bit ones' complement:

- The MSB still indicates sign (0 = positive, 1 = negative), because flipping the MSB of a non-negative value gives 1.
- The range is `-(2^(N-1) - 1)` to `+(2^(N-1) - 1)`. For 8 bits: -127 to +127. Same range as sign-magnitude.
- There are still **two representations of zero**: `0000 0000` and `1111 1111`.

So zero is no better here than in sign-magnitude — same problem, different bit pattern for negative zero.

---

## Why Addition Almost Works

Try the same `+5 + (-3)` we did in the previous file, this time with ones' complement:

```
  +5:  0000 0101
  -3:  1111 1100   (ones' complement of 0000 0011: flip every bit)
       ──────────
       1 0000 0001   ← carry-out of 1, result is 0000 0001
```

The unsigned adder produced `0000 0001` with a carry-out of `1`. If we interpret the 8-bit result `0000 0001` as ones' complement, that's `+1`. The correct answer is `+2`.

We are off by one. But notice the carry-out. The rule of ones' complement addition is:

> **If the addition produces a carry-out, add 1 to the result.**

This is called the **end-around carry**. Applying it:

```
0000 0001 + 0000 0001 = 0000 0010 = +2  ✓
```

Now we get the right answer. Let's verify with another case, `(-5) + (-3)`:

```
  -5:  1111 1010
  -3:  1111 1100
       ──────────
       1 1111 0110   ← carry-out of 1, result is 1111 0110

End-around carry: add 1.
1111 0110 + 0000 0001 = 1111 0111

Interpret as ones' complement: this is the negation of 0000 1000 = 8.
So the value is -8.  ✓
```

Correct again. The pattern works.

But it requires an extra step the unsigned adder does not do natively. That extra step — adding the carry-out back into the LSB — is the failure.

---

## Why the End-Around Carry Is a Real Cost

You might think "adding 1 isn't a big deal — it's just one more cycle." In hardware, it is bigger than it sounds.

A standard ripple-carry adder takes some number of gate delays to propagate the carry through all N bits. Adding 1 to the result requires running the adder again, doubling the latency. A faster adder uses carry-lookahead logic, but ones' complement still requires the lookahead circuit to handle the wrap-around case — feeding the carry-out back into the carry-in for the LSB while the addition is still completing. This is a closed loop, and closed loops in combinational logic require special handling (either a separate pass or a more elaborate prefix structure).

The result: ones' complement addition is slower than two's complement addition. The carry-out always has to be checked and folded in, even when it is zero. The hardware needs to know whether to add 1 or not, which requires inspecting the carry signal at the end.

> **[WHAT BEGINNERS ASSUME]**
>
> "End-around carry is just one extra step; it's not a real problem."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Every signed addition pays the cost. The carry-out feeds back into the carry-in, creating a logical loop that must either be unrolled (two adder passes, doubling latency) or implemented with a more complex single-pass adder. Two's complement eliminates this loop entirely: the carry-out is discarded, the addition is done. Hardware engineers care a lot about the difference between "one extra step every time" and "no extra step ever." On a high-frequency CPU, even a few extra picoseconds per addition matters across billions of operations.

---

## The Two-Zeros Problem Remains

```
+0:    0000 0000
-0:    1111 1111
```

Same situation as sign-magnitude: two distinct bit patterns both meaning zero. Same problems:

- `+0 == -0` is false at the bit level, so equality testing needs a special case.
- Any operation that produces zero might produce either pattern, depending on the operands.

To make zero-handling consistent, the hardware would need to either canonicalize zero at every operation (rewriting `-0` to `+0`) or special-case zero in every comparison. Either route adds cost.

---

## Where Ones' Complement Was Used

Real machines that used ones' complement: the UNIVAC 1100 series, the CDC 6600, the PDP-1. These were research and high-end systems in the 1960s and early 1970s.

By the mid-1970s, the industry had standardized on two's complement. Today, you will not encounter ones' complement signed integers in any commercial CPU. The C standard (until C23) permitted ones' complement implementations theoretically, but no such implementation existed in practice for decades. C23 finally mandates two's complement, ending the ambiguity in the standard.

You will, however, still encounter the term "ones' complement" because:

1. The internet checksum algorithm used in IP, TCP, and UDP is computed as a ones' complement sum — added back as if it were ones' complement arithmetic. This is a deliberate property of the algorithm, not because the host uses ones' complement; the checksum is computed in software.

2. The C bitwise NOT operator (`~`) computes exactly the ones' complement of its operand. The name persists even though signed arithmetic does not use the encoding.

So `~x` is the bitwise complement, and the term "ones' complement" survives in the name. The encoding itself does not.

---

## Comparing the Three Encodings So Far

| Property                            | Sign-magnitude | Ones' complement | Two's complement |
|-------------------------------------|----------------|-------------------|-------------------|
| Two representations of zero         | Yes            | Yes               | No                |
| Hardware addition = unsigned add    | No             | No (needs end-around carry) | **Yes** |
| Range (8-bit)                       | -127 to +127   | -127 to +127      | -128 to +127      |
| Negation algorithm                  | Flip MSB       | Flip all bits     | Flip all bits, then add 1 |

Two's complement wins on the two requirements that matter for hardware: one zero, and identical addition to unsigned. The cost is a one-step-more-complex negation (flip and +1) and a one-off asymmetric range. That trade is overwhelmingly worth it. The next file derives two's complement from first principles.

---

## Exercises

**Exercise 1.3.1** — For each value, write its 8-bit ones' complement representation:

```
+1
-1
+5
-5
+0
-0
+127
-127
```

**Exercise 1.3.2** — Compute `(-7) + (+10)` in 8-bit ones' complement by hand. Show the unsigned adder result, identify the carry-out, apply the end-around carry, and check the final answer.

**Exercise 1.3.3** — Compute `(+3) + (-4)` in 8-bit ones' complement. Note: the carry-out is zero in this case. Confirm that the unsigned adder result (without end-around carry) is already correct.

**Exercise 1.3.4** — Suppose you are designing a chip and want to support both signed and unsigned addition. Sketch (in words or in a block diagram) the difference between the circuit needed for ones'-complement support and the circuit needed for two's-complement support. Focus on the carry path.

**Exercise 1.3.5** — Look up the internet checksum algorithm (RFC 1071 is the canonical reference). It uses ones' complement arithmetic. Explain in 2–3 sentences why the algorithm uses ones' complement when the host CPU uses two's complement.

---

Next: `04-twos-complement.md` — the derivation from first principles, why it works, and why the asymmetric range exists.
