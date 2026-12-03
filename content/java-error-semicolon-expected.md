---
error: "error: ';' expected"
error_full: |
  Main.java:5: error: ';' expected
          int total = price * qty
                                 ^
  1 error
cat: java
description: "javac reached a point where a statement should have ended but found something else. Usually a missing semicolon on that line or the previous one, but also unbalanced parentheses, a misspelled keyword, or a method declared inside another method."
tldr: "Go to the line and column javac reports (the ^ marker) and also check the line above it: add the missing `;` after a statement, close any unbalanced `(` or `\"`, and make sure methods are declared at class level, not inside `main`."
keywords: java error semicolon expected javac compile error missing semicolon expected line caret method inside method unbalanced parentheses beginner
related: [java-error-illegal-start-of-expression, java-error-class-interface-enum-or-record-expected, java-error-cannot-find-symbol]
---
## What it means

Every Java statement (declarations, assignments, method calls, `return`, `break`) ends with `;`. When the parser finishes reading something that could be a complete statement and the next token can't continue it, it reports `';' expected`. The `^` shows where it *expected* the semicolon, which is just after the last valid token. Fix the first error first: one missing token often produces several follow-up errors.

## Cause 1: a plain missing semicolon

```java
int total = price * qty     // error points here
System.out.println(total);
```

Add it:

```java
int total = price * qty;
```

When the statement continues onto the next line, javac sometimes points at the *next* line, because only then does it see a token that can't belong to the expression. Always check the line above the reported one.

## Cause 2: unbalanced parentheses or quotes

```java
System.out.println("Total: " + (a + b);
```

Here the inner `(` is never closed, so the parser is confused and may report `')' expected` or `';' expected`. Count the parentheses:

```java
System.out.println("Total: " + (a + b));
```

An unclosed string literal gives `unclosed string literal` first; fix that and the `;` error usually disappears.

## Cause 3: a method declared inside another method

```java
public static void main(String[] args) {
    greet();

    public static void greet() {      // error: illegal start of expression / ';' expected
        System.out.println("hi");
    }
}
```

Java has no nested methods. Close `main` before declaring the next method:

```java
public static void main(String[] args) {
    greet();
}

public static void greet() {
    System.out.println("hi");
}
```

## Cause 4: spaces or hyphens in identifiers

```java
int my value = 3;          // ';' expected: parsed as "int my" followed by a stray word
int my-value = 3;          // parsed as "my - value": also a syntax error
```

Identifiers can't contain spaces or hyphens. Use camelCase:

```java
int myValue = 3;
```

A misspelled keyword gives a different error: `retrun x;` is read as declaring a variable `x` of type `retrun`, so javac reports `cannot find symbol` instead.

## Cause 5: syntax from another language

- `for i in range(10)` or `def` (Python): Java uses `for (int i = 0; i < 10; i++)`.
- `let x = 5` / `const x = 5` (JavaScript): use `int x = 5;` or `var x = 5;` (Java 10+), and `final` instead of `const`.
- `x := 5` (Go): use `int x = 5;`.
- A `for` header with commas instead of semicolons: `for (int i = 0, i < n, i++)` must be `for (int i = 0; i < n; i++)`.

## Cause 6: missing `;` after a field, enum constants, or an anonymous class

```java
Runnable r = new Runnable() {
    public void run() { }
}           // needs ; because this is still an assignment statement
```

Write `};`. Similarly, an enum with fields or methods needs `;` after the last constant:

```java
enum Size { S, M, L;  int code() { return ordinal(); } }
```

## Tips

Compile often so errors stay close to what you just typed, and let your IDE format the file (IntelliJ: Ctrl+Alt+L, Eclipse: Ctrl+Shift+F): bad indentation after reformatting shows exactly where a brace or parenthesis is missing.
