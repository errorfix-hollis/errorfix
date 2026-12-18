---
error: "PermissionError: [WinError 32] The process cannot access the file because it is being used by another process"
error_full: |
  Traceback (most recent call last):
    File "C:\app\cleanup.py", line 9, in <module>
      os.remove("report.xlsx")
  PermissionError: [WinError 32] The process cannot access the file because it is being used by another process: 'report.xlsx'
cat: python
description: "On Windows, a file that is open cannot be deleted, renamed or moved. Something still holds a handle to it: often your own Python code, otherwise another app such as Excel, an editor, antivirus, or OneDrive."
tldr: "Close the file before `os.remove`/`os.rename`/`shutil.move`: use `with open(...)` and do the delete after the block. Close library objects too (`Image.open` in a `with`, `ExcelWriter` in a `with`, `logging` handlers via `handler.close()`). If another program holds it, close it or find it with Resource Monitor (CPU > Associated Handles) or Sysinternals `handle.exe`, and retry for transient locks."
keywords: python permissionerror winerror 32 the process cannot access the file because it is being used by another process os.remove os.rename shutil.move windows file lock excel pandas pil logging filehandler
related: [python-permissionerror-errno-13-permission-denied, python-filenotfounderror-no-such-file-or-directory]
---
## What it means

Windows locks open files by default: while any process holds a handle without delete sharing, `os.remove()`, `os.rename()`, `os.replace()`, `shutil.move()` and `shutil.rmtree()` fail with WinError 32. On Linux and macOS the same code usually works, which is why this often shows up only on Windows.

Your first suspect is your own process.

## Cause 1: your code still has the file open

```python
# Wrong: file is still open when we delete it
f = open("data.csv")
rows = f.read()
os.remove("data.csv")      # WinError 32
```

Fix: close it first; a `with` block does it for you.

```python
with open("data.csv") as f:
    rows = f.read()
os.remove("data.csv")      # file is closed here
```

Watch the indentation: calling `os.remove` *inside* the `with` block still fails.

## Cause 2: a library keeps the file open

Several libraries open files lazily or keep them open:

```python
# Pillow keeps the file open until the image is closed
from PIL import Image
with Image.open("in.png") as img:
    img.load()
    size = img.size
os.remove("in.png")

# pandas ExcelWriter: close it (the with block does)
import pandas as pd
with pd.ExcelWriter("out.xlsx") as writer:
    df.to_excel(writer)

# logging FileHandler holds the log file open
handler.close()
logger.removeHandler(handler)
os.rename("app.log", "app.old.log")
```

Same idea for `zipfile.ZipFile`, `sqlite3` connections (`conn.close()`), and `subprocess.Popen` handles you passed a file to.

## Cause 3: another program has it open

Excel, Word and some editors lock files they have open. Close the file there. If you don't know who holds it:

- **Resource Monitor**: run `resmon`, CPU tab, type the file name in *Associated Handles*.
- **Sysinternals Handle**: `handle.exe report.xlsx` lists the process and PID.

A second copy of your own script (or a Jupyter kernel still running) counts too.

## Cause 4: short-lived locks (antivirus, indexer, OneDrive)

Right after you write a file, Windows Defender, the search indexer, or a sync client (OneDrive, Dropbox) may open it briefly. A small retry loop fixes it:

```python
import os, time

def remove_with_retry(path, attempts=5, delay=0.5):
    for i in range(attempts):
        try:
            os.remove(path)
            return
        except PermissionError:
            if i == attempts - 1:
                raise
            time.sleep(delay)
```

Working outside a synced folder (e.g. not under OneDrive's Documents) also avoids it.

## Cause 5: deleting a directory that a process is using

`shutil.rmtree()` fails if any file inside is open, or if a process (including a terminal) has that directory as its current working directory. `os.chdir()` elsewhere first, and stop processes running from it (e.g. a venv's `python.exe` you're trying to delete).

## Not the same error

`[Errno 13] Permission denied` is about access rights or opening a directory as a file; see [PermissionError: [Errno 13]](/python/python-permissionerror-errno-13-permission-denied/).
