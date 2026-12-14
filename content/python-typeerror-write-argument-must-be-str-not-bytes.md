---
error: "TypeError: write() argument must be str, not bytes"
error_full: |
  Traceback (most recent call last):
    File "download.py", line 7, in <module>
      f.write(resp.content)
  TypeError: write() argument must be str, not bytes
cat: python
description: "You wrote bytes to a file (or stream) opened in text mode. Open the file in binary mode ('wb') or decode the bytes to str first."
tldr: "For binary data (images, zips, `resp.content`) open with `open(path, \"wb\")`. For text, decode first: `f.write(data.decode(\"utf-8\"))` or use `resp.text`. For stdout use `sys.stdout.buffer.write(data)`."
keywords: python write argument must be str not bytes open wb binary mode text mode decode requests content sys.stdout.buffer subprocess
related: [python-typeerror-a-bytes-like-object-is-required-not-str, python-unicodedecodeerror-utf-8, python-typeerror-cant-concat-str-to-bytes]
---
## What it means

In Python 3, files opened with `"w"`, `"a"` or `"r+"` are **text** files: `write()` accepts only `str` and encodes it for you. The value you passed is a `bytes` object (it prints as `b'...'`). Python won't guess an encoding, so it raises this error.

The reverse problem, writing `str` to a binary file, gives [TypeError: a bytes-like object is required, not 'str'](/python/python-typeerror-a-bytes-like-object-is-required-not-str/).

## Cause 1: saving downloaded/binary data in text mode

```python
import requests
resp = requests.get("https://example.com/logo.png")
with open("logo.png", "w") as f:     # text mode
    f.write(resp.content)            # bytes -> TypeError
```

Fix: open in binary mode.

```python
with open("logo.png", "wb") as f:
    f.write(resp.content)
```

Or with pathlib: `Path("logo.png").write_bytes(resp.content)`.

For large downloads, stream it:

```python
with requests.get(url, stream=True) as r, open("big.zip", "wb") as f:
    for chunk in r.iter_content(chunk_size=65536):
        f.write(chunk)
```

## Cause 2: the data is really text, but arrived as bytes

`subprocess` output, sockets, `base64.b64encode()`, `urllib` responses and `.encode()` all return bytes. If you want a text file, decode:

```python
import subprocess
out = subprocess.check_output(["git", "log", "-1"])
with open("log.txt", "w", encoding="utf-8") as f:
    f.write(out.decode("utf-8"))
```

Better, ask for text directly:

```python
out = subprocess.run(["git", "log", "-1"], capture_output=True, text=True).stdout
```

With requests, use `resp.text` instead of `resp.content` for text responses.

`base64.b64encode(data)` returns bytes; use `base64.b64encode(data).decode("ascii")` to get a string.

## Cause 3: writing bytes to stdout or stderr

`sys.stdout` is a text stream. For raw bytes use its underlying buffer:

```python
import sys
sys.stdout.buffer.write(data)
sys.stdout.flush()
```

## Cause 4: Python 2 code

In Python 2, `str` was bytes, so `open(path, "w").write(some_bytes)` worked. When porting, decide for each file whether it holds text (use `"w"` plus `encoding=`) or binary data (use `"wb"`). The `csv` module in Python 3 needs text mode: `open("out.csv", "w", newline="", encoding="utf-8")`.

## Quick check

```python
print(type(data))   # <class 'bytes'> or <class 'str'>
print(f.mode)       # 'w' (text) vs 'wb' (binary)
```

Match the two: `bytes` with `"wb"`, `str` with `"w"`.
