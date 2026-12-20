---
error: "ModuleNotFoundError: No module named 'imp'"
error_full: |
  Traceback (most recent call last):
    File "setup.py", line 3, in <module>
      import imp
  ModuleNotFoundError: No module named 'imp'
cat: python
description: "The `imp` module was deprecated for years and removed in Python 3.12. Code (yours or an old dependency) that still does `import imp` fails on 3.12 and newer."
tldr: "Upgrade the package that imports `imp` (`pip install -U <package>`); it has almost always been fixed upstream. In your own code replace `imp` with `importlib` (`imp.reload` -> `importlib.reload`, `imp.load_source` -> `importlib.util.spec_from_file_location`). If you can't change the code, run it on Python 3.11."
keywords: python modulenotfounderror no module named imp python 3.12 removed importlib reload load_source deprecated imp module
related: [python-no-module-named-distutils, python-modulenotfounderror-no-module-named-pkg-resources, python-modulenotfounderror-no-module-named]
---
## What it means

`imp` was the old API for finding and loading modules. It was deprecated in Python 3.4 in favour of `importlib` and removed completely in **Python 3.12** (along with `distutils`). There is no `pip install imp` that brings it back; installing a package with that name won't give you the standard-library module.

Check your version:

```bash
python --version
```

Then look at the traceback to see *who* imports `imp`: your own file, or a file under `site-packages`.

## Cause 1: an old dependency

If the `import imp` line is inside `site-packages/<package>/`, the package is too old for Python 3.12. Upgrade it:

```bash
pip install -U <package>
pip show <package>      # confirm the new version
```

If the project pins an old version in `requirements.txt`, raise the pin. If the package is abandoned and never fixed, look for a maintained fork or replacement.

## Cause 2: your own code uses `imp`

Replace the calls with their `importlib` equivalents.

`imp.reload`:

```python
# before
import imp
imp.reload(mymodule)

# after
import importlib
importlib.reload(mymodule)
```

`imp.load_source` (load a module from a file path):

```python
import importlib.util
import sys

def load_source(name, path):
    spec = importlib.util.spec_from_file_location(name, path)
    module = importlib.util.module_from_spec(spec)
    sys.modules[name] = module
    spec.loader.exec_module(module)
    return module

config = load_source("config", "/etc/myapp/config.py")
```

`imp.find_module` (just check whether a module exists):

```python
import importlib.util
if importlib.util.find_spec("numpy") is not None:
    ...
```

## Cause 3: you need to run old code unchanged

Create a virtual environment with Python 3.11, which still ships `imp` (with a deprecation warning):

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

With pyenv: `pyenv install 3.11` then `pyenv local 3.11`. With Docker, use a `python:3.11` base image instead of `python:3` / `latest`.

## Related removals in 3.12

If you fix `imp` and then hit `No module named 'distutils'`, that's the same Python 3.12 cleanup: install `setuptools` (which provides a compatible `distutils`) or upgrade the package. See [No module named 'distutils'](/python/python-no-module-named-distutils/).
