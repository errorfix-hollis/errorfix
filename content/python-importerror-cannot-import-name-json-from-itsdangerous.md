---
error: "ImportError: cannot import name 'json' from 'itsdangerous'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 1, in <module>
      from flask import Flask
    File "/venv/lib/python3.10/site-packages/flask/__init__.py", line 21, in <module>
      from .app import Flask
    File "/venv/lib/python3.10/site-packages/flask/app.py", line 25, in <module>
      from . import json
    File "/venv/lib/python3.10/site-packages/flask/json/__init__.py", line 6, in <module>
      from itsdangerous import json as _json
  ImportError: cannot import name 'json' from 'itsdangerous' (/venv/lib/python3.10/site-packages/itsdangerous/__init__.py)
cat: python
description: "An old Flask 1.x is installed together with itsdangerous 2.1 or newer, which removed the itsdangerous.json module that Flask 1.x imports. Upgrade Flask or pin itsdangerous below 2.1."
tldr: "Best: upgrade Flask and its companions together: `pip install -U flask` (Flask 2+ doesn't use itsdangerous.json). If you must stay on Flask 1.x, move to Flask 1.1.4 (which caps its own dependencies) and pin MarkupSafe: `pip install \"Flask==1.1.4\" \"MarkupSafe==2.0.1\"`, or pin `itsdangerous==2.0.1` for older 1.x releases."
keywords: importerror cannot import name json from itsdangerous flask 1.1 itsdangerous 2.1 pin itsdangerous==2.0.1 upgrade flask jinja2 markupsafe werkzeug requirements.txt
related: [python-importerror-cannot-import-name-escape-from-jinja2, python-importerror-cannot-import-name-soft-unicode-from-markupsafe, python-importerror-cannot-import-name-url-quote-from-werkzeug-urls]
---
## What it means

`itsdangerous` (the signing library Flask uses for sessions) had a small `itsdangerous.json` wrapper module. It was deprecated in 2.0 and **removed in 2.1.0**. Flask 1.x does `from itsdangerous import json as _json`, so as soon as pip installs a current itsdangerous next to an old Flask, importing Flask fails.

This happens when `requirements.txt` pins `Flask==1.1.x` but leaves its dependencies unpinned. Check what you have:

```bash
pip show flask itsdangerous | grep -E "Name|Version"
```

It's the same problem family as the Flask 1.x errors from Jinja2 3.1 (`cannot import name 'escape' from 'jinja2'`), MarkupSafe 2.1 (`soft_unicode`) and Werkzeug 2.1+/3.0.

## Fix 1: upgrade Flask (recommended)

Flask 2.0 and later don't import `itsdangerous.json`. Upgrade Flask and let pip pick matching dependency versions:

```bash
pip install -U flask
```

Then update `requirements.txt`:

```bash
pip freeze > requirements.txt
```

Upgrading Flask 1.x → 2.x/3.x is usually painless for small apps. Things to check: extensions (Flask-SQLAlchemy, Flask-Login, Flask-WTF...) also need versions that support the new Flask, so upgrade them too: `pip install -U flask flask-sqlalchemy flask-login`. Flask 2.3+ requires Python 3.8+.

## Fix 2: keep Flask 1.x but pin compatible versions

If you can't move to Flask 2 right now (legacy deployment, frozen platform), the least painful option is **Flask 1.1.4**, the last 1.x release. Unlike 1.1.2 and earlier, it caps its own dependencies (itsdangerous, Jinja2, Werkzeug, click) below their 2.0/3.0 releases. Its Jinja2 2.x still breaks with MarkupSafe 2.1, so pin that too:

```text
# requirements.txt
Flask==1.1.4
MarkupSafe==2.0.1
```

```bash
pip install -r requirements.txt
```

If you need to stay on an even older 1.x release, pin `itsdangerous==2.0.1` (the last version that still has `itsdangerous.json`) and check the other libraries one by one as they error.

This keeps an old, unsupported Flask, so treat it as a stopgap.

## Fix 3: your own code imports itsdangerous.json

If the traceback points at your code (or a small library) rather than Flask:

```python
# old
from itsdangerous import json
# new
import json
```

The module was just a thin wrapper around the standard library `json`.

## Make sure the right environment is fixed

If you upgraded but still see the error, the app probably runs from a different interpreter or virtualenv (system Python, a Docker image built from an old requirements file, or a cached CI layer). Check with:

```bash
python -c "import flask, itsdangerous, sys; print(sys.executable, flask.__version__, itsdangerous.__version__)"
```

Run that with the same Python your app uses, then rebuild Docker images with `--no-cache` if needed.
