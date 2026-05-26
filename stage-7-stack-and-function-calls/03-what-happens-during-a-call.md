# 7.03 — What Happens During a Call

## The Problem This File Solves

A C function call is conceptually simple: jump to the function, run it, come back. At the machine level, several steps happen in a specific order. This file traces the sequence: the `call` instruction, the function's prologue, and the state of the stack at each moment.

---

## The `call` Instruction

The x86-64 `call addr` instruction does two things atomically:

1. Push the address of the next instruction (the "return address") onto the stack.
2. Jump to `addr`.

In pseudo-code:

```
call addr:
    push rip + length_of_call_instruction
    rip = addr
```

The "address of the next instruction" is what `rip` would be after the `call` itself executed. This is where execution should resume after the callee returns.

So the `call` saves the resumption point and transfers control to the callee.

---

## The Function's Prologue

Once execution arrives at the callee, the function's **prologue** runs. The prologue sets up the new stack frame. A typical prologue:

```
push rbp                ; save caller's frame pointer on the stack
mov rbp, rsp            ; new frame pointer = current top of stack
sub rsp, FRAME_SIZE     ; reserve space for locals
```

After the prologue:

```
            ┌─────────────────────────┐
            │ ...                      │
            │ caller's frame           │
            │  (above the call site)   │
            ├─────────────────────────┤
            │ return address           │  ← pushed by `call`
            ├─────────────────────────┤
            │ saved caller's rbp       │  ← pushed by prologue
            ├─────────────────────────┤  ← new rbp
            │                          │
            │ space for locals         │  ← reserved by `sub rsp`
            │                          │
            ├─────────────────────────┤  ← new rsp
```

The function can now access:

- Its own locals at `[rbp - offset]`.
- The return address at `[rbp + 8]` (just above the saved rbp).
- The caller's frame at `[rbp + 16]` and above (after the return address).

---

## Step-by-Step Walkthrough

```c
int compute(int x) {
    return x * 2;
}

int main(void) {
    int result = compute(5);
    return 0;
}
```

Let's trace through the call to `compute(5)` step by step.

### State Before the Call

```
rip = (address of `call compute` in main)
rsp = some address, say 0x7FFE...5000
edi = ... (whatever main was using)
```

Main has prepared the argument `5`:

```
mov edi, 5      ; place argument in edi (first arg register)
call compute    ; call the function
```

### After `call compute` Executes

The `call` pushes the return address (the address of the instruction after `call`, in main):

```
rip = (address of compute's first instruction)
rsp = 0x7FFE...4FF8     (decremented by 8 from 5000)
[0x7FFE...4FF8] = return_addr_in_main
```

### After Compute's Prologue (`push rbp; mov rbp, rsp; sub rsp, 16`)

```
push rbp:
  rsp = 0x7FFE...4FF0
  [0x7FFE...4FF0] = caller's rbp (whatever main's rbp was)

mov rbp, rsp:
  rbp = 0x7FFE...4FF0

sub rsp, 16:
  rsp = 0x7FFE...4FE0
```

Stack now:

```
Address          Content
0x7FFE...5000    (main's stack, above)
0x7FFE...4FF8    return address to main
0x7FFE...4FF0    saved rbp (= main's rbp)        ← compute's rbp
0x7FFE...4FE0    (start of compute's locals)     ← compute's rsp
```

### Compute's Body Executes

```
mov [rbp - 4], edi      ; spill x (= 5) at rbp - 4
mov eax, [rbp - 4]
add eax, eax            ; eax = 10
```

eax holds the return value (10).

### Compute's Epilogue and Return

```
leave:
  rsp = rbp     ; rsp = 0x7FFE...4FF0
  pop rbp       ; rbp = (saved value, main's rbp); rsp = 0x7FFE...4FF8

ret:
  rip = [rsp]   ; rip = return_addr_in_main
  rsp += 8      ; rsp = 0x7FFE...5000
```

### State Back in Main

```
rip = (instruction after `call compute`)
rsp = 0x7FFE...5000     (exactly what it was before the call)
eax = 10                 (compute's return value)
```

Main reads `eax` to get the return value:

```
mov [rbp - 4], eax       ; store result = 10 in main's local
```

The call left no trace on main's stack — `rsp` is back where it was, and the bytes that compute used at lower addresses are dead (will be overwritten by future pushes).

---

## A Subtle Point: Stack Alignment

The System V AMD64 ABI requires `rsp` to be **16-byte aligned just before a `call` instruction**. This is so that, after `call` pushes 8 bytes (the return address), the callee starts with `rsp + 8` divisible by 16. The callee's typical prologue pushes another 8 bytes (saved rbp), restoring 16-byte alignment.

So:

- Before main's `call compute`: rsp must be 16-byte aligned.
- After main's `call`: rsp is 16-byte aligned - 8 = 8 mod 16.
- After compute's `push rbp`: rsp is 8 - 8 = 0 mod 16 (aligned again).

The compiler ensures this. If you write assembly by hand, you have to maintain it.

Why does it matter? SIMD instructions on x86 require 16-byte-aligned operands (sometimes 32-byte for AVX). Violating alignment causes the program to crash on those instructions. The ABI ensures that when control reaches a function, the stack is ready for SIMD use.

---

## What if the Caller Has Many Arguments?

The System V ABI passes the first 6 integer/pointer arguments in registers (rdi, rsi, rdx, rcx, r8, r9). Additional arguments go on the stack, just above the return address:

```c
void f(int a, int b, int c, int d, int e, int f, int g, int h);
// a..f passed in rdi..r9
// g passed at [rsp + 8] (just above the return address) after the call
// h passed at [rsp + 16]
```

The caller pushes the stack arguments before the call. The callee accesses them at `[rbp + 16]`, `[rbp + 24]`, etc. (offset from `rbp` to skip the saved-rbp and return-address).

We will cover the calling convention in detail in `04-arguments-and-return-values.md`.

---

## What If the Function Doesn't Use a Frame Pointer

With `-fomit-frame-pointer`, the prologue is just:

```
sub rsp, FRAME_SIZE
```

No `push rbp`, no `mov rbp, rsp`. The function uses `rsp + offset` to access locals.

Pros: saves the prologue's two instructions, frees `rbp` for general use.
Cons: stack unwinding for debugging is harder; need DWARF info.

---

## Function Calls Are Bidirectional

The `call` mechanism is symmetric in a sense: each `call` has a matching `ret`. The stack discipline ensures:

- The return address pushed by `call` is the one popped by `ret`.
- The saved `rbp` pushed by the prologue is the one restored by the epilogue.
- `rsp` ends up exactly where it started, before the call.

If any of these invariants is violated — by stack corruption, buffer overflow, or wild pointer write — the function returns to the wrong place. Catastrophic.

Buffer overflows that overwrite the return address are the classic "stack smashing" attack. We'll see this in `06-the-return-address.md`.

---

## Mental Model: A Single Call

```
Time →

Before call:
  Stack: [...main's locals...]    rsp=5000
  rip = (call instruction)

`call compute` executes:
  Stack: [...main's locals..., RETURN_ADDR]   rsp=4FF8
  rip = (compute's first instruction)

`push rbp` (in compute's prologue):
  Stack: [...main's locals..., RETURN_ADDR, SAVED_RBP]   rsp=4FF0, rbp=4FF0

`sub rsp, 16`:
  Stack: [...main's locals..., RETURN_ADDR, SAVED_RBP, COMPUTE_LOCALS]   rsp=4FE0

Compute does its work, sets eax = 10.

`leave`:
  Stack: [...main's locals..., RETURN_ADDR, SAVED_RBP, COMPUTE_LOCALS]   rsp=4FF0
  pop rbp: rbp=SAVED_RBP, rsp=4FF8

`ret`:
  Pop return address from stack: rsp=5000, rip=RETURN_ADDR

Back in main:
  Stack: [...main's locals...]    rsp=5000
  rip = (instruction after the call)
```

Compute's work happened entirely between rsp=5000 and rsp=4FE0. After it returned, that memory is "abandoned" — still on the stack physically, but no longer counted as in-use. It will be overwritten by the next call.

---

## Exercises

**Exercise 7.3.1** — Compile a function `int f(int x) { return x + 1; }` and `main` that calls it. Use `gcc -O0 -S` to view the assembly. Identify exactly which instructions are the call site, the prologue, and the body.

**Exercise 7.3.2** — Run the same in `gdb`. Set a breakpoint at the function entry. Use `info registers` to show rsp and rbp at each step.

**Exercise 7.3.3** — Why must the stack be 16-byte aligned just before a `call`? What goes wrong if it isn't?

**Exercise 7.3.4** — A function passes 8 int arguments. Where are arguments 1-6, 7, and 8 located when the callee starts executing? (Hint: refer to the System V ABI.)

**Exercise 7.3.5** — A buggy function corrupts the saved return address on the stack. What happens when the function tries to return? Use `gdb` to set this up: assign a "bad" value to the saved return address, then continue, see the crash.

---

Next: `04-arguments-and-return-values.md` — how arguments are passed and return values are propagated.
