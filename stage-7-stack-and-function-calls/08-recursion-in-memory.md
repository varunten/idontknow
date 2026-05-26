# 7.08 — Recursion in Memory

## The Problem This File Solves

A recursive function calls itself. Each call gets its own stack frame with its own local variables. The CPU does not "remember" what `n` was at depth 3 vs depth 5 — those are separate slots in separate frames. This file shows the layout for a simple recursive function, the unwinding process, and why recursion fundamentally uses the stack.

---

## A Simple Recursion

```c
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

int main(void) {
    int r = factorial(4);
    return r;
}
```

Call sequence:

```
main calls factorial(4)
  factorial(4) calls factorial(3)
    factorial(3) calls factorial(2)
      factorial(2) calls factorial(1)
        factorial(1) returns 1
      factorial(2) returns 2 * 1 = 2
    factorial(3) returns 3 * 2 = 6
  factorial(4) returns 4 * 6 = 24
main gets 24
```

Each call has its own `n`. They are stored in separate stack frames.

---

## The Stack at Maximum Depth

At the moment `factorial(1)` is about to return, the stack looks like:

```
High address
                   ┌─────────────────────────┐
                   │  main's frame            │
                   │  - return address: <C runtime> │
                   │  - saved rbp             │
                   │  - r = ??? (not yet set)│
                   ├─────────────────────────┤
                   │  factorial(4)'s frame    │
                   │  - n = 4                 │
                   │  - return address: <main> │
                   │  - saved rbp             │
                   ├─────────────────────────┤
                   │  factorial(3)'s frame    │
                   │  - n = 3                 │
                   │  - return address: <fact(4)> │
                   │  - saved rbp             │
                   ├─────────────────────────┤
                   │  factorial(2)'s frame    │
                   │  - n = 2                 │
                   │  - return address: <fact(3)> │
                   │  - saved rbp             │
                   ├─────────────────────────┤
                   │  factorial(1)'s frame    │
                   │  - n = 1                 │
                   │  - return address: <fact(2)> │
                   │  - saved rbp             │
Low address (rsp)  └─────────────────────────┘
```

Five frames, one per active call. Each holds its own `n` and its own return address pointing back to where it was called.

---

## The Unwind

`factorial(1)` returns 1. The epilogue restores `rsp` and `rbp` to fact(2)'s frame, jumps to fact(2)'s post-call instruction.

`factorial(2)` resumes: `eax = 1` (the returned value), now multiplied by `n = 2`. `eax = 2`. Returns.

`factorial(3)` resumes: `eax = 2`, multiplied by `n = 3`. `eax = 6`. Returns.

`factorial(4)` resumes: `eax = 6`, multiplied by `n = 4`. `eax = 24`. Returns.

`main` gets `eax = 24`. Stores in `r`.

Visualizing the unwind:

```
Time →

t=0: main calls factorial(4). Frame for f(4) pushed.
t=1: f(4) calls f(3). Frame for f(3) pushed.
t=2: f(3) calls f(2). Frame for f(2) pushed.
t=3: f(2) calls f(1). Frame for f(1) pushed.
t=4: f(1) returns 1. Frame for f(1) popped.
t=5: f(2) computes 2 * 1 = 2, returns. Frame for f(2) popped.
t=6: f(3) computes 3 * 2 = 6, returns. Frame for f(3) popped.
t=7: f(4) computes 4 * 6 = 24, returns. Frame for f(4) popped.
t=8: main receives 24.
```

The stack grew to 5 frames at peak, then shrank back to 1 (main's). All the intermediate `n` values lived in their own frames; the chain of saved-return-addresses guides the unwind correctly.

---

## Each `n` Is Independent

A common beginner question: "If they all share the same code, how does each call have a different `n`?"

The answer: **`n` doesn't live in the code. It lives in a stack frame. Each call has its own frame.**

The code for `factorial` is one block in the text segment. Every call executes the same instructions. But the `mov [rbp - 4], edi` (storing `n` from the argument register into the local slot) writes to a *different stack address* each time — because `rbp` is different for each call.

So `factorial(4)`'s frame has `n = 4` at one address; `factorial(3)`'s frame has `n = 3` at another address. The same instruction (`mov [rbp - 4], edi`) accesses different memory because `rbp` differs.

---

## Recursion vs Iteration: The Same Logic, Different State

You can write `factorial` iteratively:

```c
int factorial_iter(int n) {
    int result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
```

This uses a single stack frame; `result` and `i` live in that frame. No recursion.

For the same `n`, the iterative version uses one frame of, say, 32 bytes. The recursive version uses N frames of 32 bytes each, where N is the recursion depth. For `n = 1000`, that's 32 KB of stack.

For small recursion depths (~hundreds), this is fine. For deep recursion (~thousands or more), it can blow the default 8 MB stack.

The advantage of recursion: it often expresses the algorithm more naturally (tree traversals, divide-and-conquer). The disadvantage: stack usage scales with depth, and pathological inputs cause overflow.

---

## Stack Overflow from Infinite Recursion

```c
int forever(int n) {
    return forever(n + 1);
}
```

No base case. Each call pushes a frame. Eventually the stack hits the guard page and faults:

```
$ ./recurse
Segmentation fault
```

Each frame is some number of bytes (depends on locals; ~32 for tiny functions). The 8 MB stack holds 8 MB / 32 = ~250,000 frames before overflow. With larger frames, fewer.

```
$ gdb ./recurse
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x000055555555512a in forever (n=87000) at recurse.c:2
(gdb) bt 5
#0  0x000055555555512a in forever (n=87000)
#1  0x0000555555555135 in forever (n=86999)
#2  0x0000555555555135 in forever (n=86998)
#3  0x0000555555555135 in forever (n=86997)
#4  0x0000555555555135 in forever (n=86996)
```

The backtrace shows the chain. Different frames at different `rbp`s, each with its own `n`.

---

## Deep but Bounded Recursion

Even with a base case, recursion can overflow if the depth is huge:

```c
int sum(int n) {
    if (n == 0) return 0;
    return n + sum(n - 1);
}

sum(10000000);   // overflow at default stack size
```

10 million frames × ~32 bytes = 320 MB, far exceeding 8 MB. The function blows up partway through.

The fix: rewrite as iteration, or use **tail call optimization** (next file) if applicable.

---

## Tree Recursion: Multiple Calls Per Frame

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

This makes two recursive calls per invocation. The call tree is much wider than for `factorial`, but at any given moment, the stack only holds the calls on the current path from `fib(n)` down to a leaf.

For `fib(40)`, the stack depth is 40 (the path to the deepest leaf), but the total number of *calls* is ~2^40 — an enormous number. The stack stays small; the runtime is exponential. (Memoization or iteration fixes the runtime.)

The principle: the stack depth equals the *depth of the recursion tree*, not the total number of calls.

---

## Mutual Recursion

Two functions calling each other recursively also work, with the stack alternating between them:

```c
bool is_even(int n) {
    if (n == 0) return true;
    return is_odd(n - 1);
}

bool is_odd(int n) {
    if (n == 0) return false;
    return is_even(n - 1);
}
```

`is_even(4)` calls `is_odd(3)` calls `is_even(2)` calls `is_odd(1)` calls `is_even(0)` returns true. The stack at peak holds 5 frames alternating between the two functions.

Mutual recursion uses the stack identically to single-function recursion. The CPU doesn't care which function — it just pushes frames.

---

## A Common Bug: Missing Base Case

```c
int countdown(int n) {
    return countdown(n - 1);
}

countdown(10);    // infinite recursion → stack overflow
```

No base case means every call recurses. The function never returns; the stack grows without bound.

Sanity check: every recursive function must have **at least one base case** that returns without recursing, and the recursive calls must move toward the base case. If `n` decreases each call and the base case is `n == 0`, every input eventually hits the base.

---

## Exercises

**Exercise 7.08.1** — Compile `factorial` (recursive) and run with `n = 10`. Use `gdb` to set a breakpoint at the function and step through. At maximum depth, use `bt` to show all the frames.

**Exercise 7.08.2** — Write `factorial` iteratively. Compare its stack usage to the recursive version.

**Exercise 7.08.3** — Write a tree-recursive function (`fib`, or a tree traversal). What is the maximum stack depth for a tree of N nodes?

**Exercise 7.08.4** — Construct a recursive function that overflows the stack at exactly depth ~50000. Measure each frame's size. Confirm the math: ~50000 frames × frame size ≈ 8 MB.

**Exercise 7.08.5** — Write a function with both `n` and a buffer `char buf[1024]` as locals. Recursive depth that overflows the stack is now... what? (Hint: frame size matters.)

---

Next: `09-tail-calls.md` — when the compiler can optimize a tail-recursive call into a jump, eliminating the stack growth.
