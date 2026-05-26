# 1.08 — Signed Overflow Is Undefined

## The Problem This File Solves

Unsigned overflow wraps. Signed overflow doesn't even formally exist — the C standard declares it **undefined behavior**. This is not a footnote. It is a permission the standard grants to the compiler, and the compiler uses that permission aggressively. This file shows what the standard says, what compilers actually do with it, and why programs that assume signed overflow "just wraps" produce bugs that are invisible to testing.

---

## The Standard's Wording

From C17 §6.5p5:

> If an exceptional condition occurs during the evaluation of an expression (that is, if the result is not mathematically defined or not in the range of representable values for its type), the behavior is undefined.

For signed integer types, an arithmetic result outside the representable range is "not in the range of representable values" and therefore triggers undefined behavior.

The standard's definition of undefined behavior (C17 §3.4.3):

> behavior, upon use of a nonportable or erroneous program construct or of erroneous data, for which this International Standard imposes no requirements

That last phrase — "no requirements" — is the entire point. The standard does not require the program to produce any particular result, to crash, or even to keep working. The program may do anything.

> **[UNDEFINED BEHAVIOR]**
>
> Signed integer overflow (C17 §6.5p5). The compiler may assume signed overflow does not occur and optimize accordingly. Real GCC/Clang under `-O2` aggressively uses this assumption to eliminate range checks, infer loop bounds, and propagate constants.

---

## "Undefined" Does Not Mean "Crash"

The most damaging misconception about UB is "undefined behavior means the program crashes." It doesn't. UB means: the compiler can transform the program in any way that would produce correct behavior on inputs that don't trigger UB. If the inputs do trigger UB, the transformations can produce arbitrary results.

Three things the compiler is allowed to do when faced with code that might trigger UB:

1. **Assume the UB doesn't happen.** If a code path leads to UB, the compiler can assume that path is never taken, and prune it.
2. **Compute backwards.** If a variable's value is constrained by an "if signed overflow doesn't happen, then..." chain of reasoning, the compiler can assume the constraint holds and propagate it.
3. **Generate code that happens to work most of the time, but fails on specific inputs.** No warning, no crash — just wrong answers when the inputs hit the UB case.

This is dramatically different from "implementation-defined behavior" (where the compiler must pick a behavior and document it) and "unspecified behavior" (where the compiler picks from a set of valid options). UB is the strongest of the three — it is the compiler being told it doesn't have to consider the case at all.

---

## A Real Optimization: Eliminating Overflow Checks

Consider:

```c
int main(int argc, char **argv) {
    int n = atoi(argv[1]);
    for (int i = 0; i <= n; i++) {
        if (i + 1 < i) {        // detect i overflowing
            break;
        }
        printf("%d\n", i);
    }
    return 0;
}
```

The programmer's intent: print integers from 0 to `n`, but stop early if `i` overflows. The `if (i + 1 < i)` is meant to detect overflow.

The compiler reasons:
- `i + 1 < i` is true only if `i + 1` overflows.
- Signed overflow is undefined behavior.
- The compiler is allowed to assume UB does not occur.
- Therefore `i + 1 < i` is *always false*.
- Therefore the `if` body (`break`) is unreachable.
- Therefore the `break` can be eliminated.

The optimizer eliminates the check. The loop runs to `n`, and when `n == INT_MAX`, the loop never terminates — `i` overflows, becomes `INT_MIN`, and the comparison `i <= n` is again true (since `INT_MIN <= INT_MAX`). Infinite loop, with the overflow check silently removed.

This is not a hypothetical. GCC and Clang both do this transformation under `-O2`. Compile the program above and observe:

```
$ gcc -O2 overflow.c -o overflow
$ ./overflow 2147483647     # INT_MAX
(infinite loop)
```

Without optimization (`-O0`), the check works and the loop terminates. With optimization, the check is gone. The programmer's defensive code is removed by the compiler because the standard permits it.

---

## A Real Optimization: Range Inference From Multiplication

```c
int safe_index(int idx, int factor) {
    if (idx < 0) return 0;
    int scaled = idx * factor;
    if (scaled < 0) return 0;       // negative result?
    return scaled;
}
```

The programmer checks for `idx < 0` and then for `scaled < 0`, intending to catch overflow that would produce a negative result.

The compiler reasons:
- `idx >= 0` (from the first check).
- If `factor >= 0`, then `idx * factor` is the product of two non-negative integers.
- Signed overflow is UB, so the compiler assumes `idx * factor` doesn't overflow.
- A non-overflowing product of two non-negative integers is non-negative.
- Therefore `scaled < 0` is *always false*.
- Therefore the second check can be eliminated.

The second check disappears. If the caller passes `idx = 100000` and `factor = 100000`, the mathematical product is `10^10`, which overflows `int`. On hardware, the result wraps to a negative value. Without the eliminated check, the function returns a negative `scaled`. The caller's array indexing using `scaled` reads out of bounds, into adjacent memory.

This is the mechanism by which UB-based optimizations produce security vulnerabilities. The programmer wrote a defensive check; the compiler deleted it because the standard permits the deletion; the bug is exploitable.

---

## A Real Optimization: Pointer Arithmetic Range

```c
char buf[100];
int i;
for (i = 0; i < 100; i++) {
    buf[i] = 0;
}
return buf[i - 1];
```

If `i` were `int` and the loop ran from 0 to 99, then `i - 1` at the end is 99, valid. Now what if the loop bound were `n` instead of `100`, with `n` controlled by user input?

```c
char buf[100];
int i;
for (i = 0; i < n; i++) {
    buf[i] = 0;
}
return buf[i - 1];
```

If `n` is very large (close to `INT_MAX`), then `i` might overflow inside the loop. The compiler reasoning: "signed overflow is UB; the loop's induction `i++` doesn't overflow; therefore `i` stays positive throughout the loop; therefore I can convert `int i` to `int64_t i` for the iteration and avoid sign-extension on each access." This optimization (loop induction variable widening) is exactly what compilers do to vectorize loops.

If signed overflow were defined to wrap, the compiler could not widen `i` — the wrap-around behavior would be different in 32 bits vs 64 bits. So the optimization depends on UB.

This is one reason the standard chose to leave signed overflow undefined: it enables loop optimizations that are critical for performance, especially in numerical code.

---

## Examples of UB-Triggering Operations on Signed Integers

| Operation                          | Why it is UB                                 |
|------------------------------------|----------------------------------------------|
| `INT_MAX + 1`                      | Overflow above the range                     |
| `INT_MIN - 1`                      | Overflow below the range                     |
| `INT_MIN * -1` (= `-INT_MIN`)      | Overflow (the result is one above INT_MAX)   |
| `INT_MIN / -1`                     | Overflow (same reason)                       |
| `x / 0`                            | Division by zero (signed or unsigned)        |
| `x << n` where `x` is negative     | Implementation-defined or UB depending on standard version |
| `x << n` where `x * 2^n` overflows | UB                                           |
| `x >> n` for `x < 0`               | Implementation-defined (often arithmetic shift) |

The first four are the everyday overflow cases. The shift cases are subtler — Stage 1.09 covers them.

---

## How to Write Safe Signed Code

Three approaches, in order of preference for new code:

### 1. Use Compiler Builtins

```c
int32_t a, b, c;
if (__builtin_add_overflow(a, b, &c)) {
    // overflow occurred; c is wrapping result
    return ERR_OVERFLOW;
}
```

GCC and Clang both provide these. On x86, they compile to a single `add` instruction followed by a flag check — no slower than an unchecked add. They are the modern way to do safe arithmetic.

Variants: `__builtin_sub_overflow`, `__builtin_mul_overflow`. Each works with `int`, `long`, `long long`, and the unsigned versions.

### 2. Check the Operands Before the Operation

For addition, no overflow occurs iff `a > 0 && b > INT_MAX - a` (overflow) or `a < 0 && b < INT_MIN - a` (overflow).

```c
bool safe_add(int32_t a, int32_t b, int32_t *out) {
    if (b > 0 && a > INT32_MAX - b) return false;
    if (b < 0 && a < INT32_MIN - b) return false;
    *out = a + b;
    return true;
}
```

The checks themselves do not overflow because `INT32_MAX - b` is in range when `b > 0`, and `INT32_MIN - b` is in range when `b < 0`. This is a portable way to detect overflow before performing the operation.

### 3. Compute With Wider Types, Then Range-Check

```c
int64_t wide = (int64_t)a + (int64_t)b;
if (wide < INT32_MIN || wide > INT32_MAX) return ERR_OVERFLOW;
int32_t c = (int32_t)wide;
```

Works for 8-bit, 16-bit, and 32-bit. Does not work for `int64_t` (no wider standard integer type). Generates more code than the builtin approach.

---

## Compile with Sanitizers in Development

UndefinedBehaviorSanitizer (UBSan) is a runtime instrumentation that detects most UB at runtime. Enable with `-fsanitize=undefined`:

```bash
gcc -fsanitize=undefined -O0 -g source.c -o source
./source
```

When the program triggers signed overflow, UBSan prints:

```
source.c:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

The performance cost is ~20% — not free, but cheap enough for development and CI. Production builds normally omit the sanitizer.

UBSan is one of the most cost-effective bug-finding tools available for C/C++. Stage 9 covers sanitizers in depth. For now: turn them on, run your test suite, and look at the output.

---

## The Permissions Mindset

The right way to think about UB:

> Undefined behavior is a contract between the programmer and the compiler. The contract says: "I promise this situation never occurs in any execution of this program." If the situation does occur, the contract is broken, and the compiler's output is not guaranteed to mean anything.

When you write `int sum = a + b;`, you are promising the compiler that the mathematical sum of `a` and `b` is representable in `int`. If it isn't, you have broken the promise, and the compiler is no longer obligated to produce code that does anything sensible — not because the compiler is being mean, but because the promise was the basis for whatever optimizations the compiler applied.

The lesson: **never write code that relies on overflow behavior for signed integers**. If you need overflow semantics, use unsigned. If you need to detect overflow, use the builtins or check the operands first. If you ignore the warning signs, the compiler will eventually find a way to surprise you, and it will be in production, and the customer will be the one to find it.

---

## Exercises

**Exercise 1.8.1** — Compile this program with GCC `-O0` and with GCC `-O2`. Run each with the argument `2147483647`. Document what happens in each case.

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv) {
    int n = atoi(argv[1]);
    for (int i = 0; i <= n; i++) {
        if (i + 1 < i) {
            printf("overflow detected at i=%d\n", i);
            break;
        }
    }
    printf("loop exited\n");
    return 0;
}
```

**Exercise 1.8.2** — Rewrite the above using `__builtin_add_overflow`. Confirm that the new version correctly detects overflow under `-O2`.

**Exercise 1.8.3** — Explain in your own words why the compiler is allowed to optimize away the `if (scaled < 0)` check in the `safe_index` example. What was the programmer's mental model, and what was the compiler's?

**Exercise 1.8.4** — Identify which of these expressions are UB. For each that is UB, explain why; for each that is not, give the well-defined result.

```c
int a = INT_MAX; a + 1;
unsigned int b = UINT_MAX; b + 1;
int c = INT_MIN; -c;
int d = -1; d << 1;
unsigned int e = -1u; e << 1;
int f = 10; f / 0;
int g = INT_MIN; g / -1;
```

**Exercise 1.8.5** — Compile a small program that performs `INT_MAX + 1` (use a variable so the compiler can't constant-fold). Run it with UBSan enabled. Quote the runtime error message verbatim.

---

Next: `09-bitwise-operations.md` — AND, OR, XOR, NOT, shifts. The hardware primitives for inspecting and modifying individual bits.
