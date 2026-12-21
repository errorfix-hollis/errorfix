---
error: "/usr/bin/env: 'python': No such file or directory"
error_full: |
  /usr/bin/env: 'python': No such file or directory
cat: linux
description: "A script starts with `#!/usr/bin/env python`, but there is no command named `python` on your PATH. Modern Debian, Ubuntu and macOS ship only `python3`."
tldr: "On Debian/Ubuntu install the alias package: `sudo apt install python-is-python3`. Or change the script's first line to `#!/usr/bin/env python3`. Inside a project, activate the virtualenv first (`source .venv/bin/activate`), which provides `python`."
keywords: usr bin env python no such file or directory shebang python-is-python3 python3 ubuntu debian macos node-gyp env python not found
related: [linux-bad-interpreter-no-such-file, python-command-not-found, linux-command-not-found]
---
## What it means

The first line of the script (the *shebang*) is `#!/usr/bin/env python`. `env` searches your `PATH` for an executable called exactly `python` and found none. Since Python 2 was retired, Ubuntu 20.04+, Debian 11+ and recent macOS install the interpreter only as `python3`, so older scripts and some build tools (node-gyp, Android/Chromium build scripts, old Makefiles) break.

Confirm:

```bash
command -v python python3
head -1 ./script.py
```

If the message instead shows `'python\r'`, the file has Windows line endings; see [bad interpreter: No such file or directory](/linux/linux-bad-interpreter-no-such-file/) and convert with `dos2unix script.py`.

## Fix 1: install the `python` alias (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install python-is-python3
python --version
```

This package just adds a `/usr/bin/python` symlink to `python3`. It's the cleanest system-wide fix.

On Fedora/RHEL, `python3` is usually already available as `python` too; if not, `sudo dnf install python-unversioned-command`.

## Fix 2: fix the shebang

If you own the script, point it at Python 3 explicitly:

```bash
sed -i '1s|^#!/usr/bin/env python$|#!/usr/bin/env python3|' script.py
```

Or run it with the interpreter directly, which ignores the shebang:

```bash
python3 script.py
```

## Fix 3: use a virtual environment

Inside an activated venv, `python` always exists:

```bash
python3 -m venv .venv
source .venv/bin/activate
python script.py
```

This is also the right fix when the script needs packages, since the system Python may refuse `pip install` (see [externally-managed-environment](/python/python-externally-managed-environment/)).

## Fix 4: macOS

macOS has no `python` command; Homebrew installs `python3`. Homebrew also provides unversioned symlinks in its `libexec/bin` directory:

```bash
echo 'export PATH="$(brew --prefix python)/libexec/bin:$PATH"' >> ~/.zshrc
exec zsh
python --version
```

Alternatively use pyenv and set a global version (`pyenv global 3.12`), which provides `python`.

## Fix 5: a symlink in your own PATH (no root)

```bash
mkdir -p ~/.local/bin
ln -s "$(command -v python3)" ~/.local/bin/python
export PATH="$HOME/.local/bin:$PATH"
```

## The script really needs Python 2

If the script uses `print "x"` style syntax, it's Python 2 code and will fail under Python 3 with a SyntaxError. Port it (the code itself must be changed), or run it in a container with an old image (`docker run --rm -v "$PWD":/w -w /w python:2.7 python script.py`).
