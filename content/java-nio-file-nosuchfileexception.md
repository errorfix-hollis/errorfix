---
error: "java.nio.file.NoSuchFileException"
error_full: |
  Exception in thread "main" java.nio.file.NoSuchFileException: config/app.properties
  	at java.base/sun.nio.fs.UnixException.translateToIOException(UnixException.java:92)
  	at java.base/sun.nio.fs.UnixFileSystemProvider.newByteChannel(UnixFileSystemProvider.java:218)
  	at java.base/java.nio.file.Files.newByteChannel(Files.java:380)
  	at java.base/java.nio.file.Files.readAllBytes(Files.java:3288)
cat: java
description: "A java.nio.file.Files method was given a path that doesn't exist. Usually the relative path is resolved against a different working directory than you expect, the file is a classpath resource inside a JAR, or a parent directory is missing when writing."
tldr: "Print `path.toAbsolutePath()` to see where Java actually looked. Fix the relative path (it's relative to `System.getProperty(\"user.dir\")`), read bundled files with `getClass().getResourceAsStream(\"/app.properties\")` instead of `Files`, and call `Files.createDirectories(path.getParent())` before writing."
keywords: java.nio.file.NoSuchFileException Files.readAllBytes Files.readString Files.newInputStream Paths.get relative path user.dir working directory resource jar createDirectories
related: [java-filenotfoundexception-the-system-cannot-find-the-file-specified, java-nullpointerexception, java-failed-to-load-applicationcontext]
---
## What it means

`NoSuchFileException` is the NIO.2 (`java.nio.file`) version of `FileNotFoundException`. Methods like `Files.readAllBytes`, `Files.readString`, `Files.lines`, `Files.newInputStream`, `Files.copy`, `Files.move` and `Files.delete` throw it when a path in the operation doesn't exist. The message is the path exactly as you passed it — so if it's relative, it doesn't tell you where Java looked.

First, print the absolute path:

```java
Path p = Path.of("config/app.properties");
System.out.println(p.toAbsolutePath());
System.out.println(System.getProperty("user.dir"));   // the working directory
```

## Cause 1: relative path, different working directory

Relative paths are resolved against the directory the JVM was started from, not the location of the `.java` file or the JAR. Running from an IDE (project root), from `target/`, or as a service (often `/`) gives different results.

Fixes:

- Run the program from the directory the path is relative to.
- Pass the location in: `java -jar app.jar --config /etc/myapp/app.properties`, or read it from an env var.
- In systemd, set `WorkingDirectory=/opt/myapp` in the unit.

## Cause 2: the file is a resource inside the JAR

Files under `src/main/resources` are copied onto the classpath. After packaging they live *inside* the JAR, so `Path.of("src/main/resources/app.properties")` works in the IDE and fails in production. Read them as resources:

```java
try (InputStream in = MyApp.class.getResourceAsStream("/app.properties")) {
    if (in == null) throw new IllegalStateException("app.properties not on classpath");
    Properties props = new Properties();
    props.load(in);
}
```

The leading `/` means "from the classpath root". In Spring, use `new ClassPathResource("app.properties").getInputStream()` — not `getFile()`, which fails for resources inside a JAR.

## Cause 3: parent directory doesn't exist when writing

`Files.write`, `Files.newBufferedWriter` and `Files.copy` create the file but not missing directories:

```java
Path out = Path.of("output/reports/2026/summary.csv");
Files.createDirectories(out.getParent());   // no-op if it already exists
Files.writeString(out, csv);
```

## Cause 4: Files.move / Files.copy source or Files.delete target is gone

Another thread or process may already have moved or deleted it (common with file watchers and temp files). If that's acceptable, use the tolerant variant or check first:

```java
Files.deleteIfExists(tmp);

if (Files.exists(src)) {
    Files.move(src, dst, StandardCopyOption.REPLACE_EXISTING);
}
```

A check-then-act sequence can still race; catching `NoSuchFileException` and handling it is the robust option.

## Cause 5: a typo, wrong case or wrong separator

Linux and most Docker images use case-sensitive file systems: `Config.properties` ≠ `config.properties`. Build paths with `Path.of(dir, "file.txt")` or `dir.resolve("file.txt")` instead of concatenating strings with `\\`, which only works on Windows.

## Cause 6: inside a container

The file exists on your machine but wasn't copied into the image or mounted. Check with `docker exec -it mycontainer ls -l /app/config` and add a `COPY` line or a volume.
