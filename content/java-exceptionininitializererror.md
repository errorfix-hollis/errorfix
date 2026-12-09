---
error: "java.lang.ExceptionInInitializerError"
error_full: |
  Exception in thread "main" java.lang.ExceptionInInitializerError
  	at com.example.App.main(App.java:5)
  Caused by: java.lang.NullPointerException: Cannot invoke "String.trim()" because the return value of "java.lang.System.getenv(String)" is null
  	at com.example.Config.<clinit>(Config.java:8)
cat: java
description: "An exception was thrown while a class was being initialized: in a static field initializer or a static { } block. The real problem is the \"Caused by\" exception further down the stack trace."
tldr: "Scroll to the `Caused by:` line and the frame with `<clinit>` — that is the static initializer that failed. Fix that exception (missing env var, file, config, bad static field). Avoid heavy work in static initializers; move it into a method you call explicitly. Later `NoClassDefFoundError: Could not initialize class X` errors go away once the first failure is fixed."
keywords: java.lang.exceptionininitializererror exception in initializer error clinit static block static initializer caused by could not initialize class noclassdeffounderror lombok jdk
related: [java-noclassdeffounderror, java-nullpointerexception, java-unsupported-class-file-major-version]
---
## What it means

The first time a class is used, the JVM runs its *static initialization*: static field initializers and `static { ... }` blocks, compiled into a method shown as `<clinit>` in stack traces. If that code throws an unchecked exception, the JVM wraps it in `ExceptionInInitializerError`.

The wrapper itself tells you nothing. The useful part is:

```
Caused by: java.lang.NullPointerException: ...
	at com.example.Config.<clinit>(Config.java:8)
```

That is the exception and the exact line of the static code that failed.

The class is then marked as failed. Every later use of it in the same JVM throws:

```
java.lang.NoClassDefFoundError: Could not initialize class com.example.Config
```

So if you only see that `NoClassDefFoundError`, search the logs further up for the first `ExceptionInInitializerError`.

## Cause 1: static code depends on the environment

Typical example:

```java
public class Config {
    static final String API_KEY = System.getenv("API_KEY").trim(); // NPE if unset
    static final Properties PROPS = load("app.properties");        // file missing
}
```

**Fix:** make the missing thing available (set the env var, put the file on the classpath), and make the code fail clearly or fall back:

```java
static final String API_KEY =
    Optional.ofNullable(System.getenv("API_KEY")).map(String::trim).orElse("");
```

For resources, load from the classpath with `Config.class.getResourceAsStream("/app.properties")` and check for `null`, rather than relying on the working directory.

## Cause 2: order of static fields

Static initializers run top to bottom. A field that uses another static field declared *below* it sees `null`/`0`:

```java
static final Map<String, Integer> LOOKUP = build(); // build() reads NAMES -> null
static final List<String> NAMES = List.of("a", "b");
```

**Fix:** reorder the declarations, or compute both inside a single `static {}` block. Enum constants whose constructors touch static fields of the same enum hit the same problem.

## Cause 3: heavy work in a static initializer

Opening DB connections, reading config or starting clients in static blocks makes failures hard to handle and also breaks tests. Move the work to a constructor, a factory method, or a lazy holder:

```java
class Db {
    private static class Holder { static final DataSource DS = createDataSource(); }
    static DataSource get() { return Holder.DS; }
}
```

## Cause 4: a library or build tool incompatible with your JDK

If the `<clinit>` frames are inside a library (Lombok, an old Groovy/Gradle, Mockito, bytecode tools) rather than your code, the library is usually too old for the JDK you run. Typical signs are `Caused by` messages mentioning `IllegalAccessError`, `InaccessibleObjectException` or JDK internal classes like `com.sun.tools.javac...`.

**Fix:** upgrade the library (or the Gradle wrapper) to a version that supports your JDK, or build with the JDK version the project expects. Check with `java -version` and `./gradlew --version` / `mvn -v`.

## Debugging tip

If the cause is hidden (logged without stack trace), print it explicitly:

```java
} catch (ExceptionInInitializerError e) {
    e.getCause().printStackTrace();
}
```
