# Project: Pointer-Based Dynamic Array

## 06 — Testing and Sanitizing

A test suite for the dynamic array. Run under ASan to catch memory bugs.

---

## The Test Cases

```c
#include <assert.h>
#include "dyn_array.h"

void test_create_destroy(void) {
    DynArray *arr = da_create(sizeof(int));
    assert(arr != NULL);
    assert(da_len(arr) == 0);
    assert(da_cap(arr) == 0);
    da_destroy(arr);
}

void test_push_basic(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 1000; i++) {
        DA_PUSH(arr, int, i);
    }
    assert(da_len(arr) == 1000);
    for (int i = 0; i < 1000; i++) {
        assert(DA_GET(arr, int, i) == i);
    }
    da_destroy(arr);
}

void test_set(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 10; i++) DA_PUSH(arr, int, i);
    DA_SET(arr, int, 5, 999);
    assert(DA_GET(arr, int, 5) == 999);
    assert(DA_GET(arr, int, 4) == 4);    // unchanged
    da_destroy(arr);
}

void test_remove(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 5; i++) DA_PUSH(arr, int, i * 10);
    // arr: [0, 10, 20, 30, 40]
    da_remove(arr, 2);
    // arr: [0, 10, 30, 40]
    assert(da_len(arr) == 4);
    assert(DA_GET(arr, int, 2) == 30);
    assert(DA_GET(arr, int, 3) == 40);
    da_destroy(arr);
}

void test_remove_every_other(void) {
    DynArray *arr = da_create(sizeof(int));
    for (int i = 0; i < 10; i++) DA_PUSH(arr, int, i);
    // arr: 0,1,2,3,4,5,6,7,8,9
    // Remove every even-indexed: 0, 2, 4, 6, 8 — but indices shift each time.
    // Always remove index 0:
    //   After remove 0: arr: 1,2,3,4,5,6,7,8,9
    //   After remove 0: arr: 2,3,4,5,6,7,8,9
    //   etc.
    // Use a different pattern: remove index 0 5 times.
    for (int i = 0; i < 5; i++) da_remove(arr, 0);
    assert(da_len(arr) == 5);
    assert(DA_GET(arr, int, 0) == 5);
    da_destroy(arr);
}

void test_growth(void) {
    DynArray *arr = da_create(sizeof(int));
    size_t expected_cap = 0;
    for (int i = 0; i < 100; i++) {
        size_t prev_cap = da_cap(arr);
        DA_PUSH(arr, int, i);
        size_t new_cap = da_cap(arr);
        if (new_cap != prev_cap) {
            // grew
            if (prev_cap == 0) assert(new_cap == 8);
            else assert(new_cap == prev_cap * 2);
            expected_cap = new_cap;
        }
    }
    da_destroy(arr);
}

void test_bounds(void) {
    DynArray *arr = da_create(sizeof(int));
    DA_PUSH(arr, int, 42);
    assert(da_get(arr, 0) != NULL);
    assert(da_get(arr, 1) == NULL);    // out of range
    da_destroy(arr);
}

void test_struct_element(void) {
    struct Point { int x; int y; };
    DynArray *arr = da_create(sizeof(struct Point));
    struct Point p = {1, 2};
    da_push(arr, &p);
    p.x = 3; p.y = 4;
    da_push(arr, &p);
    
    struct Point *q0 = da_get(arr, 0);
    struct Point *q1 = da_get(arr, 1);
    assert(q0->x == 1 && q0->y == 2);
    assert(q1->x == 3 && q1->y == 4);
    
    da_destroy(arr);
}

int main(void) {
    test_create_destroy();
    test_push_basic();
    test_set();
    test_remove();
    test_remove_every_other();
    test_growth();
    test_bounds();
    test_struct_element();
    printf("All tests passed\n");
    return 0;
}
```

About 80 lines of tests. Each tests a specific behavior.

---

## Running Under ASan

```bash
gcc -fsanitize=address -fsanitize=undefined -g -O1 dyn_array.c tests.c -o tests
./tests
```

If everything works, output is:

```
All tests passed
```

If there's any memory bug, ASan reports it with a stack trace.

---

## A Use-After-Destroy Bug Test

```c
void test_use_after_destroy(void) {
    DynArray *arr = da_create(sizeof(int));
    DA_PUSH(arr, int, 42);
    int *p = da_get(arr, 0);
    da_destroy(arr);
    int x = *p;     // use-after-free (sort of)
    printf("%d\n", x);
}
```

After `da_destroy`, `arr` and its data buffer are freed. Reading `*p` is use-after-free.

ASan output:

```
==12345==ERROR: AddressSanitizer: heap-use-after-free on address ...
READ of size 4 at 0x... thread T0
    ...
freed by thread T0 here:
    #0 0x... in free
    #1 0x... in da_destroy
    #2 0x... in test_use_after_destroy
```

ASan pinpoints the bug.

---

## Stress Test

```c
void test_stress(void) {
    DynArray *arr = da_create(sizeof(int));
    
    // Push 1 million
    for (int i = 0; i < 1000000; i++) {
        DA_PUSH(arr, int, i);
    }
    
    // Verify all
    for (int i = 0; i < 1000000; i++) {
        assert(DA_GET(arr, int, i) == i);
    }
    
    // Remove half
    for (int i = 0; i < 500000; i++) {
        da_remove(arr, 0);
    }
    
    assert(da_len(arr) == 500000);
    assert(DA_GET(arr, int, 0) == 500000);
    
    da_destroy(arr);
}
```

This stress tests growth, indexing, and bulk removal.

The remove-loop is O(N²) (each `da_remove(arr, 0)` shifts everything). For 500,000 elements: ~12.5 × 10^10 operations. Probably takes ~minute. Replace with `da_remove(arr, da_len(arr) - 1)` for O(N).

---

## Testing With Valgrind

If ASan isn't available:

```bash
gcc -g -O0 dyn_array.c tests.c -o tests
valgrind ./tests
```

Valgrind catches similar bugs (use-after-free, leaks, uninitialized reads). Slower but doesn't require recompiling.

For our test suite, both ASan and Valgrind should pass without errors.

---

## What You Learned

After this project:

- `void *` and type erasure in C.
- `malloc`, `realloc`, `free` in a realistic library.
- Amortized O(1) push via doubling.
- `memcpy` and `memmove` for type-agnostic byte operations.
- Macro-based type-safe wrappers.
- Sanitizer-driven testing.

This dynamic array is a fundamental building block. With it, you can build hash tables (array of buckets), graph representations (array of edge lists), parser ASTs (array of children), and many other data structures.

---

## Verification Checklist

- [ ] Implementation compiles with `-Wall -Wextra -Werror`.
- [ ] All test cases pass.
- [ ] Runs cleanly under `-fsanitize=address,undefined`.
- [ ] Push/remove correctly maintain `len` and `cap`.
- [ ] Growth doubles capacity each time.
- [ ] Macros work for `int`, `double`, and a struct type.
- [ ] No memory leaks.

---

## Extensions

1. **Iterators**: a `da_iter_t` that walks the array.
2. **Map / filter / reduce**: higher-order functions using function pointers.
3. **Insert at index**: O(N), shifting right.
4. **Sort**: use `qsort` with a user-supplied comparator.
5. **Persistence**: save/load from a file.
6. **Thread safety**: mutex per array.

Each extension adds a feature, builds on the foundation.

---

## End of Series

You have completed all 10 stages and 6 projects.

**Stages**: bits and bytes → integer representation → floating point → memory model → pointers → arrays → structs → stack and function calls → heap and allocation → undefined behavior.

**Projects**: hex viewer, memory inspector, custom malloc, stack visualizer, struct layout analyzer, pointer-based dynamic array.

You should now have:

- A complete mental model of memory and data representation in C.
- Hands-on experience implementing low-level systems primitives.
- A toolbox of small utility programs you wrote yourself.
- The ability to read raw memory and predict the compiler's behavior.

The skills here generalize beyond C: they apply to any systems programming language (C++, Rust, Zig), to embedded systems, to operating systems, and to performance engineering.

What's next: pick a real C codebase you've always wondered about — `gdb`, `git`, `redis`, the Linux kernel — and read its source. You now have the foundation to understand it.

---

## Exercises

**Exercise** — Run the complete test suite under ASan. Confirm "All tests passed."

**Exercise** — Write the use-after-destroy test deliberately. Verify ASan catches it.

**Exercise** — Add a feature of your choice (iterator, sort, etc.). Test it.

**Exercise** — Use your `DynArray` to build a simple data structure (queue, priority queue, hash table). Compare your code to a textbook implementation.

**Exercise** — Pick a real-world C library and identify whether it uses dynamic arrays internally. (Almost any nontrivial C codebase does.)

---

END OF SERIES.
