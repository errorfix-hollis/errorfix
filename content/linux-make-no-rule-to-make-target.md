---
error: "make: *** No rule to make target"
error_full: |
  make: *** No rule to make target 'build'.  Stop.
  make: *** No rule to make target 'util.o', needed by 'app'.  Stop.
  make: *** No targets specified and no makefile found.  Stop.
cat: linux
description: "make was asked for a target or file that doesn't exist, and the Makefile has no rule to create it. Usually you're in the wrong directory, the target name is misspelled, or a listed source file is missing or was renamed."
tldr: "Run make where the Makefile is: `ls Makefile` or `make -C path/to/project`. If the message says `needed by`, the file in the first quotes is missing: fix its path in the Makefile or restore it. If it's an old header, delete the stale dependency files with `make clean` or `find . -name '*.d' -delete`."
keywords: make no rule to make target needed by stop makefile no targets specified and no makefile found missing file wrong directory stale dependency .d header gnu make
related: [linux-command-not-found, linux-cp-cannot-stat-no-such-file-or-directory, linux-error-while-loading-shared-libraries]
---
## What it means

make looks for a file with the target's name, or a rule that can produce it. It found neither. Whether the message contains `needed by` tells you where to look:

- **`No rule to make target 'build'`**: the target you typed doesn't exist.
- **`No rule to make target 'util.o', needed by 'app'`**: your target exists, but something it depends on can't be found or built.

## Cause 1: wrong directory or no Makefile

make only reads the Makefile in the current directory. By default GNU make looks for `GNUmakefile`, `makefile` and `Makefile`.

```bash
ls -l [Mm]akefile
make -C path/to/project build     # run it in another directory
make -f build.mk build            # use a different file name
```

If the project has a `CMakeLists.txt` or a `configure` script but no Makefile, it must be generated first:

```bash
cmake -B build && cmake --build build
# or
./configure && make
```

If `configure` or `cmake` stopped with an error, no Makefile was written. Fix that error first.

## Cause 2: the target isn't defined

Check the spelling and list what the Makefile offers:

```bash
grep -E '^[A-Za-z0-9_.-]+ *:' Makefile
```

Names are case-sensitive. Not every project has an `install`, `test` or `clean` target.

## Cause 3: a source file is missing or in another folder

```make
app: main.o util.o
	gcc -o $@ $^
```

make can build `util.o` from `util.c` with a built-in rule, but only if `util.c` is there. If it was renamed, moved to `src/`, or never committed, you get `No rule to make target 'util.o', needed by 'app'`.

```bash
ls util.*
git status --short                 # deleted or renamed files?
git submodule update --init        # sources in a submodule that was never fetched?
```

Then fix the path in the Makefile. To see everything make tried for one file:

```bash
make -d | grep "util"
```

Remember that Linux file names are case-sensitive: `Util.c` doesn't satisfy `util.c`, even if the build worked on a Mac or Windows machine.

## Cause 4: a deleted header in old dependency files

```
make: *** No rule to make target 'old.h', needed by 'main.o'.  Stop.
```

If no source file includes `old.h` any more, the name comes from an automatically generated `.d` file from an earlier build. Confirm it and delete those files:

```bash
grep -rl "old.h" --include='*.d' .
find . -name '*.d' -delete
make
```

To prevent it, generate dependencies with `gcc -MMD -MP`. `-MP` adds an empty rule for each header, so deleting one no longer breaks the build.

## Cause 5: a pattern rule doesn't match

```make
build/%.o: src/%.c
	gcc -c $< -o $@
```

This builds `build/util.o` only from `src/util.c`. A file in `src/net/util.c` needs the target `build/net/util.o`. Print the lists your Makefile computes to spot wrong paths:

```make
$(info OBJS = $(OBJS))
```
