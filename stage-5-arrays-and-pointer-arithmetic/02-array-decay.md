# 5.02 — Array Decay

## The Problem This File Solves

In most expression contexts, an array name **decays** to a pointer to its first element. This is the rule that makes `arr[i] == *(arr + i)` work. It also has surprising consequences: when an array is passed to a function, the size information is lost. This file explains the rule, the exceptions, and the practical implications.

---

## The Decay Rule

In most contexts, an expression of type "array of `T`" is implicitly converted to "pointer to `T`," with the value being the address of the first element.

```c
int arr[5];
int *p = arr;    // arr decays: arr → &arr[0]
```

This is the **array-to-pointer decay** (sometimes called the "array-pointer rule"). It happens automatically — the compiler inserts the conversion.

After decay, the value is `&arr[0]`, with type `int *`. The original "array of 5 int" type is gone in this expression.

---

## When Decay Happens

Decay occurs in nearly every expression context:

- **Assignment to a pointer**: `int *p = arr` — decay.
- **Passing to a function**: `f(arr)` — decay.
- **Arithmetic**: `arr + 1` — decay (since arithmetic is on pointers).
- **Comparison**: `arr == p` — decay.
- **Subscript**: `arr[i]` — decay (the `arr` is converted to a pointer before adding `i`).
- **Most other contexts** — decay.

After decay, you have a pointer. All operations are on the pointer, not on the array.

---

## When Decay Does NOT Happen

Three specific contexts preserve the array type:

### 1. `sizeof(arr)`

```c
int arr[5];
sizeof(arr);     // 20 — sizeof the entire array, not the pointer
```

`sizeof` is a compile-time operator that knows the type. It does not trigger decay. So `sizeof(arr)` is `5 × sizeof(int) = 20`, not `sizeof(int *) = 8`.

### 2. `&arr`

```c
int arr[5];
int (*p)[5] = &arr;     // &arr has type "pointer to array of 5 int," not "pointer to int"
```

The `&` operator on an array does not trigger decay. The type of `&arr` is "pointer to array of 5 int" (`int (*)[5]`), with the same address as `&arr[0]` but a different type. Pointer arithmetic on `&arr` advances by `sizeof(int[5]) = 20` bytes, not by 4.

Most code uses `arr` (which decays) rather than `&arr` (which doesn't). The exception is when you need a "pointer to array" — useful for 2D arrays as function parameters.

### 3. String Literals in `_Alignof` and Some Cases

A string literal is technically an array of `char`. `_Alignof("hello")` and a few similar contexts don't decay. Rare; skip in everyday code.

---

## The Practical Consequence: Functions

When you pass an array to a function, the array decays to a pointer:

```c
void process(int arr[5]) {   // looks like an array...
    sizeof(arr);              // ...but sizeof(arr) is sizeof(int *) = 8, not 20
}
```

Inside the function, `arr` has been decayed to `int *`. The `[5]` in the declaration is purely decorative — the compiler treats this signature identically to:

```c
void process(int *arr) {
    sizeof(arr);              // 8
}
```

Inside `process`, you have a pointer. You cannot recover the original array's size — the size information was destroyed by decay at the call site.

This is why C functions that take arrays must also take the length:

```c
void process(int *arr, size_t n);

int arr[5];
process(arr, sizeof(arr) / sizeof(arr[0]));   // pass length explicitly
```

The caller computes `sizeof` while the array is still in scope (before decay). The function receives both the pointer and the length.

> **[COMMON MISTAKE]**
>
> Writing `void process(int arr[5])` and assuming the compiler enforces "exactly 5 elements" or that `sizeof(arr)` gives 20 inside the function. Neither is true. The compiler silently rewrites the signature to `int *arr`. The `[5]` is documentation, nothing more.

---

## Worked Example

```c
#include <stdio.h>
#include <stddef.h>

void show(int arr[5]) {
    printf("Inside show: sizeof(arr) = %zu\n", sizeof(arr));
}

int main(void) {
    int arr[5] = {10, 20, 30, 40, 50};
    printf("In main: sizeof(arr) = %zu\n", sizeof(arr));
    show(arr);
    return 0;
}
```

Output (on x86-64):

```
In main: sizeof(arr) = 20
Inside show: sizeof(arr) = 8
```

In `main`, `sizeof(arr)` is the array's total size (20). When `arr` is passed to `show`, it decays to a pointer; inside `show`, `sizeof(arr)` is the size of an `int *` (8 bytes).

---

## A Subtle Case: Two-Dimensional Arrays in Functions

```c
void process(int m[3][4]) {
    // m has type int (*)[4] inside the function — pointer to "array of 4 int"
    m[2][3] = 99;     // works
}

int main(void) {
    int matrix[3][4];
    process(matrix);
    return 0;
}
```

A 2D array `int m[3][4]` decays to `int (*)[4]` — a pointer to "array of 4 int." The outer dimension (3) is lost (since the array decays); the inner dimension (4) is preserved (since it's part of the type of each element).

This is why 2D arrays in functions are typically declared with the **inner** dimensions but not the outer:

```c
void process(int m[][4], size_t rows);   // outer dim omitted, inner dim required
void process(int (*m)[4], size_t rows);  // equivalent
```

The compiler needs the inner dimension to know how to scale `m + r` (advance by `r × sizeof(int[4])`).

For truly dynamic 2D arrays (where neither dimension is known at compile time), you need either an array of pointers or manual offset calculation:

```c
// 1. Manual offset calculation
void process(int *m, size_t rows, size_t cols) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            m[r * cols + c] = ...;     // explicit indexing
        }
    }
}

// 2. Array of pointers
void process(int **m, size_t rows, size_t cols) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            m[r][c] = ...;     // each row is a separate allocation
        }
    }
}
```

The first is more cache-friendly (one contiguous block); the second allows rows of different sizes ("jagged arrays"). Trade-offs depend on use case.

---

## Decay Loses Type Information

Decay destroys not just the size but the type's identity:

```c
int arr[5];
int (*p)[5] = &arr;     // p has type "pointer to array of 5 int"
int *q = arr;            // q has type "pointer to int" — array type is gone

p == q;                  // numeric values equal, but types incompatible (would need a cast)
```

Both `p` and `q` numerically point to the same address. But their types differ: `p + 1` advances by 20 bytes; `q + 1` advances by 4 bytes. The semantics of arithmetic are different.

This is the foundation for the next file's discussion of how arrays and pointers are *not* identical despite their related syntax.

---

## The Decay Idiom: `int *p = arr;`

The most common use of decay is implicit, but you can write it explicitly:

```c
int arr[5];
int *p = arr;       // explicit pointer to the first element
```

`p` now holds the address of `arr[0]`. You can use `p[i]` exactly like `arr[i]`. The only difference: `sizeof(p) == 8` and `sizeof(arr) == 20`.

This pattern is useful when you want a pointer variable you can modify (`p++` to advance) while `arr` stays anchored at the array's base.

---

## Decay Is Implicit, but Some Contexts Are Tricky

Recall the function-pointer decay (Stage 4.09): function names decay to function pointers. The combined rules can produce surprises:

```c
void f(void);
void (*fp)(void) = f;        // f decays to function pointer
void (*fp2)(void) = &f;      // &f is also a function pointer (no decay needed)
fp == fp2;                    // true
```

Function names always decay; you cannot have an "array of functions" in C.

For arrays, the decay is contextual. For function pointers, it's nearly always implicit. The behavior is uniform: both are "the address of the underlying entity, used as a pointer."

---

## Exercises

**Exercise 5.2.1** — Predict the output:

```c
int arr[10];
printf("%zu\n", sizeof(arr));
printf("%zu\n", sizeof(arr + 0));
printf("%zu\n", sizeof(&arr));
printf("%zu\n", sizeof(&arr[0]));
```

State which results show the array size and which show a pointer size.

**Exercise 5.2.2** — Inside a function `void f(int arr[100])`, what does `sizeof(arr)` return? Why? Rewrite the function so the caller passes the length and use it for iteration.

**Exercise 5.2.3** — Why is `&arr + 1` different from `&arr[0] + 1` numerically? Compute the byte offset of each for `int arr[5]` with `&arr[0] = 0x1000`.

**Exercise 5.2.4** — Write a function that takes a `int (*m)[4]` (pointer to array of 4 int) and uses it. Compare to a function taking `int **m`. What's the difference at the call site?

**Exercise 5.2.5** — Implement `ARRAY_LEN(a)` as a macro and use it on an array. Then call it on a pointer (after array decay or after `malloc`). Predict the result for each case. Verify.

---

Next: `03-arrays-are-not-pointers.md` — the differences that survive decay, and the practical implications.
