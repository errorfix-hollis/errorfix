---
error: "java.nio.file.AccessDeniedException"
error_full: |
  Exception in thread "main" java.nio.file.AccessDeniedException: /var/log/myapp/app.log
  	at java.base/sun.nio.fs.UnixException.translateToIOException(UnixException.java:90)
  	at java.base/sun.nio.fs.UnixException.rethrowAsIOException(UnixException.java:106)
  	at java.base/java.nio.file.Files.newOutputStream(Files.java:...)
cat: java
description: "The operating system refused a file operation from java.nio.file.Files: missing permissions, a read-only or locked file, or a path that is a directory when a file was expected."
tldr: "Check who runs the JVM (`whoami`) and the path's permissions (`ls -ld /path /path/..`). Fix ownership with `sudo chown -R appuser: /path`, write to a directory the user owns, and on Windows close programs holding the file or clear its read-only flag."
keywords: java.nio.file.accessdeniedexception permission denied files.write files.delete files.createdirectories windows file locked read-only gradle spring boot docker volume
related: [java-filenotfoundexception-the-system-cannot-find-the-file-specified, java-nio-file-nosuchfileexception, linux-chmod-changing-permissions-operation-not-permitted]
---
## What it means

`AccessDeniedException` is a `FileSystemException` thrown by the NIO API (`Files.write`, `Files.delete`, `Files.move`, `Files.createDirectories`, `Files.newOutputStream`...) when the OS returns "permission denied" (`EACCES`/`EPERM` on Linux and macOS, `ERROR_ACCESS_DENIED` on Windows). The path in the message is the one the OS rejected. Java itself is not blocking anything, so fix it at the OS level.

## Cause 1: the user running Java lacks permission

Find the user and check the whole path:

```bash
ps -o user= -p $(pgrep -f myapp.jar)
namei -l /var/log/myapp/app.log     # permissions of every path component
```

To create or delete a file you need write **and** execute permission on the parent directory. Fix:

```bash
sudo mkdir -p /var/log/myapp
sudo chown -R myapp:myapp /var/log/myapp
```

For a systemd service, check `User=` in the unit; with `ProtectSystem=strict` you must also list writable paths in `ReadWritePaths=`. Calculate modes with the [chmod calculator](/tools/chmod-calculator/).

## Cause 2: the path is a directory

On Windows, opening a **directory** for writing throws `AccessDeniedException` instead of a clearer error:

```java
Path out = Paths.get("C:\\data\\reports");   // a folder
Files.write(out, bytes);                      // AccessDeniedException
```

Write to a file inside it: `Files.write(out.resolve("report.csv"), bytes)`.

## Cause 3 (Windows): the file is locked or read-only

Windows doesn't let you delete or replace a file another process has open: an editor, Excel, antivirus, an IDE indexer, or your own program with an unclosed stream. Close streams with try-with-resources:

```java
try (BufferedWriter w = Files.newBufferedWriter(path)) {
    w.write(text);
}
```

Also clear the read-only attribute: `attrib -r C:\path\file.txt`. Gradle builds that fail with `AccessDeniedException` under `build\` or `.gradle\` are usually a running app or daemon still holding a jar: stop it (`gradlew --stop`) and rebuild.

## Cause 4: writing to a protected location

Paths like `C:\Program Files`, `/usr`, `/opt` or the app's install folder aren't writable by normal users. Store data in a user-writable location instead:

```java
Path dir = Paths.get(System.getProperty("user.home"), ".myapp");
Files.createDirectories(dir);
Path tmp = Files.createTempFile("myapp", ".tmp");
```

## Cause 5: Docker volumes

A container running as a non-root user can't write to a bind-mounted host folder owned by root. Either `chown` the host folder to the container's UID (`id -u` inside the container shows it) or run with a matching `--user`.

## Debug tip

Catch it and print the exact path and reason:

```java
try {
    Files.delete(path);
} catch (AccessDeniedException e) {
    System.err.println("Denied: " + e.getFile() + " " + e.getReason());
}
```
