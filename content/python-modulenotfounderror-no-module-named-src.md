---
error: "ModuleNotFoundError: No module named 'src'"
error_full: |
  Traceback (most recent call last):
    File "/home/me/project/tests/test_app.py", line 1, in <module>
      from src.app import create_app
  ModuleNotFoundError: No module named 'src'
cat: python
description: "Python can't find the `src` folder on `sys.path`. The project root isn't on the import path because of where you ran the script from, or how the project is laid out."
tldr: "Run from the project root as a module: `python -m tests.test_app` (or `python -m src.main`), not `python tests/test_app.py`. For pytest add `pythonpath = [\".\"]` under `[tool.pytest.ini_options]`, or install the project with `pip install -e .` and import the package name instead of `src`."
keywords: python modulenotfounderror no module named src import src pytest sys.path project root python -m pip install -e src layout pythonpath vscode
related: [python-modulenotfounderror-no-module-named, python-attempted-relative-import-with-no-known-parent-package, python-importerror-attempted-relative-import-beyond-top-level-package]
---
## What it means

`import src.something` only works if the directory that *contains* `src/` is on `sys.path`. When you run `python path/to/script.py`, Python puts **the script's own directory** at the front of `sys.path`, not your current working directory. So running a file inside `tests/` or `src/` makes the project root invisible.

Check what Python sees:

```python
import sys; print(sys.path[0])
```

Typical layout:

```
project/
├── src/
│   ├── __init__.py
│   └── app.py
└── tests/
    └── test_app.py   # from src.app import create_app
```

## Fix 1: run as a module from the project root

```bash
cd project
python -m tests.test_app      # instead of: python tests/test_app.py
python -m src.main            # instead of: python src/main.py
```

With `-m`, the current directory is put on `sys.path`, so `src` is importable.

## Fix 2: pytest

pytest's default import mode inserts the test file's root directory (the first directory upward without an `__init__.py`), which is often not the project root. Tell pytest where to look (pytest 7+):

```toml
# pyproject.toml
[tool.pytest.ini_options]
pythonpath = ["."]
```

or in `pytest.ini`:

```ini
[pytest]
pythonpath = .
```

Running `python -m pytest` from the project root also works, because `-m` adds the current directory to `sys.path`.

## Fix 3: use a proper src layout and install the package

In the standard "src layout", `src` is **not** a package name; it's a folder that holds your package:

```
project/
├── pyproject.toml
└── src/
    └── myapp/
        ├── __init__.py
        └── app.py
```

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "myapp"
version = "0.1.0"
```

```bash
pip install -e .
```

Then import `from myapp.app import create_app` everywhere. This works no matter which directory you run from.

## Fix 4: set PYTHONPATH (quick workaround)

```bash
PYTHONPATH=. python tests/test_app.py          # Linux/macOS
$env:PYTHONPATH="."; python tests\test_app.py  # PowerShell
```

In VS Code, add to `.env` in the workspace root: `PYTHONPATH=.` (the Python extension reads it for runs and tests by default).

## Fix 5: Docker

If it works locally but not in a container, check `WORKDIR` and what you copied:

```dockerfile
WORKDIR /app
COPY . .
CMD ["python", "-m", "src.main"]
```

`COPY src/ .` copies the *contents* of `src`, so there is no `src` folder in the image anymore.

Avoid `sys.path.append(...)` hacks inside your code; they break as soon as the file moves.
