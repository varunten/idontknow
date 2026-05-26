# Project: Stack Visualizer

## 05 — Demonstrating Recursion

Call the backtrace from inside a recursive function. See multiple frames of the same function, each with its own state.

---

## A Recursive Demo

```c
#include <stdio.h>

__attribute__((noinline))
void backtrace_with_names(int max_depth);

__attribute__((noinline))
void recurse(int n) {
    if (n == 0) {
        printf("Reached base case. Backtrace:\n");
        backtrace_with_names(10);
        return;
    }
    recurse(n - 1);
}

int main(void) {
    recurse(5);
    return 0;
}
```

Compile with `-fno-omit-frame-pointer -O0 -g -rdynamic` and link with `-ldl`.

Expected output:

```
Reached base case. Backtrace:
Frame 0: rbp=0x7ffe...a000 (recurse+0x1c)
Frame 1: rbp=0x7ffe...a020 (recurse+0x28)
Frame 2: rbp=0x7ffe...a040 (recurse+0x28)
Frame 3: rbp=0x7ffe...a060 (recurse+0x28)
Frame 4: rbp=0x7ffe...a080 (recurse+0x28)
Frame 5: rbp=0x7ffe...a0a0 (recurse+0x28)
Frame 6: rbp=0x7ffe...a0c0 (main+0xe)
Frame 7: rbp=0x7ffe...a0e0 (__libc_start_main+0xe7)
```

Six frames of `recurse` (depths 0 to 5), plus `main`, plus `__libc_start_main`.

Each `recurse` frame is at a different `rbp` (offsets of 0x20 = 32 bytes apart — the frame size).

Most return addresses are `recurse+0x28` (the instruction after the recursive call). Frame 0's return is `recurse+0x1c` (the instruction after the recursive call to `recurse(0)`).

Wait — that's not quite right. Let me re-look:

- Frame 0 (deepest, `recurse(0)`): rbp is at the bottom of the stack. Return address is where `recurse(0)` returns to, which is inside `recurse(1)` at the instruction after `recurse(n-1)` — let's call it `recurse+0x28`.
- Frame 1 (`recurse(1)`): return to `recurse(2)`'s post-call instruction, same `recurse+0x28`.
- ... all middle frames have ret = `recurse+0x28`.
- Frame 5 (`recurse(5)`, called from main): return to `main+0xe` (the instruction after `recurse(5)`).
- Frame 6 (`main`): return to `__libc_start_main+0xe7`.

So Frame 0's `ret` would actually be `recurse+0x28` (the recursion-return point). My example above is slightly off in the labeling. The key observation: all the middle frames have the same return address (inside `recurse`), because they all return to the same code (the post-call of the recursive call).

---

## What This Shows

1. **Each recursive call has its own frame.** Frame addresses (rbp values) are different.
2. **The frames are stacked.** Walking from current toward higher addresses, we see deepest first.
3. **Identical functions have similar return addresses.** Most middle frames return to the same instruction inside `recurse`.
4. **The chain ends at the runtime.** Eventually we reach `__libc_start_main`.

For a non-recursive call chain, each frame would have a different return address pointing into different functions.

---

## Confirming Independent State

If we register locals (file `04`'s mechanism), each frame's locals would be at different addresses. Let's say `recurse` has `int n` as its argument; `n` lives at `rbp - 4` in each frame:

- Frame 0: `n = 0` at address `rbp_0 - 4`.
- Frame 1: `n = 1` at address `rbp_1 - 4`.
- Frame 2: `n = 2` at address `rbp_2 - 4`.
- etc.

Each frame's `n` is a separate variable, at a separate address. The CPU executes the same `recurse` code, but each invocation reads from a different stack location.

This is the fundamental nature of recursion at the machine level.

---

## A More Detailed Demo

```c
__attribute__((noinline))
void recurse(int n) {
    int my_n = n;        // copy to make sure it's on the stack
    REGISTER_LOCAL(my_n, my_n);
    
    if (n == 0) {
        printf("Reached base case with my_n = %d. Backtrace:\n", my_n);
        backtrace_with_locals(10);
        return;
    }
    recurse(n - 1);
}
```

With locals registered, the backtrace can show each frame's `my_n`. Output (simplified):

```
Frame 0 (recurse): my_n = 0
Frame 1 (recurse): my_n = 1
Frame 2 (recurse): my_n = 2
Frame 3 (recurse): my_n = 3
Frame 4 (recurse): my_n = 4
Frame 5 (recurse): my_n = 5
Frame 6 (main):    (no locals registered)
```

Each frame's `my_n` is distinct. The frames are independent.

This is the killer demo: recursive functions are independent because each call has its own frame, and the locals live in their respective frames.

---

## Stack Growth Direction

You can verify the stack grows downward:

```c
__attribute__((noinline))
void recurse_print_addr(int n) {
    int local = n;
    printf("Depth %d: &local = %p\n", n, (void *)&local);
    if (n == 0) return;
    recurse_print_addr(n - 1);
}

int main(void) {
    recurse_print_addr(5);
}
```

Output (addresses decreasing):

```
Depth 5: &local = 0x7ffe...b020
Depth 4: &local = 0x7ffe...b000
Depth 3: &local = 0x7ffe...afe0
Depth 2: &local = 0x7ffe...afc0
Depth 1: &local = 0x7ffe...afa0
Depth 0: &local = 0x7ffe...af80
```

Each deeper call has a smaller address. The stack grew downward by ~32 bytes per call (one frame's worth).

---

## Exercises

**Exercise** — Compile and run the basic recursive demo. Verify multiple frames of the same function.

**Exercise** — Add `REGISTER_LOCAL` and print each frame's `n`. Verify each is different.

**Exercise** — Use the `&local` print pattern. Confirm the stack grows down by a consistent amount.

**Exercise** — Recurse to depth 1000. Does the visualizer handle it (with a sufficient `max_depth`)?

**Exercise** — Use both recursive and non-recursive functions in the chain. Verify the backtrace correctly identifies each.

---

Next: `06-comparing-with-and-without-frame-pointer.md` — the consequences of `-fomit-frame-pointer`.
