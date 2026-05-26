# Project: Stack Visualizer

## 03 — Resolving Function Names

Use `dladdr` from `<dlfcn.h>` to map a runtime address to the nearest symbol (function name).

---

## The `dladdr` Function

```c
#include <dlfcn.h>

typedef struct {
    const char *dli_fname;     // pathname of shared object
    void       *dli_fbase;     // base address of shared object
    const char *dli_sname;     // name of the symbol
    void       *dli_saddr;     // exact address of the symbol
} Dl_info;

int dladdr(void *addr, Dl_info *info);
```

Given an address (a function pointer or return address), `dladdr` fills `Dl_info` with the nearest symbol. Returns non-zero on success, 0 if no symbol is found.

`info->dli_sname` is the symbol name (function name). `info->dli_saddr` is the symbol's actual address; the offset from this to your `addr` tells you how far into the function the address is.

---

## A Test

```c
#include <stdio.h>
#include <dlfcn.h>

void example_function(void) {
    Dl_info info;
    int ret = dladdr(example_function, &info);
    if (ret != 0) {
        printf("Function name: %s\n", info.dli_sname);
        printf("Function address: %p\n", info.dli_saddr);
    } else {
        printf("dladdr failed\n");
    }
}

int main(void) {
    example_function();
    return 0;
}
```

Compile with `-rdynamic` and `-ldl`:

```bash
gcc -rdynamic -g code.c -ldl -o demo
```

`-rdynamic` exports the symbols of the main executable, so `dladdr` can find them. Without it, `dli_sname` may be NULL for symbols in your own code.

Run:

```
Function name: example_function
Function address: 0x55fa...1234
```

---

## Adding to the Backtrace

Modify our `backtrace` to resolve each return address:

```c
#include <dlfcn.h>

__attribute__((noinline))
void backtrace_with_names(int max_depth) {
    unsigned long *rbp = (unsigned long *)__builtin_frame_address(0);
    for (int i = 0; i < max_depth; i++) {
        if (rbp == NULL) break;
        if ((unsigned long)rbp < 0x1000) break;
        unsigned long *next_rbp = (unsigned long *)*rbp;
        if (next_rbp != NULL && next_rbp <= rbp) break;

        unsigned long ret_addr = *(rbp + 1);
        
        Dl_info info;
        if (dladdr((void *)ret_addr, &info) && info.dli_sname) {
            unsigned long offset = ret_addr - (unsigned long)info.dli_saddr;
            printf("Frame %d: rbp=%p (%s+0x%lx)\n", i, (void *)rbp,
                   info.dli_sname, offset);
        } else {
            printf("Frame %d: rbp=%p ret=0x%lx (no symbol)\n", i, (void *)rbp, ret_addr);
        }
        
        rbp = next_rbp;
    }
}
```

Now output looks like:

```
Frame 0: rbp=0x7ffe...a000 (inner+0x12)
Frame 1: rbp=0x7ffe...a020 (middle+0x1a)
Frame 2: rbp=0x7ffe...a040 (outer+0x10)
Frame 3: rbp=0x7ffe...a060 (main+0x1c)
Frame 4: rbp=0x7ffe...a080 (__libc_start_main+0xe7)
```

The fifth frame is in libc. `dladdr` found it because `libc.so` is a shared library with exported symbols.

---

## When `dladdr` Fails

`dladdr` returns 0, or `dli_sname` is NULL, when:

- The address is not in any loaded shared object or executable.
- The symbol is not exported (e.g., a `static` function or a function not in the dynamic symbol table).

For exported main-executable symbols, use `-rdynamic` at link time:

```bash
gcc -rdynamic ...
```

For `static` functions: they're invisible to `dladdr` even with `-rdynamic`. You'd need DWARF debug info or symbol tables for full resolution. Glibc's `backtrace_symbols` uses `dladdr` and has the same limitations.

For a cleaner experience: tools like `libbacktrace` or `libunwind` parse DWARF and can resolve any symbol with debug info available. But they're more complex.

---

## Combining with `addr2line`

For source-line information (file and line, not just function name), use `addr2line`:

```bash
$ addr2line -e demo 0x55fa...1234
/path/to/code.c:42
```

Or pipe the return addresses from your backtrace into `addr2line`. This is what crash reporters do.

For full functionality (symbol + line) in your code, link with `libbacktrace` (used by GCC/Rust) or use the `<execinfo.h>` API:

```c
#include <execinfo.h>

void *trace[10];
int n = backtrace(trace, 10);
char **symbols = backtrace_symbols(trace, n);
for (int i = 0; i < n; i++) printf("%s\n", symbols[i]);
free(symbols);
```

This is glibc's built-in version, which uses `dladdr` internally. Cleaner than our hand-rolled version for production use.

---

## Why Build It Yourself

We could just use `backtrace()` from glibc. But:

- `backtrace()` is glibc-specific (not portable to BSD or Windows).
- It uses frame pointers internally (same limitations).
- Building it yourself teaches the mechanics.

The hand-rolled version is in fewer than 30 lines and demonstrates the principles.

---

## Exercises

**Exercise** — Compile and run the example. Confirm `dladdr` resolves the function name.

**Exercise** — Add a `static` function. Try to resolve it with `dladdr`. What happens? Why?

**Exercise** — Compile without `-rdynamic`. Compare the backtrace output. Which functions resolve, which don't?

**Exercise** — Pipe the addresses from your backtrace through `addr2line -e demo`. Verify the source locations.

**Exercise** — Use glibc's `backtrace()` and `backtrace_symbols()`. Compare the output to your hand-rolled version.

---

Next: `04-printing-local-variables.md` — annotating functions with variable info.
