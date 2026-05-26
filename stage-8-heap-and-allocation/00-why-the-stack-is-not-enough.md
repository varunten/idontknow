# 8.00 — Why the Stack Is Not Enough

## The Problem This File Solves

The stack is fast, cache-friendly, and automatically cleaned up. Why isn't all memory just on the stack? Three reasons: the size of stack allocations must be known at compile time, the lifetime of stack data is tied to the function, and the stack is small. The heap exists to address these limitations. This file motivates the heap before introducing how it works.

---

## Limitation 1: Compile-Time Sizes

Stack allocations must have a fixed size known to the compiler:

```c
void f(void) {
    int buf[100];        // OK: size known at compile time
    int n = read_size_from_user();
    int dyn[n];          // VLA: works (C99), but limited
}
```

Variable-length arrays (VLAs) were introduced in C99 to allow runtime-sized stack allocations. But VLAs are:

- Made optional in C11; not supported by all compilers (MSVC notably).
- Limited by the stack size — a VLA of millions of elements overflows.
- Implementation-defined in many subtleties.

For runtime-sized data, the heap provides a clean, portable, unlimited mechanism:

```c
int n = read_size_from_user();
int *dyn = malloc(n * sizeof(int));
```

No stack overflow risk, no portability concerns, no VLA edge cases.

---

## Limitation 2: Lifetime Tied to the Function

Stack memory is automatically freed when the function returns. This is usually a feature — no manual cleanup, no leaks. But it means you cannot return data that lives on the stack:

```c
int *bad(void) {
    int x = 42;
    return &x;          // dangling: x's frame is gone when bad returns
}
```

Heap memory, in contrast, persists until you explicitly `free` it:

```c
int *good(void) {
    int *p = malloc(sizeof(int));
    *p = 42;
    return p;           // caller owns this allocation; lives until they free it
}
```

The caller of `good` gets a pointer to memory that survives `good`'s return. The memory exists until `free(p)`.

This is essential for any data structure that outlives a single function: linked lists, hash tables, parsed input, game state, network buffers.

---

## Limitation 3: Stack Size Is Small

The default Linux stack is 8 MB. Many programs need to handle data far larger than this:

- A 4-megapixel image is ~16 MB raw (4 bytes/pixel).
- A 1-million-element array of doubles is 8 MB — fills the stack alone.
- A graph with millions of nodes can't fit on the stack at any reasonable size.

The heap, by contrast, can grow to tens of gigabytes (limited only by virtual address space and physical RAM/swap).

```c
void f(void) {
    int *huge = malloc(100 * 1024 * 1024);     // 400 MB — no stack issue
    // use huge
    free(huge);
}
```

`malloc` requests memory from the OS as needed. The heap can grow much larger than the stack.

---

## What Each Mechanism Is Good For

| Need                                 | Stack | Heap |
|--------------------------------------|-------|------|
| Size known at compile time           | ✓     | ✓    |
| Size determined at runtime           | ✗ (or VLA, limited) | ✓ |
| Small (< 1 MB)                       | ✓     | ✓    |
| Large (> 1 MB)                       | ✗     | ✓    |
| Lifetime = function scope            | ✓     | ✓ (with manual free) |
| Lifetime extends beyond function     | ✗     | ✓    |
| Speed (allocation + access)          | Faster | Slower |
| Cache friendliness                   | Better | Worse |
| Memory leak risk                     | None  | Yes (if you forget free) |
| Use-after-free risk                  | Limited (use-after-return) | Yes |

Use the stack when the data is short-lived and small. Use the heap for everything else.

---

## A Concrete Need: Reading User Input

Reading an unknown-length string from the user:

```c
// Stack approach: fixed maximum size
void read_into_stack(void) {
    char buf[256];
    fgets(buf, sizeof(buf), stdin);
    // buf is fine; input longer than 255 chars is truncated.
}

// Heap approach: dynamic resizing
char *read_dynamic(void) {
    size_t cap = 64;
    size_t len = 0;
    char *buf = malloc(cap);
    int c;
    while ((c = fgetc(stdin)) != EOF && c != '\n') {
        if (len + 1 >= cap) {
            cap *= 2;
            buf = realloc(buf, cap);
        }
        buf[len++] = c;
    }
    buf[len] = 0;
    return buf;
}
```

The heap version handles input of any size. The stack version has a fixed limit. For interactive code or files, the heap version is necessary.

---

## A Concrete Need: A Linked List

```c
struct Node {
    int data;
    struct Node *next;
};

struct Node *prepend(struct Node *head, int value) {
    struct Node *n = malloc(sizeof(struct Node));
    n->data = value;
    n->next = head;
    return n;
}
```

`prepend` allocates a new node and returns it. The node's lifetime is the list's lifetime — possibly much longer than `prepend`'s. Can't be on the stack.

Without the heap, building data structures dynamically is impossible.

---

## A Concrete Need: A Cache

```c
struct Cache *cache_new(void) {
    struct Cache *c = malloc(sizeof(struct Cache));
    c->buckets = calloc(BUCKETS, sizeof(struct Entry *));
    return c;
}
```

The cache outlives the function that created it. The function returns; the cache stays around (until eventually destroyed). Heap allocation is the only way to achieve this in C.

---

## The Cost of the Heap

The heap is more expensive than the stack:

- **Allocation cost**: `malloc` performs a search of the free list, possibly a system call. ~10s to 100s of nanoseconds for typical allocations.
- **Deallocation cost**: `free` performs bookkeeping; may coalesce neighbors. Similar cost.
- **Cache locality**: heap allocations are at arbitrary addresses; no guarantee of locality between two `malloc` calls.
- **Bugs**: use-after-free, double-free, memory leaks, fragmentation. None of these affect the stack.

A function that calls `malloc` and `free` is doing more work than one that uses a stack-local. For small short-lived data, the stack is the right choice. The heap pays off when the data must outlive the function or when its size demands it.

---

## A Mental Model

| Data lifetime                          | Use            |
|----------------------------------------|----------------|
| One function call (small data)         | Stack          |
| One function call (huge data)          | Heap (with `free` before return) |
| Across multiple function calls          | Heap           |
| Process-wide constants                  | BSS/data (global) |
| Process-wide mutable state              | BSS/data (global) or heap (if dynamic) |

The heap fills the gap between "function-local" and "process-wide." Many real programs have most of their data in the heap.

---

## Why Not Garbage Collection?

Some languages (Java, Python, Go) have **garbage collection (GC)**: the runtime automatically frees heap memory when it's no longer reachable. This eliminates `free` and the bugs that come with it.

C does not have GC. The programmer must call `free` for every `malloc`. The trade-off:

- No GC: predictable performance (no pause for GC scans), full control over memory layout, smaller runtime.
- With GC: easier programming model, fewer bugs, but unpredictable pauses and higher memory overhead.

C's manual memory management is a deliberate choice for systems programming, where predictability and control matter. The cost: discipline. Every `malloc` requires a matching `free`; every freed pointer must not be used after.

The rest of this stage shows how `malloc` and `free` work, so you can reason about their behavior and debug their misuses.

---

## Exercises

**Exercise 8.00.1** — Write a function that reads an arbitrary-length string from stdin and returns it as a heap-allocated buffer. Use `realloc` to grow as needed.

**Exercise 8.00.2** — Write `int *make_array(size_t n)` that allocates an array of `n` ints, initializes each to its index, and returns the pointer. The caller is responsible for `free`.

**Exercise 8.00.3** — Compare the runtime of allocating 1 million ints on the stack (as a local array) vs the heap (via `malloc`). Use a microbenchmark.

**Exercise 8.00.4** — Why doesn't C have garbage collection? Speculate on what C-the-language gains and loses from that decision.

**Exercise 8.00.5** — A program needs a 100-byte buffer per function call, but only for the duration of the call. Stack or heap? Justify.

---

Next: `01-the-heap-as-a-region.md` — what the heap actually is, as a region of the address space.
