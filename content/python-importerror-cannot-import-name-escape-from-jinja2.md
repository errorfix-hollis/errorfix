---
error: "ImportError: cannot import name 'escape' from 'jinja2'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 1, in <module>
      from flask import Flask
    File ".../site-packages/flask/__init__.py", line 14, in <module>
      from jinja2 import escape
  ImportError: cannot import name 'escape' from 'jinja2' (.../site-packages/jinja2/__init__.py)
cat: python
description: "Jinja2 3.1 removed `jinja2.escape` and `jinja2.Markup` (they moved to MarkupSafe). Old code, most often Flask 1.x, still imports them from jinja2, so it breaks as soon as pip installs a current Jinja2."
tldr: "Upgrade Flask: `pip install -U Flask` (Flask 2.x and later import from markupsafe). In your own code use `from markupsafe import escape, Markup`. If you must stay on Flask 1.x, pin `pip install \"Jinja2<3.1\"` (and usually `\"itsdangerous<2.1\" \"werkzeug<2.1\"` with it)."
keywords: python importerror cannot import name escape from jinja2 markup flask 1.x jinja2 3.1 markupsafe pip upgrade flask pin jinja2<3.1
related: [python-importerror-cannot-import-name-soft-unicode-from-markupsafe, python-importerror-cannot-import-name-url-quote-from-werkzeug-urls, python-importerror-cannot-import-name]
---
## What it means

`escape` and `Markup` were always MarkupSafe objects that Jinja2 re-exported. Jinja2 3.0 deprecated those re-exports and **Jinja2 3.1 removed them**. Any package that still does `from jinja2 import escape` or `from jinja2 import Markup` now fails at import time.

Look at the file in the traceback to see who is importing it:

```bash
pip show flask jinja2 markupsafe
```

If the importing file is inside `site-packages/flask/`, you have Flask 1.x (or older) with Jinja2 3.1+.

## Fix 1: upgrade Flask (recommended)

Flask 2.0 and later no longer import these names from jinja2:

```bash
pip install -U Flask
```

Then update `requirements.txt` so an old pin doesn't come back:

```text
Flask>=2.2
```

Flask 2 has some breaking changes of its own (e.g. `send_file` argument names), so run your tests after upgrading.

## Fix 2: fix your own imports

If the traceback points at your code (or a template helper you wrote), import from MarkupSafe, which is always installed with Jinja2:

```python
# before
from jinja2 import Markup, escape

# after
from markupsafe import Markup, escape
```

Flask also re-exports `escape` and `Markup` in some versions, but importing from `markupsafe` works everywhere.

## Fix 3: pin Jinja2 if you can't upgrade yet

For a legacy Flask 1.x app, pin the dependencies to versions from the same era:

```bash
pip install "Jinja2<3.1" "itsdangerous<2.1" "werkzeug<2.1" "markupsafe<2.1"
```

Each pin avoids a similar removal: itsdangerous 2.1 dropped `itsdangerous.json` (Flask 1.x imports it), Werkzeug 2.1 removed many deprecated APIs that older code relies on, and MarkupSafe 2.1 removed `soft_unicode`, which Jinja2 2.x imports. Treat this as a stopgap and plan the Flask upgrade.

## Other names removed in Jinja2 3.1

The same upgrade broke a few more imports, usually in custom filters and extensions:

| Old import | Replacement |
| --- | --- |
| `jinja2.Markup`, `jinja2.escape` | `markupsafe.Markup`, `markupsafe.escape` |
| `jinja2.contextfunction` | `jinja2.pass_context` |
| `jinja2.evalcontextfunction` | `jinja2.pass_eval_context` |
| `jinja2.environmentfunction` | `jinja2.pass_environment` |
| `jinja2.contextfilter` | `jinja2.pass_context` |

## In Docker or CI

The error often appears in an image rebuild even though "nothing changed": the requirements file pins `Flask==1.1.2` but not Jinja2, so a fresh install pulls the newest Jinja2. Pin all transitive dependencies with a lock file (`pip freeze > requirements.txt`, `pip-tools`, Poetry or uv) so builds are reproducible.
