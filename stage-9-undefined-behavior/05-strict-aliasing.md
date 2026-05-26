# 9.05 — Strict Aliasing

## The Problem This File Solves

The **strict aliasing rule** says: the compiler may assume pointers of different types do not point to the same memory (with specific exceptions). Violations are UB and produce surprising behavior under optimization. This file states the rule, the exceptions, and how to safely re-interpret bytes (with `memcpy`).

---

## The Rule

C17 §6.5p7 (paraphrased):

> An object's stored value can only be accessed through an lvalue of one of these types:
> - The object's declared type (or a qualified version).
> - A signed or unsigned variant of the declared type.
> - A struct or union containing the declared type as a member.
> - A `char` type (or signed/unsigned char).

In practical terms: the compiler can assume that accessing memory through an `int *` and a `float *` doesn't refer to the same location. If you do alias them, the compiler may have already optimized in a way that breaks.

The exception for `char *`: any object can be accessed through a `char *`. This is what makes `memcpy` and byte-by-byte inspection safe.

---

## The Optimization That Strict Aliasing Enables

```c
void f(int *a, float *b) {
    *a = 42;
    *b = 3.14f;
    int x = *a;       // reload a
}
```

The compiler reasons:
- `a` and `b` are different types. By strict aliasing, they don't point to the same memory.
- The store to `*b` cannot affect `*a`.
- Therefore, after `*a = 42`, the value `*a` is 42; no need to reload from memory.

Optimization: keep `42` in a register; skip the reload.

If `a` and `b` actually point to the same memory (e.g., the caller passes the same pointer with a cast), the optimization is wrong: `*a` may have changed after `*b = 3.14f`. But the compiler is allowed to assume this doesn't happen.

---

## A Concrete UB Example

```c
float f = 3.14f;
int *p = (int *)&f;
*p = 42;
printf("%f\n", f);    // ???
```

Casting `float *` to `int *` and dereferencing violates strict aliasing. The bytes of `f` are now being accessed as an `int`, but `f` was declared as a `float`.

The optimizer may:
- Hold `f`'s value in an FPU register, not reloading after `*p = 42`. The print outputs `3.14`.
- Or, recognize the cast and emit a memory operation. The print outputs `5.879e-44` (the int 42 reinterpreted as float).

Either is allowed under the standard. The behavior is genuinely undefined.

---

## How to Re-interpret Bytes Safely

When you want to access the same bytes as a different type (type punning), use `memcpy`:

```c
float f = 3.14f;
int i;
memcpy(&i, &f, sizeof(f));    // i now holds the bits of f interpreted as int
```

`memcpy` is byte-by-byte. It doesn't violate strict aliasing because the access is through `char *` internally (the standard explicitly permits `char *` to alias any type).

The compiler often optimizes `memcpy` between same-size values into a single move instruction — so this idiom is not slower than the unsafe cast.

```c
union FloatBits { float f; int i; };
union FloatBits u = { .f = 3.14f };
int bits = u.i;       // OK in C (union-based type punning is permitted, C17 §6.5.2.3 footnote 99)
```

Union-based type punning is allowed in C (with the footnote). In C++, it's UB; use `bit_cast` (C++20) or `memcpy`.

The third option:

```c
float f = 3.14f;
char buf[sizeof(float)];
memcpy(buf, &f, sizeof(float));
// inspect buf[0], buf[1], etc.
```

Going through `char *` is always allowed.

---

## The `char *` Exception

The standard's exception for `char *` (and `unsigned char *`, `signed char *`) is what makes byte-level inspection possible:

```c
int x = 0x01020304;
unsigned char *p = (unsigned char *)&x;
printf("%02X %02X %02X %02X\n", p[0], p[1], p[2], p[3]);  // OK
```

The access through `unsigned char *` is allowed. The compiler can't assume `p` and `&x` are different memory; it must emit reads from `x`'s memory.

This is how you portably implement endianness detection, hex-dump tools, and serialization.

---

## What Counts as a "Compatible Type"

A few subtleties:

- `int` and `long` are not compatible, even if they're the same size on your platform. `int *` and `long *` cannot alias.
- `int` and `unsigned int` are compatible (signed/unsigned of the same type). `int *` and `unsigned int *` can alias.
- Different struct types are not compatible, even with identical fields. `struct Point *` and `struct Other { int x, y; } *` cannot alias.
- `void *` is compatible with everything in the sense that conversions are allowed; but accessing through `void *` requires a typed dereference (cast first), and the typed access follows the rules.

Be conservative: if two pointer types look different, assume they don't alias.

---

## Why The Strict Aliasing Rule Exists

It exists for optimization. Without it, the compiler must assume that any write through any pointer might affect any other pointer's target. That severely limits register-keeping, reordering, and other optimizations.

With strict aliasing, the compiler can keep an `int` in a register across a `float *` write, knowing the write can't affect the `int`. Major speedups in numerical code.

The price: rare but real UB when the rule is broken.

---

## How to Comply: Practical Rules

1. **Use `memcpy` for type punning.** Always safe; optimized to a single move.
2. **Use unions for type-puning in C** (not C++). Documented as allowed in C.
3. **Don't cast pointers between incompatible types and dereference.** This is the canonical violation.
4. **`char *` (and `unsigned char *`) can alias anything.** Use them for byte-level inspection.
5. **Enable `-fno-strict-aliasing`** if you can't fix all violations (slows code slightly, but safe). Some big codebases use this as a safety net.

---

## A Subtle Case: Reading Bytes of a Struct

```c
struct Point { int x, y; };
struct Point p = {3, 4};
unsigned char *bytes = (unsigned char *)&p;
for (int i = 0; i < sizeof(p); i++) printf("%02X ", bytes[i]);
```

OK — `unsigned char *` can alias anything. We're reading the bytes of `p`. The output shows the bytes (including any padding).

The compiler doesn't optimize away the loop based on aliasing.

---

## A Subtle Case: Writing Through a `char *`

```c
int x = 0;
char *p = (char *)&x;
p[0] = 0x42;
printf("%d\n", x);    // OK; reads 0x00000042 (or 0x42000000 on big-endian)
```

Writing through `char *` is also allowed by the exception. The compiler emits a memory write; the next read of `x` sees the modified bytes.

This is a portable way to modify individual bytes of a multi-byte value.

---

## Detection

Most compilers will warn about obvious strict aliasing violations:

```c
float f = 3.14f;
int *p = (int *)&f;     // warning: dereferencing type-punned pointer breaks strict aliasing
```

`-Wstrict-aliasing` (GCC) enables this warning at various levels (`=1`, `=2`, `=3`).

UndefinedBehaviorSanitizer (`-fsanitize=undefined`) catches strict aliasing at runtime in some cases.

For full safety: pass `-fno-strict-aliasing` and prepare to accept some performance loss. The Linux kernel does this.

---

## A Real Example: `restrict` and Strict Aliasing

C99 added the `restrict` keyword:

```c
void *memcpy(void * restrict dst, const void * restrict src, size_t n);
```

`restrict` tells the compiler "this pointer is the only access to its memory in this scope." The compiler can optimize knowing no aliasing occurs.

Strict aliasing is a default rule for type-based aliasing; `restrict` is an explicit assertion that overrides the default conservative behavior for `void *` and other type-compatible pointers.

For most code, you don't need `restrict`. For high-performance numerical kernels, marking pointers `restrict` can enable significant SIMD optimizations.

---

## When Aliasing Matters Most

Strict aliasing matters most when you want to:

1. **Inspect the bits of a float as an int** (or vice versa). Use `memcpy`.
2. **Treat a buffer of bytes as a structured object.** Use `memcpy` to copy into a struct of the appropriate type, then access.
3. **Implement endianness conversion.** Use `unsigned char *` to read bytes.
4. **Implement low-level network or file I/O.** Read bytes; assemble into target types with explicit shift/OR or `memcpy`.

All of these can be done safely. The pattern is: byte-level access through `char *` is always OK; type-level access requires the right type.

---

## Exercises

**Exercise 9.05.1** — Write the float-to-int reinterpretation using `memcpy`. Compile and verify it produces the expected bit pattern (~0x4048F5C3 for 3.14f).

**Exercise 9.05.2** — Write the same using a `(int *)` cast. Compile with `-O2` and observe the warning.

**Exercise 9.05.3** — Why is `unsigned char *` allowed to alias anything? What kinds of code would break if this exception didn't exist?

**Exercise 9.05.4** — Use a union for type punning. Compile with `-Wall`. Verify no warnings.

**Exercise 9.05.5** — Run a benchmark of `memcpy`-based type punning vs `(int *)`-cast type punning. Are they the same speed? Why?

---

Next: `06-uninitialized-reads.md` — reading memory that hasn't been initialized.
