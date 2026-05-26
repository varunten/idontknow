# 3.03 — Address Space Layout

## The Problem This File Solves

Earlier files showed the address space as an abstract array. Now we look at the concrete regions: where your code lives, where global variables live, where the stack starts, where the heap grows. This file gives you a map of the typical 64-bit Linux process's address space and explains what each region holds.

---

## The Canonical Layout

For a typical 64-bit Linux process (with ASLR enabled — the default), the layout looks like:

```
Virtual address (high)
0xFFFFFFFFFFFFFFFF  ┌────────────────────────────────────┐
                    │                                    │
                    │  Kernel space                      │
                    │  (not accessible to user code)     │
                    │                                    │
0xFFFF800000000000  └────────────────────────────────────┘
                              (canonical hole — bits 47..63 must match)
0x00007FFFFFFFFFFF  ┌────────────────────────────────────┐
                    │                                    │
                    │  Stack                             │   ← grows downward
                    │  (typically a few MB by default)   │
                    │                                    │
                    ├────────────────────────────────────┤
                    │                                    │
                    │  Unused virtual address space      │
                    │  (vast majority of the range)      │
                    │                                    │
                    ├────────────────────────────────────┤
                    │                                    │
                    │  Memory-mapped region              │
                    │  - shared libraries (libc, etc.)   │
                    │  - mmap'd files                    │
                    │  - thread stacks                   │
                    │  - anonymous mappings              │
                    │                                    │
                    ├────────────────────────────────────┤
                    │                                    │
                    │  Heap                              │   ← grows upward
                    │  (managed by malloc/free)          │
                    │                                    │
                    ├────────────────────────────────────┤
                    │  BSS (zero-init globals)           │
                    │  Data (init globals & statics)     │
                    │  Text (compiled instructions)      │
                    ├────────────────────────────────────┤
0x0000000000400000  │                                    │
                    │  Null guard pages                  │
                    │  (any access here causes SIGSEGV)  │
0x0000000000000000  └────────────────────────────────────┘
Virtual address (low)
```

The base addresses of each region are randomized by ASLR on every run. The relative arrangement (text low, stack high, heap and libraries in the middle) is conventional and consistent across Linux.

---

## Walk Through the Regions

### Null Guard (Low Addresses, ~0x0)

The bottom of the address space (typically the first 4 KB or more) is left unmapped. Any access to address `0x0` or nearby — i.e., dereferencing a null pointer — triggers a page fault that the OS translates to `SIGSEGV` (segmentation fault), killing the process.

This is **not** an accident — it's a deliberate safety feature. Null pointers are a sentinel for "this pointer points to nothing"; touching them indicates a bug, and crashing immediately is preferable to silently corrupting memory.

### Text Segment (Low, Above the Null Guard)

The **text segment** holds the compiled machine code of the program. The CPU's instruction pointer (`rip`) reads from here when executing your `main`, your functions, and code from statically linked libraries.

Permissions: **read + execute**, no write. The OS marks the text segment as non-writable so that bugs (or attacks) cannot modify the running code. The OS may share the same physical pages across multiple instances of the same program — if you run `bash` twice, both processes share one set of code pages.

### Data Segment (Just Above Text)

The **data segment** holds global and static variables initialized with non-zero values.

```c
int g_count = 42;       // lives in data
char g_name[] = "hello";  // lives in data
```

Permissions: **read + write**, no execute. The OS marks these pages as non-executable so that attackers cannot write code into a global variable and jump to it.

The values are loaded from the executable file at program start.

### BSS Segment (Just Above Data)

The **BSS segment** holds global and static variables initialized to zero (or uninitialized — in C they are the same).

```c
int g_buffer[1024];      // lives in BSS
static int s_count;      // lives in BSS
```

Permissions: same as data (RW, no execute). The values are not stored in the executable file — only the size of the BSS region is recorded. At program start, the OS allocates zero-filled physical pages for the BSS as needed (using demand paging, so the physical RAM is allocated lazily).

This is why **uninitialized globals are guaranteed zero in C** — the OS zero-fills the BSS. (Local variables are different — they live on the stack and are *not* zero-initialized. Reading them is undefined behavior, Stage 9.)

### Heap (Above BSS)

The **heap** is the region used by dynamic allocation: `malloc`, `calloc`, `realloc`. It starts just above the BSS and grows toward higher addresses as the program allocates more memory.

The allocator (Stage 8) manages the heap. It requests memory from the OS in chunks (via `sbrk` or `mmap`), parcels it out to user requests, and tracks free blocks for reuse.

Permissions: RW, no execute.

### Memory-Mapped Region (Middle to Upper)

In the middle of the address space, between the heap and the stack, the OS places **memory-mapped regions**:

- **Shared libraries**: `libc`, `libm`, `libpthread`, and any other dynamically linked libraries the program uses. The dynamic loader maps these into the address space when the program starts.
- **Files mapped with `mmap`**: when your code calls `mmap(NULL, size, ..., fd, offset)`, the kernel finds a range of unused virtual addresses in this region and maps it.
- **Anonymous mappings**: `mmap` with `MAP_ANONYMOUS` (used for thread stacks, large allocations from `malloc`, etc.).
- **Per-thread stacks**: each thread has its own stack, typically allocated as an anonymous mmap region.

The size and arrangement of these mappings depend on the program. Use `cat /proc/PID/maps` to see the actual mappings for any process.

### Stack (High Addresses)

The **stack** holds function call frames, local variables, and the return addresses that allow functions to return to their callers. It starts near the top of the user address space and grows toward lower addresses as functions are called.

```c
int main(void) {
    int x = 42;       // x lives on the stack
    char buf[100];    // buf lives on the stack
    return foo(x);    // calling foo pushes a new frame
}
```

The default stack size on Linux is typically **8 MB** (configurable with `ulimit -s`). If a program's stack grows past its allotted size — usually through deep or infinite recursion — it hits the **guard page** at the bottom of the stack region and faults, causing a "stack overflow" segfault.

Permissions: RW, no execute. The NX bit on the stack prevents stack-based code execution attacks.

We will detail the stack in Stage 7.

### Kernel Space (Top)

The top half of the virtual address space is reserved for the kernel. User code cannot access it directly — any attempt would cause a fault. System calls transfer control to the kernel, which runs with full access to kernel memory.

Kernel memory is mapped into every process's address space (this is faster than switching page tables on every system call). The hardware ensures user-mode code cannot read or write kernel pages.

---

## ASLR: Address Space Layout Randomization

The base addresses of each region are randomized on every process start when ASLR is enabled (the Linux default). This means:

- The stack base address varies by ~16 MB each run.
- The heap base varies similarly.
- Shared libraries are loaded at random addresses.
- The text segment may or may not be randomized depending on whether the binary was compiled as PIE (Position-Independent Executable).

ASLR is a security feature. Without it, an attacker exploiting a buffer overflow could rely on fixed addresses for libc functions, system calls, etc. With ASLR, the attacker must first leak an address to know where libc is loaded.

You can observe ASLR by running a small program twice that prints `&main`, `&g_count`, `&local`, and a `malloc`'d pointer. The values will differ between runs, but the *relative* sizes (e.g., main < heap < stack) will be consistent.

To disable ASLR temporarily for debugging:

```bash
setarch $(uname -m) -R ./my_program
```

This makes addresses reproducible across runs, useful when debugging memory issues with `gdb`.

---

## Reading Process Maps on Linux

Linux exposes the address space layout through `/proc/PID/maps`. The output looks like:

```
00400000-0040c000 r-xp 00000000 fd:01 12345    /home/user/myprog
0060b000-0060c000 r--p 0000b000 fd:01 12345    /home/user/myprog
0060c000-0060d000 rw-p 0000c000 fd:01 12345    /home/user/myprog
0060d000-0062e000 rw-p 00000000 00:00 0        [heap]
7fff89abc000-7fff89add000 rw-p 00000000 00:00 0 [stack]
...
```

Each line is one mapped region: start address, end address, permissions (`rwxp` = read/write/execute/private), file offset (for file-backed regions), device, inode, and the file path (or a special tag like `[heap]` or `[stack]`).

This is the canonical view of the address space at any moment. When debugging crashes, the segfault address can be looked up in `/proc/PID/maps` to identify which region it fell in.

---

## Identifying a Region from an Address

Practical skill: given a pointer value, guess what region it's in.

| Address pattern         | Likely region                           |
|-------------------------|------------------------------------------|
| `0x4XXXXX` or low       | Text segment, data, BSS (depending on the program) |
| `0x5XXXXXXXXXXX`        | Heap (with ASLR on Linux x86-64)        |
| `0x7FXXXXXXXXX`         | Shared library, stack, or `mmap` region |
| `0x7FFEXXXXXXXX`        | Stack (with ASLR)                       |
| Very small (`0x0` to `0x1000`) | Likely null or near-null (bug indicator) |

With practice, you can read a stack trace from a debugger and immediately identify which addresses are stack frames, which are code, which are heap allocations.

---

## Exercises

**Exercise 3.3.1** — Write a C program that declares one variable in each segment: a global initialized to non-zero (data), a global initialized to zero (BSS), a local in `main` (stack), and a pointer returned by `malloc(64)` (heap). Print the address of each. Predict the relative ordering before running. Verify your predictions.

**Exercise 3.3.2** — Run your program from 3.3.1 twice. Identify which addresses change between runs (due to ASLR) and which stay the same (or nearly so).

**Exercise 3.3.3** — On Linux, `cat /proc/self/maps` while inside an interactive shell. Identify: the shell's text segment, its heap, its stack, at least three loaded shared libraries (`libc`, `libdl`, etc.).

**Exercise 3.3.4** — Why are uninitialized global variables guaranteed zero in C, but uninitialized local variables not? Refer to the BSS and stack segments.

**Exercise 3.3.5** — A bug report claims "the program segfaults at address 0x7ffe00012345." Without looking at the code, what is your first guess about the cause? Justify by the address's likely region.

---

Next: `04-segments-text-data-bss-stack-heap.md` — deeper detail on the contents and permissions of each segment.
