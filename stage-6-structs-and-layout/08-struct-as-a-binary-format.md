# 6.08 — Struct as a Binary Format

## The Problem This File Solves

A natural-looking idea: declare a struct that "matches" your file format, then `fread(&s, sizeof(s), 1, file)` and read all the fields at once. This usually fails for three reasons: padding makes the struct's bytes not match the file; endianness may differ; alignment of the struct's base address may not match the file. This file shows the failure modes and the correct pattern.

---

## The Tempting Pattern

```c
struct Header {
    uint32_t magic;
    uint32_t version;
    uint64_t length;
    char     name[16];
};

FILE *f = fopen("data.bin", "rb");
struct Header hdr;
fread(&hdr, sizeof(hdr), 1, f);
fclose(f);
```

The file's first 32 bytes should be: 4 bytes magic, 4 bytes version, 8 bytes length, 16 bytes name. The struct's `sizeof` is 32 (no padding, since the field sizes already align naturally). The `fread` should work, right?

It often does — on x86-64 Linux. But it's a trap. Three things can go wrong, and they go wrong silently.

---

## Failure 1: Padding

If the struct has any interior padding, the in-memory layout doesn't match the file:

```c
struct Header {
    uint32_t magic;
    uint64_t length;      // 4 bytes padding inserted before this on x86-64
    char     name[16];
};
```

`sizeof(struct Header) = 32` (because of the padding). The file may have only 28 bytes (no padding in the spec). `fread` would read 32 bytes but the file format had 28, misaligning subsequent reads.

Or, the file may have padding that you didn't account for — same problem in reverse.

The fix attempts: use `__attribute__((packed))` (Stage 6.05) to eliminate padding. But this has its own costs and may still not match exactly across compilers.

---

## Failure 2: Endianness

Multi-byte integers may be little-endian (x86), big-endian (network order), or middle-endian (rare). The file's byte order may not match the host's:

```c
struct Header { uint32_t magic; };

// File contains bytes: 0xCA 0xFE 0xBA 0xBE
// On a little-endian host: hdr.magic = 0xBEBAFECA
// On a big-endian host:    hdr.magic = 0xCAFEBABE
```

If the file format specifies "magic in big-endian" and you're reading on a little-endian host, the `fread` gives you the bytes in the wrong order. You'd need to byte-swap after reading.

This affects every multi-byte field. Single-byte fields (`char`, `uint8_t`) are unaffected.

---

## Failure 3: Alignment

`fread(&hdr, sizeof(hdr), 1, f)` writes to the address `&hdr`. If `hdr` is a local variable, the compiler ensures it's aligned. But if you're reading into a byte buffer and casting:

```c
char buf[64];
fread(buf, 1, sizeof(buf), f);
struct Header *p = (struct Header *)buf;
uint32_t magic = p->magic;     // UB if buf is not aligned for struct Header
```

On x86-64, misaligned access is usually OK (with performance penalty). On strict-alignment ARM, it can fault.

The fix: ensure the buffer is aligned (`alignas(struct Header) char buf[64];`) or use `memcpy` to copy from the buffer into a properly-aligned struct.

---

## Failure 4 (Subtle): Compiler Differences

Even with the same source, two compilers may lay out a struct differently. Different versions of the same compiler may differ. Different platforms certainly differ.

Code that "works" on Linux x86-64 with GCC may fail on Windows MSVC because `long` is 4 bytes on Windows but 8 on Linux, shifting all subsequent fields.

---

## The Correct Pattern: Field-by-Field Serialization

Read into a buffer; extract each field manually with known size and endianness:

```c
struct Header { uint32_t magic; uint32_t version; uint64_t length; char name[16]; };

bool read_header(FILE *f, struct Header *hdr) {
    unsigned char buf[32];
    if (fread(buf, 1, 32, f) != 32) return false;

    hdr->magic =   (uint32_t)buf[0] | ((uint32_t)buf[1] << 8) |
                   ((uint32_t)buf[2] << 16) | ((uint32_t)buf[3] << 24);
    hdr->version = (uint32_t)buf[4] | ((uint32_t)buf[5] << 8) |
                   ((uint32_t)buf[6] << 16) | ((uint32_t)buf[7] << 24);
    hdr->length =  (uint64_t)buf[8]  | ((uint64_t)buf[9]  << 8) |
                   ((uint64_t)buf[10] << 16) | ((uint64_t)buf[11] << 24) |
                   ((uint64_t)buf[12] << 32) | ((uint64_t)buf[13] << 40) |
                   ((uint64_t)buf[14] << 48) | ((uint64_t)buf[15] << 56);
    memcpy(hdr->name, &buf[16], 16);
    return true;
}
```

This reads 32 bytes into a buffer (sized to match the wire format), then extracts each field assuming little-endian. Portable across compilers, endianness, and alignment.

Writing is the reverse:

```c
bool write_header(FILE *f, const struct Header *hdr) {
    unsigned char buf[32];
    buf[0] = hdr->magic & 0xFF;
    buf[1] = (hdr->magic >> 8) & 0xFF;
    buf[2] = (hdr->magic >> 16) & 0xFF;
    buf[3] = (hdr->magic >> 24) & 0xFF;
    // ... same for version, length
    memcpy(&buf[16], hdr->name, 16);
    return fwrite(buf, 1, 32, f) == 32;
}
```

The struct is purely in-memory; the file format is the byte layout.

---

## Helper Functions for Byte Order

The pattern above is verbose. Wrap it:

```c
uint32_t read_u32_le(const unsigned char *buf) {
    return (uint32_t)buf[0] |
           ((uint32_t)buf[1] << 8) |
           ((uint32_t)buf[2] << 16) |
           ((uint32_t)buf[3] << 24);
}

uint64_t read_u64_le(const unsigned char *buf) {
    return (uint64_t)read_u32_le(buf) | ((uint64_t)read_u32_le(buf + 4) << 32);
}

void write_u32_le(unsigned char *buf, uint32_t v) {
    buf[0] = v & 0xFF;
    buf[1] = (v >> 8) & 0xFF;
    buf[2] = (v >> 16) & 0xFF;
    buf[3] = (v >> 24) & 0xFF;
}
```

Now the read function is short and clear:

```c
bool read_header(FILE *f, struct Header *hdr) {
    unsigned char buf[32];
    if (fread(buf, 1, 32, f) != 32) return false;
    hdr->magic   = read_u32_le(buf);
    hdr->version = read_u32_le(buf + 4);
    hdr->length  = read_u64_le(buf + 8);
    memcpy(hdr->name, buf + 16, 16);
    return true;
}
```

Use these helpers throughout. For big-endian formats, define `read_u32_be` similarly.

---

## When `fread`-ing a Struct Directly Is Safe

There is one case where the naive pattern works: **when you control both ends and use the same platform**. If your program writes the struct with `fwrite` on a Linux x86-64 system, and later reads it on the same system, the binary representation is consistent.

This is fine for application-internal save files, caches, or fast intermediate formats. The format is "whatever this binary happens to produce."

For everything else — published file formats, network protocols, cross-platform code, configuration files — use field-by-field serialization.

---

## A Worked Example: PNG Header

The PNG file format starts with the 8-byte signature `89 50 4E 47 0D 0A 1A 0A`, followed by chunks. Each chunk has:

- 4 bytes length (**big-endian**)
- 4 bytes type
- (length) bytes data
- 4 bytes CRC

Reading:

```c
struct ChunkHeader {
    uint32_t length;
    char     type[4];
};

bool read_chunk_header(FILE *f, struct ChunkHeader *hdr) {
    unsigned char buf[8];
    if (fread(buf, 1, 8, f) != 8) return false;
    hdr->length = ((uint32_t)buf[0] << 24) | ((uint32_t)buf[1] << 16) |
                  ((uint32_t)buf[2] << 8)  |  (uint32_t)buf[3];
    memcpy(hdr->type, buf + 4, 4);
    return true;
}
```

The `length` is in big-endian (network byte order). Note the byte shift directions (`<< 24, << 16, << 8, no shift`) — read MSB first.

If you had tried `fread(&hdr, sizeof(hdr), 1, f)` with a little-endian host, `hdr.length` would be byte-reversed.

---

## When to Use Packed Structs Anyway

For one-off code (a script, a debugging tool, a learning exercise) on a known platform, the packed-struct approach is fine:

```c
struct __attribute__((packed)) Header {
    uint32_t magic;
    uint32_t version;
    uint64_t length;
    char     name[16];
};

fread(&hdr, sizeof(hdr), 1, f);
```

You commit to:
- Single platform.
- Single endianness.
- Single compiler (since "packed" is GCC/Clang-specific).
- No portability to other systems.

If those constraints hold, the code is shorter. For production libraries or anything that might be reused, prefer manual serialization.

---

## Summary: The Three Patterns

| Pattern                              | Portable? | Performant? | Best for                          |
|--------------------------------------|-----------|-------------|------------------------------------|
| Manual field-by-field with helpers    | Yes        | Yes        | Production code, libraries        |
| Packed struct with `fread`            | No (compiler/endian-specific) | Yes | One-off code on known platform |
| Whole-struct memcpy/`fread`           | No         | Yes        | Internal application caches only |

The middle-ground (packed struct) is a common compromise. The top one is the right pattern for serious code.

---

## End of Stage 6

You now understand C structs at the byte level:

- A struct is a memory recipe: each field has a compile-time offset.
- The compiler inserts padding to satisfy alignment requirements.
- Field order matters: large-first ordering minimizes padding.
- Packed structs eliminate padding but introduce performance and UB hazards.
- `sizeof` and `offsetof` give you the layout introspection.
- Unions overlap fields and allow type punning (legally in C, UB in C++).
- For binary file formats, **always serialize field-by-field** with explicit endianness, rather than assuming the struct's in-memory layout matches the file.

Stage 7 builds on structs: a stack frame is a struct laid out by the ABI. Function call mechanics, return addresses, and local variable layout all follow from struct-style reasoning.

---

## Exercises

**Exercise 6.8.1** — Define a struct matching a hypothetical file header: 1 byte magic, 4 bytes length (little-endian), 8 bytes timestamp (little-endian), 16 bytes name. Compute the naive `fread(&s, sizeof(s), 1, f)` failure — what bytes get into which field due to padding?

**Exercise 6.8.2** — Implement `read_u32_be` and `read_u32_le`. Test on the same 4 bytes `01 02 03 04` and confirm the two functions produce different values.

**Exercise 6.8.3** — Read the first 16 bytes of a PNG file using field-by-field parsing. Verify the 8-byte signature.

**Exercise 6.8.4** — Why does the naive `fread(&hdr, sizeof(hdr), 1, f)` "work" on Linux x86-64 if the struct has no padding and the host endianness matches the file? Why does it break on other platforms?

**Exercise 6.8.5** — A program writes structs to a file on a 64-bit Linux system, then a different program reads them on a 32-bit Windows system. List three things that could go wrong.

---

This completes Stage 6. Stage 7 (stack and function calls) begins next.
