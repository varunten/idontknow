# 4.02 — Pointer Types and What They Mean

## The Problem This File Solves

`int *p` and `char *q` and `double *r` are all the same *size* (8 bytes on a 64-bit system). Yet their types are different, and the compiler treats them differently. This file explains exactly what the type of a pointer changes: how many bytes get read on dereference, how pointer arithmetic is scaled, and how strict aliasing constrains what the compiler can assume.

---

## The Type Affects Three Things

A pointer's type does *not* change the address stored in it. But it changes the compiler's behavior in three places:

1. **Dereference size**: `*p` reads or writes `sizeof(*p)` bytes.
2. **Arithmetic scaling**: `p + 1` advances the address by `sizeof(*p)` bytes.
3. **Strict aliasing**: the compiler is allowed to assume pointers of different types do not point to the same memory (Stage 9.05).

(1) and (2) are the immediate operational consequences. (3) is a more subtle optimization rule that becomes important in Stage 9. This file focuses on (1) and (2).

---

## Dereference Size

```c
int *pi;        // *pi reads or writes 4 bytes (sizeof int)
char *pc;       // *pc reads or writes 1 byte
double *pd;     // *pd reads or writes 8 bytes
struct Foo *pf; // *pf reads or writes sizeof(struct Foo) bytes
```

If `pi` holds address `0x1000`, then `*pi = 0` writes 4 bytes (zeroing bytes `0x1000`, `0x1001`, `0x1002`, `0x1003`). If `pc` holds the same address, `*pc = 0` writes just 1 byte at `0x1000`.

The address is the same. The interpretation — how many bytes constitute the "value" — comes from the type.

A worked example. Suppose we have:

```
Address    Byte (hex)
0x1000     0x01
0x1001     0x00
0x1002     0x00
0x1003     0x00
```

If we view this through `int *pi = (int *)0x1000`, then `*pi` reads 4 bytes starting at `0x1000`, interpreting them as a little-endian int: `0x00000001 = 1`.

If we view it through `char *pc = (char *)0x1000`, then `*pc` reads 1 byte: `0x01`.

If we view through `short *ps = (short *)0x1000`, `*ps` reads 2 bytes: `0x0001 = 1` (little-endian).

The bytes don't change. Only what we ask the compiler to read.

---

## Pointer Arithmetic: Scaling

```c
int *p;
p + 1   // advances by sizeof(int) bytes — typically 4
```

This is the **key non-intuitive rule**. `p + 1` does *not* mean "address + 1." It means "advance by one *element of the pointed-to type*."

Why: pointers are usually meant to traverse arrays. If `p` points to `arr[0]`, then `p + 1` should point to `arr[1]`. For that, the pointer must advance by `sizeof(*p)` bytes, not by 1 byte.

Concrete examples:

```c
int *pi = (int *)0x1000;
pi + 1;        // address 0x1004 (advance by 4)
pi + 2;        // address 0x1008

char *pc = (char *)0x1000;
pc + 1;        // address 0x1001 (advance by 1)
pc + 8;        // address 0x1008

double *pd = (double *)0x1000;
pd + 1;        // address 0x1008 (advance by 8)
```

Same starting address, different arithmetic, different results. The scaling is automatic; you do not write `p + sizeof(int)` — that would advance by 16 bytes (4 elements).

---

## Pointer Subtraction

Subtracting two pointers of the same type gives the number of *elements* between them:

```c
int *p = (int *)0x1000;
int *q = (int *)0x100C;
ptrdiff_t diff = q - p;       // 3 (= (0x100C - 0x1000) / sizeof(int) = 12 / 4)
```

`ptrdiff_t` is the standard type for pointer differences. It's a signed integer wide enough to represent the difference between any two pointers in the same array.

You can only subtract pointers that point into the same array (or one past the end). Subtracting pointers to unrelated objects is undefined behavior, even though the arithmetic would "work" at the hardware level.

---

## The Same Address, Different Types

Consider two pointers to the same address with different types:

```c
char buf[8] = {1, 2, 3, 4, 5, 6, 7, 8};
char *pc = buf;
int *pi = (int *)buf;
double *pd = (double *)buf;
```

All three pointers hold the same address — `&buf[0]`. But:

- `pc + 1` advances by 1 byte, pointing to `buf[1]`.
- `pi + 1` advances by 4 bytes, pointing to `buf[4]`.
- `pd + 1` advances by 8 bytes, pointing to `buf[8]` (which is one past the end — valid as a pointer but not dereferenceable).

Dereferencing each:

- `*pc` reads 1 byte: `1`.
- `*pi` reads 4 bytes (assuming alignment is fine; see below): `0x04030201` little-endian = `0x04030201`.
- `*pd` reads 8 bytes as a double: a specific bit pattern interpreted as IEEE-754.

---

## Alignment

A pointer's type implies an **alignment requirement**: the address should be a multiple of the type's natural alignment. On x86-64:

- `char` requires 1-byte alignment (any address).
- `short` requires 2-byte alignment.
- `int` requires 4-byte alignment.
- `double` requires 8-byte alignment.
- `struct Foo` requires the alignment of its strictest member.

If you dereference a pointer whose address is not aligned correctly for its type, behavior varies:

- **x86-64**: most operations work, with a small performance penalty. SIMD operations may fault on misaligned addresses.
- **ARM**: stricter — misaligned access may fault. ARM64 is more permissive than ARM32.
- **C standard**: misaligned access is **undefined behavior** regardless of platform.

The compiler tries to ensure that variables of a given type are aligned correctly. But casts can produce misaligned pointers:

```c
char buf[8];
int *pi = (int *)(buf + 1);   // pi points to an unaligned address
*pi = 42;                      // potentially undefined behavior
```

`buf + 1` is one byte into `buf`. If `buf` is 4-byte aligned (the compiler typically aligns local arrays), `buf + 1` is not 4-byte aligned, and dereferencing as an int is UB.

We will see more of this in Stage 6 (struct alignment) and Stage 9 (strict aliasing and alignment UB).

---

## Casting Between Pointer Types

You can cast a pointer of one type to another:

```c
int x = 0x01020304;
int *pi = &x;
char *pc = (char *)pi;        // pc now points to the same address as pi
                              // but with type char *
```

This does *not* change the address — only the type. `pc + 1` now advances by 1 byte, and `*pc` reads 1 byte.

On a little-endian machine:
- `*(pc + 0)` = `0x04` (low byte of x).
- `*(pc + 1)` = `0x03`.
- `*(pc + 2)` = `0x02`.
- `*(pc + 3)` = `0x01`.

This is the classic way to inspect the bytes of an object. The cast to `char *` is **safe under strict aliasing** — `char *` is the one pointer type allowed to alias anything (Stage 9.05).

Casting to other types (`int *` to `float *`, etc.) is more dangerous because of strict aliasing. The safe alternative is `memcpy`:

```c
int x = 0x01020304;
float f;
memcpy(&f, &x, sizeof(f));    // safe: re-interpret the bytes of x as a float
```

We will see this pattern in Stage 2 (which we have already covered) and Stage 9.05.

---

## `void *`: The Untyped Pointer

The type `void *` is special. It holds an address without a type. You cannot dereference it directly (the compiler doesn't know how many bytes to read), and you cannot do arithmetic on it (the compiler doesn't know how much to scale).

```c
void *vp = malloc(64);     // malloc returns void *
char *cp = vp;             // implicit conversion to typed pointer (no cast needed in C)
*cp = 0;                   // now we can dereference

void *bad = vp + 1;        // ERROR in standard C (GCC and Clang allow it as an extension)
*vp = 0;                   // ERROR: cannot dereference void *
```

`void *` is used for "I have a pointer but I don't know what type." `malloc` uses it because it doesn't know what type you'll use the memory for. `memcpy` takes `void *` because it copies bytes without caring about type. `qsort` uses `void *` and a comparator function pointer.

To use a `void *`, cast or implicitly convert it to a typed pointer first.

We cover `void *` in detail in `08-void-pointers.md`.

---

## Type-Strict Pointer Arithmetic in Practice

Here's a useful idiom — walk through an array of integers:

```c
int arr[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int *p = arr;            // p points to arr[0]
for (int i = 0; i < 10; i++) {
    printf("%d ", *(p + i));    // prints 1 2 3 4 5 6 7 8 9 10
}
```

`p + i` advances `i` elements (scaled by `sizeof(int)`). `*(p + i)` is exactly the same as `arr[i]`. We will see in Stage 5 that `arr[i]` is literally defined as `*(arr + i)` in C.

For comparison, casting to byte pointer:

```c
unsigned char *bp = (unsigned char *)arr;
for (int i = 0; i < 10 * sizeof(int); i++) {
    printf("%02X ", bp[i]);    // prints each byte of the array
}
```

`bp + 1` advances by 1 byte; iterating 40 times covers all 40 bytes of the array.

---

## Exercises

**Exercise 4.2.1** — Predict the address each pointer arithmetic expression produces. Then verify by running.

```c
int arr[5];                       // suppose &arr[0] is 0x1000
int *p = arr;
char *q = (char *)arr;
double *r = (double *)arr;

p + 2;     // ?
q + 2;     // ?
r + 2;     // ?
p + 5;     // ?  (one past the end of arr; valid as a pointer but not dereferenceable)
```

**Exercise 4.2.2** — `unsigned char *pc = (unsigned char *)&i;` where `i` is an `int` set to `0x01020304`. Print `pc[0]`, `pc[1]`, `pc[2]`, `pc[3]`. Is your machine little-endian or big-endian?

**Exercise 4.2.3** — Why is the following undefined behavior on most architectures?

```c
char buf[8];
*(int *)(buf + 1) = 42;
```

Refer to alignment.

**Exercise 4.2.4** — Subtraction: given `int *a = &arr[2]` and `int *b = &arr[7]`, what is `b - a`? What type is the result? What is `(char *)b - (char *)a`?

**Exercise 4.2.5** — Implement `memcpy_byte(void *dst, const void *src, size_t n)` using a cast to `unsigned char *` to copy `n` bytes. Why must you use `unsigned char *` rather than `int *` or some other type?

---

Next: `03-the-address-of-operator.md` — taking the address of variables, struct fields, array elements, with diagrams of the resulting addresses.
