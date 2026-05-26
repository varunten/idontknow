# Project: Custom malloc

## 06 — Heap Invariants and Testing

A `heap_check` function that walks the arena and verifies all invariants. Run after every operation to catch bugs early.

---

## The Invariants

1. **Coverage**: every byte in the arena is part of exactly one block.
2. **Adjacent free blocks must not exist** (the immediate-coalescing invariant).
3. **Free list contains exactly the free blocks**.
4. **Each block's size is positive and a multiple of 16**.
5. **Each block fits within the arena**.

If any of these is violated, the heap is corrupt.

---

## The Checker

```c
#include <assert.h>
#include <stdio.h>

void heap_check(void) {
    int free_blocks_in_arena = 0;
    int blocks_total = 0;

    // Walk arena: invariant 1, 4, 5
    struct block_header *p = (struct block_header *)arena;
    struct block_header *prev = NULL;
    while ((void *)p < (void *)((char *)arena + ARENA_SIZE)) {
        // Invariant 4: size positive and aligned
        assert(p->size > 0);
        assert(p->size % 16 == 0);

        // Invariant 5: block fits in arena
        struct block_header *end = (struct block_header *)((char *)p + p->size);
        assert((void *)end <= (void *)((char *)arena + ARENA_SIZE));

        // Invariant 2: no adjacent free
        if (prev && prev->is_free && p->is_free) {
            fprintf(stderr, "heap_check: adjacent free blocks not coalesced\n");
            assert(0);
        }

        if (p->is_free) free_blocks_in_arena++;
        blocks_total++;

        prev = p;
        p = end;
    }
    
    // Invariant 1: we walked the whole arena
    assert((void *)p == (void *)((char *)arena + ARENA_SIZE));

    // Invariant 3: free list count matches
    int free_list_count = 0;
    struct block_header *q = free_list_head;
    while (q != NULL) {
        assert(q->is_free);
        free_list_count++;
        q = q->next;
    }
    assert(free_list_count == free_blocks_in_arena);

    printf("heap_check: %d total blocks (%d free)\n", blocks_total, free_blocks_in_arena);
}
```

---

## Using It

After every `my_malloc` / `my_free` / `my_realloc` call during testing:

```c
arena_init();
heap_check();

void *a = my_malloc(100);
heap_check();

void *b = my_malloc(200);
heap_check();

my_free(a);
heap_check();
```

Output (rough):

```
heap_check: 1 total blocks (1 free)
heap_check: 2 total blocks (1 free)
heap_check: 3 total blocks (1 free)
heap_check: 3 total blocks (2 free)
```

Counts match expectations. If any invariant is violated, `assert` triggers, halting the program at the bug.

---

## Catching Bugs

Suppose we forget to coalesce in `my_free`:

```c
my_free(a);
my_free(b);    // adjacent to a, should coalesce
heap_check();
```

The check fires:

```
heap_check: adjacent free blocks not coalesced
Aborted (core dumped)
```

We've caught a bug that would otherwise be invisible until external fragmentation builds up. The assert gives us the exact moment when the invariant breaks.

---

## A Stress Test

```c
#include <stdlib.h>

int main(void) {
    arena_init();
    void *ptrs[100] = {0};

    for (int iter = 0; iter < 10000; iter++) {
        int idx = rand() % 100;
        if (ptrs[idx]) {
            my_free(ptrs[idx]);
            ptrs[idx] = NULL;
        } else {
            int size = (rand() % 256) + 1;
            ptrs[idx] = my_malloc(size);
            // ptrs[idx] may be NULL if arena is full; OK
        }
        heap_check();
    }

    // Cleanup
    for (int i = 0; i < 100; i++) {
        if (ptrs[i]) my_free(ptrs[i]);
    }
    heap_check();

    arena_destroy();
    return 0;
}
```

10,000 iterations of random alloc/free. After each, the checker runs. If any invariant breaks, the assert fires.

If the test runs cleanly to completion, the allocator is in good shape.

---

## Adding More Checks

Other invariants worth checking:

- **Allocated blocks' fields**: `is_free == 0`, but `next` and `prev` are unused (could be poison values).
- **Doubly-linked free list consistency**: for each free block, `p->prev->next == p` and `p->next->prev == p`.
- **Magic numbers**: if you add a `magic = 0xCAFEBABE` field to headers, check it before treating bytes as a header.

Magic numbers detect corruption from buffer overflows. If a user's `*p` overflows past their allocation, it'll corrupt the next block's header — including the magic, which the checker can detect.

```c
struct block_header {
    uint32_t magic;       // 0xCAFEBABE
    size_t   size;
    // ...
};

#define BLOCK_MAGIC 0xCAFEBABE
```

In `my_malloc`, set `h->magic = BLOCK_MAGIC`. In `heap_check`, assert that every block's magic matches.

This adds overhead but catches a class of bugs that's otherwise hard to find.

---

## Exercises

**Exercise** — Implement `heap_check`. Run it after every operation in a small test program.

**Exercise** — Intentionally break the allocator: comment out a `coalesce` call in `my_free`. Run the test. Verify `heap_check` catches the failure.

**Exercise** — Add a magic number to the header. Verify `heap_check` detects corruption when you overflow a buffer past its block.

**Exercise** — Implement the random alloc/free stress test. Run for 100,000 iterations.

**Exercise** — Profile: how much time does `heap_check` add per call? Is it acceptable for development use?

---

Next: `07-fragmentation-demonstration.md` — constructing scenarios that fragment the heap.
