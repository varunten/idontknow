# 7.04 — Arguments and Return Values

## The Problem This File Solves

When you call `f(a, b, c)`, how does the data actually get from caller to callee? When `f` returns 42, how does that value get back? The answer is governed by the **calling convention** — a contract between caller and callee about which registers and stack slots hold what. This file documents the System V AMD64 ABI (used on x86-64 Linux), the corresponding Windows convention, and the structural differences.

---

## What a Calling Convention Specifies

A calling convention defines:

- **Where arguments live**: which registers, which stack slots.
- **Where the return value lives**: which register.
- **Which registers must be preserved**: caller-saved vs callee-saved.
- **How the stack is aligned at the call boundary**.
- **How larger structures are passed and returned** (often by hidden pointer).
- **How variadic arguments work** (`printf`-style).

The C standard doesn't specify the calling convention; the platform's ABI does. On x86-64 Linux, the convention is the **System V AMD64 ABI**. On x86-64 Windows, it's the **Microsoft x64 calling convention**. They differ in significant ways.

---

## System V AMD64 (Linux, macOS, BSDs)

### Integer/Pointer Arguments

The first 6 integer or pointer arguments go in these registers, in order:

| Arg # | Register |
|-------|----------|
| 1     | `rdi`    |
| 2     | `rsi`    |
| 3     | `rdx`    |
| 4     | `rcx`    |
| 5     | `r8`     |
| 6     | `r9`     |

Arguments 7 and beyond are pushed onto the stack, with the **leftmost stack argument at the lowest address** (just above the return address after the call).

Example: `int func(int a, int b, int c, int d, int e, int f, int g, int h)`:
- a → `edi` (low 32 bits of `rdi`)
- b → `esi`
- c → `edx`
- d → `ecx`
- e → `r8d`
- f → `r9d`
- g → at `[rsp + 0]` (just above the call's return-addr push, before `call`)
- h → at `[rsp + 8]`

After `call`, from the callee's perspective:
- g is at `[rbp + 16]` (skipping saved rbp and return address)
- h is at `[rbp + 24]`

### Floating-Point Arguments

The first 8 floating-point arguments go in `xmm0` through `xmm7`. Beyond that, on the stack.

### Return Values

- Integer/pointer return: in `rax`.
- 128-bit integer or struct (up to 16 bytes): split across `rax` and `rdx`.
- Floating-point return: in `xmm0`.
- Larger struct return: caller passes a hidden pointer (in `rdi` before the explicit arguments), and the callee writes to the pointed-to location. The hidden pointer is then returned in `rax`.

### Caller-Saved vs Callee-Saved

**Caller-saved** (the callee can overwrite freely):

```
rax, rcx, rdx, rsi, rdi, r8, r9, r10, r11
```

If the caller needs these after the call, it must save them before.

**Callee-saved** (the callee must preserve):

```
rbx, rbp, r12, r13, r14, r15, rsp
```

If the callee uses these, it must save them on entry and restore on exit.

### Stack Alignment

`rsp` must be 16-byte aligned just before a `call`. After `call` pushes the 8-byte return address, the callee starts with `rsp` 8 mod 16 — the prologue's `push rbp` brings it back to 0 mod 16.

---

## Microsoft x64 (Windows)

Different from System V:

### Integer/Pointer Arguments

Only **4** register arguments (vs SysV's 6):

| Arg # | Register |
|-------|----------|
| 1     | `rcx`    |
| 2     | `rdx`    |
| 3     | `r8`     |
| 4     | `r9`     |

Argument 5+ on the stack. Additionally, the caller **always** reserves 32 bytes of stack space ("shadow space") for the four register arguments, even if the callee doesn't use them. This shadow space lets the callee spill the register arguments to memory if needed.

### Floating-Point Arguments

First 4 floating-point arguments in `xmm0`–`xmm3`. (Same number as the integer registers.)

### Return Values

- Integer: `rax`.
- Floating-point: `xmm0`.

### Caller/Callee Saved

Different from SysV: `rsi` and `rdi` are callee-saved on Windows, caller-saved on Linux. Other differences too.

### Why It Matters

Code compiled for Linux and code compiled for Windows have different ABIs. If you write a function in assembly or use FFI (foreign function interface) across these boundaries, you have to follow the right convention.

For ordinary C code that stays within one platform, the compiler handles the convention. You write `f(a, b, c)`; the compiler emits the right register assignments.

---

## Struct Arguments and Return Values

For struct parameters (System V AMD64):

- **≤ 16 bytes**: passed in registers (split across `rdi`-`r9` and possibly `xmm0`-`xmm7`).
- **> 16 bytes**: passed by hidden pointer. The caller allocates the struct, passes a pointer.

For struct return:

- **≤ 16 bytes**: returned in `rax`/`rdx` (or `xmm0`/`xmm1`).
- **> 16 bytes**: caller allocates space, passes a hidden pointer as the first argument (before `rdi`); callee fills in the space.

```c
struct Big { int a, b, c, d, e, f; };   // 24 bytes

struct Big f(void) { ... }

// At call site, the compiler generates:
struct Big result;
f_internal(&result);    // hidden pointer
// Then `result` holds the returned value.
```

This is invisible at the source level. C says `result = f();` — the ABI says "f writes via hidden pointer."

For small structs, returning by value is fast (just register-to-register moves). For large structs, the hidden pointer pattern avoids excessive copying but still has overhead.

---

## A Walked-Through Example

```c
int add(int a, int b) {
    return a + b;
}

int main(void) {
    int result = add(3, 7);
    return result;
}
```

On x86-64 Linux compiled with `-O0`:

```asm
main:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 16

    mov    edi, 3            ; first arg = 3
    mov    esi, 7            ; second arg = 7
    call   add

    mov    [rbp - 4], eax    ; store return value
    mov    eax, [rbp - 4]    ; (reload for return)
    leave
    ret

add:
    push   rbp
    mov    rbp, rsp

    mov    [rbp - 4], edi    ; spill a
    mov    [rbp - 8], esi    ; spill b
    mov    eax, [rbp - 4]
    add    eax, [rbp - 8]
    ; result is in eax

    pop    rbp
    ret
```

The caller (`main`) places arguments in `edi` and `esi` before `call add`. The callee (`add`) reads them, computes, leaves the result in `eax`. The caller reads `eax` after the call.

Optimized at `-O2`, the calls might be inlined entirely, with `result` becoming the constant `10`. But the convention is the same when not inlined.

---

## Variadic Functions

`printf`, `scanf`, and your own variadic functions follow a special calling convention:

```c
int printf(const char *format, ...);
```

The variadic arguments are still passed in registers (per the ABI), but the callee needs to know how to access them. Use `<stdarg.h>`:

```c
#include <stdarg.h>

int my_sum(int count, ...) {
    va_list args;
    va_start(args, count);
    int sum = 0;
    for (int i = 0; i < count; i++) {
        sum += va_arg(args, int);
    }
    va_end(args);
    return sum;
}

int total = my_sum(3, 10, 20, 30);   // 60
```

`va_list` is an opaque structure that walks through the arguments. The macros `va_start`, `va_arg`, `va_end` handle the platform-specific details of where each argument lives.

On x86-64 Linux, the compiler typically generates code that:
1. Saves all argument registers to a known location on entry (creates a "register save area").
2. `va_list` tracks an index into this area.
3. `va_arg` returns the next argument, advancing the index.

The implementation is intricate, but the interface is simple.

---

## Why Not All Arguments in Registers?

You might wonder: x86-64 has 16 general-purpose registers, but SysV only uses 6 for arguments. Why not all 16?

Reasons:

- Some registers are reserved for special purposes (`rsp`, `rbp`, `rip`, the segment registers).
- Callee-saved registers must be preserved across calls; using them for arguments would require constant save/restore.
- Many functions don't need 6 arguments anyway; allocating registers for all 16 would waste them.
- The convention balances arguments in registers (fast) and arguments on the stack (slower, but unlimited).

6 register arguments cover the vast majority of functions. Beyond that, stack-passing is acceptable.

---

## Return-by-Reference vs Return-by-Value

A small struct (`<=` 16 bytes) is returned by value, packed into `rax` (and possibly `rdx`). A large struct is returned via hidden pointer. The threshold is a design choice; the SysV AMD64 ABI picked 16 bytes.

Implications:

- For small types (most numerics, small structs), return-by-value is efficient.
- For large types (large structs, arrays), return-by-pointer is implicit; the cost is a memory write rather than register moves.

In some hot-path code, you may want to be careful: a function returning a 20-byte struct invokes the hidden-pointer mechanism, which is slower than a 16-byte struct's register-pair return. Profile before micro-optimizing.

---

## Exercises

**Exercise 7.4.1** — Compile a function that takes 8 int arguments. Where are arguments 7 and 8 located when the callee starts? Confirm by inspecting the disassembly.

**Exercise 7.4.2** — Define `struct Pair { int a; int b; };`. Write `struct Pair make_pair(int a, int b)`. How is the return value passed back? Inspect the assembly.

**Exercise 7.4.3** — Define a struct with 5 ints (`struct Quint { int a, b, c, d, e; }`). Return it from a function. Now compare to the 2-int Pair. The 20-byte vs 8-byte return — how do they differ in the assembly?

**Exercise 7.4.4** — Write a variadic function `int sum_ints(int count, ...)` using `<stdarg.h>`. Test with various counts. Read the assembly to see how `va_start` and `va_arg` are implemented.

**Exercise 7.4.5** — A C function with 6 arguments has them all in registers (System V). What changes on Windows with the MS ABI?

---

Next: `05-local-variables-in-the-frame.md` — where locals live and how they're accessed.
