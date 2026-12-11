---
error: "ERROR: \"docker buildx build\" requires exactly 1 argument."
error_full: |
  ERROR: "docker buildx build" requires exactly 1 argument.
  See 'docker buildx build --help'.

  Usage:  docker buildx build [OPTIONS] PATH | URL | -

  Start a build
cat: docker
description: "docker build needs exactly one positional argument, the build context (usually `.`). You either left it out, or the shell split something into extra arguments: an unquoted path with spaces, a broken line continuation, or a copy-pasted en dash instead of `-`."
tldr: "Add the build context at the end: `docker build -t myapp .`. Quote values containing spaces (`--build-arg \"MSG=hello world\"`, `\"$PWD\"`), make sure each `\\` line continuation is the last character on its line, and retype any `-t`/`-f` flags pasted from a web page."
keywords: docker build requires exactly 1 argument docker buildx build requires exactly 1 argument see docker build --help missing dot build context path spaces quote build-arg line continuation backslash en dash powershell
related: [docker-failed-to-read-dockerfile, docker-unknown-shorthand-flag-d-in-d, docker-invalid-reference-format]
---
## What it means

The usage line explains it: `docker build [OPTIONS] PATH | URL | -`. After the options, Docker expects one and only one *build context*. With BuildKit (the default builder), `docker build` is an alias for `docker buildx build`, so the message names `buildx` even if you typed `docker build`.

"Exactly 1" fails in two directions: **zero** arguments (no context given) or **two or more** (the shell split your command differently than you think).

## Cause 1: forgot the build context (the dot)

```bash
docker build -t myapp              # error: no context
docker build -t myapp .            # OK: current directory is the context
docker build -t myapp -f docker/Dockerfile .   # Dockerfile elsewhere, context still "."
```

`-f` selects the Dockerfile, but it does not replace the context argument. The context is the directory whose files `COPY` and `ADD` can see.

## Cause 2: unquoted spaces

Paths or values with spaces become several arguments:

```bash
# "My Projects/app" splits into two arguments
docker build -t myapp /home/me/My Projects/app
docker build -t myapp "/home/me/My Projects/app"      # OK

# Build arg with a space: "world" becomes a second positional argument
docker build --build-arg MSG=hello world -t myapp .
docker build --build-arg "MSG=hello world" -t myapp .  # OK
```

The same happens with an unquoted variable that contains spaces, e.g. `$(pwd)` in a folder with spaces: use `"$(pwd)"`.

## Cause 3: broken line continuation

In multi-line commands, the backslash must be the very last character on the line. A trailing space after `\` ends the command early or splits it:

```bash
docker build \
  -t myapp \
  --build-arg VERSION=1.2 \
  .
```

Check for trailing whitespace with `cat -A script.sh` (lines should end in `\$`, not `\ $`). Shell scripts saved with Windows CRLF line endings break continuations the same way; see the [line ending inspector](/tools/line-ending-whitespace-inspector/).

Shell-specific continuation characters:

- bash/zsh: `\`
- PowerShell: backtick `` ` ``
- Windows cmd: `^`

Using `\` in PowerShell or cmd makes each line a separate command.

## Cause 4: dashes copied from a web page

Docs and chat apps often turn `--tag` or `-t` into an en dash `–t` or em dash `—tag`. Docker doesn't see a flag; it sees an extra positional argument. Retype the dashes by hand.

## Cause 5: an empty variable for a flag value

```bash
TAG=
docker build -t $TAG .       # becomes: docker build -t .  → "." is used as the tag, no context left
docker build -t "myapp:${TAG:-latest}" .   # safe default
```

In CI, check that variables like `$IMAGE` or `$CI_COMMIT_SHA` are actually set in that job.

## Debugging

Print exactly what the shell passes to Docker:

```bash
set -x
docker build -t myapp --build-arg "MSG=$MSG" .
set +x
```

Each separate argument appears in the trace, so an extra or missing one is easy to spot.
