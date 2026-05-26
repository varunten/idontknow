# 7.02 — The Stack Pointer and Frame Pointer

## The Problem This File Solves

Two registers manage the stack on x86-64: **rsp** (stack pointer) and **rbp** (frame pointer, also called base pointer). They have related but distinct roles, and modern compilers sometimes elide the frame pointer to free `rbp` for general use. This file explains both, the tradeoff, and why debug builds always keep the frame pointer.

---

## `rsp`: The Stack Pointer

`rsp` always points to the **top of the stack** (the lowest currently-used address). It is updated by:

- `push reg`: decrement rsp by 8, store reg at [rsp].
- `pop reg`: load reg from [rsp], increment rsp by 8.
- `call addr`: push the return address (8 bytes), jump.
- `ret`: pop the return address, jump.
- Explicit arithmetic: `sub rsp, 16` decrements rsp by 16.

The compiler is responsible for ensuring `rsp` is correctly positioned at all times. The hardware uses `rsp` for interrupts, exceptions, and signal handling — if `rsp` points somewhere invalid, the OS may crash your process even if you weren't trying to access memory through it.

---

## `rbp`: The Frame Pointer

`rbp` (also "base pointer") is a **stable anchor** within a single function. It is set in the function's prologue and remains unchanged for the function's body. Locals are at fixed offsets from `rbp`:

```c
int f(int x) {
    int y = x + 1;
    return y;
}
```

Compiled with `rbp`:

```
push rbp
mov rbp, rsp
sub rsp, 16

mov [rbp - 4], edi    ; save x at rbp-4
mov eax, [rbp - 4]
add eax, 1
mov [rbp - 8], eax    ; y at rbp-8
mov eax, [rbp - 8]

leave                  ; mov rsp, rbp; pop rbp
ret
```

`rbp` doesn't change during the body. The compiler can refer to `x` as `[rbp - 4]` and `y` as `[rbp - 8]` consistently.

Why bother? Two reasons:

1. **`rsp` may change.** If the function calls another function, `rsp` adjusts (e.g., pushing arguments). Referring to locals via `[rsp + offset]` would require tracking `rsp` at every instruction.

2. **Stack unwinding for debugging.** Each frame's saved `rbp` points to the previous frame's `rbp`. Walking this chain gives you a full backtrace. With frame pointers, debuggers can unwind reliably.

---

## Omitting the Frame Pointer

`gcc -fomit-frame-pointer` (often enabled by default at `-O1` and above) drops `rbp` as a frame pointer. Now:

- `rbp` is a regular general-purpose register, available for any use.
- Locals are accessed via `[rsp + offset]`, with the compiler tracking `rsp`'s position at each instruction.

```
sub rsp, 16
mov [rsp + 12], edi
mov eax, [rsp + 12]
add eax, 1
mov [rsp + 8], eax
mov eax, [rsp + 8]
add rsp, 16
ret
```

No `push rbp`, no `mov rbp, rsp`, no `leave`. One extra register available.

The benefit: x86-64 has 16 general-purpose registers; freeing one is a real win for register-pressure-bound code. The compiler can keep one more variable in a register instead of spilling.

The cost: stack unwinding is harder. Without the saved-rbp chain, a debugger or profiler must use DWARF unwind tables (compiled into the binary) to know how each function's frame is laid out and how to find the previous frame. DWARF is reliable but more complex.

---

## When the Frame Pointer Matters

For **debug builds** (`-O0`): always keep the frame pointer. Debugging is the priority; the register cost is irrelevant when not optimizing.

For **profiling**: many sampling profilers (perf, gprof) rely on frame pointers for backtraces. Without them, profile output may be missing call hierarchy. Profilers like `perf` can use DWARF unwinding (`--call-graph dwarf`) but it's slower and less reliable.

For **production builds without profiling**: omitting the frame pointer is usually fine. Modern toolchains and compilers default to omitting at `-O2`.

The Linux kernel famously requires frame pointers for kernel debugging. Many distros build kernel and userspace with `-fno-omit-frame-pointer` to enable perf-based profiling.

---

## How to Control

GCC and Clang:

```bash
gcc -fno-omit-frame-pointer code.c      # Always keep
gcc -fomit-frame-pointer code.c         # Always omit
gcc -O2 code.c                          # Default for level: usually omit
gcc -O0 -g code.c                       # Debug: keep
```

For one function only:

```c
__attribute__((no_omit_frame_pointer))
void my_function(void) { ... }
```

(GCC-specific; check your compiler's docs.)

---

## The Frame Chain (with Frame Pointers)

With frame pointers, you can walk the call stack by hand:

```c
unsigned long *fp;
__asm__("mov %%rbp, %0" : "=r"(fp));     // get current rbp

while (fp) {
    unsigned long return_addr = *(fp + 1);   // return addr is at [rbp + 8]
    unsigned long prev_fp = *fp;              // saved rbp is at [rbp + 0]
    printf("Return to: 0x%lx, prev frame: 0x%lx\n", return_addr, prev_fp);
    fp = (unsigned long *)prev_fp;
}
```

This walks the linked list of frame pointers. Each iteration prints one frame's return address. This is exactly how a simple backtrace function works (the "Stack Visualizer" project later in this series implements one).

Without frame pointers, this approach fails — the `rbp` in each frame is not the saved frame pointer but some unrelated value the function chose to use.

---

## A Subtle Issue: Leaf Functions

A **leaf function** is one that doesn't call any other function. Even with `-fno-omit-frame-pointer`, the compiler may omit the frame pointer for leaf functions because they don't need to save/restore `rbp` (no nested calls means `rsp` doesn't change after the prologue).

This is generally fine — leaf functions are short, and you rarely need to unwind through them. But it means even "frame-pointer-required" code may have leaf functions without one. `gdb` and `perf` typically handle this correctly via DWARF.

---

## Calling Convention Conventions

The System V AMD64 ABI specifies which registers are callee-saved vs caller-saved:

- **Caller-saved**: the caller is responsible for saving these before a call, if it needs them after. The callee can overwrite freely. (`rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`, `r9`, `r10`, `r11`.)
- **Callee-saved**: the callee must preserve these. If the callee modifies one, it must save it on the stack and restore it before returning. (`rbx`, `rbp`, `r12`, `r13`, `r14`, `r15`, `rsp`.)

`rbp` is callee-saved. If the function uses `rbp` (either as a frame pointer or otherwise), it must save the caller's `rbp` on entry and restore on exit. This is what `push rbp` / `pop rbp` (or `leave`) does.

If a function doesn't need `rbp` at all (perhaps with `-fomit-frame-pointer` and no other use of `rbp`), it doesn't need to save/restore it.

---

## Diagram: Two Frames

```
High addr   ┌────────────────────────────────┐
            │  ...                            │
            │  (above the call site of f1)    │
            ├────────────────────────────────┤
            │  return address (back to f1)    │  ← what `call f2` pushed
            ├────────────────────────────────┤
            │  saved rbp from f1              │  ← what f2's prologue pushed
            ├────────────────────────────────┤  ← f2's rbp
            │  f2's local variables           │
            │  ...                            │
            │                                  │
Low addr    └────────────────────────────────┘  ← f2's rsp
```

f1's stack frame is above; f2's is below (since the stack grows down). The link is the saved rbp inside f2's frame, pointing to f1's rbp.

---

## A Worked Example: Following the Frame Chain

```c
#include <stdio.h>

void inner(void) {
    unsigned long *fp;
    __asm__("mov %%rbp, %0" : "=r"(fp));

    for (int i = 0; i < 5 && fp; i++) {
        unsigned long ret = *(fp + 1);
        printf("Frame %d: rbp=0x%lx, return=0x%lx\n", i, (unsigned long)fp, ret);
        fp = (unsigned long *)*fp;
    }
}

void middle(void) { inner(); }
void outer(void)  { middle(); }

int main(void) {
    outer();
    return 0;
}
```

Compile with `-fno-omit-frame-pointer -O0` and run. You should see four frames (inner, middle, outer, main). The return addresses point into the corresponding functions' code in the text segment.

This is the manual mechanism behind tools like `gdb`'s backtrace.

---

## Exercises

**Exercise 7.2.1** — Compile a function with both `-fno-omit-frame-pointer` and `-fomit-frame-pointer`. Compare the assembly. How many instructions does the prologue have in each case?

**Exercise 7.2.2** — Write a small backtrace function in C using inline assembly to read `rbp`. Walk 3 frames. Print each return address.

**Exercise 7.2.3** — Why is `rbp` callee-saved in the System V AMD64 ABI? What would break if it were caller-saved?

**Exercise 7.2.4** — A function omits the frame pointer (`-O2` default). Inside, where is the first local variable located? In terms of `rsp` offset.

**Exercise 7.2.5** — Run `perf record` on a small program compiled with `-fno-omit-frame-pointer`. Then run with `-fomit-frame-pointer`. Compare the call graph quality.

---

Next: `03-what-happens-during-a-call.md` — the `call` instruction and the function prologue in detail.
