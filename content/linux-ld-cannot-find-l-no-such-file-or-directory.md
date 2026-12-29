---
error: "/usr/bin/ld: cannot find -lxxx: No such file or directory"
error_full: |
  /usr/bin/ld: cannot find -lz: No such file or directory
  collect2: error: ld returned 1 exit status
cat: linux
description: "The linker can't find the library you asked for with -l. Install its development package, or add the library's folder with -L."
tldr: "`-lz` means the linker looks for `libz.so` or `libz.a`. On Debian and Ubuntu, install the development package, e.g. `sudo apt-get install zlib1g-dev`, because the normal package only has `libz.so.1`. If the library is in your own folder, add it: `gcc main.c -L/path/to/lib -lfoo`."
keywords: usr bin ld cannot find -l no such file or directory collect2 error ld returned 1 exit status gcc g++ linker library dev package lz lssl lcurl lpq library_path
related: [linux-undefined-reference-to, linux-error-while-loading-shared-libraries, rust-linking-with-cc-failed]
---
## What it means

`-lNAME` tells the linker to find a file called `libNAME.so` or `libNAME.a` in its search folders. It found neither. Your code compiled; only the final linking step failed.

To get the file name, put `lib` in front and `.so` at the end: `-lz` is `libz.so` and `-lcurl` is `libcurl.so`.

## Cause 1: the development package isn't installed

This is the usual cause, and it's confusing because the library may seem to be installed already:

```bash
ldconfig -p | grep libz
# libz.so.1 (libc6,x86-64) => /lib/x86_64-linux-gnu/libz.so.1
```

Programs use `libz.so.1` when they run, but the linker wants `libz.so` without the number. On Debian and Ubuntu that file is in the `-dev` package:

| Flag | Debian/Ubuntu package |
|---|---|
| `-lz` | `zlib1g-dev` |
| `-lssl`, `-lcrypto` | `libssl-dev` |
| `-lcurl` | `libcurl4-openssl-dev` |
| `-lpq` | `libpq-dev` |
| `-lmysqlclient` | `libmysqlclient-dev` (Ubuntu) |
| `-lsqlite3` | `libsqlite3-dev` |
| `-lffi` | `libffi-dev` |

```bash
sudo apt-get install zlib1g-dev
```

For any other library, search by file name:

```bash
sudo apt-get install apt-file
sudo apt-file update
apt-file search libfoo.so
```

Don't create the `libz.so` symlink by hand. The `-dev` package also brings the matching headers, which you'll need anyway.

## Cause 2: the library is in a folder the linker doesn't search

For a library you built yourself or unpacked somewhere, add the folder with `-L`:

```bash
gcc main.c -L/opt/foo/lib -lfoo -o app
```

If you can't change the command, set an environment variable for gcc:

```bash
LIBRARY_PATH=/opt/foo/lib make
```

`LD_LIBRARY_PATH` is different: it's used when the program runs. If linking now works but the program stops with `error while loading shared libraries`, store the folder in the binary:

```bash
gcc main.c -L/opt/foo/lib -lfoo -Wl,-rpath,/opt/foo/lib -o app
```

On macOS with Homebrew, libraries are under the Homebrew prefix:

```bash
clang main.c -L"$(brew --prefix)/lib" -lfoo -o app
```

## Cause 3: the name after -l is wrong

Leave out `lib` and the extension. For `libfoo.a`, write `-lfoo`, not `-llibfoo` or `-lfoo.a`. You can also give the exact file name or simply pass the path:

```bash
gcc main.c -L. -l:libfoo.a -o app
gcc main.c ./libfoo.a -o app
```

If the library supports pkg-config, let it write the flags for you:

```bash
gcc main.c $(pkg-config --cflags --libs libssl) -o app
```

## Cause 4: 32-bit and 64-bit don't match

```
/usr/bin/ld: skipping incompatible .../libgcc.a when searching for -lgcc
/usr/bin/ld: cannot find -lgcc: No such file or directory
```

`skipping incompatible` means the file was found but is for another architecture. Here the program was built with `-m32` on a 64-bit system. Remove `-m32`, or install the 32-bit compiler files on 64-bit Ubuntu:

```bash
sudo apt-get install gcc-multilib
```

## See where the linker looks

```bash
ld -lfoo --verbose | grep "attempt to open"
```

This prints every path it tried. If your folder isn't in the list, use `-L`.

It's a different problem if you get `undefined reference to ...`: the library was found, but a function wasn't.
