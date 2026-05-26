# 9.02 — Signed Overflow UB

## The Problem This File Solves

Signed integer overflow is undefined behavior under the C standard. The hardware (two's complement on x86-64) wraps deterministically, but the standard does not, and modern compilers exploit this gap. This file shows the specific optimizations enabled by signed-overflow UB and how to write code that doesn't trigger it.

---

## The Rule

From C17 §6.5p5:

> If an exceptional condition occurs during the evaluation of an expression (that is, if the result is not mathematically defined or not in the range of representable values for its type), the behavior is undefined.

For signed integer arithmetic, "not in the range" means: the mathematical result exceeds `INT_MAX` or is below `INT_MIN`. UB.

Examples:
- `INT_MAX + 1` → UB.
- `INT_MIN - 1` → UB.
- `INT_MIN / -1` → UB (overflows: result is `INT_MAX + 1`).
- `INT_MIN * -1` → UB.
- `1 << 31` for `int`: UB on 32-bit `int` (overflow into the sign bit).
- `(int)(some_long_value)` where the long value doesn't fit: implementation-defined (not UB, but variable).

For unsigned, the standard explicitly says arithmetic is modular: `UINT_MAX + 1 == 0`. Defined.

---

## The Optimizer Loves Signed Overflow UB

A non-exhaustive list of optimizations enabled by "signed overflow can't happen":

### 1. Loop Induction Variable Promotion

```c
for (int i = 0; i < n; i++) {
    arr[i] = 0;
}
```

The compiler can promote `i` to a 64-bit register (instead of using a 32-bit register and explicitly truncating). On x86-64, all general-purpose registers are 64-bit; using 32-bit operations requires explicit truncation (or relying on hardware behavior). With the assumption that `i` doesn't overflow, the compiler is free to use 64-bit arithmetic throughout, which often vectorizes better.

For unsigned `i`, the optimizer must preserve 32-bit wraparound semantics — limiting some vectorization opportunities.

### 2. Bounds Inference

```c
int compute(int x) {
    if (x < 0) return -1;
    int y = x * 2;
    if (y < 0) return -1;     // can be eliminated
    return y;
}
```

If `x >= 0` (from the first check), then `x * 2` is non-negative *unless* it overflows. Signed overflow is UB; the compiler assumes it doesn't happen. Therefore `y >= 0`. The second check is always false.

The eliminated check is a "defensive overflow check" the programmer wrote intending to catch the overflow case. The compiler removed it.

### 3. Strength Reduction Across Loop Iterations

```c
for (int i = 0; i < n; i++) {
    int idx = base + i * stride;
    arr[idx] = 0;
}
```

The compiler can replace the multiplication `i * stride` with addition (each iteration adds `stride` to the previous `idx`):

```
idx = base
for (...) {
    arr[idx] = 0;
    idx += stride;
}
```

This is valid because `i * stride` doesn't overflow (assumption); each step's `idx` is one stride larger than the previous.

For unsigned arithmetic, the optimization is still valid (wraparound is defined and matches), but the compiler may be more conservative.

### 4. Reassociation of Arithmetic

```c
int a = x + y + z;
```

Mathematically, `(x + y) + z` and `x + (y + z)` are equal. But for signed types, if `x + y` overflows in one grouping but not the other, results differ.

Under the UB assumption, the compiler can reassociate freely. Without it, the compiler must preserve the source-level order. Reassociation enables better instruction scheduling and SIMD.

---

## A Documented Loop Bug

```c
for (int i = 0; i <= INT_MAX; i++) {
    if (i + 1 > i) {
        // ...
    } else {
        printf("overflow at %d\n", i);
        break;
    }
}
```

The intent: count from 0 to `INT_MAX`, detecting overflow with `i + 1 > i`.

The compiler reasons:
- `i + 1 > i` would be false only on overflow.
- Signed overflow is UB; assume it doesn't happen.
- Therefore `i + 1 > i` is always true.
- The `else` branch is unreachable.

The `break` is removed. The loop runs forever (when `i` overflows to a negative number on x86-64, `i <= INT_MAX` is still true).

Reproduce:

```c
#include <stdio.h>
#include <limits.h>
int main(void) {
    for (int i = 0; i <= INT_MAX; i++) {
        if (i + 1 > i) ;
        else {
            printf("overflow at %d\n", i);
            return 0;
        }
    }
    printf("done\n");
    return 0;
}
```

Compile with `gcc -O0` and it terminates (with negative `i` from overflow). Compile with `gcc -O2` and it loops forever.

This is a real example, often used in compiler talks.

---

## Why The Hardware Wraps But C Doesn't

On x86-64, the `add` instruction performs modular arithmetic; signed overflow produces a defined (wrapping) result at the hardware level. So why doesn't C define it?

Because:

1. **Historical hardware variety.** Pre-x86, some machines used signed magnitude or ones' complement. Their "overflow" behavior differed.
2. **Optimization gains.** UB-based reasoning enables aggressive optimizations (above).
3. **Tradition.** The C standard committee has been reluctant to remove UB even when hardware standardized.

In C23, signed types are required to be two's complement. But signed overflow remains UB. The standard distinguishes "the *representation* of negative numbers is two's complement" from "overflow behavior is defined" — only the former is mandated.

Some compilers offer flags to define overflow behavior: GCC's `-fwrapv` makes signed overflow wrap (like unsigned). It disables some optimizations. Use it if you have legacy code that relies on overflow behavior; better, fix the code to not rely on UB.

---

## How to Write UB-Free Signed Arithmetic

### Option 1: Compiler Builtins

GCC and Clang provide:

```c
bool overflow = __builtin_add_overflow(a, b, &result);
bool overflow = __builtin_sub_overflow(a, b, &result);
bool overflow = __builtin_mul_overflow(a, b, &result);
```

These compute the operation; return true if overflow occurred (and the stored result is wrapping); return false if not (and result is exact).

On x86-64, these compile to a single instruction plus a flag check — no slower than unchecked arithmetic.

Use these for production-critical signed arithmetic.

### Option 2: Pre-Checks

```c
bool safe_add(int a, int b, int *out) {
    if (b > 0 && a > INT_MAX - b) return false;
    if (b < 0 && a < INT_MIN - b) return false;
    *out = a + b;
    return true;
}
```

The checks themselves don't overflow because `INT_MAX - b` (for `b > 0`) is in `[0, INT_MAX]` and `INT_MIN - b` (for `b < 0`) is in `[INT_MIN, 0]`. The checks are well-defined.

### Option 3: Compute With Wider Types

```c
int32_t a, b, c;
int64_t wide = (int64_t)a + b;
if (wide < INT32_MIN || wide > INT32_MAX) return ERR_OVERFLOW;
c = (int32_t)wide;
```

Works for 8/16/32-bit, doesn't for 64-bit (no wider standard type).

### Option 4: Use Unsigned for Wraparound Semantics

If you genuinely want modular arithmetic:

```c
unsigned int sum = (unsigned)a + (unsigned)b;
```

Unsigned overflow is defined. The bits are the same as signed wraparound. If you need a signed interpretation, convert at the end:

```c
int signed_sum;
memcpy(&signed_sum, &sum, sizeof(int));
```

(`memcpy` to avoid strict aliasing UB — Stage 9.05.)

---

## Mistakes That Cause Signed Overflow

1. **Loop counters reaching `INT_MAX`**:

   ```c
   for (int i = 0; i <= upper_bound; i++) { ... }
   // if upper_bound == INT_MAX, i++ overflows on the last iteration
   ```

   Use `<` instead of `<=`, or use `size_t`.

2. **Integer arithmetic with user input**:

   ```c
   int total = price * quantity;       // overflow if price * quantity > INT_MAX
   ```

   Use checked arithmetic.

3. **Computing array sizes**:

   ```c
   int *arr = malloc(n * sizeof(int));     // n * sizeof(int) could overflow
   ```

   Use `calloc(n, sizeof(int))`, which checks for overflow.

4. **Negating `INT_MIN`**:

   ```c
   int abs_x = (x < 0) ? -x : x;     // -x overflows when x == INT_MIN
   ```

   Use `(unsigned)x` or check explicitly.

5. **Multiplying `int` by `int`**:

   ```c
   int product = a * b;     // common overflow source
   ```

   Use `int64_t` intermediate or `__builtin_mul_overflow`.

---

## A Mental Habit

For every `+`, `-`, `*`, `<<`, ask: **can the result exceed the type's range?**

- If yes and the type is signed: UB. Fix.
- If yes and the type is unsigned: defined (wraps). May still be a bug if you didn't want wrapping.
- If no: safe.

This habit, combined with sanitizer-enabled testing, catches the vast majority of overflow bugs.

---

## Exercises

**Exercise 9.02.1** — Compile the "infinite loop" example with `-O0` and `-O2`. Confirm the different behavior.

**Exercise 9.02.2** — Rewrite the loop to use `unsigned` or `__builtin_add_overflow`. Verify it terminates correctly under both optimization levels.

**Exercise 9.02.3** — Build a wrapper `int safe_add(int, int, int *)` that checks for overflow using pre-checks. Test on boundary cases (`INT_MAX + 1`, `INT_MIN - 1`, `INT_MAX + INT_MAX`).

**Exercise 9.02.4** — Use UBSan (`-fsanitize=undefined`) to detect signed overflow in a sample buggy program. Quote the output.

**Exercise 9.02.5** — Why does `gcc -fwrapv` slow down code? List one optimization that requires the assumption of no overflow.

---

Next: `03-out-of-bounds-access-ub.md` — array overflow and the assumptions the compiler can make.
