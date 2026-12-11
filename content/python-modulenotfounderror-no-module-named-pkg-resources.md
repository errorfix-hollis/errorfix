---
error: "ModuleNotFoundError: No module named 'pkg_resources'"
error_full: |
  Traceback (most recent call last):
    File "/home/me/venv/bin/mytool", line 5, in <module>
      from pkg_resources import load_entry_point
  ModuleNotFoundError: No module named 'pkg_resources'
cat: python
description: "pkg_resources is part of setuptools, not the standard library. Fresh virtual environments on Python 3.12+ no longer include setuptools, and pkg_resources itself is deprecated, so old code and old packages that import it fail."
tldr: "Install setuptools into the same interpreter: `python -m pip install setuptools`. In your own code replace pkg_resources with the standard library: `importlib.metadata.version(\"pkg\")` for versions and `importlib.resources.files(\"pkg\")` for data files. Upgrade packages that still import it."
keywords: python modulenotfounderror no module named pkg_resources setuptools python 3.12 venv pip install setuptools importlib.metadata importlib.resources load_entry_point deprecated pkg_resources is deprecated as an api
related: [python-modulenotfounderror-no-module-named-setuptools, python-no-module-named-distutils, python-modulenotfounderror-no-module-named]
---
## What it means

`pkg_resources` is a module shipped inside the **setuptools** package. For years setuptools was preinstalled in every virtual environment, so `import pkg_resources` "just worked". That's no longer true:

- Since **Python 3.12**, `python -m venv` installs only pip, not setuptools.
- Tools like `uv` and modern build front-ends don't put setuptools in the runtime environment either.
- setuptools itself marks `pkg_resources` as deprecated and emits `UserWarning: pkg_resources is deprecated as an API` when it's imported.

Check which interpreter and whether setuptools is there:

```bash
python -c "import sys; print(sys.executable)"
python -m pip show setuptools
```

## Fix 1: install setuptools in the right environment

```bash
python -m pip install setuptools
```

Use `python -m pip` (not bare `pip`) so it installs into the interpreter that raised the error. In a venv, activate it first. With Docker, add it to the image build:

```dockerfile
RUN pip install --no-cache-dir setuptools
```

If the error comes from a dependency (the traceback shows a file in `site-packages`), add `setuptools` to your `requirements.txt` until that dependency is fixed, and then upgrade the dependency, since most maintained packages have already removed `pkg_resources`.

## Fix 2: replace pkg_resources in your own code

Everything commonly used from `pkg_resources` has a standard-library replacement (Python 3.8+ for metadata, 3.9+ for `files()`):

```python
# Before
import pkg_resources
version = pkg_resources.get_distribution("requests").version
data = pkg_resources.resource_string("mypkg", "data/config.json")

# After
from importlib.metadata import version
from importlib.resources import files

version = version("requests")
data = files("mypkg").joinpath("data/config.json").read_bytes()
```

Entry points:

```python
from importlib.metadata import entry_points
for ep in entry_points(group="console_scripts"):
    print(ep.name, ep.value)
```

Version parsing and comparison: use the `packaging` library:

```python
from packaging.version import Version
assert Version("2.10") > Version("2.9")
```

Namespace packages declared with `pkg_resources.declare_namespace(...)` can usually just be converted to implicit namespace packages (remove the `__init__.py` from the namespace directory).

## Fix 3: old console scripts (load_entry_point)

A traceback like the one above, with `from pkg_resources import load_entry_point` inside `venv/bin/mytool`, means the launcher script was generated long ago by `easy_install` / `setup.py develop`. Reinstall the tool with pip so a modern launcher is written:

```bash
python -m pip install --force-reinstall mytool
# or for your own project
python -m pip install -e .
```

## Fix 4: build-time errors

If the error happens during `pip install` of a package that builds from source (inside `setup.py`), the package's build needs setuptools in its isolated build environment. The package should declare it in `pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"
```

If it's not your package, upgrade to a version with wheels, or install with `--no-build-isolation` after installing setuptools yourself.

## Deprecation warning instead of an error

If you only see `UserWarning: pkg_resources is deprecated as an API`, things still work, but treat it as a to-do: the warning text itself recommends refraining from using the package or pinning setuptools. Migrate using Fix 2.
