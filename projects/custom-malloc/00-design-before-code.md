# Project: Custom malloc

## 00 — Design Before Code

This project builds a working heap allocator: `my_malloc`, `my_free`, `my_realloc`, operating over a fixed 1 MB arena obtained from `mmap`. Uses explicit doubly-linked free list, first-fit, block splitting, and immediate coalescing.

After this project, you will:

- Have implemented an allocator from scratch.
- Understand block headers, free-list management, splitting, and coalescing at the source-code level.
- Be able to debug a heap by walking the block chain.

---

## Requirements

```c
void *my_malloc(size_t size);
void  my_free(void *ptr);
void *my_realloc(void *ptr, size_t new_size);
```

Behavior:

- `my_malloc(n)`: returns a pointer to at least `n` usable bytes, or NULL if no space.
- `my_free(p)`: returns the block back to the allocator. `my_free(NULL)` is a no-op.
- `my_realloc(p, n)`: resizes; same semantics as standard `realloc`.

Constraints:

- Single arena of fixed size (1 MB), obtained via one `mmap` call.
- Pure user-space; no recursion into system `malloc`/`free`.
- Thread-unsafe (single-threaded only).

---

## The Arena

```c
#define ARENA_SIZE (1024 * 1024)  // 1 MB

void *arena;
void *arena_end;

void arena_init(void) {
    arena = mmap(NULL, ARENA_SIZE, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (arena == MAP_FAILED) {
        perror("mmap");
        exit(1);
    }
    arena_end = (char *)arena + ARENA_SIZE;
    // ... initialize as one big free block ...
}
```

One `mmap` call at startup. The arena holds all blocks managed by our allocator. Everything else is bookkeeping inside the arena.

---

## The Block Header

```c
struct block_header {
    size_t  size;          // total block size including header
    int     is_free;       // 1 = free, 0 = allocated
    struct block_header *next;     // next free block (only if free)
    struct block_header *prev;     // previous free block (only if free)
};
```

Every block has a header. The user pointer (returned by `my_malloc`) is just past the header. The next block in memory starts at `(char *)current_block + size`.

`sizeof(struct block_header)` on x86-64: 32 bytes (size_t + int + 2 pointers + padding for 16-byte alignment).

To preserve 16-byte alignment for the user pointer, we pad the header to 32 bytes (which it naturally is on x86-64).

---

## The Free List

A doubly-linked list of free blocks. The allocator maintains a head pointer:

```c
struct block_header *free_list_head;
```

Operations:

- Insert a block: O(1) at the head.
- Remove a block (given a pointer to it): O(1).
- Find a fit: O(N), scanning the list.

---

## Initial State

After `arena_init`:

- One free block covering (nearly) the whole arena.
- The free list contains just that block.

```
Arena: [free block of size ~1MB]
free_list_head → [block 0]
```

---

## After Some Allocations and Frees

Example sequence:

```c
void *a = my_malloc(100);
void *b = my_malloc(200);
void *c = my_malloc(50);
my_free(b);
```

State:

```
Arena: [USED:a (size 132)][FREE:b (size 232)][USED:c (size 82)][FREE: ~1MB - usage]
                                              ↓
                                free_list_head links to b and to the big free
```

Sizes include the 32-byte header. So `my_malloc(100)` produces a block of 100 + 32 = 132 bytes.

---

## The Algorithm: `my_malloc(n)`

1. Round `n` up to a multiple of 16 (alignment).
2. Compute the required block size: `size = n + sizeof(struct block_header)`.
3. Walk the free list looking for the first block with `block->size >= size`.
4. If found:
   a. If `block->size >= size + min_block_size`, split. The remaining piece stays free.
   b. Remove the (now full or split) block from the free list. Mark `is_free = 0`.
   c. Return `(char *)block + sizeof(struct block_header)`.
5. If not found: return NULL (we don't extend the arena).

The "minimum block size" is `sizeof(struct block_header) + 16` — enough for a useful future allocation.

---

## The Algorithm: `my_free(p)`

1. If `p == NULL`, return.
2. Recover the block header: `block = (struct block_header *)((char *)p - sizeof(struct block_header))`.
3. Mark `block->is_free = 1`.
4. Coalesce with the next neighbor (if free).
5. Coalesce with the previous neighbor (if free). For this, we need a way to find the previous block — we'll use boundary tags or maintain an address-ordered free list.
6. Insert (the possibly-merged) block into the free list.

We'll keep the free list address-ordered to make "previous block in memory" findable.

---

## The Algorithm: `my_realloc(p, new_size)`

1. If `p == NULL`: same as `my_malloc(new_size)`.
2. If `new_size == 0`: same as `my_free(p)` (return NULL).
3. Recover the block header.
4. If `new_size` fits in the current block: shrink in place (split off the tail if large enough); return `p`.
5. If the next block is free and `current size + next size >= required size`: merge with next, possibly split; return `p`.
6. Otherwise: `my_malloc(new_size)`, copy data, `my_free(p)`, return the new pointer.

---

## Invariants

The allocator's invariants (checked by `heap_check`):

1. Every byte in the arena is covered by exactly one block.
2. No two adjacent free blocks exist (always coalesced).
3. The free list contains exactly the free blocks.
4. The arena's first block starts at the arena's base.
5. The arena's last block's end is `arena_end`.
6. Each block's `size` is positive and a multiple of the alignment.

These invariants make debugging tractable.

---

## File Breakdown

- `01`: defining the block header struct.
- `02`: initializing the arena and the free list.
- `03`: implementing `my_malloc` with first-fit search and splitting.
- `04`: implementing `my_free` with coalescing.
- `05`: implementing `my_realloc`.
- `06`: heap invariants and the checker.
- `07`: fragmentation demonstrations.
- `08`: debugging and ASan integration.

Each file builds incrementally on the previous.

---

## Exercises

**Exercise** — Predict the size of `sizeof(struct block_header)` on your system. Compute by hand the sum of fields, then check.

**Exercise** — A 1 MB arena. How many 100-byte allocations can we fit (accounting for 32-byte headers)? Roughly: ~7500 allocations.

**Exercise** — Why does the allocator use a doubly-linked free list? What would change with a singly-linked?

**Exercise** — Why is the minimum block size enforced at `sizeof(header) + 16`? What happens if we allowed smaller?

---

Next: `01-the-block-header-struct.md` — implementing the header in detail.
