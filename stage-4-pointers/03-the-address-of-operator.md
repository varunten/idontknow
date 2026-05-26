# 4.03 — The Address-Of Operator

## The Problem This File Solves

The `&` operator produces the address of an lvalue. You have seen it used to initialize pointers. This file goes through every kind of expression you can apply `&` to, the type of the result, and the rules about which expressions have addresses at all.

---

## What `&` Does

`&x` evaluates to the address of `x`, as a pointer with type "pointer to (type of x)."

```c
int x;          &x  has type int *
char c;         &c  has type char *
double d;       &d  has type double *
struct Foo f;   &f  has type struct Foo *
```

The address `&x` is the location in memory where the first byte of `x` is stored. For multi-byte types, the bytes of `x` occupy a contiguous range starting at `&x`.

---

## What You Can Take the Address Of

`&` requires an **lvalue**: an expression that designates a memory location.

- **Local variables**: `&x` for `int x;` declared in a function. Address is on the stack.
- **Global variables**: `&g_count`. Address is in BSS or data segment.
- **Static variables**: same as globals.
- **Array elements**: `&arr[3]`. Address of the 4th element.
- **Struct fields**: `&pt.x` (for `struct Point pt`). Address of the `x` field within `pt`.
- **Pointer through dereference**: `&*p` is the same as `p` (with caveats around UB if `p` is invalid).
- **The result of a struct field access**: `&pt.x`, `&pp->x`.

## What You Cannot Take the Address Of

- **Literals**: `&42` is illegal. The integer 42 has no address; it's a value.
- **`register` variables**: declaring `register int x;` is a hint to the compiler that `x` should live in a register, with no address. `&x` is illegal for register variables.
- **Bit-fields in structs**: a bit-field is a portion of a byte; it has no byte-level address.
- **Result of a non-lvalue expression**: `&(a + b)` is illegal; `a + b` is a temporary value, not stored anywhere addressable.
- **Result of a function call (non-pointer)**: `&func()` is illegal; the return value isn't stored at any address.

In modern code, you rarely encounter the limits because most things you'd want to address are lvalues. But knowing the rule helps when reading error messages.

---

## Address of an Array Element

```c
int arr[5] = {10, 20, 30, 40, 50};
int *p = &arr[2];      // p is the address of the third element
```

For a 4-byte int with `&arr[0] = 0x1000`:
- `&arr[0] = 0x1000`
- `&arr[1] = 0x1004`
- `&arr[2] = 0x1008`
- `&arr[3] = 0x100C`
- `&arr[4] = 0x1010`

Array elements are contiguous in memory; their addresses form an arithmetic sequence with step size `sizeof(element)`. We will see in Stage 5 that `&arr[i]` is exactly `arr + i`.

You can also take the address one past the last element:

```c
int *end = &arr[5];     // valid: one past the end
```

This is the convention used to denote "the end of the array" in iteration. The address one past the end is valid as a pointer (you can compare to it, you can store it in a pointer variable), but **dereferencing it is undefined behavior** — the bytes at that address are not part of the array.

---

## Address of a Struct Field

```c
struct Point {
    int x;
    int y;
};

struct Point pt = {3, 4};
int *px = &pt.x;       // address of pt.x
int *py = &pt.y;       // address of pt.y
```

`&pt.x` is `&pt + offsetof(struct Point, x)`. The `x` field is at offset 0 from the start of the struct (since it's the first field), so `&pt.x == &pt` (with appropriate cast). The `y` field is at offset 4 (after the 4-byte `x`), so `&pt.y == &pt + 4 bytes`.

We will see this in detail in Stage 6.

### The `->` Form

If you have a pointer to a struct and want a pointer to one of its fields:

```c
struct Point *pp = &pt;
int *px = &(pp->x);    // address of the x field of *pp
int *px = &pp->x;      // same — precedence works correctly
```

Both produce the same address as `&pt.x`.

---

## Address of a Pointer

You can take the address of a pointer variable, producing a "pointer to pointer":

```c
int x = 42;
int *p = &x;          // p holds the address of x
int **pp = &p;         // pp holds the address of p
```

Now:
- `pp` is the address of `p`.
- `*pp` is `p` (an int *, holding the address of x).
- `**pp` is `x` (the int 42).

We will use this for the next file. The two-step model applies twice in a row.

---

## Address of a Function

Function names yield addresses too. `&func` is the address of the function `func`'s first instruction in the text segment.

```c
void hello(void) { printf("hi\n"); }

void (*fp)(void) = &hello;     // fp holds the address of hello's code
fp();                          // call the function through the pointer
```

For functions, `&` is optional — `void (*fp)(void) = hello;` works the same. The function name decays to a function pointer in most contexts (similar to array-to-pointer decay; Stage 5.02).

Function pointers are the topic of `09-function-pointers.md`.

---

## What Goes On in Hardware

When the compiler generates code for `&x`:

- If `x` is a local variable, the compiler emits an `lea` (load effective address) instruction. On x86-64: `lea rax, [rbp - 4]` puts the address `rbp - 4` (the location of `x` in the stack frame) into the `rax` register.
- If `x` is a global, the compiler emits `lea rax, [rip + offset_to_x]` (PC-relative addressing on x86-64).
- If `x` is a struct field, the compiler computes the struct's address and adds the field's offset.

In all cases, the result is a single instruction that puts an address into a register. Cheap.

---

## The Special Case: Array Names

For arrays, the array name itself (without `&`) decays to a pointer to the first element in most contexts:

```c
int arr[5];
int *p = arr;       // arr decays to &arr[0]
int *q = &arr[0];   // same address
```

Both `p` and `q` hold the same address. But:

```c
int (*r)[5] = &arr;     // r is a pointer to an array of 5 ints, not int *
```

`&arr` (with the `&`) does *not* decay. Its type is "pointer to array of 5 ints" — `int (*)[5]`. The address is numerically the same as `&arr[0]`, but the type is different, and pointer arithmetic on it scales by `sizeof(int[5]) = 20` bytes, not by 4.

This is a subtle point and a common source of confusion. We will revisit it in Stage 5.03.

---

## Worked Example: Memory Diagram

```c
struct Pair { int a; int b; };

struct Pair p = {10, 20};
struct Pair *pp = &p;
int *ap = &p.a;
int *bp = &p.b;
```

Assume `&p = 0x1000` (with 4-byte ints, no padding):

```
Address    Bytes                Variable
0x1000     0A 00 00 00          p.a (int 10)
0x1004     14 00 00 00          p.b (int 20)

(Other variables somewhere else on the stack)
pp = 0x1000        (points to p — same as p.a)
ap = 0x1000        (points to p.a)
bp = 0x1004        (points to p.b)
```

`pp` and `ap` hold the same address but have different types (`struct Pair *` vs `int *`). Dereferencing `pp` reads 8 bytes (the whole struct); dereferencing `ap` reads 4 bytes (just `p.a`).

---

## Exercises

**Exercise 4.3.1** — For each, predict the result and verify:

```c
int a = 10;
int *p = &a;
int **pp = &p;

What is *p?
What is *pp?
What is **pp?
What is &a?  (printable as %p)
What is &p?
What is &pp?
```

**Exercise 4.3.2** — Declare `int arr[10]`. Print `arr`, `&arr[0]`, `&arr`, `arr + 1`, `&arr[0] + 1`, `&arr + 1`. Which are equal? Why does `&arr + 1` not equal `&arr[0] + 1`?

**Exercise 4.3.3** — Why can you not take the address of a literal: `&42`? What language rule does it violate?

**Exercise 4.3.4** — A function takes a `struct Point *p` and modifies `p->x`. Inside the function, write the expression that produces the address of `p->x` itself.

**Exercise 4.3.5** — What is the type of `&strlen` (the C library function)? Write a function pointer variable that can hold it, then assign and call.

---

Next: `04-null-pointers.md` — the sentinel value that represents "pointer to nothing," and how to use it correctly.
