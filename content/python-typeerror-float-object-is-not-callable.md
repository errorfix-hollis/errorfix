---
error: "TypeError: 'float' object is not callable"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 4, in <module>
      area = 3.14(r ** 2)
  TypeError: 'float' object is not callable
cat: python
description: "You put parentheses after something that holds a float, so Python tried to call a number like a function. It's either a missing `*` for multiplication or a variable that shadows a function name like `round` or `sum`. Here's how to spot and fix both."
tldr: "Look at the line in the traceback for `number(` or `variable(`. Add the missing operator: `3.14 * (r ** 2)`, not `3.14(r ** 2)`. If you named a variable `round`, `sum`, `max`, `min`, `abs` or `float` (or the same name as a function you defined), rename it, e.g. `total = sum(prices)` instead of `sum = ...`. In Jupyter, restart the kernel after renaming."
keywords: python typeerror float object is not callable missing multiplication operator shadowing builtin round sum max variable name parentheses jupyter
related: [python-typeerror-int-object-is-not-callable, python-typeerror-str-object-is-not-callable, python-typeerror-list-object-is-not-callable]
---
## What it means

In Python, `x(...)` means "call x". The error says the thing before the parentheses is a `float` value, not a function. Python never multiplies implicitly the way maths notation does, and a name can only hold one thing at a time.

## Cause 1: missing `*` (implicit multiplication)

```python
r = 2.5
area = 3.14(r ** 2)        # TypeError
area = 3.14 * (r ** 2)     # correct

total = price(1 + tax)     # TypeError if price is a float
total = price * (1 + tax)
```

Scan the line for a number or variable directly followed by `(`. The same happens with a closing bracket followed by an opening one: `(a + b)(c + d)` must be `(a + b) * (c + d)`.

## Cause 2: a variable shadows a built-in function

```python
prices = [1.5, 2.25, 3.0]
sum = 0.0
for p in prices:
    sum += p

print(sum(prices))   # TypeError: 'float' object is not callable
```

After `sum = 0.0`, the name `sum` refers to a float for the rest of the scope. Common victims: `sum`, `round`, `max`, `min`, `abs`, `pow`, `float`, `input`. Rename the variable:

```python
total = 0.0
for p in prices:
    total += p
print(sum(prices))
```

If it happened in an interactive session or Jupyter, the bad binding sticks around even after you fix the code. Run `del sum` or restart the kernel.

## Cause 3: a variable with the same name as your function

```python
def discount(price):
    return price * 0.9

discount = discount(100.0)   # now 'discount' is 90.0
discount(50.0)               # TypeError
```

Use different names, e.g. `discounted = discount(100.0)`.

## Cause 4: attribute or property vs method

If a class has an attribute with the same name as a method, the instance attribute wins:

```python
class Circle:
    def __init__(self, r):
        self.r = r
        self.area = 3.14 * r * r   # attribute named 'area'

    def area(self):                 # hidden by the attribute above
        return 3.14 * self.r ** 2

Circle(2).area()   # TypeError: 'float' object is not callable
```

Rename one of them. Likewise, a `@property` returns a value, so call it without parentheses: `c.area`, not `c.area()`.

Some library objects also expose a value as an attribute where you'd expect a method. With NumPy scalars and pandas results, check the docs before adding `()`.

## Finding it quickly

The traceback points to the exact line. On that line, for each `name(`, check what `name` is:

```python
print(type(sum), sum)
```

If it prints `<class 'float'>`, something earlier assigned a float to that name. Search the file for `sum =` (or whatever the name is).
