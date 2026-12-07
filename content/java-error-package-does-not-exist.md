---
error: "error: package does not exist"
error_full: |
  src/main/java/com/example/App.java:3: error: package org.apache.commons.lang3 does not exist
  import org.apache.commons.lang3.StringUtils;
                                 ^
cat: java
description: "javac can't find the package you import on the compile classpath. Usually the dependency is missing, has the wrong scope, or the package was renamed (javax to jakarta)."
tldr: "Add the library that contains the package to your build (Maven `<dependency>` or Gradle `implementation`), check its scope (a `test`-scoped JUnit can't be used from `src/main`), then reload the project in your IDE. For `javax.*` errors on Spring Boot 3 / Jakarta EE 9+, change imports to `jakarta.*`. With plain javac, pass the jar: `javac -cp lib/x.jar ...`."
keywords: java error package does not exist javac import maven dependency gradle implementation scope test javax jakarta spring boot 3 classpath intellij reload maven project
related: [java-error-cannot-find-symbol, java-execution-failed-for-task-compilejava, java-gradle-could-not-resolve-all-dependencies]
---
## What it means

`import com.foo.bar.Baz;` makes the compiler look for the package `com.foo.bar` on the classpath (or in your own sources). If no jar or source folder provides it, compilation stops with `package ... does not exist`. Follow-up `cannot find symbol` errors for every class from that package are side effects; fix this one first.

## Cause 1: the dependency isn't declared

Find which artifact contains the package (search the package name on Maven Central) and add it.

Maven:

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.14.0</version>
</dependency>
```

Gradle:

```groovy
dependencies {
    implementation 'org.apache.commons:commons-lang3:3.14.0'
}
```

Then rebuild from the command line to rule out IDE issues:

```bash
mvn -q clean compile
./gradlew clean compileJava
```

## Cause 2: wrong scope / configuration

- Maven `<scope>test</scope>` (e.g. JUnit, Mockito) is only on the classpath for `src/test/java`. Using it in `src/main/java` gives this error.
- Gradle `testImplementation` works the same way.
- In multi-module builds, Gradle `implementation` dependencies of module A are **not** visible to module B that depends on A. Either add the dependency to B too, or declare it as `api` in A (requires the `java-library` plugin).

Check what's actually on the classpath:

```bash
mvn dependency:tree
./gradlew dependencies --configuration compileClasspath
```

## Cause 3: javax vs jakarta

Spring Boot 3, Jakarta EE 9+, Hibernate 6 and Tomcat 10 moved from `javax.*` to `jakarta.*`:

```
error: package javax.persistence does not exist
error: package javax.servlet.http does not exist
error: package javax.validation.constraints does not exist
```

Update the imports:

```java
import jakarta.persistence.Entity;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.validation.constraints.NotNull;
```

For `javax.validation` on Spring Boot, also add `spring-boot-starter-validation`; it is no longer pulled in by the web starter.

Packages removed from the JDK (Java 11+) need dependencies too: `javax.xml.bind` -> `jakarta.xml.bind:jakarta.xml.bind-api`, `javax.annotation` -> `jakarta.annotation:jakarta.annotation-api`.

## Cause 4: compiling with plain javac

javac only sees jars you pass with `-cp` and sources you give it:

```bash
javac -cp "lib/*" -d out $(find src -name "*.java")
java  -cp "out:lib/*" com.example.App      # use ; instead of : on Windows
```

For your own packages, the directory layout must match: `package com.example.util;` must live in `src/com/example/util/`, and you must compile from `src` (or pass `-sourcepath src`).

## Cause 5: IDE out of sync

The build works on the command line but the IDE shows red imports:

- **IntelliJ**: Maven/Gradle tool window -> Reload All Projects; if that doesn't help, File -> Invalidate Caches.
- **VS Code**: run "Java: Clean Java Language Server Workspace".
- **Eclipse**: Maven -> Update Project (Alt+F5).

## Cause 6: a typo or a class that isn't a package

`import java.util.List.*;` or a misspelled segment (`org.junit.jupitor`) also triggers it. Static imports need `import static`:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
```
