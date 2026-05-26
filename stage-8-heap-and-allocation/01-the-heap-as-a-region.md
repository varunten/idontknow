# 8.01 — The Heap as a Region

## The Problem This File Solves

The "heap" is not a special language feature or a complex data structure. It is a **region of the process's address space**, just like the text, data, BSS, and stack segments (Stage 3.04). The C library's `malloc` and `free` are user-space functions that parcel out this region. This file describes the heap as a region and previews how it's managed.

---

## Where the Heap Lives

In a typical 64-bit Linux process address space:

```
High address
  ┌──────────────────┐
  │  Kernel space    │
  ├──────────────────┤
  │  Stack (↓)       │
  ├──────────────────┤
  │  ...             │
  │  Shared libs,    │
  │  mmap'd regions  │
  │  ...             │
  ├──────────────────┤
  │                  │
  │  Heap (↑)        │  ← starts here, grows upward
  │                  │
  ├──────────────────┤
  │  BSS             │
  │  Data            │
  │  Text            │
  └──────────────────┘
Low address
```

The heap starts just above the BSS segment and **grows upward** as more memory is allocated. The "top of the heap" is called the **program break** (the `brk` pointer in OS-speak).

Unlike the stack, the heap is not a fixed-size region with a guard page. It grows on demand. When the C library needs more heap space, it asks the OS to extend the heap.

---

## Two OS Primitives the Allocator Uses

The C library's `malloc` is built on top of two OS primitives:

### `sbrk` (Historical)

`sbrk(n)` extends the program break by `n` bytes (or shrinks if `n` is negative):

```c
void *p = sbrk(4096);     // get a 4-KB chunk by extending the heap
```

This is the original Unix interface. It's a linear, sequential allocator: you can only grow the heap from the top, and shrinking requires releasing the most recent allocations first. Modern allocators rarely use `sbrk` directly except for small initial allocations.

### `mmap` (Modern)

`mmap` creates a mapping into the process's address space, drawing from anywhere in the available range:

```c
void *p = mmap(NULL, size, PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
```

`mmap` is more flexible: it can allocate large chunks at arbitrary addresses, and you can `munmap` an individual chunk to return it to the OS.

Modern allocators (glibc's `malloc`, jemalloc, tcmalloc) typically use:
- `sbrk` for small allocations from the main heap arena.
- `mmap` for large allocations (typically > 128 KB), which gives the OS the option to release the memory immediately on `free`.

---

## The Allocator's Job

`malloc` and `free` are **library functions**, not system calls. The C library implements them in user space. Their job:

1. **`malloc(n)`**: find or create a contiguous block of at least `n` bytes; return a pointer to it.
2. **`free(p)`**: return the block pointed to by `p` to the allocator's free list, possibly merging with adjacent free blocks.

The allocator manages a private data structure (the free list) to track which blocks of the heap are currently in use and which are free. When you call `malloc(64)`, it doesn't always go to the OS — usually, it finds an existing free block in the free list and returns part of it.

---

## A Day in the Life of the Heap

```c
char *a = malloc(100);    // first call: allocator may ask OS for, say, 4 MB
char *b = malloc(200);    // allocator finds space in its existing arena
char *c = malloc(50);     // same
free(b);                  // b's block goes back to the free list
char *d = malloc(180);    // may reuse b's block (180 < 200)
```

A simplified picture of the heap after each step:

```
After malloc(100):
[a: 100 used][... 4MB - 100 free ...]

After malloc(200):
[a: 100][b: 200][... 4MB - 300 free ...]

After malloc(50):
[a: 100][b: 200][c: 50][... 4MB - 350 free ...]

After free(b):
[a: 100][FREE: 200][c: 50][... 4MB - 350 free ...]
                ↑
                In the free list

After malloc(180):
[a: 100][d: 180][FREE: 20][c: 50][...]
                       ↑
                       Splinter left over from b's block
```

The allocator carefully tracks blocks and free space. We will see the details in `04-free-lists-and-block-headers.md`.

---

## The Heap Doesn't Always Shrink

When you `free` a block, it goes back to the allocator's free list — but the heap as a whole does not shrink. The OS still owns the memory; the C library just marks the block as available for reuse.

Why? Because shrinking the heap is expensive (a system call) and often pointless (the program will probably allocate more memory soon). Allocators keep memory in user space and only release back to the OS in specific cases:

- When a large `mmap`-allocated block is freed, `munmap` is called and the memory is genuinely returned.
- Periodically, when many small blocks at the top of the heap are free, the allocator may call `sbrk(-N)` to shrink.

For most allocator implementations, **a long-running process's heap may grow over time but rarely shrinks back**. This is why programs that allocate-and-free a lot can show steady or growing memory usage even with no leak — it's just unreturned cache.

---

## Comparing Heap and Stack Layout

| Property             | Stack                         | Heap                           |
|----------------------|-------------------------------|----------------------------------|
| Region location      | High end of address space     | Above BSS, low end             |
| Growth direction     | Downward (toward low)         | Upward (toward high)           |
| Size                 | Fixed (typically 8 MB)        | Grows as needed (~128 TB on 64-bit) |
| Allocator            | Compiler (prologue/epilogue)  | C library (`malloc`/`free`)    |
| Per-allocation cost  | A few CPU cycles              | ~100s of nanoseconds           |
| Fragmentation        | None                          | Yes (internal and external)   |
| Cache friendliness   | Excellent                     | Variable                       |

These are complementary, not competing. The stack is for short-lived predictable data; the heap is for everything else.

---

## How `malloc` Returns a Pointer

The pointer `malloc` returns is **not** the start of the OS's allocation. It's the start of the **usable bytes**. Just before the usable bytes, the allocator stores its own bookkeeping (a header). When you call `free(p)`, the allocator looks just before `p` to find the header, which tells it the block's size and other info.

```
Heap layout for one allocation:
   [header (e.g., 16 bytes)][usable bytes (N)][maybe trailer]
   ↑                       ↑
   "raw" allocation        ← p (what malloc returns)
   used by allocator
```

The header is invisible to your code, but it's there. We will see its structure in `04`.

---

## Practical Notes

- `malloc(0)` is allowed by the C standard; it may return NULL or a valid pointer that you can free but not dereference. Don't rely on either.
- `free(NULL)` is a no-op. Safe to call.
- `malloc` does not zero the memory. Use `calloc` if you want zero-initialization.
- Allocations are aligned to a stricter-than-`max_align_t` boundary (typically 16 bytes on x86-64). This guarantees you can store any type in the allocated memory.

---

## A Visualization of the Heap

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    void *a = malloc(100);
    void *b = malloc(200);
    void *c = malloc(50);
    printf("a = %p (size 100)\n", a);
    printf("b = %p (size 200)\n", b);
    printf("c = %p (size 50)\n", c);
    free(a); free(b); free(c);
    return 0;
}
```

Run on Linux:

```
a = 0x55fa12345010   (size 100)
b = 0x55fa12345080   (size 200)
c = 0x55fa12345150   (size 50)
```

Three pointers, growing upward in address. The gaps between (e.g., `0x080 - 0x010 = 0x70 = 112 bytes` for the 100-byte allocation) include the allocator's header.

(Actual addresses depend on ASLR and allocator behavior.)

---

## Exercises

**Exercise 8.01.1** — Write a program that performs five `malloc`s of varying sizes and prints each address. Compute the gap between consecutive pointers. What can you infer about the header size?

**Exercise 8.01.2** — Read the man page for `brk(2)` and `sbrk(2)`. Why are they deprecated? What does the deprecation notice recommend instead?

**Exercise 8.01.3** — A program allocates 1 MB, frees it, and exits. Does it call `sbrk(-1MB)` to return the memory to the OS? Why or why not?

**Exercise 8.01.4** — Why is the heap not protected by a guard page like the stack is? Speculate on the reason.

**Exercise 8.01.5** — Use `cat /proc/self/maps` from a running program to see the heap segment. What is its size before and after allocating 100 MB?

---

Next: `02-sbrk-and-mmap.md` — the two OS primitives in detail.
