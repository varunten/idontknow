# 9.07 — What Compilers Do With UB

## The Problem This File Solves

This file collects real-world UB-based optimizations from GCC and Clang. Each is a documented transformation with an explicit before/after, showing how the compiler's reasoning about UB shapes the generated code.

---

## Optimization 1: Overflow Check Elimination

Before:

```c
int sum_check(int a, int b) {
    int sum = a + b;
    if (sum < a) return -1;     // overflow check
    return sum;
}
```

After (`gcc -O2`):

```c
int sum_check(int a, int b) {
    return a + b;     // check removed
}
```

Reasoning: `sum < a` would be true only if signed overflow occurred. UB; assumed not to happen. Check is dead.

The programmer's defensive check is silently removed. If overflow happens, the function returns the wrapped result instead of `-1`.

Fix: use `__builtin_add_overflow`:

```c
int sum_check(int a, int b) {
    int sum;
    if (__builtin_add_overflow(a, b, &sum)) return -1;
    return sum;
}
```

The builtin compiles to a single instruction with flag check; not optimized away.

---

## Optimization 2: Loop Vectorization Past Bounds

Before:

```c
for (int i = 0; i < n; i++) {
    arr[i] *= 2;
}
```

After (vectorized):

```c
__m128i *vec = (__m128i *)arr;
for (int i = 0; i < n/4; i++) {
    vec[i] = _mm_slli_epi32(vec[i], 1);
}
// tail handling for the last n%4 elements
```

The compiler processes 4 ints at a time using SSE. It assumes:
- `i` doesn't overflow (signed UB).
- The array has at least `n` elements (out-of-bounds is UB).

Sometimes the vectorized code reads or writes slightly past the array (the "tail" handling has subtle implications). The compiler ensures the writes don't corrupt unrelated data (it tracks lane masks), but the reads may go past `arr[n-1]`.

This is generally safe because the bytes past the array are usually mapped (within the same page), but it's a subtle reliance on "the array's allocation is at least page-sized" or similar.

---

## Optimization 3: Null Check Elimination After Dereference

Before:

```c
int f(int *p) {
    int x = *p;
    if (p == NULL) return -1;
    return x;
}
```

After:

```c
int f(int *p) {
    return *p;     // if p is NULL, crash; check removed
}
```

Reasoning: `*p` is UB if `p` is NULL. By assumption, `p != NULL`. Check is dead.

This is the CVE-2008-1367 pattern (Stage 9.01).

---

## Optimization 4: Loop Counter Widening

Before (32-bit operations):

```c
for (int i = 0; i < n; i++) {
    arr[i] = i;
}
```

After (64-bit operations):

```c
int64_t i;
for (i = 0; i < n; i++) {
    arr[i] = (int)i;     // promote i to 64-bit, narrow on store
}
```

The compiler widens `i` to 64 bits to use the 64-bit registers (smaller code, no truncation). Valid only if `i` doesn't overflow (signed UB ensures this).

Without UB-based reasoning, the compiler would have to preserve 32-bit wraparound semantics, limiting the optimization.

---

## Optimization 5: Strict Aliasing Optimization

Before:

```c
void f(int *a, float *b) {
    *a = 42;
    *b = 3.14f;
    int x = *a;
    use(x);
}
```

After (`-O2 -fstrict-aliasing`, the default):

```c
void f(int *a, float *b) {
    *a = 42;
    *b = 3.14f;
    use(42);     // x = *a is removed; we know it's still 42
}
```

The store through `float *b` cannot affect the int at `*a` (strict aliasing). The reload is dead.

If the caller passed the same pointer twice (`f(&x, (float *)&x)`), the optimization is wrong. The store through `b` actually overwrites `*a`. The optimized code uses the stale value.

To disable: `-fno-strict-aliasing`. Slows code slightly; safe for code that intentionally violates strict aliasing.

---

## Optimization 6: Dead Store Elimination of Security-Critical Code

Before:

```c
void clear_secret(char *key, size_t len) {
    memset(key, 0, len);     // zero out sensitive data
}

void process(void) {
    char key[32];
    get_key(key);
    use_key(key);
    clear_secret(key, 32);     // zero before returning
    // key is no longer accessible
}
```

The `clear_secret` call after `use_key` is a "dead store" — the data is never read again. The optimizer may remove it as dead code.

```c
void process(void) {
    char key[32];
    get_key(key);
    use_key(key);
    // memset removed!
}
```

Result: the sensitive data remains in memory (on the stack) until overwritten by subsequent code. Security regression.

Workaround: use `memset_s` (C11 annex K) or `explicit_bzero` (POSIX 2018, glibc 2.25+) — functions specifically designed to not be eliminated by the optimizer.

```c
explicit_bzero(key, 32);     // guaranteed to clear
```

Or, use `volatile` to make the writes "observable":

```c
volatile char *p = key;
for (size_t i = 0; i < 32; i++) p[i] = 0;
```

Volatile prevents the optimizer from removing the writes.

This is a documented optimization that has caused real security issues. See CWE-244 "Improper Clearing of Heap Memory Before Release."

---

## Optimization 7: Constant Propagation Through UB

```c
int g(int *p) {
    if (p == NULL) return -1;
    *p = 42;
    return *p;
}

// caller:
int x;
g(&x);
// here, x == 42, regardless of whether the compiler sees the path
```

The compiler may inline `g` into the caller. Now it sees:

```c
int x;
if (&x == NULL) return -1;    // &x is not NULL; check eliminated
*(&x) = 42;
int r = *(&x);
```

After dead-store optimization: just `x = 42`. The function call is gone.

Inlining + UB-based reasoning often eliminates entire function calls.

---

## Optimization 8: Loop Termination Inference

```c
for (int *p = arr; *p; p++) {
    process(*p);
}
```

The loop reads `*p` to check the condition. If `p` ever became invalid (past the end of the array), the read would be UB.

The compiler reasons: `p` stays in valid range. Therefore the loop terminates (assuming the array contains a 0).

If the array doesn't contain a 0, the loop runs forever, eventually hitting unmapped memory. Compiler doesn't check this.

---

## Optimization 9: Reordering Around Type-Punned Accesses

Before:

```c
int x = 10;
float *f = (float *)&x;
*f = 3.14f;     // strict aliasing violation
return x;
```

The optimizer may reason: "x is `int`; `*f = 3.14f` is through `float *`; doesn't affect x." Therefore `return x` returns 10.

Or: it may detect the violation and emit correct code. Behavior is undefined.

Either way, the programmer's intent ("treat x's bytes as float, then read back as int") is not honored. Use `memcpy` or unions.

---

## Optimization 10: Division Optimization After Sign Check

Before:

```c
int divide(int a, int b) {
    if (b == 0) return -1;
    return a / b;
}
```

After:

```c
int divide(int a, int b) {
    if (b == 0) return -1;
    return a / b;     // no further check
}
```

Division by zero is UB. The compiler doesn't need to insert a runtime check for `b == 0` after the explicit check. The optimizer trusts the programmer.

This is benign — the check is what the programmer wanted. But removing the check (e.g., by accident) re-enables UB.

---

## Patterns That Are Safe From Optimization

Several patterns are intentionally not optimized away by reasonable compilers:

1. **`volatile` reads and writes**: declared as not-removable.
2. **Atomic operations**: have sequencing semantics the optimizer respects.
3. **Signal handlers** (with appropriate volatile / atomic usage).
4. **`memset` of memory whose address escapes**: the compiler is more conservative because some external code might observe.

For security-critical code, mark sensitive variables `volatile` or use the special "scrubbing" functions to ensure the compiler doesn't optimize away your defenses.

---

## How To Verify A Specific Optimization Happened

```bash
gcc -O2 -S code.c -o code.s     # generate assembly
```

Read the assembly. Look for the operations you expected (the checks, the loads, the stores). If they're missing, the compiler optimized.

```bash
gcc -O2 -fdump-rtl-all code.c
```

Dumps intermediate representations showing optimization steps.

For specific transformations: `-fno-strict-aliasing`, `-fwrapv` (signed overflow wraps), `-fno-delete-null-pointer-checks` (don't elide null checks after dereferences). These disable specific UB-based optimizations.

---

## A Survey of Compiler Behavior

| UB Type             | Common optimization                              |
|---------------------|--------------------------------------------------|
| Signed overflow     | Loop counter widening, overflow check elimination |
| Null dereference    | Elimination of post-dereference null checks       |
| Strict aliasing     | Reload elimination across different-type stores  |
| Out-of-bounds       | Loop bound inference, vectorization assumptions  |
| Uninitialized read  | Path-based deduction; "if read, then path X took" |
| Division by zero    | Branch elimination after explicit check          |
| Use-after-free      | Limited (the optimizer rarely "sees" UAF directly) |
| Dead store of secret| Removal of "useless" memset                       |

---

## End of Stage 9

You now understand undefined behavior in C:

- UB is permission, not a guaranteed crash.
- The compiler optimizes based on "UB doesn't happen" — removing defensive code, vectorizing loops, propagating constants.
- Specific UB categories (signed overflow, out-of-bounds, use-after-free, strict aliasing, uninitialized reads) each enable specific optimizations.
- Sanitizers (ASan, MSan, UBSan) catch UB at runtime in development.
- Defensive coding requires understanding what the compiler can assume.

---

## Exercises

**Exercise 9.07.1** — Compile each of the optimization examples in this file with `-O0` and `-O2`. Capture the assembly. Identify the specific instructions that were eliminated.

**Exercise 9.07.2** — Construct the "secret-clearing optimized away" example. Verify with assembly. Then use `explicit_bzero` and verify the write survives.

**Exercise 9.07.3** — Find a real UB-related CVE in a major open-source project. Describe the bug and the fix.

**Exercise 9.07.4** — How does `-fwrapv` change the generated code for a tight loop with signed counters? Measure performance.

**Exercise 9.07.5** — Read the GCC documentation for UB-based optimizations (`-fstrict-aliasing`, `-fdelete-null-pointer-checks`, etc.). List three you didn't know about.

---

Next: `08-sanitizers-and-detection.md` — the runtime tools that catch UB.
