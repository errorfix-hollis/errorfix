---
error: "source: not found"
error_full: |
  /bin/sh: 1: source: not found
  sh: 1: source: not found
  ./deploy.sh: 3: source: not found
cat: linux
description: "The script is being run by /bin/sh, which on Debian and Ubuntu is dash. `source` is a bash builtin; POSIX sh only has the `.` command."
tldr: "Use the POSIX form `. ./venv/bin/activate` instead of `source ./venv/bin/activate`, or run the script with bash: `bash script.sh` / shebang `#!/usr/bin/env bash`. In a Dockerfile add `SHELL [\"/bin/bash\", \"-c\"]`; in a Makefile set `SHELL := /bin/bash`."
keywords: linux source not found /bin/sh 1 source not found dash bash builtin dot command dockerfile RUN source makefile cron venv activate ubuntu debian
related: [linux-bad-interpreter-no-such-file, linux-syntax-error-near-unexpected-token, linux-command-not-found]
---
## What it means

`source file` reads and runs `file` in the current shell. It's built into bash and zsh, but not part of POSIX `sh`. On Debian, Ubuntu and many Docker images, `/bin/sh` is **dash**, a minimal POSIX shell, so it looks for an external program called `source`, finds none, and prints `source: not found`.

The portable equivalent is a single dot:

```sh
. ./config.env
. venv/bin/activate
```

Check which shell `sh` is:

```bash
ls -l /bin/sh      # e.g. /bin/sh -> dash
```

## Cause 1: running the script with `sh`

`sh script.sh` ignores the shebang and runs the file with dash. Either run it with bash, or make it executable and run it directly so the shebang is used:

```bash
bash deploy.sh
# or
chmod +x deploy.sh
./deploy.sh
```

with this as the first line of the script:

```bash
#!/usr/bin/env bash
```

If the shebang is already `#!/bin/bash` and you still get the error, check that it's really the first line (no blank line or BOM before it) and that the file doesn't have Windows line endings.

## Cause 2: Dockerfile `RUN source ...`

`RUN` uses `/bin/sh -c` by default:

```dockerfile
RUN source /opt/venv/bin/activate && pip install -r requirements.txt   # fails on Debian/Ubuntu images
```

Options:

```dockerfile
# use the POSIX dot
RUN . /opt/venv/bin/activate && pip install -r requirements.txt

# or switch the shell for following RUN lines
SHELL ["/bin/bash", "-c"]
RUN source /opt/venv/bin/activate && pip install -r requirements.txt
```

For virtualenvs in images, it's simpler to put the venv on `PATH` instead of activating it:

```dockerfile
ENV PATH="/opt/venv/bin:$PATH"
RUN pip install -r requirements.txt
```

Also remember that each `RUN` is a new shell: anything you source in one `RUN` line is gone in the next.

## Cause 3: Makefile recipes

Make runs recipe lines with `/bin/sh`. Set the shell at the top of the Makefile:

```make
SHELL := /bin/bash

test:
	source venv/bin/activate && pytest
```

or use `. venv/bin/activate` in the recipe.

## Cause 4: cron jobs and other tools

cron runs commands with `/bin/sh` unless `SHELL=/bin/bash` is set at the top of the crontab. The same applies to `subprocess.run(..., shell=True)` in Python, `child_process.exec` in Node, and CI `script:` steps on some runners. Use `.`, or invoke `bash -c '...'` explicitly.

## Note: sourcing doesn't work from a child script

Even with bash, `./activate.sh` runs in a *new* process; environment changes vanish when it exits. To affect your current shell you must source the file (`. ./activate.sh`) from that shell.
