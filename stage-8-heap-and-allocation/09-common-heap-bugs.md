# 8.09 — Common Heap Bugs

## The Problem This File Solves

The C heap is a powerful but error-prone interface. Six categories of bug account for most heap-related failures. This file enumerates them, with concrete code, the symptoms, and how to find them with sanitizers.

---

## Bug 1: Use-After-Free

```c
int *p = malloc(sizeof(int));
*p = 42;
free(p);
*p = 100;        // use-after-free
```

After `free`, the block goes back to the free list. The allocator may reuse it for a future `malloc`. Writing to `*p` corrupts the freed memory (or, if reused, corrupts another allocation).

**Symptoms**:
- Sometimes "works" — the bytes are still there.
- Later operations crash or produce wrong results.
- Allocator's internal state corrupts; future calls misbehave.

**Detection**: AddressSanitizer.

```
==12345==ERROR: AddressSanitizer: heap-use-after-free
WRITE of size 4 at 0x6020...
    #0 0x55fa1234 in main code.c:5
0x6020... is located 0 bytes inside of 4-byte region [0x6020..., 0x6020...)
freed by thread T0 here:
    ...
previously allocated by thread T0 here:
    ...
```

---

## Bug 2: Double-Free

```c
int *p = malloc(sizeof(int));
free(p);
free(p);     // double-free
```

The second `free` recovers the block header (which now indicates "free"), tries to insert it again. The free list becomes corrupt.

**Symptoms**:
- glibc detects with a runtime error: `double free or corruption`.
- Some allocators silently corrupt.
- Subsequent allocations crash unexpectedly.

**Detection**: ASan catches immediately.

```
==12345==ERROR: AddressSanitizer: attempting double-free on 0x6020...
```

**Prevention**: set the pointer to NULL after `free`:

```c
free(p);
p = NULL;
free(p);     // becomes free(NULL), which is a safe no-op
```

This converts double-free into safe operation. Note: it only protects against double-free through `p`, not through other aliases.

---

## Bug 3: Memory Leak

```c
int *p = malloc(sizeof(int));
*p = 42;
// function returns without free(p)
```

`p` is lost. The allocation is still in use according to the allocator, but no code can reach it. The memory is "leaked."

**Symptoms**:
- Process memory grows over time.
- Long-running programs eventually exhaust memory.
- Short programs may not notice (the OS reclaims on exit).

**Detection**: LeakSanitizer (often bundled with ASan).

```
==12345==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 4 byte(s) in 1 object(s) allocated from:
    #0 0x55fa9999 in malloc
    #1 0x55fa1234 in main code.c:3
```

Valgrind's memcheck also catches leaks. So does `valgrind --leak-check=full`.

**Prevention**: ensure every `malloc` (and `strdup`, `realloc`, `aligned_alloc`, etc.) is matched by a `free`. Use ownership patterns: each allocation has one owner; the owner frees.

---

## Bug 4: Heap Buffer Overflow

```c
char *p = malloc(10);
strcpy(p, "Hello, world!");    // 14 bytes including null, into 10-byte buffer
```

Writes past the end of the allocation. Corrupts the next block's header (if any) or whatever follows in memory.

**Symptoms**:
- Allocator's bookkeeping corruption → crash on next `malloc`/`free`.
- Adjacent allocation's data is overwritten → wrong results.
- May "work" silently if the next bytes happen to be unused padding.

**Detection**: ASan.

```
==12345==ERROR: AddressSanitizer: heap-buffer-overflow
WRITE of size 1 at 0x6020...
0x6020... is located 0 bytes to the right of 10-byte region [0x6020..., 0x6020...)
```

ASan places "redzones" (unused poison bytes) around every allocation; any access into a redzone is reported.

**Prevention**: bounds-check all writes. Use `snprintf` instead of `sprintf`, `strncpy` instead of `strcpy`, etc. Allocate enough space.

---

## Bug 5: Heap Buffer Under-Read / Off-By-One

```c
char *p = malloc(10);
strncpy(p, "Hello!", 10);
// p = "Hello!" + 3 zero bytes, no null terminator at p[5]; not at p[10] either if buffer < 11
char c = p[9];                   // OK if allocation was 10 bytes
char d = p[10];                  // out of bounds: one past the end
```

Off-by-one is the most common heap overflow. The user thinks "I have 10 bytes, so indices 0-10," but the valid range is 0-9.

ASan catches this immediately. Manual review catches it sometimes. Tests rarely catch it because the overflow may "work" — the byte at index 10 might be benign for the test inputs.

**Prevention**: use `<` rather than `<=` for upper-bound comparisons. Be paranoid about indices.

---

## Bug 6: Uninitialized Heap Read

```c
int *p = malloc(sizeof(int));
printf("%d\n", *p);    // reads uninitialized memory
```

`malloc` doesn't zero memory. The bytes hold whatever was last in that block (from a previous user or from initial heap state).

**Symptoms**:
- Garbage values in the output.
- Heisenbugs — different runs produce different results.

**Detection**: MemorySanitizer (`-fsanitize=memory`, Clang only).

**Prevention**: use `calloc` for zero-init, or explicitly initialize. As a habit, set every byte before reading.

---

## Bonus Bug 7: Freeing the Wrong Type of Pointer

```c
char buf[100];      // stack array
free(buf);          // not a malloc return; UB

int *p = malloc(100);
free(p + 4);        // pointer into the middle of an allocation; UB

int *q = mmap(...);
free(q);            // mmap-allocated, must use munmap
```

`free` requires NULL or a pointer that was returned by `malloc`/`calloc`/`realloc`/`aligned_alloc`. Anything else corrupts the allocator.

ASan catches the first two (it tracks every allocation's origin). For mmap, you simply have to remember to use the right call.

---

## Bonus Bug 8: Realloc Without Saving the Old Pointer

```c
char *buf = malloc(64);
buf = realloc(buf, 128);     // if realloc fails, buf is NULL; original is leaked
```

We covered this in Stage 8.08. Use a temporary variable.

---

## Bonus Bug 9: Realloc Then Use of Old Pointer

```c
char *buf = malloc(64);
char *mid = buf + 32;
buf = realloc(buf, 1024);    // may move buf
*mid;                         // mid may be dangling
```

If `realloc` moves the allocation, all interior pointers into the old location are now dangling. Recompute after `realloc`.

---

## Bonus Bug 10: Mixing C and C++ Allocators

In C++, objects are allocated with `new` and freed with `delete`. C uses `malloc`/`free`. These are not interchangeable:

```cpp
int *p = new int[100];
free(p);              // WRONG: should be delete[] p
```

```c
int *p = malloc(100 * sizeof(int));
delete[] p;           // WRONG (in C++ context)
```

The C++ runtime maintains separate bookkeeping for `new` allocations. Mixing causes corruption.

For mixed C/C++ code, use C allocators (`malloc`/`free`) throughout if you can, or wrap each in its own helpers and document strictly.

---

## A Sanitizer Workflow for Heap Bugs

1. **Compile and link with `-fsanitize=address -g`**.
2. **Run your full test suite under ASan**. Every test failure with ASan output is a memory bug.
3. **Examine the ASan report**: it gives the bug type, the bad access, the original allocation, and the original free (if applicable).
4. **Fix and rerun**. The fix should make the test pass cleanly under ASan.

For uninitialized reads (which ASan doesn't catch), use MSan if you have Clang:

```bash
clang -fsanitize=memory -g code.c -o code
```

For leaks, ASan includes LeakSanitizer. Or use Valgrind's memcheck.

For undefined behavior in general, add `-fsanitize=undefined`:

```bash
gcc -fsanitize=address,undefined -g code.c -o code
```

A clean run under both sanitizers gives high confidence that the code is at least memory-safe and UB-free for the inputs tested.

---

## Programming Discipline for Avoiding Heap Bugs

1. **Match every allocation with exactly one `free`.** Track ownership.
2. **Set freed pointers to NULL.** Converts double-free into a no-op.
3. **Use `calloc` for new allocations** if you want zero-initialization (a common need for structs).
4. **Use `realloc` with a temporary variable.**
5. **Always bounds-check before writing.** Use bounded string functions.
6. **Don't return pointers to local variables.** Stage 4.10.
7. **Document ownership in function signatures and comments.** "Returns a pointer the caller must free."
8. **Run tests under sanitizers in CI.** Catch bugs before production.

These rules prevent most heap bugs. The rest are caught by tests, sanitizers, and code review.

---

## Exercises

**Exercise 8.09.1** — Write a small program demonstrating each bug. Run each under ASan. Capture the output.

**Exercise 8.09.2** — Find a real-world memory bug in a C codebase (e.g., on GitHub). Identify the bug class. Show how ASan would catch it.

**Exercise 8.09.3** — Convert a small C program that uses raw `malloc`/`free` to use an ownership-clarifying pattern (e.g., a "create / destroy" pair for each owning struct).

**Exercise 8.09.4** — Why does `free(NULL)` not crash? What if `free(non-NULL-but-not-from-malloc)`? Explain the asymmetry.

**Exercise 8.09.5** — Implement leak detection in your own allocator: track every active allocation and report any not freed at program exit.

---

Next: `10-allocator-strategies.md` — the design choices that make allocators fast or compact.
