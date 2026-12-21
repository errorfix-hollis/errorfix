---
error: "SLF4J: Failed to load class \"org.slf4j.impl.StaticLoggerBinder\""
error_full: |
  SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
  SLF4J: Defaulting to no-operation (NOP) logger implementation
  SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
cat: java
description: "SLF4J is only a logging API; it found no logging backend on the classpath (or a backend built for a different SLF4J major version), so all log output is silently discarded."
tldr: "Add exactly one SLF4J backend that matches your `slf4j-api` version. For slf4j-api 1.7.x use e.g. `logback-classic` 1.2.x or `slf4j-simple` 1.7.x; for slf4j-api 2.x use `logback-classic` 1.3+/1.4+ or `slf4j-simple` 2.x. Check what you have with `mvn dependency:tree -Dincludes=org.slf4j` or `gradle dependencies`."
keywords: slf4j failed to load class org.slf4j.impl.staticloggerbinder defaulting to no-operation nop logger no slf4j providers were found logback-classic slf4j-simple log4j-slf4j-impl maven gradle classpath binding
related: [java-noclassdeffounderror, java-classnotfoundexception-com-mysql-cj-jdbc-driver, java-gradle-could-not-resolve-all-dependencies]
---
## What it means

SLF4J (`slf4j-api`) is a facade: libraries log through it, and a separate *binding* or *provider* decides where logs go (Logback, Log4j 2, java.util.logging, simple console output). At startup SLF4J looks for one:

- **SLF4J 1.7.x and older** look for the class `org.slf4j.impl.StaticLoggerBinder`, which each 1.x binding jar contains. If none is found you get this message.
- **SLF4J 2.x** uses `ServiceLoader` and prints `SLF4J: No SLF4J providers were found.` instead.

Either way, SLF4J falls back to a NOP logger: your program works but logs nothing.

## Step 1: see which SLF4J jars are on the classpath

Maven:

```bash
mvn dependency:tree -Dincludes=org.slf4j,ch.qos.logback,org.apache.logging.log4j
```

Gradle:

```bash
./gradlew dependencies --configuration runtimeClasspath | grep -iE "slf4j|logback|log4j"
```

Note the `slf4j-api` version; the backend must match its major line.

## Fix 1: add a backend (application projects)

With slf4j-api **2.x**, Logback (Maven):

```xml
<dependency>
  <groupId>ch.qos.logback</groupId>
  <artifactId>logback-classic</artifactId>
  <version>1.5.6</version>
</dependency>
```

or the simple console logger:

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-simple</artifactId>
  <version>2.0.13</version>
</dependency>
```

Gradle: `implementation("ch.qos.logback:logback-classic:1.5.6")`.

With slf4j-api **1.7.x**, use a 1.x-era binding instead: `logback-classic` 1.2.x, or `slf4j-simple`/`slf4j-log4j12` with the same 1.7.x version as the API. For Log4j 2, the artifact is `log4j-slf4j-impl` for SLF4J 1.x and `log4j-slf4j2-impl` for SLF4J 2.x.

Spring Boot starters already include Logback, so in Boot apps this message usually means a dependency excluded `spring-boot-starter-logging` or pulled in a mismatched SLF4J version.

## Cause 2: version mismatch (old binding, new API)

The classic case after an upgrade: a library brings `slf4j-api` 2.x, while your project still has `logback-classic` 1.2.x or `slf4j-simple` 1.7.x. SLF4J 2 ignores 1.x bindings (it prints a warning naming the ignored binder) and finds no provider. Upgrade the backend to the 2.x-compatible version, or pin `slf4j-api` to match. In Maven, pin it via `<dependencyManagement>`; in Gradle, with a constraint.

The reverse also happens: an old library forces slf4j-api 1.7 while you added `logback-classic` 1.4 (built for SLF4J 2) and you get the `StaticLoggerBinder` message.

## Cause 3: library projects and tests

If you are writing a library, don't ship a backend: depend only on `slf4j-api` and let applications choose. To see logs in your own tests, add a backend in test scope:

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-simple</artifactId>
  <version>2.0.13</version>
  <scope>test</scope>
</dependency>
```

## Cause 4: the message comes from a tool (Maven plugin, IDE)

If the line appears while running Maven or IntelliJ itself rather than your app, a build plugin is missing a backend on *its* classpath. It's harmless; the plugin's logs are just discarded. Updating the plugin usually removes it.

## Multiple bindings

The opposite warning, `Class path contains multiple SLF4J bindings` / `providers`, means two backends are present. Keep one and exclude the other with `<exclusions>` (Maven) or `exclude group:` (Gradle).
