---
error: "ModuleNotFoundError: No module named 'uvicorn'"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 1, in <module>
      import uvicorn
  ModuleNotFoundError: No module named 'uvicorn'
  /usr/bin/python3: No module named uvicorn
  uvicorn: command not found
cat: python
description: "Uvicorn, the ASGI server used to run FastAPI and Starlette apps, is not installed in the Python environment you are running. Install it into the right interpreter or virtualenv and start it with python -m uvicorn."
tldr: "Activate your virtualenv, then `python -m pip install \"uvicorn[standard]\"` and start the app with `python -m uvicorn main:app --reload`. Using `python -m` guarantees pip and uvicorn use the same interpreter. In Docker, add `uvicorn` to requirements.txt and rebuild."
keywords: python modulenotfounderror no module named uvicorn uvicorn command not found fastapi starlette asgi pip install uvicorn standard venv python -m uvicorn docker requirements
related: [python-modulenotfounderror-no-module-named-fastapi, python-modulenotfounderror-no-module-named, python-externally-managed-environment]
---
## What it means

Python could not find the `uvicorn` package on its import path. Either it was never installed, or it was installed for a different Python (another version, the system Python, or a different virtualenv). The shell form, `uvicorn: command not found`, means the `uvicorn` script is not on your `PATH`, which has the same causes.

Uvicorn is a separate package: installing `fastapi` alone does not always pull it in.

## Cause 1: not installed

```bash
python -m pip install "uvicorn[standard]"
```

`[standard]` adds optional speedups (uvloop, httptools, websockets support, `--reload` file watching via watchfiles). Plain `uvicorn` also works. The quotes stop zsh from treating the brackets as a glob.

Recent FastAPI versions offer `pip install "fastapi[standard]"`, which includes uvicorn and the `fastapi` CLI.

## Cause 2: installed into a different interpreter

Check which Python runs your code and where pip installs:

```bash
which python; python --version
python -m pip show uvicorn       # prints Location if installed
```

Always pair them with `python -m`:

```bash
python -m pip install uvicorn
python -m uvicorn main:app --reload
```

On Windows use `py -m pip install uvicorn` and `py -m uvicorn main:app`.

## Cause 3: virtualenv not activated

If you installed it inside a venv, activate it in every new terminal:

```bash
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\activate           # Windows
```

In VS Code, pick the venv with *Python: Select Interpreter*, otherwise the Run button uses another Python. Debian/Ubuntu block system-wide `pip install` (see [externally-managed-environment](/python/python-externally-managed-environment/)); a venv is the fix there too.

## Cause 4: `uvicorn: command not found` after `pip install --user`

User installs put scripts in `~/.local/bin` (Linux) or `~/Library/Python/3.x/bin` (macOS), which may not be on `PATH`. Either add it, or skip the script entirely with `python -m uvicorn`.

## Cause 5: Docker image built without it

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Make sure `uvicorn` is listed in `requirements.txt`, then rebuild with `docker build --no-cache .` so the old layer is not reused. `--host 0.0.0.0` is needed to reach the server from outside the container.

## Cause 6: a file named `uvicorn.py`

A file called `uvicorn.py` in your project shadows the real package and can cause import errors. Rename it and delete any `__pycache__` folder.
