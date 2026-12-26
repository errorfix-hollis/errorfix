---
error: "ModuleNotFoundError: No module named 'win32api'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 1, in <module>
      import win32api
  ModuleNotFoundError: No module named 'win32api'
cat: python
description: "win32api, win32con and win32com come from the pywin32 package, which isn't installed in the Python you're running (or you're not on Windows). Install pywin32 into the right environment."
tldr: "On Windows run `py -m pip install pywin32` (the package is `pywin32`; there is no `win32api` package to install). If it's installed but still fails, reinstall it with `py -m pip install --force-reinstall pywin32`. On Linux/macOS pywin32 doesn't exist: guard the import with `if sys.platform == 'win32':` or use a cross-platform library."
keywords: modulenotfounderror no module named win32api pywin32 pip install pywin32 win32con win32com win32gui pythoncom pywintypes dll load failed while importing win32api windows python linux
related: [python-modulenotfounderror-no-module-named, python-importerror-dll-load-failed, python-pip-command-not-found]
---
## What it means

`win32api` is one of the Windows extension modules shipped by the **pywin32** package, together with `win32con`, `win32gui`, `win32com`, `pythoncom` and `pywintypes`. Python can't find it, so either pywin32 isn't installed in this interpreter, the install is broken, or the code is running on a system that isn't Windows.

## Cause 1: pywin32 isn't installed

```bash
py -m pip install pywin32
```

`pip install win32api` does not work: there is no package with that name. Install `pywin32` and then import the modules as usual:

```python
import win32api
import win32con

win32api.MessageBox(0, "Hello", "Title", win32con.MB_OK)
```

Check which interpreter is running your code and that pywin32 is installed there:

```bash
py -c "import sys; print(sys.executable)"
py -m pip show pywin32
```

In VS Code or PyCharm make sure the selected interpreter (or venv) is the one you installed into. In Jupyter run `%pip install pywin32` in a cell and restart the kernel. With conda: `conda install pywin32`.

## Cause 2: broken or partial install

If pywin32 is installed but the import still fails, or you get `ImportError: DLL load failed while importing win32api`, the package's DLLs (`pywintypesXY.dll`, `pythoncomXY.dll`) aren't being found. Reinstall cleanly:

```bash
py -m pip uninstall -y pywin32
py -m pip install pywin32
```

Also make sure the Python version and bitness match the wheel pip picked (a 32-bit Python needs a 32-bit wheel; pip normally handles this). Running a freshly created venv often isolates the problem.

## Cause 3: running on Linux, macOS, WSL or in Docker

pywin32 is Windows-only. `pip install pywin32` fails on Linux and macOS, and a Linux container or WSL can't use it either. If the script must also run elsewhere, guard the import:

```python
import sys

if sys.platform == "win32":
    import win32api
else:
    win32api = None
```

In `requirements.txt` use an environment marker so non-Windows installs skip it:

```
pywin32; sys_platform == "win32"
```

For common tasks there are cross-platform alternatives: `psutil` for processes, `pyperclip` for the clipboard, `plyer` for notifications.

## Cause 4: PyInstaller build is missing the module

If the script works but the built `.exe` fails, PyInstaller missed a hidden import. Rebuild with it named explicitly:

```bash
pyinstaller --hidden-import win32api --hidden-import pywintypes app.py
```

Build from the same environment where pywin32 is installed.
