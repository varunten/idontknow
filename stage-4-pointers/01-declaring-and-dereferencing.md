# 4.01 — Declaring and Dereferencing

## The Problem This File Solves

C's pointer syntax — `*`, `&`, `->`, dereference vs declaration — is the principal source of pointer confusion. This file establishes the syntax, the **two-step model** for every pointer operation, and the canonical patterns.

---

## Declaring a Pointer

```c
int *p;
```

This declares `p` as a variable of type "pointer to `int`." The `*` is part of the *type*; it is not an operation. Read it: "`p` is a pointer to int."

You can also write `int* p;` (asterisk near the type) or `int * p;` (asterisk in the middle). All three are equivalent. The C convention varies; most C code uses `int *p` because of a subtle issue with multi-variable declarations:

```c
int *a, *b;      // a and b are BOTH pointers
int* a, b;       // misleading: a is a pointer, b is just an int
```

The `*` binds to the variable name, not the type. So `int* a, b;` declares one pointer (`a`) and one plain int (`b`), despite appearances. To avoid the trap, prefer one declaration per line and place the `*` next to the variable name.

### Pointers Are Variables, Not Constants

A pointer can be reassigned:

```c
int x = 1;
int y = 2;
int *p = &x;
p = &y;          // p now points to y
```

`p` is a variable; `p = ...` changes its value. Until you reassign, it keeps its previous value. An uninitialized pointer holds whatever garbage was in memory:

```c
int *p;          // p is uninitialized
*p = 42;         // UNDEFINED BEHAVIOR: dereferencing a garbage pointer
```

Initialize pointers when declaring them, even if just to `NULL`:

```c
int *p = NULL;
```

---

## The Address-Of Operator: `&`

`&x` evaluates to the address of `x`. The type of `&x` is "pointer to (type of x)." For `int x`, the type of `&x` is `int *`.

```c
int x = 42;
int *p = &x;     // p is initialized to the address of x
```

`&` only applies to variables (lvalues) — things that have an address. You cannot take the address of a literal:

```c
int *p = &42;    // ERROR: 42 has no address
```

Local variables, global variables, struct fields, and array elements have addresses. Register-only values (a value held only in a register because the compiler optimized it) do not — but the compiler handles this automatically; if you take `&x`, the compiler ensures `x` has an address.

### Address of a Local Variable

The address of a local variable is a stack address. It is valid only while the function is executing:

```c
int *bad(void) {
    int x = 42;
    return &x;   // returns address of a stack variable
}                 // x's frame is popped when the function returns; the address is now dangling
```

The returned pointer is **dangling** (Stage 4.10). Dereferencing it is undefined behavior. Compilers warn about this specific pattern.

---

## The Dereference Operator: `*`

When `*` appears in front of a pointer expression, it means "go to the address held by this pointer and read/write the bytes there." This is **dereferencing**.

```c
int x = 42;
int *p = &x;
int y = *p;      // y = 42; the bytes at the address p holds are read as an int
*p = 100;        // the bytes at the address p holds are overwritten with 100
                 // x is now 100
```

The same `*` symbol means different things depending on context:

- In a declaration (`int *p`), `*` is part of the type, declaring `p` as a pointer.
- In an expression (`*p = 100`), `*` is the dereference operator, accessing what `p` points to.

This double-use is a C tradition, traced to the language's design intent that "the declaration of a variable should look like its use." It is confusing for beginners but consistent once you internalize it.

### The Two-Step Mental Model

Every pointer dereference is two steps:

1. **What is the value of the pointer?** (What address does it hold?)
2. **What is at that address?** (Read or write the bytes there.)

```c
int x = 42;
int *p = &x;
int y = *p;
```

For the dereference `*p`:
1. The value of `p` is `&x` — the address of `x`. Say `0x7ffe1000`.
2. Go to `0x7ffe1000`. Read 4 bytes (because `p` has type `int *`, dereferencing reads sizeof(int) = 4 bytes). Interpret as int. The value is 42.

For `*p = 100`:
1. The value of `p` is `0x7ffe1000`.
2. Go to `0x7ffe1000`. Write 4 bytes representing the int 100.

You must always answer both questions. Skipping step 1 leads to "I changed `p`'s value but my variable didn't update" confusion; skipping step 2 leads to "I dereferenced a pointer that points to nothing" crashes.

---

## Pointer Arithmetic Tease

You can do arithmetic on a pointer: `p + 1`, `p - 1`. The result is *not* "one more than the address" — it is "one more *element of the pointed-to type* further on." We will cover this in `05-pointer-arithmetic.md`. For now, know that the type of the pointer affects how arithmetic scales.

---

## A Worked Example

```c
#include <stdio.h>

int main(void) {
    int x = 42;
    int *p = &x;

    printf("x = %d\n", x);
    printf("p = %p\n", (void *)p);   // %p prints a pointer; cast to void* is conventional
    printf("*p = %d\n", *p);

    *p = 100;

    printf("After *p = 100:\n");
    printf("x = %d\n", x);           // now 100
    printf("*p = %d\n", *p);         // also 100
    return 0;
}
```

Output (with some symbolic address):

```
x = 42
p = 0x7ffe1000
*p = 42
After *p = 100:
x = 100
*p = 100
```

`p` was an alias for `x` — modifying `*p` was modifying `x`. This is how C provides "pass by reference" semantics.

---

## The `->` Operator (Brief)

When working with pointers to structs:

```c
struct Point { int x, y; };

struct Point pt = {3, 4};
struct Point *pp = &pt;

(*pp).x = 5;     // dereferences pp, then accesses .x
pp->x = 5;       // identical: dereferences and accesses in one operator
```

`->` is shorthand for "dereference and access a field." `pp->x` is identical to `(*pp).x`. Use it whenever you have a pointer to a struct — it's idiomatic and avoids the parentheses dance.

Detailed struct handling is Stage 6.

---

## Passing Pointers to Functions

This is the most common use of pointers:

```c
void increment(int *p) {
    *p = *p + 1;     // modifies what p points to in the caller's memory
}

int main(void) {
    int x = 10;
    increment(&x);   // pass the address of x
    printf("%d\n", x);   // 11
    return 0;
}
```

C passes arguments **by value**. To let a function modify a caller's variable, you pass *the address* of the variable. The function receives a copy of the address, which still points to the original variable.

```c
void wrong_increment(int n) {
    n = n + 1;       // only modifies the function's local copy
}

int main(void) {
    int x = 10;
    wrong_increment(x);
    printf("%d\n", x);   // still 10
    return 0;
}
```

`wrong_increment` receives `x` by value — a copy. Modifying `n` inside the function does not affect `x`. To change `x`, the function needs to know where `x` lives, not just what value `x` has.

---

## Common Patterns

### Function Returning Multiple Values via Pointer Out-Parameters

```c
bool divmod(int a, int b, int *quot, int *rem) {
    if (b == 0) return false;
    *quot = a / b;
    *rem = a % b;
    return true;
}

int main(void) {
    int q, r;
    if (divmod(17, 5, &q, &r)) {
        printf("%d / %d = %d remainder %d\n", 17, 5, q, r);
    }
}
```

The function returns a status via its return value and "outputs" multiple results via pointer parameters.

### Null as a Sentinel

```c
char *find(const char *haystack, char needle) {
    while (*haystack) {
        if (*haystack == needle) return (char *)haystack;
        haystack++;
    }
    return NULL;     // not found
}

const char *str = "hello";
char *result = find(str, 'l');
if (result) {
    printf("found at offset %ld\n", result - str);
} else {
    printf("not found\n");
}
```

`NULL` is the conventional "no result" value. We will discuss null pointers in detail in `04`.

---

## Exercises

**Exercise 4.1.1** — Given `int a = 10, b = 20; int *p = &a, *q = &b;`, predict the value of each expression:

```
*p
*q
p == q
*p == *q
p = q     /* what is *p after this? */
```

**Exercise 4.1.2** — Write `void swap(int *a, int *b)` that swaps the integer values that `a` and `b` point to. Test by calling `swap(&x, &y)` in `main`.

**Exercise 4.1.3** — Write a function `bool safe_divide(int a, int b, int *result)` that returns true if division succeeds and writes `a / b` to `*result`. Return false on division by zero without writing to `*result`.

**Exercise 4.1.4** — Diagnose this code:

```c
int *make_int(int value) {
    int x = value;
    return &x;
}

int main(void) {
    int *p = make_int(42);
    printf("%d\n", *p);   // does this work?
}
```

Explain why (or why not) the print works correctly. Refer to the lifetime of `x`.

**Exercise 4.1.5** — In the declaration `int *a, b, *c;`, which variables are pointers? Justify by C's binding rules.

---

Next: `02-pointer-types-and-what-they-mean.md` — how the pointer's type affects dereferencing and arithmetic, even though all pointers have the same size.
