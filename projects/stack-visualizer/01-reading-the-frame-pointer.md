# Project: Stack Visualizer

## 01 — Reading the Frame Pointer

Use inline assembly (or a GCC builtin) to read `rbp`.

---

## Method 1: Inline Assembly

```c
unsigned long rbp;
__asm__("mov %%rbp, %0" : "=r"(rbp));
```

The `__asm__` directive embeds assembly. The syntax (GCC extended asm):

- `"mov %%rbp, %0"`: the assembly template. `%0` is replaced with the first output operand. The `%%` escapes the `%` (since `%` introduces an operand placeholder).
- `:`: separates the template from outputs.
- `"=r"(rbp)`: an output. `=r` means "use any register"; the result is written to `rbp` (our variable).

After this, `rbp` (the C variable) holds the value of the `rbp` register.

---

## Method 2: GCC Builtin

```c
unsigned long rbp = (unsigned long)__builtin_frame_address(0);
```

`__builtin_frame_address(0)` returns the current function's frame pointer. Cleaner than inline assembly; works on any architecture GCC supports.

The argument is the level: 0 = current, 1 = caller, 2 = caller's caller, etc. Beyond level 0, behavior is platform-dependent.

For portability, use the builtin. For x86-64-specific code, inline assembly works.

---

## A Test

```c
#include <stdio.h>

void show_rbp(void) {
    unsigned long rbp;
    __asm__("mov %%rbp, %0" : "=r"(rbp));
    printf("rbp in show_rbp = 0x%lx\n", rbp);
    
    unsigned long rbp_builtin = (unsigned long)__builtin_frame_address(0);
    printf("__builtin_frame_address(0) = 0x%lx\n", rbp_builtin);
}

int main(void) {
    unsigned long rbp;
    __asm__("mov %%rbp, %0" : "=r"(rbp));
    printf("rbp in main = 0x%lx\n", rbp);
    show_rbp();
    return 0;
}
```

Expected output:

```
rbp in main = 0x7ffe1234a100
rbp in show_rbp = 0x7ffe1234a080
__builtin_frame_address(0) = 0x7ffe1234a080
```

`show_rbp`'s `rbp` is below `main`'s (lower address). The stack grew downward.

The builtin and the inline asm produce identical results.

---

## What's at `rbp`

The word at `[rbp]` is the **saved rbp** — the value of `rbp` in the calling function. Reading it:

```c
unsigned long current_rbp;
__asm__("mov %%rbp, %0" : "=r"(current_rbp));
unsigned long caller_rbp = *(unsigned long *)current_rbp;
printf("caller_rbp = 0x%lx\n", caller_rbp);
```

For our `show_rbp` called from `main`: `current_rbp` = `show_rbp`'s rbp. Reading at that address gives `main`'s rbp (which the prologue pushed).

So we have the chain: current rbp → previous rbp. Walking the chain is the next file's topic.

---

## What's at `rbp + 8`

The word at `[rbp + 8]` is the **return address** — the address of the instruction in the caller where execution resumes when this function returns.

```c
unsigned long ret_addr = *(unsigned long *)(current_rbp + 8);
printf("return address = 0x%lx\n", ret_addr);
```

For `show_rbp` called from `main`: the return address is somewhere in `main`'s code, just after the `call show_rbp` instruction.

---

## A Compact Frame Inspector

```c
void show_frame(void) {
    unsigned long rbp = (unsigned long)__builtin_frame_address(0);
    unsigned long saved_rbp = *(unsigned long *)rbp;
    unsigned long ret_addr = *(unsigned long *)(rbp + 8);
    printf("Frame: rbp=0x%lx, saved_rbp=0x%lx, ret_addr=0x%lx\n",
           rbp, saved_rbp, ret_addr);
}
```

For each call to `show_frame`, this prints the current frame's three relevant values.

---

## Caveats

1. **Compile without `-fomit-frame-pointer`.** With it, `rbp` is general-purpose; the values are not the frame pointer.

2. **The function must have a frame pointer.** At `-O2`, even with `-fno-omit-frame-pointer`, leaf functions (no calls) may not set up a frame pointer. Add a dummy call to force it, or always use `-fno-omit-frame-pointer -O0`.

3. **Inlining matters.** If the compiler inlines `show_frame` into the caller, the "current" rbp is the caller's rbp. To prevent: declare as `__attribute__((noinline))`.

```c
__attribute__((noinline))
void show_frame(void) { ... }
```

---

## Exercises

**Exercise** — Compile and run the test program. Verify the rbp values differ between functions.

**Exercise** — Use `gdb` to single-step through `main` calling `show_frame`. Confirm rbp values match what your program prints.

**Exercise** — Compile with `-O2`. Does the program still work? Why might it fail?

**Exercise** — Verify that `__builtin_frame_address(1)` returns the caller's frame pointer. Compare to `*(unsigned long *)current_rbp`.

**Exercise** — Write `show_frame` without `__attribute__((noinline))`. Compile with `-O2`. Did the compiler inline it? What does the output look like?

---

Next: `02-walking-the-frame-chain.md` — following the chain of saved frame pointers.
