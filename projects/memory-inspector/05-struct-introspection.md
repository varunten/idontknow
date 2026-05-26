# Project: Memory Inspector

## 05 — Struct Introspection

Apply the inspector to a struct. Identify which bytes correspond to which fields. See the padding.

---

## Example: A Simple Struct

```c
struct Mixed {
    char  a;
    int   b;
    char  c;
};

struct Mixed m = {0x41, 0x12345678, 0x42};
inspect(&m, sizeof(m));
```

`sizeof(struct Mixed) = 12` on x86-64 (Stage 6.03). Bytes:

```
Address: 0x7ffe...  Size: 12 bytes
Bytes:   41 ?? ?? ?? 78 56 34 12 42 ?? ?? ??
```

Where `??` is padding. Padding bytes are not initialized; their values are whatever was on the stack.

Match the bytes to the layout:

```
Offset  Bytes        Field
0       41           a (char)
1-3     ?? ?? ??     padding
4-7     78 56 34 12  b (int, little-endian)
8       42           c (char)
9-11    ?? ?? ??     padding
```

The inspector's output shows you the full picture, including padding bytes — which would otherwise be invisible.

---

## Connecting to `offsetof`

Use `offsetof` to verify:

```c
#include <stddef.h>

printf("a at offset %zu (size 1)\n", offsetof(struct Mixed, a));
printf("b at offset %zu (size 4)\n", offsetof(struct Mixed, b));
printf("c at offset %zu (size 1)\n", offsetof(struct Mixed, c));
```

Output:

```
a at offset 0 (size 1)
b at offset 4 (size 4)
c at offset 8 (size 1)
```

Cross-reference with the inspector's byte dump: at offset 0 is `41` (a), at offset 4-7 is `78 56 34 12` (b), at offset 8 is `42` (c). The bytes at 1-3 and 9-11 are padding.

---

## Inspecting Each Field Separately

You can also inspect individual fields:

```c
inspect(&m.b, sizeof(m.b));
```

This shows just the 4 bytes of `m.b`:

```
Address: 0x7ffe...  Size: 4 bytes
Bytes:   78 56 34 12
uint8_t: [120, 86, 52, 18]
uint32_t (LE): 0x12345678
uint32_t (BE): 0x78563412
```

The address is `offsetof(struct Mixed, b) = 4` greater than `&m`. The bytes match what we saw in the full struct dump.

---

## Identifying Padding

Padding bytes have indeterminate values — whatever was on the stack. If you `memset` the struct to a known value first:

```c
struct Mixed m;
memset(&m, 0xCC, sizeof(m));    // fill with 0xCC
m.a = 0x41;
m.b = 0x12345678;
m.c = 0x42;
inspect(&m, sizeof(m));
```

Output:

```
Bytes:   41 cc cc cc 78 56 34 12 42 cc cc cc
```

The padding bytes are now `cc` (because we memset, and assignment to fields doesn't touch the padding). This makes padding immediately visible.

For production code, `memset` is sometimes used to zero-initialize the padding (`memset(&m, 0, sizeof(m))`). This prevents information leaks when the struct is sent over a network or written to a file.

---

## A More Complex Struct

```c
struct Big {
    char    a;
    double  b;
    int     c;
    char    d[5];
};

struct Big big = {.a = 'A', .b = 3.14, .c = 100, .d = "hello"};
inspect(&big, sizeof(big));
```

Layout (from Stage 6.03 algorithm):

```
Offset  Size  Field
0       1     a
1-7     7     padding
8       8     b
16      4     c
20      5     d[5]
25      7     trailing padding
```

`sizeof(struct Big) = 32`.

The inspector's bytes:

```
Bytes:   41 ?? ?? ?? ?? ?? ?? ??  1f 85 eb 51 b8 1e 09 40
         64 00 00 00 68 65 6c 6c  6f ?? ?? ?? ?? ?? ?? ??
```

(Showing 2 rows of 16 for clarity. `??` is unspecified.)

- Bytes 0: `41` = 'A' (a).
- Bytes 1-7: padding.
- Bytes 8-15: `1f 85 eb 51 b8 1e 09 40` = IEEE-754 double for 3.14 (little-endian).
- Bytes 16-19: `64 00 00 00` = 100 (little-endian int).
- Bytes 20-24: `68 65 6c 6c 6f` = "hello".
- Bytes 25-31: trailing padding (7 bytes to align next struct).

Decoding by inspection — the inspector makes this visible. Without it, you'd guess at struct layout from `sizeof` and `offsetof` alone.

---

## A Common Use: Debugging Serialization

```c
struct PacketHeader {
    uint8_t  type;
    uint16_t length;
    uint32_t timestamp;
};

struct PacketHeader pkt = {.type = 1, .length = 256, .timestamp = 0xAABBCCDD};
inspect(&pkt, sizeof(pkt));
```

Layout (with padding):

```
Offset  Bytes        Field
0       01           type
1       ??           padding
2-3     00 01        length (little-endian, value 256 = 0x100)
4-7     dd cc bb aa  timestamp
```

`sizeof = 8`.

Now if you `fwrite(&pkt, sizeof(pkt), 1, file)`, the file contains those 8 bytes including the padding. A reader expecting a 7-byte packet would be confused.

This is exactly the kind of bug the inspector helps you find. Connect to Stage 6.08 (struct as a binary format) — the manual serialization advice.

---

## Exercises

**Exercise** — Define a struct with `char`, `int`, `char` fields. Initialize it, inspect, identify the padding. Verify the offsets with `offsetof`.

**Exercise** — `memset` the struct to `0xCC` before initializing. Confirm the padding bytes appear as `cc` in the inspector.

**Exercise** — Reorder the fields to minimize padding. Compare `sizeof` and the inspector output before and after.

**Exercise** — Define a struct with a `double` field. Inspect. Verify the 8 bytes of the double match its IEEE-754 representation (Stage 2.12).

**Exercise** — A program writes a struct to a binary file. Use the inspector on the struct in memory and compare to a hex dump of the file. Are they identical (assuming same endianness)?

---

Next: `06-integration-and-live-demonstration.md` — putting it all together with diverse test cases.
