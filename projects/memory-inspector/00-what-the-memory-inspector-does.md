# Project: Memory Inspector

## 00 — What the Memory Inspector Does

This project builds a small library that, given a pointer and a size, prints the raw bytes plus multiple **type interpretations**: as `uint8_t[]`, as little- and big-endian `uint32_t`, as IEEE-754 `float`, as a null-terminated string (if valid). The goal: make the relationship between raw bytes and typed values visible.

After this project, you should:

- Be comfortable casting between pointer types safely (via `unsigned char *` and `memcpy`).
- Be able to extract floating-point fields manually with bit operations.
- Understand strict aliasing well enough to use it correctly (Stage 9.05).
- Have a debugging utility you can drop into any project.

---

## What the Output Looks Like

```c
int x = 0x12345678;
inspect(&x, sizeof(x));
```

Output:

```
Address: 0x7ffe1234abc0  Size: 4 bytes
Bytes:   78 56 34 12
uint8_t: [120, 86, 52, 18]
uint32_t (LE): 0x12345678
uint32_t (BE): 0x78563412
float (LE):    5.690456e-28
float (BE):    1.737175e+34
String:        (no null terminator within 4 bytes)
```

Each "interpretation" is a different way to read the same 4 bytes.

For different inputs, different interpretations may be meaningful:

- An `int` array: the `uint32_t` interpretations are natural.
- A `float`: the float interpretations match.
- A `char[]`: the string interpretation is meaningful.

The inspector doesn't know what type the bytes "really" are — it shows everything, and the human decides which interpretation matches their intent.

---

## Why This Matters

When debugging low-level code, you frequently look at "what's at this address?" Tools like `gdb` show memory in various forms, but using them well requires understanding the relationship between raw bytes and typed views.

The memory inspector is a controlled, self-built version of `gdb`'s `x` command. Building it teaches:

1. **The byte-level reality of objects**. An `int 0x12345678` is the bytes `78 56 34 12` on a little-endian machine, period.
2. **Endianness matters when interpreting bytes as values**. Same bytes, different endianness, different numbers.
3. **Strict aliasing is real**. You can't just cast `unsigned char *` to `int *` and dereference — but `memcpy` is safe.
4. **Floating-point decoding from bits is mechanical**. Sign, exponent, mantissa — extract with shifts and masks.

---

## The Design

```c
// inspect.h
void inspect(const void *ptr, size_t len);
```

A single function. Takes a `void *` (any address) and a length. Prints all interpretations.

The implementation will:

1. Cast `ptr` to `const unsigned char *` for byte-level access.
2. Print the raw bytes.
3. For the first 4 bytes (if available): interpret as little-endian and big-endian `uint32_t`, and as `float` (both endiannesses).
4. Walk the buffer looking for a null terminator; if found and all preceding bytes are printable, print as a string.

The first ~50 bytes of each interpretation are printed (longer values truncated). The function works for any pointer; the caller is responsible for passing valid lengths.

---

## Module Breakdown

The project is structured as:

- `01`: casting pointers to bytes. The `unsigned char *` discipline.
- `02`: interpreting bytes as integers. `memcpy`-based reads for safety.
- `03`: interpreting bytes as a float. Field extraction.
- `04`: string interpretation. Validity checks.
- `05`: struct introspection. Connecting layout to bytes.
- `06`: integration and live demonstration.

By the end, you'll have a working `inspect` function and 5+ test cases exercising different data types.

---

## Sample Test Cases

```c
int main(void) {
    int x = 0x12345678;
    inspect(&x, sizeof(x));

    float f = 3.14f;
    inspect(&f, sizeof(f));

    const char *s = "Hello";
    inspect(s, strlen(s) + 1);

    struct Point { int x, y; } p = {10, 20};
    inspect(&p, sizeof(p));

    return 0;
}
```

Each call prints different interpretations. The struct case shows how multiple fields lay out in memory.

---

## What This Project Doesn't Do

For simplicity:

- No detection of "what type the bytes are." The user calls `inspect` knowing what they passed.
- No pretty-printing for nested types (a struct of structs isn't recursively explored).
- No handling of arrays of arbitrary types.
- No GUI; pure stdout.

Extensions in `06`.

---

## Exercises

**Exercise** — Without writing code, predict the output of `inspect(&x, 4)` where `x` is `int x = 1;`. Specifically: what are the 4 bytes? What is the little-endian `uint32_t`? The big-endian?

**Exercise** — For a `float f = 1.0f`, what bit pattern does the inspector show? (You computed this in Stage 2.) Cross-check.

**Exercise** — Sketch the design of a `inspect` function. What parameters does it take? What does it return?

---

Next: `01-casting-pointers-to-bytes.md` — the foundation, viewing any object as bytes.
