---
error: "/bin/bash^M: bad interpreter: No such file or directory"
cat: linux
description: The script has Windows (CRLF) line endings, so Linux looks for an interpreter literally named "bash\r". Convert the file to Unix line endings.
tldr: "Run `sed -i 's/\\r$//' script.sh` (or `dos2unix script.sh`). Prevent it with a `.gitattributes` line: `*.sh text eol=lf`."
keywords: bad interpreter no such file or directory ^M crlf windows line endings dos2unix shebang bash script
related: [docker-exec-format-error, linux-permission-denied-running-script]
---
## What it means

The `^M` is a carriage return (`\r`). Windows ends lines with `\r\n`, Linux with `\n`. Your first line is read as `#!/bin/bash\r`, and there's no program called `bash\r`.

The wording depends on what starts the script. Bash 5.2 and later say `./script.sh: cannot execute: required file not found` for the same problem, and with a `#!/usr/bin/env bash` shebang you get `/usr/bin/env: 'bash\r': No such file or directory`.

## Fix

```bash
sed -i 's/\r$//' script.sh        # Linux (GNU sed)
sed -i '' 's/\r$//' script.sh     # macOS (BSD sed needs an argument after -i)
```

or

```bash
sudo apt install dos2unix
dos2unix script.sh
```

Check the result: `file script.sh` should no longer say "with CRLF line terminators".

## Fix it in your editor

- **VS Code:** click `CRLF` in the status bar and choose `LF`, then save.
- **Notepad++:** Edit → EOL Conversion → Unix (LF).

## Stop Git from converting it again

On Windows, `core.autocrlf=true` converts files to CRLF on checkout. Pin shell scripts to LF in the repository:

```gitattributes
# .gitattributes
*.sh text eol=lf
```

Then renormalise once: `git add --renormalize . && git commit -m "Normalize line endings"`. Copies already in your working folder keep their CRLF until they're checked out again: `rm script.sh && git checkout -- script.sh`.

## Other "bad interpreter" causes

If there's no `^M`, the interpreter path itself is wrong (e.g. `#!/usr/bin/python` on a system that only has `python3`). Use `#!/usr/bin/env python3` or `#!/usr/bin/env bash` so the interpreter is found on PATH.
