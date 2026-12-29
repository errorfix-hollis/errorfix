---
error: "SyntaxError: 'return' outside function"
error_full: |2
    File "app.py", line 5
      return total
      ^^^^^^^^^^^^
  SyntaxError: 'return' outside function
cat: python
description: "Python found a return statement that isn't inside a def. Usually the line isn't indented enough; indent it to match the function body, or use print, break or sys.exit() in top-level code."
tldr: "Indent the `return` so it lines up with the rest of the function body. If the code isn't in a function at all, use `sys.exit()` to stop a script, `break` to leave a loop, or `print(value)` to show a result."
keywords: python syntaxerror return outside function indentation def yield outside function await outside function break outside loop stop script sys.exit
related: [python-indentationerror-unindent-does-not-match-any-outer-indentation-level, python-syntaxerror-invalid-syntax, python-indentationerror-expected-an-indented-block]
---
## What it means

`return` hands a value back to the code that called a function, so it's only allowed inside a `def`. Python decides what belongs to the function by indentation alone. This is a syntax error, so nothing in the file runs, not even the lines above it.

## Cause 1: the return isn't indented enough

```python
# Wrong: return is at the left margin, so the function has already ended
def total(items):
    result = 0
    for i in items:
        result += i
return result

# Right
def total(items):
    result = 0
    for i in items:
        result += i
    return result
```

Be careful how far you indent it. Lined up with `for`, it runs after the loop. Lined up with `result += i`, it returns after the first item. That isn't an error, just a wrong result.

## Cause 2: an unindented line ended the function early

The reported line may look correct at first. Look above it for a line at the left margin:

```python
def area(w, h):
    size = w * h
print(size)          # this line ends the function
    return size
```

Python reports `IndentationError: unexpected indent` for this version. If you then remove the indent from `return` to silence it, you get `'return' outside function`. The real fix is to indent the `print` line.

## Cause 3: stopping a script with return

At the top level of a script, use `sys.exit()`:

```python
import sys

if len(sys.argv) < 2:
    print("Usage: app.py FILE")
    sys.exit(1)
```

Or put the code in a function, where `return` is allowed:

```python
def main():
    if len(sys.argv) < 2:
        print("Usage: app.py FILE")
        return 1
    print("Processing", sys.argv[1])
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

This is also useful when you paste a function body into a script or a notebook cell: either keep the `def` line, or replace `return x` with `print(x)`.

## Cause 4: leaving a loop with return

Outside a function, use `break`:

```python
found = None
for user in users:
    if user == "ann":
        found = user
        break
print(found)
```

## Cause 5: return directly in a class body

```python
# Wrong
class Product:
    price = 10
    return price * 1.2

# Right
class Product:
    def __init__(self, price):
        self.price = price

    def with_tax(self):
        return self.price * 1.2
```

## Related messages

The same rule gives similar errors for other keywords:

- `'yield' outside function`: put it inside a `def`.
- `'await' outside function`: put it inside an `async def` and start that with `asyncio.run(main())`.
- `'break' outside loop`: the line isn't inside a `for` or `while`, often for the same indentation reasons.

## Check without running the script

```bash
python3 -m py_compile app.py
```

It prints nothing if the syntax is fine. To find a mix of tabs and spaces, which can make lines look aligned when they aren't, use the [line ending and whitespace inspector](/tools/line-ending-whitespace-inspector/).
