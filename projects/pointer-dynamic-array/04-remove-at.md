# Project: Pointer-Based Dynamic Array

## 04 — Remove At

Remove an element at a given index. Shift subsequent elements left.

---

## The Function

```c
bool da_remove(DynArray *da, size_t index) {
    if (index >= da->len) return false;
    
    // If not the last element, shift everything after `index` one slot left.
    if (index < da->len - 1) {
        void *dest = (char *)da->data + index * da->elem_size;
        void *src  = (char *)da->data + (index + 1) * da->elem_size;
        size_t bytes = (da->len - index - 1) * da->elem_size;
        memmove(dest, src, bytes);
    }
    
    da->len--;
    return true;
}
```

Two steps:
1. Shift elements at indices `index+1` onward left by one slot.
2. Decrement `len`.

The shift uses `memmove` (not `memcpy`) because the source and destination ranges overlap.

---

## Why `memmove` not `memcpy`

`memcpy` requires `src` and `dst` to not overlap. The behavior is undefined if they do.

In our shift, src and dst overlap (the shift is one element to the left within the same buffer). `memmove` correctly handles overlapping ranges.

Without `memmove`, we'd have to copy element-by-element, in the right direction:

```c
for (size_t i = index; i < da->len - 1; i++) {
    memcpy((char *)da->data + i * da->elem_size,
           (char *)da->data + (i + 1) * da->elem_size,
           da->elem_size);
}
```

This is what `memmove` does internally for the overlapping case. The standard `memmove` is typically more optimized.

---

## A Worked Example

```c
DynArray *arr = da_create(sizeof(int));
for (int i = 0; i < 5; i++) {
    int v = i * 10;
    da_push(arr, &v);
}
// arr: [0, 10, 20, 30, 40], len=5

da_remove(arr, 2);
// arr: [0, 10, 30, 40], len=4 (30 and 40 shifted left)
```

Before: indices 0..4 hold 0, 10, 20, 30, 40.

After `da_remove(arr, 2)`:
- Index 2 (was 20) is now 30.
- Index 3 (was 30) is now 40.
- Index 4 (was 40) is no longer "valid"; len is 4.

The bytes at index 4 still hold "40" (we didn't zero), but `da_get(arr, 4)` returns NULL because of bounds check.

---

## Special Case: Last Element

If `index == da->len - 1`, there's nothing to shift. Just decrement `len`:

```c
if (index < da->len - 1) {
    // shift
}
da->len--;
```

The `if` guards the shift. For removing the last element, we skip directly to the decrement.

---

## Performance

`da_remove` is O(N) in the worst case (removing the first element shifts all others). For removing the last element, it's O(1) (just decrement `len`).

If you need O(1) removal at any position, options:

- **Swap-remove**: replace the removed element with the last, decrement. Doesn't preserve order:

  ```c
  bool da_swap_remove(DynArray *da, size_t index) {
      if (index >= da->len) return false;
      if (index < da->len - 1) {
          memcpy((char *)da->data + index * da->elem_size,
                 (char *)da->data + (da->len - 1) * da->elem_size,
                 da->elem_size);
      }
      da->len--;
      return true;
  }
  ```

  O(1), but indices shuffle. Use when order doesn't matter.

- **Linked list**: O(1) removal anywhere, but O(N) access by index. Different tradeoff.

For our project: `da_remove` preserves order at O(N) cost. `da_swap_remove` is an additional option.

---

## Memory Consideration: No Shrinking

`da_remove` decrements `len` but doesn't reduce `cap`. The buffer stays large.

If the user removes many elements, the array has a lot of unused capacity. This is fine for performance (avoids future grows) but wastes memory.

Add a `da_shrink_to_fit` if needed:

```c
bool da_shrink_to_fit(DynArray *da) {
    if (da->len == 0) {
        free(da->data);
        da->data = NULL;
        da->cap = 0;
        return true;
    }
    void *tmp = realloc(da->data, da->len * da->elem_size);
    if (!tmp) return false;
    da->data = tmp;
    da->cap = da->len;
    return true;
}
```

Called by user after large removals. Doesn't happen automatically.

---

## Test

```c
int main(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 5; i++) {
        int v = i * 10;
        da_push(arr, &v);
    }
    
    printf("Before: ");
    for (size_t i = 0; i < da_len(arr); i++) {
        printf("%d ", *(int *)da_get(arr, i));
    }
    printf("\n");
    
    da_remove(arr, 2);
    
    printf("After remove at 2: ");
    for (size_t i = 0; i < da_len(arr); i++) {
        printf("%d ", *(int *)da_get(arr, i));
    }
    printf("\n");
    
    da_destroy(arr);
    return 0;
}
```

Output:

```
Before: 0 10 20 30 40
After remove at 2: 0 10 30 40
```

---

## Edge Cases

- **`da_remove(arr, 0)` on empty array**: returns false (index >= len).
- **`da_remove(arr, len - 1)` on last element**: no shift; just decrement.
- **Remove all elements one by one**: works correctly, ends with empty array.

---

## Exercises

**Exercise** — Implement `da_remove`. Test on the worked example.

**Exercise** — Implement `da_swap_remove`. Compare behavior to `da_remove` on the same input.

**Exercise** — Time `da_remove(arr, 0)` on an array of 10000 elements. Time `da_remove(arr, da_len(arr) - 1)`. Confirm the O(N) vs O(1) difference.

**Exercise** — Implement `da_shrink_to_fit`. Use after removing many elements. Verify the new cap matches the new len.

**Exercise** — Write code that removes every other element (using `da_remove`). Trace what happens.

---

Next: `05-type-safe-wrapper-macros.md` — adding type safety on top of the void-pointer interface.
