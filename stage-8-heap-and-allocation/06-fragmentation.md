# 8.06 — Fragmentation

## The Problem This File Solves

The heap can become **fragmented**: split into many small free regions that, individually, cannot satisfy large requests, even when the total free space is plenty. This file defines internal and external fragmentation, shows when each happens, and explains the limits on what allocators can do about it.

---

## Two Kinds of Fragmentation

### Internal Fragmentation

When an allocated block is **larger than the user requested**, the extra bytes inside the block are wasted from the user's perspective:

```
malloc(33)  →  allocator gives a 48-byte block (rounded up to multiple of 16)

[used block: 48 bytes total]
 ↑ user pointer
 ↑ usable 33 bytes (per user)
 ↑ 15 wasted bytes (internal fragmentation)
```

Causes:
- **Alignment**: allocations are rounded up to alignment multiples (16 bytes on x86-64).
- **Header overhead**: each block has a header (e.g., 16-32 bytes), which adds to the block's effective size.
- **Splitting policy**: a free block close to but slightly larger than the request might not be split, leaving the user with more bytes than asked.

For small allocations (e.g., 1 byte), internal fragmentation can be 100% — the user got 1 useful byte but consumed dozens of bytes including the header.

### External Fragmentation

When the heap has many small free regions, but no single region is large enough for a request:

```
[USED: 100][FREE: 64][USED: 200][FREE: 64][USED: 50][FREE: 64][USED: 100]
```

Total free: 192 bytes. Largest contiguous free: 64 bytes. A `malloc(128)` will fail despite there being more than enough total free space.

Causes:
- Many small allocations and frees in interleaved patterns.
- Long-lived allocations that "anchor" between free regions, preventing coalescing.
- Mismatched allocation sizes that leave awkward gaps.

External fragmentation is the more damaging form because it's not fixable without compaction (which C cannot do).

---

## Measuring Fragmentation

For a snapshot of the heap:

```
Internal fragmentation = (sum of internal padding) / (total allocated bytes)
External fragmentation = 1 - (largest contiguous free) / (total free bytes)
```

An "internal fragmentation" of 10% means 10% of allocated memory is overhead.
An "external fragmentation" of 80% means most of the free memory is in small pieces.

In practice, internal fragmentation is bounded (depends on allocator design); external can grow unbounded over time for some workloads.

---

## A Worked Example: External Fragmentation

A program does the following:

```c
void *blocks[1000];
for (int i = 0; i < 1000; i++) {
    blocks[i] = malloc(64);     // 64 KB total allocations
}
for (int i = 0; i < 1000; i += 2) {
    free(blocks[i]);             // free every other block
}
// Now blocks 1, 3, 5, ... are still allocated; 0, 2, 4, ... are free.
```

After this loop, the heap looks like:

```
[free: 64][used: 64][free: 64][used: 64]...[free: 64][used: 64]
```

Total free: 32 KB. Largest contiguous free: 64 bytes. A `malloc(128)` will fail.

This is the canonical external-fragmentation scenario: even-indexed frees create 64-byte holes alternating with the still-allocated odd-indexed blocks. Coalescing can't help because every "free" block is bounded by "used" blocks.

To recover, the program must free the odd-indexed blocks too. Then all blocks merge into one large free region. But until then, the heap is "fragmented" — full of holes too small to use.

---

## Why C Cannot Compact

Compaction would move used blocks to one end of the heap, consolidating all free space at the other end:

```
Before: [used: 64][free: 64][used: 64][free: 64]
After:  [used: 64][used: 64][free: 128]
```

Result: total free is the same, but it's now contiguous. A `malloc(128)` succeeds.

But compaction requires **updating every pointer that points into the heap**. If a program has `int *p = malloc(64)`, and `p` is now stored in a stack variable, a struct field, or another heap allocation, the runtime would need to find and rewrite that pointer when the allocation moves.

C cannot do this because:

- It doesn't know where every pointer is. Pointers can live anywhere — in registers, on the stack, in global variables, in mmap'd files, in other heap allocations.
- Pointers may be cast to integers and back. The runtime can't always tell what's a pointer.
- Pointer arithmetic produces pointers into the middle of allocations. Moving the allocation would invalidate them.

Languages with garbage collection (Java, Go, C#) **can** compact because the runtime knows about every pointer. The GC's compaction step moves blocks and updates all references. C trades this for simpler semantics and predictable performance.

The takeaway: in C, **fragmentation accumulates over time** and there's no way to fix it short of restarting the program (which resets the heap).

---

## Mitigating Fragmentation

Without compaction, allocators reduce fragmentation through:

### 1. Coalescing (already covered)

Merging adjacent free blocks prevents *some* fragmentation. But only adjacent blocks; non-adjacent free blocks stay separate.

### 2. Segregated Free Lists

Keep separate free lists for different size classes:

```
Size class 16:   [free 16] → [free 16] → ...
Size class 32:   [free 32] → [free 32] → ...
Size class 64:   [free 64] → [free 64] → ...
...
```

When `malloc(N)` is called, look in the size class that includes `N`. If empty, go to the next larger size class and split.

Benefit: same-size allocations and frees create predictable layouts. A program that allocates many 64-byte structs repeatedly stays in the "64" size class, where freed blocks immediately become reusable.

Modern allocators (jemalloc, tcmalloc, glibc's allocator) all use segregated free lists.

### 3. Buddy Allocation

A specific allocator design that uses size classes that are powers of 2 (16, 32, 64, 128, ...). Splitting a block creates two equal-size "buddies"; coalescing rejoins buddies. The buddy of a block is at a known address (computed by flipping a bit), so coalescing is fast.

Buddy allocators have low external fragmentation but higher internal (allocations are rounded up to powers of 2, wasting up to 50% per block).

Used in the Linux kernel's page allocator.

### 4. Slab Allocation

For fixed-size objects, allocate a "slab" (a region) and parcel it into objects of one size. No fragmentation between objects of that size; only the slab itself can be partially full.

Used in kernels for kernel object caches, and in some C++ libraries for object pools.

### 5. Allocator Choice

Different allocators have different fragmentation behavior. For long-running services with predictable allocation patterns, choosing a specialized allocator (jemalloc, tcmalloc) often reduces fragmentation compared to glibc's default.

---

## When Fragmentation Matters

For many programs, fragmentation is **not** a significant problem:

- Short-lived programs reset the heap on exit.
- Programs with predictable allocation patterns (e.g., a web server processing requests) have allocations that come and go in matched patterns.
- Heap sizes well below the available memory mean some fragmentation is fine.

Fragmentation becomes a problem for:

- Long-running daemons that allocate and free in unpredictable patterns.
- Programs that allocate many sizes from many threads.
- Memory-constrained systems (embedded) where every wasted byte matters.

For most code, just use the system `malloc` and don't worry about fragmentation until profiling shows it matters.

---

## Detecting Fragmentation

On Linux, the `/proc/self/maps` file shows your mappings, but not block-level fragmentation. To inspect:

- **`mallinfo` / `mallinfo2`** (glibc-specific): returns statistics on the allocator's state, including total free and largest free.
- **`malloc_info`** (glibc): writes an XML report of the allocator's state.
- **`jemalloc`** and **`tcmalloc`** have their own statistics functions.

Example:

```c
#include <malloc.h>

struct mallinfo2 info = mallinfo2();
printf("Total allocated: %zu\n", info.uordblks);
printf("Total free: %zu\n", info.fordblks);
```

For deeper inspection, custom allocators with debug modes (or tools like Valgrind's massif) give per-block detail.

---

## Internal Fragmentation Example

```c
char *a = malloc(1);       // allocator gives ~32 bytes (16 header + 16 user)
char *b = malloc(16);      // allocator gives ~32 bytes
char *c = malloc(17);      // allocator gives ~48 bytes (next multiple of 16)
```

User asked for 1 + 16 + 17 = 34 bytes. Allocator gave 32 + 32 + 48 = 112 bytes. Internal fragmentation: (112 - 34) / 112 = 70%.

For small allocations, the overhead dominates. For larger allocations (KB-sized), internal fragmentation is < 1%.

This is one reason to batch small allocations: an "object pool" allocates one large block and parcels it into 16-byte objects, paying the header cost once instead of once per object.

---

## Exercises

**Exercise 8.06.1** — Create the external-fragmentation scenario from this file: allocate 100 blocks of 64 bytes each, then free every other one. Print the largest contiguous free block (via `mallinfo` or manual heap inspection). Confirm it's 64 bytes.

**Exercise 8.06.2** — Calculate the internal fragmentation for a series of small allocations: `malloc(1)`, `malloc(8)`, `malloc(17)`, `malloc(32)`. Assume the allocator rounds to 16-byte blocks with a 16-byte header.

**Exercise 8.06.3** — Why doesn't `malloc` reduce internal fragmentation to zero? What would change in the API or allocator design to eliminate it?

**Exercise 8.06.4** — Read about jemalloc's segregated-fit design (its README is detailed). How does it reduce fragmentation compared to a simple first-fit allocator?

**Exercise 8.06.5** — A long-running program's RSS grows over time even though it allocates and frees in matched pairs. Explain why fragmentation could cause this (the heap grows because the allocator can't reuse fragmented free space).

---

Next: `07-what-free-does.md` — the `free` function in detail.
