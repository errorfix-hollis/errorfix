---
error: "Syntax error: \"(\" unexpected"
error_full: |
  ./deploy.sh: 3: Syntax error: "(" unexpected
  build.sh: 12: Syntax error: "(" unexpected (expecting "fi")
  /bin/sh: 1: Syntax error: "(" unexpected
cat: linux
description: "A script that uses bash features (arrays, function keyword, <(...) process substitution) was run by /bin/sh, which on Debian and Ubuntu is dash and doesn't support them."
tldr: "Run it with bash: `bash script.sh` (not `sh script.sh`), make sure line 1 is `#!/bin/bash` and run `./script.sh`. In a Dockerfile add `SHELL [\"/bin/bash\", \"-c\"]` or rewrite the line in POSIX sh."
keywords: syntax error ( unexpected dash sh bash array function keyword process substitution ubuntu debian /bin/sh shebang dockerfile run
related: [linux-syntax-error-near-unexpected-token, linux-bad-interpreter-no-such-file, linux-source-not-found]
---
## What it means

The message format `script: LINE: Syntax error: "(" unexpected` comes from **dash**, the shell Debian and Ubuntu use as `/bin/sh`. dash only supports POSIX shell syntax. Common bash-only constructs make it fail on the `(`:

```bash
files=(a.txt b.txt)            # arrays
function build() { ... }       # "function" keyword with ()
diff <(sort a) <(sort b)       # process substitution
```

(bash itself reports problems differently: `syntax error near unexpected token`, see [that page](/linux/linux-syntax-error-near-unexpected-token/).)

Check what `sh` is on your system:

```bash
ls -l /bin/sh       # /bin/sh -> dash
```

## Cause 1: running a bash script with `sh`

`sh script.sh` ignores the shebang and uses dash. Run it with bash:

```bash
bash script.sh
# or
chmod +x script.sh && ./script.sh
```

## Cause 2: wrong or missing shebang

When you run `./script.sh`, the first line decides the interpreter. `#!/bin/sh` means dash on Ubuntu. If the script uses bash features, say so:

```bash
#!/usr/bin/env bash
```

The shebang must be the very first line, with no blank line or BOM before it. Windows line endings break it too: check with `file script.sh` (look for "CRLF") and fix with `sed -i 's/\r$//' script.sh` (on macOS: `sed -i '' 's/\r$//' script.sh`).

## Cause 3: Dockerfile `RUN`, cron, make, npm scripts

These run commands with `/bin/sh -c`, so bash syntax fails there even if your login shell is bash.

Dockerfile:

```dockerfile
SHELL ["/bin/bash", "-c"]
RUN files=(a b c); echo "${files[@]}"
```

(Alpine images don't ship bash; install it with `apk add --no-cache bash` or write POSIX sh.)

Makefile: add `SHELL := /bin/bash` at the top.

crontab: set `SHELL=/bin/bash` at the top of the crontab, or call `bash /path/script.sh`.

## Cause 4: rewrite in POSIX sh

If the script must run under `sh` (minimal images, portability), avoid bash features:

```sh
# function: drop the "function" keyword
build() {
  echo building
}

# arrays: use positional parameters
set -- a.txt b.txt
for f in "$@"; do echo "$f"; done

# process substitution: use temp files
sort a > /tmp/a.sorted; sort b > /tmp/b.sorted
diff /tmp/a.sorted /tmp/b.sorted
```

`[[ ... ]]` and `==` are bash-only too: use `[ "$a" = "$b" ]`. Run `shellcheck script.sh` (with `#!/bin/sh` at the top) to list every non-POSIX construct.
