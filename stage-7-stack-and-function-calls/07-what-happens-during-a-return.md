# 7.07 — What Happens During a Return

## The Problem This File Solves

`return value;` in C ends the function. The machine code that implements it is the **epilogue**: a sequence of instructions that tears down the stack frame and transfers control back to the caller. This file shows the epilogue's structure, what each instruction does, and the post-conditions.

---

## The Epilogue

A typical function epilogue on x86-64 with a frame pointer:

```
leave            ; mov rsp, rbp; pop rbp
ret              ; pop return address into rip
```

Two instructions (with `leave` being a compound op). After both, the stack and registers are restored to the state just before the function was called.

`leave` does:

1. `mov rsp, rbp` — collapse the frame: rsp moves to where rbp is (above the locals).
2. `pop rbp` — restore the caller's rbp: rbp = old caller's rbp, rsp += 8.

`ret` does:

1. `rip = [rsp]` — load the return address from the top of the stack.
2. `rsp += 8` — pop the return address off.

Net effect: control returns to the instruction after the `call`, with rsp restored.

---

## Step by Step

State just before the epilogue (within compute, with frame as in earlier files):

```
rsp = 0x7FFE...4FE0    (lowest address; below the locals)
rbp = 0x7FFE...4FF0    (frame pointer, anchor)
[rbp]    = saved caller's rbp
[rbp+8]  = return address to caller
[rbp-4]  = local x
[rbp-8]  = local y
```

Execute `leave`:

```
mov rsp, rbp:
  rsp = 0x7FFE...4FF0     (now points to saved rbp)

pop rbp:
  rbp = [rsp]              ; restored to caller's rbp
  rsp = 0x7FFE...4FF8     (now points to return address)
```

Execute `ret`:

```
rip = [rsp]                ; loaded with caller's return point
rsp = 0x7FFE...5000        (back to where it was before call)
```

State after epilogue + return:

```
rsp = 0x7FFE...5000        (same as before call)
rbp = (caller's rbp; restored)
rip = (instruction after call)
rax = (return value)
```

The caller resumes executing as if the function call were a single instruction that produced a value in `rax`.

---

## Without a Frame Pointer

When the compiler omits the frame pointer (`-fomit-frame-pointer`), the epilogue is just:

```
add rsp, FRAME_SIZE      ; release stack space
ret                      ; pop return address
```

Faster (no `pop rbp`), but only viable if the function tracked rsp consistently throughout.

---

## What's Left Behind

After the function returns, the bytes that were on its stack are physically still there — at lower addresses than rsp. They're just no longer "owned" by anyone. The next push or call will overwrite them.

This is why returning the address of a local is a bug:

```c
int *bad(void) {
    int x = 42;
    return &x;    // valid only during bad()'s execution
}
```

After `bad` returns, the bytes at `&x` are still physically there, but the next push (in the caller, or the next function call) will overwrite them. The pointer is dangling.

---

## Multiple Return Statements

C allows multiple `return` statements in a function:

```c
int sign(int x) {
    if (x > 0) return 1;
    if (x < 0) return -1;
    return 0;
}
```

Each `return` is a separate epilogue. The compiler typically arranges for them to share one common epilogue at the end of the function: each branch jumps to it.

The result: one return path, but multiple entry points to it. In disassembly, you see one `leave; ret` sequence at the end, with `jmp` instructions from each `return` site.

---

## Return from `main`

`main` is special. It is called by the C runtime (`__libc_start_main`), not by ordinary code. When `main` returns:

1. The C runtime catches the return value.
2. The runtime calls `atexit` handlers and global destructors (Stage 3.05).
3. The runtime calls `_exit(return_value)` — the syscall that terminates the process.

So `return 0;` in `main` doesn't just return — it kicks off the program's shutdown.

You can also call `exit(value)` directly from anywhere, with the same effect (runs atexit handlers, calls `_exit`).

---

## Returning a Struct by Value

For small structs (≤ 16 bytes), the return value goes into `rax` (and `rdx` if needed):

```c
struct Pair { int a, b; };
struct Pair make(void) { return (struct Pair){10, 20}; }

// Returned via rax (low 32 bits = a = 10) and rdx (or upper 32 of rax = b = 20).
```

For large structs, the caller passes a hidden pointer (Stage 7.04). The callee writes the struct via the pointer; the epilogue just returns the pointer in `rax`.

```c
struct Big { int a, b, c, d, e; };  // 20 bytes
struct Big make_big(void) { ... }

// At the call site, the compiler generates:
struct Big result;
make_big_internal(&result);     // hidden first argument
// Then `result` holds the return value.
```

This is invisible at the source level but visible in the disassembly.

---

## A Worked Example

```c
int square(int x) {
    return x * x;
}

int main(void) {
    int r = square(5);
    return r;
}
```

`square`'s disassembly at `-O0`:

```
square:
    push rbp
    mov rbp, rsp
    sub rsp, 16
    mov [rbp - 4], edi       ; spill x
    mov eax, [rbp - 4]
    mov edx, [rbp - 4]
    imul eax, edx            ; eax = x * x
    leave
    ret
```

The epilogue is `leave; ret`. `eax` holds 25 just before `leave`, and continues to hold 25 after the epilogue (it's caller-saved).

`main`:

```
main:
    push rbp
    mov rbp, rsp
    sub rsp, 16
    mov edi, 5
    call square
    mov [rbp - 4], eax       ; r = 25
    mov eax, [rbp - 4]
    leave
    ret
```

After `call square`, eax holds 25 (the return value). main stores it in `r`.

---

## Stack Discipline as Invariant

A critical invariant: every `call` is matched by a `ret`. Every prologue's `push rbp` is matched by an epilogue's `pop rbp`. Every `sub rsp, N` in the prologue is matched by an `add rsp, N` (or implicit via `leave`) in the epilogue.

If any of these is violated — by stack corruption, buffer overflow, or wild pointer writes — the stack pointer ends up wrong, and the next return goes somewhere unexpected. Catastrophic.

The compiler ensures this discipline for any code that compiles. Hand-written assembly must take care.

---

## When Returning Goes Wrong

Symptoms of a corrupted return:

- The program crashes when the function returns, with `SIGSEGV` or `SIGILL`. The instruction pointer is now garbage.
- The program returns to a *valid* address but the wrong one, and continues executing. The crash happens elsewhere, far from the bug.
- With stack canaries, the program aborts with "stack smashing detected" before completing the return.

Diagnose by checking the saved return address in `gdb` (`info frame` shows `saved rip`). If it doesn't point into a function's code, the stack is corrupted.

---

## `noreturn` Functions

Some functions never return — `exit`, `abort`, `longjmp`. C11 adds `_Noreturn` (and C++ `[[noreturn]]`) to mark these:

```c
#include <stdnoreturn.h>

noreturn void die(const char *msg) {
    fprintf(stderr, "fatal: %s\n", msg);
    exit(1);
}
```

The compiler uses this attribute to skip the epilogue: no point restoring registers if execution will never resume. It also helps the compiler with optimization (it knows the function doesn't return, so code after the call is unreachable).

A `_Noreturn` function with a `return` statement is undefined behavior. Use the attribute only when the function genuinely never returns.

---

## Exercises

**Exercise 7.07.1** — Compile a function and inspect its epilogue. Identify each instruction in the epilogue and what it does.

**Exercise 7.07.2** — Use `gdb` to step through a function's return. Watch `rsp` and `rbp` after `leave`, after `ret`. Confirm they're restored.

**Exercise 7.07.3** — Write a function with three `return` statements. Compile at `-O2` and inspect. Are there three epilogues, or one with three jumps?

**Exercise 7.07.4** — Why does `main`'s `return 0` not literally end the program? What does it trigger?

**Exercise 7.07.5** — A function corrupts the saved return address. Use `gdb` to manually corrupt it (set `*(unsigned long *)$rbp+8 = 0xCAFEBABE`), then `continue`. What happens?

---

Next: `08-recursion-in-memory.md` — how each recursive call gets its own frame and how the chain unwinds.
