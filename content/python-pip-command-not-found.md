---
error: "pip: command not found"
error_full: |
  bash: pip: command not found
cat: python
description: The pip command isn't on your PATH. Use python3 -m pip, or install pip for your Python.
tldr: "Use `python3 -m pip install <package>`. If that says `No module named pip`, install it: `sudo apt install python3-pip` on Debian/Ubuntu, `python3 -m ensurepip --upgrade` on most other systems."
keywords: pip command not found pip3 not recognized windows python -m pip ensurepip
related: [python-modulenotfounderror-no-module-named, python-externally-managed-environment]
---
## What it means

Your shell can't find a program called `pip`. Many systems only ship `pip3`, or pip is installed but its folder isn't on your PATH.

## Fix 1: use python -m pip

This always works when pip is installed for that Python, and it's the officially recommended way:

```bash
python3 -m pip --version
python3 -m pip install requests
```

On Windows: `py -m pip install requests`.

## Fix 2: try pip3

```bash
pip3 install requests
```

## Fix 3: install pip

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install python3-pip

# Fedora
sudo dnf install python3-pip

# other systems, from Python itself (disabled for the system Python on Debian/Ubuntu)
python3 -m ensurepip --upgrade
```

On Debian 12+ and Ubuntu 23.04+, installing packages with pip outside a virtual environment then gives `externally-managed-environment`. Use a venv, which comes with its own pip:

```bash
sudo apt install python3-venv     # Debian/Ubuntu only
python3 -m venv .venv
source .venv/bin/activate
pip install requests
```

## Windows: 'pip' is not recognized as an internal or external command

Python's `Scripts` folder isn't on PATH. Re-run the Python installer, choose **Modify**, and tick **Add Python to environment variables**, or use `py -m pip` which doesn't need PATH.

## macOS

macOS has no plain `python` or `pip` command (Python 2 was removed in 12.3), and `/usr/bin/python3` belongs to Apple's developer tools. Install Python from python.org or Homebrew (`brew install python`), then use `python3 -m pip`, ideally inside a virtual environment.
