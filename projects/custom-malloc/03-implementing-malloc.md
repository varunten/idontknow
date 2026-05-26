# Project: Custom malloc

## 03 — Implementing `my_malloc`

First-fit search of the free list. Split if the found block is large enough. Return the user pointer.

---

## The Function

```c
void *my_malloc(size_t size) {
    if (size == 0) return NULL;

    // Round to multiple of 16 for alignment
    size_t aligned_size = (size + 15) & ~15;
    size_t total_size = aligned_size + sizeof(struct block_header);

    // First-fit search
    struct block_header *p = free_list_head;
    while (p != NULL) {
        if (p->size >= total_size) {
            // Found a fit
            
            // Split if the remainder is large enough
            if (p->size >= total_size + MIN_BLOCK_SIZE) {
                struct block_header *new_block = (struct block_header *)
                    ((char *)p + total_size);
                new_block->size = p->size - total_size;
                new_block->is_free = 1;
                
                // Insert new_block into free list (after p)
                new_block->next = p->next;
                new_block->prev = p->prev;
                if (p->next) p->next->prev = new_block;
                if (p->prev) p->prev->next = new_block;
                else free_list_head = new_block;
                
                p->size = total_size;
            } else {
                // Don't split; remove p from free list entirely
                if (p->next) p->next->prev = p->prev;
                if (p->prev) p->prev->next = p->next;
                else free_list_head = p->next;
            }

            p->is_free = 0;
            return header_to_user(p);
        }
        p = p->next;
    }

    return NULL;     // out of arena space
}
```

This is more complex than the previous files but covers the key cases.

---

## Walking Through It

### Step 1: Compute Aligned Size

```c
size_t aligned_size = (size + 15) & ~15;
```

This rounds `size` up to the next multiple of 16. For `size = 1`: result = 16. For `size = 16`: 16. For `size = 17`: 32.

Why: every user allocation must be a multiple of the alignment, so future allocations stay aligned.

### Step 2: Compute Total Block Size

```c
size_t total_size = aligned_size + sizeof(struct block_header);
```

The block contains the header (32 bytes) plus the user-visible bytes.

### Step 3: First-Fit Search

```c
struct block_header *p = free_list_head;
while (p != NULL && p->size < total_size) {
    p = p->next;
}
```

(Simpler form of the loop.) Walk the free list until a block fits.

### Step 4: Split or Use Whole

If the block is *much* larger than needed, split. Otherwise, use the whole block.

The condition: split only if the remainder is at least `MIN_BLOCK_SIZE` (= 48 bytes). Otherwise, the small leftover would be unusable, so use the whole block (slight internal fragmentation, but cleaner free list).

### Step 5: Splitting

```c
struct block_header *new_block = (struct block_header *)((char *)p + total_size);
new_block->size = p->size - total_size;
new_block->is_free = 1;
```

The new block starts right after the part we're returning. Its size is the leftover.

Then we insert `new_block` into the free list in `p`'s position:

```c
new_block->next = p->next;
new_block->prev = p->prev;
if (p->next) p->next->prev = new_block;
if (p->prev) p->prev->next = new_block;
else free_list_head = new_block;
```

`new_block` takes over `p`'s links. Now `p` is "out of the free list" (or about to be removed properly), and `new_block` is in.

Then update `p->size`:

```c
p->size = total_size;
```

`p` is now exactly the size we're returning.

### Step 6: Not Splitting

If we don't split, just remove `p` from the free list:

```c
if (p->next) p->next->prev = p->prev;
if (p->prev) p->prev->next = p->next;
else free_list_head = p->next;
```

### Step 7: Mark Allocated and Return

```c
p->is_free = 0;
return header_to_user(p);
```

`header_to_user(p) = (char *)p + sizeof(struct block_header)`. That's the user pointer.

---

## A Worked Example

```c
arena_init();   // free list: [Block(size=1MB)]
void *a = my_malloc(100);
// aligned_size = 112 (since 100 rounded to 16)
// total_size = 112 + 32 = 144
// Block(size=1MB) >= 144? Yes.
// 1MB >= 144 + 48? Yes. Split.
// Old block becomes Block(size=144, used).
// New free block: Block(size=1MB - 144).
// free_list_head = new free block.
// Return user pointer.

void *b = my_malloc(200);
// aligned = 208, total = 240
// Free block has 1MB - 144 = lots of space.
// Split similarly.
```

After this:

```
Arena: [USED:a (144)][FREE:b's_was_here (1MB-144-240)][USED:b (240)]
```

Wait — that's not right. Let me re-think.

Actually, the split places the *new free block* after the allocated block. So after `my_malloc(100)`:

```
Arena: [USED:a (144 bytes)][FREE: rest of arena (1MB - 144)]
```

The free block is at offset 144 from arena start.

After `my_malloc(200)`:

```
Arena: [USED:a (144)][USED:b (240)][FREE: 1MB - 144 - 240]
```

Each new allocation cuts off the start of the free block.

---

## Test

```c
arena_init();
void *a = my_malloc(100);
void *b = my_malloc(200);
walk_arena();
```

Output:

```
Block 0 at offset 0: size=144, is_free=0
Block 1 at offset 144: size=240, is_free=0
Block 2 at offset 384: size=1048192, is_free=1
```

Three blocks: two allocated, one free.

---

## Edge Cases

- `my_malloc(0)` returns NULL.
- `my_malloc(size_too_big)` (e.g., 2 MB on a 1 MB arena): no fit found, returns NULL.
- After many allocations consuming the arena: subsequent calls return NULL until something is freed.

---

## Exercises

**Exercise** — Implement `my_malloc` and verify with a sequence of calls. Use `walk_arena` to inspect state.

**Exercise** — What happens to the free list if you `my_malloc` an amount that doesn't fit? Verify the free list isn't corrupted.

**Exercise** — Call `my_malloc(100)` many times until the arena fills up. Count how many succeed. Compute the theoretical maximum (1MB / 144 = ~7280). Compare.

**Exercise** — Implement `my_malloc(0)` to return NULL. Test that this doesn't cause downstream bugs.

**Exercise** — Modify `my_malloc` to print a message when it splits vs when it doesn't. Trace a sequence of allocations.

---

Next: `04-implementing-free.md` — `my_free` with coalescing.
