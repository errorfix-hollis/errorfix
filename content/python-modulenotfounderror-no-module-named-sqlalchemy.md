---
error: "ModuleNotFoundError: No module named 'sqlalchemy'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 1, in <module>
      from sqlalchemy import create_engine
  ModuleNotFoundError: No module named 'sqlalchemy'
cat: python
description: "The Python interpreter running your code can't find SQLAlchemy: it isn't installed in that environment (venv, conda, Docker image). Install it with the same interpreter that runs the script."
tldr: "Run `python -m pip install SQLAlchemy` using the exact interpreter that runs your app (activate the venv first, or use `/path/to/venv/bin/python -m pip`). For `No module named 'flask_sqlalchemy'` install `Flask-SQLAlchemy`. Check with `python -c \"import sqlalchemy; print(sqlalchemy.__version__)\"`."
keywords: modulenotfounderror no module named sqlalchemy pip install sqlalchemy flask_sqlalchemy flask-sqlalchemy venv virtualenv conda vscode interpreter docker requirements.txt
related: [python-modulenotfounderror-no-module-named, python-modulenotfounderror-no-module-named-flask, python-modulenotfounderror-no-module-named-psycopg2]
---
## What it means

`import sqlalchemy` searched every folder on `sys.path` of the *current interpreter* and found nothing. The package on PyPI is called `SQLAlchemy`; the import name is `sqlalchemy` (lowercase). Most of the time it is installed, just into a different Python.

Find out which Python runs your code:

```bash
python -c "import sys; print(sys.executable)"
python -m pip show SQLAlchemy
```

## Fix 1: install it into the right interpreter

```bash
python -m pip install SQLAlchemy
```

Use `python -m pip` rather than plain `pip`: `pip` on your PATH may belong to another Python. On Windows use `py -m pip install SQLAlchemy`.

Verify:

```bash
python -c "import sqlalchemy; print(sqlalchemy.__version__)"
```

If pip says `externally-managed-environment` (Debian/Ubuntu system Python), create a virtual environment instead of installing globally.

## Fix 2: activate your virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install SQLAlchemy
```

If it works in the terminal but not in your editor, the editor uses another interpreter. In VS Code: **Python: Select Interpreter** and pick `.venv`. In PyCharm: Settings, Project, Python Interpreter.

In Jupyter, install into the kernel's Python from a cell:

```python
%pip install SQLAlchemy
```

## Fix 3: the error names a related package

These are separate packages with their own install names:

| Error says | Install |
|---|---|
| `No module named 'flask_sqlalchemy'` | `pip install Flask-SQLAlchemy` |
| `No module named 'sqlmodel'` | `pip install sqlmodel` |
| `No module named 'alembic'` | `pip install alembic` |
| `No module named 'psycopg2'` (Postgres driver) | `pip install psycopg2-binary` |
| `No module named 'pymysql'` | `pip install PyMySQL` |

SQLAlchemy itself does not include database drivers (except SQLite, which comes from Python's `sqlite3`), so after fixing the import you may hit the driver error next.

## Fix 4: Docker or deployment

The image only has what `requirements.txt` lists. Add it:

```text
SQLAlchemy>=2.0
```

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Rebuild without stale layers: `docker build --no-cache -t myapp .`

## Fix 5: a local file shadows the package

A file or folder named `sqlalchemy.py` / `sqlalchemy/` in your project gets imported instead, usually producing `ImportError: cannot import name 'create_engine'` instead. Rename it and delete `__pycache__`.

## Note on SQLAlchemy 2.0 imports

If the module now imports but old code fails, note that 2.0 moved `declarative_base` to `sqlalchemy.orm`:

```python
from sqlalchemy.orm import declarative_base
```

Pin `SQLAlchemy<2.0` only if you can't update old code yet.
