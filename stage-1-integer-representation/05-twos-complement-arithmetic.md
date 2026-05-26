# 1.05 — Two's Complement Arithmetic

## The Problem This File Solves

You know what two's complement is. Now: walk through the arithmetic. Confirm bit-by-bit that addition, subtraction, and multiplication produce correct results for signed operands using the same circuit as unsigned. Once you have done this manually, the claim "the hardware does not know whether your data is signed" stops being abstract.

---

## Binary Addition: The Rules

Add two N-bit binary numbers bit-by-bit from the LSB to the MSB, propagating a carry. The per-bit rule:

```
a   b   carry_in    sum   carry_out
0   0   0           0     0
0   0   1           1     0
0   1   0           1     0
0   1   1           0     1
1   0   0           1     0
1   0   1           0     1
1   1   0           0     1
1   1   1           1     1
```

The sum bit is `a XOR b XOR carry_in`. The carry-out is the majority of the three inputs: `(a AND b) OR (a AND carry_in) OR (b AND carry_in)`.

These are the two boolean functions of a **full adder**, which is one of the most fundamental circuits in any CPU.

---

## Worked Addition: `+7 + (-3)` as `int8_t`

`+7` is `0000 0111`. `-3` in two's complement: flip `0000 0011` to `1111 1100`, add 1 to get `1111 1101`.

```
Bit position:   7   6   5   4   3   2   1   0
a (=+7):        0   0   0   0   0   1   1   1
b (=-3):        1   1   1   1   1   1   0   1

Adding column by column, right to left:

Bit 0: 1 + 1 = 10. Sum = 0, carry = 1.
Bit 1: 1 + 0 + 1 (carry) = 10. Sum = 0, carry = 1.
Bit 2: 1 + 1 + 1 = 11. Sum = 1, carry = 1.
Bit 3: 0 + 1 + 1 = 10. Sum = 0, carry = 1.
Bit 4: 0 + 1 + 1 = 10. Sum = 0, carry = 1.
Bit 5: 0 + 1 + 1 = 10. Sum = 0, carry = 1.
Bit 6: 0 + 1 + 1 = 10. Sum = 0, carry = 1.
Bit 7: 0 + 1 + 1 = 10. Sum = 0, carry = 1.

Result bits (from MSB to LSB): 0000 0100
Carry-out: 1 (discarded — the 9th bit doesn't exist in an 8-bit register).
```

Result: `0000 0100` = 4. Correct: `7 + (-3) = 4`. The unsigned adder did the work; the carry-out was discarded; the result is the right signed value.

---

## Worked Addition: `(-5) + (-3)` as `int8_t`

`-5` is `1111 1011`. `-3` is `1111 1101`.

```
Bit position:   7   6   5   4   3   2   1   0
a (=-5):        1   1   1   1   1   0   1   1
b (=-3):        1   1   1   1   1   1   0   1

Bit 0: 1 + 1 = 10. Sum = 0, carry = 1.
Bit 1: 1 + 0 + 1 = 10. Sum = 0, carry = 1.
Bit 2: 0 + 1 + 1 = 10. Sum = 0, carry = 1.
Bit 3: 1 + 1 + 1 = 11. Sum = 1, carry = 1.
Bit 4: 1 + 1 + 1 = 11. Sum = 1, carry = 1.
Bit 5: 1 + 1 + 1 = 11. Sum = 1, carry = 1.
Bit 6: 1 + 1 + 1 = 11. Sum = 1, carry = 1.
Bit 7: 1 + 1 + 1 = 11. Sum = 1, carry = 1.

Result bits: 1111 1000.
Carry-out: 1 (discarded).
```

Result: `1111 1000`. Interpret as `int8_t`:

```
1111 1000 = -128 + 64 + 32 + 16 + 8 = -8
```

Correct: `(-5) + (-3) = -8`. Notice that two negative operands produce a negative result, and the carry-out (which is always 1 when both operands have their MSB set) is correctly discarded. The 9th bit would have been the "real" sign of the mathematical sum, but in N-bit arithmetic, the MSB of the N-bit result is what we use, and it correctly tells us the sign.

---

## Subtraction Via Negation

Subtraction `a - b` is implemented as `a + (-b)` where `-b` is the two's complement of `b`. The CPU has dedicated subtraction instructions (`sub`), but internally they often work this way: compute the bitwise NOT of `b`, set the carry-in to 1, and run the adder. The result is `a + (NOT b) + 1 = a + (-b) = a - b`.

Example: `5 - 3` as `int8_t`.

```
b = 3 = 0000 0011
NOT b = 1111 1100
(carry-in 1)

  a:        0000 0101
+ NOT b:    1111 1100
+ carry-in: 1
            ──────────
            1 0000 0010

Result: 0000 0010 = 2. ✓
Carry-out: 1 (discarded).
```

This is one of the cleanest results of two's complement: subtraction is free. The same adder, with one input pre-inverted and the carry-in set to 1, performs subtraction. Hardware that supports addition automatically supports subtraction with one extra NOT gate at the second operand and a 1 wired to the carry-in.

---

## Detecting Overflow

The adder always produces a result. The result might be wrong — if the mathematical answer doesn't fit in N bits, the modular arithmetic of the adder gives the wrong value.

For **unsigned** addition, overflow is detected by the carry-out: if the addition produced a carry-out (a 1 in bit N), the true result didn't fit in N bits, and the stored value is the true result minus 2^N. This is well-defined; the next file (`07-unsigned-overflow-is-defined.md`) covers it.

For **signed** addition, the carry-out tells you nothing. The relevant signal is **signed overflow**, detected by examining the sign bits:

> Signed overflow occurs when the two operands have the same sign and the result has the opposite sign.

Examples:

```
(+100) + (+50) in int8_t:
  100 + 50 = 150, but int8_t max is +127.
  As bits: 0110 0100 + 0011 0010 = 1001 0110.
  Result bit pattern: 1001 0110 = -106 (as int8_t).
  Both inputs positive (MSB 0), result negative (MSB 1). SIGNED OVERFLOW.

(+50) + (-30) in int8_t:
  50 + (-30) = 20.
  As bits: 0011 0010 + 1110 0010 = 0001 0100.
  Result: 0001 0100 = +20. ✓
  Inputs have different signs, result is small. No overflow possible.

(-100) + (-50) in int8_t:
  -100 + -50 = -150, but int8_t min is -128.
  As bits: 1001 1100 + 1100 1110 = 0110 1010.
  Result: 0110 1010 = +106 (as int8_t).
  Both inputs negative, result positive. SIGNED OVERFLOW.
```

When signed and unsigned interpretations disagree, you have to use the right signal. Hardware provides both: x86 has a Carry Flag (CF) for unsigned overflow and an Overflow Flag (OF) for signed overflow. The CPU sets both flags on every addition; the program (or compiler) chooses which one to read.

For signed arithmetic in C, **signed overflow is undefined behavior** (covered in `08-signed-overflow-is-undefined.md`). Code that may produce signed overflow is buggy under the C standard, regardless of what the hardware does with the OF flag.

---

## Multiplication

Multiplication is more involved than addition because the result has up to 2N bits for two N-bit operands. The hardware provides a multiplier circuit that produces a 2N-bit result, typically stored across two registers (high half and low half).

For **unsigned** multiplication, the algorithm is the standard schoolbook multiplication, just in binary:

```
   1010  (=10)
×  1100  (=12)
   ────
   0000
  0000
 1010
1010
 ──────
 1111000  (=120)
```

Each bit of the multiplier either contributes the multiplicand shifted to that position (if the bit is 1) or zero (if the bit is 0). Sum all the contributions. The result is up to 2N bits.

For **signed** multiplication in two's complement, the same algorithm produces the *low N bits* correctly, but the high N bits are wrong unless you sign-extend the operands before multiplying or use a signed-aware multiplier. Hardware has two separate multiplication instructions: `mul` (unsigned) and `imul` (signed). They produce the same low N bits but different high N bits.

The detail: if you only care about the low N bits of the product (which is what most C `a * b` expressions do — they store the result in an N-bit variable), `mul` and `imul` give the same answer. The signed/unsigned distinction only matters when you want the full 2N-bit product or when the high bits affect overflow detection.

> **[IMPLEMENTATION DEFINED]**
>
> The behavior of integer multiplication overflow is undefined for signed types (C17 §6.5p5) and well-defined modular for unsigned types. On hardware, signed multiplication that overflows produces an N-bit result that depends on the algorithm; do not rely on a specific value.

---

## Division and Modulo

Division is the operation where signed and unsigned hardware genuinely differ. The signed-division algorithm has to track the signs of the operands and the result and apply the right corrections. The hardware instructions `div` and `idiv` are not interchangeable.

The C standard guarantees:

- For unsigned types: `a / b` truncates toward zero (which is the same as toward negative infinity for non-negative operands).
- For signed types since C99: `a / b` truncates toward zero. So `-7 / 2 == -3` (not -4).
- `a % b` is defined such that `(a / b) * b + (a % b) == a`. Combined with truncation toward zero, this gives `-7 % 2 == -1`.

Division by zero is **undefined behavior** for both signed and unsigned. On x86, it raises a CPU exception (which Linux translates to `SIGFPE`); on other architectures, it may silently return any value. Always check.

---

## The Bottom Line

For each arithmetic operation, here is the rule on whether signed and unsigned share hardware:

| Operation              | Same circuit? | Notes                                   |
|------------------------|---------------|-----------------------------------------|
| Addition (low N bits)  | Yes           | Same `add` instruction                  |
| Subtraction            | Yes           | Same `sub` instruction                  |
| Multiplication (low N) | Yes           | Same low bits; high bits differ         |
| Multiplication (full)  | No            | Separate `mul` (unsigned) and `imul` (signed) |
| Division               | No            | Separate `div` (unsigned) and `idiv` (signed) |
| Equality / inequality  | Yes           | Bit comparison                          |
| Less-than / greater-than | No          | Separate signed and unsigned compares (Stage 1.09 — bitwise & flags) |
| Right shift            | No            | Logical vs arithmetic shift differ      |
| Left shift             | Yes           | Same low bits                           |

Two's complement bought addition, subtraction, and the low bits of multiplication. It didn't buy everything. But the operations it did buy are the most common ones, and the savings in silicon are dramatic.

---

## Exercises

**Exercise 1.5.1** — Compute the following 8-bit signed additions by hand, showing the column-by-column binary addition. State the result bit pattern, its interpretation as `int8_t`, and confirm correctness:

```
(+10) + (+5)
(+10) + (-5)
(-10) + (+5)
(-10) + (-5)
```

**Exercise 1.5.2** — Use the "subtraction as add with NOT and carry-in 1" technique to compute `8 - 3` as `int8_t`. Show the inverted second operand, the carry-in, and the result.

**Exercise 1.5.3** — Construct an `int8_t` addition that demonstrates signed overflow with two positive operands. Then construct one with two negative operands. For each, show the bit pattern of the result and explain how to detect the overflow by examining the sign bits.

**Exercise 1.5.4** — Compute `(+1) + INT8_MAX` in `int8_t`. What is the bit pattern of the result? Interpret it as `int8_t`. Identify the overflow.

**Exercise 1.5.5** — Suppose `a = 0xFF` and `b = 0xFF` (both `uint8_t`). Compute `a * b` using schoolbook binary multiplication. The result is 16 bits — what is its hex value? Now suppose `a` and `b` are `int8_t` and both have bit pattern `0xFF` (which is -1). Compute their product. Reconcile the two answers (the low 8 bits should agree, the high 8 bits should differ).

---

Next: `06-integer-ranges-and-overflow.md` — the ranges of every common integer type collected in one place, what overflow means at the bit level, and the difference between "the answer doesn't fit" and "the answer is undefined."
