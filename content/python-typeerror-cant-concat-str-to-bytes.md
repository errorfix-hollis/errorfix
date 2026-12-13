---
error: "TypeError: can't concat str to bytes"
error_full: |
  Traceback (most recent call last):
    File "client.py", line 8, in <module>
      sock.send(b"HELLO " + name)
  TypeError: can't concat str to bytes
cat: python
description: "You used + between a bytes object and a str. Python 3 keeps text (str) and binary data (bytes) separate and never converts between them implicitly."
tldr: "Convert one side so both match: `data + text.encode(\"utf-8\")` to get bytes, or `data.decode(\"utf-8\") + text` to get str. Better: keep everything as str inside your program and encode/decode only at the edges (sockets, files opened in binary mode, subprocess output)."
keywords: python typeerror can't concat str to bytes can only concatenate str not bytes to str encode decode utf-8 socket subprocess binary mode b prefix python 3
related: [python-typeerror-a-bytes-like-object-is-required-not-str, python-typeerror-can-only-concatenate-str-not-int-to-str, python-unicodedecodeerror-utf-8]
---
## What it means

The left side of `+` is `bytes` (e.g. `b"..."`, data from a socket, a file opened with `"rb"`, or `subprocess` output) and the right side is `str`. Python 3 won't guess an encoding to join them. The mirrored error is:

```
TypeError: can only concatenate str (not "bytes") to str
```

which means the left side is `str` and the right side is `bytes`. The fix is the same: make both sides the same type.

```python
type(a), type(b)   # find out which is which
```

## Fix 1: encode the str to bytes

When you're building binary data (network protocols, binary files, hashing):

```python
name = "alice"
sock.send(b"HELLO " + name.encode("utf-8"))
```

Or build it as text and encode once:

```python
sock.send(f"HELLO {name}\r\n".encode("utf-8"))
```

## Fix 2: decode the bytes to str

When you want text (logging, printing, string processing):

```python
data = sock.recv(1024)
message = data.decode("utf-8") + " (received)"
```

If the data might not be valid UTF-8, choose a policy instead of crashing: `data.decode("utf-8", errors="replace")`.

## Cause: subprocess output

`subprocess.check_output` and `run(..., capture_output=True)` return bytes by default:

```python
out = subprocess.check_output(["git", "rev-parse", "HEAD"])
print("commit: " + out)          # TypeError
```

Ask for text directly:

```python
out = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True)
print("commit: " + out.strip())
```

## Cause: file opened in binary mode

```python
with open("log.txt", "rb") as f:
    content = f.read()           # bytes
content + "\n"                   # TypeError
```

Open it in text mode with an explicit encoding, unless you really need bytes:

```python
with open("log.txt", encoding="utf-8") as f:
    content = f.read()           # str
```

Writing has the same rule: a file opened with `"wb"` needs bytes, `"w"` needs str.

## Cause: libraries that return bytes

Common sources: `base64.b64encode()` (returns bytes), `hashlib...digest()` (bytes; use `.hexdigest()` for a str), `requests` `response.content` (bytes; `response.text` is str), Redis clients without `decode_responses=True`.

```python
token = base64.b64encode(raw).decode("ascii")
header = "Basic " + token
```

## Cause: code ported from Python 2

In Python 2, `"abc"` was bytes and mixing worked for ASCII. In Python 3, string literals are text. Decide per variable whether it's text or binary, add `b` prefixes to literals that are genuinely binary, and encode/decode at I/O boundaries.
