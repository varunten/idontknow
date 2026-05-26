# Project: Custom malloc

## 01 — The Block Header Struct

Define the block header. Compute its size. Verify alignment.

---

## The Definition

```c
// my_alloc.h
#include <stddef.h>

struct block_header {
    size_t  size;                   // total block size including header
    int     is_free;                 // 1 if free, 0 if allocated
    int     _padding;                // for alignment
    struct block_header *next;       // next free block (only meaningful if free)
    struct block_header *prev;       // previous free block (only meaningful if free)
};
```

Fields:

- `size`: total bytes in this block, including the header. So a 100-byte usable allocation has `size = 100 + sizeof(header)`.
- `is_free`: 1 if free, 0 if allocated.
- `_padding`: an explicit padding field to make the layout obvious. On x86-64, this lands the next pointer at offset 16.
- `next`, `prev`: free-list links. Only valid when `is_free == 1`.

`sizeof(struct block_header) = 32` bytes on x86-64.

---

## The Layout

```
Offset  Size  Field
0       8     size (size_t)
8       4     is_free (int)
12      4     _padding (int)
16      8     next (pointer)
24      8     prev (pointer)
       --------
       32 bytes total
```

The total is 32 bytes — a multiple of 16, so the user pointer (header + 32) is 16-byte aligned. This is the alignment guarantee from `malloc`.

---

## Helper Functions

```c
// Get the user pointer from a header (skip past the header).
static inline void *header_to_user(struct block_header *h) {
    return (void *)((char *)h + sizeof(struct block_header));
}

// Get the header from a user pointer (back up by the header size).
static inline struct block_header *user_to_header(void *p) {
    return (struct block_header *)((char *)p - sizeof(struct block_header));
}

// Get the next block in memory (just past the current block's end).
static inline struct block_header *next_in_memory(struct block_header *h) {
    return (struct block_header *)((char *)h + h->size);
}
```

These are the foundation operations. The user pointer and header are at fixed offsets from each other.

---

## Verifying Alignment

```c
#include <assert.h>

static_assert(sizeof(struct block_header) % 16 == 0,
              "header size must be 16-byte aligned");
```

`static_assert` (C11) checks at compile time. If the header isn't 16-byte aligned, the compile fails.

For runtime checks during testing:

```c
void verify_alignment(struct block_header *h) {
    assert(((uintptr_t)header_to_user(h)) % 16 == 0);
}
```

The user pointer must be 16-byte aligned for the allocator to satisfy `malloc`'s alignment guarantee.

---

## The Minimum Block Size

```c
#define MIN_BLOCK_SIZE (sizeof(struct block_header) + 16)
```

Why 16? Because the smallest useful allocation is at least one 16-byte unit. A block smaller than `sizeof(header) + 16` couldn't satisfy any future `my_malloc` request.

We'll use this when deciding whether to split a block.

---

## A Self-Test

```c
#include <stdio.h>

int main(void) {
    printf("sizeof(struct block_header) = %zu\n", sizeof(struct block_header));
    printf("Alignment: %s\n",
           (sizeof(struct block_header) % 16 == 0) ? "OK" : "FAIL");
    printf("MIN_BLOCK_SIZE = %zu\n", MIN_BLOCK_SIZE);
    return 0;
}
```

Expected output on x86-64:

```
sizeof(struct block_header) = 32
Alignment: OK
MIN_BLOCK_SIZE = 48
```

If your output differs, the struct's layout may have unexpected padding. Use `offsetof` to inspect.

---

## A Diagnostic: Inspect a Block

```c
void inspect_block(struct block_header *h) {
    printf("Block at %p:\n", (void *)h);
    printf("  size:    %zu\n", h->size);
    printf("  is_free: %d\n", h->is_free);
    printf("  next:    %p\n", (void *)h->next);
    printf("  prev:    %p\n", (void *)h->prev);
}
```

Useful during development to verify the allocator's state.

---

## Exercises

**Exercise** — Compile and run the self-test. Confirm `sizeof = 32` on x86-64.

**Exercise** — Add a new field to the header (e.g., a magic number for debugging). What is the new `sizeof`? Does it still satisfy 16-byte alignment?

**Exercise** — Use `offsetof` to print the offset of each field. Verify they match the layout diagram.

**Exercise** — Define the equivalent header struct in a way that uses 16 bytes total (instead of 32). What fields would you sacrifice? What's the tradeoff?

**Exercise** — Write `inspect_block` and call it on a hypothetical block (e.g., allocate a 32-byte buffer and cast). Verify the output.

---

Next: `02-initializing-the-arena.md` — getting memory from the OS and setting up the initial free list.
