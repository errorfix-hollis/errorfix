---
error: "undefined reference to"
error_full: |
  /usr/bin/ld: main.c:(.text+0x27): undefined reference to `sqrt'
  /usr/bin/ld: (.text+0x1b): undefined reference to `main'
  /usr/bin/ld: main.cpp:(.text+0x9): undefined reference to `foo()'
  collect2: error: ld returned 1 exit status
cat: linux
description: "The code compiled, but the linker can't find the body of a function or variable you use. Add the missing source file, object file or -l library to the link command, with libraries after the files that use them."
tldr: "Add what's missing to the link command, libraries last: `gcc main.c util.c -o app -lm`. For `main`, the program has no `main` function, or its file isn't in the command. For `std::` symbols, link with `g++` instead of `gcc`."
keywords: undefined reference to main collect2 error ld returned 1 exit status gcc g++ linker sqrt lm library order extern c vtable cmake target_link_libraries
related: [linux-error-while-loading-shared-libraries, linux-make-no-rule-to-make-target, rust-linking-with-cc-failed]
---
## What it means

Building a C or C++ program has two stages. The compiler only needs a *declaration* of each function, normally from a header. The linker then needs the actual code. This error comes from the linker (`ld`): something is declared and used, but its code isn't in any file or library you gave it. Including the header isn't enough.

`collect2: error: ld returned 1 exit status` just says that linking failed. The lines above it matter.

## Cause 1: a source file isn't in the command

```bash
gcc main.c -o app            # undefined reference to `foo'
gcc main.c foo.c -o app      # works
```

In a Makefile, add the `.o` file to the target. In CMake, add the source to the target:

```cmake
add_executable(app main.c foo.c)
```

## Cause 2: a library isn't linked

The maths functions are in a separate library on Linux:

```bash
gcc main.c -o app -lm
```

With CMake: `target_link_libraries(app PRIVATE m)`. For other libraries, `pkg-config` prints the right flags if the development package is installed:

```bash
gcc main.c -o app $(pkg-config --cflags --libs libcurl)
```

If the message is `cannot find -lfoo` instead, the flag is there but the library isn't installed or is in a folder that needs `-L/path`.

## Cause 3: the library comes before the code that uses it

The order matters. On Ubuntu, for example, this fails even though `-lm` is present:

```bash
gcc -lm main.c -o app        # undefined reference to `sqrt'
gcc main.c -o app -lm        # works
```

The linker reads from left to right and takes from a library only what's needed so far. Put libraries at the end, and if library A uses library B, write `-lA -lB`.

## Cause 4: undefined reference to `main'

The program has no entry point. Check for these:

- The file containing `main` is missing from the command, or wasn't saved.
- The name is misspelled, such as `Main` or `mian`.
- You're compiling one part of a program. Use `-c` to make an object file without linking: `gcc -c foo.c`.

## Cause 5: C++ calling C code

C++ changes function names to include the parameter types; C doesn't. The hint is that the message shows parentheses, as in `foo()`, while the library contains plain `foo`:

```bash
nm foo.o | grep foo          # "T foo" = a C function
```

Wrap the C header in the C++ code:

```cpp
extern "C" {
#include "foo.h"
}
```

## Cause 6: C++ specific cases

- **`std::cout` and other `std::` names**: you linked with `gcc`. Use `g++`, which adds the C++ standard library.
- **`vtable for A`**: a virtual function of class `A` is declared but never defined. Write its body, or make it pure virtual with `= 0`.
- **A template function**: its definition is in a `.cpp` file. Move it to the header, so that every file using it can see it.
- **A class method**: the definition lacks the class name. Write `void A::run() { }`, not `void run() { }`.
