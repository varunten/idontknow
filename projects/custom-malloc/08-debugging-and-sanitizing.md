# Project: Custom malloc

## 08 — Debugging and Sanitizing

Introduce intentional bugs. Watch the heap checker catch them. Run with ASan and discuss what it catches that the manual checker doesn't.

---

## Bug 1: Double-Free

```c
void *p = my_malloc(100);
my_free(p);
my_free(p);     // double-free
```

What happens in our allocator:

- First `my_free`: marks `p` free, coalesces, inserts into free list.
- Second `my_free`: marks `p` free (already was), tries to coalesce, tries to insert.

The second insert corrupts the free list (the block is already in it, now we add it again, creating a cycle).

Catch with `heap_check`: it counts free-list nodes vs free blocks in the arena. They should match; with the cycle, the count is wrong.

Or add an explicit check in `my_free`:

```c
void my_free(void *ptr) {
    if (ptr == NULL) return;
    struct block_header *h = user_to_header(ptr);
    if (h->is_free) {
        fprintf(stderr, "double-free detected at %p\n", ptr);
        abort();
    }
    // ... rest of free ...
}
```

The check looks at `is_free` before marking. If already free, this is a double-free.

---

## Bug 2: Off-by-One in Split

In `my_malloc`, the split condition:

```c
if (p->size >= total_size + MIN_BLOCK_SIZE) {
    // split
}
```

Suppose we accidentally write `>=` as `>`:

```c
if (p->size > total_size + MIN_BLOCK_SIZE) {  // BUG: should be >=
    // split
}
```

Then exact-fit conditions create a 0-byte leftover... no, actually a leftover exactly equal to `MIN_BLOCK_SIZE`. The leftover would be valid but the check missed it. Subtle.

The bug shows up as occasionally using the whole block when a split would have been better. Doesn't corrupt anything, just less efficient. Hard to detect.

To catch: more aggressive testing, comparing allocator behavior to reference implementations.

---

## Bug 3: Missing Coalescing

```c
void my_free(void *ptr) {
    // ... mark free ...
    // ... coalesce with next ...
    // BUG: forgot to coalesce with previous
    // ... insert ...
}
```

After many alloc/free cycles, adjacent free blocks accumulate. The `heap_check` invariant 2 ("no adjacent free blocks") fires:

```
heap_check: adjacent free blocks not coalesced
Aborted (core dumped)
```

The check catches this immediately. Without the check, fragmentation grows over time, and a large allocation fails mysteriously.

---

## Running Under ASan

ASan catches a different class of bugs than the heap checker:

- The heap checker catches **allocator internal corruption** (free list cycles, missing coalescing).
- ASan catches **user errors** (use-after-free, buffer overflow, leak).

Compile with `-fsanitize=address`:

```bash
gcc -fsanitize=address -g my_alloc.c demo.c -o demo
./demo
```

For a user who does:

```c
void *p = my_malloc(100);
my_free(p);
*((int *)p) = 42;     // use-after-free
```

ASan, however, doesn't know about our custom allocator. The bytes are within an `mmap`'d region, which ASan tracks at the page level (not the block level). The use-after-free might not be caught.

To make ASan track our allocator, we'd need to use ASan's "manual instrumentation" API:

```c
#include <sanitizer/asan_interface.h>

// In my_free:
__asan_poison_memory_region(ptr, h->size - sizeof(struct block_header));

// In my_malloc:
__asan_unpoison_memory_region(ptr, aligned_size);
```

These mark memory regions as poisoned/unpoisoned, so ASan reports access to poisoned regions.

With these calls, ASan catches use-after-free in our custom allocator:

```
==12345==ERROR: AddressSanitizer: use-after-poison on address 0x...
```

The integration takes a few lines and significantly improves error detection.

---

## A Test Suite

```c
void test_basic(void) {
    arena_init();
    void *p = my_malloc(100);
    assert(p != NULL);
    my_free(p);
    heap_check();
    arena_destroy();
}

void test_many_allocations(void) {
    arena_init();
    void *ptrs[100];
    for (int i = 0; i < 100; i++) {
        ptrs[i] = my_malloc(100);
        if (!ptrs[i]) break;
    }
    for (int i = 0; i < 100; i++) {
        if (ptrs[i]) my_free(ptrs[i]);
    }
    heap_check();
    arena_destroy();
}

void test_realloc(void) {
    arena_init();
    char *p = my_malloc(32);
    strcpy(p, "Hello");
    p = my_realloc(p, 256);
    assert(strcmp(p, "Hello") == 0);
    my_free(p);
    heap_check();
    arena_destroy();
}

void test_double_free(void) {
    // Should crash or be detected.
}

int main(void) {
    test_basic();
    test_many_allocations();
    test_realloc();
    printf("All tests passed\n");
    return 0;
}
```

Run under ASan and Valgrind for additional coverage.

---

## What You Learned

After this project:

- A working heap allocator: `my_malloc`, `my_free`, `my_realloc`.
- Block headers, free lists, splitting, coalescing.
- Heap invariants and how to check them.
- Fragmentation patterns and their consequences.
- ASan integration for custom allocators.

The next time you see `malloc` in code, you'll know exactly what it does. Drop-in replacements (jemalloc, tcmalloc) make more sense too — they use the same primitives, just more sophisticated free-list data structures.

---

## Verification Checklist

- [ ] `my_malloc`, `my_free`, `my_realloc` implemented.
- [ ] Heap checker passes after every operation.
- [ ] Test suite covers: basic, many allocations, realloc, double-free detection.
- [ ] Runs cleanly under ASan (after manual instrumentation).
- [ ] Fragmentation demonstration produces 90%+ external fragmentation.
- [ ] Build with `-Wall -Wextra -Werror` produces no warnings.

---

## Extensions

1. **Boundary tags**: eliminate the O(N) `prev_in_arena` scan.
2. **Segregated free lists**: separate lists per size class.
3. **Best fit / next fit**: alternative search strategies.
4. **Multiple arenas**: thread-safe with per-arena locks.
5. **Statistics**: track allocation count, free count, total bytes, average block size.

Each extension adds complexity but teaches more about allocator design.

---

End of project. Next: Stack Visualizer.
