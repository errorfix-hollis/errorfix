---
error: "No module named pytest"
error_full: |
  /usr/bin/python3: No module named pytest
  ModuleNotFoundError: No module named 'pytest'
cat: python
description: "The Python interpreter you're running doesn't have pytest installed. Install it with that same interpreter: `python -m pip install pytest`, ideally inside the project's virtual environment."
tldr: "Install into the interpreter that runs your tests: `python -m pip install pytest`, then run `python -m pytest`. If you use a virtual environment, activate it first (`source .venv/bin/activate`). In an IDE, select that environment as the interpreter."
keywords: python no module named pytest modulenotfounderror pip install pytest python -m pytest venv virtual environment vscode pycharm command not found
related: [python-no-module-named-pip, python-externally-managed-environment, python-attempted-relative-import-with-no-known-parent-package]
---
## What it means

pytest isn't part of the standard library, so each interpreter or virtual environment needs its own copy. The first form of the message, `/usr/bin/python3: No module named pytest`, comes from `python -m pytest` and even shows which interpreter was used. The `ModuleNotFoundError` form comes from an `import pytest` line.

## Fix 1: install it with the same interpreter

```bash
python -m pip install pytest
python -m pytest --version
```

`python -m pip` guarantees that pip installs into the interpreter called `python`. A bare `pip install` may belong to a different one. On Windows, use `py -m pip install pytest`.

## Fix 2: use the project's virtual environment

If pip refuses with `externally-managed-environment`, or you have several projects, use a venv:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install pytest
python -m pytest
```

A new venv is empty, even if pytest is installed system-wide. A new terminal also starts without the venv active. Check which interpreter you're on:

```bash
python -c "import sys; print(sys.executable)"
```

The path should be inside `.venv`. If it isn't, activate the environment or call it directly: `.venv/bin/python -m pytest`.

## Fix 3: pytest works in the terminal, but not in the IDE

The editor is using another interpreter.

- **VS Code**: run "Python: Select Interpreter" from the Command Palette and choose the one in `.venv`.
- **PyCharm**: open the project's Python interpreter settings and choose the same environment.

## Fix 4: missing in CI or Docker

pytest is often installed by hand on a laptop and never written down. Add it to a development requirements file:

```
# requirements-dev.txt
-r requirements.txt
pytest
```

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

## If pytest runs, but your own package isn't found

This looks similar but is a different problem:

```
E   ModuleNotFoundError: No module named 'mypkg'
```

pytest is installed; it just can't import *your* code. With a `src/` layout, add the folder to the import path in `pytest.ini`:

```ini
[pytest]
pythonpath = src
```

Or install the project in editable mode with `python -m pip install -e .` if it has a `pyproject.toml`.

If the modules are in the project root instead, run `python -m pytest` rather than `pytest`: the `python -m` form adds the current directory to `sys.path`.
