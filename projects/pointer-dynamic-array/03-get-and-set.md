# Project: Pointer-Based Dynamic Array

## 03 — Get and Set

Access and modify elements by index.

---

## `da_get`

```c
void *da_get(const DynArray *da, size_t index) {
    if (index >= da->len) return NULL;
    return (char *)da->data + index * da->elem_size;
}
```

Bounds-check first. If out of range, return NULL. Otherwise, compute the byte address of element `index` and return.

The returned pointer is non-owning — the array still owns the bytes. The caller can read or write through the pointer.

```c
DynArray *arr = da_create(sizeof(int));
int v = 42;
da_push(arr, &v);

int *p = da_get(arr, 0);
if (p) printf("%d\n", *p);   // 42

*p = 100;                     // modify in place
printf("%d\n", *(int *)da_get(arr, 0));   // 100
```

Get + dereference = read. Get + dereference + assign = write.

Returns a `void *`, so the user casts to the correct type.

---

## `da_set`

```c
bool da_set(DynArray *da, size_t index, const void *elem) {
    if (index >= da->len) return false;
    void *dest = (char *)da->data + index * da->elem_size;
    memcpy(dest, elem, da->elem_size);
    return true;
}
```

Bounds-check. Copy `elem`'s bytes into the slot. `memcpy` because we don't know the type.

```c
int new_val = 200;
da_set(arr, 0, &new_val);    // arr[0] is now 200
```

Functionally equivalent to `*(int *)da_get(arr, 0) = new_val` but more obvious as a setter.

---

## Why `memcpy` Instead of Assignment

```c
*dest = *(const T *)elem;   // would require knowing T
```

We don't know the type. The array is type-erased. The only way to copy `elem_size` bytes from one location to another, without knowing the type, is `memcpy`.

For the standard primitive types, `memcpy` is as efficient as direct assignment — the compiler often inlines it.

---

## Test

```c
int main(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 5; i++) {
        int v = i * 10;
        da_push(arr, &v);
    }
    
    for (size_t i = 0; i < da_len(arr); i++) {
        int *p = da_get(arr, i);
        printf("arr[%zu] = %d\n", i, *p);
    }
    
    int new_val = 999;
    da_set(arr, 2, &new_val);
    
    for (size_t i = 0; i < da_len(arr); i++) {
        int *p = da_get(arr, i);
        printf("arr[%zu] = %d\n", i, *p);
    }
    
    da_destroy(arr);
    return 0;
}
```

Output:

```
arr[0] = 0
arr[1] = 10
arr[2] = 20
arr[3] = 30
arr[4] = 40
arr[0] = 0
arr[1] = 10
arr[2] = 999
arr[3] = 30
arr[4] = 40
```

Set worked.

---

## Bounds Checking

We return NULL / false on out-of-range index. The caller checks:

```c
int *p = da_get(arr, 100);
if (!p) {
    fprintf(stderr, "out of range\n");
} else {
    // use *p
}
```

For an explicit `assert`:

```c
void *da_get_checked(const DynArray *da, size_t index) {
    assert(index < da->len);
    return (char *)da->data + index * da->elem_size;
}
```

Aborts on out-of-range. Cleaner for tests and demonstrations.

Most production C uses both: the return-NULL version for graceful handling, and the assert version (or sanitizer integration) for testing.

---

## Edge Case: Empty Array

```c
DynArray *arr = da_create(sizeof(int));
int *p = da_get(arr, 0);    // returns NULL (no elements)
```

`len == 0`, so `index >= len` is true, return NULL.

---

## Edge Case: `da_get` Pointer Validity

The returned pointer is valid **until the next push that grows the array**. After a grow, the data buffer may have moved (via `realloc`), and the old pointer is dangling.

```c
int *p = da_get(arr, 0);
da_push(arr, &v);          // may grow, moving arr->data
*p;                         // UB: p may be dangling
```

This is similar to the issue with `realloc` in general. Caller must not hold `da_get` pointers across `da_push` calls.

For safety, the contract is: "Use the pointer from `da_get` immediately, before any operation that might modify the array's capacity."

---

## Exercises

**Exercise** — Implement `da_get` and `da_set`. Test on a 10-element array.

**Exercise** — Write code that gets a pointer, then pushes new elements, then dereferences the pointer. Run under ASan. Does it catch the dangling pointer?

**Exercise** — Add an assertion-based `da_get_checked` variant. Use it in code that should never get out-of-range.

**Exercise** — Compare the assembly of `da_get(arr, i)` and direct array indexing `&arr->data[i * arr->elem_size]`. Are they identical with `-O2`?

**Exercise** — Implement `da_first` and `da_last`. Both return the address of an element or NULL. Use them for stack-like behavior.

---

Next: `04-remove-at.md` — removing an element from the middle.
