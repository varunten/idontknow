# Project: Pointer-Based Dynamic Array

## 01 — Creating and Destroying

The lifecycle: create with an element size, destroy when done.

---

## `da_create`

```c
DynArray *da_create(size_t elem_size) {
    DynArray *da = malloc(sizeof(DynArray));
    if (!da) return NULL;
    da->data = NULL;
    da->elem_size = elem_size;
    da->len = 0;
    da->cap = 0;
    return da;
}
```

Allocates the struct. Initializes the fields. `data` is NULL initially — we won't allocate the data buffer until the first push.

Lazy initialization saves memory if the user creates an empty array and never pushes.

---

## `da_destroy`

```c
void da_destroy(DynArray *da) {
    if (!da) return;
    free(da->data);     // free the element buffer (NULL-safe)
    free(da);           // free the struct
}
```

Two `free`s: the element buffer and the struct. `free(NULL)` is a no-op, so the order works even if `data` is NULL.

Always pair `da_create` with `da_destroy`. Otherwise, leak.

---

## Initial State

```c
DynArray *arr = da_create(sizeof(int));
// arr->data = NULL
// arr->elem_size = 4
// arr->len = 0
// arr->cap = 0
```

The array is empty. No element buffer allocated. Memory footprint: 32 bytes for the struct.

---

## A Test

```c
#include <stdio.h>

int main(void) {
    DynArray *arr = da_create(sizeof(int));
    if (!arr) { fprintf(stderr, "OOM\n"); return 1; }
    printf("Created. elem_size=%zu, len=%zu, cap=%zu\n",
           arr->elem_size, arr->len, arr->cap);
    da_destroy(arr);
    return 0;
}
```

Output:

```
Created. elem_size=4, len=0, cap=0
```

We've created and destroyed an empty array. Run under ASan to verify no leaks.

---

## Accessor Functions

```c
size_t da_len(const DynArray *da) {
    return da->len;
}

size_t da_cap(const DynArray *da) {
    return da->cap;
}

size_t da_elem_size(const DynArray *da) {
    return da->elem_size;
}
```

Trivial getters. Useful for code that needs to know the array's state.

If `da` is NULL, these crash. We could add a NULL check, but the contract says you must pass a valid `da`.

---

## A Subtle Point: Hide the Struct

The header declares only the typedef, not the struct itself:

```c
// dyn_array.h
typedef struct DynArray DynArray;

DynArray *da_create(size_t elem_size);
void      da_destroy(DynArray *da);
// ...
```

The struct is defined only in `dyn_array.c`. Users see `DynArray *` but can't access fields directly — they must go through accessors.

This is **opaque pointer** (or "PImpl") — a way to hide implementation in C. Lets us change the struct's internals without breaking users.

For our learning project, exposing the struct is fine; for production code, the opaque pattern is safer.

---

## Exercises

**Exercise** — Implement `da_create` and `da_destroy`. Verify with the test program.

**Exercise** — Run under ASan: `gcc -fsanitize=address`. Confirm no leaks when `da_destroy` is called.

**Exercise** — What happens if you call `da_destroy(NULL)`? Does it crash? (Should be safe.)

**Exercise** — Modify `da_create` to allocate an initial buffer of capacity 8. Does this simplify subsequent code? At what cost?

**Exercise** — Implement the opaque-pointer pattern: put the struct definition in `.c`, leave only the typedef in `.h`. Compile and verify it works.

---

Next: `02-push-and-growth.md` — adding elements and growing the buffer.
