---
error: "Could not initialize class org.codehaus.groovy.runtime.InvokerHelper"
error_full: |
  FAILURE: Build failed with an exception.

  * What went wrong:
  Could not open cp_settings generic class cache for settings file '/app/android/settings.gradle'.
  > BUG! exception in phase 'semantic analysis' in source unit '_BuildScript_' Unsupported class file major version 61

  * What went wrong:
  Could not initialize class org.codehaus.groovy.runtime.InvokerHelper
  > Exception java.lang.NoClassDefFoundError: Could not initialize class org.codehaus.groovy.vmplugin.v7.Java7 [in thread "Daemon worker"]
cat: java
description: "The project's Gradle version is too old for the JDK it is running on. Gradle's embedded Groovy can't initialize on the newer Java, so even build script compilation fails."
tldr: "Upgrade the Gradle wrapper by editing `distributionUrl` in `gradle/wrapper/gradle-wrapper.properties` (e.g. `gradle-8.5-bin.zip` or newer for JDK 21, at least 7.3 for JDK 17), then run `./gradlew --version`. Or run the build with an older JDK by pointing `JAVA_HOME` (or Android Studio's Gradle JDK setting) at a JDK the old Gradle supports."
keywords: could not initialize class org.codehaus.groovy.runtime.invokerhelper gradle java version compatibility gradle-wrapper.properties distributionurl jdk 17 21 flutter android studio gradle jdk unsupported class file major version 61 65 noclassdeffounderror groovy java7
related: [java-unsupported-class-file-major-version, java-home-is-not-set, java-execution-failed-for-task-compilejava]
---
## What it means

Gradle runs on a JVM and compiles your `build.gradle` / `settings.gradle` with its embedded Groovy. Each Gradle release supports Java only up to a certain version. When an old Gradle (5.x or early 6.x) starts on a much newer JDK, Groovy's static initialization fails and you get `NoClassDefFoundError: Could not initialize class org.codehaus.groovy.runtime.InvokerHelper` (or `...reflection.ReflectionCache`, `...vmplugin.v7.Java7`). With later 6.x and 7.x releases the same mismatch shows up as `Unsupported class file major version 61` (Java 17) or `65` (Java 21).

It typically appears after installing a new JDK, after an Android Studio update (which bundles a newer JDK), or when opening an older Flutter or Android project.

Find out which versions are involved:

```bash
java -version                       # the JDK on PATH / JAVA_HOME
grep distributionUrl gradle/wrapper/gradle-wrapper.properties   # the project's Gradle
```

For Flutter, the wrapper lives at `android/gradle/wrapper/gradle-wrapper.properties`, and `flutter doctor -v` shows which Java Flutter uses.

Minimum Gradle versions for running on a given JDK (from Gradle's compatibility matrix):

| JDK | Gradle at least |
|-----|-----------------|
| 17  | 7.3 |
| 21  | 8.5 |
| 25  | 9.1 |

## Fix 1: upgrade the Gradle wrapper

Edit the wrapper properties directly (running `./gradlew wrapper` itself fails while the versions are incompatible):

```properties
# gradle/wrapper/gradle-wrapper.properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip
```

Then:

```bash
./gradlew --version
./gradlew build
```

Big jumps can surface deprecated build-script APIs; fix those or step up in smaller increments. On Android, the **Android Gradle Plugin** version (`com.android.tools.build:gradle` in `build.gradle`, or the `com.android.application` plugin version in `settings.gradle`) also has to be compatible with the new Gradle; Android Studio's *AGP Upgrade Assistant* (Tools menu) can update both together.

## Fix 2: run Gradle with an older JDK

If you can't upgrade the build right now, install a JDK the old Gradle supports (e.g. JDK 11 or 8 for Gradle 6.x) and use it just for this project:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
./gradlew build
```

On macOS: `export JAVA_HOME=$(/usr/libexec/java_home -v 11)`.

Or pin it for the project in `gradle.properties`:

```properties
org.gradle.java.home=/usr/lib/jvm/java-11-openjdk-amd64
```

**Android Studio / IntelliJ:** Settings → Build, Execution, Deployment → Build Tools → Gradle → *Gradle JDK*. Select an installed older JDK instead of the bundled one.

**Flutter:** point Flutter at a different JDK with `flutter config --jdk-dir <path-to-jdk>`.

## Fix 3: stop stale Gradle daemons

A daemon started with the old JDK can keep failing after you change settings:

```bash
./gradlew --stop
```

Then build again. If it still fails, delete the project's `.gradle` folder; the global cache in `~/.gradle/caches` can also be cleared if it was populated by a broken run.
