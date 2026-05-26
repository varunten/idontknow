# Project: Pointer-Based Dynamic Array

## 00 — Design Before Code

This project builds a type-erased dynamic array — C's equivalent of C++'s `std::vector<T>`. Uses `void *` for the element buffer; the user supplies element size at construction. Provides `push`, `get`, `set`, `remove`, and `destroy`.

After this project, you will:

- Use `void *` for type-erased data storage.
- Implement amortized O(1) `push` via doubling.
- Use `memcpy` / `memmove` for type-safe byte copying.
- Wrap the type-erased API in type-safe macros.

---

## The Interface

```c
// dyn_array.h

typedef struct DynArray DynArray;

DynArray *da_create(size_t elem_size);
void      da_destroy(DynArray *da);

void      da_push(DynArray *da, const void *elem);
void     *da_get(const DynArray *da, size_t index);
void      da_set(DynArray *da, size_t index, const void *elem);
void      da_remove(DynArray *da, size_t index);

size_t    da_len(const DynArray *da);
size_t    da_cap(const DynArray *da);
```

`da_get` returns a `void *` pointing into the buffer. The user casts to the appropriate type and dereferences.

`da_push`, `da_set` take `const void *` — the user passes a pointer to the value to copy in.

---

## The Internal Structure

```c
struct DynArray {
    void   *data;          // pointer to the element buffer
    size_t  elem_size;     // bytes per element
    size_t  len;           // current count of elements
    size_t  cap;           // current capacity (in elements)
};
```

Four fields. `data` is `void *` because the array doesn't know the element type. `elem_size` is set at creation.

Memory layout:

```
[da: 32 bytes][heap-allocated data: cap * elem_size bytes]
   ↓                 ↓
   stack/heap       heap
```

`da` itself can be on the stack or heap; `da->data` is always on the heap.

---

## Growth Strategy

When `len == cap`, push triggers a grow:

```c
new_cap = (cap == 0) ? 8 : cap * 2;
data = realloc(data, new_cap * elem_size);
cap = new_cap;
```

Doubling gives amortized O(1) push. Starting at 8 amortizes initial small allocations.

---

## Type Safety: Macros

The raw interface uses `void *`. Macros add a type-safe layer:

```c
#define DA_PUSH(da, T, val) do { \
    T _tmp = (val); \
    da_push((da), &_tmp); \
} while (0)

#define DA_GET(da, T, i) (*(T *)da_get((da), (i)))
```

Use:

```c
DynArray *arr = da_create(sizeof(int));
DA_PUSH(arr, int, 42);
DA_PUSH(arr, int, 100);
int x = DA_GET(arr, int, 0);    // 42
```

The macros wrap the type-erased calls, providing convenience and a small amount of type checking.

---

## File Breakdown

- `01`: creating and destroying.
- `02`: push and growth strategy.
- `03`: get and set.
- `04`: remove_at with element shifting.
- `05`: type-safe wrapper macros.
- `06`: testing and sanitizer integration.

---

## Why Type-Erased

C++ has templates — `std::vector<int>` is a distinct type from `std::vector<double>`. C doesn't.

The two C alternatives:

1. **Code generation**: write a macro that defines a `IntVector`, `DoubleVector`, etc. for each type. Each is a separate type. Type-safe but verbose.

2. **Type erasure**: one `DynArray` that holds any element type via `void *`. Less type-safe (the user must remember the type), but a single implementation for all types.

We use (2) for this project. Combined with macros for the common cases, it's almost as good as type-safe.

---

## What This Project Doesn't Do

- No iterators (C lacks the language features).
- No initializer lists (must push one at a time).
- No bounds-checked indexing (we provide bounds checks, but the macro version doesn't enforce them in release builds).
- No thread safety.

These are extensions; the base project is the essential dynamic-array pattern.

---

## Why It's Worth Building

Dynamic arrays are everywhere. Building one from scratch teaches:

- `malloc`, `realloc`, `free` in a practical context.
- `void *` and type erasure.
- `memcpy` and `memmove`.
- Growth strategies and amortized analysis.
- Macro-based type-safe wrappers.

These are skills that transfer directly to building other dynamic data structures: hash tables, stacks, queues, etc.

---

## Exercises

**Exercise** — Sketch the `da_push` algorithm. What are the steps?

**Exercise** — Predict: with doubling capacity, what's the total work to push N elements? (Hint: amortized O(1).)

**Exercise** — Why is `da_remove` not O(1) like in some other languages' arrays? What would it take to be O(1)?

---

Next: `01-creating-and-destroying.md` — the lifecycle.
