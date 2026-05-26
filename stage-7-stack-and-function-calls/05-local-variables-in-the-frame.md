# 7.05 — Local Variables in the Frame

## The Problem This File Solves

A function's local variables live in its stack frame. The compiler assigns each local a fixed offset from the frame pointer (or stack pointer). This file shows how locals are laid out, why some "locals" never make it to memory (they live in registers), and what `&local_var` actually returns.

---

## Locals Get Frame-Pointer-Relative Offsets

```c
void f(void) {
    int x;
    int y;
    int z;
}
```

In an unoptimized build (`-O0`), the compiler assigns offsets from `rbp`:

```
x at [rbp - 4]
y at [rbp - 8]
z at [rbp - 12]
```

The first local (`x`) is closest to `rbp` (offset -4). Subsequent locals are at progressively more negative offsets. The total local space is reserved at the prologue with `sub rsp, 16` (rounded up for 16-byte alignment).

The compiler picks the offsets at compile time and uses them throughout the function. `x` is *always* at `[rbp - 4]` in this function's body.

---

## Layout Within the Frame

Default layout for `int x; int y; int z;`:

```
Offset from rbp   Content
+8                Return address
0                 Saved rbp
-4                x
-8                y
-12               z
                  (-13 to -16 padding for alignment, depending on `sub rsp, 16`)
                  ↑ rsp
```

The frame size is 16 (subtracted by the prologue), even though only 12 bytes are used for locals. The extra 4 bytes maintain 16-byte alignment after the saved rbp.

For larger frames (multi-array locals, large arrays), the size grows accordingly. The compiler always uses a multiple of 16.

---

## `&local_var` Returns a Stack Address

```c
void f(void) {
    int x = 42;
    printf("%p\n", &x);    // prints x's stack address
}
```

`&x` evaluates to `rbp - 4` (or wherever `x` lives). This is a valid pointer **while the function is running**. After `f` returns, the address still exists numerically but no longer belongs to anything; the bytes will be overwritten by the next function's frame.

This is why returning the address of a local is a bug:

```c
int *bad(void) {
    int x = 42;
    return &x;      // address valid only during bad()'s execution
}

int *p = bad();
*p;                 // UB: dangling pointer
```

GCC and Clang warn about this pattern (`-Wreturn-stack-address`).

---

## Why Some Locals Don't Have Addresses

At higher optimization levels, the compiler may keep locals entirely in registers. They never get a stack address.

```c
int f(int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) sum += i;
    return sum;
}
```

At `-O2`, the compiler likely keeps `sum` in `eax` and `i` in `edx` (or wherever). There is no memory access for them. `&sum` would only have an address if you took the address — that's a request that forces the compiler to put `sum` in memory.

The C standard guarantees that if you take the address of a variable, it has an address. If you don't, the compiler can put it anywhere convenient.

---

## Register Variables (Historical)

C has a `register` keyword to hint the compiler to keep a variable in a register:

```c
register int i;
```

It's a hint, not a guarantee. Modern compilers do their own register allocation and largely ignore the hint. The keyword does enforce one rule: **`&i` is illegal for `register` variables**, because there might not be an address.

In practice, `register` is rarely used in new code. The compiler is smarter than the human about register allocation.

---

## Aligned Locals

The compiler ensures each local is at an offset compatible with its type's alignment:

```c
void f(void) {
    char  c;       // 1 byte
    double d;      // 8 bytes; needs 8-byte alignment
    int   i;       // 4 bytes
}
```

Layout:

```
Offset from rbp   Content
-1                c          (offset must be a multiple of 1; -1 is OK)
-8                d          (offset must be a multiple of 8; -1 is bad; place at -8)
                   ↑ padding bytes between c and d
-12               i          (offset must be a multiple of 4; -12 is OK)
```

The compiler may also reorder locals for tighter packing (it has no obligation to preserve declaration order for locals, only for struct fields).

---

## Arrays as Locals

```c
void f(void) {
    int arr[5];
    arr[2] = 99;
}
```

The array occupies 20 contiguous bytes on the stack. If `arr[0]` is at `rbp - 20`:

```
Offset from rbp   Content
-20               arr[0]
-16               arr[1]
-12               arr[2]
-8                arr[3]
-4                arr[4]
```

`arr[2] = 99` translates to `mov [rbp - 12], 99`. The compiler computed `rbp - 20 + 2 × sizeof(int) = rbp - 12`.

Large arrays as locals can blow the stack:

```c
void f(void) {
    int arr[10000000];   // 40 MB — overflow on default 8 MB stack
}
```

This compiles fine. At runtime, the prologue's `sub rsp, 40000000` advances `rsp` past the stack guard page, faulting.

Always use `malloc` for arrays whose size approaches or exceeds 1 MB.

---

## Initialization of Locals

```c
void f(void) {
    int a;            // uninitialized — garbage
    int b = 42;       // initialized to 42
    int arr[3] = {1, 2, 3};   // initialized array
    int big[100] = {0};       // all zeros
}
```

For `int a`: the bytes at `[rbp - 4]` are whatever the stack contained before. They could be anything; reading `a` is undefined behavior.

For `int b = 42`: the compiler emits `mov [rbp - 8], 42` after the prologue.

For `int arr[3] = {1, 2, 3}`: typically 3 separate `mov` instructions, one per element.

For `int big[100] = {0}`: typically a call to `memset` or a tight loop, depending on the compiler and optimization level. Zero-initializing 400 bytes is not instant; it's an O(N) operation.

---

## Locals with Constructor Side Effects (C++ Only)

C doesn't have constructors, so this is C++ territory: an object with a non-trivial constructor (like `std::string`) requires the compiler to call the constructor at the point of declaration. The lifetime is still bounded by the function's scope.

In C, locals are just bytes. Initialization is whatever the source code says (an assignment-like operation). No hidden function calls.

---

## A Frame Layout Example

```c
void f(void) {
    int      a = 1;
    double   b = 3.14;
    char     c = 'x';
    int      arr[3] = {10, 20, 30};
    char    *p = NULL;
}
```

Predicted layout (compiler may rearrange):

```
Offset from rbp     Content                    Size
-8                  b                          8
-12                 a                          4
-16                 (padding for next field)
-24                 p                          8
-28                 arr[2]
-32                 arr[1]
-36                 arr[0]
-37                 c                          1
-38..-48            padding for alignment

Total reserved: ~48 bytes (16-byte aligned to ~48 or 64).
```

Real compilers may pack this differently. Inspect with `-S` to see.

---

## Spill Space

If a function uses more registers than are available, the compiler **spills** some values to the stack. Spill slots live in the frame, alongside regular locals.

```c
int compute(int a, int b, int c, int d, int e, int f, int g, int h) {
    int sum = a + b + c + d + e + f + g + h;
    return sum;
}
```

At `-O0`, all 8 arguments and `sum` may be spilled to the stack (since the compiler doesn't try to keep things in registers). At `-O2`, the compiler keeps as many as possible in registers, spilling only when necessary.

Spill slots are part of the frame's "locals" region. They're not declared in source; the compiler invents them.

---

## VLAs and Dynamic Frame Sizes

C99 variable-length arrays (VLAs) allow runtime-sized locals:

```c
void f(int n) {
    int arr[n];      // size depends on n
}
```

The frame size is now dynamic. The compiler emits code to compute the size at function entry:

```
mov eax, n
shl eax, 2       ; size in bytes
sub rsp, rax     ; reserve dynamically
```

VLAs save you a `malloc/free` pair for small temporary arrays, but:

- They risk stack overflow if `n` is large.
- They were made optional in C11; some compilers (MSVC) don't support them.
- They complicate stack unwinding.

Modern style avoids VLAs. Use `malloc` for runtime-sized buffers.

---

## Exercises

**Exercise 7.05.1** — Compile a function with 5 int locals at `-O0` and `-O2`. Inspect the assembly. At `-O0`, where does each local live? At `-O2`, how many of them have stack addresses?

**Exercise 7.05.2** — Write a function with `int x; int *p = &x;`. Even at `-O2`, `x` must have a stack address (because of `&x`). Inspect the assembly to confirm.

**Exercise 7.05.3** — Declare `char buf[1024 * 1024 * 16]` as a local. Compile and run. Predict the result. (Hint: 16 MB exceeds default 8 MB stack.)

**Exercise 7.05.4** — Why might the compiler not put a local at the exact offset its size suggests? Refer to alignment.

**Exercise 7.05.5** — A VLA of size `n` is declared at the top of a function. At what point in the assembly is the stack adjusted to make room for it? When is it released?

---

Next: `06-the-return-address.md` — the return address on the stack and how buffer overflows exploit it.
