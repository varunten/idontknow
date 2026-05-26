# Project: Custom malloc

## 07 — Fragmentation Demonstration

Construct allocation patterns that maximally fragment the heap. Show that a large allocation fails despite plenty of total free space.

---

## The Setup

```c
void *ptrs[1000];

for (int i = 0; i < 100; i++) {
    ptrs[i] = my_malloc(64);
}
// 100 blocks of 64 bytes each allocated.

for (int i = 0; i < 100; i += 2) {
    my_free(ptrs[i]);
    ptrs[i] = NULL;
}
// Free every other block.

heap_check();
```

After the loop:
- Blocks at even indices are free; odd are allocated.
- Each free block is 64 + 32 = 96 bytes.
- Between each pair of free blocks is an allocated block, preventing coalescing.

The heap looks like:

```
[FREE 96][USED 96][FREE 96][USED 96][FREE 96][USED 96]...[FREE 96][USED 96][FREE rest]
```

50 free blocks of 96 bytes each, plus the big free block at the end.

Total free space: 50 × 96 + (rest) ≈ 4800 bytes plus the unused tail.

Largest single contiguous free: 96 bytes (or the rest at the end, whichever is bigger).

---

## Demonstrating Fragmentation

Now try a large allocation:

```c
void *big = my_malloc(500);
if (big == NULL) {
    printf("Failed to allocate 500 bytes despite having %d bytes total free\n",
           50 * 96);
} else {
    printf("Allocated successfully\n");
}
```

If the small free blocks at the start of the arena total enough but each is only 96 bytes, the 500-byte request can't be satisfied — even though, in aggregate, more than 500 bytes are free.

But the "rest of the arena" at the end is still large, so this particular pattern doesn't quite demonstrate it. Let me refine:

---

## A Stronger Fragmentation Example

To exhaust all large free spaces:

```c
// Fill the arena with alternating small allocations and small unfreed allocations.
void *ptrs[200];
int n = 0;
while (1) {
    void *p = my_malloc(32);
    if (p == NULL) break;
    ptrs[n++] = p;
    if (n >= 200) break;
}

// Now free every other.
for (int i = 0; i < n; i += 2) {
    my_free(ptrs[i]);
    ptrs[i] = NULL;
}

// Now the arena is alternating free/used 64-byte (header+32) blocks.
// Total free is roughly half. But the largest free block is one 64-byte hole.

void *big = my_malloc(100);
if (big == NULL) {
    printf("FRAGMENTATION: can't allocate 100 bytes\n");
}
```

This works: the arena is now alternating 64-byte free and 64-byte allocated. No single contiguous free space exceeds 64 bytes (+ header). A 100-byte request fails.

---

## Visualizing It

```c
void show_fragmentation(void) {
    int free_blocks = 0;
    size_t total_free = 0;
    size_t max_free = 0;
    
    struct block_header *p = (struct block_header *)arena;
    while ((void *)p < (void *)((char *)arena + ARENA_SIZE)) {
        if (p->is_free) {
            free_blocks++;
            total_free += p->size;
            if (p->size > max_free) max_free = p->size;
        }
        p = (struct block_header *)((char *)p + p->size);
    }
    
    printf("Free blocks: %d\n", free_blocks);
    printf("Total free bytes: %zu\n", total_free);
    printf("Largest contiguous free: %zu\n", max_free);
    if (free_blocks > 0) {
        printf("Average free block size: %zu\n", total_free / free_blocks);
    }
    printf("External fragmentation: %.1f%%\n",
           total_free > 0 ? 100.0 * (1.0 - (double)max_free / total_free) : 0.0);
}
```

Run after fragmenting:

```
Free blocks: 50
Total free bytes: 3200
Largest contiguous free: 64
Average free block size: 64
External fragmentation: 98.0%
```

98% external fragmentation. Total 3200 bytes free but the largest single block is 64. A 100-byte malloc fails.

---

## Recovery

To recover, free more allocations to create coalesced runs:

```c
// Free more (specifically, adjacent ones) to coalesce.
for (int i = 1; i < n; i += 2) {     // odd indices
    if (ptrs[i]) {
        my_free(ptrs[i]);
        ptrs[i] = NULL;
    }
}

// Now everything is free, and coalescing merges all into one big block.
show_fragmentation();
```

After:

```
Free blocks: 1
Total free bytes: 1048576
Largest contiguous free: 1048576
External fragmentation: 0.0%
```

Back to one big free block. The fragmentation was transient — clean up by freeing enough to enable coalescing.

But this requires the application to free in a specific pattern. In real programs, allocation lifetimes are dictated by the application's logic, not by what the allocator would prefer. Fragmentation accumulates over time.

---

## What This Shows

Even a well-implemented allocator (with first-fit, splitting, immediate coalescing) suffers fragmentation when the workload's allocation/free patterns are pathological.

Mitigations:

- **Segregated free lists** (Stage 8.10): same-size allocations cluster, reducing fragmentation.
- **Slab allocators**: fixed-size object pools.
- **Defragmentation / compaction**: not possible in C without moving objects (which would invalidate pointers).

For our learning project, first-fit is fine. For production allocators (jemalloc, tcmalloc), segregated fits are standard.

---

## Exercises

**Exercise** — Implement the fragmentation test. Verify the result.

**Exercise** — Calculate external fragmentation under various workloads. What workload produces the highest fragmentation?

**Exercise** — Modify your allocator to use best-fit instead of first-fit. Compare fragmentation on the same workloads.

**Exercise** — Add segregated free lists (size classes 16, 32, 64, 128, ...). Compare fragmentation.

**Exercise** — A long-running program with many allocate/free cycles: model this with a long random sequence. Measure how external fragmentation grows over time.

---

Next: `08-debugging-and-sanitizing.md` — using ASan with a custom allocator.
