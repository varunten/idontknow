# Project: Pointer-Based Dynamic Array

## 02 — Push and Growth

Implement `da_push`. Grow the buffer with doubling when full.

---

## The Push

```c
bool da_push(DynArray *da, const void *elem) {
    // Grow if needed
    if (da->len >= da->cap) {
        size_t new_cap = da->cap == 0 ? 8 : da->cap * 2;
        void *tmp = realloc(da->data, new_cap * da->elem_size);
        if (!tmp) return false;     // allocation failed; original buffer still valid
        da->data = tmp;
        da->cap = new_cap;
    }
    
    // Copy the element into the next slot
    void *dest = (char *)da->data + da->len * da->elem_size;
    memcpy(dest, elem, da->elem_size);
    da->len++;
    return true;
}
```

Two phases:
1. **Grow**: if full, `realloc` to a larger buffer. Use a temporary to handle the failure case.
2. **Copy**: `memcpy` the new element into the next slot. Increment `len`.

The temporary pattern (`tmp = realloc(...); if (tmp) ...`) avoids the classic "lose the original pointer" leak (Stage 8.08).

---

## The Growth Strategy

```c
new_cap = (cap == 0) ? 8 : cap * 2;
```

Empty array: start with 8.
Non-empty: double.

This gives amortized O(1) push. The total work to push N elements is O(N) (geometric series sums to 2N copy operations).

For the user: pushing one element at a time is efficient, even for millions of elements.

---

## Address Calculation

```c
void *dest = (char *)da->data + da->len * da->elem_size;
```

We cast `data` (void *) to `char *` to do byte-level arithmetic, then add `len * elem_size` to find the next slot. The result is a `void *` (after implicit conversion) pointing to the new element's bytes.

`memcpy` then copies `elem_size` bytes from `elem` into `dest`. The bytes of `elem` are now in the array at index `len`.

---

## A Worked Push Sequence

```c
DynArray *arr = da_create(sizeof(int));

int v = 10;
da_push(arr, &v);    // arr = [10], len=1, cap=8

v = 20;
da_push(arr, &v);    // arr = [10, 20], len=2, cap=8

// ... push 6 more ...

v = 100;
da_push(arr, &v);    // arr = [10, ..., 100], len=9, cap=16 (doubled)
```

The first push triggers a grow to capacity 8 (since cap was 0). Pushes 2-8 fit without growing. Push 9 triggers another grow to 16.

---

## Test

```c
int main(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 20; i++) {
        int v = i * 10;
        da_push(arr, &v);
    }
    printf("After 20 pushes: len=%zu, cap=%zu\n", da_len(arr), da_cap(arr));
    da_destroy(arr);
    return 0;
}
```

Output:

```
After 20 pushes: len=20, cap=32
```

20 elements; capacity rounded up to 32 (the next power of 2 above 20).

Pushes that triggered grow: at len=0 (grow to 8), len=8 (grow to 16), len=16 (grow to 32). Three grows for 20 pushes; the rest are O(1).

---

## Why Doubling Is Amortized O(1)

For each push that grows: we copy all `len` elements to the new buffer. Cost = `len`.

Pushes 0–7: no growth.
Push 8: grow, copy 8.
Pushes 9–15: no growth.
Push 16: grow, copy 16.
Pushes 17–31: no growth.
Push 32: grow, copy 32.
...

Total copies after N pushes: 8 + 16 + 32 + ... + N/2 + N ≈ 2N. So amortized cost per push: ~2 copies = O(1).

If we grew by 1 each time (capacity += 1), every push would copy all previous elements: O(N²) total. Doubling is the right amortization.

A growth factor of 1.5 (instead of 2): slightly more reallocations but better worst-case memory waste. Some implementations use 1.5; others use 2. Both are amortized O(1).

---

## Edge Cases

- **`da_push(da, NULL)`**: undefined behavior (we don't check). The caller must pass a valid pointer.
- **`elem` points into the array itself**: also UB. `memcpy` may read from a partially-overwritten source. We don't try to handle this.
- **Allocation failure**: `realloc` returns NULL; we return false and leave `da` unchanged. The caller knows to retry or report.

---

## Robustness

For production:

- Check for `elem_size == 0` (would cause divide-by-zero or unusual behavior).
- Check for `len overflow` (very unlikely on 64-bit but possible).
- Handle `realloc` returning NULL gracefully.

For learning: the simpler version above is fine.

---

## Exercises

**Exercise** — Implement `da_push`. Test by pushing 100 ints, then check `len` and `cap`.

**Exercise** — Demonstrate the growth strategy: push 100 ints, print `len` and `cap` after each push. Identify the powers of 2.

**Exercise** — Implement with a growth factor of 1.5 (capacity = (current * 3) / 2). Compare memory waste vs the doubling version.

**Exercise** — Demonstrate the realloc-leak bug: temporarily make `realloc` always fail (by setting RLIMIT_AS very low). Verify `da_push` doesn't lose the original buffer.

**Exercise** — Write a benchmark: push 1 million ints. Time it. Compare to a `std::vector<int>` in C++ if you have it.

---

Next: `03-get-and-set.md` — accessing elements by index.
