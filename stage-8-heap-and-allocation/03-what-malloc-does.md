# 8.03 — What `malloc` Does

## The Problem This File Solves

You call `malloc(n)`. It returns a pointer to `n` usable bytes. What did it do? This file gives the high-level algorithm: search the free list, return a fit if found, request more memory from the OS otherwise. The next files (`04`–`06`) cover the data structures and edge cases.

---

## The High-Level Algorithm

```
malloc(n):
    1. Round n up to align to header size and minimum allocation.
    2. Search the free list for a block of size >= n + header_size.
    3. If found:
        a. If the block is much larger than needed, split it; return only what's required.
        b. Mark the block as allocated; remove from free list.
        c. Return pointer to the usable bytes (just past the header).
    4. If not found:
        a. Request more memory from the OS (sbrk or mmap).
        b. Split off n bytes; put the rest on the free list.
        c. Return pointer to usable bytes.
    5. If OS denies: return NULL.
```

That's the core. Real allocators add optimizations (size-class bins, thread-local caches, etc.) but the structure is the same.

---

## The Free List

The **free list** is a data structure tracking all currently-free blocks in the heap. Typical structure: a doubly-linked list of free blocks, each block carrying its own size and link pointers.

```
   ┌─────┐     ┌─────┐     ┌─────┐
   │free │ ←→  │free │ ←→  │free │
   │ 64  │     │ 128 │     │ 32  │
   └─────┘     └─────┘     └─────┘
```

Allocated blocks are not on the free list. When `free` is called on an allocated block, its data area is reclaimed; the block is added to the free list.

Real allocators use more sophisticated structures (segregated free lists by size, balanced trees, etc.) for performance. The conceptual idea is the same: a fast way to find a free block of suitable size.

We'll cover headers in `04` and search strategies in `10`.

---

## Splitting

When the free block is much larger than the request, the allocator **splits** it:

```
Before:  [FREE: 1024 bytes]
malloc(64):
After:   [USED: 64][FREE: ~960 bytes]
```

The "used" portion is returned to the caller. The remainder stays on the free list for future allocations. The exact split point depends on the allocator's minimum block size — splitting into a fragment too small to reuse is wasteful.

Without splitting, every `malloc(64)` from a 1-KB free block would consume the whole 1 KB, wasting 960 bytes. Splitting amortizes the allocator's overhead.

---

## Coalescing (Brief)

When `free` is called, the block goes back to the free list. If the adjacent blocks (immediately before or after in memory) are also free, the allocator can **merge** them into a single larger free block:

```
Before free:
  [USED: 100][USED: 64][USED: 50][FREE: 200]

free the middle:
  [USED: 100][FREE: 64][USED: 50][FREE: 200]
                       ↑ The middle 64 became free, but its neighbors are not.

Now free the [USED: 50] block:
  [USED: 100][FREE: 64][FREE: 50][FREE: 200]
                       ↑          ↑
                       Adjacent free blocks — should coalesce.

After coalescing:
  [USED: 100][FREE: 114][FREE: 200]
                       ↑
                       Adjacent again — coalesce more.

Final:
  [USED: 100][FREE: 314]
```

Without coalescing, the heap accumulates many small fragments. Coalescing prevents fragmentation from growing without bound. Stage 8.05 covers it in detail.

---

## A Worked Example

Trace through a simulation:

```c
char *a = malloc(100);   // start
char *b = malloc(200);
char *c = malloc(50);
free(b);
char *d = malloc(150);
free(a);
free(c);
free(d);
```

Assume the allocator starts with an empty heap and uses first-fit (the first block big enough).

```
Initial: [free: ~4MB]

malloc(100):  ask OS once for 4MB chunk, return first 100 (plus header)
  → [USED: 100 (a)][FREE: ~4MB - 100]

malloc(200):
  → [USED: 100 (a)][USED: 200 (b)][FREE: ~4MB - 300]

malloc(50):
  → [USED: 100 (a)][USED: 200 (b)][USED: 50 (c)][FREE: ~4MB - 350]

free(b):
  → [USED: 100 (a)][FREE: 200][USED: 50 (c)][FREE: ~4MB - 350]
                   ↑ on the free list

malloc(150):
  Search free list. First fit: the 200-byte block (>= 150).
  Split: use 150, leave 50 as free.
  → [USED: 100 (a)][USED: 150 (d)][FREE: 50][USED: 50 (c)][FREE: ~4MB - 350]

free(a):
  Mark a's block free. Check neighbors: nothing before (or pre-allocated header); next is USED. Don't coalesce.
  → [FREE: 100][USED: 150 (d)][FREE: 50][USED: 50 (c)][FREE: ~4MB - 350]

free(c):
  Mark c's block free. Check neighbors: previous is FREE: 50, next is FREE: ~4MB - 350. Coalesce all three.
  → [FREE: 100][USED: 150 (d)][FREE: 50 + 50 + ~4MB - 350]
  Plus coalescing if the previous-previous is also free... here it's USED: 150, so we stop.

free(d):
  Mark d's block free. Check neighbors: previous is FREE: 100, next is the big coalesced block.
  Coalesce all three.
  → [FREE: 4 MB]  (back to one big free block, after coalescing)
```

The final state is the same as the initial — one big free block. All the operations were transient.

In practice, allocators are more sophisticated, but this is the principle.

---

## Why Not Always Call `sbrk`/`mmap`?

You might wonder: why does `malloc` maintain a free list at all? Why not just call `mmap` for every allocation?

Reasons:

1. **Syscall overhead.** A syscall (~1 μs) is slow compared to user-space bookkeeping (~10s of ns). Reusing freed blocks via a free list is much faster.

2. **Memory granularity.** `mmap` allocates in page units (4 KB minimum). For a 16-byte allocation, you'd waste 4080 bytes per call. The free list packs many small allocations into a single OS-level page.

3. **Allocation patterns.** Programs often allocate and free many small objects in quick succession. The free list lets the allocator handle these locally without OS interaction.

The free list is the user-space cache that makes `malloc` fast.

---

## What `malloc` Guarantees

The C standard specifies:

- `malloc(n)` returns a pointer to a region of at least `n` bytes, aligned for any object type. The pointer is suitable for any type (`int`, `double`, struct, etc.).
- The contents of the returned region are **indeterminate** — could be zero, could be garbage. Don't read before writing.
- If allocation fails (out of memory), returns NULL.
- The returned pointer is valid until `free`, `realloc`, or program exit.

Alignment: typically 16 bytes on x86-64. This guarantees that any standard type fits without alignment violations.

---

## When Allocation Fails

```c
char *p = malloc(huge_size);
if (p == NULL) {
    // out of memory or huge_size exceeded a limit
}
```

`malloc` returns NULL on failure. Causes:

- The OS denied the request (out of virtual memory, RLIMIT exceeded).
- The request size was negative or absurd (after signed/unsigned conversion).
- The system is under memory pressure and the OOM killer didn't kill you yet.

Always check. Programs that assume `malloc` succeeds crash mysteriously when memory runs out, and the crash is often far from the original failure.

On Linux, `malloc` returns NULL less often than you'd expect, because of **overcommit**: the kernel allows allocations that exceed available RAM, then deals with the actual shortage when (or if) the program touches the memory. This means a NULL check is necessary but not sufficient — the program might `malloc` successfully but crash on the first write to the memory if the system is out of RAM.

---

## Multi-Threaded Considerations

In a multithreaded program, multiple threads call `malloc` and `free` concurrently. The allocator must use locks to keep its data structures consistent.

glibc's allocator uses **arenas**: separate heap regions, one per thread (up to a limit). Each arena has its own lock; threads using different arenas don't contend. This makes concurrent allocation roughly as fast as single-threaded.

Custom allocators (jemalloc, tcmalloc) use **per-thread caches**: a thread can allocate from its private cache without any lock; only refilling the cache requires synchronization.

This level of detail is beyond the scope of this stage, but know that real `malloc` is highly optimized for concurrency.

---

## Exercises

**Exercise 8.03.1** — Simulate the allocator: implement an array of "blocks," each with `size` and `is_free`. Implement `my_malloc(size)` using first-fit. Test with a sequence of allocations and frees.

**Exercise 8.03.2** — Add splitting to your allocator: when a free block is larger than needed, split off the remainder.

**Exercise 8.03.3** — Why does `malloc` return aligned memory? What goes wrong if alignment is not guaranteed?

**Exercise 8.03.4** — A program calls `malloc(1)` a million times in a loop. How much memory does it use? Refer to the header overhead and alignment padding.

**Exercise 8.03.5** — Read the source of one of the open-source allocators (musl's `malloc`, dlmalloc, jemalloc). Identify the free-list data structure they use.

---

Next: `04-free-lists-and-block-headers.md` — the block header structure and the doubly-linked free list.
