---
error: "error: variable might not have been initialized"
error_full: |
  Main.java:9: error: variable result might not have been initialized
          System.out.println(result);
                             ^
cat: java
description: "javac found a path through your code where a local variable is read before any value was assigned to it. Local variables in Java have no default value, unlike fields."
tldr: "Assign the variable on every path before you use it: give it an initial value (`int result = 0;`), add an `else`/`default` branch that assigns it, or assign it in the `catch` block too. For `final` fields, assign them in every constructor."
keywords: java error variable might not have been initialized local variable definite assignment if else switch default try catch final field constructor javac
related: [java-error-missing-return-statement, java-error-cannot-find-symbol, java-error-unreachable-statement]
---
## What it means

Java requires *definite assignment*: the compiler must be able to prove that a local variable has a value at every point where it is read. Local variables do not get a default (`0`, `null`, `false`) the way fields do. If any path through `if`, `switch`, loops or `try` can reach the read without an assignment, compilation fails.

```java
int result;
if (x > 0) {
    result = 1;
}
System.out.println(result);   // error: might not have been initialized
```

When `x <= 0`, nothing assigns `result`.

## Fix 1: initialise at declaration

If there is a sensible default, set it:

```java
int result = 0;
String name = null;
```

Only do this when the default is meaningful; otherwise you just hide the bug.

## Fix 2: cover every branch

```java
int result;
if (x > 0) {
    result = 1;
} else {
    result = -1;
}
```

Note that `if (x > 0) ... else if (x <= 0) ...` still fails: the compiler does not evaluate conditions, so the final branch must be a plain `else`.

For a `switch` statement, add a `default`:

```java
String label;
switch (day) {
    case 1: label = "Mon"; break;
    case 2: label = "Tue"; break;
    default: label = "?";
}
```

Since Java 14, a switch expression makes this impossible to forget:

```java
String label = switch (day) {
    case 1 -> "Mon";
    case 2 -> "Tue";
    default -> "?";
};
```

## Fix 3: assignments inside `try`

```java
int port;
try {
    port = Integer.parseInt(text);
} catch (NumberFormatException e) {
    System.err.println("bad port");
}
System.out.println(port);   // error: catch path leaves port unassigned
```

Assign in the `catch` too, or rethrow / return there:

```java
} catch (NumberFormatException e) {
    port = 8080;
}
```

## Fix 4: assignment only inside a loop

The compiler assumes a `for`/`while` body might run zero times:

```java
String found;
for (String s : list) {
    if (s.startsWith("a")) { found = s; break; }
}
use(found);   // error
```

Initialise it (`String found = null;`) and handle the not-found case, or return from inside the loop.

## Fix 5: `final` fields and constructors

For fields the related message is `variable x not initialized in the default constructor` or `variable x might not have been initialized` at the end of a constructor. Every constructor must assign each `final` field exactly once:

```java
class Server {
    private final int port;
    Server() { this(8080); }          // delegate so port is set
    Server(int port) { this.port = port; }
}
```
