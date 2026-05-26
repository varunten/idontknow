# 8.08 — `calloc` and `realloc`

## The Problem This File Solves

Beyond `malloc` and `free`, the C library provides two convenience functions: `calloc` (allocate and zero) and `realloc` (resize an existing allocation). This file explains their semantics, the canonical use cases, and the common bugs.

---

## `calloc`: Allocate and Zero

```c
void *calloc(size_t nmemb, size_t size);
```

Allocates `nmemb * size` bytes, zero-initialized. Returns the pointer or NULL on failure.

```c
int *arr = calloc(100, sizeof(int));    // 100 ints, all zero
```

Equivalent to:

```c
int *arr = malloc(100 * sizeof(int));
if (arr) memset(arr, 0, 100 * sizeof(int));
```

Two advantages of `calloc` over `malloc + memset`:

### 1. Overflow Detection

`calloc(nmemb, size)` checks whether `nmemb * size` overflows. If you pass `calloc(SIZE_MAX, 100)`, the multiplication would wrap; `calloc` detects this and returns NULL. `malloc(SIZE_MAX * 100)` does not — it just allocates whatever the truncated size is, opening a buffer-overflow vulnerability.

For untrusted-size allocations, **always use `calloc` (or `reallocarray` for similar checks).** Manual `malloc(n * sizeof(T))` is a known security hazard.

### 2. Zero-Fill Optimization

`calloc` can take a fast path: if the OS just delivered fresh pages (via `mmap`), they are already zero (the kernel zero-fills on demand). `calloc` knows this and skips the explicit `memset`. For large allocations, this saves a full traversal of the buffer.

For small allocations (reused from the free list), `calloc` does the `memset`. But for large fresh allocations, it's effectively free.

### Use Case

```c
struct Cache *c = calloc(1, sizeof(struct Cache));   // zero-initialized struct
```

Many programs use `calloc(1, sizeof(T))` rather than `malloc(sizeof(T))` to ensure the struct's fields start at known values (0 / NULL for pointers / false for bools). It's a defensive pattern.

---

## `realloc`: Resize an Existing Allocation

```c
void *realloc(void *ptr, size_t new_size);
```

Resizes the allocation pointed to by `ptr` to `new_size` bytes. Returns:

- A pointer to the resized allocation (may be the same as `ptr` or a new address).
- NULL if the resize fails (and the original allocation is unchanged).

Special cases:

- `realloc(NULL, size)` is equivalent to `malloc(size)`.
- `realloc(ptr, 0)` is equivalent to `free(ptr)` (implementation-defined; some return NULL, others return a valid pointer to a 0-byte allocation). C23 deprecates `realloc(ptr, 0)` as ambiguous.

### What `realloc` Actually Does

```
realloc(ptr, new_size):
    1. If new_size fits in the current block (or the block can be extended in-place), keep the same address.
       Return ptr.
    2. Otherwise:
       a. malloc(new_size) → new pointer
       b. memcpy the data from ptr to new pointer (up to min(old_size, new_size) bytes)
       c. free(ptr)
       d. Return the new pointer.
```

The data is preserved across the resize. If the new size is larger, the extra bytes are **uninitialized** (just like `malloc`). If smaller, the data is truncated.

### Usage

```c
char *buf = malloc(64);
// ... fill some data ...
buf = realloc(buf, 128);   // grow to 128
// ... more data ...
buf = realloc(buf, 256);
```

This is the foundation of dynamic arrays / strings. Start small, grow as needed.

---

## The `realloc` NULL Trap

```c
char *buf = malloc(64);
buf = realloc(buf, 128);     // WRONG if realloc fails
```

If `realloc` fails (returns NULL), `buf` is now NULL — but the original 64-byte allocation **is still allocated** (just orphaned because nothing points to it anymore). This is a memory leak in the failure path.

The correct pattern:

```c
char *buf = malloc(64);
char *tmp = realloc(buf, 128);
if (tmp == NULL) {
    // handle failure; buf still valid
    return -1;
}
buf = tmp;
```

Use a temporary variable. Only assign to `buf` if `realloc` succeeded.

> **[COMMON MISTAKE]**
>
> `ptr = realloc(ptr, n)` in a single statement. If `realloc` fails, `ptr` is NULL and the original allocation is leaked. Always use a temporary: `tmp = realloc(ptr, n); if (tmp) ptr = tmp;`.

---

## `realloc` In-Place vs Moved

`realloc` may or may not change the address:

- **In place**: if the current block has enough room (e.g., the next block is free and the combined size suffices), `realloc` extends in place and returns the same pointer. Fast.
- **Moved**: if not, `realloc` allocates a new block, copies, frees the old. Slower (O(N) memcpy).

You cannot predict which will happen. Always assume the address might change. **Don't keep pointers into the old allocation after `realloc`** — they may now point to freed memory.

```c
char *buf = malloc(64);
char *middle = buf + 32;     // pointer into the allocation
buf = realloc(buf, 128);
// middle may now be dangling if realloc moved buf
```

Fix: recompute interior pointers after `realloc`:

```c
char *buf = malloc(64);
size_t offset = 32;
buf = realloc(buf, 128);
char *middle = buf + offset;
```

---

## `realloc` for Shrinking

`realloc(ptr, smaller_size)` is also valid. The allocation shrinks. The remaining tail bytes are released (in principle).

In practice, the allocator may or may not actually release the tail to the free list. For glibc-style allocators, shrinking by a small amount usually doesn't release anything (the overhead of splitting is higher than the savings).

If you need to release memory, the cleaner pattern is to `free` the old allocation and `malloc` a new smaller one. But this also requires copying the data.

---

## `reallocarray` (POSIX 2008, glibc, BSD)

```c
void *reallocarray(void *ptr, size_t nmemb, size_t size);
```

Same as `realloc(ptr, nmemb * size)` but with overflow detection on the multiplication, like `calloc`. Use this when resizing arrays where the size is `nmemb * size`:

```c
arr = reallocarray(arr, new_count, sizeof(int));
```

Not in standard C; if portability matters, do the overflow check yourself:

```c
if (new_count > SIZE_MAX / sizeof(int)) {
    // overflow would occur
    return -1;
}
arr = realloc(arr, new_count * sizeof(int));
```

---

## A Worked Example: A Growing Array

```c
struct Vec {
    int    *data;
    size_t  len;
    size_t  cap;
};

void vec_init(struct Vec *v) {
    v->data = NULL;
    v->len = 0;
    v->cap = 0;
}

void vec_push(struct Vec *v, int value) {
    if (v->len >= v->cap) {
        size_t new_cap = v->cap ? v->cap * 2 : 8;
        int *tmp = realloc(v->data, new_cap * sizeof(int));
        if (!tmp) {
            // out of memory; v unchanged
            return;
        }
        v->data = tmp;
        v->cap = new_cap;
    }
    v->data[v->len++] = value;
}

void vec_free(struct Vec *v) {
    free(v->data);
    v->data = NULL;
    v->len = 0;
    v->cap = 0;
}
```

The classic "dynamic array" / "vector." Doubles capacity when full. Amortized O(1) push: each value is moved at most `log2(N)` times on average, total work O(N) for N pushes.

The "Pointer-Based Dynamic Array" project later in this series elaborates this pattern.

---

## Why Doubling?

When `realloc` runs out of in-place space, it copies. If you grow by 1 each time, copying happens every push: O(N²) total work to insert N items.

If you double, copying happens log(N) times: pushes 8, 16, 32, ..., N. Total copies: 8 + 16 + ... + N ≈ 2N. Amortized O(1) per push.

The constant 2 is conventional. Some implementations use 1.5 or other factors. The exact growth factor is a tradeoff between memory waste (larger factor = more waste at any moment) and reallocation frequency (larger factor = fewer reallocations).

---

## Aligned Allocation: `aligned_alloc` (C11)

```c
void *aligned_alloc(size_t alignment, size_t size);
```

Allocates `size` bytes aligned to `alignment` (must be a power of 2 and a multiple of `sizeof(void *)`). Useful for SIMD operations that require 32- or 64-byte alignment.

```c
double *vec = aligned_alloc(32, 32);    // 32-byte aligned, 32 bytes
```

POSIX has `posix_memalign(void **memptr, size_t alignment, size_t size)` for the same purpose.

For SIMD-heavy code, use these. For general use, `malloc`'s default alignment (16 bytes on x86-64) is usually enough.

---

## `free`-ing Different Allocations

| Allocation function | Free with        |
|---------------------|------------------|
| `malloc`            | `free`           |
| `calloc`            | `free`           |
| `realloc`           | `free`           |
| `aligned_alloc`     | `free`           |
| `posix_memalign`    | `free`           |
| `strdup` (POSIX)    | `free`           |
| `mmap`              | `munmap`         |

All the standard allocator functions return memory that's freed with `free`. Note: `mmap` is separate; do not `free` an mmap'd pointer, use `munmap`.

---

## Exercises

**Exercise 8.08.1** — Write a function `int *make_zeroes(size_t n)` that returns an array of `n` zero ints. Use `calloc`. Test on `n = 1000`.

**Exercise 8.08.2** — Implement a dynamic string: `string_append(struct String *s, const char *suffix)` that grows the buffer via `realloc`. Test by appending 100 strings.

**Exercise 8.08.3** — Demonstrate the `ptr = realloc(ptr, n)` leak bug. Create an out-of-memory scenario (force `realloc` to fail by using a tight `RLIMIT_AS`), and show the original pointer is leaked.

**Exercise 8.08.4** — Why is `calloc(nmemb, size)` safer than `malloc(nmemb * size)`? Demonstrate with `nmemb = SIZE_MAX, size = 100`.

**Exercise 8.08.5** — Implement a `vec_push` with a growth factor of 1.5 instead of 2. Compare the average work-per-push for inserting 10000 items vs the factor-of-2 version.

---

Next: `09-common-heap-bugs.md` — the canonical bugs and their symptoms.
