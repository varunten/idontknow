# Project: Memory Inspector

## 01 — Casting Pointers to Bytes

The first step: view any pointer as a sequence of bytes for inspection.

---

## The Cast

```c
const unsigned char *bytes = (const unsigned char *)ptr;
```

`unsigned char *` is the one pointer type C explicitly permits to alias **any** object type (Stage 9.05). Accessing bytes of an `int`, `float`, struct, etc. through `unsigned char *` is fully defined behavior.

The `const` honors the function signature (`const void *ptr`) — we won't modify the bytes, only read.

---

## Printing the Bytes

```c
void inspect(const void *ptr, size_t len) {
    const unsigned char *bytes = (const unsigned char *)ptr;
    printf("Address: %p  Size: %zu bytes\n", ptr, len);
    printf("Bytes:   ");
    for (size_t i = 0; i < len; i++) {
        printf("%02x ", bytes[i]);
    }
    printf("\n");
}
```

This is the foundation. Output for `int x = 0x12345678`:

```
Address: 0x7ffe1234abc0  Size: 4 bytes
Bytes:   78 56 34 12
```

The low-order byte (`0x78`) first — little-endian.

---

## Adding the `uint8_t[]` Interpretation

Same bytes, decimal:

```c
printf("uint8_t: [");
for (size_t i = 0; i < len; i++) {
    printf("%u%s", bytes[i], (i + 1 < len) ? ", " : "");
}
printf("]\n");
```

For `int x = 0x12345678`:

```
uint8_t: [120, 86, 52, 18]
```

`120 = 0x78`, `86 = 0x56`, etc. Same bytes, decimal output.

---

## Why Not Cast Directly to Other Types

A tempting shortcut:

```c
uint32_t *p = (uint32_t *)ptr;
printf("uint32_t: 0x%08X\n", *p);
```

This casts the pointer and dereferences. Two problems:

1. **Alignment**: if `ptr` is not aligned to 4 bytes (and we passed an interior byte of some larger struct), this is UB (Stage 9.05).
2. **Strict aliasing**: accessing an object through a pointer of incompatible type is UB.

The safe alternative: use `memcpy` (next file).

For now: byte-level access through `unsigned char *` is the safest, most portable foundation.

---

## What We Have So Far

```c
#include <stdio.h>
#include <stddef.h>

void inspect(const void *ptr, size_t len) {
    const unsigned char *bytes = (const unsigned char *)ptr;
    printf("Address: %p  Size: %zu bytes\n", ptr, len);
    printf("Bytes:   ");
    for (size_t i = 0; i < len; i++) {
        printf("%02x ", bytes[i]);
    }
    printf("\n");
    printf("uint8_t: [");
    for (size_t i = 0; i < len; i++) {
        printf("%u%s", bytes[i], (i + 1 < len) ? ", " : "");
    }
    printf("]\n");
}

int main(void) {
    int x = 0x12345678;
    inspect(&x, sizeof(x));
    return 0;
}
```

Output:

```
Address: 0x7ffe1234abc0  Size: 4 bytes
Bytes:   78 56 34 12
uint8_t: [120, 86, 52, 18]
```

Two interpretations: bytes in hex and bytes in decimal. The next files add integer, float, and string interpretations.

---

## Exercises

**Exercise** — Run the code above with `int x = 0x12345678`. Confirm the byte order matches your machine's endianness.

**Exercise** — Pass a `double d = 1.0`. What bytes does the inspector show? Compare to the IEEE-754 encoding from Stage 2.

**Exercise** — Why must the cast be to `const unsigned char *` rather than `const char *`? (Hint: signedness affects the comparisons we'll use later.)

---

Next: `02-interpreting-bytes-as-integers.md` — reading bytes as multi-byte integers with `memcpy`.
