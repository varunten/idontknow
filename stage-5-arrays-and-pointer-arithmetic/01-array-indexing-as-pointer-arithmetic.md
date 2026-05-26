# 5.01 — Array Indexing as Pointer Arithmetic

## The Problem This File Solves

In C, `arr[i]` is **defined** as `*(arr + i)`. The bracket syntax is sugar over pointer arithmetic. This is not a coincidence or a convenience; it is the language's definition. Understanding this identity clarifies many otherwise-mysterious behaviors of arrays and pointers in C, and it is the basis for the array/pointer decay rule (next file).

---

## The Definition

C17 §6.5.2.1p2:

> The definition of the subscript operator `[]` is that `E1[E2]` is identical to `(*((E1)+(E2)))`.

So:

```c
arr[i]   ≡   *(arr + i)
```

Both expressions:

1. Take `arr` (a pointer or array name; the latter decays to a pointer — Stage 5.02).
2. Add `i` to it. This is pointer arithmetic — advances by `i × sizeof(*arr)` bytes.
3. Dereference the resulting pointer.

The compiler emits identical code for the two forms.

---

## Symmetry: `i[arr]` Is Also Legal

Because `+` is commutative, `arr + i` is the same as `i + arr`, and the definition gives `i[arr] == *(i + arr) == *(arr + i) == arr[i]`. Yes, you can write:

```c
int arr[5] = {1, 2, 3, 4, 5};
int x = 3[arr];     // legal: equivalent to arr[3]
```

This is a curiosity of the language definition, not a recommendation. Real code always writes `arr[3]`. But knowing that `3[arr]` is legal helps you internalize the symmetric nature of the operator.

---

## Worked Example

```c
int arr[5] = {10, 20, 30, 40, 50};
int x = arr[2];     // x = 30
```

The compiler translates this to:

1. `arr` decays to a pointer to `arr[0]` (Stage 5.02). Value: the address of the first element. Suppose it's `0x1000`.
2. Compute `arr + 2`. Pointer arithmetic: `0x1000 + 2 × sizeof(int) = 0x1000 + 8 = 0x1008`.
3. Dereference `*(0x1008)`. Read 4 bytes (since this is an `int *`). Get `30`.
4. Assign `30` to `x`.

The emitted assembly:

```
mov eax, [arr + 8]    ; on x86-64 with the array on the stack
```

A single load instruction. The "subscript" is just an address calculation done at compile time.

---

## Multi-Dimensional Arrays

The identity extends to multi-dimensional arrays:

```c
int m[3][4];
m[r][c]   ≡   *(*(m + r) + c)
```

Step by step:

1. `m` is an array of "array of 4 int." It decays to a pointer to its first row: `int (*)[4]`.
2. `m + r` advances by `r × sizeof(int[4]) = r × 16` bytes — moves to the rth row.
3. `*(m + r)` dereferences: now we have an array of 4 int, which decays to `int *` pointing to the rth row's first element.
4. `*(m + r) + c` advances by `c × sizeof(int) = 4c` bytes — moves to the cth element of the rth row.
5. `*(*(m + r) + c)` dereferences: yields the int at row r, column c.

Equivalent: `*((int *)m + r * 4 + c)`. The address calculation is `base + (r × cols + c) × sizeof(int)`.

We will see the byte-level layout in `04-multidimensional-arrays.md`.

---

## A Useful Mental Model

When you see `arr[i]`, mentally translate to:

> "Go `i` elements past `arr`, and read what's there."

This makes several non-obvious things clear:

- `arr[i]` and `(arr+i)[0]` are the same — both go to position `i` and read.
- `arr[i + j]` is `*(arr + i + j)` — adding indices is the same as adding offsets in two steps.
- `(arr + 2)[3]` is `arr[5]` — you can offset the pointer and then subscript.
- `arr[-1]` is `*(arr - 1)` — legal syntactically, but UB if you go before the start of the array.

Once you internalize the `*(arr + i)` identity, much of the array/pointer interaction becomes mechanical.

---

## The Subscript Is Not Bounds-Checked

Recall from the previous file: C does not check bounds. The pointer arithmetic produces an address; the dereference reads from that address. If the address is outside the array, the dereference reads whatever happens to be there.

```c
int arr[5];
int x = arr[100];     // computes &arr[100] = arr + 400 bytes; reads from there
```

`arr + 100` advances 400 bytes past `arr`. Whatever bytes happen to be at that address are read as an int. The program continues with garbage data, or crashes, or works "fine" if the address happens to be mapped and benign.

ASan catches this immediately. Without ASan, the bug may hide for years.

---

## When `arr` Is a Pointer

If `arr` is declared as a pointer (e.g., `int *arr = malloc(...)`), the same identity applies:

```c
int *arr = malloc(5 * sizeof(int));
arr[2] = 30;          // *(arr + 2) = 30; writes 4 bytes at arr + 8
```

There is no distinction between "array indexing on an array" and "array indexing on a pointer." The subscript operator is defined purely in terms of pointer arithmetic. Whether the pointer came from a `malloc` or from an array decay, the indexing works the same.

This is why C arrays and pointers are *related*: the same `arr[i]` syntax works on both. But they are not *identical* (`sizeof` differs, `&arr` differs in type, etc.). We cover this in `03-arrays-are-not-pointers.md`.

---

## The Type of `arr + i`

```c
int arr[5];
arr + 0     // type: int *
arr + 2     // type: int *
```

`arr` decays to `int *`, and adding an integer keeps it `int *`. Pointer arithmetic preserves the type.

For `int m[3][4]`:

```c
m + 0    // type: int (*)[4] — pointer to array of 4 ints
m + 1    // type: int (*)[4]
*(m + 0) // type: int[4] (which decays to int * in most contexts)
```

The type of `m` is "array of 3 arrays of 4 int." In an expression, it decays to "pointer to array of 4 int." Subscripting once gives "array of 4 int" (which decays). Subscripting again gives "int."

---

## Idiomatic Patterns

### Linear Scan

```c
for (size_t i = 0; i < n; i++) {
    if (arr[i] == target) return i;
}
```

### Sum

```c
int sum = 0;
for (size_t i = 0; i < n; i++) {
    sum += arr[i];
}
```

### Reverse

```c
for (size_t i = 0; i < n / 2; i++) {
    int tmp = arr[i];
    arr[i] = arr[n - 1 - i];
    arr[n - 1 - i] = tmp;
}
```

All these use `arr[i]` directly. The pointer-arithmetic interpretation is invisible — the compiler does it. We will see in `05-pointer-based-array-traversal.md` how to write the same loops using explicit pointer arithmetic.

---

## Exercises

**Exercise 5.1.1** — Given `int arr[10] = {0, 1, 2, ..., 9}`, predict the value of each expression:

```
arr[3]
*(arr + 3)
3[arr]
arr[arr[2]]
*(arr + arr[5])
```

**Exercise 5.1.2** — Write `arr[2] = 99` using only pointer arithmetic syntax (no `[]`).

**Exercise 5.1.3** — For a 2D array `int m[3][4]`, write `m[2][3]` in three equivalent forms: with `[]`, with `*` and `+`, and with explicit byte offset from `(char *)m`.

**Exercise 5.1.4** — Why is `arr[-1]` valid syntax but undefined behavior? What does the compiler do, and what does the C standard say?

**Exercise 5.1.5** — A function `void process(int *arr, size_t n)` takes a pointer and a length. Inside the function, can you compute `sizeof(arr)` to recover the original array's byte size? Why or why not?

---

Next: `02-array-decay.md` — what happens when an array name appears in an expression.
