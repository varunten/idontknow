# 8.04 — Free Lists and Block Headers

## The Problem This File Solves

The allocator tracks each block — its size, whether it's free or allocated, and (for free blocks) the previous and next free blocks. It does this with a **header** stored immediately before each block's usable bytes. This file describes the header structure, the free-list link discipline, and the canonical layout.

---

## The Block Header

Every block in the heap (whether free or allocated) has a **header** preceding its usable bytes:

```
   [header (16 bytes)][usable bytes (N)]
   ↑                  ↑
   start of block     pointer returned by malloc
```

The header contains:

```c
struct block_header {
    size_t  size;          // total size including the header
    int     is_free;       // 1 = free, 0 = allocated
    struct block_header *next;     // next free block (only if free)
    struct block_header *prev;     // previous free block (only if free)
};
```

For allocated blocks, only `size` and `is_free` are meaningful; `next` and `prev` are unused.

The header is **invisible to the user**. `malloc` returns a pointer to the bytes *after* the header. `free` recovers the header from the returned pointer by subtracting the header size.

```c
struct block_header *get_header(void *ptr) {
    return (struct block_header *)((char *)ptr - sizeof(struct block_header));
}
```

The header's location is exactly `ptr - sizeof(struct block_header)`.

---

## Diagram of an Allocated Block

```
Block starts at 0x1000.
sizeof(struct block_header) = 32 bytes.
The user requested 128 bytes.

Address  Bytes
0x1000   size = 160                  (32 + 128, the total block size)
0x1008   is_free = 0
0x100C   (padding to align fields)
0x1010   next pointer (unused for allocated)
0x1018   prev pointer (unused for allocated)
0x1020   ← This address is returned by malloc!
         user bytes (128)
0x10A0   ← Next block starts here
```

The user gets `0x1020`. From their perspective, they have 128 bytes starting at this address. They don't know about the header. The allocator knows: the header is at `0x1020 - 32 = 0x1000`.

The header sizes I'm using are illustrative. Real allocators have headers of 16 bytes (16-byte aligned) or even less (some allocators store size cleverly to use only 8 bytes).

---

## Diagram of a Free Block

```
Same block, but freed.

Address  Bytes
0x1000   size = 160
0x1008   is_free = 1
0x1010   next = address of the next free block (e.g., 0x2000)
0x1018   prev = address of the previous free block (e.g., 0x800)
0x1020   ← (still "user bytes" but unused; allocator may write into this area)
...
0x10A0   ← next block in memory
```

The `next` and `prev` fields now link this block into the doubly-linked free list. The user bytes are unused but not zeroed — they may still contain whatever the previous user wrote.

This is why `malloc` doesn't zero memory: the previously-stored data is still there, and zeroing on every allocation would be slow. Use `calloc` if you need zeros.

---

## The Doubly-Linked Free List

The free list is a doubly-linked list of free blocks, with the link pointers stored inside each free block's user area:

```
free_list_head → [free 128] ↔ [free 64] ↔ [free 256] ↔ NULL
                  ↑                 ↑                 ↑
                  block at 0x1000   block at 0x3000   block at 0x5000
```

The list head (a global variable in the allocator) points to the first free block. Each block's `next` points to the next free block in the list (or NULL); each block's `prev` points to the previous (or NULL).

A doubly-linked list lets us:

- **Insert** a block in O(1) at the head, given the head pointer.
- **Remove** a block in O(1), given a pointer to the block (we have access to both `prev` and `next` via the block's own fields).

Singly-linked lists require traversing from the head to find a block's predecessor. For allocation operations (where we have a pointer to a specific block), doubly-linked is preferable.

---

## Operations on the Free List

### Insertion (on `free`)

```c
void insert_free(struct block_header *block) {
    block->next = free_list_head;
    block->prev = NULL;
    if (free_list_head) free_list_head->prev = block;
    free_list_head = block;
    block->is_free = 1;
}
```

Insert at the head. O(1). The order doesn't matter for correctness (the allocator can search the whole list regardless of order); some allocators sort by address for coalescing convenience.

### Removal (on `malloc`)

```c
void remove_free(struct block_header *block) {
    if (block->prev) block->prev->next = block->next;
    else free_list_head = block->next;
    if (block->next) block->next->prev = block->prev;
    block->is_free = 0;
}
```

Update the neighbors' pointers; update head if removing the head. O(1).

### Search (during `malloc`)

```c
struct block_header *find_fit(size_t size) {
    for (struct block_header *p = free_list_head; p != NULL; p = p->next) {
        if (p->size >= size + sizeof(struct block_header)) {
            return p;
        }
    }
    return NULL;
}
```

Linear scan. O(N) where N is the number of free blocks. Real allocators use more efficient data structures (size-class bins, balanced trees) for large heaps, but a simple linear scan is fine for didactic purposes.

---

## Recovering the Header from a User Pointer

This is the key trick that makes the header invisible:

```c
void free(void *p) {
    if (p == NULL) return;
    struct block_header *header = (struct block_header *)((char *)p - sizeof(struct block_header));
    // ... mark header as free, insert into free list, coalesce ...
}
```

Subtract `sizeof(struct block_header)` from the user pointer. That's the start of the block.

For this to work, the user must pass back exactly the pointer that `malloc` returned. Passing a pointer to the middle of an allocation, or a pointer to memory not from `malloc`, would land us at the wrong location and corrupt the heap.

> **[UNDEFINED BEHAVIOR]**
>
> Calling `free` with a pointer that was not returned by `malloc`/`calloc`/`realloc`, or with a pointer that was already freed, is undefined behavior. The allocator likely reads garbage as the "header," corrupting its internal state.

This is the foundation of **double-free** bugs and **invalid-free** bugs.

---

## Boundary Tags (Sentinel-Free Coalescing)

A common refinement: also store the size at the **end** of each block. This is called a **boundary tag**:

```
   [size_t (header)][user bytes][size_t (boundary tag)]
   ↑                            ↑
   start of block               just before next block's header
```

The trailing size lets the allocator look "backward" from a block's header to find the previous block's header. Given a block at address `B`:
- Previous block's boundary tag is at `B - sizeof(size_t)`.
- Previous block's header is at `B - tag_value` (where tag_value is the previous block's total size).

This is essential for **coalescing with the previous block**: when freeing a block, we want to check if the immediately-preceding block is free and merge. Without a boundary tag, we'd have no way to find the previous block — we'd need to traverse from the heap's start, which is O(N).

We'll see boundary tags in action in `05-splitting-and-coalescing-blocks.md`.

---

## Alignment

The user pointer (returned by `malloc`) must be aligned to a strict boundary, typically 16 bytes on x86-64 — enough for any standard type, including SIMD vectors.

If the header size is 16 bytes (multiple of 16), and the block's start is aligned to 16, then the user pointer (`start + 16`) is also aligned to 16. The discipline propagates.

If the header is, say, 24 bytes, the user pointer would be at offset 24 from the block start. For 16-byte alignment, you'd need to pad the header to 32 bytes (the next multiple of 16). Allocators carefully design headers to be sizes that maintain alignment.

---

## Size Granularity

Most allocators round allocations to a minimum size and a multiple-of-N boundary. A `malloc(1)` typically gives you a block of at least 16 or 32 bytes — the minimum useful block size, including alignment padding.

This means:

- `malloc(1)` and `malloc(16)` may both return blocks of the same physical size.
- The "padding" between the requested size and the actual block size is "internal fragmentation" (Stage 8.06).

Allocators trade off granularity vs space efficiency:

- Finer granularity (e.g., 1-byte alignment): minimum waste, but more bookkeeping.
- Coarser granularity (e.g., 16-byte alignment): some waste per allocation, but simpler and faster bookkeeping.

x86-64 allocators typically use 16-byte granularity, accepting some waste for the alignment guarantee.

---

## A Simplified Picture

For the projects later in this series, a workable header design:

```c
struct block_header {
    size_t size;                       // includes header
    int    is_free;
    struct block_header *next;
    struct block_header *prev;
    // (optional) char padding for alignment
};
```

Total: 32 bytes (well-aligned, 16-byte multiple). Each allocation has 32 bytes of overhead.

For an allocation of 16 bytes: total block = 48 bytes (32 header + 16 user). Half the block is overhead. Small allocations are expensive.

For an allocation of 1024 bytes: total block = 1056 bytes. ~3% overhead. Larger allocations are efficient.

This is why **batching** is a common optimization: instead of `malloc(16)` 1000 times, allocate a single 16-KB block and parcel it out yourself (an "object pool").

---

## Exercises

**Exercise 8.04.1** — Define a `block_header` struct (as above). Compute `sizeof`. Will the user pointer (which starts at `header + sizeof(header)`) be 16-byte aligned? If not, what padding would you add?

**Exercise 8.04.2** — Write `void *user_to_header(void *p)` that returns the address of the block header for a given user pointer. Test it.

**Exercise 8.04.3** — Why doesn't the allocator zero memory on `free`? Speculate on the performance and correctness implications.

**Exercise 8.04.4** — Sketch a memory diagram showing 3 allocated blocks in sequence: [head1][user1][head2][user2][head3][user3]. Then sketch what changes when the middle block is freed.

**Exercise 8.04.5** — Implement `find_fit` (linear scan) for a simple allocator. Test with a free list of mixed-size blocks.

---

Next: `05-splitting-and-coalescing-blocks.md` — the two operations that keep the heap from fragmenting.
