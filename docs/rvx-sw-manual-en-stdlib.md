# NPX Software Development Manual: Standard Library Porting

## Simple Replacement of Headers

- Availability of standard libraries

    | stddef.h | stdint.h | stdio.h | stdlib.h |
    | :---: | :---: | :---: | :---: |
    | O | O | X | X |

- Available variables and functions

    | Variable/Function | Original Header | Modified Header |
    | :---: | :---: | :---: |
    | u?intXX_t | stdint.h | - |
    | size_t | stddef.h | - |
    | NULL | stddef.h | - |
    | assert | assert.h | ervp_assert.h |
    | EOF | stdio.h | ervp_fakefile.h |
    | printf | stdio.h | ervp_printf.h |
    | malloc | stdlib.h | ervp_malloc.h |
    | calloc | stdlib.h | ervp_malloc.h |
    | free | stdlib.h | ervp_malloc.h |
    | realloc | stdlib.h | ervp_malloc.h |
    | atoi | stdlib.h | ervp_stdlib.h |
    | atof | stdlib.h | ervp_stdlib.h |
    | exit | stdlib.h | ervp_platform_api.h |

- When replacing header files:

    - You do not need to change how the functions are used in the code.

    - Original functions are redefined using macros and automatically mapped to the provided alternatives.

    - The replacement function names generally follow the format: `#(original function)_rvx`.

    - Therefore, the original functions must not be included in the compiled ELF file.

## File I/O

Standard file I/O is not supported. See [File I/O](rvx-sw-manual-en-fileio.md).
