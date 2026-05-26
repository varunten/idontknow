# 8.07 — What `free` Does

## The Problem This File Solves

`free(p)` returns a block to the allocator. This file walks through exactly what happens: header recovery, marking free, free-list insertion, coalescing. It also covers the related bugs (double-free, invalid free) and why they are catastrophic.

---

## The Algorithm

```
free(p):
    if p == NULL: return  (no-op)
    1. Recover the block header by subtracting header size from p.
    2. Sanity-check: the block must currently be allocated.
    3. Mark the block as free.
    4. Coalesce with the previous neighbor if it's free.
    5. Coalesce with the next neighbor if it's free.
    6. Insert the (possibly merged) block into the free list.
```

That's the textbook flow. Real allocators add concurrency synchronization, deferred coalescing, debug checks, and so on, but the structure is the same.

---

## Step-by-Step

### 1. NULL Check

`free(NULL)` is defined by the C standard as a no-op:

```c
void free(void *p) {
    if (p == NULL) return;
    // ...
}
```

This lets you safely call `free` without checking first:

```c
char *buf = NULL;
// ... maybe buf gets allocated, maybe not
free(buf);   // safe either way
```

### 2. Recover the Header

The block header is just before the user pointer:

```c
struct block_header *h = (struct block_header *)((char *)p - sizeof(struct block_header));
```

This subtraction is the foundation of how the allocator tracks allocations without storing metadata in the user-visible bytes.

### 3. Sanity Checks (Optional)

A robust allocator checks for:

- Is `p` aligned correctly? If not, the user didn't pass a real malloc return.
- Is `h->is_free` already 1? If so, this is a double-free.
- Does `h->size` look reasonable (in range, sane)?

If any check fails, the allocator reports an error or aborts. glibc's allocator does some of these checks; sanitizers (Stage 4.11) do more aggressive ones.

### 4. Mark Free, Coalesce, Insert

```c
h->is_free = 1;
// Coalesce with next neighbor:
struct block_header *next = next_block(h);
if (next && next->is_free) {
    h->size += next->size;
    remove_from_free_list(next);
}
// Coalesce with previous neighbor:
struct block_header *prev = prev_block(h);
if (prev && prev->is_free) {
    prev->size += h->size;
    h = prev;
} else {
    insert_into_free_list(h);
}
```

If we coalesced with the previous block, `h` is now the merged block (already in the free list, since `prev` was). Otherwise, `h` is a new free block needing insertion.

After this, the heap is in a consistent state: every byte is accounted for as either used or free; every free block is in the free list; no two adjacent free blocks exist.

---

## What `free` Does Not Do

### Does Not Zero the Memory

After `free(p)`, the bytes at `p` are unchanged. They still hold whatever was last written.

This is for performance: zeroing on every `free` would be slow. If you need zeroed memory later, use `calloc` (or `memset` before use).

Consequence: a use-after-free might "appear to work" because the data is still there. The bug only manifests when the allocator reuses the block.

### Does Not Return Memory to the OS

`free` puts the block in the allocator's free list. The OS still thinks the heap region is in use; the memory is just available for reuse by future `malloc`s.

For small allocations, the allocator never returns memory to the OS. The heap can only grow (within reason). This is fine for most programs but means a long-running process can have high RSS even if it has freed most of its allocations.

For large `mmap`-based allocations, `free` calls `munmap`, genuinely releasing memory to the OS. This is why glibc's allocator uses `mmap` above a threshold — to give back large freed blocks.

### Does Not Invalidate Aliases

If you have two pointers to the same allocation:

```c
int *p = malloc(100);
int *q = p;
free(p);
// q still holds the same address, but the allocation is gone
*q = 42;   // use-after-free via q
```

`free` updates one pointer (p)? No — `free` updates **no pointers**. It marks the block free. `p` still holds the same numeric value after `free(p)`. `q` does too. Both are now dangling.

Programmers must track aliases manually. Discipline: don't keep multiple pointers to the same allocation if you might free one. Or use a higher-level abstraction (smart pointers in C++, ownership in Rust).

---

## Double-Free

```c
int *p = malloc(100);
free(p);
free(p);    // double-free
```

The first `free` marks the block free, coalesces, inserts. The second `free` recovers the header (which is now in a free state, possibly merged with neighbors), and tries to do the same operations. This corrupts the free list.

Symptoms:
- Heap corruption: the allocator's bookkeeping is now inconsistent.
- Subsequent `malloc` or `free` calls may crash with seemingly unrelated errors.
- Some allocators detect double-free and abort with a clear message ("free(): double free detected").

Detection: AddressSanitizer (`-fsanitize=address`) catches double-free immediately with a clean stack trace.

> **[UNDEFINED BEHAVIOR]**
>
> Double-free is undefined behavior. The allocator's state becomes inconsistent; subsequent operations may crash, corrupt, or "work" deceptively. Don't do it.

Workaround: set the pointer to NULL after `free`:

```c
free(p);
p = NULL;     // subsequent free(p) becomes a no-op
```

This converts a double-free into a free-NULL (which is safe). But this only works if you control the pointer; aliases still cause trouble.

---

## Invalid Free

```c
int x;
free(&x);              // freeing a stack address

int *p = malloc(100);
free(p + 10);          // freeing the middle of an allocation

free((void *)0x12345); // freeing a made-up address
```

All three are undefined behavior. The allocator tries to recover a "header" at the wrong location, reads garbage, corrupts itself.

Symptoms similar to double-free: heap corruption, delayed crashes, surreal error messages.

Detection: ASan catches these (it tracks every allocation's origin and detects invalid frees).

---

## Free of a Pointer Inside an Allocation

This is a common variant:

```c
char *buf = malloc(100);
char *middle = buf + 50;
free(middle);    // wrong: middle is not what malloc returned
```

`free` expects the pointer that `malloc` returned. Passing a pointer to the middle of the allocation makes the allocator read the wrong header bytes (the byte at `buf + 50 - header_size = buf + 18`, say, which is user data, not a header).

The fix: only free the pointer that `malloc` returned. If you need to track "the start of the allocation," store it explicitly:

```c
char *buf = malloc(100);
char *p = buf + 50;   // some interior offset
// ... use p ...
free(buf);   // free the original
```

---

## Free in a Multi-Threaded Program

Two threads calling `free` concurrently on different allocations: fine, as long as the allocator is thread-safe (glibc, jemalloc, etc., are).

Two threads calling `free` on the **same** allocation simultaneously: data race, undefined behavior. Don't do this. The discipline is: each allocation is owned by one thread at a time; ownership transfer must be synchronized.

For shared mutable data with multiple owners, use reference counting or garbage-collected data structures.

---

## A Worked Example: The Heap State Through Operations

```c
char *a = malloc(100);
char *b = malloc(200);
char *c = malloc(50);

free(b);
free(a);
free(c);
```

Heap evolution:

```
After malloc(100), malloc(200), malloc(50):
   [USED:100][USED:200][USED:50][FREE:...]

After free(b):
   [USED:100][FREE:200][USED:50][FREE:...]
              ↑ in free list

After free(a):
   [FREE:100][FREE:200][USED:50][FREE:...]
   Coalesce: a's neighbor (right) is free.
   [FREE:300][USED:50][FREE:...]
              ↑ ab merged

After free(c):
   [FREE:300][FREE:50][FREE:...]
              ↑ c freed
   Coalesce: c's right neighbor is free; merge them.
   [FREE:300][FREE:50+rest]
              Coalesce: c+rest merged. c's left neighbor is also free.
   [FREE:300+50+rest]
   [FREE: original heap size]
```

At the end, the heap is back to one big free block. All allocations were transient.

---

## A Pattern: Cleanup Functions

A common pattern: each allocator-owning struct has a `destroy` function:

```c
struct Cache {
    int *keys;
    int *values;
    size_t size;
};

struct Cache *cache_new(size_t size) {
    struct Cache *c = malloc(sizeof(struct Cache));
    if (!c) return NULL;
    c->keys = malloc(size * sizeof(int));
    c->values = malloc(size * sizeof(int));
    c->size = size;
    if (!c->keys || !c->values) {
        // cleanup partial allocation
        free(c->keys);
        free(c->values);
        free(c);
        return NULL;
    }
    return c;
}

void cache_destroy(struct Cache *c) {
    if (!c) return;
    free(c->keys);
    free(c->values);
    free(c);
}
```

The destroy function takes care of all internal allocations and the struct itself. The user calls `cache_destroy(c)` instead of manually freeing each field.

This is the closest C gets to RAII (Resource Acquisition Is Initialization) — the C++ idiom of automatic resource cleanup. C++ destructors run automatically; C requires explicit calls. But the pattern of "match each create with a destroy" is universal.

---

## Exercises

**Exercise 8.07.1** — Implement a `my_free` function that takes a user pointer, recovers the header, marks free, inserts into a free list. Test with allocations and frees.

**Exercise 8.07.2** — Demonstrate double-free in a small program. Compile with `-fsanitize=address`. Compare the output to running without ASan.

**Exercise 8.07.3** — Why doesn't `free` zero the freed memory? List the performance and behavior implications.

**Exercise 8.07.4** — Set `p = NULL` after `free(p)`. What does this protect against? What does it not protect against?

**Exercise 8.07.5** — Write a `struct LinkedList` with a `free_list(struct LinkedList *list)` function that frees every node and the list head. Verify with ASan that no leak occurs.

---

Next: `08-calloc-and-realloc.md` — the related allocator functions.
