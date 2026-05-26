# 6.05 — Packed Structs and Their Cost

## The Problem This File Solves

Sometimes you genuinely need a struct with **no padding** — typically to match an external binary format. The GCC/Clang attribute `__attribute__((packed))` removes all padding. This file explains the syntax, the use cases, and the performance and UB hazards.

---

## The Syntax

```c
struct __attribute__((packed)) Header {
    char    magic;
    int     length;
    char    type;
};
```

The `__attribute__((packed))` modifier tells GCC/Clang to lay out the struct without any padding. The layout becomes:

```
Offset  Size  Field
0       1     magic
1       4     length    (no padding before; might be misaligned!)
5       1     type
```

`sizeof(struct Header) = 6`. No interior padding, no trailing padding. The price: `length` is at offset 1, which is not aligned to 4 bytes.

MSVC syntax differs:

```c
#pragma pack(push, 1)
struct Header { char magic; int length; char type; };
#pragma pack(pop)
```

Same effect: no padding.

---

## When To Use Packed

The legitimate cases:

### 1. Reading a Binary File Format

A file format spec says: "First byte is magic, next 4 bytes are length (little-endian), next byte is type." If you define a struct without packing, the compiler may insert padding to align the int, and you'd read the wrong bytes.

```c
struct __attribute__((packed)) FileHeader {
    uint8_t  magic;
    uint32_t length;
    uint8_t  type;
};

FILE *f = fopen("data.bin", "rb");
struct FileHeader hdr;
fread(&hdr, 1, sizeof(hdr), f);
// hdr.magic, hdr.length, hdr.type now hold the bytes from the file
```

Without packing, `sizeof(struct FileHeader)` would be 12 (with padding), and `fread` would read 12 bytes — overshooting the actual header by 6 bytes.

### 2. Network Protocols

```c
struct __attribute__((packed)) TcpHeader {
    uint16_t src_port;
    uint16_t dst_port;
    uint32_t seq_num;
    uint32_t ack_num;
    uint16_t flags;
    uint16_t window;
    uint16_t checksum;
    uint16_t urgent_ptr;
};
```

TCP header bytes are defined by the protocol. The struct must match the exact byte layout.

### 3. Hardware Registers

Memory-mapped devices have register layouts defined by the hardware. A misalignment would address the wrong register.

---

## The Cost: Misaligned Access

When a packed struct's field is not naturally aligned, accessing it requires the CPU to perform a misaligned load or store.

On x86-64: misaligned access works but may be slower. The CPU might issue two reads if the value crosses a cache-line or page boundary.

On strict-alignment platforms (some ARM, MIPS, SPARC): misaligned access **traps**. The CPU raises an exception; the OS may emulate the access in software (very slow) or kill the process.

**Compilers know about packed structs and generate "safe" access code for them.** On x86-64, GCC emits a normal `mov` instruction that handles misalignment in hardware. On strict-alignment ARM, GCC emits byte-by-byte reads to assemble the value, which is slow but correct.

The cost compared to unpacked access:

- x86-64: marginal (~10% slowdown for misaligned values, 0% for accidentally-aligned ones).
- ARM with hardware misalignment support: similar to x86-64.
- Strict-alignment systems: 4–8× slower per access.

---

## The UB Trap: Pointers to Packed Fields

This is the dangerous part.

```c
struct __attribute__((packed)) Header {
    char     a;
    int      b;      // at offset 1 — misaligned
} h;

int *p = &h.b;        // p is a misaligned int *
int x = *p;           // UB!
```

Taking a pointer to a misaligned field gives you a regular `int *` — but the address is not a multiple of 4. Dereferencing it through the pointer is UB.

The compiler emits aligned-access code when it sees `*p`. On strict-alignment platforms, the result crashes. On x86-64, it may "work" but UBSan with `-fsanitize=alignment` reports the violation.

The fix: use `memcpy` for misaligned access, or access through the struct directly (`h.b`, which the compiler knows is misaligned and handles correctly).

```c
int x;
memcpy(&x, &h.b, sizeof(int));   // safe: byte-by-byte copy, no alignment requirement
```

Or use a temporary:

```c
int tmp = h.b;        // compiler knows h.b is misaligned, generates safe code
int *p = &tmp;        // p is to a regular int — properly aligned
```

> **[UNDEFINED BEHAVIOR]**
>
> Taking the address of a field of a packed struct and dereferencing it through a non-packed pointer type is undefined behavior. The pointer has the type of a normally-aligned object, but the address doesn't satisfy the alignment requirement. Always access packed-struct fields through the struct's name (`obj.field`) or via `memcpy`.

---

## Mixing Packed and Unpacked

You can have packed and unpacked structs in the same program. A pointer to a packed struct is still a pointer; the compiler tracks the type and generates appropriate access code.

```c
struct __attribute__((packed)) Packed { char a; int b; };
struct Normal { char a; int b; };

// Both are valid; layouts differ.
sizeof(struct Packed);    // 5
sizeof(struct Normal);    // 8 (3 bytes padding before b)
```

When you `memcpy` a packed struct, you copy 5 bytes; when you `memcpy` a normal struct, you copy 8.

---

## A Better Pattern: Manual Byte-by-Byte Reading

For maximum portability (across compilers and architectures), avoid packed structs entirely and serialize each field manually:

```c
struct FileHeader { uint8_t magic; uint32_t length; uint8_t type; };

bool read_header(FILE *f, struct FileHeader *hdr) {
    unsigned char buf[6];
    if (fread(buf, 1, 6, f) != 6) return false;
    hdr->magic  = buf[0];
    hdr->length = (uint32_t)buf[1] | ((uint32_t)buf[2] << 8) | ((uint32_t)buf[3] << 16) | ((uint32_t)buf[4] << 24);
    hdr->type   = buf[5];
    return true;
}
```

The struct itself is unpacked (and may have padding); the field values are correct. Reading is explicit about endianness and field order.

This is more code than `fread(&hdr, sizeof(hdr), 1, f)` on a packed struct, but:

- Portable across all platforms.
- Endianness-correct (the explicit shifts assemble a little-endian value).
- No UB from misaligned pointers.

For one-off reads, the packed-struct approach is fine. For libraries and portable code, manual reading is the right pattern.

---

## What Packing Doesn't Do

Packing does **not**:

- Change endianness (you still need explicit byte-swap on big-endian systems for cross-platform formats).
- Compress data (it just removes the gaps; the field bytes themselves are unchanged).
- Affect bit-fields (those have their own layout rules).
- Make the struct safe to memcpy across systems (different compilers may interpret packed differently; alignment requirements still vary).

Packing solves one specific problem: forcing the byte layout to be a particular form. For binary I/O, this is usually enough; for general portability, it's not.

---

## Performance Tip: Pack Only the Specific Field

Sometimes you only need one field unaligned. You can mix packed and unpacked:

```c
struct {
    int      aligned_field;
    struct __attribute__((packed)) {
        char a;
        int  b;          // misaligned
    } packed_part;
    int      another_aligned_field;
} mixed;
```

The outer struct is normally aligned. The nested anonymous struct is packed, and the `b` field within it is misaligned. Access to `aligned_field` and `another_aligned_field` is fast; only `packed_part.b` is slow.

This is occasionally useful but usually overkill. Prefer the manual serialization approach for cleaner code.

---

## Verifying Packed Layout

```c
#include <stdio.h>
#include <stddef.h>

struct __attribute__((packed)) Hdr {
    uint8_t  magic;
    uint32_t length;
    uint8_t  type;
};

int main(void) {
    printf("sizeof(Hdr) = %zu\n", sizeof(struct Hdr));
    printf("offset of magic  = %zu\n", offsetof(struct Hdr, magic));
    printf("offset of length = %zu\n", offsetof(struct Hdr, length));
    printf("offset of type   = %zu\n", offsetof(struct Hdr, type));
    return 0;
}
```

Output:

```
sizeof(Hdr) = 6
offset of magic  = 0
offset of length = 1
offset of type   = 5
```

Compare to unpacked (12 bytes with padding). The packing reduced the size by 50%, at the cost of misaligned `length`.

---

## Exercises

**Exercise 6.5.1** — Define a normal and a packed version of the same struct. Print `sizeof` for each. Confirm the packed version is smaller.

**Exercise 6.5.2** — Use a packed struct to read a 12-byte network packet from a buffer. Verify the field values match the byte pattern.

**Exercise 6.5.3** — Construct a UB: take the address of a misaligned field of a packed struct, assign to an `int *`, dereference. Run under `-fsanitize=undefined`. Show the UBSan output.

**Exercise 6.5.4** — Replace a packed-struct read with a manual byte-by-byte reader. Compare the two implementations for clarity and portability.

**Exercise 6.5.5** — On a strict-alignment architecture (or under `-fsanitize=alignment`), what happens when you dereference a misaligned pointer? Describe the failure mode.

---

Next: `06-offsetof-and-sizeof.md` — these two operators in detail, and how to use them.
