---
error: "error: reached end of file while parsing"
error_full: |
  Main.java:7: error: reached end of file while parsing
  }
   ^
  1 error
cat: java
description: "The Java compiler got to the end of the file while a block was still open. A closing brace } is missing: at the end of the class, or in a block further up. Find the unclosed block and close it."
tldr: "Add the missing `}`. Check the last lines of the file first, then the last method and any nested class. If you don't see it, reformat the file in your IDE: the indentation then shows which block was never closed."
keywords: java error reached end of file while parsing missing closing brace curly bracket javac 1 error unclosed comment main.java
related: [java-error-class-interface-enum-or-record-expected, java-error-illegal-start-of-expression, java-error-semicolon-expected]
---
## What it means

Every `{` needs a matching `}`. The compiler reached the end of the file and was still waiting for at least one. The line number is always the *end of the file*, because that's where the compiler noticed. The brace may be missing right there, or somewhere above it.

There's a useful clue: if a block is left open in an earlier method, javac normally complains at the next method (`illegal start of expression`). If `reached end of file` is the *only* error, look at the last method, a nested class, or the end of the class.

## Cause 1: a block inside a method isn't closed

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++) {
            System.out.println(i);
                                      // the for loop is never closed
    }
}
```

The brace meant for `main` closes the loop, the brace meant for the class closes `main`, and nothing is left for the class. Fixed:

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++) {
            System.out.println(i);
        }
    }
}
```

Don't just add a `}` at the very end without checking. The code may compile, but with statements inside a loop or `if` where they don't belong.

## Cause 2: the last brace of the class is missing

This is common after copying code from a tutorial or merging changes. Look at the last lines: with a simple class, there should be one `}` for the last method and one for the class.

## Cause 3: a nested class or enum isn't closed

```java
public class Main {
    static class Point {
        int x;
                                      // } missing here
    public static void main(String[] args) {
        System.out.println(1);
    }
}
```

Methods are allowed inside a nested class, so the compiler doesn't object until the file ends.

## Cause 4: a comment that never ends

```
Main.java:2: error: unclosed comment
Main.java:6: error: reached end of file while parsing
2 errors
```

A `/*` without `*/` swallows the rest of the file, including the closing braces. Close the comment and both errors disappear. When there are several errors, always start with the first one.

## How to find the missing brace

1. **Reformat the file.** Indentation then follows the real structure. Read down until something is indented one level too far: the unclosed block is just above it.
2. **Put the cursor next to a brace.** IDEs highlight its partner. Start with the class's opening brace, then check each method.
3. **Comment out methods** one at a time. If the error disappears, the problem is in that method.

On the command line you can compare the counts:

```bash
grep -o '{' Main.java | wc -l
grep -o '}' Main.java | wc -l
```

Braces inside strings and comments are counted too, so treat it as a hint.

## If you get a different error

- `illegal start of expression` on a method declaration: also a missing brace, but there's another method after the unclosed block, so the compiler noticed earlier.
- `class, interface, enum, or record expected`: the opposite problem, one `}` too many.

## Avoiding it

Type the closing brace straight after the opening one, then fill in the block; most IDEs do this for you. Use braces and consistent indentation even for one-line `if` statements, and keep methods short enough to see on one screen.
