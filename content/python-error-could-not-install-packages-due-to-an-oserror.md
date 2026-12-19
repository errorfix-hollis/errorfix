---
error: "ERROR: Could not install packages due to an OSError"
error_full: |
  ERROR: Could not install packages due to an OSError: [Errno 13] Permission denied: '/usr/local/lib/python3.10/dist-packages/...'
  Consider using the `--user` option or check the permissions.

  ERROR: Could not install packages due to an OSError: [WinError 5] Access is denied: 'C:\Python311\Lib\site-packages\...'

  ERROR: Could not install packages due to an OSError: [Errno 2] No such file or directory: 'C:\Users\me\...'
  HINT: This error might have occurred since this system does not have Windows Long Path support enabled.
cat: python
description: "pip failed while writing files. The bracketed part is the real error: no permission to write site-packages (Errno 13 / WinError 5), a file locked by a running program, Windows' 260-character path limit (Errno 2 with a long-path HINT), or a full disk (Errno 28)."
tldr: "Install into a virtual environment instead of the system Python: `python -m venv .venv`, activate it, then `python -m pip install <pkg>`. On Windows with WinError 5, close programs using Python (IDE, Jupyter) and run `python -m pip install --upgrade pip` rather than `pip install --upgrade pip`. For the long-path HINT, enable Windows long paths. For Errno 28, free disk space or use `--no-cache-dir`."
keywords: pip error could not install packages due to an oserror errno 13 permission denied winerror 5 access is denied errno 2 no such file or directory windows long path support errno 28 no space left consider using the --user option venv
related: [python-permissionerror-errno-13-permission-denied, python-externally-managed-environment, python-pip-command-not-found]
---
## What it means

This is pip's generic wrapper for an operating-system error while installing. Read what follows `OSError:`; each variant has a different fix.

## Cause 1: [Errno 13] Permission denied (Linux/macOS)

pip tried to write to a system location such as `/usr/lib/python3/dist-packages` or `/usr/local/lib/python3.x/` as a normal user.

### Fix 1: use a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install requests
```

Avoid `sudo pip install`: it mixes pip-managed files into the OS Python and can break system tools. On recent Debian/Ubuntu/Fedora, system pip is blocked anyway with `externally-managed-environment`.

For command-line tools you want globally, `pipx install <tool>` creates an isolated environment per tool.

If you really want a per-user install outside a venv: `python3 -m pip install --user <pkg>` (puts packages under `~/.local`).

If the permission error points *inside* your venv, the venv was probably created or modified with sudo. Fix ownership: `sudo chown -R "$USER" .venv`, or delete and recreate it.

## Cause 2: [WinError 5] Access is denied (Windows)

Two common reasons:

- **A file is in use.** pip can't replace a `.pyd`/`.dll`/`.exe` that a running process has loaded: your IDE's Python, a Jupyter kernel, a running script, or pip itself.
- **Python is installed for all users** under `C:\Program Files\` and you're not running an elevated prompt.

### Fix 2

```bat
REM upgrade pip via python -m so pip.exe isn't locked
python -m pip install --upgrade pip

REM install into a venv instead of the global Python
python -m venv .venv
.venv\Scripts\activate
python -m pip install numpy
```

Close VS Code/PyCharm/Jupyter terminals that use the same interpreter and retry. Antivirus scanning new files can also cause transient access errors; retrying usually works.

## Cause 3: [Errno 2] No such file or directory + Long Path HINT (Windows)

Some packages (often ML libraries) contain deeply nested files. With the default 260-character `MAX_PATH` limit the path can't be created.

### Fix 3: enable long paths

In an **administrator** PowerShell:

```powershell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
  -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```

Then open a new terminal and retry. Alternatively create the venv in a short path such as `C:\venvs\proj`. The Microsoft Store build of Python installs under a long `AppData\Local\Packages\...` path, which makes this more likely; the python.org installer avoids that.

## Cause 4: [Errno 28] No space left on device

Large wheels (PyTorch, TensorFlow) are downloaded and unpacked in the temp directory and pip's cache first.

```bash
df -h /tmp ~
python -m pip cache purge
python -m pip install --no-cache-dir torch
TMPDIR=/path/with/space python -m pip install torch     # Linux/macOS
```

In Docker builds, add `--no-cache-dir` to keep image layers small as well.

## Cause 5: [Errno 30] Read-only file system / [Errno 18] cross-device link

These come from unusual environments: a read-only container or mounted volume, or a temp dir on a different filesystem. Install into a writable venv, or point `TMPDIR` at a directory on the same filesystem as the target.

## Check which Python pip is using

Many of these errors come from installing into a different interpreter than you think:

```bash
python -m pip --version     # shows the path of the site-packages it writes to
```

Always invoke pip as `python -m pip` from the interpreter you'll actually run.
