---
error: "EOFError: EOF when reading a line"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 1, in <module>
      name = input("Name: ")
  EOFError: EOF when reading a line
cat: python
description: "`input()` reached the end of standard input before reading a line. The program is running somewhere with no interactive keyboard (online judge, Docker, CI, IDE output pane, piped input) or the input ran out."
tldr: "Run the script in a real terminal (`python main.py`), or supply input: `python main.py < input.txt` / `echo 42 | python main.py`. In Docker use `docker run -it`. When reading an unknown amount of input, catch it: `try: line = input() except EOFError: break`, or loop over `sys.stdin`."
keywords: python eoferror eof when reading a line input stdin online judge hackerrank codechef docker -it vscode sublime pipe sys.stdin
related: [python-valueerror-invalid-literal-for-int-with-base-10, python-nameerror-name-is-not-defined]
---
## What it means

`input()` reads one line from standard input (stdin). If stdin is closed or empty, there's no line to return, so Python raises `EOFError`. The code itself is often fine; the environment isn't giving it any input. (Pressing **Ctrl+D** on Linux/macOS, or **Ctrl+Z Enter** on Windows, at an `input()` prompt triggers the same error on purpose.)

## Cause 1: running without a terminal

Places where stdin is not connected to your keyboard:

- **Sublime Text build system** and some "Run" panes: no stdin at all.
- **VS Code "Run Code"** (Code Runner extension) in the Output panel. Enable `"code-runner.runInTerminal": true` in settings, or use the Python extension's "Run Python File in Terminal".
- **Docker** without `-i`:

```bash
docker run -it myimage python main.py     # -i keeps stdin open, -t gives a TTY
```

In Compose set `stdin_open: true` and `tty: true`, then `docker compose run app` (or attach) to type input.

- **cron, systemd services, CI pipelines**: there is no user to type. Pass values via arguments, environment variables or files instead of `input()`.

## Cause 2: online judges and piped input ran out

On HackerRank, Codeforces, LeetCode-style sites and in `python main.py < input.txt`, stdin is a file. If you call `input()` more times than there are lines (for example reading 5 numbers when the test has 4, or reading each number on its own line when they're all on one line), the last call hits EOF.

Read exactly what the format describes:

```python
n = int(input())
nums = list(map(int, input().split()))   # all numbers on one line
```

Many online IDEs also have a separate **"Custom input" / stdin** box; if it's empty, the first `input()` fails.

## Fix 3: read until the input ends

When the number of lines is unknown, stop cleanly at EOF:

```python
import sys

for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    print(line.upper())
```

or with `input()`:

```python
lines = []
while True:
    try:
        lines.append(input())
    except EOFError:
        break
```

Reading everything at once is often simplest for competitive programming:

```python
import sys
data = sys.stdin.read().split()
```

## Fix 4: provide a default when not interactive

For scripts that are sometimes run unattended:

```python
import sys

if sys.stdin.isatty():
    name = input("Name: ")
else:
    name = "default"
```

Better still, accept arguments with `argparse` and only prompt when an argument is missing.

## Python 2 note

In Python 2, `raw_input()` raises the same error. If you see `EOFError` from `input()` in Python 2, remember that Python 2's `input()` also *evaluates* the text; use `raw_input()` there, or just move to Python 3.
