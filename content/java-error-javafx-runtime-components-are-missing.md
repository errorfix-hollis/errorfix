---
error: "Error: JavaFX runtime components are missing, and are required to run this application"
error_full: |
  Error: JavaFX runtime components are missing, and are required to run this application
cat: java
description: "Since Java 11, JavaFX is no longer part of the JDK. Your main class extends `javafx.application.Application`, but the JavaFX modules are not on the module path at launch, so the Java launcher refuses to start it."
tldr: "Run with the JavaFX SDK on the module path: `java --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml -jar app.jar`. Better: use the `javafx-maven-plugin` (`mvn javafx:run`) or the `org.openjfx.javafxplugin` Gradle plugin, or a JDK distribution that bundles JavaFX."
keywords: java error javafx runtime components are missing and are required to run this application module-path add-modules javafx.controls javafx.fxml openjfx intellij eclipse maven gradle java 11 17 21
related: [java-could-not-find-or-load-main-class, java-noclassdeffounderror, java-unsupportedclassversionerror]
---
## What it means

Up to Java 8, Oracle JDKs shipped JavaFX built in. From Java 11 it's a separate project (OpenJFX) that you add yourself, as modules named `javafx.base`, `javafx.graphics`, `javafx.controls`, `javafx.fxml` and so on.

When the main class you launch **extends `Application`**, the Java launcher checks that the `javafx.graphics` module is present. If the JavaFX jars are only on the classpath (or missing), that check fails with this message before your code runs.

## Fix 1: command line with the JavaFX SDK

Download the JavaFX SDK for your OS from openjfx.io (match its major version to your JDK or lower), unzip it, then:

```bash
java --module-path /opt/javafx-sdk-21/lib \
     --add-modules javafx.controls,javafx.fxml \
     -jar myapp.jar
```

On Windows:

```bat
java --module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls,javafx.fxml -jar myapp.jar
```

Add any other modules you use (`javafx.web`, `javafx.media`, `javafx.swing`). The same two options are needed for `javac` when compiling by hand.

## Fix 2: IntelliJ IDEA / Eclipse

Adding the SDK as a library fixes compilation but not launching. Put the options in the run configuration's **VM options**:

```
--module-path /opt/javafx-sdk-21/lib --add-modules javafx.controls,javafx.fxml
```

In IntelliJ: Run → Edit Configurations → Modify options → Add VM options. In Eclipse: Run Configurations → Arguments → VM arguments.

## Fix 3: let Maven or Gradle handle it

Maven, with the OpenJFX dependencies and plugin:

```xml
<dependency>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-controls</artifactId>
  <version>21.0.5</version>
</dependency>
<!-- build/plugins -->
<plugin>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-maven-plugin</artifactId>
  <version>0.0.8</version>
  <configuration>
    <mainClass>com.example.App</mainClass>
  </configuration>
</plugin>
```

```bash
mvn clean javafx:run
```

Gradle:

```groovy
plugins {
  id 'application'
  id 'org.openjfx.javafxplugin' version '0.1.0'
}
javafx {
  version = '21.0.5'
  modules = ['javafx.controls', 'javafx.fxml']
}
application { mainClass = 'com.example.App' }
```

```bash
./gradlew run
```

Use `mvn javafx:run` / `gradlew run` rather than the IDE's green "run main" button, which may bypass the plugin. Check the plugin's page for its latest version.

## Fix 4: fat jar — use a launcher class

If you build a single shaded/uber jar with JavaFX classes inside, the launcher check still fails because the main class extends `Application`. A common workaround is a separate main class that doesn't:

```java
public class Launcher {
    public static void main(String[] args) {
        App.main(args);   // App extends javafx.application.Application
    }
}
```

Set `Launcher` as the jar's `Main-Class`. JavaFX then runs from the classpath; it works but logs a warning that this configuration is unsupported. For distribution, `jlink`/`jpackage` (with a `module-info.java`) is the cleaner route.

## Fix 5: a JDK that bundles JavaFX

Some distributions ship JavaFX included, e.g. BellSoft Liberica "Full" and Azul Zulu builds labelled "FX". With one of those as your JDK, no module-path options are needed.
