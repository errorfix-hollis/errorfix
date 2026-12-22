---
error: "Exception in thread \"main\" java.lang.Error: Unresolved compilation problem"
error_full: |
  Exception in thread "main" java.lang.Error: Unresolved compilation problem:
  	The method printn(String) is undefined for the type PrintStream

  	at Main.main(Main.java:5)
cat: java
description: "You ran code that Eclipse compiled even though it had compile errors; the broken spot was replaced with a throw. Fix the errors in the Problems view, then clean and rebuild. Covers missing imports, build path, module-info and stale classes."
tldr: "Open **Window > Show View > Problems** and fix every error (red markers) in the class named in the stack trace, then **Project > Clean...** and run again. If the message says a type `cannot be resolved` or `is not accessible`, fix the build path (**Project > Properties > Java Build Path**) or delete or complete `module-info.java`. Run `mvn clean compile` or `gradle build` to see the real javac errors."
keywords: java lang error unresolved compilation problem problems eclipse cannot be resolved to a type is undefined for the type is not accessible module-info build path project clean
related: [java-error-cannot-find-symbol, java-error-package-does-not-exist, java-could-not-find-or-load-main-class]
---
## What it means

This error comes from the **Eclipse compiler (ECJ)**, used by Eclipse, and by tools built on it such as VS Code's Java extension. Unlike `javac`, ECJ can still produce `.class` files for code with errors: it compiles everything it can and replaces each broken method body with code that throws `java.lang.Error: Unresolved compilation problem`.

So your program starts, runs until it reaches a broken spot, and then fails. The lines after the first line are the compile errors themselves:

```
Unresolved compilation problems:
	String cannot be resolved to a type
	Syntax error, insert ";" to complete BlockStatements
```

The fix is always: fix the compile errors, then rebuild. Eclipse asks "Errors exist in required project(s). Proceed with launch?" before running; answering **Proceed** leads here.

## Cause 1: an ordinary compile error

`X is undefined for the type Y`, `cannot be resolved`, `Syntax error`, `Type mismatch`: typos, missing methods, wrong types.

### Fix 1

1. Open **Window > Show View > Problems**.
2. Fix every *error* (warnings don't matter here) in the class and line from the stack trace.
3. Save. With **Project > Build Automatically** on, Eclipse recompiles.

When Eclipse warns that errors exist before launching, cancel and fix them instead of clicking **Proceed**.

## Cause 2: missing import or library

`List cannot be resolved to a type`, `The import org.junit cannot be resolved`.

### Fix 2

- Missing imports: **Source > Organize Imports** (Ctrl+Shift+O).
- Missing JAR: **Project > Properties > Java Build Path > Libraries**, add it to the classpath.
- Maven/Gradle project: right-click the project, **Maven > Update Project** (Alt+F5) or **Gradle > Refresh Gradle Project**, so Eclipse picks up the dependencies.

## Cause 3: module-info.java (Java 9+)

Eclipse can create `module-info.java` when you create a project. Then classes from other modules are not accessible:

```
The type java.sql.Connection is not accessible
```

### Fix 3

If you don't need the module system, delete `module-info.java`. Otherwise add the module:

```java
module myapp {
    requires java.sql;
}
```

## Cause 4: wrong or missing JRE

`String cannot be resolved to a type` for basic JDK classes means the project has no working JRE on its build path.

### Fix 4

**Project > Properties > Java Build Path > Libraries**: remove the broken JRE entry, then **Add Library > JRE System Library** and pick an installed JDK. Also check **Java Compiler** compliance level matches it.

## Cause 5: stale class files

The source is fixed but old broken classes are still run, for example from `bin/` or `target/classes` after editing files outside Eclipse.

### Fix 5

**Project > Clean...**, select the project, and rebuild. Press F5 on the project to refresh files changed outside Eclipse.

## Confirm with the command line

Build with `javac`-based tooling to see the errors in standard form:

```bash
mvn clean compile
./gradlew build
```

`javac` refuses to create class files for code with errors, so you won't get this runtime error from a command-line build.
