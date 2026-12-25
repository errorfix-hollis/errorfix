---
error: "Error: Main method not found in class"
error_full: |
  Error: Main method not found in class com.example.App, please define the main method as:
     public static void main(String[] args)
  or a JavaFX application class must extend javafx.application.Application
cat: java
description: "The JVM loaded the class you asked it to run, but found no main method it can call. Usually the signature is slightly wrong, or you launched the wrong class; here is how to check both."
tldr: "Declare it exactly as `public static void main(String[] args)` (capital S in String, `static`, `void`, a String array) in the class you run, recompile, and run that class: `javac App.java && java App`. In Maven/Gradle or a JAR, point `mainClass` / `Main-Class` at the class that contains main."
keywords: java error main method not found in class please define the main method as public static void main string args javafx application jar main-class manifest maven gradle intellij eclipse
related: [java-could-not-find-or-load-main-class, java-error-javafx-runtime-components-are-missing, java-error-cannot-find-symbol]
---
## What it means

`java SomeClass` (or `java -jar app.jar`) found and loaded `SomeClass`, then looked for an entry point and did not find one it could use. This is different from [Could not find or load main class](/java/java-could-not-find-or-load-main-class/), where the class itself is missing.

The classic launcher requires:

```java
public static void main(String[] args)
```

`String... args` is also accepted.

## Cause 1: the signature is slightly wrong

Each of these fails on the classic launcher:

```java
public void main(String[] args)          // missing static
public static void main(string[] args)   // lowercase string
public static void main(String args)     // not an array
public static int main(String[] args)    // must return void
public static void Main(String[] args)   // method name is case-sensitive
static void main(String[] args)          // not public
```

Fix it to the exact form and recompile:

```java
public class App {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Newer Java versions relax this: JDK 25 finalized instance main methods, so `void main()` works there. If you see this error with such a method, your runtime is older; check with `java -version`.

## Cause 2: you are running the wrong class

`main` is in `Main`, but you ran `java App` or the IDE run configuration points at a helper class. Run the class that contains `main`, using its fully qualified name from the classes root:

```bash
javac -d out src/com/example/*.java
java -cp out com.example.Main
```

Single-file programs can be run directly: `java Main.java`.

## Cause 3: a stale `.class` file

You fixed the source but did not recompile, so the old class without `main` is still run. Rebuild cleanly:

```bash
mvn clean package
./gradlew clean build
```

In IntelliJ use *Build > Rebuild Project*; in Eclipse *Project > Clean*.

## Cause 4: the JAR manifest points at the wrong class

For `java -jar`, the `Main-Class` attribute decides which class starts. Check it:

```bash
unzip -p app.jar META-INF/MANIFEST.MF
```

Maven (`maven-jar-plugin` or shade plugin):

```xml
<manifest>
  <mainClass>com.example.Main</mainClass>
</manifest>
```

Gradle:

```groovy
application { mainClass = 'com.example.Main' }
jar { manifest { attributes 'Main-Class': 'com.example.Main' } }
```

Spring Boot apps: the class with `@SpringBootApplication` must contain the `main` method that calls `SpringApplication.run(...)`.

## Cause 5: a class you defined shadows `String`

If your project has its own class named `String`, `main(String[] args)` refers to it instead of `java.lang.String`, and the JVM does not accept it. Rename your class, or write `main(java.lang.String[] args)`.

## Cause 6: JavaFX application

The message's second line refers to JavaFX: a class that extends `javafx.application.Application` can be launched without `main`. If you meant to write a JavaFX app, extend `Application` and override `start(Stage)`, and make sure JavaFX is on the module path (see [JavaFX runtime components are missing](/java/java-error-javafx-runtime-components-are-missing/)).
