# 5.03 — Arrays Are Not Pointers

## The Problem This File Solves

Arrays decay to pointers in most contexts, and `arr[i]` works on both. This leads to the common belief that arrays *are* pointers. They are not. They are different types, with different `sizeof`, different `&` results, and different storage. This file pinpoints the differences and explains why they matter.

---

## `sizeof` Distinguishes Them

```c
int arr[5];
int *p = arr;
sizeof(arr);     // 20 (array of 5 ints)
sizeof(p);       // 8  (pointer on x86-64)
```

If arrays were pointers, both would yield the pointer size. They don't. The array's type is "array of 5 int," which has a definite size; the pointer's type is "pointer to int," which has the pointer's size.

This is the definitive proof that arrays and pointers are different types.

---

## `&arr` Differs From `&arr[0]`

```c
int arr[5];
&arr[0];   // type: int *           — pointer to int
&arr;       // type: int (*)[5]     — pointer to array of 5 int
```

Numerically, both have the same address. But the *types* are different, and pointer arithmetic behaves differently:

```c
int *p = &arr[0];
p + 1;             // advances by sizeof(int) = 4 bytes

int (*q)[5] = &arr;
q + 1;             // advances by sizeof(int[5]) = 20 bytes
```

`q + 1` skips the entire array. This is how a pointer-to-array iterates over arrays of arrays:

```c
int matrix[3][4];
int (*row)[4] = matrix;        // row is "pointer to array of 4 int"
row + 1;                        // advances by 16 bytes (one row)
*(row + 1);                     // dereferences to get the second row (an array)
*(row + 1)[2];                  // gets matrix[1][2]
```

If `&arr` had type `int **`, this wouldn't work — you'd lose the row size information.

---

## Arrays Cannot Be Reassigned

```c
int arr[5];
int other[5];
arr = other;       // ERROR: arrays are not assignable
```

This is a compile error. An array is a fixed-location collection; you cannot "rebind" it to another array. To copy, use `memcpy`:

```c
memcpy(arr, other, sizeof(arr));
```

Pointers, in contrast, can be reassigned freely:

```c
int *p = arr;
p = other;         // OK: pointer reassignment
```

This is one of the most fundamental differences: an array is a place; a pointer is a value.

---

## Arrays Are Declared, Pointers Are Allocated

```c
int arr[5];                    // 20 bytes allocated to arr
int *p = malloc(5 * sizeof(int));   // 20 bytes allocated to a heap region; p (8 bytes) points to it
```

The first form allocates exactly 20 bytes for the array; the storage and the array are inseparable. The second form allocates the storage separately and stores its address in `p`.

After:

- The array is on the stack (if local) or BSS/data (if global). The 20 bytes are *named* `arr`.
- The heap allocation is on the heap; `p` is on the stack (if local) and holds the heap address.

If you do `p[3] = 99` in either form, the result is "store 99 at the address pointed to by p, offset by 3 elements." But the location storage is different.

---

## When the Distinction Matters in Practice

Consider this innocuous-looking pattern:

```c
char buf[100];
char *str = buf;
sizeof(buf);    // 100
sizeof(str);    // 8 (pointer size)
```

If you later write code that "computes the array size":

```c
size_t len = sizeof(buf);     // OK while buf is in scope as an array
size_t len_via_pointer = sizeof(str);   // WRONG: gives pointer size
```

If you pass `buf` to a function:

```c
void process(char *s) {
    sizeof(s);    // 8 — pointer size; the array became a pointer at the call site
}
```

Inside `process`, you cannot know the array's size. This is the practical consequence of decay: **arrays lose their size information when passed**.

The C convention: always pass arrays and their lengths together.

```c
void process(char *s, size_t len) { ... }
```

---

## The `&arr + 1` Trick for Array End

```c
int arr[5];
int *end = &arr[5];           // one past the end — valid
int *end_via_ptr = arr + 5;    // same thing
int *end_via_amp = (int *)(&arr + 1);   // also same, by way of "pointer to whole array"
```

The third form leverages the array type: `&arr + 1` (a `int (*)[5]`) advances by `sizeof(int[5]) = 20` bytes, landing exactly one past the end of `arr`. Casting back to `int *` gives the same "one past the end" pointer.

This is a niche trick. Most code uses `arr + n` directly.

---

## Multidimensional Arrays Are Not Arrays of Pointers

A common confusion:

```c
int matrix[3][4];       // 3 rows × 4 cols, all contiguous: 48 bytes
int *arr_ptrs[3];        // 3 pointers; the data they point to could be anywhere
```

`matrix` is a single contiguous 48-byte block. `arr_ptrs` is 3 pointers (24 bytes), each potentially pointing to a separately-allocated array of ints.

To use `matrix[r][c]`, the compiler computes the address as `&matrix[0][0] + r × 4 + c` — pure arithmetic.

To use `arr_ptrs[r][c]`, the compiler first dereferences `arr_ptrs[r]` to get a row pointer, then offsets by `c`. Two memory accesses, plus whatever indirection the rows came from.

The performance can differ significantly. `matrix` is cache-friendly (contiguous); `arr_ptrs` requires chasing pointers to disjoint memory.

The two are *not* interchangeable when passed to functions:

```c
void f1(int m[3][4]);     // accepts a real 2D array; m is "pointer to array of 4 int"
void f2(int **m);         // accepts an array of pointers
```

Trying to pass `matrix` to `f2` is a type error (and would be wrong even if you cast). `matrix` is not an array of pointers; it's an array of arrays.

---

## A Source of String-Handling Bugs

```c
char *s = "hello";      // s is a pointer; "hello" is in read-only memory
char a[] = "hello";      // a is a 6-byte array, initialized from the string literal
                          // a is a writable, mutable copy on the stack

s[0] = 'H';              // UB — modifying read-only memory
a[0] = 'H';              // OK
```

`char *s = "hello"` makes `s` point to a string literal in the text segment. `char a[] = "hello"` creates an array on the stack initialized from the literal — `a` is a separate, mutable copy.

The two declarations look similar; the storage is different.

For function parameters:

```c
void f(char s[]);   // equivalent to char *s — caller passes a pointer
void g(char s[10]); // equivalent to char *s — the [10] is documentation
```

Inside `f` or `g`, `s` is a pointer. You can write `s[i] = ...` if the caller passed a writable buffer. You cannot rely on `sizeof(s)` to give the array size.

---

## Summary Table

| Property                  | Array                  | Pointer                 |
|---------------------------|-------------------------|-------------------------|
| `sizeof`                  | Total bytes            | Pointer width (8 on x86-64) |
| Type                      | `T[N]`                 | `T *`                   |
| Can be assigned?          | No                      | Yes                     |
| `&` produces              | `T (*)[N]`             | `T **`                  |
| Storage                   | Inline (stack/data/BSS)| Holds an address (typically to heap/stack/data) |
| Decays?                   | Yes, in most contexts  | No (already a pointer)  |
| `+ 1` advances by         | (n/a — decays to pointer first) | `sizeof(T)`     |

---

## Exercises

**Exercise 5.3.1** — For `int arr[5]`:

```
sizeof(arr)
sizeof(&arr)
sizeof(arr + 0)
sizeof(&arr[0])
sizeof(*&arr)
```

Predict each and verify.

**Exercise 5.3.2** — Declare `int arr[5] = {1,2,3,4,5}`. Print:

```
arr (as %p)
&arr[0] (as %p)
&arr (as %p)
arr + 1 (as %p)
&arr + 1 (as %p)
```

Identify which are equal and which differ. Why does `&arr + 1` differ from `arr + 1`?

**Exercise 5.3.3** — Show by example that `int arr[5]; arr = some_other_array;` is a compile error. Show how to copy `other` into `arr` using `memcpy`.

**Exercise 5.3.4** — Why is the following declaration possibly misleading?

```c
void f(int arr[5]) { sizeof(arr); }
```

Inside `f`, what is `sizeof(arr)`? What was the compiler's actual signature?

**Exercise 5.3.5** — Construct a 3x4 array using both forms:

```c
int matrix[3][4];               // contiguous 2D array
int *rows[3];                   // array of pointers, each malloc'd
```

Initialize each, access `[1][2]`, and discuss the differences in memory layout and performance.

---

Next: `04-multidimensional-arrays.md` — the row-major layout of 2D and N-D arrays and how to navigate them.
