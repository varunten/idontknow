# 5.00 — Arrays as Contiguous Memory

## The Problem This File Solves

An array in C is a sequence of elements of the same type, stored in contiguous memory. The compiler chooses one address; the elements sit one after another at offsets determined by the element size. This file establishes the memory layout, the `sizeof` of arrays, and the foundation for the pointer-arithmetic interpretation that follows.

---

## The Memory Layout

```c
int arr[5] = {10, 20, 30, 40, 50};
```

Five 4-byte integers, contiguously placed in memory. If `&arr[0] == 0x1000`:

```
Address    Bytes (little-endian)        Element
0x1000     0A 00 00 00                   arr[0] = 10
0x1004     14 00 00 00                   arr[1] = 20
0x1008     1E 00 00 00                   arr[2] = 30
0x100C     28 00 00 00                   arr[3] = 40
0x1010     32 00 00 00                   arr[4] = 50
```

The elements occupy `5 × sizeof(int) = 20` bytes total. They are *contiguous* — there is no gap between them. Element `i` is at offset `i × sizeof(int)` from the start.

This contiguity is the defining property of arrays. It's what makes pointer arithmetic work (Stage 5.01), what makes `memcpy` valid on arrays, and what makes arrays the simplest data structure for sequentially-accessed data.

---

## `sizeof` on an Array

```c
int arr[5];
sizeof(arr);          // 20 (= 5 × sizeof(int))
sizeof(arr[0]);       // 4 (= sizeof(int))
sizeof(arr) / sizeof(arr[0]);   // 5 (the element count)
```

`sizeof(arr)` returns the total size in bytes of the entire array, not the number of elements. To get the element count, divide by the size of one element.

This is a frequent C idiom:

```c
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))

int arr[10];
for (int i = 0; i < ARRAY_LEN(arr); i++) { ... }
```

Be careful: this only works on **actual arrays in scope**. Once an array decays to a pointer (passed to a function), `sizeof(ptr)` gives pointer size, not array size. Stage 5.02 explains decay.

---

## Array Declaration Syntax

```c
int arr[5];              // 5 ints, uninitialized (garbage if local; zeros if global/static)
int arr[5] = {1, 2, 3, 4, 5};   // initialized
int arr[5] = {1, 2};     // {1, 2, 0, 0, 0} — remaining elements zero-initialized
int arr[] = {1, 2, 3};   // size inferred: arr is int[3]
int arr[10] = {0};       // all zeros — short-hand for full zero-init
```

Once declared, the size is fixed at compile time. C99 added **variable-length arrays (VLA)** that allow a runtime size:

```c
void f(int n) {
    int arr[n];     // VLA: size determined at runtime
    ...
}
```

VLAs are placed on the stack and disappear at function return. They are useful for small temporary arrays but dangerous: a large `n` overflows the stack. **VLAs were made optional in C11**; many style guides (and MSVC) disallow them. Prefer `malloc` for dynamic-size arrays.

---

## Where Arrays Live

The segment depends on how the array is declared:

| Declaration                  | Segment           |
|------------------------------|-------------------|
| `int arr[5];` (global)       | BSS (zero-init)   |
| `int arr[5] = {1,2,3,4,5};` (global) | Data       |
| `int arr[5];` (local, in a function) | Stack     |
| `int *arr = malloc(5 * sizeof(int));` | Heap (the elements; the pointer `arr` is on the stack) |
| `static int arr[5];` (local) | BSS               |

The address layout we've drawn applies to any of them — the segment only changes the *base address*, not the structure.

---

## Multidimensional Arrays

```c
int m[3][4];     // 3 rows of 4 ints each
```

Total size: `3 × 4 × 4 = 48` bytes. Stored in **row-major order**: all of row 0, then all of row 1, then all of row 2.

```
Address    Element
0x1000     m[0][0]
0x1004     m[0][1]
0x1008     m[0][2]
0x100C     m[0][3]
0x1010     m[1][0]
0x1014     m[1][1]
...
0x102C     m[2][3]
```

The element `m[r][c]` is at offset `(r * 4 + c) * sizeof(int)` from the start. We will see this in detail in Stage 5.04.

---

## Accessing Elements

```c
arr[0]   // first element
arr[1]   // second
arr[i]   // generic: ith element, indexed from 0
```

The bracket syntax `arr[i]` is **defined** in C as `*(arr + i)` — pointer arithmetic. This means `arr[i]` and `i[arr]` are both legal and equivalent:

```c
arr[3];     // *(arr + 3)
3[arr];     // *(3 + arr) — same thing
```

The latter is a curiosity that no real code uses. But it shows that the `[]` operator is symmetric: `a[b]` is just `*(a + b)` where one operand is a pointer and the other is an integer.

We cover this in `01-array-indexing-as-pointer-arithmetic.md`.

---

## Bounds Checking: There Isn't Any

C does not check array bounds. The compiler trusts you:

```c
int arr[5];
arr[10] = 0;     // writes past the end; corrupts adjacent memory
arr[-1] = 0;     // writes before the start
arr[1000000] = 0;   // writes wildly far away
```

All three compile without warning (in most compilers). At runtime, the write happens — to whatever happens to be at that address. The behavior depends on the surrounding memory layout: it may corrupt a local variable, or a return address (Stage 7), or someone else's allocation.

This is a leading source of security vulnerabilities ("buffer overflows"). It is also a major source of mundane bugs.

C trades bounds-checking for performance: every modern language has bounds-checked arrays (Java, Rust, Python), and the runtime cost is one comparison per access. C's omission of this check is a deliberate design choice, dating to a time when CPU cycles mattered more than developer productivity.

**Use sanitizers** (Stage 4.11) to catch out-of-bounds access in development. ASan inserts redzones around stack and heap arrays and reports out-of-bounds access immediately.

---

## Worked Example: Sum of an Array

```c
#include <stdio.h>

int main(void) {
    int arr[5] = {10, 20, 30, 40, 50};
    int sum = 0;
    size_t n = sizeof(arr) / sizeof(arr[0]);
    for (size_t i = 0; i < n; i++) {
        sum += arr[i];
    }
    printf("sum = %d\n", sum);
    return 0;
}
```

Output: `sum = 150`.

The loop accesses `arr[0]` through `arr[4]`. Each access reads 4 bytes from the corresponding address. The contiguous layout makes the cache-friendly: the CPU prefetches subsequent elements while you're processing earlier ones.

This is the foundation pattern for any array operation. Variants for vectors, matrices, image processing, all share the same structure.

---

## A Note on Array Initialization

```c
int arr[5] = {0};      // {0, 0, 0, 0, 0}
int arr[5] = {1};      // {1, 0, 0, 0, 0} — unspecified elements become 0
int arr[5] = {[2] = 9}; // designated initializer (C99): {0, 0, 9, 0, 0}
int arr[5];             // local: garbage; global/static: zeros
```

C99 designated initializers let you initialize specific elements:

```c
int arr[10] = {[0] = 1, [5] = 99, [9] = -1};
// arr = {1, 0, 0, 0, 0, 99, 0, 0, 0, -1}
```

Useful for sparse initialization.

---

## Exercises

**Exercise 5.0.1** — Declare `double arr[8]` and predict each value:

```
sizeof(arr)
sizeof(arr[0])
sizeof(arr) / sizeof(arr[0])
&arr[3] - &arr[0]    (ptrdiff_t)
```

**Exercise 5.0.2** — Initialize an array of 100 integers to zero. Show three different ways (`= {0}`, `memset`, loop). Verify each produces the same result.

**Exercise 5.0.3** — Define `ARRAY_LEN(a)` as a macro. Use it to write a `print_array(int *arr, size_t n)` function. Why must you pass `n` to the function explicitly, instead of computing it inside the function?

**Exercise 5.0.4** — Write a 4x4 matrix initialized with the identity matrix using a C99 designated initializer. Verify by printing all 16 elements.

**Exercise 5.0.5** — A program declares `int arr[10]` and writes `arr[10] = 0;`. What is the bug? What might happen at runtime? Run it under ASan and observe.

---

Next: `01-array-indexing-as-pointer-arithmetic.md` — the equivalence `arr[i] == *(arr + i)` in detail.
