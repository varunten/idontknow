# Project: Memory Inspector

## 02 — Interpreting Bytes as Integers

Read 4 bytes as a `uint32_t`. Two methods: `memcpy` (safe), bit-shift assembly (portable).

---

## Method 1: `memcpy`

```c
uint32_t val;
memcpy(&val, ptr, 4);
```

This is safe even if `ptr` is unaligned and regardless of the pointer's type. `memcpy` operates on bytes; strict aliasing doesn't apply.

The downside: the value's endianness is whatever the host uses. On x86-64, that's little-endian, so `memcpy(&val, "\x78\x56\x34\x12", 4)` produces `val = 0x12345678`.

For cross-platform code, we'd want to be explicit about endianness — assemble byte-by-byte.

---

## Method 2: Explicit Byte Assembly

```c
uint32_t read_u32_le(const unsigned char *p) {
    return (uint32_t)p[0]
         | ((uint32_t)p[1] << 8)
         | ((uint32_t)p[2] << 16)
         | ((uint32_t)p[3] << 24);
}

uint32_t read_u32_be(const unsigned char *p) {
    return (uint32_t)p[3]
         | ((uint32_t)p[2] << 8)
         | ((uint32_t)p[1] << 16)
         | ((uint32_t)p[0] << 24);
}
```

These read 4 bytes in a specified order and assemble a `uint32_t`. Endianness is encoded in the code, not inherited from the host.

The cast to `uint32_t` before shifting is essential — without it, the shift would be on `unsigned char` promoted to `int`, and `int << 24` could be UB on 16-bit-int platforms.

---

## Adding to the Inspector

```c
if (len >= 4) {
    printf("uint32_t (LE): 0x%08x\n", read_u32_le(bytes));
    printf("uint32_t (BE): 0x%08x\n", read_u32_be(bytes));
}
```

Output for `int x = 0x12345678` on a little-endian host:

```
uint32_t (LE): 0x12345678
uint32_t (BE): 0x78563412
```

The LE matches the original int (since the host is LE). The BE shows what the bytes would mean if interpreted on a big-endian system.

---

## Reading Other Widths

```c
uint16_t read_u16_le(const unsigned char *p) {
    return (uint16_t)p[0] | ((uint16_t)p[1] << 8);
}

uint64_t read_u64_le(const unsigned char *p) {
    return (uint64_t)read_u32_le(p)
         | ((uint64_t)read_u32_le(p + 4) << 32);
}
```

Same pattern, different widths. Add to the inspector if `len >= 2` or `len >= 8`.

---

## Why Not `*(uint32_t *)ptr`

```c
uint32_t val = *(uint32_t *)ptr;     // UB if ptr is misaligned or strict-aliasing-incompatible
```

This is what naïve code does. It works on x86-64 most of the time but is undefined behavior under strict reading of the C standard. The compiler may:

- Generate "aligned load" instructions that fault on misaligned `ptr`.
- Optimize across the cast assuming no aliasing, producing wrong results.

For new code: use `memcpy` or byte assembly. Both produce identical assembly on modern compilers (the optimizer recognizes the idiom).

---

## What We Have

```c
void inspect(const void *ptr, size_t len) {
    const unsigned char *bytes = (const unsigned char *)ptr;
    // ... byte output ...
    if (len >= 4) {
        printf("uint32_t (LE): 0x%08x\n", read_u32_le(bytes));
        printf("uint32_t (BE): 0x%08x\n", read_u32_be(bytes));
    }
}
```

For `int x = 0x12345678`:

```
Address: 0x7ffe1234abc0  Size: 4 bytes
Bytes:   78 56 34 12
uint8_t: [120, 86, 52, 18]
uint32_t (LE): 0x12345678
uint32_t (BE): 0x78563412
```

Four interpretations of the same 4 bytes.

---

## Exercises

**Exercise** — Implement `read_u32_le` and `read_u32_be`. Test on the bytes `78 56 34 12`. Verify LE = `0x12345678`, BE = `0x78563412`.

**Exercise** — Test with `int x = 1`. The bytes are `01 00 00 00` (little-endian). What does each interpretation show?

**Exercise** — Pass a misaligned pointer (e.g., `inspect(buf + 1, 4)`). Does `memcpy`-based reading still work? Does the `*(uint32_t *)` form crash on x86-64? On ARM?

**Exercise** — Compare the assembly output of `memcpy(&val, p, 4)` and `read_u32_le(p)` at `-O2`. Are they identical?

---

Next: `03-interpreting-bytes-as-a-float.md` — IEEE-754 decoding from bytes.
