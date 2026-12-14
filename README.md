This project has been created as part of the 42 curriculum by **_plisboa_**.
# ft_printf

## Description
ft_printf is a custom implementation of the C standard library
function `printf()`.\
The goal of this project is to recreate the core behavior of `printf`
while learning how to handle variadic functions, format parsing, and
structured, extensible code design.

The project outputs a static library (`libftprintf.a`) containing the
function `ft_printf()`.

------------------------------------------------------------------------

## Instructions


To compile the library, you must provide a "Makefile" that produces " libftprintf.a" using:

-Wall -Wextra -Werror

Makefile rules:
``` bash
-NAME -> of the target file
-all -> to create use the command "make all"
-clean -> remove objects files with the command "make clean" 
-fclean -> remove objects files and archive file with the command "make fclean" 
-re -> recreate the files using the commands "fclean + all" 
-ar rcs  libftprintf.a*.o -> to create the  libftprintf.a file
```
------------------------------------------------------------------------

**Usage**

``` c
ft_printf("Hello %s! Number: %d\n", "world", 42);
```

Returns the number of printed characters.

------------------------------------------------------------------------

**Supported Conversions**

-   `%c` character\
-   `%s` string\
-   `%p` pointer (hexadecimal)\
-   `%d` decimal\
-   `%i` integer\
-   `%u` unsigned decimal\
-   `%x` hexadecimal (lowercase)\
-   `%X` hexadecimal (uppercase)\
-   `%%` percent sign

------------------------------------------------------------------------
**Algorithm and Data Structure**

The ft_printf project uses a sequential iteration algorithm to process the format string character by character, preserving the original order of the output.

When a percentage sign (%) is encountered, the program identifies the corresponding conversion specifier and retrieves the next argument using va_list and va_arg(). Each conversion is handled by a dedicated function, which prints the appropriate representation and returns the number of characters printed. These values are accumulated to calculate the total output length.

The main data structure is a null-terminated character array (C string), used to store and traverse the format string. Variadic arguments are accessed sequentially through va_list, without requiring an additional data structure to store them.


------------------------------------------------------------------------

## Resources

**Manual pages**
-   `man 3 printf`
-   `man stdarg`

**variadic functions references**
Documentation and videos on variadic functions 

**Use of AI**

AI was used to:
-Help with the structuring of this README

