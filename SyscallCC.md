The following builtin types are supported by `pipc`:
- **`uint`** An integer capable of indexing an array (i.e. C `size_t` not `ptrdiff_t` or `uintptr_t`)
- **`int`** A signed integer with width equal to the width of `uint`
- **`byte`** An 8-bit wide unsigned integer
- **`handle<T...>`** A handle implementing capabilities `T...`
- **`str`** A UTF-8 encoded, null-terminated

# x86-64

