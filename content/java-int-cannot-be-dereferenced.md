---
error: "error: int cannot be dereferenced"
error_full: |
  Main.java:5: error: int cannot be dereferenced
          if (count.equals(10)) {
                   ^
cat: java
description: "You called a method or accessed a field with `.` on a primitive (int, double, char, boolean...). Primitives aren't objects and have no methods. Here's the correct replacement for each common case like `.equals`, `.length` and `.toString`."
tldr: "Primitives have no methods. Compare with `==` instead of `.equals()` (`count == 10`), convert with `String.valueOf(n)` or `Integer.toString(n)` instead of `n.toString()`, get digit count with `String.valueOf(n).length()`, and compare with `Integer.compare(a, b)` instead of `a.compareTo(b)`. Or declare the variable as `Integer` if you really need an object."
keywords: java int cannot be dereferenced double char boolean long primitive equals tostring length compareto integer wrapper autoboxing comparator
related: [java-error-cannot-find-symbol, java-error-incompatible-types-string-cannot-be-converted-to-int, java-nullpointerexception]
---
## What it means

"Dereferencing" means following a reference to an object, which is what the `.` operator does: `obj.method()`, `obj.field`. Primitive types (`int`, `long`, `double`, `float`, `char`, `boolean`, `byte`, `short`) hold a raw value, not a reference, so there's nothing to call a method on. The compiler stops at the `.` with this error; the message names the primitive type (`double cannot be dereferenced`, `char cannot be dereferenced`, etc.).

## Case 1: `.equals()` on a primitive

```java
int count = 10;
if (count.equals(10)) { }   // error

if (count == 10) { }        // correct for primitives
```

`==` is right for primitives. (For objects, including `String` and `Integer`, use `.equals()`.)

## Case 2: `.toString()` or string conversion

```java
int n = 42;
String s = n.toString();        // error

String s = String.valueOf(n);   // ok
String s = Integer.toString(n); // ok
String s = "" + n;              // ok, less explicit
```

For `double` use `Double.toString(d)` or `String.valueOf(d)`; for `char`, `String.valueOf(c)` or `Character.toString(c)`.

## Case 3: `.length()` / `.length` on a number

```java
int number = 12345;
int digits = number.length();                      // error
int digits = String.valueOf(Math.abs(number)).length();   // 5
```

If you meant an array or string, check the variable's type: maybe you indexed it already. `arr[i].length` fails when `arr` is an `int[]`, because `arr[i]` is an `int`.

## Case 4: `compareTo` in a comparator or sort

```java
// with an int field 'age'
list.sort((a, b) -> a.age.compareTo(b.age));   // error

list.sort((a, b) -> Integer.compare(a.age, b.age));   // ok
list.sort(Comparator.comparingInt(p -> p.age));        // ok
```

Use `Double.compare`, `Long.compare`, `Character.compare` and `Boolean.compare` for the other primitives.

## Case 5: `char` methods

```java
char c = s.charAt(0);
if (c.isDigit()) { }            // error
if (Character.isDigit(c)) { }   // ok

char upper = Character.toUpperCase(c);
```

The helpers live as static methods on the wrapper class `Character`.

## Case 6: you meant a wrapper type or an object

If the variable should be nullable or used in generic collections, declare it with the wrapper type:

```java
Integer count = map.get(key);   // can be null; has .equals(), .compareTo()
```

Autoboxing converts between `int` and `Integer` automatically, but the compiler checks the *declared* type: a variable declared `int` never gets methods. Note that unboxing a `null` `Integer` into an `int` throws [NullPointerException](/java/java-nullpointerexception/).

## Case 7: wrong variable or method returning a primitive

Chained calls can produce a primitive mid-chain:

```java
list.size().toString();             // size() returns int: error
String.valueOf(list.size());        // ok

s.indexOf("x").equals(-1);          // indexOf returns int: error
s.indexOf("x") == -1;               // ok
```

Check the return type of the call right before the failing `.` (your IDE shows it on hover).
