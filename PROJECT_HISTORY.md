# ft_printf: Project History

> ft_printf was developed between **7 and 28 May 2025**. Grade: **100/100**
> (mandatory part), passed on the first attempt.
>
> It was my second project at 42 Porto, after
> [libft](https://github.com/luccaseabracruz/libft) and alongside
> [get_next_line](https://github.com/luccaseabracruz/get_next_line). It was
> later merged into libft.

## The Story

After libft, ft_printf felt easier, but it was different in an important way.
libft is a collection of isolated functions: each one does a single job and
can be written and tested on its own. ft_printf was my first 42 project where
many files and functions had to **work together**. A main function reads the
input and hands work to other functions, and every one of them has to report
back how many characters it wrote.

### My first parsing problem

ft_printf was also my first **parsing** challenge. The function receives a
format string such as `"Value: %d, name: %s\n"` and has to walk through it
character by character. Normal characters are written as they are. When a `%`
is followed by one of the **conversion specifiers** (`c s p d i u x X %`), the
function must take the next argument and print it in the right format. In my
implementation, `ft_printf` scans the string and `ft_handle_print` works as a
**dispatcher**: it looks at the specifier and calls the matching function
(`ft_print_c`, `ft_print_s`, `ft_print_p`, and so on).

This way of thinking (read the input, recognize the key characters, trigger
the right action) came back later in much harder forms: the arguments of
pipex, the map files of fdf, and, most of all, the command line of minishell.

### Variadic functions

The new C concept in this project was **variadic functions**: functions like
`printf` that accept a variable number of arguments. The tools come from
`<stdarg.h>`. `va_start` prepares a `va_list`, `va_arg` takes the next
argument with a type you must know in advance (the conversion specifier tells
you which), and `va_end` releases the list. My first versions worked without
`va_end`. On 23 May I added it, because every `va_start` must have a matching
`va_end`, even when the program seems to work without it.

### Building it step by step

I first planned to do the bonus (flags, field width and precision), so the
first commits on 8 May renamed the files for the bonus version and started an
`ft_parse` function to read flags. After thinking about it, I decided to
focus on the mandatory part. The bonus adds a lot of complexity for features
I did not expect to need in later projects, so the value was not worth the
cost. On 9 May I restarted with the mandatory structure and implemented one
conversion at a time:

- `%c` and `%s`, where a `NULL` string prints `(null)` like the Linux `printf`.
- `%p`, which prints the address in hexadecimal with a `0x` prefix, or `(nil)`
  for a `NULL` pointer. The first version had a bug: the buffer I built the
  number into was not null-terminated. Fixing it taught me to always reserve
  space for the `'\0'` when building a string by hand.
- `%d` and `%i`, where `INT_MIN` needs special care: `-2147483648` cannot be
  turned positive in an `int`.
- `%u`, `%x` and `%X`. The two hexadecimal conversions share one function,
  `ft_print_hex`, that receives the digit set (`"0123456789abcdef"` or
  `"0123456789ABCDEF"`) as a parameter.

To print a number, I first compute how many digits it has, allocate a buffer
of that size, fill it from right to left, write it once and free it. Every
function returns the number of characters written, and `ft_printf` adds them
up to produce its return value, just like the real `printf`.

On 15 May I moved every function into its own file, so each conversion could
be read, tested and defended on its own.

### Using libft for the first time

ft_printf was the first project where I used my own libft as a dependency. A
copy of libft lives in the `libft/` folder, and the Makefile builds it first
with `make -C libft`. It then copies `libft.a` into `libftprintf.a` and adds
the ft_printf objects to the same archive, so the subject's required
`libftprintf.a` contains everything ft_printf needs. Working on ft_printf
also made me improve libft itself: I added the overflow protection to
`ft_calloc` and the `build/` folder for object files, then updated the copy
here.

### Testing and the defense

I tested with `tests.c`, which uses a `TEST` macro to call `printf` and
`ft_printf` with the same arguments and print both return values side by
side, including limits like `INT32_MIN`, `INT32_MAX` and `UINT32_MAX`. The last
commits were cleanup: each file includes only the headers it needs, the Norm
is respected, and the unused bonus rules were removed from the Makefile.

The project passed on the first attempt with 100.

### Afterwards

In July 2025, ft_printf was merged into
[libft](https://github.com/luccaseabracruz/libft), so all my later C projects
could print formatted output by linking a single library.

## How The Project Took Shape

1. **7 May 2025**: Makefile, header and a copy of libft.
2. **8 May**: first plan aiming at the bonus, with an `ft_parse` base for flags.
3. **9 May**: decision to do the mandatory part only; `%c` implemented.
4. **12 May**: `%s`.
5. **13 May**: `%p` (including the null-termination fix), `%d`, `%i` and `%u`.
6. **15 May**: `%x`/`%X`, one function per file, updated libft with the
   `build/` folder and the `ft_calloc` fix.
7. **23 May**: `va_end`, cleaner includes and more tests.
8. **26–28 May**: Makefile cleanup and removal of the unused bonus rules.
