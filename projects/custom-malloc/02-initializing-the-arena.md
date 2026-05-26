# Project: Custom malloc

## 02 — Initializing the Arena

Get a 1 MB region from the OS. Initialize it as a single free block.

---

## `mmap` Call

```c
#include <sys/mman.h>
#include <stdio.h>
#include <stdlib.h>

#define ARENA_SIZE (1024 * 1024)   // 1 MB

static void *arena = NULL;
static struct block_header *free_list_head = NULL;

void arena_init(void) {
    arena = mmap(NULL, ARENA_SIZE, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (arena == MAP_FAILED) {
        perror("mmap");
        exit(1);
    }
    
    // Initialize as one big free block
    struct block_header *b = (struct block_header *)arena;
    b->size = ARENA_SIZE;
    b->is_free = 1;
    b->next = NULL;
    b->prev = NULL;
    free_list_head = b;
}
```

We `mmap` 1 MB. The result is page-aligned (4 KB), well over the 16 we need.

We then set up the first block: a single header at the start of the arena, claiming the entire 1 MB as free. The free list has one node.

---

## The State After Init

```
Arena: [Block 0: free, size 1MB]
       ↑
       arena
       free_list_head → Block 0

Block 0:
  size = 1048576
  is_free = 1
  next = NULL
  prev = NULL
```

All 1 MB is one free block. No allocated blocks. The free list has length 1.

---

## A Sentinel Approach (Optional)

An alternative is to place "sentinel" blocks at the beginning and end of the arena that are always marked allocated. This simplifies boundary checks during coalescing — you don't have to check "is this the first/last block."

```c
void arena_init_with_sentinels(void) {
    arena = mmap(NULL, ARENA_SIZE, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (arena == MAP_FAILED) {
        perror("mmap");
        exit(1);
    }

    // Sentinel at the start
    struct block_header *start_sentinel = (struct block_header *)arena;
    start_sentinel->size = sizeof(struct block_header);
    start_sentinel->is_free = 0;

    // Sentinel at the end
    struct block_header *end_sentinel = (struct block_header *)
        ((char *)arena + ARENA_SIZE - sizeof(struct block_header));
    end_sentinel->size = sizeof(struct block_header);
    end_sentinel->is_free = 0;

    // The middle is one big free block
    struct block_header *middle = (struct block_header *)
        ((char *)arena + sizeof(struct block_header));
    middle->size = ARENA_SIZE - 2 * sizeof(struct block_header);
    middle->is_free = 1;
    middle->next = NULL;
    middle->prev = NULL;
    free_list_head = middle;
}
```

The sentinels never become free, so coalescing always has a "previous" and "next" block (or a sentinel as a stop). Simpler code at the cost of 64 wasted bytes.

For this project, we'll use the simpler version without sentinels and handle the boundary cases explicitly.

---

## Cleanup

```c
void arena_destroy(void) {
    if (arena != NULL) {
        munmap(arena, ARENA_SIZE);
        arena = NULL;
        free_list_head = NULL;
    }
}
```

Call at program exit (or rely on the OS to reclaim).

---

## A Test

```c
#include <stdio.h>

int main(void) {
    arena_init();
    printf("Arena starts at %p, size %d\n", arena, ARENA_SIZE);
    inspect_block(free_list_head);
    arena_destroy();
    return 0;
}
```

Expected output:

```
Arena starts at 0x7f8a...000, size 1048576
Block at 0x7f8a...000:
  size:    1048576
  is_free: 1
  next:    (nil)
  prev:    (nil)
```

The arena is allocated; the single free block covers it.

---

## Heap Walk: List All Blocks

A utility to walk the entire arena, listing every block (not just free ones):

```c
void walk_arena(void) {
    struct block_header *current = (struct block_header *)arena;
    int n = 0;
    while ((void *)current < (void *)((char *)arena + ARENA_SIZE)) {
        printf("Block %d at offset %ld: size=%zu, is_free=%d\n",
               n, (char *)current - (char *)arena, current->size, current->is_free);
        current = (struct block_header *)((char *)current + current->size);
        n++;
    }
}
```

We start at the arena's beginning and walk by adding each block's size. The first block is at offset 0; the next at offset = first->size; etc.

After init, `walk_arena` shows:

```
Block 0 at offset 0: size=1048576, is_free=1
```

One block, full arena.

This utility is the foundation for the heap checker we'll build in `06`.

---

## Exercises

**Exercise** — Implement `arena_init` and call it. Use `inspect_block` to verify the initial state.

**Exercise** — Add the sentinel-based variant. Compare the code complexity.

**Exercise** — Implement `walk_arena`. Test on the initial empty arena.

**Exercise** — What is the address of the arena (run twice with ASLR). Does it change between runs?

**Exercise** — Use `cat /proc/self/maps` while the program is running (insert a `getchar()` after `arena_init`) to find the arena's mapping in the process address space.

---

Next: `03-implementing-malloc.md` — the first-fit search and block splitting.
