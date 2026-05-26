# 9.00 — What Undefined Behavior Means

## The Problem This File Solves

The C standard defines what every well-formed program does. It also identifies operations whose behavior is **not** defined — situations where the program is allowed to do anything. The misunderstanding of "undefined behavior" (UB) is the root cause of many serious C bugs and security vulnerabilities. This file establishes the precise definition, distinguishes it from related concepts, and previews the rest of Stage 9.

---

## The Standard's Definition

C17 §3.4.3:

> **undefined behavior**: behavior, upon use of a nonportable or erroneous program construct or of erroneous data, for which this International Standard imposes no requirements

"No requirements" is the key phrase. The standard places no constraints on what happens when a program triggers UB. The implementation (compiler + runtime) is free to do anything: produce the "expected" result, produce a different result, crash, hang, send email to your mother, format the disk. The behavior is **not defined**.

This sounds melodramatic, but it has practical consequences. The compiler exploits "this can't happen" reasoning to optimize code aggressively. If the optimizer can prove that a particular code path triggers UB, it may assume the path is never taken and delete it.

---

## Three Related Concepts

The C standard distinguishes three categories of "non-strict" behavior:

### 1. Undefined Behavior (UB)

The standard imposes no requirements. Anything can happen.

Examples:
- Signed integer overflow.
- Reading uninitialized memory.
- Dereferencing a null pointer.
- Accessing memory outside an array's bounds.
- Modifying a string literal.
- Calling a function with the wrong type.

### 2. Unspecified Behavior

The standard allows multiple valid behaviors but doesn't say which one. The implementation doesn't have to document its choice, and the choice may vary between calls.

Examples:
- The order of evaluation of function arguments: `f(a(), b())` may call `a` first or `b` first.
- The order of evaluation of side effects in expressions.
- The value of `errno` after a successful system call.

### 3. Implementation-Defined Behavior

The standard allows multiple valid behaviors; the implementation must document its choice.

Examples:
- The size of `int` (at least 16 bits, but often 32).
- Whether `char` is signed or unsigned.
- The result of right-shifting a negative signed integer (typically arithmetic shift, but not required).
- The mapping of file streams to OS file descriptors.

**These are not the same.** UB is the strictest: the program is wrong, and the compiler need not produce sensible code. Unspecified is "any of these outcomes is OK." Implementation-defined is "the implementation has to pick one and tell you."

Conflating them is a common mistake. In Stage 1, we called certain things "implementation-defined" carefully; this file makes the categories explicit.

---

## A Worked Example: Why "UB" Means Optimization

```c
int x;
scanf("%d", &x);
if (x + 1 > x) {
    printf("x + 1 > x\n");
} else {
    printf("else\n");
}
```

The condition `x + 1 > x` looks like it should always be true — adding 1 to any number makes it bigger.

But: if `x == INT_MAX`, then `x + 1` overflows. Signed integer overflow is undefined behavior.

The compiler reasons:
- If `x < INT_MAX`, then `x + 1 > x` is true.
- If `x == INT_MAX`, then `x + 1` is UB; the compiler can assume this doesn't happen.
- Therefore, `x + 1 > x` is always true.
- The else branch is unreachable; eliminate it.

The compiled program always prints "x + 1 > x", even if you input `INT_MAX`. This is technically correct under the standard's rules — if you input `INT_MAX`, you triggered UB, and the program is no longer required to do anything sensible.

Compile this with `gcc -O2` and observe. With `-O0`, the comparison is preserved and the else branch can run (with wraparound to a negative number on x86-64). The behavior differs across optimization levels because the optimizer exploits UB.

---

## "UB Is Permission, Not Error"

The right way to think about UB:

> Undefined behavior is **permission** granted to the compiler to assume a certain situation does not occur in any execution of the program. The compiler optimizes based on this assumption. If the situation does occur, the program's behavior is no longer constrained by the C language.

This is qualitatively different from:

- "If UB occurs, the program crashes." (False — it might not.)
- "If UB occurs, the program returns garbage." (Partially true — it might, or it might do anything else.)
- "UB is something to look out for in debugging." (Partially true — better is to prevent it altogether.)

The correct framing: a UB-free program has the behavior defined by the standard. A program with UB has no guarantees. The compiler is allowed to use UB as a tool for optimization, and modern compilers do.

---

## A Stronger Optimization Example

```c
int* always_initialized(int *p) {
    *p = 42;       // dereferences p, so p must be non-null
    if (p == NULL) {
        // can be deleted: p was already dereferenced; if it were null, that's UB.
        return error_handler();
    }
    return p;
}
```

The compiler reasons:
- `*p = 42` is UB if `p` is NULL.
- Therefore the compiler can assume `p != NULL` after this line.
- Therefore `if (p == NULL)` is always false.
- Therefore the `if` body is unreachable.

The null check is deleted. If the caller passes NULL, the program writes through the null pointer (which crashes) instead of running the error handler. The defensive check was removed by the optimizer because of "logical impossibility" reasoning.

This is a documented optimization in GCC and Clang. The lesson: **defensive checks before UB are deleted by the compiler**. The check has to come **before** the UB-causing operation, or not at all.

---

## The Categories of UB

The C standard lists hundreds of constructs that produce UB. The major categories:

1. **Integer**: signed overflow, division by zero, shift counts out of range.
2. **Pointer**: null dereference, out-of-bounds access, dangling pointer use, misaligned access.
3. **Memory**: uninitialized read, type-punning via incompatible pointer (strict aliasing violation).
4. **Function**: calling with wrong types, returning a non-void value from a void function, etc.
5. **Object lifetime**: use-after-free, use-after-return.
6. **Standard library**: passing invalid arguments to standard functions.

Each subsequent file in Stage 9 covers one or more of these in detail.

---

## Why UB Exists in the Standard

You might ask: why have UB at all? Why not just say "this should crash" or "this should wrap"?

Reasons:

1. **Hardware variation**. In 1972, C ran on machines with different integer representations (signed magnitude, ones' complement, two's complement). The standard couldn't mandate one behavior; instead, it declared overflow as UB to give implementations freedom. (C23 finally requires two's complement.)

2. **Optimization opportunities**. UB-based reasoning enables important optimizations: loop induction variable widening, dead code elimination, removal of redundant checks. Some of these are critical for numerical performance.

3. **Performance vs safety tradeoff**. C is a low-level language. Adding runtime checks (like bounds checks on arrays) would slow programs down by perhaps 20-50%. The standard prefers performance and gives the programmer the responsibility for correctness.

The result is a language with sharp edges. C is fast partly because it doesn't check for many error conditions. The price is the burden of correctness on the programmer.

---

## Detecting UB

Several tools help find UB:

- **UndefinedBehaviorSanitizer (UBSan)**: runtime detection of many UB patterns. Compile with `-fsanitize=undefined`. Catches signed overflow, division by zero, misaligned access, certain pointer abuses.
- **AddressSanitizer (ASan)**: detects memory-related UB (out-of-bounds, use-after-free).
- **MemorySanitizer (MSan)**: detects uninitialized memory reads.
- **Static analyzers** (Clang static analyzer, Coverity, etc.): catch some UB at compile time.

For new code, **always enable sanitizers in development and CI**. The cost is moderate (1.5-3× slowdown); the benefit is enormous.

---

## What This Stage Covers

Stage 9 walks through specific UB cases:

- `01`: UB is permission, not just "may crash."
- `02`: signed overflow UB and its optimization consequences.
- `03`: out-of-bounds access UB.
- `04`: use-after-free UB.
- `05`: strict aliasing UB.
- `06`: uninitialized reads UB.
- `07`: what compilers actually do with UB (real-world transformations).
- `08`: sanitizers and detection in detail.

After this stage, you should be able to identify potential UB in code, predict what the compiler might do with it, and know what tools to use to catch it.

---

## Exercises

**Exercise 9.00.1** — Write the `x + 1 > x` example. Compile at `-O0` and `-O2`. Input `INT_MAX`. Compare the output.

**Exercise 9.00.2** — List five common operations in C that may be UB. For each, give the UB-free alternative.

**Exercise 9.00.3** — Why is "UB is a runtime crash" the wrong mental model? Give two examples where UB doesn't crash.

**Exercise 9.00.4** — What is the difference between "undefined behavior" and "implementation-defined behavior"? Give an example of each.

**Exercise 9.00.5** — Why does C have UB at all? Why not just specify "well-defined behavior" for every case?

---

Next: `01-ub-is-not-crash-it-is-permission.md` — the optimizer's perspective on UB.
