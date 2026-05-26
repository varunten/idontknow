# 3.04 — Segments: Text, Data, BSS, Stack, Heap

## The Problem This File Solves

The previous file gave the layout. This file goes deeper: what *exactly* lives in each segment, what the permissions imply, and how the program's source code translates into segment placement at compile time. This is the file you reference when asked "where does this variable live?"

---

## Text (Code) Segment

**What's in it:** The compiled machine code of your program — the bytes that the CPU executes when it follows your `main`, your function calls, your library calls. Also includes:

- Compiled instructions of every function defined in your code.
- Compiled instructions of every function from statically linked libraries.
- Read-only data that the compiler chose to place near code: jump tables, switch tables, certain constants.
- **String literals** in C: `const char *s = "hello"` places the bytes `'h','e','l','l','o','\0'` in the text segment, and `s` points there.

**Permissions:** read + execute. Not writable.

```c
const char *s = "hello";
s[0] = 'H';        // UNDEFINED BEHAVIOR: trying to write to read-only memory
```

On most systems, this attempt produces a segfault because the page is mapped read-only. The exact behavior is technically undefined under the C standard.

**Sharing:** the kernel can map the same physical text pages into multiple processes running the same program (because the pages are read-only and identical). Running 100 instances of `bash` does not use 100× the code memory.

> **[COMMON MISTAKE]**
>
> Treating `char *s = "hello"` as a writable buffer. The string literal is in read-only memory. Writing to it crashes or has undefined effect. To get a writable copy:
>
> ```c
> char s[] = "hello";        // s is a stack-allocated array initialized from the literal
> ```
>
> The array `s` is on the stack; modifications to it are fine.

---

## Data Segment

**What's in it:** global and static variables initialized with non-zero values:

```c
int g_count = 42;             // data
static double s_threshold = 0.5;   // data
const int g_array[] = {1, 2, 3};   // data (or text, if compiler decides — see below)
```

**Permissions:** read + write, not executable.

**Loaded from:** the executable file. The initial values are stored in the binary and read into memory when the program loads. The data segment is *not* zero-filled — its initial values come from the file.

**`const` qualified globals:** modern compilers often place `const` globals in a separate read-only data section (called `.rodata` in ELF terminology). This section is part of the program image and is mapped read-only. So:

```c
const int g_count = 42;
```

goes into `.rodata`, not the writable data segment. Attempting `*(int *)&g_count = 0` (cast away const, then write) is undefined behavior and usually crashes.

---

## BSS Segment

**What's in it:** global and static variables initialized to zero, or left uninitialized:

```c
int g_counter;             // BSS, zero-initialized
char g_buffer[1024];       // BSS, all zero-filled
static int s_state = 0;    // BSS — explicit zero is the same as uninitialized for globals
```

**Permissions:** read + write, not executable.

**Loaded from:** nothing. The executable records only the *size* of the BSS. At program start, the kernel allocates zero-filled pages on demand as the program touches them.

The name "BSS" stands for "**B**lock **S**tarted by **S**ymbol," a relic of the IBM 7090 assembler. The acronym has outlived the original meaning.

**Why uninitialized globals are zero:** because the kernel zero-fills the BSS pages. This is a guarantee from the C standard, *but only for globals/statics* — local variables get whatever bytes happen to be on the stack. Reading an uninitialized local is undefined behavior.

```c
int g_count;        // safe: guaranteed zero
int main(void) {
    int local;
    printf("%d\n", local);   // UNDEFINED BEHAVIOR: local is uninitialized
}
```

---

## Heap

**What's in it:** memory allocated with `malloc`, `calloc`, `realloc` (Stage 8).

```c
int *p = malloc(sizeof(int) * 100);   // 400 bytes on the heap
```

**Permissions:** read + write, not executable.

**Growth:** the heap starts just above the BSS and grows toward higher addresses. The allocator manages it; when it needs more memory, it calls the OS (`sbrk` to extend the heap, or `mmap` to grab a new region).

**Lifetime:** memory persists until explicitly freed with `free`. The heap does not shrink automatically when memory is freed — the allocator keeps the freed blocks in a free list for reuse. Whether the heap returns memory to the OS depends on the allocator implementation; most modern allocators (glibc, jemalloc, tcmalloc) return memory only for very large allocations.

**`malloc` and the heap are *not* the same thing.** `malloc` is the user-facing library function; the heap is one of the regions it manages. Large allocations may go directly to `mmap` rather than the heap proper. This is an allocator detail.

---

## Stack

**What's in it:** function call frames. Each function call adds a new frame containing:

- The function's local variables (`int x;`, `char buf[100];`).
- The return address (so the function knows where to jump when it returns).
- Saved registers from the caller.
- Function arguments (some on the stack, some in registers, depending on the ABI).

Function returns pop the frame, leaving the stack as it was before the call. Stage 7 covers the stack in full mechanical detail.

**Permissions:** read + write, not executable (the NX bit on the stack prevents stack-injection attacks).

**Growth direction:** downward, toward lower addresses. Calling a function decrements the stack pointer; returning increments it.

**Size limit:** typically 8 MB on Linux (`ulimit -s` shows and changes it). If a function declares a large local array (`int buf[10000000];`) or recurses very deeply, the stack pointer descends past the end of the allocated stack region and hits a **guard page** — an unmapped page just below the stack. The CPU faults, and the OS sends `SIGSEGV`. This is **stack overflow**.

> **[COMMON MISTAKE]**
>
> Declaring large arrays as local variables:
>
> ```c
> void process(void) {
>     int buf[10 * 1024 * 1024];   // 40 MB on the stack — stack overflow likely
>     ...
> }
> ```
>
> Default stack is 8 MB. A 40-MB array doesn't fit. Solutions: use `malloc` (heap) or declare the array static (BSS) or global (BSS / data).

**Per-thread stacks:** in a multithreaded program, each thread has its own stack. The default stack size for additional threads is also 8 MB. Heavy threading (thousands of threads) requires reducing per-thread stack size.

---

## Memory-Mapped Region

**What's in it:** shared libraries, files mapped with `mmap`, large `malloc` allocations (typically > 128 KB), and per-thread stacks. The exact contents depend on the program.

**Permissions:** vary per mapping. Shared libraries are R-X for code, RW for data (just like the main program). `mmap`'d files inherit permissions from `PROT_READ`, `PROT_WRITE`, `PROT_EXEC` flags in the call.

**Why large allocations use `mmap`:** when `malloc` requests a large block (above some threshold, typically 128 KB), it calls `mmap` for an anonymous region instead of extending the heap. The advantage: when the region is freed, `munmap` returns it to the OS immediately, releasing the physical pages. Heap memory, in contrast, often stays allocated to the process even after `free`, hoping for reuse.

---

## A Concrete Example

```c
#include <stdio.h>
#include <stdlib.h>

int g_a = 1;                 // data segment
int g_b;                     // BSS
const char *g_msg = "hi";    // g_msg in data, "hi" in text (.rodata)
static int s_count = 5;      // data
static int s_idle;           // BSS

int main(int argc, char **argv) {
    int local = 7;           // stack
    static int s_local = 0;  // BSS (statics inside functions go to BSS/data)
    char buf[100];           // stack
    int *heap_p = malloc(40);  // heap_p is on stack, *heap_p is on heap
    printf("hello\n");       // "hello\n" is in text
    free(heap_p);
    return 0;
}
```

By address layout, low to high:

1. Text: `main`, `printf`, `"hi"`, `"hello\n"`.
2. Data: `g_a = 1`, `g_msg`, `s_count = 5`.
3. BSS: `g_b = 0`, `s_idle = 0`, `s_local = 0`.
4. Heap: the 40-byte block from `malloc`.
5. Shared libraries and `mmap` region: `libc`, etc.
6. Stack: `local = 7`, `buf[100]`, `heap_p`, `argc`, `argv`.

---

## Identifying Segment from a Pointer

A practical exercise. Given a pointer, you can often tell its segment by inspecting its value:

| Address pattern              | Segment              |
|------------------------------|----------------------|
| Near `0x400000` (small)      | Text or data         |
| Near `0x600000` (slightly higher) | Heap initially  |
| Near `0x55XXXXXXXXXX` (Linux x86-64 with ASLR) | Heap |
| Near `0x7F000000XXXX`        | mmap'd library or anonymous |
| Near `0x7FFE00000XXX`        | Stack (with ASLR)    |
| `0x0` or near 0              | Null or near-null (bug) |

For example:
- `&main` ≈ `0x401000`: text segment.
- `&g_a` ≈ `0x601000`: data segment.
- `malloc(64)` returns something like `0x55fa12345000`: heap.
- A local variable's address ≈ `0x7ffeabcd1234`: stack.

This is one of the skills that helps you debug. When `gdb` prints a stack trace and one frame's address looks "wrong" (e.g., a return address in the middle of the heap region), you know something has corrupted the call chain.

---

## A Note on `static` Inside Functions

`static` local variables (declared inside a function but with the `static` keyword) live in the BSS or data segment, *not* the stack:

```c
void counter(void) {
    static int n = 0;    // BSS or data — *not* on the stack
    n++;
    printf("%d\n", n);
}
```

Calling `counter()` repeatedly prints `1, 2, 3, ...` — the `n` persists across calls because it doesn't live in the stack frame. Its initial value is set once at program start (zero-initialized in BSS for `static int n;`, or to the explicit value for `static int n = 5;` in data).

The C standard guarantees this: `static` storage class means "static lifetime," meaning the variable lives for the entire program execution, not the function's invocation. The compiler places these variables in BSS/data accordingly.

---

## Exercises

**Exercise 3.4.1** — For each variable in the following program, identify the segment it lives in:

```c
int a = 1;
static int b = 2;
int c;
static int d;
const int e = 3;
const char *f = "abc";

int main(void) {
    int g;
    static int h = 4;
    static int i;
    char j[] = "abc";
    int *k = malloc(sizeof(int));
    return 0;
}
```

**Exercise 3.4.2** — Modify the program to print the address of each variable. Sort the variables by address and check that the order matches: text → data → BSS → heap → stack.

**Exercise 3.4.3** — Why does the following code crash on most systems?

```c
char *s = "hello";
s[0] = 'H';
```

Explain in terms of the segment `"hello"` is stored in and its permissions.

**Exercise 3.4.4** — Declare a 4-MB local array in a function. Compile and run. Does the program work? Now declare an 8-MB array. Now declare a 12-MB array (assuming default `ulimit -s` of 8 MB). Predict and verify.

**Exercise 3.4.5** — A program has a function that returns the address of a local variable:

```c
int *bad(void) {
    int x = 42;
    return &x;
}
```

Why is this bug usually caught by sanitizers (Stage 4) but sometimes "works" without them? In terms of segments and stack frames.

---

Next: `05-what-the-os-does-when-your-program-starts.md` — the lifecycle from `exec` to `_start` to `main`.
