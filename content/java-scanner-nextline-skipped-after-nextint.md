---
error: "Scanner nextLine() skipped after nextInt()"
error_full: |
  Enter your age: 25
  Enter your name: 
  Hello, !
cat: java
description: "nextInt(), nextDouble() and next() read a token but leave the newline in the input. The next nextLine() call then reads that empty rest of the line and returns \"\" right away, so it looks like your input was skipped."
tldr: "Call an extra `scanner.nextLine();` after `nextInt()` to consume the leftover newline, or read every line with `nextLine()` and convert it: `int age = Integer.parseInt(scanner.nextLine().trim());`."
keywords: java scanner nextline skipped after nextint nextdouble next newline empty string input not waiting system.in integer.parseint consume line
related: [java-inputmismatchexception, java-nosuchelementexception, java-numberformatexception-for-input-string]
---
## What it means

When the user types `25` and presses Enter, the input buffer contains `25\n`.

- `nextInt()` reads the token `25` and stops. The `\n` is still in the buffer.
- `nextLine()` returns everything up to the next line break. The very next character is that `\n`, so it returns an empty string immediately, without waiting for the user.

```java
Scanner sc = new Scanner(System.in);
System.out.print("Enter your age: ");
int age = sc.nextInt();
System.out.print("Enter your name: ");
String name = sc.nextLine();          // returns "" immediately
System.out.println("Hello, " + name + "!");
```

There's no exception. The program just seems to skip a prompt. The same happens after `nextDouble()`, `nextLong()`, `nextBoolean()` and `next()`.

## Fix 1: consume the rest of the line

Add a `nextLine()` call right after the numeric read:

```java
int age = sc.nextInt();
sc.nextLine();                        // discard the leftover newline
System.out.print("Enter your name: ");
String name = sc.nextLine();
```

This is the smallest change. It also throws away anything else typed on the same line, such as `25 years`.

## Fix 2: read whole lines and parse them (recommended)

Reading every input with `nextLine()` avoids the problem completely and makes validation easy:

```java
Scanner sc = new Scanner(System.in);

System.out.print("Enter your age: ");
int age = Integer.parseInt(sc.nextLine().trim());

System.out.print("Enter your name: ");
String name = sc.nextLine();
```

With validation in a loop:

```java
int age;
while (true) {
    System.out.print("Enter your age: ");
    String line = sc.nextLine().trim();
    try {
        age = Integer.parseInt(line);
        break;
    } catch (NumberFormatException e) {
        System.out.println("Please enter a whole number.");
    }
}
```

Use `Double.parseDouble(...)` for decimals. A non-numeric line throws `NumberFormatException` instead of the `InputMismatchException` you get from `nextInt()`.

## Fix 3: use next() if you only need one word

If the name can't contain spaces, `next()` skips leading whitespace (including the leftover newline) and reads one token:

```java
int age = sc.nextInt();
String name = sc.next();   // "Ada" from "Ada Lovelace", rest stays in the buffer
```

For full names or sentences, stick with Fix 1 or Fix 2.

## Related pitfalls

- **Don't create a new Scanner for each read.** Several Scanners on `System.in` each buffer input, so data gets lost. Create one Scanner and pass it around.
- **Don't close a Scanner on `System.in` halfway through.** Closing it closes `System.in`, and every later read throws `NoSuchElementException`.
- **Reading a file with mixed numbers and text?** The same rule applies. After `nextInt()`, the rest of the line, including its newline, is still waiting to be read.
