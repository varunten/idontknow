# 5.04 — Multidimensional Arrays

## The Problem This File Solves

C supports arrays of arrays — `int m[3][4]` — laid out as one contiguous block in **row-major order**. This file shows the exact byte layout, the index-to-offset formula, the equivalent forms with explicit pointer arithmetic, and the alternatives for runtime-sized 2D data.

---

## The Layout

```c
int m[3][4] = {
    {0,  1,  2,  3},
    {4,  5,  6,  7},
    {8,  9, 10, 11},
};
```

This is one contiguous 48-byte block (3 rows × 4 cols × 4 bytes/int). The bytes are laid out **row-major**: all of row 0, then all of row 1, then all of row 2.

```
Address    Element        Value
0x1000     m[0][0]        0
0x1004     m[0][1]        1
0x1008     m[0][2]        2
0x100C     m[0][3]        3
0x1010     m[1][0]        4
0x1014     m[1][1]        5
0x1018     m[1][2]        6
0x101C     m[1][3]        7
0x1020     m[2][0]        8
0x1024     m[2][1]        9
0x1028     m[2][2]       10
0x102C     m[2][3]       11
```

Row-major means "rows are contiguous." Iterating over a row touches consecutive bytes; iterating over a column jumps `cols × sizeof(int) = 16` bytes per step.

(FORTRAN uses **column-major** layout, the opposite. The choice is a convention; row-major is the default in C and most C-derived languages.)

---

## The Index-to-Offset Formula

For `int m[ROWS][COLS]`, the element `m[r][c]` is at:

```
offset = (r × COLS + c) × sizeof(int)
address = base + offset
```

For `int m[3][4]` with base `0x1000`:

- `m[0][0]`: offset `0`. Address `0x1000`. ✓
- `m[1][2]`: offset `(1 × 4 + 2) × 4 = 24`. Address `0x1018`. ✓
- `m[2][3]`: offset `(2 × 4 + 3) × 4 = 44`. Address `0x102C`. ✓

The formula generalizes to N dimensions:

```c
int t[A][B][C];
// t[a][b][c] is at offset (a × B × C + b × C + c) × sizeof(int)
```

For a 4D array, you multiply by yet another dimension. The pattern is: each index contributes the product of all *more-inner* dimensions, scaled by element size.

---

## The Pointer-Arithmetic Equivalent

We saw in Stage 5.01 that `m[r][c] ≡ *(*(m + r) + c)`. Let's walk through it.

For `int m[3][4]`:

- `m` has type "array of 3 arrays of 4 int." In an expression, decays to "pointer to array of 4 int" — `int (*)[4]`.
- `m + r` advances by `r × sizeof(int[4]) = r × 16` bytes. Type unchanged: `int (*)[4]`.
- `*(m + r)` dereferences: yields an array of 4 int. In an expression, decays to `int *` pointing to the rth row's first element.
- `*(m + r) + c` advances by `c × sizeof(int) = 4c` bytes. Type: `int *`.
- `*(*(m + r) + c)` dereferences: yields the `int` at row r, column c.

The total offset from `m` is `r × 16 + c × 4 = (r × 4 + c) × 4 = (r × COLS + c) × sizeof(int)`. Matches the formula.

---

## The Flattened View

You can treat a 2D array as a 1D array of `ROWS × COLS` elements:

```c
int m[3][4];
int *flat = (int *)m;
flat[r * 4 + c] = ...;     // equivalent to m[r][c]
```

This works because the underlying memory is contiguous and the cast to `int *` discards the array structure. The element offset is `r × COLS + c`.

This is useful for:

- Functions that take `int *` and a `(rows, cols)` pair, sidestepping the `int (*)[COLS]` type complication.
- BLAS-style numerical kernels that operate on flat memory.
- Interfacing with libraries that expect a flat buffer.

**Caveat**: strict aliasing rules (Stage 9.05) — the cast from `int[3][4]` to `int *` is well-defined when you access via `int *` only. Mixing accesses via the original 2D type and the cast `int *` is generally fine because `int` to `int` aliases are allowed.

---

## Passing 2D Arrays to Functions

The decay rule complicates this. `int m[3][4]` decays to `int (*)[4]` — pointer to array of 4 int. The outer dimension (3) is lost; the inner dimension (4) is preserved as part of the element type.

```c
void process(int m[3][4]);     // accepts the array; 3 is ignored, 4 is required
void process(int m[][4]);      // equivalent
void process(int (*m)[4]);     // equivalent, written as pointer
```

All three signatures are the same. The `[4]` (or equivalent) is required so the compiler knows how to scale `m + r`.

For variable column counts, you cannot use this signature. Options:

### 1. Flat Array with Explicit Dimensions

```c
void process(int *m, size_t rows, size_t cols) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            m[r * cols + c] = ...;
        }
    }
}

int arr[3][4];
process(&arr[0][0], 3, 4);
```

### 2. C99 Variable-Length Array Parameters

```c
void process(size_t rows, size_t cols, int m[rows][cols]) {
    m[r][c] = ...;     // uses VLA-style 2D indexing
}

int arr[3][4];
process(3, 4, arr);
```

The function declares `m` as a VLA with sizes from earlier parameters. The compiler does the index arithmetic. This is cleaner than the flat-array form, but VLAs are optional in C11+ and disallowed in some codebases.

### 3. Array of Pointers

```c
void process(int **m, size_t rows, size_t cols) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            m[r][c] = ...;
        }
    }
}

int *rows[3];
for (int i = 0; i < 3; i++) rows[i] = malloc(4 * sizeof(int));
process(rows, 3, 4);
```

Each row is a separate allocation. The function uses `m[r][c]` syntax. Memory is non-contiguous; cache performance is worse, but rows can have different lengths (jagged arrays) and rows can be reallocated independently.

---

## Iteration Order Matters for Performance

```c
// Row-major iteration (good): touches consecutive memory
for (size_t r = 0; r < ROWS; r++) {
    for (size_t c = 0; c < COLS; c++) {
        m[r][c] += 1;
    }
}

// Column-major iteration (bad): jumps over rows
for (size_t c = 0; c < COLS; c++) {
    for (size_t r = 0; r < ROWS; r++) {
        m[r][c] += 1;
    }
}
```

The row-major form processes adjacent bytes, hitting the same cache line repeatedly. The column-major form jumps `COLS × sizeof(int)` bytes per step, touching a different cache line each time.

For small arrays, the difference is negligible. For large arrays (say, 1000×1000), the row-major form may be **10× faster** than the column-major form due to cache and prefetcher behavior.

The general rule: **match your iteration order to the memory layout**. Row-major data → iterate rows-then-columns. Column-major (e.g., FORTRAN-style) → columns-then-rows.

---

## Higher Dimensions

The same pattern extends to N dimensions:

```c
int t[2][3][4];     // 2 × 3 × 4 = 24 ints, 96 bytes contiguous
t[a][b][c];          // offset (a × 12 + b × 4 + c) × 4 bytes
```

Stored: all of `t[0]` (a 3×4 block), then all of `t[1]` (another 3×4 block). Within each, rows of 4 ints.

Higher dimensions are rare in C code outside specialized domains (tensor libraries, scientific computing). For those, libraries like NumPy or Eigen handle the indexing for you.

---

## Worked Example: Transpose

```c
void transpose(int src[3][4], int dst[4][3]) {
    for (int r = 0; r < 3; r++) {
        for (int c = 0; c < 4; c++) {
            dst[c][r] = src[r][c];
        }
    }
}
```

The function reads `src` in row-major order (good for cache) and writes `dst` in a pattern that *is* column-major from `dst`'s perspective (one element per row at a time — bad for cache on `dst`).

There's a standard optimization: tile the loop into blocks (say, 8×8) so that both reads and writes stay within a small region. This is **cache blocking**, an important technique in numerical computing. We won't pursue it here.

---

## Exercises

**Exercise 5.4.1** — For `int m[5][7]` with `&m[0][0] = 0x2000`, compute the address of:

```
m[0][0]
m[0][6]
m[1][0]
m[2][3]
m[4][6]
```

**Exercise 5.4.2** — Write a function `void zero_matrix(int rows, int cols, int m[rows][cols])` using VLA syntax. Test on `int m[3][4]` and `int n[10][10]`.

**Exercise 5.4.3** — Same function, written with a flat `int *m, int rows, int cols` signature. Compare the two versions for readability.

**Exercise 5.4.4** — Write `void sum_rows(int rows, int cols, int m[rows][cols], int *out)` that fills `out[r]` with the sum of row `r`. Test on a 3×4 matrix.

**Exercise 5.4.5** — Iterate a 1000×1000 array of ints both row-major and column-major. Time each. Compute the ratio. Speculate on the cause of the difference.

---

Next: `05-pointer-based-array-traversal.md` — writing array loops using pointers instead of indices.
