# 4.04 — Null Pointers

## The Problem This File Solves

A pointer should sometimes mean "I am not pointing at anything." C uses `NULL` (the value `(void *)0`) as that sentinel. The convention is universal, the implementation is hardware-assisted (dereferencing `NULL` faults), and the bug is the most common single source of crashes in C programs. This file explains what `NULL` is, how it is checked, what happens when you dereference it, and how to avoid the related bugs.

---

## What `NULL` Is

`NULL` is a macro from `<stddef.h>` (and most other standard headers). It expands to `(void *)0` or to `0`, depending on the implementation. Either way, **its value is zero**, interpreted as a pointer.

```c
int *p = NULL;        // p has value 0
char *q = NULL;       // q has value 0
void *v = NULL;       // v has value 0
```

The C standard says that the integer constant 0, when converted to pointer type, is the **null pointer constant**. The bit pattern is *almost always* all-zero on modern systems, but the standard doesn't require that — it just requires that comparing a pointer to `NULL` works.

In modern C code, prefer `nullptr` (C23) or `NULL` over a bare `0` for clarity. Some older codebases write `(int *)0` directly; this is equivalent.

---

## The Null Guard Page

The operating system ensures that **address 0 (and the first page) is never a valid mapping in a user process**. The first 4 KB (or more) of the virtual address space is unmapped — there is no physical page backing it, and the page-table entries are marked "not present" with no permissions.

Consequently, dereferencing `NULL` triggers a page fault. On Linux, the kernel translates this to `SIGSEGV` (segmentation fault), and the default handler prints "Segmentation fault" and crashes the process.

```c
int *p = NULL;
*p = 42;        // crash: dereferencing NULL
```

This is the **null guard page**. Its purpose is to make null pointer bugs detectable immediately, rather than silently corrupting memory.

> **[WHAT IS ACTUALLY HAPPENING]**
>
> `*p` where `p == NULL` is undefined behavior under the C standard. The standard does not require a crash — but every common OS implements null-guard pages to make the dereference fault, because the alternative (silent corruption of low memory) would be far worse. You can rely on null dereference crashing in practice on Linux, macOS, Windows, and any other modern OS.

---

## Why Null Exists

The fundamental reason: many functions return pointers, and some operations may legitimately fail to produce a valid pointer. `NULL` is the convention to signal "no result" or "operation failed."

```c
char *find(const char *haystack, char needle);
// returns pointer to first occurrence of needle, or NULL if not found

void *malloc(size_t size);
// returns pointer to allocated memory, or NULL if allocation failed

FILE *fopen(const char *path, const char *mode);
// returns FILE pointer for open file, or NULL on failure
```

A function that returns "I don't have a real pointer for you" returns `NULL`. The caller is expected to check.

---

## Checking for Null

Three idiomatic forms:

```c
if (p == NULL) { ... }      // explicit comparison
if (p) { ... }              // implicit: p is truthy iff non-null
if (!p) { ... }             // implicit: !p is true iff p is null
```

All three are equivalent. The C language defines pointer-to-boolean conversion: a null pointer converts to false (zero), a non-null pointer to true.

Choose based on readability of the surrounding code. Many style guides prefer `if (p)` over `if (p != NULL)` because it reads more like English ("if there's a `p`...").

---

## The Most Common Null Bug

Forgetting to check after a function that can return null:

```c
FILE *f = fopen("config.txt", "r");
char buf[256];
fread(buf, 1, sizeof(buf), f);   // CRASH if fopen failed (returned NULL)
```

`fopen` returns `NULL` if the file doesn't exist. The next call passes `NULL` to `fread`, which dereferences it. Crash.

The fix is always the same: check immediately.

```c
FILE *f = fopen("config.txt", "r");
if (f == NULL) {
    perror("fopen");
    return 1;
}
char buf[256];
fread(buf, 1, sizeof(buf), f);
```

A useful pattern: assume any function returning a pointer can fail, and check before use.

---

## Initializing Pointers

Uninitialized pointers hold garbage — whatever bytes happened to be on the stack at that location. Reading or dereferencing them is undefined behavior:

```c
int *p;             // uninitialized
*p = 42;            // undefined behavior; p holds garbage
```

The garbage is *not* `NULL`. It is some arbitrary 8-byte value, almost certainly not a valid pointer. Dereferencing it may crash (if the address is unmapped), may corrupt unrelated memory (if it happens to land in a writable mapped region), or may "work" by luck.

**Always initialize pointers**, even if just to `NULL`:

```c
int *p = NULL;
```

Then later code that checks `if (p)` will correctly detect that `p` was never set to anything meaningful.

> **[COMMON MISTAKE]**
>
> Assuming an uninitialized pointer is null. It is not. It is garbage. The bytes happen to often *look* like a valid-but-wrong address, leading to crashes that are hard to debug because the address looks plausible. Initialize to NULL or to a real value; never declare a pointer without an initializer in code where it might be dereferenced.

---

## Idioms

### `free(NULL)` Is a No-Op

By C standard, `free(NULL)` does nothing. You can safely free a pointer without first checking if it's null:

```c
int *p = malloc(64);
// ... possibly p stays NULL because malloc failed
free(p);     // safe even if p is NULL
```

This simplifies cleanup code.

### Setting Pointer to NULL After Free

```c
free(p);
p = NULL;
```

This is a defensive pattern. After `free`, `p` is a **dangling pointer** — it points to memory that has been returned to the allocator. Setting `p = NULL` prevents accidental dereference later. The downside: it doesn't help if there are other pointers to the same memory.

Some style guides require this; others discourage it because it can hide real bugs (a double-free becomes a no-op rather than a crash signal). Decide based on your project conventions.

### "Out parameters" Sometimes Allow NULL

A function that "outputs" a value via a pointer may allow `NULL` to mean "don't bother":

```c
bool divmod(int a, int b, int *quot, int *rem) {
    if (b == 0) return false;
    if (quot) *quot = a / b;
    if (rem)  *rem = a % b;
    return true;
}

int q;
divmod(17, 5, &q, NULL);     // computes only the quotient
```

Document this carefully — callers need to know which parameters accept `NULL`.

---

## A Subtle Point: The Bit Pattern

The C standard says that converting the integer constant `0` to a pointer yields a null pointer. It does *not* say that the resulting pointer has all-zero bits.

In practice, on every commonly-used system, `NULL` is all-zero bits, and the bit pattern matches the integer `0`. But the standard would allow a system where null pointers are some other bit pattern, with the implementation translating `0` to that pattern.

For practical work: assume all-zero bits is null. For maximally portable work: always compare with `NULL` rather than with the integer `0` cast to a pointer; never use `memset(&p, 0, sizeof(p))` to "null out" a pointer (it works on every real system but is technically not guaranteed).

---

## Multiple Pointers to "Nothing"

Two null pointers compare equal:

```c
int *a = NULL;
char *b = NULL;
if ((void *)a == (void *)b) { ... }  // true
```

This is guaranteed by the standard. Useful for sentinel comparisons.

---

## Dereferencing Null Doesn't Always Crash

On systems with a null guard page, dereferencing `NULL` does crash. But:

- **Embedded systems** without virtual memory may not have a null guard. Address 0 may be a real address (often the bottom of the interrupt vector table or some firmware). Writing there can corrupt the system.
- **Kernel-mode code** on some systems can read from address 0.
- **Optimizing compilers** may eliminate code paths that follow a null dereference, on the assumption that null dereferences don't happen (a UB-based optimization, Stage 9).

The portable rule: **never dereference `NULL`**. Don't rely on a specific crash behavior.

---

## Exercises

**Exercise 4.4.1** — Write a small C program that declares `int *p = NULL;` and tries `*p = 42`. Run it. Observe the output (likely "Segmentation fault"). Use `gdb` to step in and see at what instruction the crash occurs.

**Exercise 4.4.2** — Write a function `char *safe_strdup(const char *s)` that allocates memory and copies `s` into it. Return the new pointer, or `NULL` if `s` is null or `malloc` fails. Test with `safe_strdup("hello")` and `safe_strdup(NULL)`.

**Exercise 4.4.3** — Diagnose the bug:

```c
char *get_name(int id) {
    if (id < 0) {
        return NULL;
    }
    static char buf[64];
    snprintf(buf, sizeof(buf), "user_%d", id);
    return buf;
}

int main(void) {
    char *name = get_name(-1);
    printf("name: %s\n", name);
    return 0;
}
```

What happens at runtime? How do you fix it?

**Exercise 4.4.4** — Explain why dereferencing `NULL` on Linux produces a `SIGSEGV` rather than reading random data from address 0. Refer to the null guard page from Stage 3.

**Exercise 4.4.5** — Some style guides recommend setting `p = NULL` after `free(p)`. List one benefit of this pattern and one drawback. Decide whether you would adopt it.

---

Next: `05-pointer-arithmetic.md` — the mechanics of `p + n`, `p - n`, and `p - q`, in detail.
