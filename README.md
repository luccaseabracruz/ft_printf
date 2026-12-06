*This project has been created as part of the 42 curriculum by lseabra-*

# ft_printf

## Description

**ft_printf** is a reimplementation of the C `printf` function, delivered as
the static library `libftprintf.a`. It reads a format string, finds the
conversion specifiers and prints each argument in the requested format,
returning the total number of characters written, just like the original.

It was my second project at 42 Porto, after
[libft](https://github.com/luccaseabracruz/libft), and my first project where
many files and functions work together. It is also my first parsing problem:
reading an input, recognizing key characters and triggering the right
action. That idea came back later in pipex, fdf and minishell. In July 2025
ft_printf was merged into my libft, which all my later C projects use.

| | |
|---|---|
| **Developed** | 7–28 May 2025 |
| **Grade** | 100/100 (mandatory part), first attempt |
| **Scope** | Mandatory conversions only. Bonus flags, width and precision were not implemented |

### Key Concepts

- **Variadic functions**: `va_start`, `va_arg` and `va_end` from
  `<stdarg.h>` to read a variable number of arguments.
- **Parsing and dispatching**: one loop scans the format string, and a
  dispatcher calls one function per conversion.
- **Number conversion**: decimal and hexadecimal output built into a buffer
  from right to left, including `INT_MIN` and pointer-sized values.
- **Return values that add up**: every helper returns the number of bytes it
  wrote.
- **Using my own library**: the first project that depends on libft.

## Supported conversions

| Specifier | Prints | Edge cases |
|---|---|---|
| `%c` | A single character | |
| `%s` | A string | `NULL` prints `(null)` |
| `%p` | A pointer address in hexadecimal, prefixed with `0x` | `NULL` prints `(nil)` |
| `%d`, `%i` | A signed decimal integer | `INT_MIN` handled |
| `%u` | An unsigned decimal integer | |
| `%x`, `%X` | An unsigned integer in lowercase / uppercase hexadecimal | |
| `%%` | A literal `%` | |

A `%` followed by any other character is written as normal text. The edge
cases follow the behavior of `printf` on Linux.

### How it works

```text
ft_printf(format, ...)
 └── scans format; on '%' + specifier → ft_handle_print(args, specifier)
      ├── 'c' → ft_print_c   ── ft_putchar_count
      ├── 's' → ft_print_s   ── ft_putstr_count
      ├── 'p' → ft_print_p   (hex address with 0x)
      ├── 'd'/'i' → ft_print_d  ── ft_putnbr_count
      ├── 'u' → ft_print_u   ── ft_putunbr_count
      └── 'x'/'X' → ft_print_hex(args, "0123456789abcdef" / "...ABCDEF")
```

Each function takes its argument with `va_arg` and returns the number of
characters written. `ft_printf` adds them all up and returns the total.

## Instructions

### Compilation

```bash
make
```

The Makefile first builds the copy of libft in `libft/` (`make -C libft
bonus`), copies `libft.a` to `libftprintf.a`, then adds the ft_printf objects
to the same archive with `ar rcs`. The result is one library with everything
ft_printf needs. Object files go to `build/`.

**Clean commands:**
- `make clean`: remove object files (ft_printf and libft)
- `make fclean`: also remove `libftprintf.a` and `libft.a`
- `make re`: rebuild from scratch

### Usage

```c
#include "ft_printf.h"

int	main(void)
{
	int	len;

	len = ft_printf("%s is %d%% done at %p\n", "ft_printf", 100, &len);
	ft_printf("%u characters, 0x%X in hex\n", len, len);
	return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c libftprintf.a && ./a.out
```

### Tests

`tests.c` calls `printf` and `ft_printf` with the same arguments using a
`TEST` macro and prints both return values, including limits like
`INT32_MIN`, `INT32_MAX` and `UINT32_MAX`:

```bash
cc -Wall -Wextra -Werror tests.c libftprintf.a -o test.out && ./test.out
```

Run it in a terminal. When the output is piped, the buffered `printf` and
the unbuffered `write` calls of `ft_printf` can appear out of order.

## Project Structure

```text
ft_printf/
├── ft_printf.h          # Prototypes
├── ft_printf.c          # Format string scanning and dispatcher
├── ft_print_c.c         # %c
├── ft_print_s.c         # %s
├── ft_print_p.c         # %p
├── ft_print_d.c         # %d and %i
├── ft_print_u.c         # %u
├── ft_print_hex.c       # %x and %X
├── ft_putchar_count.c   # Write helpers that return the byte count
├── ft_putstr_count.c
├── ft_putnbr_count.c
├── ft_putunbr_count.c
├── ft_uintlen_base.c    # Number of digits in a given base
├── libft/               # My libft, built as a dependency
├── tests.c              # Comparison tests against printf
└── Makefile
```

## History

I started ft_printf on 7 May 2025, first planning the bonus, then deciding
to focus on the mandatory part: the flags would add a lot of complexity for
features I did not expect to need later. I implemented one conversion at a
time and then moved each into its own file. Along the way I learned variadic
functions and fixed a `%p` buffer that was not null-terminated. The project
was delivered at the end of May with 100, and was later merged into libft.

The full story is in [PROJECT_HISTORY.md](PROJECT_HISTORY.md).

## Resources

### References

- `man 3 printf` and `man 3 stdarg`
- [cppreference: Variadic functions](https://en.cppreference.com/w/c/variadic)

### AI Usage

The code in this repository was written without AI. AI was used later only
to help write the documentation: this README and `PROJECT_HISTORY.md`.
