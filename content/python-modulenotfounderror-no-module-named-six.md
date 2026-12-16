---
error: "ModuleNotFoundError: No module named 'six'"
error_full: |
  Traceback (most recent call last):
    File "/usr/lib/python3/dist-packages/somepkg/util.py", line 3, in <module>
      import six
  ModuleNotFoundError: No module named 'six'
cat: python
description: "The `six` Python 2/3 compatibility library is not installed in the interpreter that is running your code. Newer Python and pip setups no longer pull it in automatically, so old packages that import it break."
tldr: "Install it into the same interpreter: `python -m pip install six` (inside your venv). On Debian/Ubuntu system Python use `sudo apt install python3-six`. If the import is `six.moves` inside an old package, upgrade that package instead: `python -m pip install -U <package>`."
keywords: python modulenotfounderror no module named six six.moves pip install six python3-six venv python 3.12 compatibility library
related: [python-modulenotfounderror-no-module-named, python-externally-managed-environment, python-no-module-named-pip]
---
## What it means

`six` is a small library that let code run on both Python 2 and Python 3. Many older packages still `import six`, but don't always declare it as a dependency, because for years it was installed as a side effect of something else (old `pip`, `setuptools` vendoring, OS packages). On a fresh environment it isn't there, and the import fails.

The traceback tells you *who* imports it. Look at the file path in the last frame: is it your own code, or a third-party package?

## Cause 1: it's simply not installed in this environment

Install it with the interpreter that runs your script, so it lands in the right place:

```bash
python -m pip install six
# check
python -c "import six; print(six.__version__, six.__file__)"
```

If you use a virtual environment, activate it first (`source .venv/bin/activate`, or `.venv\Scripts\activate` on Windows). Running a bare `pip` that belongs to another Python is the most common reason a package "is installed" but still not found:

```bash
which python; python -m pip --version   # both must point into the same environment
```

## Cause 2: system Python refuses pip installs

On Debian 12+, Ubuntu 23.04+ and similar, `pip install` into the system interpreter fails with `externally-managed-environment`. Either use the distro package:

```bash
sudo apt install python3-six
```

or, better, create a virtual environment for your project:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install six
```

## Cause 3: an old package depends on it without declaring it

If the failing import is inside `site-packages/<something>/`, the clean fix is to upgrade that package. Most maintained projects removed `six` once they dropped Python 2:

```bash
python -m pip install -U <package>
python -m pip show <package>     # check the version actually in use
```

If the package is abandoned, install `six` yourself and add it to your `requirements.txt` so the next environment gets it too.

## Cause 4: `No module named 'six.moves'`

The `six.moves` submodule is built lazily by `six` itself. If you see this, either `six` is missing, very old, or a local file named `six.py` shadows the real library. Check:

```bash
python -c "import six; print(six.__file__)"
```

If that points to a file in your project, rename it. Then reinstall: `python -m pip install -U --force-reinstall six`.

## Cause 5: your own code still uses six

On Python 3 you don't need it. Common replacements:

```python
# six.moves.urllib.parse  ->  urllib.parse
from urllib.parse import urlencode
# six.string_types        ->  str
isinstance(x, str)
# six.iteritems(d)        ->  d.items()
for k, v in d.items():
    ...
```

Tools like `pyupgrade` can rewrite many of these automatically.
