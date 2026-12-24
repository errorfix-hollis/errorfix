---
error: "ModuleNotFoundError: No module named 'fastapi'"
error_full: |
  Traceback (most recent call last):
    File "/app/main.py", line 1, in <module>
      from fastapi import FastAPI
  ModuleNotFoundError: No module named 'fastapi'
cat: python
description: "FastAPI isn't installed in the Python environment that runs your app. Often uvicorn comes from a different install than FastAPI. Install both into one venv and start the server through that interpreter."
tldr: "Activate your venv and run `python -m pip install \"fastapi[standard]\"` (or `pip install fastapi uvicorn`). Start the app with `python -m uvicorn main:app --reload` so uvicorn uses the same interpreter. In Docker, add `fastapi` and `uvicorn` to requirements.txt and rebuild."
keywords: modulenotfounderror no module named fastapi pip install fastapi uvicorn main app reload venv vscode docker requirements.txt fastapi standard pydantic
related: [python-modulenotfounderror-no-module-named, python-modulenotfounderror-no-module-named-pydantic-core, python-modulenotfounderror-no-module-named-flask]
---
## What it means

The interpreter that imported `main.py` has no `fastapi` package on its `sys.path`. FastAPI apps are usually started by another program (uvicorn, gunicorn, the `fastapi` CLI), so the question is: which Python does *that* program use?

```bash
python -c "import sys; print(sys.executable)"
which uvicorn          # Windows: where uvicorn
python -m pip show fastapi
```

If `uvicorn` lives in a different folder than your venv's `python`, that is the bug.

## Fix 1: install FastAPI into the active environment

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install "fastapi[standard]"
```

`fastapi[standard]` also installs uvicorn and the `fastapi` command. The quotes stop zsh from treating `[...]` as a glob. For a minimal install: `python -m pip install fastapi uvicorn`.

## Fix 2: run uvicorn through the same interpreter

A globally installed `uvicorn` (e.g. from pipx, Homebrew or another Python) imports your app with *its* Python, which doesn't have FastAPI. Run it as a module instead:

```bash
python -m uvicorn main:app --reload
```

or with the FastAPI CLI from the venv:

```bash
fastapi dev main.py
```

## Fix 3: select the right interpreter in your editor

If it runs in the terminal but VS Code shows the error (or the "Run" button fails), choose **Python: Select Interpreter** and pick `.venv`. In PyCharm set the project interpreter to the venv. Restart the editor's terminal after creating the venv.

## Fix 4: Docker

The container only has what you install in the image:

```text
# requirements.txt
fastapi
uvicorn[standard]
```

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Rebuild after editing requirements: `docker compose build --no-cache` or `docker build --no-cache .`. If you mount your source over `/app` with a volume, make sure you don't also hide a venv that lived inside it.

## Fix 5: serverless / reloader subprocess

- With `--reload`, uvicorn starts a subprocess with the same interpreter, so the fix is still Fix 2.
- On platforms like AWS Lambda or Vercel, `fastapi` must be in the deployed requirements file at the project root the platform reads.

## Fix 6: a file named fastapi.py

A file `fastapi.py` in your project shadows the real package and gives `ImportError: cannot import name 'FastAPI' from partially initialized module 'fastapi'`. Rename it and delete `__pycache__`.
