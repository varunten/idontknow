# Project: Custom malloc

## 04 — Implementing `my_free`

Recover the header. Mark free. Coalesce with neighbors. Insert into the free list.

---

## Finding the Previous Block in Memory

Coalescing needs to find the previous block. Without boundary tags, we can only walk forward. We'll keep the free list sorted by address; given a block's address, we can scan the free list for the immediate predecessor.

Alternative: keep an `prev_in_memory` field in every header (not just free ones). Doubles header space but eliminates the search.

For simplicity, we'll walk the free list to find the predecessor when freeing.

Actually, an even simpler approach: walk the *entire arena* to find the block immediately before `h`. This is O(N) but simple:

```c
struct block_header *prev_in_arena(struct block_header *h) {
    struct block_header *p = (struct block_header *)arena;
    while ((char *)p + p->size < (char *)h) {
        p = (struct block_header *)((char *)p + p->size);
    }
    // p is at offset less than h; if next is h, then p is the predecessor
    if ((char *)p + p->size == (char *)h) return p;
    return NULL;
}
```

If `h` is the first block in the arena, return NULL.

This is O(N) per `my_free`, which is acceptable for our learning project. For production allocators, boundary tags eliminate this scan.

---

## The Free Function

```c
void my_free(void *ptr) {
    if (ptr == NULL) return;

    struct block_header *h = user_to_header(ptr);
    h->is_free = 1;

    // Coalesce with next neighbor
    struct block_header *next = (struct block_header *)((char *)h + h->size);
    if ((void *)next < (void *)((char *)arena + ARENA_SIZE) && next->is_free) {
        // Remove next from free list
        if (next->prev) next->prev->next = next->next;
        else free_list_head = next->next;
        if (next->next) next->next->prev = next->prev;
        // Merge: h now covers both
        h->size += next->size;
    }

    // Coalesce with previous neighbor
    struct block_header *prev = prev_in_arena(h);
    if (prev != NULL && prev->is_free) {
        // Remove prev from free list
        if (prev->prev) prev->prev->next = prev->next;
        else free_list_head = prev->next;
        if (prev->next) prev->next->prev = prev->prev;
        // Merge: prev now covers both
        prev->size += h->size;
        h = prev;
    }

    // Insert h at the head of the free list
    h->next = free_list_head;
    h->prev = NULL;
    if (free_list_head) free_list_head->prev = h;
    free_list_head = h;
}
```

Three phases:

1. **Mark free**: set the flag.
2. **Coalesce with next**: if the next block in memory is free, merge.
3. **Coalesce with previous**: if the previous block in memory is free, merge into prev.
4. **Insert into free list**: the (possibly merged) block goes to the head.

The "remove from free list" steps when coalescing are tricky — we have to update the link pointers correctly.

---

## A Worked Example

State before free:

```
Arena: [USED:a (144)][USED:b (240)][USED:c (96)][FREE: rest]
free_list: [rest]
```

Call `my_free(b)`:

```
Step 1: Mark b as free.
Arena: [USED:a (144)][FREE:b (240)][USED:c (96)][FREE: rest]

Step 2: Coalesce with next (c).
  c is allocated. Don't coalesce.

Step 3: Coalesce with previous (a).
  a is allocated. Don't coalesce.

Step 4: Insert b into free list.
  free_list_head was [rest]. Now free_list_head → b → rest.
Arena: [USED:a][FREE:b][USED:c][FREE:rest]
free_list: [b, rest]
```

Now `my_free(a)`:

```
Step 1: Mark a free.
Arena: [FREE:a][FREE:b][USED:c][FREE:rest]

Step 2: Coalesce with next (b).
  b is free. Merge: a.size += b.size. Remove b from free list.
Arena: [FREE:a+b (384)][USED:c][FREE:rest]

Step 3: Coalesce with previous.
  a was the first block; no previous. Skip.

Step 4: Insert a into free list.
  free_list_head → a → rest.
free_list: [a+b, rest]
```

`my_free(c)`:

```
Step 1: Mark c free.
Arena: [FREE:a+b][FREE:c][FREE:rest]

Step 2: Coalesce with next (rest). Merge: c.size += rest.size.
Arena: [FREE:a+b][FREE:c+rest]

Step 3: Coalesce with previous (a+b). Merge: a+b.size += c+rest.size.
Arena: [FREE:everything]

Step 4: Insert into free list.
free_list: [everything]
```

Back to the initial state. Good.

---

## Test

```c
arena_init();
void *a = my_malloc(100);
void *b = my_malloc(200);
void *c = my_malloc(50);
my_free(b);
walk_arena();
my_free(a);
walk_arena();
my_free(c);
walk_arena();
```

After `my_free(b)`: 3 blocks (a, b-free, c, rest). After `my_free(a)`: a+b merged into one free block, then c, then rest. After `my_free(c)`: everything merged.

---

## Edge Cases

- **`my_free(NULL)`**: no-op. Required by C standard semantics.
- **First block in arena**: no previous neighbor; coalescing skips.
- **Last block before sentinel-area or end**: similar; check that `next` is within arena.

---

## Bug Watch

The order of operations matters:

- **Coalesce with next first, then with previous.** If you do previous first, `h` may have moved (because we set `h = prev`); the "next" check would then be from the wrong starting point.
- **Always update both ends of any link removal.** Forgetting one creates a corrupt list.

These are easy to get wrong on the first attempt. The heap checker (`06`) helps catch errors.

---

## Exercises

**Exercise** — Implement `my_free`. Test the worked example above. Verify with `walk_arena`.

**Exercise** — Construct a scenario where freeing in the middle of three allocated blocks doesn't coalesce (neighbors are not free). Verify the free list has 2 entries afterward.

**Exercise** — Construct a sequence where multiple frees fully coalesce back to the initial state.

**Exercise** — Trigger `my_free(NULL)` and verify no crash.

**Exercise** — Replace the O(N) `prev_in_arena` with boundary tags. Compare the code's complexity.

---

Next: `05-implementing-realloc.md` — resizing with optional in-place expansion.
