---
error: "Error: Could not create the Java Virtual Machine."
error_full: |
  Unrecognized option: --add-opens
  Error: Could not create the Java Virtual Machine.
  Error: A fatal exception has occurred. Program will exit.
cat: java
description: "The JVM refused to start because of an invalid startup option: an unknown flag, a malformed or too-large heap size, or an option meant for a different Java version. The line printed just before this message names the bad option."
tldr: "Read the line above the error (e.g. `Unrecognized option: ...` or `Invalid maximum heap size: ...`). Remove or fix that option in your command, `JAVA_OPTS`, `_JAVA_OPTIONS`/`JDK_JAVA_OPTIONS`, `gradle.properties` (`org.gradle.jvmargs`) or IDE config, and check that `java -version` is the Java version the option was written for."
keywords: java error could not create the java virtual machine a fatal exception has occurred program will exit unrecognized option invalid maximum heap size xmx could not reserve enough space for object heap _JAVA_OPTIONS JDK_JAVA_OPTIONS gradle minecraft
related: [java-outofmemoryerror-java-heap-space, java-unsupportedclassversionerror, java-home-is-not-set]
---
## What it means

`Could not create the Java Virtual Machine` is a generic final message. The JVM parsed its options before running any of your code and one of them was invalid. The actual reason is printed on the line(s) **before** it, for example:

- `Unrecognized option: --add-opens`
- `Unrecognized VM option 'UseFooBar'`
- `Invalid maximum heap size: -Xmx4gb`
- `Could not reserve enough space for object heap`

Find that line first; the fixes below are grouped by it.

## Cause 1: `Unrecognized option` (option for another Java version)

Options introduced in newer Java versions fail on older ones. A classic case: `java --version` on Java 8, which only knows `java -version`:

```bash
$ java --version
Unrecognized option: --version
Error: Could not create the Java Virtual Machine.
```

Module-system options such as `--add-opens` and `--add-exports` also only exist on Java 9+. Check which Java you are running:

```bash
java -version
which java          # Windows: where java
```

Then either run the newer JDK (update `JAVA_HOME`/`PATH`) or remove the option. See [JAVA_HOME is not set](/java/java-home-is-not-set/) for switching JDKs.

A typo in the option (`-Xmx512M` is fine, `-xmx512m` is not, options are case-sensitive) also lands here.

## Cause 2: invalid heap size

`-Xmx`/`-Xms` take a number with an optional `k`, `m` or `g` suffix:

```bash
java -Xmx4g -jar app.jar      # correct
java -Xmx4gb -jar app.jar     # Invalid maximum heap size
java -Xmx 4g -jar app.jar     # wrong: no space allowed
```


## Cause 3: `Could not reserve enough space for object heap`

The JVM couldn't get the requested memory. Most often a **32-bit Java** with a heap above roughly 1.5 GB, or the machine/container simply doesn't have that much free memory. Check the bitness:

```bash
java -version     # 64-bit builds say "64-Bit Server VM"
```

Install a 64-bit JDK, or lower `-Xmx`. In containers, keep `-Xmx` below the container memory limit, or use `-XX:MaxRAMPercentage=75.0` to size it from the limit.

## Cause 4: options hidden in environment variables

The JVM also reads options from the environment. If the error appears for *every* Java program, look here:

```bash
echo "$_JAVA_OPTIONS"; echo "$JAVA_TOOL_OPTIONS"; echo "$JDK_JAVA_OPTIONS"
```

On Windows:

```bat
echo %_JAVA_OPTIONS%
```

When set, the JVM prints `Picked up _JAVA_OPTIONS: ...` at startup. Remove the bad value (Windows: System Properties > Environment Variables; Linux: your shell profile).

## Cause 5: build tool or IDE config

- **Gradle**: `org.gradle.jvmargs` in `gradle.properties` (project or `~/.gradle/gradle.properties`).
- **Maven**: `MAVEN_OPTS` or `.mvn/jvm.config`.
- **Eclipse**: `eclipse.ini`, where each option must be on its own line after `-vmargs`.
- **IntelliJ**: Help > Edit Custom VM Options, and the run configuration's VM options.
- **Launchers (Minecraft, etc.)**: the JVM arguments field in the launcher's profile settings.

Fix the value there, then restart the tool (for Gradle, also run `./gradlew --stop` so the old daemon goes away).

## Check quickly

Run the JVM with just the suspicious option to confirm:

```bash
java -Xmx4g -version
```

If that prints the version, the option is fine and the problem is elsewhere in the command.
