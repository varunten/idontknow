# Project: Hex Viewer

## 00 — What a Hex Viewer Does

This project builds a small command-line program that reads a file (or stdin) and prints its bytes in **hex-dump format**: an offset column, 16 hex byte values per row, and a printable-ASCII column. The output should match `hexdump -C` byte-for-byte for any input.

After this project, you should:

- Be comfortable doing file I/O at the byte level (`fopen`, `fread`, partial reads).
- Understand how to map each byte to its hex representation and its printable representation.
- Have working code that exercises Stages 0 (bytes, hex) and 2/4 (file pointers, buffers).

The project is built incrementally over 6 more files, each adding one piece. Each piece compiles and does one thing correctly before moving on.

---

## What Hex-Dump Output Looks Like

A typical hex dump (from `hexdump -C` on a small file):

```
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a 00 00  |Hello, world!...|
00000010  ff fe 00 01 02 03 04 05  06 07 08 09 0a 0b 0c 0d  |................|
00000020  41 42 43 44                                       |ABCD|
```

Three column groups per row:

1. **Offset**: an 8-digit hex number showing the file position of the first byte in this row. Rows are 16 bytes apart, so offsets increment by `0x10`.
2. **Hex bytes**: 16 bytes shown in pairs (2 hex digits per byte). The 8th and 9th bytes are separated by a wider gap for readability.
3. **ASCII view**: 16 characters bounded by `|...|`. Each byte's value is shown as a printable character if it's in the range `0x20`–`0x7E`, otherwise as a period `.`.

Rows that are not full (the last row of the file may be partial) are padded so the ASCII view stays aligned with shorter rows.

The empty `|...|` at the end of a short row shows only the actual bytes that exist.

---

## Decoding a Sample Row

Take the first row:

```
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a 00 00  |Hello, world!...|
```

Bytes 0–15 of the file:

- `0x48` = 72 decimal = `'H'`.
- `0x65` = 101 decimal = `'e'`.
- `0x6c` = 108 decimal = `'l'`.
- `0x6c` = 108 decimal = `'l'`.
- `0x6f` = 111 decimal = `'o'`.
- `0x2c` = 44 decimal = `','`.
- `0x20` = 32 decimal = `' '`.
- `0x77` = 119 decimal = `'w'`.
- `0x6f` = 111 decimal = `'o'`.
- `0x72` = 114 decimal = `'r'`.
- `0x6c` = 108 decimal = `'l'`.
- `0x64` = 100 decimal = `'d'`.
- `0x21` = 33 decimal = `'!'`.
- `0x0a` = 10 decimal = newline (non-printable, shown as `.`).
- `0x00` = 0 decimal = null (non-printable, shown as `.`).
- `0x00` = 0 decimal = null (non-printable, shown as `.`).

The ASCII column reads `Hello, world!...` — the first 13 characters are printable; the last 3 are not.

---

## Why This Format Is Useful

Hex dump is the standard way to inspect raw bytes:

- **Identifying file formats**. Magic numbers (`0x89 0x50 0x4E 0x47` = PNG; `0x7F 0x45 0x4C 0x46` = ELF; `0x4D 0x5A` = Windows executable) are immediately visible.
- **Debugging binary protocols**. You can see the exact bytes a network packet contains and correlate with a protocol spec.
- **Verifying data formats**. Confirm that a struct serializes to the expected bytes.
- **Spotting corruption**. Garbage bytes stand out from valid patterns.
- **Reverse engineering**. Hex dump is often the first tool you reach for when a file's format is unknown.

Mastering this format is a basic systems-programming skill.

---

## The Design

```
                       Input file (or stdin)
                              │
                              ▼
                       fread in 16-byte chunks
                              │
                              ▼
                       For each chunk:
                       ┌──────┴───────┐
                       │              │
                  Print offset       Print bytes
                  (8-digit hex)    (16 hex pairs)
                                       │
                                       ▼
                                  Print ASCII view
                                  (16 printable chars or '.')
                              │
                              ▼
                       Repeat until EOF
                              │
                              ▼
                       Handle final partial chunk
                       (pad hex column, only show
                        actual bytes in ASCII)
```

We will implement each component in a separate file:

- `01`: reading bytes from a file.
- `02`: printing hex values.
- `03`: the printable-ASCII column.
- `04`: the offset column.
- `05`: aligning partial rows.
- `06`: integration and edge cases.

By the end, you'll have a working `hexview` that matches `hexdump -C` on any input.

---

## Verifying Against `hexdump -C`

The goal is byte-for-byte output match with `hexdump -C`. To verify, write a file and compare:

```bash
$ echo "Hello, world!" > test.txt
$ hexdump -C test.txt > expected.txt
$ ./hexview test.txt > actual.txt
$ diff expected.txt actual.txt
```

No output from `diff` means perfect match. Any difference shows you what's off.

This is the testing strategy throughout: use `hexdump -C` as the oracle.

---

## Edge Cases

A robust hex viewer handles:

- **Empty file**: should produce no output.
- **1-byte file**: one row with one hex value and one ASCII char.
- **15-byte file**: one row, less than full.
- **16-byte file**: exactly one row.
- **17-byte file**: two rows; the second has one byte.
- **Large files**: should stream, not buffer the whole file.
- **Binary files**: every byte value (0–255) should be handled.
- **Files with no terminator**: last byte should be processed.
- **Files where the last byte is a newline**: shown as `.`.

The next files will build up to handling all of these correctly.

---

## What This Project Doesn't Do

To keep the scope clean, the hex viewer:

- Doesn't support `hexdump`'s many command-line flags (`-n`, `-s`, `-e`, etc.).
- Doesn't decode bytes as multi-byte values (you'd need to interpret as `uint32_t` little-endian, etc., to do that).
- Doesn't have a hex editor mode.
- Doesn't handle Unicode (the ASCII column uses single-byte interpretation).

The point is to master the basic format, not to replicate `hexdump` in full.

---

## Exercises

**Exercise** — Compute the hex-dump output for a file containing the 5 bytes `0x68 0x65 0x6c 0x6c 0x6f` (`hello`). State the offset, hex bytes, and ASCII view.

**Exercise** — Compute the hex-dump output for a 17-byte file: 13 bytes of printable ASCII (`abcdefghijklm`) followed by 4 non-printable bytes (`0x00 0xFF 0x01 0x02`).

**Exercise** — Look at `hexdump -C` of a small binary file (an executable, an image). Identify any magic-number bytes at the start.

---

Next: `01-reading-bytes-from-a-file.md` — opening a file and reading bytes in chunks.
