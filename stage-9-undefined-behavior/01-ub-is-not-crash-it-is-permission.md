# 9.01 — UB Is Not Crash, It Is Permission

## The Problem This File Solves

The most damaging misconception about undefined behavior is that "UB means it will crash" or "UB means the result is unpredictable but bounded." Both are wrong. UB is a permission slip the compiler holds: a license to assume the situation never occurs, and to optimize accordingly. This file shows the optimizer's reasoning chain in detail, with concrete transformations that surprise even experienced C programmers.

---

## The Optimizer's Reasoning

When the compiler sees code that could produce UB, it reasons:

1. The C standard says UB is impossible — the programmer promises it won't happen.
2. If I take the programmer at their word, I can assume the UB-triggering condition is false.
3. Therefore, I can prove some predicates are always true (or always false) and optimize.

This is **proof-by-assumption-of-correctness**. Like a mathematician proving a theorem by assuming the hypothesis, the compiler proves "this code is unreachable" by assuming "the program is well-defined."

If the assumption turns out to be wrong (the programmer was wrong, and UB does occur), the compiler's "proof" was on quicksand. The optimizations it applied based on that proof are unsafe; the program behaves nonsensically.

---

## Optimization 1: Removing Redundant Null Checks

```c
int f(int *p) {
    int x = *p;          // dereferences p
    if (p == NULL) {      // check after dereference
        return -1;
    }
    return x;
}
```

The compiler reasons:
- `*p` is UB if `p == NULL`.
- The programmer asserts the program is well-defined, so `p != NULL` here.
- Therefore, `if (p == NULL)` is always false.
- Eliminate the check.

Compiled code:

```c
int f(int *p) {
    return *p;     // and if p is NULL, you crash on the dereference
}
```

The defensive check is gone. If the caller passes NULL, the program crashes on `*p` instead of taking the error branch.

**The lesson**: defensive checks **must come before** any potentially-UB operation. Checking after is too late.

```c
int f(int *p) {
    if (p == NULL) return -1;   // check first
    return *p;                    // safe dereference
}
```

This version doesn't trigger UB on NULL input; the compiler preserves both branches.

---

## Optimization 2: Loop Bounds and Signed Overflow

```c
for (int i = 0; i < n; i++) {
    arr[i] = 0;
}
```

If `n` is `int`, the compiler reasons:
- `i++` is signed addition.
- Signed overflow is UB.
- Therefore `i` never overflows.
- Therefore `i` is monotonically increasing.
- I can promote `i` to a 64-bit register (no need to truncate to 32 bits each iteration).
- I can vectorize the loop (process multiple elements per iteration, knowing the bounds).

These are valuable optimizations. They depend on `i` not overflowing.

If `n` could be `INT_MAX`, the loop *would* overflow, and the optimizations are invalid. The compiler doesn't care: it assumes the loop is well-defined. The result for `n = INT_MAX` is undefined.

Best practice: use `size_t` (unsigned) for loop counters indexing into arrays. Unsigned overflow is defined; the compiler doesn't get to make assumptions.

---

## Optimization 3: "Comparison That Can't Be False"

```c
unsigned int x;
// ... somehow x becomes UINT_MAX ...
if (x + 1 > 0) {
    // ...
}
```

For unsigned, `x + 1 > 0` is true except when `x + 1 == 0`, which is when `x == UINT_MAX` (because of wraparound). So the comparison is *almost always* true, but not always.

For signed:

```c
int x;
// ... x becomes some value ...
if (x + 1 > x) {
    // ...
}
```

The compiler reasons:
- `x + 1 > x` would be false only if `x + 1` overflowed (wrapping to a smaller value).
- Signed overflow is UB.
- Therefore the comparison is always true.
- Replace `if (x + 1 > x)` with `if (1)`.

The branch is eliminated. If you depended on the runtime check to detect overflow, it's gone.

Real-world impact: code like this in the Linux kernel (before being fixed) was discovered to behave incorrectly under aggressive optimization. Bugs were filed; patches were applied to use unsigned arithmetic in the relevant places.

---

## Optimization 4: Pointer Doesn't Move

```c
int *p = ...;
for (int i = 0; i < n; i++) {
    if (p > original_p + N) break;     // bounds check
    *p = compute();
    p++;
}
```

The compiler reasons:
- Pointer arithmetic is UB if it produces a pointer outside the array (specifically, more than one past the end).
- The programmer asserts well-definedness, so `p++` never goes past `original_p + N`.
- Therefore, the `p > original_p + N` check is always false (or only just barely false at the boundary).
- The check can be simplified or eliminated.

If you intended the check as a safety net, it's gone.

---

## Optimization 5: Dead Code From "If This, UB"

```c
void f(int *p, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += p[i];     // UB if p == NULL or i is out of bounds
    }
    if (p == NULL) {
        printf("p was null\n");
        return;
    }
    use(sum);
}
```

The compiler reasons:
- If `n > 0`, then `p[0]` is executed, requiring `p != NULL` for well-definedness.
- If `n <= 0`, the loop doesn't execute; can't say anything about `p`.
- For `n > 0`, the `if (p == NULL)` is always false. Eliminate.
- For `n <= 0`, the check is preserved.

Result: the null check works for `n <= 0` but not for `n > 0`. Subtle and surprising.

Even more subtle: the compiler might inline `f` into a caller where `n > 0` is provable, and remove the check there but preserve it in another call site where `n <= 0` is possible. The same function call can behave differently in different contexts.

---

## "What Happens If I Just Write This UB Code"

The pragmatic question: if I write code with UB, what *actually* happens?

It depends on:

1. **The compiler** (GCC vs Clang vs MSVC have different optimizers).
2. **The optimization level** (`-O0` typically preserves more; `-O2`/`-O3` exploit aggressively).
3. **The surrounding code** (the optimizer's deductions depend on what it can prove about the context).
4. **The exact UB pattern** (some triggers more aggressive optimizations than others).
5. **The phase of the moon** (sometimes new compiler versions introduce new optimizations that surprise old code).

For "common" UB (null dereferences, simple buffer overflows on x86-64), the behavior is often "crash with SIGSEGV." For "subtle" UB (signed overflow, strict aliasing, integer narrowing), the behavior can be "code silently does the wrong thing."

The pattern: **the more subtle the UB, the more likely the compiler will exploit it in surprising ways**. Loud UB (segfault on NULL) is hard to miss; quiet UB (an overflow check the compiler deleted) bites in production.

---

## A Real-World Example: Linux Kernel CVE-2008-1367

A function in the Linux kernel:

```c
int f(struct tun_struct *tun) {
    struct sock *sk = tun->sk;     // dereference tun
    if (!tun) return -EBADFD;       // check tun
    ...
}
```

The check `if (!tun)` is after `tun->sk`. The compiler reasoned: "if `tun` were NULL, the dereference would be UB; therefore tun is non-NULL." It removed the check.

But the function was called with `tun == NULL` in some code paths. Without the check, the dereference happened — the kernel had a NULL-pointer-dereference vulnerability that could be triggered by user code.

CVE-2008-1367. The fix: move the check before the dereference.

This is a real, documented case of a compiler optimization based on UB producing a security vulnerability in widely-deployed code.

---

## The Pragmatic Rules

1. **Write UB-free code.** This is the only safe approach.
2. **Don't write defensive checks after the operation they're meant to defend against.** They'll be optimized away.
3. **Use unsigned arithmetic for things that should wrap.** Wraparound is defined for unsigned, UB for signed.
4. **Initialize variables.** Reading uninitialized memory is UB.
5. **Check for null before dereferencing.** Not after.
6. **Use `memcpy` for type punning.** Not pointer casts.
7. **Enable sanitizers in development.** Catch UB at runtime.
8. **Compile with `-Wall -Wextra -Werror`.** Many warnings flag UB patterns.

These rules don't eliminate UB risk entirely, but they make most code UB-free in practice.

---

## Why The Compiler "Punishes" UB

It might feel like the compiler is being mean — "I wrote a defensive check; how dare it optimize it away!" But the compiler is following its rules. It can't tell which "defensive check" you intended and which is genuinely dead code. It optimizes uniformly.

The contract is:
- You promise to write code that doesn't trigger UB.
- The compiler promises to compile that code correctly and (often) aggressively.

If you break your side of the contract, the compiler is no longer bound to compile sensibly. Not because it's malicious, but because its reasoning chains depend on your promises being true.

This is the C language's bargain: speed in exchange for correctness discipline.

---

## Exercises

**Exercise 9.01.1** — Compile this code and run with input `2147483647`:

```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    int x = atoi(argv[1]);
    if (x + 1 > x) printf("yes\n"); else printf("no\n");
    return 0;
}
```

Try `gcc -O0` and `gcc -O2`. Compare.

**Exercise 9.01.2** — Construct the "null check after dereference" pattern and observe the compiler removing the check.

**Exercise 9.01.3** — Why is moving a defensive check before the operation it guards more reliable than after?

**Exercise 9.01.4** — Find the patched version of CVE-2008-1367 in the Linux kernel history. Identify what changed.

**Exercise 9.01.5** — Replace signed arithmetic with unsigned in a loop counter. Compare the resulting assembly. Did the compiler vectorize differently?

---

Next: `02-signed-overflow-ub.md` — the most-cited UB and the optimizer's exploitation of it.
