# 0.01 — Bits and Binary

## The Problem This File Solves

The previous file said a bit is "one of two states." That is true but unsatisfying — it doesn't tell you how to do arithmetic, how to count, or how a string of bits represents a number larger than 1. This file establishes the mathematical machinery: positional notation in base 2, conversion to and from decimal, and the rule that connects the number of bits to the number of values you can represent.

By the end of this file, you must be able to convert any 8-bit binary number to decimal by hand, and any decimal number 0–255 back to 8-bit binary, without a calculator.

---

## A Bit Is a Choice Between Two Values

A bit holds one of exactly two values. We write them as `0` and `1`. The hardware stores them as voltages (Stage 0.00); the math treats them as the integers 0 and 1.

A single bit can represent at most two distinct things: yes/no, on/off, true/false, present/absent. It cannot represent "maybe" or "neither." It cannot represent the number 3. To represent more than two distinct values, you need more than one bit.

---

## Positional Notation: How Decimal Works

Before binary, look at decimal. The decimal number `427` is not three independent digits; it is shorthand for:

```
4 × 100  +  2 × 10  +  7 × 1
= 4 × 10²  +  2 × 10¹  +  7 × 10⁰
= 400 + 20 + 7
= 427
```

The position of each digit determines what power of 10 it is multiplied by. The rightmost position is 10⁰ = 1, the next is 10¹ = 10, the next 10² = 100, and so on. This is called **positional notation in base 10**. The choice of `10` as the base is arbitrary — it comes from having ten fingers. Mathematically, you can use any base ≥ 2.

---

## Positional Notation: How Binary Works

Binary is positional notation in base 2. Each position represents a power of 2 instead of a power of 10. The only digits are `0` and `1`, because the base is 2 (in base 10, the digits are 0–9; in base N, the digits are 0 to N-1).

The 8-bit binary number `01000101` is:

```
Bit position:    7   6   5   4   3   2   1   0
Bit value:       0   1   0   0   0   1   0   1
Place value:    2⁷  2⁶  2⁵  2⁴  2³  2²  2¹  2⁰
Place value:    128  64  32  16  8   4   2   1
```

Sum the place values where the bit is `1`:

```
0 × 128 + 1 × 64 + 0 × 32 + 0 × 16 + 0 × 8 + 1 × 4 + 0 × 2 + 1 × 1
= 64 + 4 + 1
= 69
```

So `01000101` in binary equals `69` in decimal. The pattern is identical to decimal: each digit contributes (digit × place value); sum the contributions.

### The Powers of 2 You Must Memorize

Refer to this table until you no longer need to:

| Power | Value | Power | Value     |
|-------|-------|-------|-----------|
| 2⁰    | 1     | 2⁸    | 256       |
| 2¹    | 2     | 2⁹    | 512       |
| 2²    | 4     | 2¹⁰   | 1,024     |
| 2³    | 8     | 2¹¹   | 2,048     |
| 2⁴    | 16    | 2¹²   | 4,096     |
| 2⁵    | 32    | 2¹³   | 8,192     |
| 2⁶    | 64    | 2¹⁴   | 16,384    |
| 2⁷    | 128   | 2¹⁵   | 32,768    |
|       |       | 2¹⁶   | 65,536    |
|       |       | 2³²   | 4,294,967,296 |
|       |       | 2⁶⁴   | ~1.8 × 10¹⁹ |

You will use the first 8 rows constantly. Memorize them.

---

## Decimal to Binary: The Successive-Subtraction Method

To convert `69` to 8-bit binary, find the largest power of 2 ≤ 69 and subtract; repeat.

```
69 - 64 = 5     → bit 6 is 1
5 - 4   = 1     → bit 2 is 1
1 - 1   = 0     → bit 0 is 1
All other bits are 0.
```

Result: positions 6, 2, and 0 are `1`; the rest are `0`. Written left-to-right (high bit to low bit) in 8 bits:

```
Bit:   7   6   5   4   3   2   1   0
       0   1   0   0   0   1   0   1   = 0b01000101
```

(The `0b` prefix is the standard binary literal notation in C and other languages.)

### Decimal to Binary: The Division-by-2 Method

An alternative algorithm. Repeatedly divide by 2 and write down the remainder. The remainders read bottom-to-top give the binary representation.

```
69 ÷ 2 = 34 remainder 1   (bit 0)
34 ÷ 2 = 17 remainder 0   (bit 1)
17 ÷ 2 = 8  remainder 1   (bit 2)
8  ÷ 2 = 4  remainder 0   (bit 3)
4  ÷ 2 = 2  remainder 0   (bit 4)
2  ÷ 2 = 1  remainder 0   (bit 5)
1  ÷ 2 = 0  remainder 1   (bit 6)
```

Read remainders bottom-to-top: `1000101`. Pad to 8 bits: `01000101`. Same result.

Use whichever method is faster for you. They are equivalent.

---

## How Many Values With N Bits?

This is the most common beginner trap. State it explicitly:

> **N bits represent 2^N distinct values, not 2 × N values.**

With 1 bit, you can represent 2 values (0, 1).
With 2 bits, 4 values (00, 01, 10, 11).
With 3 bits, 8 values.
With N bits, 2^N values.

The doubling at each additional bit is the key intuition. Adding one bit doubles the number of representable values. This is also why memory size grows exponentially in address-bus width: a 32-bit address bus can address 2³² = ~4 billion bytes; a 33-bit bus addresses 8 billion; a 64-bit bus addresses ~1.8 × 10¹⁹.

> **[COMMON MISTAKE]**
>
> Treating "number of bits" and "maximum value" as the same. With 8 bits, the maximum representable unsigned value is `2⁸ − 1 = 255`, not `2⁸ = 256`. Because zero is one of the 256 values, the largest is 255. Off-by-one errors trace back to this confusion all the time. Always: N bits → 2^N values, from 0 to 2^N − 1 inclusive.

### Quick Reference

| Bits | Number of values | Range (unsigned)     |
|------|------------------|----------------------|
| 1    | 2                | 0 to 1               |
| 4    | 16               | 0 to 15              |
| 8    | 256              | 0 to 255             |
| 16   | 65,536           | 0 to 65,535          |
| 32   | 4,294,967,296    | 0 to 4,294,967,295   |
| 64   | ~1.8 × 10¹⁹      | 0 to 18,446,744,073,709,551,615 |

These ranges are for unsigned (non-negative) interpretation only. Signed integers, which split the range to include negatives, are the subject of Stage 1.

---

## Why Binary And Not Some Other Base

Three reasons, in order of importance:

1. **Physical implementation.** Two stable voltage levels are easy to build, manufacture cheaply, and tolerate noise. Ten levels are not. This is the reason binary won.

2. **Logical clarity.** Boolean algebra (AND, OR, NOT) is defined on two values. Building logic gates from two-state circuits is direct; building them for ten states requires either binary internally or massive complexity.

3. **Mathematical uniformity.** All arithmetic operations have clean algorithms in base 2. Addition, subtraction, multiplication, and division all reduce to simple bit-level rules (Stage 1).

There is nothing fundamental about base 2 — it is the engineering optimum. A civilization that built computers from a stable three-state physical process would have settled on ternary, and most of this series would still apply with minor renaming. But base 2 is what we have, and it is what every digital computer in existence uses at the lowest level.

---

## Worked Example: Decoding a Real 8-Bit Pattern

You see in a debugger that some byte contains the bits:

```
Bit:   7   6   5   4   3   2   1   0
       1   0   1   1   0   1   0   0
```

Decode:

```
1 × 128 + 0 × 64 + 1 × 32 + 1 × 16 + 0 × 8 + 1 × 4 + 0 × 2 + 0 × 1
= 128 + 32 + 16 + 4
= 180
```

The byte's value is `180` decimal. We will see in `03-hexadecimal.md` that it is also `0xB4`. Whether we *interpret* it as the number `180`, or as a character, or as a flag pattern, depends on the program. The byte itself is just eight bits.

---

## Exercises

**Exercise 0.1.1** — Convert each of the following binary numbers to decimal, by hand:

```
00000000
00000001
00001111
00010000
01010101
10000000
11111111
```

Then verify with the decimal-to-binary algorithm: take each result and convert it back to binary. You should get the original string.

**Exercise 0.1.2** — Convert each of the following decimal numbers to 8-bit binary, by hand. State explicitly: which numbers cannot be represented in 8 bits, and why?

```
0
1
42
127
128
200
255
256
```

**Exercise 0.1.3** — Without computing, predict: how many distinct values can you represent with 12 bits? With 20 bits? With 24 bits? Now compute the answers (you may use a calculator only for the multiplications, not for the exponentiation — derive the powers of 2 yourself by doubling from 2¹⁰ = 1024).

**Exercise 0.1.4** — A bug report claims a system "supports up to 128 simultaneous users." A colleague says "so they're using a 7-bit user ID field?" Justify this guess, then explain why the actual field size is probably 8 bits.

---

Next: `02-bytes-and-addresses.md` — why bytes are 8 bits, what an address actually is, and the size of the address space on common systems.
