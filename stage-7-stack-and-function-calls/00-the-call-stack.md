# 7.00 — The Call Stack

## The Problem This File Solves

When you call a function in C, the program tracks where to return when the function finishes. It also needs space for the function's local variables. Both are managed via the **call stack** — a region of memory in the process's address space that grows and shrinks as functions are called and returned. This file establishes what the stack is, how it grows, and the role of the stack pointer.

---

## The Stack Region

Recall from Stage 3.03 (address space layout): the stack lives at high addresses in the process address space and grows toward lower addresses. On x86-64 Linux, it's typically 8 MB by default (`ulimit -s`).

```
High addresses
0x7FFE12345FFF  ┌──────────────────────┐
                │  Initial stack top   │ ← stack starts here
                │                      │
                │   ↓ grows downward  │
                │                      │
                │                      │
                │  Currently used      │
                │  region              │
                │                      │
                ├──────────────────────┤ ← stack pointer (rsp)
                │                      │
                │  Unused stack space  │
                │                      │
                ├──────────────────────┤ ← guard page (unmapped)
                │                      │
0x7FFE12340000  └──────────────────────┘
Low addresses (stack end / overflow into guard)
```

The stack is bounded above (where it starts) and below (where the guard page is). The currently used portion lives between the **stack pointer** (`rsp` on x86-64) and the stack's high address.

---

## The Stack Pointer

The CPU has a dedicated register, the **stack pointer**, that always points to the **top** of the stack — meaning the lowest address currently in use. On x86-64, this register is `rsp`.

When the stack grows downward:

- **Pushing** onto the stack decrements `rsp` and writes data at the new lower address.
- **Popping** from the stack reads data at the current `rsp` and increments `rsp`.

```
Initial state:  rsp = 0x7FFE1234'5000  (stack top)

Push 8 bytes:   rsp = 0x7FFE1234'4FF8  (decremented by 8)
                Data at 0x4FF8.

Pop 8 bytes:    rsp = 0x7FFE1234'5000  (back to start)
                Data at 0x4FF8 is "gone" (not zeroed, but no longer counted as stack).
```

The push/pop are conceptual on x86-64; the actual instructions are `push rax` (decrement rsp, store rax) and `pop rax` (load rax from [rsp], increment rsp).

---

## "Growing Down" Is a Convention

Why downward? Historical: on early machines, the stack and heap shared the same memory region. The stack started at the top and grew down; the heap started at the bottom and grew up. They met in the middle when memory was exhausted.

On modern systems with virtual memory, they're in separate regions, but the convention persists. **x86-64**, ARM, MIPS, and most other architectures grow their stack downward. (A few — old HP PA-RISC — grow upward.)

For the rest of this stage, "down" means toward lower addresses and "up" means toward higher addresses.

---

## What's on the Stack

The stack holds:

1. **Function call frames.** Each function call has one frame (Stage 7.01). The frame contains the function's local variables, saved registers, and the return address.
2. **Function arguments** (some of them). Most arguments are passed in registers (Stage 7.04), but the rest go on the stack.
3. **The return address** for each call — where to jump when the function returns.
4. **Saved frame pointers** linking each frame to the previous (Stage 7.02).

Everything on the stack is associated with a currently-active function. When a function returns, its data is "popped" off — the stack pointer moves up, and the bytes left behind are dead (will be overwritten by the next push).

---

## The Stack's Capacity

The default Linux stack size is 8 MB. You can query it:

```bash
$ ulimit -s
8192        # in KB
```

Set with `ulimit -s 16384` (sets to 16 MB).

Programs that use deep recursion or large local arrays can exhaust the stack. Hitting the bottom (the guard page) triggers a fault, and the OS sends `SIGSEGV` — "stack overflow."

In a multithreaded program, each thread has its own stack, typically 8 MB each. With many threads, total stack memory becomes significant. The `pthread_attr_setstacksize` function reduces per-thread stack size.

---

## The Stack and Locality

The stack is very cache-friendly:

- The most recently pushed data is at the lowest address (current `rsp`).
- That data is the most likely to be accessed (the current function's locals).
- Adjacent pushes land in adjacent cache lines.

This is why the stack is the fastest place to put short-lived data. Allocating on the stack (declaring a local variable) is "free" — it costs only the increment of `rsp` (which often happens once for the whole frame), and access is cache-warm.

Compare to the heap, where allocation involves searching free lists, the memory may be scattered, and the data may not be in cache.

---

## A Minimal Mental Picture

For now, the stack is:

- A region of memory.
- A pointer (`rsp`) tracks the "top" (lowest currently-used address).
- Calling a function pushes a frame onto the stack (decrements `rsp`).
- Returning from a function pops the frame (increments `rsp` back).
- Inside a function, the locals are accessed at fixed offsets from `rsp` (or from a frame pointer; Stage 7.02).

The next files (7.01–7.10) flesh out each of these.

---

## A Worked Example: One Function Call

```c
int main(void) {
    int x = 42;
    return 0;
}
```

When `main` is invoked:

```
Before main starts:
  rsp = 0x7FFE12345000   (the kernel's initial stack pointer)

main's prologue:
  push rbp                     ; save caller's frame pointer
                                 rsp -= 8; *rsp = old_rbp
  mov rbp, rsp                 ; set new frame pointer
  sub rsp, 16                  ; reserve 16 bytes for locals (4 for x + alignment padding)

main's body:
  mov [rbp - 4], 42           ; x = 42 (store at rbp - 4)
  mov eax, 0                   ; return value (in eax)

main's epilogue:
  leave                        ; mov rsp, rbp; pop rbp
                                 rsp = rbp; rbp = old_rbp; rsp += 8
  ret                          ; pop return address into rip
                                 rip = [rsp]; rsp += 8
```

Step-by-step on the stack:

```
Initial:                  rsp = 0x...5000
After push rbp:           rsp = 0x...4FF8 (saved rbp at this address)
After mov rbp, rsp:       rbp = 0x...4FF8
After sub rsp, 16:        rsp = 0x...4FE8

[rbp - 4] = 0x...4FF4 = where x lives
x = 42 stored at 0x...4FF4

After leave:              rsp = 0x...5000 (back to start)
                          rbp = old_rbp (restored)

After ret:                rip = return address from before the call
                          rsp = 0x...5008 (or wherever it was)
```

The stack grew, the function did its work, the stack shrank back. Net effect: zero bytes used after return. This is the principle of stack-based memory management.

We'll see the same diagram in more detail in `01-stack-frames.md`.

---

## Stack vs Heap: A Refresher

| Property        | Stack                        | Heap                            |
|-----------------|-------------------------------|----------------------------------|
| Allocated by    | Compiler (function prologue) | Programmer (`malloc`)            |
| Freed by        | Function return              | Programmer (`free`)              |
| Lifetime        | Until function returns       | Until explicit `free`            |
| Size            | Small (8 MB default)         | Large (~128 TB on 64-bit Linux) |
| Speed           | Very fast                    | Slower (allocator overhead)     |
| Cache behavior  | Excellent                    | Variable                         |
| Bugs            | Stack overflow (deep recursion, large arrays) | Use-after-free, leaks, fragmentation |

The stack is preferred when:
- The size is known at compile time.
- The object's lifetime is the function's.
- The size is small (<< 1 MB).

The heap is needed when:
- The size is not known at compile time.
- The object must outlive the function that created it.
- The size is large.

We will see the heap in Stage 8.

---

## Exercises

**Exercise 7.0.1** — On your Linux system, run `ulimit -s` to see the default stack size. What is it in bytes?

**Exercise 7.0.2** — Write a recursive function `int depth(int n) { return depth(n + 1); }` (no base case) and call it from `main`. Predict what happens. Run it and confirm the program crashes with a stack overflow. Examine the crash with `gdb`.

**Exercise 7.0.3** — Declare a local variable `int buf[1000000]` in a function. Compile, run. Does the program work? Increase to `int buf[2000000]`. What happens? Why? Refer to the default stack size.

**Exercise 7.0.4** — Write a program that prints `&local_var` in three nested functions called from `main`. Observe the addresses. Do they increase or decrease with nesting? Why?

**Exercise 7.0.5** — The stack grows down on x86-64. Why was this convention chosen? What is the alternative (growing up), and why was it less common?

---

Next: `01-stack-frames.md` — the structure of one function's stack frame: locals, saved registers, return address.
