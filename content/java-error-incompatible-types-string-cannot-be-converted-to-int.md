---
error: "error: incompatible types: String cannot be converted to int"
error_full: |
  Main.java:7: error: incompatible types: String cannot be converted to int
          int age = scanner.nextLine();
                                    ^
cat: java
description: "Java won't implicitly turn text into a number: you assigned or passed a String where an int is expected. Parse it with Integer.parseInt() or read an int directly."
tldr: "Convert explicitly: `int age = Integer.parseInt(text.trim());` (catch `NumberFormatException` for bad input). With Scanner use `scanner.nextInt()` instead of `nextLine()`. For the reverse error (`int cannot be converted to String`) use `String.valueOf(n)` or `Integer.toString(n)`."
keywords: java error incompatible types string cannot be converted to int integer.parseint scanner nextline nextint int cannot be converted to string string.valueof valueof compile error javac
related: [java-numberformatexception-for-input-string, java-scanner-nextline-skipped-after-nextint, java-error-incompatible-types-possible-lossy-conversion]
---
## What it means

Java is statically typed and has no automatic conversion between `String` and the numeric types. When the right-hand side of an assignment, a method argument or a return value is a `String` and the target is an `int`, `javac` stops with this error. The caret points at the expression that produces the `String`.

## Cause 1: reading user input as text

```java
Scanner scanner = new Scanner(System.in);
int age = scanner.nextLine();   // nextLine() returns String
```

Either read an `int` directly:

```java
int age = scanner.nextInt();
```

or read the line and parse it:

```java
String line = scanner.nextLine();
int age = Integer.parseInt(line.trim());
```

If you mix `nextInt()` and `nextLine()`, the leftover newline makes the next `nextLine()` return an empty string; reading whole lines and parsing them avoids that.

## Cause 2: values from args, files, forms or JSON

Command-line arguments, `BufferedReader.readLine()`, `request.getParameter()` and properties are all `String`s:

```java
int port = args[0];                 // error
int port = Integer.parseInt(args[0]); // OK
```

Invalid text (`"abc"`, `""`, `"12.5"`) throws `NumberFormatException` at runtime, so handle it where input is untrusted:

```java
int port;
try {
    port = Integer.parseInt(value.trim());
} catch (NumberFormatException e) {
    port = 8080;   // default, or report the error
}
```

Use the matching parser for other types: `Long.parseLong`, `Double.parseDouble`, `Boolean.parseBoolean`, `new BigDecimal(text)`.

## Cause 3: a String literal where a number was meant

```java
int count = "5";   // error
int count = 5;     // OK
```

Same with `char`: `'5'` is a `char`, `"5"` is a `String`. To get the digit value of a char use `Character.getNumericValue(c)` or `c - '0'`.

## Cause 4: a method returns String

```java
String getId() { ... }
int id = getId();   // error
```

Change the method's return type if it should be numeric, or parse at the call site: `int id = Integer.parseInt(getId());`.

## Cause 5: switch, ternary or array element types

```java
String[] parts = "10,20".split(",");
int first = parts[0];                    // error
int first = Integer.parseInt(parts[0]);  // OK
```

Collections too: `List<String>` elements are `String`s. Convert while reading, or use streams:

```java
List<Integer> nums = Arrays.stream(parts)
    .map(String::trim)
    .map(Integer::parseInt)
    .toList();
```

(`Stream.toList()` needs Java 16+; on older versions use `.collect(Collectors.toList())`.)

## The reverse: int cannot be converted to String

```java
String s = 42;                  // error: incompatible types: int cannot be converted to String
String s = String.valueOf(42);  // OK
String s = Integer.toString(42);
String s = "" + 42;             // works, but less clear
```
