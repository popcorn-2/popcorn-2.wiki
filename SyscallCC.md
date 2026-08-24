The following builtin types are supported by `pipc`:
- **`uint`** An integer capable of indexing an array (i.e. C `size_t` not `ptrdiff_t` or `uintptr_t`)
- **`int`** A signed integer with width equal to the width of `uint`
- **`byte`** An 8-bit wide unsigned integer
- **`handle<T...>`** A handle implementing capabilities `T...`
- **`str`** A UTF-8 encoded, null-terminated string
- **`&T`** A by-ref type

The additional user defined types are supported by `pipc`:
- **`struct`** A record type
- **`flags`** A set of up to 32 named flag values
- **`enum`** A set of up to 2^32 named mutually exclusive enumerations

# ABI

1. The implicit `self` handle parameter is ignored throughout this.
2. All arguments are placed in order from left-to-right, and each is assigned a class of **NO_CLASS**.
2. Each value of user defined types is expanded in-place according to the following rules:
  1. `struct` types are laid out in declaration order. All fields are aligned to a `uint` boundary.
  2. `flags` types are converted to a `uint`. The value is the bitwise OR of each set flag value. Each flag value is equal to `1 << idx` where `idx` increments from `0` in declaration order.
  3. `enum` types are converted to a `uint`. The value increments from `0` in declaration order of each enumeration.
3. All by-ref values are placed in order from left-to-right into the by-ref region, with the first by-ref value starting at the beginning of the by-ref region. Each value is aligned to a `uint` boundary. The argument is replaced by the number of bytes of the by-ref region used to pass the value, excluding any trailing padding. The argument is assigned a class of **REFERENCE**.
  1. The total size of all by-ref arguments must not exceed PAGE_SIZE.
  2. A by-ref argument cannot include another by-ref argument.
4. All handle arguments are zero-extended to a `uint`. The MSB is set if the handle should be moved, and clear if the handle should be cloned. The argument is assigned a class of **HANDLE**.
5. All remaining arguments are assigned a class of **INTEGER**.
6. The total number of arguments left, excluding the implicit `self` handle must not exceed 5.
7. The interface ordinal is calculated as the SHA-256 hash of the package name, followed by a dot (`.`), followed by the interface name. This value is truncated to a `uint`.
8. The method ordinal is the 1-indexed order of declaration within the interface, with a maximum value of 65535.

## x86-64

### Definitions

- **`uint`** 64 bit integer
- **`PAGE_SIZE`** 4096 bytes

### Calling convention

1. The kernel initialised `gs` to point to the start of the by-ref region.
2. The interface ordinal is placed in `r12`.
3. The implicit `self` handle is placed in bits 31:0 of `rax`.
4. The flags value (defined below) is placed into bits 47:32 of `rax`.
5. The method ordinal is placed in bits 63:48 of `rax`.
6. Arguments are placed in order into `rdi`, `rsi`, `rdx`, `r9`, `r8`.
7. The kernel is entered with `syscall`.

`rcx`, `r11`, and any registers used for parameter passing are not preserved.

### Flag value

The flags value is 16 bits long. The two MSB are reserved and must be set to zero for future compatibility. Each pair of bits from low order to high order corresponds to each non-implicit argument, with the low order pair corresponding to the first argument. The bits are set out according to the class of the argument as follows:
- **`00b`** Class **INTEGER**
- **`01b`** Class **REFERENCE**
- **`10b`** Reserved
- **`11b`** Class **HANDLE**