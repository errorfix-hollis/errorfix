---
error: "ModuleNotFoundError: No module named 'streamlit'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 1, in <module>
      import streamlit as st
  ModuleNotFoundError: No module named 'streamlit'
cat: python
description: "Python can't find the streamlit package in the interpreter that is running your code. Usually it was installed into a different Python or venv, or you ran the script with `python app.py` from the wrong environment. Here's the fix."
tldr: "Install it into the same interpreter that runs the app: `python -m pip install streamlit`, then start the app with `python -m streamlit run app.py` (not `python app.py`). In VS Code / PyCharm select the venv where you installed it. Check with `python -c \"import streamlit, sys; print(streamlit.__version__, sys.executable)\"`."
keywords: modulenotfounderror no module named streamlit pip install streamlit streamlit run python -m streamlit venv conda vscode interpreter command not found
related: [python-modulenotfounderror-no-module-named, python-externally-managed-environment, python-modulenotfounderror-no-module-named-pandas]
---
## What it means

`import streamlit` searched the `site-packages` of the Python interpreter that is currently running and didn't find the package. Streamlit may well be installed on your machine, just for a *different* Python. Each venv, conda env and system Python has its own packages.

Find out which interpreter runs your code:

```bash
python -c "import sys; print(sys.executable)"
python -m pip show streamlit        # empty output = not installed here
```

## Fix 1: install into the right interpreter

Use `python -m pip`, so pip belongs to the same interpreter as `python`:

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
python -m pip install streamlit

# Windows (PowerShell)
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install streamlit
```

With conda: `conda activate myenv` then `python -m pip install streamlit` (or `conda install -c conda-forge streamlit`).

If pip refuses with `externally-managed-environment` on Debian/Ubuntu/Homebrew Python, use a venv as above; see [externally-managed-environment](/python/python-externally-managed-environment/).

## Fix 2: run it with streamlit, from the same environment

Streamlit apps are started with `streamlit run`, not `python app.py`:

```bash
python -m streamlit run app.py
```

`python -m streamlit` guarantees the same interpreter you installed into. A bare `streamlit run` may pick up a global `streamlit` script from another Python on your `PATH`, which then can't import your other packages (or the reverse). If `streamlit: command not found`, the venv isn't activated or its `bin`/`Scripts` directory isn't on `PATH`; `python -m streamlit` works either way.

## Fix 3: select the interpreter in your editor

VS Code: Ctrl+Shift+P → "Python: Select Interpreter" → choose `.venv`. The run button and integrated terminal then use it. PyCharm: Settings → Project → Python Interpreter. Jupyter: install into the kernel's interpreter from a notebook cell:

```python
%pip install streamlit
```

## Fix 4: a file named streamlit.py

If your own script is named `streamlit.py` (or there's a `streamlit/` folder in your project), it can shadow the real package. You'll then typically see `AttributeError: module 'streamlit' has no attribute ...` or a circular import error. Rename the file and delete any `__pycache__` next to it.

## Fix 5: deployment (requirements.txt)

On Streamlit Community Cloud, Docker or any server, dependencies come from your requirements file. Make sure it lists streamlit and your other imports:

```text
streamlit
pandas
```

In a Dockerfile, install and run with the same Python:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
CMD ["python", "-m", "streamlit", "run", "app.py", "--server.address=0.0.0.0"]
```

## Check

```bash
python -c "import streamlit, sys; print(streamlit.__version__, sys.executable)"
```

If this prints a version and the path of your venv, the same command used to run the app will work.
