---
error: "ModuleNotFoundError: No module named 'docx'"
error_full: |
  Traceback (most recent call last):
    File "report.py", line 1, in <module>
      import docx
  ModuleNotFoundError: No module named 'docx'
cat: python
description: "Python can't find the docx module because the python-docx package isn't installed in the interpreter you're running. Install python-docx (not docx) into the right environment."
tldr: "Install the right package: `python -m pip install python-docx` (the import name is `docx`, the package name is `python-docx`). If you installed `docx` by mistake, run `python -m pip uninstall docx` first. Use the same `python` that runs your script, or select the venv in your IDE."
keywords: modulenotfounderror no module named docx python-docx pip install python-docx import docx word document no module named exceptions venv jupyter vscode
related: [python-modulenotfounderror-no-module-named, python-pip-command-not-found, python-externally-managed-environment]
---
## What it means

`import docx` looks for a module called `docx` in the current interpreter's `site-packages`. It isn't there. The module comes from the PyPI package **python-docx**: the package name and the import name are different, which is why this error is so common.

Check what the interpreter actually is and whether the package is installed for it:

```bash
python -c "import sys; print(sys.executable)"
python -m pip show python-docx
```

## Cause 1: python-docx isn't installed

```bash
python -m pip install python-docx
```

Then:

```python
from docx import Document

doc = Document()
doc.add_paragraph("Hello")
doc.save("hello.docx")
```

Using `python -m pip` (instead of a bare `pip`) guarantees the package goes into the same interpreter that `python` runs. On Windows use `py -m pip install python-docx`.

If pip refuses with `externally-managed-environment` (Debian/Ubuntu, Homebrew Python), create a virtual environment first:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install python-docx
```

## Cause 2: you installed the wrong package (`pip install docx`)

There is an old, unrelated package on PyPI called `docx`, written for Python 2. Installing it either fails or gives a different error on import, such as:

```
ModuleNotFoundError: No module named 'exceptions'
```

Remove it and install the correct one:

```bash
python -m pip uninstall -y docx
python -m pip install python-docx
```

## Cause 3: installed into a different Python

You have several interpreters (system Python, a venv, conda, the Windows Store build) and pip installed into a different one than the one running your code.

- **VS Code / PyCharm**: pick the interpreter where you installed the package (VS Code: "Python: Select Interpreter"), or install into the one shown there.
- **Jupyter**: install from inside the notebook so it targets the kernel:

```python
%pip install python-docx
```

then restart the kernel.

- **conda**: `conda install -c conda-forge python-docx` inside the active environment.

## Cause 4: a local file shadows the module

A file named `docx.py` (or a folder named `docx`) in your project directory is imported instead of the real package, or breaks it. Rename it and delete any `__pycache__` folder next to it.

```bash
ls docx.py docx/ 2>/dev/null
```

## Note: .doc files

python-docx reads and writes `.docx` (Word 2007+) only. It cannot open old binary `.doc` files; convert them first, for example with LibreOffice:

```bash
soffice --headless --convert-to docx old.doc
```
