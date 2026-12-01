---
error: "ImportError: attempted relative import beyond top-level package"
error_full: |
  Traceback (most recent call last):
    File "/home/me/project/app/api/routes.py", line 1, in <module>
      from ..models import User
  ImportError: attempted relative import beyond top-level package
cat: python
description: "A relative import with dots (`..models`) tries to go above the topmost package Python knows about. That happens when you run the script from inside the package or the start directory makes a subpackage the top level."
tldr: "Run from the project root as a module: `cd project && python -m app.api.routes` (not `python app/api/routes.py` or `cd app && python -m api.routes`). Or switch to absolute imports like `from app.models import User`."
keywords: python importerror attempted relative import beyond top-level package from .. import python -m package __init__.py sys.path absolute import pytest rootdir
related: [python-attempted-relative-import-with-no-known-parent-package, python-modulenotfounderror-no-module-named, python-importerror-cannot-import-name]
---
## What it means

Each leading dot in a relative import goes up one package level: `.` is the current package, `..` is its parent. Python works out the levels from the module's full name (`__name__`), and that name depends on **how you started the program**, not on the folder layout.

Layout:

```text
project/
  app/
    __init__.py
    models.py
    api/
      __init__.py
      routes.py      # from ..models import User
```

- Run as `app.api.routes`: `..` means `app`, and `app.models` is found.
- Run as `api.routes` (started from inside `app/`): `api` is the top-level package, and `..` would go above it - error.

## Fix 1: run from the project root with -m

```bash
cd project
python -m app.api.routes
```

Use dots, not slashes, and no `.py`. The current directory (`project`) is added to `sys.path`, so `app` becomes the top-level package.

For a web app, start it the same way from the root, for example `uvicorn app.main:app` or `python -m flask --app app run`.

## Fix 2: use absolute imports

Absolute imports don't depend on how deep the current module is:

```python
# app/api/routes.py
from app.models import User
```

These work as long as `project/` is on `sys.path` (running from the root, `pip install -e .`, or `PYTHONPATH=project`).

## Fix 3: add the missing __init__.py

Every directory in the chain should be a package. If `app/` lacks `__init__.py`, some tools (notably pytest) decide the top-level package is `api` and `..` breaks. Add empty `__init__.py` files to each package directory.

## Fix 4: pytest

pytest computes the module name from the nearest directory without `__init__.py`. Either:

- put `__init__.py` in `app/` and `app/api/` (and the tests package), or
- configure the source root in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
```

and use absolute imports (`from app.models import User`) in the tests.

## Fix 5: install the project

For anything bigger than a script, make it installable and install it in editable mode:

```bash
python -m pip install -e .
```

(with a minimal `pyproject.toml`). Then `app` is importable from anywhere and absolute imports always work.

## Don't: sys.path hacks

`sys.path.append("..")` at the top of a file may make it run, but it depends on the current working directory and breaks as soon as you start the program from somewhere else.

If your error says **"with no known parent package"** instead, you ran the file directly as a script; see [that page](/python/python-attempted-relative-import-with-no-known-parent-package/).
