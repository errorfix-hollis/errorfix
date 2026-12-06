---
error: "java.lang.NoSuchMethodError"
error_full: |
  Exception in thread "main" java.lang.NoSuchMethodError: 'com.google.common.collect.ImmutableList com.google.common.collect.ImmutableList.toImmutableList()'
  	at com.example.App.run(App.java:42)
  	at com.example.App.main(App.java:12)
cat: java
description: "Your code was compiled against one version of a class, but at runtime a different version without that method (or with a different signature) was loaded. It's almost always a dependency version conflict or a stale build."
tldr: "Find which versions are in play: `mvn dependency:tree -Dverbose -Dincludes=<groupId>` or `./gradlew dependencyInsight --dependency <name> --configuration runtimeClasspath`. Force one compatible version (dependencyManagement / Gradle constraints), then do a clean build: `mvn clean package` / `./gradlew clean build`."
keywords: java lang nosuchmethoderror exception in thread main dependency conflict maven dependency tree gradle dependencyinsight classpath jar version mismatch spring boot bytebuffer flip
related: [java-noclassdeffounderror, java-classnotfoundexception-com-mysql-cj-jdbc-driver, java-unsupportedclassversionerror]
---
## What it means

The compiler checked that the method exists in the class version on your **compile** classpath. At runtime the JVM loaded the class from somewhere else, and that version doesn't have a method with that exact name, parameter types and return type. The message names the missing method and its signature; the class it belongs to tells you which library to investigate.

It's an `Error`, not an `Exception`: it means the build is inconsistent, so don't catch it.

## Cause 1: two versions of a library on the classpath

Library A needs `guava:32`, library B pulls in `guava:19`, and the build tool picks one. Code compiled for the newer API then fails on the older one.

**Maven:**

```bash
mvn dependency:tree -Dverbose -Dincludes=com.google.guava
```

Then pin the version:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
      <version>33.0.0-jre</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

or add an `<exclusions>` block on the dependency that drags in the old one.

**Gradle:**

```bash
./gradlew dependencyInsight --dependency guava --configuration runtimeClasspath
```

```kotlin
dependencies {
    constraints {
        implementation("com.google.guava:guava:33.0.0-jre")
    }
}
```

Choose a version that satisfies all users of the library; check the libraries' release notes.

## Cause 2: Spring Boot / framework version mismatch

Mixing a Spring Boot version with modules from another release (e.g. a `spring-data` or `spring-cloud` version meant for a different Boot line, or Hibernate overridden by hand) is a classic source. Let the Boot BOM manage versions: remove explicit versions from starters, and use the Spring Cloud release train that matches your Boot version.

## Cause 3: stale build output

Old `.class` files or an outdated module jar can survive incremental builds, especially in multi-module projects and IDEs:

```bash
mvn clean install          # or
./gradlew clean build
```

In IntelliJ, **Build → Rebuild Project**; check that the IDE and the command line use the same build.

## Cause 4: compiled for a newer JDK API, run on an older JDK

```
java.lang.NoSuchMethodError: java.nio.ByteBuffer.flip()Ljava/nio/ByteBuffer;
```

Compiling with JDK 9+ using `-source 8 -target 8` links against the newer JDK's method signatures, which don't exist on Java 8. Compile with `--release 8` instead (Maven: `<maven.compiler.release>8</maven.compiler.release>`), which checks against the real Java 8 API.

## Cause 5: the server provides its own copy

Application servers (Tomcat `lib/`, WildFly modules), Spark/Hadoop clusters and plugin hosts put their own jars on the classpath, which can win over yours. Remove the duplicate from your artifact, mark it `provided` if the container supplies a compatible version, or shade/relocate your copy.

## Find where the class really came from

Run with class-loading logging:

```bash
java -verbose:class -jar app.jar | grep ImmutableList
```

or print it in code:

```java
System.out.println(com.google.common.collect.ImmutableList.class
    .getProtectionDomain().getCodeSource().getLocation());
```

That path shows the exact jar that's winning.
