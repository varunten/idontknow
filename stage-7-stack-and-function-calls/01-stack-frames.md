# 7.01 — Stack Frames

## The Problem This File Solves

Each function call has a **stack frame** (also called an **activation record**): a contiguous block of stack memory holding the function's locals, saved registers, the return address, and (sometimes) the saved frame pointer. This file shows the structure of a single frame and the layout conventions on x86-64.

---

## What a Frame Contains

A function's stack frame typically contains:

1. **The saved frame pointer** (the caller's `rbp`).
2. **The return address** — the instruction pointer to jump back to after this function returns.
3. **Saved callee-saved registers** — registers the function will modify but must restore on return.
4. **Local variables** — the function's `int x`, `char buf[100]`, etc.
5. **Function arguments beyond the register limit** — the 7th, 8th, etc. arguments on x86-64.
6. **Spill space** — temporary storage when the compiler runs out of registers.
7. **Alignment padding** — to keep `rsp` 16-byte aligned at function boundaries.

The exact ordering depends on the calling convention (Stage 7.04). On x86-64 Linux (System V ABI), the layout from high to low addresses is approximately:

```
High address  ┌───────────────────────┐
              │  Arguments 7+         │  ← passed by caller (above the call)
              ├───────────────────────┤
              │  Return address       │  ← pushed by the `call` instruction
              ├───────────────────────┤
              │  Saved rbp            │  ← pushed by function prologue
              ├───────────────────────┤  ← new rbp points here
              │  Saved callee regs   │
              ├───────────────────────┤
              │  Local variables      │
              ├───────────────────────┤
              │  Spill / temporary    │
Low address   └───────────────────────┘  ← new rsp
```

The frame's "top" (highest address) is the saved frame pointer or the return address. The frame's "bottom" (lowest address) is `rsp`. The frame size = total bytes between them.

---

## A Simple Function's Frame

```c
int compute(int a, int b) {
    int x = a + b;
    int y = x * 2;
    return y;
}
```

`a` and `b` are passed in registers (`edi` and `esi` on x86-64). `x` and `y` are locals; they need stack space. Let's see the frame.

On x86-64 with `-O0` (no optimization), the compiler typically generates:

```asm
compute:
    push   rbp                   ; save caller's frame pointer
    mov    rbp, rsp              ; set new frame pointer
    sub    rsp, 16               ; reserve 16 bytes for locals

    mov    [rbp - 20], edi       ; save a
    mov    [rbp - 24], esi       ; save b
    mov    eax, [rbp - 20]
    add    eax, [rbp - 24]
    mov    [rbp - 4], eax        ; x = a + b
    mov    eax, [rbp - 4]
    add    eax, eax              ; eax *= 2
    mov    [rbp - 8], eax        ; y = x * 2
    mov    eax, [rbp - 8]

    leave                        ; mov rsp, rbp; pop rbp
    ret
```

Frame layout (high to low):

```
Offset from rbp   Content
+8                Return address (pushed by `call`)
0                 Saved rbp (pushed by prologue)
-4                x (int, 4 bytes)
-8                y (int, 4 bytes)
-20               a (saved from edi; outside the "reserved 16" — actually a quirk of -O0)
-24               b (saved from esi)
                  ↑ rsp (after sub rsp, 16) — wait, this is below the actual usage
```

Note: real compiler output is messier than this clean picture, especially at `-O0`. Optimized code may keep variables in registers and skip the spill to stack entirely. The pattern is:

- Prologue: save caller's `rbp`, establish new `rbp`, subtract from `rsp` to reserve space.
- Body: access locals at offsets from `rbp`.
- Epilogue: restore `rbp` and `rsp` (`leave`), return (`ret`).

---

## Frame Pointer (`rbp`) vs Stack Pointer (`rsp`)

In a function with a frame pointer:

- `rbp` is a **stable** anchor — it doesn't change during the function's body. Locals are at fixed offsets from `rbp`.
- `rsp` may move during the function (function calls push/pop arguments).

Without a frame pointer (`-fomit-frame-pointer`, common at `-O2`):

- `rbp` is freed for general use as another general-purpose register.
- Locals are accessed at offsets from `rsp`.
- `rsp` is more dynamic — the compiler tracks its position at each instruction.

The benefit of omitting the frame pointer: one extra general-purpose register (registers are scarce on x86-64).

The cost: harder to debug. Stack unwinding (for `printf`-style debugging, exception handling, backtraces) requires knowing each frame's bounds; with frame pointers, this is a simple chain. Without, you need DWARF debug info or other mechanisms.

We'll cover this in `02-the-stack-pointer-and-frame-pointer.md`.

---

## The Two Pointers Visually

```
                    [Frame 2 - currently executing]
       rsp (low addr) → ┌─────────────────────────┐
                        │  spill / local vars     │
                        │                          │
                        │                          │
       rbp           →  │  saved rbp from frame 1 │
                        ├─────────────────────────┤
                        │  return addr from f1    │
                        ├─────────────────────────┤   ← f2's arguments passed on stack
                        │  arg7 from caller       │
                        │  arg8 from caller       │
                        ├─────────────────────────┤
                        │                          │   ← Frame 1
                        │  caller's locals        │
                        │  caller's saved regs    │
                        │  saved rbp from f0      │
                        ├─────────────────────────┤
                        │  return addr from f0    │
                        ├─────────────────────────┤
                        ...
       (high addr)      └─────────────────────────┘
```

Each frame is bounded by a saved `rbp` (which links to the previous frame) and a return address (which links to the previous instruction pointer).

---

## Frame Size

The compiler computes a frame's size at compile time based on:

- The sum of local variable sizes.
- Padding for alignment.
- Spill space for register pressure.
- Reserved stack space for any function calls this function makes (some ABIs).

The total frame size is a fixed value for each function. It's encoded in the prologue's `sub rsp, FRAME_SIZE` instruction.

For variable-length arrays (VLAs, Stage 5.0), the frame size becomes runtime-determined; the compiler emits code to compute it dynamically.

---

## Aligning the Stack

The System V AMD64 ABI requires that **`rsp` is 16-byte aligned just before a `call` instruction**. This ensures that, immediately after the `call` (which pushes an 8-byte return address), the called function sees `rsp` at offset 8 from a 16-byte boundary — and the function's prologue (which often pushes 8 more bytes for the saved `rbp`) brings it back to 16-byte alignment.

This matters for SIMD operations and for the ABI's contract. Misaligned stacks cause crashes in SIMD-using code (and in some library functions).

Compilers handle alignment automatically. Hand-written assembly must take care.

---

## Frames in a Backtrace

When `gdb` shows a backtrace:

```
#0  0x000055555555518a in inner () at code.c:5
#1  0x00005555555551a8 in middle () at code.c:10
#2  0x00005555555551c0 in outer () at code.c:15
#3  0x00005555555551d6 in main () at code.c:20
```

Each `#N` is one stack frame. The numbers are addresses within that frame's code (specifically, the return address — where execution will resume after the next-deeper function returns).

`gdb` walks the chain of saved `rbp`s starting from the current `rbp`, finding each previous frame. With frame pointers, this works mechanically. Without, gdb relies on DWARF unwind tables.

---

## A Worked Example: Recursion

```c
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
factorial(4);
```

Each call creates a new frame. After `factorial(4)` calls `factorial(3)` calls `factorial(2)` calls `factorial(1)`, the stack looks like:

```
High addr
                 ┌────────────────────┐
                 │  main's frame      │
                 │   - locals         │
                 │   - saved rbp     ─┐
                 │   - return addr   │
                 ├────────────────────┤
                 │  factorial(4) frm  │
                 │   - n = 4          │
                 │   - saved rbp     ─┘ (links to main's rbp)
                 │   - return addr     (back to main)
                 ├────────────────────┤
                 │  factorial(3) frm  │
                 │   - n = 3          │
                 │   - saved rbp     ─┐ (links to factorial(4)'s rbp)
                 │   - return addr     (back to factorial(4))
                 ├────────────────────┤
                 │  factorial(2) frm  │
                 │   - n = 2          │
                 │   - saved rbp     ─┘ (links to factorial(3)'s rbp)
                 │   - return addr
                 ├────────────────────┤
                 │  factorial(1) frm  │
                 │   - n = 1          │
                 │   - saved rbp
                 │   - return addr
Low addr  rsp →  └────────────────────┘
```

Each call has its own `n`. They're at different addresses, even though the source code uses the same variable name in each call. This is what makes recursion work — each invocation has independent local state.

`factorial(1)` returns first (the base case), unwinding back up the stack. `factorial(2)` resumes with `n * 1 = 2`, returns. `factorial(3)` resumes with `n * 2 = 6`, returns. `factorial(4)` resumes with `n * 6 = 24`, returns. `main` gets 24.

We will see this in more detail in `08-recursion-in-memory.md`.

---

## Exercises

**Exercise 7.1.1** — Compile a small function with `gcc -O0 -S` and inspect the assembly. Identify the prologue (push rbp, mov rbp rsp, sub rsp), the body, and the epilogue (leave, ret).

**Exercise 7.1.2** — For the function `int add(int a, int b) { int sum = a + b; return sum; }`, draw the stack frame: what's at each offset from `rbp`? Where does `sum` live?

**Exercise 7.1.3** — Compile the same function with `-O2` and inspect. Has the frame changed? Did the compiler omit the frame pointer? Are locals still on the stack?

**Exercise 7.1.4** — Write a function with 10 int parameters. How does the ABI pass them? Where do the 7th–10th end up? Check `cdecl.eu` or the System V AMD64 ABI spec to confirm.

**Exercise 7.1.5** — A recursive function calls itself with depth 1000. How much stack space does it use, given each frame is ~32 bytes? Does it overflow the default 8 MB stack?

---

Next: `02-the-stack-pointer-and-frame-pointer.md` — the two register conventions in detail and the `-fomit-frame-pointer` tradeoff.
