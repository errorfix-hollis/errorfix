---
error: "ModuleNotFoundError: No module named 'asyncore'"
error_full: |
  Traceback (most recent call last):
    File "server.py", line 1, in <module>
      import asyncore
  ModuleNotFoundError: No module named 'asyncore'
cat: python
description: "Python 3.12 removed the asyncore, asynchat and smtpd modules from the standard library. Upgrade the package that imports them, install a backport, or switch to asyncio / aiosmtpd."
tldr: "Run `python --version`: on 3.12+ `asyncore`, `asynchat` and `smtpd` no longer exist. Upgrade the library that imports them (`pip install -U <package>`), use `asyncio` (and `aiosmtpd` instead of `smtpd`), or as a stopgap `pip install pyasyncore` / run on Python 3.11."
keywords: python modulenotfounderror no module named asyncore asynchat smtpd python 3.12 removed pep 594 aiosmtpd pyasyncore asyncio
related: [python-modulenotfounderror-no-module-named-imp, python-no-module-named-distutils, python-modulenotfounderror-no-module-named]
---
## What it means

`asyncore`, `asynchat` and `smtpd` were deprecated since Python 3.6 and removed in **Python 3.12** (PEP 594, along with `imp` and `distutils` which were removed in the same release). Code that still imports them works on 3.11 and fails on 3.12+.

Check which interpreter runs your code:

```bash
python --version
python -c "import sys; print(sys.executable)"
```

The traceback tells you who imports the module: your own file, or a file inside `site-packages` (a third-party library).

## Fix 1: a library imports it, upgrade the library

Most maintained packages have dropped `asyncore`. Find the package from the traceback path and upgrade:

```bash
pip install -U <package>
pip show <package>      # check the version you got
```

If the library is unmaintained, look for a fork or replacement, or use Fix 3.

## Fix 2: your code uses it, port to asyncio

`asyncore` dispatchers map to `asyncio` protocols or streams. A minimal TCP echo server:

```python
import asyncio

async def handle(reader, writer):
    data = await reader.read(1024)
    writer.write(data)
    await writer.drain()
    writer.close()
    await writer.wait_closed()

async def main():
    server = await asyncio.start_server(handle, "127.0.0.1", 8025)
    async with server:
        await server.serve_forever()

asyncio.run(main())
```

## Fix 3: smtpd, use aiosmtpd

The usual reason people hit `No module named 'smtpd'` is a local debugging mail server (`python -m smtpd -n -c DebuggingServer`). The replacement is `aiosmtpd`:

```bash
pip install aiosmtpd
python -m aiosmtpd -n -l localhost:8025
```

This prints received messages to the terminal. In code:

```python
from aiosmtpd.controller import Controller

class Handler:
    async def handle_DATA(self, server, session, envelope):
        print(envelope.content.decode("utf8", errors="replace"))
        return "250 OK"

controller = Controller(Handler(), hostname="127.0.0.1", port=8025)
controller.start()
```

## Fix 4: stopgap, install the backport or use 3.11

The removed module code is published on PyPI as `pyasyncore` (and `pyasynchat`), which provide importable `asyncore` / `asynchat`:

```bash
pip install pyasyncore
```

This gets old code running but is not maintained like the standard library was. Alternatively pin the project to Python 3.11 with a virtual environment:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Treat both as temporary and plan the move to `asyncio`.
