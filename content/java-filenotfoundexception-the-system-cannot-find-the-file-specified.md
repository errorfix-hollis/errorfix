---
error: "java.io.FileNotFoundException: (The system cannot find the file specified)"
error_full: |
  Exception in thread "main" java.io.FileNotFoundException: data.txt (The system cannot find the file specified)
  	at java.base/java.io.FileInputStream.open0(Native Method)
  	at java.base/java.io.FileInputStream.open(FileInputStream.java:216)
  	at java.base/java.io.FileInputStream.<init>(FileInputStream.java:157)
  	at java.base/java.util.Scanner.<init>(Scanner.java:639)
  	at Main.main(Main.java:8)
cat: java
description: "Java could not open the file at the path you gave. Usually the relative path is resolved against a different working directory than you expect, or the file is a classpath resource that should be loaded with getResourceAsStream."
tldr: "Print where Java is looking: `System.out.println(new File(\"data.txt\").getAbsolutePath());`. Fix the path or the IDE's working directory, or for files in `src/main/resources` load them with `getClass().getResourceAsStream(\"/data.txt\")` instead of `new File(...)`."
keywords: java io filenotfoundexception the system cannot find the file specified no such file or directory relative path working directory user.dir getresourceasstream src main resources scanner fileinputstream filereader intellij eclipse access is denied
related: [java-nullpointerexception, java-classnotfoundexception-com-mysql-cj-jdbc-driver, python-filenotfounderror-no-such-file-or-directory]
---
## What it means

`FileInputStream`, `FileReader`, `Scanner(File)` and `FileOutputStream` throw `FileNotFoundException` when the OS refuses to open the path. The text in parentheses is the OS reason:

| Message | Meaning |
|---|---|
| `(The system cannot find the file specified)` (Windows) / `(No such file or directory)` (Linux/macOS) | path doesn't exist, as resolved |
| `(The system cannot find the path specified)` | a parent folder doesn't exist |
| `(Access is denied)` / `(Permission denied)` | file exists but can't be opened, or the path is a directory |
| `(Is a directory)` | you passed a folder, not a file |

## Cause 1: relative path vs working directory

A relative path like `"data.txt"` is resolved against the JVM's working directory (`user.dir`), not against the `.java` or `.class` file. In IntelliJ that's usually the project root; in Eclipse the project folder; from a terminal, wherever you ran `java`.

Find out where Java is actually looking:

```java
File f = new File("data.txt");
System.out.println("user.dir = " + System.getProperty("user.dir"));
System.out.println("looking for " + f.getAbsolutePath() + " exists=" + f.exists());
```

Fixes:

- Move the file to that directory, or use the correct relative path (e.g. `"src/data.txt"`).
- In IntelliJ: *Run > Edit Configurations > Working directory*.
- Use an absolute path while testing. On Windows escape backslashes or use forward slashes: `"C:\\data\\data.txt"` or `"C:/data/data.txt"`.

## Cause 2: the file is a resource inside the JAR / classpath

Files in `src/main/resources` (Maven/Gradle) are copied onto the classpath. After packaging they live *inside the JAR*, where `new File(...)` can never find them. Load them as a resource:

```java
try (InputStream in = Main.class.getResourceAsStream("/data.txt")) {
    if (in == null) throw new IllegalStateException("data.txt not on classpath");
    String text = new String(in.readAllBytes(), StandardCharsets.UTF_8);
}
```

The leading `/` means "from the classpath root". Without it the path is relative to the class's package. `getResourceAsStream` returns `null` (not an exception) when the resource is missing.

## Cause 3: hidden file extension on Windows

Explorer hides known extensions, so a file you named `data.txt` may really be `data.txt.txt`. Check with `dir` in a terminal, or enable *View > File name extensions*.

## Cause 4: writing into a folder that doesn't exist

`FileOutputStream` and `FileWriter` create the file but not missing parent directories:

```java
Path out = Path.of("output/reports/report.csv");
Files.createDirectories(out.getParent());
Files.writeString(out, "id,name\n");
```

## Cause 5: Access is denied

On Windows `(Access is denied)` often means the path points to a **directory** (e.g. you passed `"C:/data"` instead of `"C:/data/file.txt"`), the file is open/locked by another program, or you're writing under a protected location such as `C:\Program Files`. On Linux check permissions with `ls -l`.

## Prefer java.nio for clearer errors

`java.nio.file.Files` throws `NoSuchFileException` / `AccessDeniedException` with the full path, which makes diagnosis easier:

```java
List<String> lines = Files.readAllLines(Path.of("data.txt"));
```
