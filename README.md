# _printf

A custom implementation of the C standard library function `printf`, written in C89 for the Holberton School curriculum.

## Description

`_printf` writes output to the standard output according to a format string. It prints ordinary characters as they are and replaces each conversion specifier with the next argument, formatted as described below. It returns the number of characters printed, or `-1` on error.

## Prototype

```c
int _printf(const char *format, ...);
```

## Supported conversion specifiers

| Specifier | Prints | Example | Output |
|-----------|--------|---------|--------|
| `%c` | A single character | `_printf("%c", 'H');` | `H` |
| `%s` | A string (`(null)` for a `NULL` pointer) | `_printf("%s", "Holberton");` | `Holberton` |
| `%%` | A literal percent sign | `_printf("100%%");` | `100%` |
| `%d` | A signed decimal integer | `_printf("%d", -42);` | `-42` |
| `%i` | A signed decimal integer | `_printf("%i", 2147483647);` | `2147483647` |

An unknown specifier is printed as it is: `_printf("%r")` prints `%r` and returns `2`, like `printf` does with glibc.

## Return value

- The number of characters printed (not counting the final null byte).
- `-1` if `format` is `NULL`, or if the format string ends with a single `%`.

## Requirements and constraints

- Compiled on Ubuntu 20.04 LTS with `gcc -Wall -Werror -Wextra -pedantic -std=gnu89`
- Code follows the Betty style (checked with `betty-style.pl` and `betty-doc.pl`)
- Allowed functions: `write`, `malloc`, `free`, `va_start`, `va_end`, `va_copy`, `va_arg`
- No global variables, at most 5 functions per file
- All prototypes are in `main.h`, which is include guarded

## Compilation

```sh
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c
```

## Usage example

```c
#include "main.h"

int main(void)
{
	int len;

	len = _printf("Hello, %s! You are %d years old %c\n", "Holberton", 10, ':');
	_printf("Printed %i characters\n", len);
	return (0);
}
```

Output:

```
Hello, Holberton! You are 10 years old :
Printed 41 characters
```

## Testing notes

Each specifier was tested by printing the same format with `_printf` and with the real `printf`, and comparing both the output and the return value. Cases tested:

- `%c`, `%s`, `%%`, `%d` and `%i`, alone and mixed in one format string
- `%s` with a `NULL` pointer and with an empty string
- `%d` with `0`, `INT_MAX` and `INT_MIN`
- An unknown specifier such as `%r`
- A `NULL` format and a format ending with a single `%` (both return `-1`)

## Files

| File | Description |
|------|-------------|
| `main.h` | Header file: includes and all prototypes |
| `_printf.c` | `_printf` and `handle_specifier`, which reads the format string and chooses the right handler |
| `print_functions.c` | `_putchar`, `print_char`, `print_string` and `print_percent` |
| `print_numbers.c` | `print_int` and `print_number`, for `%d` and `%i` |
| `AUTHORS` | Contributors |

## How it works

1. `_printf` starts a `va_list` and walks the format string one character at a time.
2. An ordinary character is written with `_putchar`, which calls `write`.
3. When `%` is found, the next character is passed to `handle_specifier`, which calls the matching `print_*` function.
4. Each `print_*` function takes its argument from the `va_list`, prints it, and returns the number of characters it printed.
5. `_printf` adds these counts and returns the total.

## Author

See the [AUTHORS](AUTHORS) file.
