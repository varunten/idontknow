# Project: Custom malloc

## 05 — Implementing `my_realloc`

Resize an existing allocation. Try in-place; fall back to copy.

---

## The Function

```c
void *my_realloc(void *ptr, size_t new_size) {
    if (ptr == NULL) return my_malloc(new_size);
    if (new_size == 0) { my_free(ptr); return NULL; }

    struct block_header *h = user_to_header(ptr);
    size_t aligned_size = (new_size + 15) & ~15;
    size_t needed_total = aligned_size + sizeof(struct block_header);

    // Case 1: new_size fits in current block
    if (h->size >= needed_total) {
        // Optionally shrink: split off the excess if large enough
        if (h->size >= needed_total + MIN_BLOCK_SIZE) {
            struct block_header *new_block = (struct block_header *)
                ((char *)h + needed_total);
            new_block->size = h->size - needed_total;
            new_block->is_free = 1;
            new_block->next = free_list_head;
            new_block->prev = NULL;
            if (free_list_head) free_list_head->prev = new_block;
            free_list_head = new_block;
            h->size = needed_total;
        }
        return ptr;
    }

    // Case 2: try to extend in place by merging with the next block
    struct block_header *next = (struct block_header *)((char *)h + h->size);
    if ((void *)next < (void *)((char *)arena + ARENA_SIZE) && next->is_free
        && (h->size + next->size) >= needed_total)
    {
        // Remove next from free list
        if (next->prev) next->prev->next = next->next;
        else free_list_head = next->next;
        if (next->next) next->next->prev = next->prev;
        // Merge
        h->size += next->size;
        // Possibly split if oversized
        if (h->size >= needed_total + MIN_BLOCK_SIZE) {
            struct block_header *split = (struct block_header *)
                ((char *)h + needed_total);
            split->size = h->size - needed_total;
            split->is_free = 1;
            split->next = free_list_head;
            split->prev = NULL;
            if (free_list_head) free_list_head->prev = split;
            free_list_head = split;
            h->size = needed_total;
        }
        return ptr;
    }

    // Case 3: allocate, copy, free
    void *new_ptr = my_malloc(new_size);
    if (new_ptr == NULL) return NULL;
    size_t old_user_size = h->size - sizeof(struct block_header);
    memcpy(new_ptr, ptr, (old_user_size < new_size) ? old_user_size : new_size);
    my_free(ptr);
    return new_ptr;
}
```

Three cases:
1. **Fit in current block**: return the same pointer, possibly shrinking.
2. **Extend by merging next block**: same pointer, larger block.
3. **Allocate new, copy, free old**: different pointer.

The third case is the fallback. The first two are optimizations that save copying.

---

## Walked Example

```c
arena_init();
void *a = my_malloc(100);     // block of 144 bytes
void *b = my_malloc(200);     // block of 240 bytes
void *c = my_malloc(50);      // block of 96 bytes

a = my_realloc(a, 200);
```

After `my_malloc`s:

```
Arena: [a (144)][b (240)][c (96)][FREE (rest)]
```

`my_realloc(a, 200)`:

- `needed_total = 208 + 32 = 240`.
- Current `a` block size = 144. Not enough (Case 1 fails).
- Next block is `b`, which is allocated. Can't extend in place (Case 2 fails).
- Fall back to Case 3: `my_malloc(200)`, copy, `my_free(a)`.

The new pointer is at a different location:

```
Arena: [FREE (was a's place, 144)][b (240)][c (96)][NEW a (240)][FREE (rest - 240)]
```

The original `a` location is now free (added to free list).

Variant: free first to potentially get a contiguous block. The C standard's `realloc` doesn't promise either behavior.

---

## Special Cases

```c
my_realloc(NULL, 100);    // equivalent to my_malloc(100)
my_realloc(p, 0);         // equivalent to my_free(p), returns NULL
```

These are part of the contract.

---

## The Caller's Responsibility

The caller must save the returned pointer:

```c
void *tmp = my_realloc(p, new_size);
if (tmp == NULL) {
    // p is still valid; don't lose it
    return -1;
}
p = tmp;
```

If `my_realloc` returns NULL (out of memory), the original allocation is still valid. Overwriting `p` with NULL would leak the old block.

This is the classic `realloc` pitfall (Stage 8.08).

---

## Test

```c
arena_init();

char *p = my_malloc(8);
strcpy(p, "Hello");
char *new_p = my_realloc(p, 100);
printf("%s\n", new_p);   // should print "Hello" (data preserved)
my_free(new_p);
```

If the resize moves the block, the data is copied. The string survives. If the resize doesn't move (Case 1 or 2), `new_p == p` and the string is just at the same location.

---

## A Subtle Bug: Interior Pointers

```c
char *buf = my_malloc(64);
char *mid = buf + 32;
buf = my_realloc(buf, 128);
*mid;   // mid is dangling if my_realloc moved buf
```

After `my_realloc`, if the block moved, `mid` is dangling. Save and recompute:

```c
size_t offset = mid - buf;
buf = my_realloc(buf, 128);
mid = buf + offset;
```

Standard pattern; works with both `realloc` and `my_realloc`.

---

## Exercises

**Exercise** — Implement `my_realloc`. Verify the three cases with specific test scenarios.

**Exercise** — Construct a test where `my_realloc` extends in place (Case 2). Inspect with `walk_arena`.

**Exercise** — Construct a test where `my_realloc` falls back to copy (Case 3). Verify the data is preserved.

**Exercise** — Demonstrate the `p = realloc(p, n)` leak. Force `my_realloc` to fail (no memory). Verify `p` is leaked.

**Exercise** — Modify `my_realloc` to shrink-in-place when the new size is smaller. Verify with a test.

---

Next: `06-heap-invariants-and-testing.md` — the integrity checker.
