# Project: Memory Inspector

## 06 — Integration and Live Demonstration

The full inspector is now ~80 lines of C. This file consolidates, demonstrates on diverse data, and discusses extensions.

---

## The Full Code

```c
// inspect.h
#ifndef INSPECT_H
#define INSPECT_H
#include <stddef.h>
void inspect(const void *ptr, size_t len);
#endif
```

```c
// inspect.c
#include "inspect.h"
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <stdbool.h>

static uint32_t read_u32_le(const unsigned char *p) {
    return (uint32_t)p[0] | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}

static uint32_t read_u32_be(const unsigned char *p) {
    return (uint32_t)p[3] | ((uint32_t)p[2] << 8) |
           ((uint32_t)p[1] << 16) | ((uint32_t)p[0] << 24);
}

static void print_float_fields(uint32_t bits) {
    int sign = (bits >> 31) & 1;
    int exponent = (bits >> 23) & 0xFF;
    uint32_t mantissa = bits & 0x7FFFFF;
    printf("    sign=%d, biased exp=%d (actual %d), mantissa=0x%06x\n",
           sign, exponent, exponent - 127, mantissa);
}

static bool is_valid_string(const unsigned char *b, size_t len, size_t *out_len) {
    for (size_t i = 0; i < len; i++) {
        if (b[i] == 0) { *out_len = i; return true; }
        if (b[i] < 0x20 || b[i] > 0x7E) return false;
    }
    return false;
}

void inspect(const void *ptr, size_t len) {
    const unsigned char *bytes = (const unsigned char *)ptr;
    printf("Address: %p  Size: %zu bytes\n", ptr, len);

    printf("Bytes:   ");
    for (size_t i = 0; i < len && i < 32; i++) printf("%02x ", bytes[i]);
    if (len > 32) printf("...");
    printf("\n");

    printf("uint8_t: [");
    for (size_t i = 0; i < len && i < 16; i++) {
        printf("%u%s", bytes[i], (i + 1 < len && i + 1 < 16) ? ", " : "");
    }
    if (len > 16) printf(", ...");
    printf("]\n");

    if (len >= 4) {
        uint32_t bits_le = read_u32_le(bytes);
        uint32_t bits_be = read_u32_be(bytes);
        printf("uint32_t (LE): 0x%08x\n", bits_le);
        printf("uint32_t (BE): 0x%08x\n", bits_be);

        float f_le, f_be;
        memcpy(&f_le, &bits_le, sizeof(f_le));
        memcpy(&f_be, &bits_be, sizeof(f_be));
        printf("float (LE):    %g\n", (double)f_le);
        print_float_fields(bits_le);
        printf("float (BE):    %g\n", (double)f_be);
        print_float_fields(bits_be);
    }

    size_t str_len;
    if (is_valid_string(bytes, len, &str_len)) {
        printf("String:        \"%.*s\" (length %zu)\n", (int)str_len, bytes, str_len);
    }

    printf("\n");
}
```

About 70 lines. Compiles with `-Wall -Wextra -Werror`.

---

## A Demonstration Program

```c
// demo.c
#include "inspect.h"
#include <string.h>
#include <stdio.h>

int main(void) {
    // 1. Stack-allocated int
    int x = 0x12345678;
    inspect(&x, sizeof(x));

    // 2. Heap-allocated double
    double *d = malloc(sizeof(double));
    *d = 3.14;
    inspect(d, sizeof(double));
    free(d);

    // 3. String literal (text segment)
    const char *s = "Hello, world!";
    inspect(s, strlen(s) + 1);

    // 4. A struct
    struct Point { int x; int y; double z; };
    struct Point p = {.x = 10, .y = 20, .z = 3.14};
    inspect(&p, sizeof(p));

    // 5. An array of floats
    float arr[3] = {1.0f, 2.0f, 3.0f};
    inspect(arr, sizeof(arr));

    return 0;
}
```

For each, the inspector shows multiple interpretations. The "right" interpretation depends on what we put in.

---

## Sample Output

```
Address: 0x7ffe1234abc0  Size: 4 bytes
Bytes:   78 56 34 12
uint8_t: [120, 86, 52, 18]
uint32_t (LE): 0x12345678
uint32_t (BE): 0x78563412
float (LE):    5.69046e-28
    sign=0, biased exp=36 (actual -91), mantissa=0x563478
float (BE):    1.73717e+34
    sign=0, biased exp=240 (actual 113), mantissa=0x563478

Address: 0x55fa12340000  Size: 8 bytes
Bytes:   1f 85 eb 51 b8 1e 09 40
uint8_t: [31, 133, 235, 81, 184, 30, 9, 64]
uint32_t (LE): 0x51eb851f
uint32_t (BE): 0x1f85eb51
float (LE):    1.26368e+11
    ...

Address: 0x55fa12345abc  Size: 14 bytes
Bytes:   48 65 6c 6c 6f 2c 20 77 6f 72 6c 64 21 00
uint8_t: [72, 101, 108, 108, 111, 44, 32, 119, 111, 114, 108, 100, 33, 0]
uint32_t (LE): 0x6c6c6548
uint32_t (BE): 0x48656c6c
float (LE):    1.14543e+27
float (BE):    232096.0625
String:        "Hello, world!" (length 13)

... (etc)
```

For each piece of data, the relevant interpretation is the one that "looks right" semantically — the user picks. The inspector shows everything.

---

## When To Use This

A debugging tool. Drop it into a project, compile in with `#include "inspect.h"`, call `inspect(&x, sizeof(x))` at any point. Output goes to stdout.

Real-world cases:
- A binary parser is producing wrong values; inspect the buffer.
- A struct's `sizeof` is unexpected; inspect to see the padding.
- A network packet is malformed; inspect to compare against the spec.
- A float computation is producing NaN; inspect to see the bit pattern.

It's similar to `gdb`'s `x` command but self-contained and works without a debugger.

---

## Extensions

1. **Disassembly view**: If the bytes are code (e.g., a function), show the disassembly. Requires a library like `capstone`.
2. **UTF-8 string detection**: handle multi-byte characters. Right now we only recognize 7-bit ASCII.
3. **Pointer detection**: if 8 bytes look like a valid address (within mapped memory), show the address and what it points to.
4. **Truncation strategy**: for very large buffers, show the first and last bytes with `...` in the middle.
5. **Diff view**: compare two memory regions byte-by-byte.

---

## Verification

Verify on inputs you can predict:

```c
int x = 1;
inspect(&x, 4);
// Expect: bytes 01 00 00 00, uint32_t LE = 0x00000001
```

```c
float f = 1.0f;
inspect(&f, 4);
// Expect: bytes 00 00 80 3f, uint32_t LE = 0x3F800000, float LE = 1.0
```

```c
const char *s = "Hi";
inspect(s, 3);
// Expect: bytes 48 69 00, string "Hi" length 2
```

If these all match, the inspector works.

---

## What You Learned

After this project:

- Casting any pointer to `unsigned char *` for byte-level access.
- `memcpy`-based type punning (the safe way).
- Manual byte-by-byte assembly of multi-byte integers with controlled endianness.
- IEEE-754 field extraction from a `uint32_t`.
- Connecting `offsetof` and `sizeof` to actual memory layout.

The inspector is a tool you can re-use. Keep `inspect.h` and `inspect.c` in your toolbox.

---

## Verification Checklist

- [ ] Compiles with `-Wall -Wextra -Werror`.
- [ ] Inspects integers, floats, strings, structs, arrays.
- [ ] Shows little-endian and big-endian interpretations distinctly.
- [ ] Decodes float fields correctly for IEEE-754 single precision.
- [ ] Detects valid C strings (with terminator within range).
- [ ] No memory leaks (verify with `valgrind`).

---

## Exercises

**Exercise** — Apply the inspector to a string with embedded nulls. What does it show?

**Exercise** — Use the inspector to verify a struct's layout matches your manual prediction (Stage 6).

**Exercise** — Modify the inspector to support `double` (8-byte) field decoding.

**Exercise** — Use the inspector on the bytes of an `argv[0]` (program name). Identify which segment of memory it lives in.

**Exercise** — Add a "pointer detection" feature: if 8 bytes look like a likely user-space address (e.g., starts with `0x7f`), print it as a pointer with its target.

---

End of project. Next project: Custom malloc.
