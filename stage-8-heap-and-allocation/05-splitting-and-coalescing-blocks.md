# 8.05 — Splitting and Coalescing Blocks

## The Problem This File Solves

If a free block is larger than the request, the allocator should split it into the part it returns and the part it keeps. When a block is freed, if its neighbors are also free, the allocator should merge them. These two operations — **splitting** and **coalescing** — keep the heap from fragmenting beyond use. This file describes both.

---

## Splitting

When `malloc(n)` finds a free block of size `M > n + sizeof(header)`, splitting divides it:

```
Before:
   [FREE: total size M]

After split (asked for n):
   [USED: n + header_size][FREE: M - n - header_size]
```

The first portion is returned to the caller. The remainder is a new (smaller) free block, inserted into the free list.

### When To Split

Splitting only makes sense if the leftover piece is **large enough to be useful**. A free block of 1 byte is useless — no future `malloc` will fit in it, and the header overhead means it's pure waste. Most allocators have a **minimum split size**:

```
if (M >= n + header_size + MIN_BLOCK_SIZE) {
    split;
} else {
    return the whole M-byte block, even though it's larger than needed;
}
```

The `MIN_BLOCK_SIZE` is typically the header size + some small payload (so any future allocation fits).

If the block is not split, the user gets a block slightly larger than requested. The "extra" bytes are inside the allocation but not visible to the user. This is **internal fragmentation** (Stage 8.06).

---

## A Worked Split

```
Heap: [free_a: 100][used_b: 200][free_c: 1024]

malloc(300):
  Find free block >= 300 + header. free_c (1024) fits.
  Split: use 300 + header (say 332 bytes), leave 692 free.
  Result: [free_a: 100][used_b: 200][used_d: 332][free_c: 692]

  (free_c is now smaller, but still in the free list.)
```

The free list update: `free_c`'s `next` and `prev` pointers stay the same; only its `size` field is updated. The "new" free block (the remainder) takes the place of the original free block.

If splitting weren't done, `malloc(300)` would consume the entire 1024-byte block, wasting 724 bytes. Splitting reduces wasted space.

---

## Coalescing

When `free(p)` returns a block to the free list, if either neighbor is also free, the allocator merges them:

```
Before:
   [used_a: 100][used_b: 200][free_c: 500]

free(used_b):
   [used_a: 100][free_b: 200][free_c: 500]   ← b and c are adjacent free

After coalescing:
   [used_a: 100][free_bc: 700]   ← single larger free block

If free(used_a) also happened later:
   [free_a: 100][free_bc: 700]   ← a and bc are adjacent

After coalescing:
   [free_abc: 800]
```

Coalescing creates larger free blocks from smaller adjacent ones. This is essential for **avoiding fragmentation**: without coalescing, after many alternating malloc/free patterns, the heap fills with small isolated free blocks, and large allocations fail even though there is "enough" total free space.

---

## How To Find the Neighbors

For coalescing, the allocator needs to know:

- Is the block **physically before** this one free?
- Is the block **physically after** this one free?

"Physically before/after" means immediately adjacent in memory, not adjacent in the free list.

### Finding the Next Block

Given the current block's header at address `H` with size `S`, the next block in memory starts at `H + S`:

```c
struct block_header *next_block(struct block_header *h) {
    return (struct block_header *)((char *)h + h->size);
}
```

(Assuming the current block ends at `H + S`, which it does by definition of `size`.)

If `next_block(h)` is past the heap's end, there is no next block.

### Finding the Previous Block

This is harder. Given the current block, we want the block immediately before. There's no obvious way to compute it from the current block alone — the current block doesn't know what came before it.

Two solutions:

**Solution 1: Boundary Tags.** Each block stores its size at *both* the beginning (header) and the end (footer / boundary tag):

```
[size_header][...payload...][size_footer]
```

The footer is the last word of the block, just before the next block's header. Given the current block at `H`, the previous block's footer is at `H - sizeof(size_t)`. The footer tells us the previous block's size. The previous block's header is at `H - prev_size`.

```c
struct block_header *prev_block(struct block_header *h) {
    size_t prev_size = *(size_t *)((char *)h - sizeof(size_t));
    return (struct block_header *)((char *)h - prev_size);
}
```

Used by the classic dlmalloc and many derivatives.

**Solution 2: Address-Ordered Free List.** Keep the free list sorted by address. To find the predecessor of a block, you'd traverse the list. Slower (O(N) per coalescing) but no need for footers.

Boundary tags are the standard choice in performance-oriented allocators.

---

## Coalescing Algorithm

```c
void coalesce(struct block_header *h) {
    struct block_header *next = next_block(h);
    if (next && next->is_free) {
        // Merge h with next.
        h->size += next->size;
        remove_from_free_list(next);
        // h's size now covers both blocks; next is gone.
    }

    struct block_header *prev = prev_block(h);
    if (prev && prev->is_free) {
        // Merge prev with h.
        prev->size += h->size;
        remove_from_free_list(h);
        h = prev;
    }
    // h is now the (possibly merged) free block.
}
```

After coalescing, `h` is the head of the (now larger) free block. The list links are updated to reflect the new (smaller) set of free blocks.

If both neighbors are free, three blocks become one. If only one neighbor is free, two become one. If neither, the block is alone in the free list.

---

## Immediate vs Deferred Coalescing

Two strategies:

**Immediate coalescing**: every `free` call coalesces with neighbors before returning. The free list is always in a coalesced state.

**Deferred coalescing**: don't coalesce on free; only coalesce when a `malloc` can't find a fit. The free list may contain adjacent small blocks that should be merged but aren't, until needed.

Immediate coalescing simpler reasoning and bounded fragmentation. Deferred coalescing reduces work for short-lived blocks (free + malloc the same size often hits the same slot).

Modern allocators use a mix: deferred for fast paths, immediate (or periodic) coalescing for cleanup.

The "Custom malloc" project later in this series implements immediate coalescing.

---

## A Worked Example: Splitting Then Coalescing

```
Heap (initial): [free: 1000]

malloc(100):
  Split off 100. Result: [used_a: 100][free: ~900]

malloc(200):
  Split off 200. Result: [used_a: 100][used_b: 200][free: ~700]

malloc(50):
  Split off 50. Result: [used_a: 100][used_b: 200][used_c: 50][free: ~650]

free(b):
  Mark b free. Neighbors: a is used, c is used. No coalescing.
  Result: [used_a: 100][free_b: 200][used_c: 50][free: ~650]

free(c):
  Mark c free. Neighbors: b is free (left), free is free (right).
  Coalesce all three: b + c + tail.
  Result: [used_a: 100][free_bc_tail: 900]

free(a):
  Mark a free. Neighbors: nothing on left (start of heap), the big free block on right.
  Coalesce: a + big free block.
  Result: [free: 1000]
```

Back to the initial state. The allocator has fully cleaned up.

---

## Coalescing Limitations

Coalescing only merges **adjacent** free blocks. Non-adjacent free blocks stay isolated, even if there's a lot of "free" space overall.

```
[FREE: 100][USED: 1][FREE: 100][USED: 1][FREE: 100]
```

Total free: 300 bytes. But the largest contiguous free is only 100. A `malloc(200)` will fail despite the "available" 300. This is **external fragmentation** (Stage 8.06).

Coalescing doesn't fix this. Only **compaction** (moving used blocks to consolidate free space) would, and C doesn't support compaction because pointers into the heap can't be safely updated.

This is the heap's fundamental limitation. Garbage-collected languages can compact because the runtime knows about all pointers. C cannot.

---

## What If a Block Has No "Previous"

The first block in the heap has no previous block. The last block has no next. These edge cases must be handled:

- Coalescing with `next`: check that `next_block(h)` is within the heap's bounds.
- Coalescing with `prev`: check that `h` is not the first block.

Common implementation: place "sentinel" blocks at the start and end of the heap. These sentinels are always marked "used," so coalescing checks naturally fail. No special-case code needed.

---

## Exercises

**Exercise 8.05.1** — Define a heap with a sequence of 5 blocks (some allocated, some free). Sketch the state. Then `free` a middle block. Show the coalescing step and the resulting heap.

**Exercise 8.05.2** — Implement `coalesce(struct block_header *h)` for a simple allocator. Use boundary tags. Test with sequences of allocations and frees.

**Exercise 8.05.3** — Why doesn't splitting always happen? What is the minimum-block-size threshold and why?

**Exercise 8.05.4** — Construct a scenario where the heap has plenty of free space (e.g., 50% free) but a large allocation fails because no single contiguous block is big enough. This is external fragmentation; coalescing cannot fix it.

**Exercise 8.05.5** — Why does C cannot compact the heap to fix external fragmentation? Refer to pointer invariants.

---

Next: `06-fragmentation.md` — internal and external fragmentation, with metrics.
