# 7.09 — Tail Calls

## The Problem This File Solves

A **tail call** is a function call that is the very last operation in its caller — the caller has nothing to do after the callee returns except return itself. The optimizer can transform this pattern into a jump, reusing the current stack frame instead of pushing a new one. With **tail call optimization (TCO)**, tail-recursive functions use O(1) stack space instead of O(N). This file explains the pattern and the limits.

---

## What Counts as a Tail Call

```c
int g(int x);

int f(int x) {
    return g(x + 1);    // tail call: call to g, return its result, do nothing else
}
```

`g(x + 1)` is in **tail position**: after `g` returns its value, `f` immediately returns the same value. There is no work for `f` to do after the call.

Contrast:

```c
int f(int x) {
    return g(x + 1) + 1;    // NOT a tail call: after g returns, f adds 1
}
```

The `+1` happens after `g` returns, so `f` must keep its frame alive until `g`'s value is available. Not a tail call.

```c
void f(void) {
    g();
    g();    // NOT a tail call: another statement follows
}
```

Not a tail call — there's another operation after.

Tail position is strictly: "the value returned by the callee is immediately the value returned by the caller, with no further computation."

---

## Tail Call Optimization (TCO)

A compiler that performs TCO converts a tail call into a `jmp` instead of a `call`:

Without TCO:

```
f:
    ; setup arguments for g
    call g           ; push return address, jump to g
    ; (when g returns, we're back here, with g's value in eax)
    leave            ; tear down f's frame
    ret              ; return to caller, with eax as f's return value
```

With TCO:

```
f:
    ; setup arguments for g
    leave            ; tear down f's frame FIRST
    jmp g            ; jump to g; g's frame replaces f's
                     ; when g returns, control goes directly to f's caller
```

The key change: `f` tears down its frame before calling `g`, then `jmp`s instead of `call`s. `g` runs with f's slot already gone; its own frame replaces f's. When `g` returns, the return goes to f's caller, skipping over f entirely.

Net effect: the stack depth doesn't grow. f's frame is recycled for g's.

---

## Tail Recursion Becomes Iteration

```c
int factorial_tail(int n, int acc) {
    if (n <= 1) return acc;
    return factorial_tail(n - 1, n * acc);    // tail call
}

int factorial(int n) {
    return factorial_tail(n, 1);
}
```

The recursive call is in tail position. With TCO, the function uses constant stack space, just like a loop:

```
factorial_tail(5, 1)
→ factorial_tail(4, 5)
→ factorial_tail(3, 20)
→ factorial_tail(2, 60)
→ factorial_tail(1, 120)
→ return 120
```

Each call replaces the previous frame. No stack growth. Equivalent to:

```c
int factorial_iter(int n) {
    int acc = 1;
    while (n > 1) {
        acc *= n;
        n--;
    }
    return acc;
}
```

With TCO, the compiler may even compile both to the same code.

---

## When the Compiler Applies TCO

Compiler support is **implementation-defined**:

| Compiler | TCO Support |
|----------|-------------|
| GCC       | At `-O2` and above, applies TCO where possible. |
| Clang     | Similar to GCC. |
| MSVC      | Limited TCO support. |
| Functional languages (Scheme, Haskell, Erlang) | Guaranteed by language standard. |

C and C++ do **not** require TCO. Even if the call is in tail position, the compiler may choose not to optimize. Relying on TCO for correctness (i.e., to avoid stack overflow) is risky for portable C code.

To check whether GCC applied TCO: compile with `-O2` and inspect the assembly. Look for `jmp` where you'd expect `call` for the recursive case.

---

## Conditions Required for TCO

The compiler can apply TCO when:

1. The call is in tail position (no work after).
2. The callee doesn't need access to the caller's stack-allocated objects (no `&local` passed in).
3. The caller has no local variables that need to persist past the call (which is automatic if it's truly tail position).
4. The calling convention allows replacing the caller's stack frame with the callee's (usually true for same-platform same-signature calls).

In practice, conditions (1) and (2) are the binding constraints. Tail calls with `&local` parameters won't be TCO'd because the local must exist until the callee returns, and TCO discards the local.

---

## Why C Doesn't Guarantee TCO

Several reasons:

1. **C-specific reasons**: pointers to local variables, `va_list` capturing arguments by pointer, and other features make safe TCO hard to verify in general.
2. **Historical**: when C was designed (1972), TCO wasn't a common optimizer technique. The standard never mandated it.
3. **Debugging**: TCO erases stack frames, so debuggers can't show the full call chain. Some developers prefer the unoptimized trace.

Functional languages need TCO for many algorithms to be expressible without "for loops"; they bake it into the standard. C uses loops explicitly, so the need is weaker.

---

## Manual TCO: Rewrite as Iteration

If you can't rely on the compiler, rewrite tail-recursive functions as loops:

```c
// Tail-recursive version
int factorial_tail(int n, int acc) {
    if (n <= 1) return acc;
    return factorial_tail(n - 1, n * acc);
}

// Iterative version (manual TCO)
int factorial_iter(int n) {
    int acc = 1;
    while (n > 1) { acc *= n; n--; }
    return acc;
}
```

The iterative version uses constant stack regardless of `n`. It is the C-idiomatic form.

For deeper algorithms that are awkward iteratively (tree traversals), use an explicit stack data structure to hold pending work.

---

## Mutual Tail Recursion

If two functions tail-call each other, TCO can apply too:

```c
bool is_even(int n) {
    if (n == 0) return true;
    return is_odd(n - 1);     // tail call
}

bool is_odd(int n) {
    if (n == 0) return false;
    return is_even(n - 1);    // tail call
}
```

With TCO, this uses constant stack — each call replaces the previous. Without, you'd hit a stack overflow for large `n`.

Mutual recursion is harder for the compiler to optimize than self-recursion (the optimizer has to see both functions). GCC at `-O2` can do it in some cases but not all.

---

## Why a Verbose Variable Trail Can Defeat TCO

```c
int recurse(int n) {
    char buf[1024];
    if (n == 0) return 0;
    return recurse(n - 1);    // appears tail position
}
```

The `char buf[1024]` is a local. It can't be discarded before the recursive call because... actually, in this code, it can — the buffer is never used. A smart compiler can see this and TCO.

But:

```c
int recurse(int n, char *parent_buf) {
    char buf[1024];
    fill(buf);
    if (n == 0) return 0;
    return recurse(n - 1, buf);    // passes &buf — not tail-call-able
}
```

The recursive call passes a pointer to the local `buf`. The callee needs the buffer to exist; the caller's frame can't be discarded. TCO is impossible here.

The general lesson: TCO is fragile. Subtle source-level changes (adding a `&local` parameter) can disable it.

---

## A Worked Example: With and Without TCO

```c
int sum(int n, int acc) {
    if (n == 0) return acc;
    return sum(n - 1, acc + n);
}
```

Compiled with `gcc -O2 -S`:

```asm
sum:
.L2:
    add esi, edi          ; acc += n
    sub edi, 1            ; n -= 1
    jne .L2               ; if n != 0, loop
    mov eax, esi          ; return acc
    ret
```

The recursive call became a loop (`.L2`). No `call sum`, no stack growth. Pure TCO.

Compiled with `gcc -O0 -S` (no optimization):

```asm
sum:
    push rbp
    mov rbp, rsp
    sub rsp, 16
    mov [rbp - 4], edi
    mov [rbp - 8], esi
    cmp DWORD PTR [rbp - 4], 0
    jne .L2
    mov eax, [rbp - 8]
    jmp .L3
.L2:
    mov eax, [rbp - 4]
    add eax, [rbp - 8]
    mov edx, eax
    mov eax, [rbp - 4]
    sub eax, 1
    mov esi, edx
    mov edi, eax
    call sum                ; recursive call: stack grows
    ; ...
.L3:
    leave
    ret
```

Without optimization, the recursive call is a real `call`. The stack grows with each recursion. Easy to overflow.

---

## Practical Advice

1. **Prefer iteration in C.** Loops are explicit, idiomatic, and don't depend on TCO.
2. **For algorithmic clarity, use recursion freely on small inputs.** A tree traversal that goes 50 levels deep is fine on any stack.
3. **For deep recursion with simple state, convert to iteration manually.** Don't trust TCO for correctness.
4. **If you must use recursion on large inputs, profile.** Check stack usage with `ulimit -s` or `pthread_attr_getstacksize`. Increase if needed.

---

## Exercises

**Exercise 7.09.1** — Write a tail-recursive factorial. Compile with and without `-O2`. Compare the assembly. Does the optimizer apply TCO?

**Exercise 7.09.2** — Test the tail-recursive `sum(n, 0)` on `n = 1000000` with and without `-O2`. Does it overflow at one but not the other?

**Exercise 7.09.3** — Why is TCO not guaranteed in C? Give one reason from the standard's perspective and one from practical compiler implementation.

**Exercise 7.09.4** — Show by example: a recursive function in tail position that the compiler **cannot** TCO. Explain why.

**Exercise 7.09.5** — Functional languages (Scheme, Haskell) require TCO. Speculate on what features of those languages make TCO universally applicable.

---

Next: `10-stack-overflow.md` — the final mechanism, with the guard page, the symptoms, and the fixes.
