# 1.07 — Unsigned Overflow Is Defined

## The Problem This File Solves

You now know that arithmetic on a finite-width integer type can overflow. For unsigned types, the C standard makes a strong promise about what happens: the result is well-defined and equal to the mathematical answer modulo `2^N`. This file states the guarantee precisely, walks through its consequences, and explains why unsigned arithmetic is the preferred choice when you need bit-level operations or wraparound semantics.

---

## The Guarantee

From C17 §6.2.5p9:

> A computation involving unsigned operands can never overflow, because a result that cannot be represented by the resulting unsigned integer type is reduced modulo the number that is one greater than the largest value that can be represented by the resulting type.

In plain English: **unsigned arithmetic wraps around at `2^N`**. Adding 1 to `UINT_MAX` produces 0. Subtracting 1 from 0 produces `UINT_MAX`. Multiplication is modular. The mathematical result is computed, then reduced modulo `2^N`. The wraparound is guaranteed; the compiler may not assume it doesn't happen.

This is **defined behavior**. The compiler cannot use overflow as a signal that something illegal has happened. It cannot optimize away guard conditions on the assumption that overflow is impossible.

---

## Worked Examples

All examples are 8-bit `uint8_t` for legibility. The same rules apply at every width.

```c
uint8_t a = 250;
uint8_t b = 10;
uint8_t c = a + b;       // 260 mod 256 = 4. c == 4.

uint8_t d = 0;
uint8_t e = d - 1;       // -1 mod 256 = 255. e == 255 (= UINT8_MAX).

uint8_t f = 50;
uint8_t g = f * 6;       // 300 mod 256 = 44. g == 44.
```

The wraparound is mathematically the same as ordinary modular arithmetic: take the mathematical result, divide by 256, keep the remainder.

For 32-bit unsigned:

```c
uint32_t x = UINT32_MAX;     // 0xFFFFFFFF = 4,294,967,295
uint32_t y = x + 1;          // 0. Defined.
```

This wraparound is fundamental to a lot of low-level code. Hash functions, cryptographic primitives, CRC computations, and pseudo-random number generators all rely on it. They use unsigned types specifically *because* the wraparound is defined.

---

## Why "Cannot Overflow" Is the Standard's Wording

Notice the standard says "a computation involving unsigned operands can never overflow." This phrasing is intentional. The standard is not saying "if overflow happens, the result is X." It is saying: by definition, unsigned arithmetic *is* modular, and the modular result *is* the correct answer. There is no overflow to speak of. The mathematical operation being modeled is integer arithmetic modulo `2^N`, not unbounded integer arithmetic.

This is the same as saying a clock cannot "overflow" when it goes from 23:59 to 00:00. It is just doing what a clock does. The arithmetic on clock times is modular, and there is no overflow in the modular semantics.

The contrast with signed types is sharp. For signed types, the standard says overflow is undefined behavior — it acknowledges that signed overflow is conceptually a thing, and then refuses to define what happens. For unsigned, the concept does not apply.

---

## The Common `(a + b) < a` Overflow Check

Because unsigned wraparound is defined, you can detect it after the fact:

```c
uint32_t c = a + b;
if (c < a) {
    // a + b mathematically exceeded UINT32_MAX; c is the wrapped value.
}
```

The reasoning: if `a + b` does not overflow, then `a + b >= a` (because `b >= 0`). If it does overflow, the result wraps below `a`. The compiler cannot eliminate this check, because the wraparound is defined behavior — the compiler must compile the code such that the check works.

Contrast with signed types, where you cannot write `c < a` to detect overflow, because the wraparound is UB and the compiler is free to assume it doesn't happen. The corresponding signed check looks like:

```c
int32_t c = a + b;
if (c < a) {              // INCORRECT for signed: the compiler may delete this check
    ...
}
```

The compiler is allowed to optimize the signed version away under the assumption "signed overflow doesn't happen, therefore `c >= a` whenever `b >= 0`."

For signed arithmetic, you must use the GCC/Clang builtins (`__builtin_add_overflow`) or compute with wider types and check the result.

---

## Mixing Signed and Unsigned

C's promotion rules will silently convert signed values to unsigned in mixed-type expressions. This is a constant source of bugs.

```c
int a = -1;
unsigned b = 1;
if (a < b) {       // FALSE
    printf("a is less\n");
} else {
    printf("a is not less\n");
}
```

Output: `a is not less`. Reason: `a` is converted to `unsigned int` for the comparison, becoming `UINT_MAX`. The comparison `UINT_MAX < 1` is false.

This conversion is defined (it is the modular reduction of `-1` to unsigned: `-1 mod 2^32 = UINT_MAX`), but the semantics are usually not what the programmer intended. GCC and Clang both warn (`-Wsign-compare`); enable the warning, and treat it as an error in any code you care about.

---

## Bitwise Operations and Unsigned Types

All bitwise operations (`&`, `|`, `^`, `~`, `<<`, `>>`) operate on the bit patterns of their operands. The results are well-defined for unsigned types. For signed types, several bitwise operations have implementation-defined or undefined behavior — for example, right-shifting a negative signed value is implementation-defined; left-shifting a value such that the high bit changes is undefined in some cases.

> **Use unsigned types for bit manipulation.** Even if you logically have a "signed bitfield," declare it as unsigned and convert at the boundaries. Mixing signed types with bitwise operations creates portability and UB hazards.

We cover bitwise operations in detail in `09-bitwise-operations.md`.

---

## Performance: Unsigned Is Not Slower

A common myth: unsigned arithmetic is slower than signed because the hardware "doesn't have unsigned support."

False. The hardware adder is identical (Stage 1.04). The same `add` instruction works for both. Signed and unsigned arithmetic have identical performance at the level of basic operations.

There is one case where signed *generates better code*: induction variables in loops. Because signed overflow is UB, the compiler can assume the loop counter never wraps and apply optimizations like loop unrolling and vectorization that depend on knowing the counter's behavior precisely. With unsigned, the compiler must preserve wraparound semantics, which sometimes constrains optimizations.

For loops over arrays where the index is clearly bounded, signed is sometimes preferable for performance. For arithmetic where overflow semantics matter (hashing, checksums, cryptography), unsigned is mandatory.

---

## When to Use Unsigned

Use unsigned types when:

- You need bit manipulation (`&`, `|`, `^`, `~`, `<<`, `>>`).
- You need wraparound semantics (modular arithmetic, hashing, RNGs).
- The value is logically non-negative and you want the full range (`size_t` is unsigned for this reason — `SIZE_MAX` is `2^64 - 1` on 64-bit Linux, whereas `INT64_MAX` is half that).
- You are reading or writing binary file formats with documented byte layouts.

Use signed types when:

- The value can be negative.
- You want the compiler to optimize loop counters (signed UB-based optimizations apply).
- You are using the value primarily for arithmetic, not bit manipulation.

There is no shame in declaring a counter `unsigned int` when you don't need negative values. There is also no shame in declaring it `int` when you don't need the wraparound. Pick the one whose semantics match your intent.

> **[COMMON MISTAKE]**
>
> Iterating downward over an unsigned counter past zero:
>
> ```c
> for (size_t i = n - 1; i >= 0; i--) { ... }   // INFINITE LOOP
> ```
>
> `i` is `size_t` (unsigned). `i >= 0` is always true (unsigned values are always >= 0). When `i` underflows from 0 to `SIZE_MAX`, the loop continues. Fix: iterate from 0 to `n-1` forward, or use a signed counter, or use `i--` after the loop body with a different exit condition.

---

## Exercises

**Exercise 1.7.1** — Compute each `uint8_t` operation and give the exact wrapped result:

```
255 + 1
255 + 100
100 - 200
0 - 1
0 * 5
17 * 17
```

**Exercise 1.7.2** — Implement an unsigned 32-bit overflow check using the `(c < a)` pattern. Test it with `(UINT32_MAX, 1)`, `(UINT32_MAX, 0)`, and `(1000000, 2000000)`. The first should report overflow; the others should not.

**Exercise 1.7.3** — Why is `for (size_t i = 10; i >= 0; i--)` an infinite loop? Rewrite it to iterate from 10 down to 0 inclusive without wrapping.

**Exercise 1.7.4** — A function takes a `size_t` length and an `int` index, and checks whether the index is in range:
```c
bool in_range(int index, size_t length) {
    return index < length;
}
```
Find a case where this returns the wrong answer due to signed-to-unsigned promotion. Explain the bug. Provide a corrected version.

**Exercise 1.7.5** — A library uses `uint16_t` for a sequence counter that wraps. Every packet has a 16-bit sequence number, and the next packet's sequence number is "the previous one, plus one, wrapping." Write a function `bool is_next(uint16_t prev, uint16_t curr)` that returns true if `curr` is `prev + 1` modulo 2^16. Verify it works correctly when `prev == 0xFFFF` and `curr == 0`.

---

Next: `08-signed-overflow-is-undefined.md` — the dangerous side. What "undefined" actually means, what the optimizer does with it, and the specific real-world transformations that have produced security vulnerabilities.
