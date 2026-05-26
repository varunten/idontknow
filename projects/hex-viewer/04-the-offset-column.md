# Project: Hex Viewer

## 04 — The Offset Column

The leftmost column shows the file offset of the first byte in each row, as an 8-digit hex number. This file adds it.

---

## The Format

Each row's offset is printed with `%08x` (or `%08X` for uppercase):

```c
size_t offset = 0;
// ... per row ...
printf("%08x  ", offset);
offset += 16;
```

The format breaks down:
- `%`: introduces the specifier.
- `0`: pad with zeros (not spaces).
- `8`: minimum width 8.
- `x`: format as lowercase hex.

Followed by two spaces to separate from the hex bytes column. (`hexdump -C` uses two spaces.)

---

## Tracking the Offset

The offset is the running count of bytes read. Each `fread` increments it by `n` (the number of bytes in that chunk).

```c
size_t offset = 0;
unsigned char buffer[16];
size_t n;
while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
    printf("%08x  ", offset);
    // ... print hex column ...
    // ... print ASCII column ...
    offset += n;
}
```

We update `offset` *after* printing — the offset at the start of the row is what we want.

For 16-byte rows, offset increments by 16. For the last (partial) row, offset increments by `n` (the actual bytes read), but since there's no next row, this is mostly for cleanliness.

---

## Why 8 Hex Digits

`hexdump -C` uses 8 hex digits = 32 bits = 4 GB of addressable file size. For files larger than 4 GB, the offset would wrap around. `hexdump -C` actually adjusts and shows more digits for very large files; for our project, 8 digits is plenty (we'll only test on small files).

For exactness, you could use `%016lx` for 16 hex digits = 64-bit offsets. But for matching `hexdump -C`'s default behavior on most files: 8 digits.

---

## Putting It All Together

```c
#include <stdio.h>

int main(int argc, char **argv) {
    FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
    if (f == NULL) { perror("fopen"); return 1; }

    unsigned char buffer[16];
    size_t offset = 0;
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        printf("%08zx  ", offset);
        for (size_t i = 0; i < n; i++) {
            if (i == 8) printf(" ");
            printf("%02x ", buffer[i]);
        }
        printf("|");
        for (size_t i = 0; i < n; i++) {
            unsigned char byte = buffer[i];
            printf("%c", (byte >= 0x20 && byte <= 0x7E) ? byte : '.');
        }
        printf("|\n");
        offset += n;
    }

    if (argc > 1) fclose(f);
    return 0;
}
```

Note: I used `%08zx` to print `size_t`. The `z` length modifier matches `size_t`. If you used `%08x`, you'd need to cast or use a different type — `%08x` expects `unsigned int`, which on x86-64 Linux is 32-bit while `size_t` is 64-bit, leading to a mismatch.

Output for `Hello, world!\n` (14 bytes):

```
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a |Hello, world!.|
```

Three columns. Still missing: padding in the hex column for short rows.

---

## A Multi-Row Example

Write 17 bytes:

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(b'A' * 17)" > test.txt
$ ./hexview test.txt
00000000  41 41 41 41 41 41 41 41  41 41 41 41 41 41 41 41 |AAAAAAAAAAAAAAAA|
00000010  41 |A|
```

Two rows. Second row has only one byte at offset `0x10` (16 decimal).

The hex column for the second row is `41 ` (just 3 chars), but `hexdump -C` would pad it to align with the ASCII column. We'll fix that in `05`.

For now, the offsets are right.

---

## Edge Case: Offset Larger Than 8 Hex Digits

For a 5 GB file, the offset eventually exceeds `0xFFFFFFFF`. With `%08zx`, the format would print 9+ digits, breaking alignment:

```
fffffff00  ...
fffffff10  ...
```

For our learning project, this is fine — we won't test on multi-GB files. For production, you'd handle this either with a wider format (`%016zx`) or by truncating to 32 bits with a wrap.

---

## Exercises

**Exercise** — Compile and run on a 100-byte file. Verify the offsets increment by `0x10` per row.

**Exercise** — Compute by hand the offsets for a 50-byte file. Confirm: 4 rows? 3 rows of 16 + 1 row of 2.

**Exercise** — Change `%08zx` to `%016zx`. Compare the output. Why might 16-digit offsets be necessary?

**Exercise** — Why two spaces between the offset and the hex column? Compare to one space; observe the visual effect.

**Exercise** — Modify your program to use a `size_t offset = ftell(f) - n;` (file position minus this row's size). Does this match the manual counter?

---

Next: `05-aligning-partial-rows.md` — padding the last row so the ASCII column stays aligned.
