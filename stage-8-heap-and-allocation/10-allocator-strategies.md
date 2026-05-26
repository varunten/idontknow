# 8.10 — Allocator Strategies

## The Problem This File Solves

The basic algorithm in `03-what-malloc-does.md` was: search the free list, find a fit, return it. The choice of *how* to search has consequences for speed and fragmentation. This file surveys the main strategies — first fit, next fit, best fit, segregated free lists — and the real-world allocators that use each.

---

## First Fit

Walk the free list from the start; return the **first** block that fits.

```c
struct block_header *find_fit_first(size_t size) {
    for (struct block_header *p = free_list_head; p; p = p->next) {
        if (p->size >= size + sizeof(struct block_header)) return p;
    }
    return NULL;
}
```

**Pros**: simple, fast (early termination on hit).
**Cons**: tends to fragment the low-address end of the heap (smaller blocks accumulate at the front, leftover from splits).

Used by dlmalloc (Doug Lea's malloc) and many simple allocators.

---

## Next Fit

Like first fit, but continue from where the last search ended instead of always starting from the head.

```c
struct block_header *last_visited = NULL;

struct block_header *find_fit_next(size_t size) {
    struct block_header *start = last_visited ? last_visited : free_list_head;
    for (struct block_header *p = start; ; p = p->next ? p->next : free_list_head) {
        if (p->size >= size + sizeof(struct block_header)) {
            last_visited = p;
            return p;
        }
        if (p == start) break;
    }
    return NULL;
}
```

**Pros**: spreads allocations across the heap, reducing front-loaded fragmentation.
**Cons**: slightly slower (must track state); empirical results vs first fit are mixed.

---

## Best Fit

Search the entire free list; return the **smallest** block that fits.

```c
struct block_header *find_fit_best(size_t size) {
    struct block_header *best = NULL;
    for (struct block_header *p = free_list_head; p; p = p->next) {
        if (p->size >= size + sizeof(struct block_header)) {
            if (!best || p->size < best->size) best = p;
        }
    }
    return best;
}
```

**Pros**: intuitive — uses each block efficiently.
**Cons**: O(N) per allocation (no early termination). Often produces small unusable fragments (because the leftover after splitting is small).

Counter-intuitive result: best fit can fragment worse than first fit, because the small leftovers it creates are often too small to reuse.

---

## Worst Fit

Search the entire free list; return the **largest** block. Leftover is typically large enough to use.

Rarely used. Doesn't typically win over first or best fit; mostly an academic curiosity.

---

## Segregated Free Lists

Maintain **multiple free lists**, one per size class. Sizes are typically powers of 2 (16, 32, 64, ...) or similar.

```
List for 16-byte blocks:  → [free 16] → [free 16] → ...
List for 32-byte blocks:  → [free 32] → ...
List for 64-byte blocks:  → [free 64] → ...
List for 128-byte blocks: → [free 128] → ...
...
```

`malloc(N)`:
1. Round `N` up to a size class.
2. Look in that size class's list. If non-empty, take the head — O(1).
3. If empty, look in a larger class, split it down to the requested size.

`free(p)`:
1. Determine which size class the block belongs to.
2. Insert into that class's free list.

**Pros**:
- O(1) allocation for common sizes (no search needed).
- Same-size allocations cluster, reducing fragmentation.
- Per-class statistics enable smart decisions.

**Cons**:
- More complex data structures.
- Some internal fragmentation (rounding to size class).

Used by jemalloc, tcmalloc, glibc's allocator (with refinements), Linux kernel's slab allocator (for kernel objects).

---

## Buddy System

A specific segregated approach using powers of 2:

```
Total heap: 1024 bytes
Lists for sizes: 16, 32, 64, 128, 256, 512, 1024

Initially: one 1024-byte block on the 1024 list.
malloc(50): need 64. The 1024 list has a block; recursively split: 1024 → 512+512 → 256+256+... → 64+64. Take one 64.
Result: free blocks of 64, 128, 256, 512 (the buddies of the split path).
```

Each block has a **buddy** — the block of the same size that was created by the same split. When both buddies are free, they coalesce back to a larger block.

```c
// For a block of size S at address A, its buddy is at:
buddy = A XOR S
// (assuming the heap starts at an address with the right alignment)
```

Coalescing is O(1) (just check if the buddy is free).

**Pros**:
- Fast coalescing.
- Low external fragmentation (only blocks of equal size become free in adjacent buddies; merging is efficient).

**Cons**:
- Internal fragmentation up to 50% (rounding to next power of 2).

Used in Linux kernel's page allocator, and in some embedded systems.

---

## Slab Allocator

For **fixed-size** objects (e.g., kernel structs):

1. Pre-allocate a **slab**: a region big enough to hold N objects of the fixed size.
2. Maintain a list of free objects within the slab.
3. `alloc()` returns a free object from the slab; `free()` returns it.
4. When the slab is full, allocate another slab.

```c
struct Slab {
    void *objects;            // array of fixed-size objects
    void *free_list;          // intrusive free list within the array
    size_t object_size;
    size_t object_count;
};
```

**Pros**:
- O(1) allocation and free for that size.
- No fragmentation (all objects are the same size).
- Excellent cache behavior (objects are packed tightly).

**Cons**:
- Only works for one fixed size per slab.
- Memory usage rounds up to a full slab even for one object.

Used by the Linux kernel for kernel-internal allocations (e.g., `task_struct`, `inode`). Many C++ memory pools work similarly.

---

## Arena Allocator (Stack-Like Heap)

A region of memory used like a stack: allocations bump a pointer forward; no per-allocation free.

```c
struct Arena {
    char *start;
    char *current;
    char *end;
};

void *arena_alloc(struct Arena *a, size_t n) {
    if (a->current + n > a->end) return NULL;   // out of space
    void *p = a->current;
    a->current += n;
    return p;
}

void arena_reset(struct Arena *a) {
    a->current = a->start;     // free all at once
}
```

**Pros**:
- O(1) allocation (just a pointer bump).
- No per-allocation overhead.
- Free all at once (no individual frees).

**Cons**:
- Cannot free individual allocations.
- Inefficient when objects have varied lifetimes.

Used for parsing (allocate AST nodes; free the whole AST at the end), game per-frame allocations, web request handling.

---

## Thread-Local Caches (TLB)

In multithreaded programs, lock contention on the allocator is a bottleneck. **Thread-local caches** give each thread its own small pool of free blocks:

```
Thread 1: per-thread cache (small, fast, no lock)
Thread 2: per-thread cache
Thread 3: per-thread cache
        ↓ (when cache is empty)
        Central allocator (lock required)
```

A thread's `malloc(small_size)` hits the per-thread cache — no lock, ~10ns. Only when the cache is empty does it fall back to the locked central allocator.

Used by jemalloc and tcmalloc. The Linux glibc allocator has per-arena structures that approximate this.

---

## Real-World Allocators

| Allocator    | Default in              | Notes                              |
|--------------|------------------------|------------------------------------|
| glibc malloc | Linux                  | General-purpose; arenas; performant. |
| jemalloc     | FreeBSD, Mozilla         | Segregated, low fragmentation, excellent multithreading. |
| tcmalloc     | Google                  | Thread caches, fast. |
| mimalloc     | Microsoft               | Fast, low memory, multi-platform.   |
| dlmalloc     | Many embedded systems  | Doug Lea's classic; simple, well-documented. |
| musl malloc  | musl libc              | Simple, less aggressive than glibc. |

For most production code, the default allocator is fine. For high-performance multithreaded servers, swapping in jemalloc or tcmalloc often improves throughput.

---

## When To Build Your Own

For most code, **never**. The default allocator is well-tuned.

Exceptions:

- **Embedded systems** with constrained RAM and predictable allocation patterns.
- **Real-time systems** that need bounded allocation latency.
- **Long-running services** with workloads that defeat the default allocator (rare, must measure).
- **Educational projects** to learn how allocators work.

The "Custom malloc" project in this series falls into the last category. Building one teaches the principles; for production, use a battle-tested allocator.

---

## A Performance Comparison

For typical workloads (lots of small allocations and frees, multithreaded):

| Allocator     | Single-thread allocs/sec | Multi-thread allocs/sec |
|---------------|---------------------------|--------------------------|
| glibc         | ~20 M                      | scales OK with threads   |
| jemalloc      | ~30 M                      | scales much better       |
| tcmalloc      | ~40 M                      | scales well              |
| mimalloc      | ~40 M                      | scales well              |

Order of magnitude estimates only. Real benchmarks depend heavily on workload, system, and version.

---

## End of Stage 8

You now understand the C heap:

- The heap is a region of the address space, managed by the C library's `malloc`/`free`.
- The C library uses `sbrk` (small allocations) and `mmap` (large allocations) to get memory from the OS.
- Each allocation has a hidden header storing size and free-status; freed blocks form a free list.
- `malloc` searches the free list (or extends the heap); `free` returns the block, coalescing with neighbors.
- Splitting and coalescing manage block sizes; fragmentation accumulates in some patterns.
- The C heap cannot compact (because of arbitrary pointers); fragmentation is a fact of life.
- Common bugs: use-after-free, double-free, heap overflow, leak. Catch them with ASan.
- Real allocators use sophisticated strategies (segregated lists, thread caches) for performance.

Stage 9 covers undefined behavior — the language-level concept that lets the compiler reason aggressively about your code, and the situations where it bites.

---

## Exercises

**Exercise 8.10.1** — Implement first-fit, best-fit, and next-fit allocators. Compare their fragmentation on a workload of mixed allocations and frees.

**Exercise 8.10.2** — Implement an arena allocator. Use it for a small parser that allocates many small AST nodes. Compare the simplicity to using individual `malloc`s.

**Exercise 8.10.3** — Use `LD_PRELOAD` to swap in jemalloc for an existing program: `LD_PRELOAD=/usr/lib/libjemalloc.so ./my_program`. Run a benchmark. Compare to default glibc.

**Exercise 8.10.4** — A program allocates and frees the same 16-byte object 10 million times in a loop. How fast does this go with the default `malloc`/`free`? With a custom slab allocator for 16-byte objects? Benchmark.

**Exercise 8.10.5** — Read the source of dlmalloc or jemalloc. Identify the specific data structures and the allocation strategy. Document one design choice you found surprising.

---

This completes Stage 8. Stage 9 (undefined behavior) begins next.
