# 4.00 — A Pointer Is an Address

## The Problem This File Solves

After Stage 3, you know that every byte in memory has a virtual address: a non-negative integer identifying its position in the process's address space. A **pointer** is a variable whose value is one of those integers. That is the entire concept. The complexity of pointers in C comes not from the concept but from the language's syntax for declaring, dereferencing, and operating on them. This file establishes the concept; the next files handle the syntax.

---

## Definition

A **pointer** is a variable that holds a memory address.

Not a special language construct. Not a magic reference. **An integer whose value is interpreted as a location in the address space.** On a 64-bit system, a pointer is 8 bytes wide, just like `uint64_t`. On a 32-bit system, 4 bytes.

```c
int x = 42;
int *p = &x;
```

After this code:

- `x` is an int variable, occupying 4 bytes at some address. Suppose that address is `0x7ffe1000`.
- `p` is a pointer variable, occupying 8 bytes at some other address. Suppose that address is `0x7ffe1008`.
- The *value* of `p` is `0x7ffe1000` — the address of `x`.

Diagram (little-endian, 64-bit):

```
Address       Bytes              Variable
0x7ffe1000    2A 00 00 00        x (int value 42)
0x7ffe1004    -- -- -- --        (padding or other locals)
0x7ffe1008    00 10 fe 7f 00 00 00 00   p (pointer value 0x7ffe1000)
```

`p` holds the bits of the address `0x7ffe1000` (little-endian, so byte 0 is `00`, byte 1 is `10`, byte 2 is `fe`, byte 3 is `7f`, and the high 4 bytes are zero). `p`'s own location (`0x7ffe1008`) is not stored in `p`; it's just where the kernel/compiler put `p`.

---

## Pointers Are Integers

A pointer's value, viewed as bits, is identical to the bit pattern of a `uint64_t` (on 64-bit systems). You can take a pointer's bits and reinterpret them:

```c
int x = 42;
int *p = &x;
uintptr_t bits = (uintptr_t)p;
printf("%016lx\n", bits);    // prints the address as hex
```

`uintptr_t` is defined in `<stdint.h>` as an unsigned integer type wide enough to hold any pointer. On 64-bit systems, it's typically 64-bit; on 32-bit systems, 32-bit. This conversion is well-defined.

The opposite — taking an arbitrary integer and casting it to a pointer — is *also* legal (with `(int *)0x12345`) but **implementation-defined**: the standard does not guarantee the resulting pointer points to anything meaningful. Most systems let you do it; whether the address is valid depends on the address space.

```c
int *garbage = (int *)0xCAFE;
int x = *garbage;             // undefined behavior: 0xCAFE is not a valid address
```

The pointer holds the bits, but the address isn't mapped, so dereferencing it crashes (or produces undefined behavior if the address happens to be mapped but doesn't contain an int).

> **[WHAT BEGINNERS ASSUME]**
>
> "A pointer is a special language thing that 'refers' to a variable."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> A pointer is an integer holding an address. The address identifies a location in RAM. Dereferencing the pointer reads bytes from that address. The "referring to a variable" metaphor is fine for everyday programming but misleads in edge cases: pointers can hold addresses that don't correspond to any variable (the middle of an array, an offset into a struct, a random integer cast to pointer type). The CPU doesn't know about "variables"; it knows about addresses.

---

## Pointer Size Depends on Platform

| Platform        | `sizeof(void *)` | Address bits |
|-----------------|--------------------|--------------|
| x86 (32-bit)    | 4                  | 32           |
| x86-64 (64-bit) | 8                  | 64 (48 meaningful) |
| ARM (32-bit)    | 4                  | 32           |
| ARM64           | 8                  | 64           |
| AVR (8-bit micros) | 2                  | 16           |

The C standard requires `sizeof(void *)` to be consistent within a program, but does not specify what it is. Portable code should never assume a pointer is 4, 8, or any specific number of bytes — use `sizeof(void *)` to query at compile time.

A critical consequence: **`int` and `void *` are not the same size on most modern systems**. On 64-bit x86, `sizeof(int) == 4` but `sizeof(void *) == 8`. Storing a pointer in an `int` truncates it. Code that does:

```c
int p = (int)malloc(64);     // BUG on 64-bit systems: pointer is truncated
```

is broken. Use `intptr_t` or `uintptr_t` when you need an integer type capable of holding a pointer.

---

## The Type of a Pointer

A pointer has a type:

```c
int *p;            // pointer to int
char *q;           // pointer to char
double *r;         // pointer to double
struct Foo *s;     // pointer to struct Foo
void *v;           // pointer to "no specific type"
```

The type information does *not* change the size of the pointer — `int *p` and `char *q` and `double *r` are all 8 bytes on x86-64. The type tells the compiler:

1. **How many bytes to read or write when dereferencing.** `*p` reads 4 bytes (sizeof int); `*q` reads 1 byte; `*r` reads 8 bytes.
2. **How to scale pointer arithmetic.** `p + 1` advances the address by 4 (sizeof int); `q + 1` advances by 1; `r + 1` advances by 8.

Same address, different types, different interpretations. We will see this in detail in `02-pointer-types-and-what-they-mean.md`.

---

## Why Pointers Exist

Pointers are the only way in C to:

- **Pass-by-reference semantics**: let a function modify a variable in the caller. C is pass-by-value, but you can pass *a pointer to* the variable, and the function dereferences to modify the original.
- **Dynamic data structures**: linked lists, trees, graphs. Each node has a pointer to the next, allowing the structure to grow at runtime.
- **Dynamic memory**: `malloc` returns a pointer. Without pointers, you couldn't address dynamically allocated memory.
- **Arrays**: arrays decay to pointers (Stage 5). Even seemingly pointer-free C code uses pointers under the hood.
- **Polymorphism**: a void pointer can hold any address; function pointers let you dispatch to different code at runtime.
- **Direct hardware access**: in embedded code, devices appear as memory-mapped registers at known addresses. The only way to access them is through pointers cast from address constants.

Every non-trivial C program uses pointers. There is no avoiding them, and there is no alternative for the things they do.

---

## The Two Things You Must Always Track

When working with a pointer `p`, every operation involves two values:

1. **The value of `p`**: the address it holds.
2. **The bytes at `*p`**: what is stored at that address.

These are distinct. Asking "what is the value of `p`?" is different from "what is `*p`?" Confusing the two is the most common pointer error for beginners.

```c
int x = 42;
int *p = &x;
int *q = p;        // q is now a copy of p; they hold the same address.

*p = 100;          // changes x (and *q reads 100).
p = NULL;          // changes p, but does NOT change x or *q.
                   // q still points at x; *q is still 100.
```

After this:
- `p` holds the address `NULL` (which is 0).
- `q` holds the address of `x`.
- `x` is 100.
- `*p` would be undefined (don't dereference a null pointer).
- `*q` is 100.

The line `p = NULL` modifies *p itself*, not *what p points at*. The line `*p = 100` modifies *what p points at*, not *p itself*.

This distinction is essential. Every pointer operation needs you to ask: am I changing the pointer, or what the pointer points to?

---

## Exercises

**Exercise 4.0.1** — Write a C program that declares an `int x = 42` and a pointer `int *p = &x`. Print `sizeof(x)`, `sizeof(p)`, the address of `x`, the address of `p`, and the value `p` holds. Confirm that `p`'s value equals `&x`.

**Exercise 4.0.2** — On a 64-bit system, what is `sizeof(void *)`? What is `sizeof(int)`? What goes wrong with the code `int p = (int)malloc(64); free((void *)p);`?

**Exercise 4.0.3** — Draw a memory diagram for the variables `int x = 5; int *p = &x; int **pp = &p;`. Show addresses (pick symbolic ones) and the value of each variable. Identify which variable holds an address, which holds an address-of-an-address, and which holds the actual value.

**Exercise 4.0.4** — Two C variables `int *a` and `int *b`. If `a == b`, what does that mean? If `*a == *b`, what does that mean? Can you have `a == b` true and `*a == *b` false?

**Exercise 4.0.5** — Why is `sizeof(int *) == sizeof(char *) == sizeof(double *)` always true on the same platform? Refer to what a pointer physically stores.

---

Next: `01-declaring-and-dereferencing.md` — the C syntax for pointers, and the two-step mental model for every pointer operation.
