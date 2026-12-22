---
error: "java.sql.SQLException: No suitable driver found for jdbc"
error_full: |
  Exception in thread "main" java.sql.SQLException: No suitable driver found for jdbc:mysql://localhost:3306/shop
  	at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:708)
  	at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:230)
  	at Main.main(Main.java:8)
cat: java
description: "DriverManager asked every loaded JDBC driver whether it accepts your URL and none did: the driver JAR isn't on the runtime classpath, or the JDBC URL is malformed. Fixes for Maven, Gradle, fat JARs, Tomcat and URL typos."
tldr: "Add the driver as a runtime dependency (MySQL `com.mysql:mysql-connector-j`, PostgreSQL `org.postgresql:postgresql`) and check it is really on the classpath when the app runs. Check the URL format exactly: `jdbc:mysql://host:3306/db`, `jdbc:postgresql://host:5432/db`. With maven-shade, add the `ServicesResourceTransformer`. In Tomcat, put the driver JAR in `$CATALINA_HOME/lib` for container-managed DataSources."
keywords: java sql sqlexception no suitable driver found for jdbc mysql postgresql drivermanager getconnection classpath mysql-connector-j maven gradle shade tomcat jdbc url
related: [java-classnotfoundexception-com-mysql-cj-jdbc-driver, java-spring-failed-to-configure-a-datasource, java-noclassdeffounderror]
---
## What it means

`DriverManager.getConnection(url)` goes through every registered JDBC driver and asks it whether it handles `url`. Drivers register themselves automatically through the `META-INF/services/java.sql.Driver` file in their JAR (JDBC 4+), so `Class.forName(...)` is normally not needed.

`No suitable driver` therefore means one of two things:

1. **No driver for that database is loaded**, or
2. **The URL doesn't match** the prefix the driver accepts, so it refuses it.

The URL in the message is exactly what your code passed; read it carefully first.

## Cause 1: the URL is malformed

Each driver only accepts its own prefix. Typical mistakes:

```
jdbc:mysql//localhost:3306/shop      # missing ':' after mysql
mysql://localhost:3306/shop          # missing 'jdbc:'
jdbc:postgres://localhost/shop       # must be 'postgresql'
" jdbc:mysql://localhost:3306/shop "  # spaces copied into a config value
```

### Fix 1

Correct formats:

```
jdbc:mysql://localhost:3306/shop
jdbc:mariadb://localhost:3306/shop
jdbc:postgresql://localhost:5432/shop
jdbc:sqlserver://localhost:1433;databaseName=shop
jdbc:sqlite:/path/to/app.db
```

Trim values read from properties or environment variables: `url.trim()`.

## Cause 2: the driver JAR is not on the runtime classpath

Compiling works because your code only uses `java.sql` interfaces; the driver is needed at runtime.

### Fix 2: Maven

```xml
<dependency>
  <groupId>com.mysql</groupId>
  <artifactId>mysql-connector-j</artifactId>
  <version>REPLACE_WITH_CURRENT</version>
  <scope>runtime</scope>
</dependency>
```

For PostgreSQL use `org.postgresql:postgresql`. Don't use `provided` or `test` scope unless the server supplies the driver.

### Fix 2: Gradle

```groovy
dependencies {
    runtimeOnly 'com.mysql:mysql-connector-j:REPLACE_WITH_CURRENT'
}
```

### Fix 2: plain `java` command

```bash
java -cp "app.jar:lib/mysql-connector-j.jar" com.example.Main      # Windows: use ; instead of :
```

Note that `java -jar app.jar` **ignores** `-cp`; the classpath must come from the JAR manifest's `Class-Path` or be bundled in a fat JAR.

## Cause 3: fat JAR lost the service file

When several JARs are merged into one with the Maven Shade plugin, each driver's `META-INF/services/java.sql.Driver` file can overwrite the others, so drivers stop registering.

### Fix 3

Merge the service files:

```xml
<configuration>
  <transformers>
    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
  </transformers>
</configuration>
```

For the Gradle Shadow plugin, add `mergeServiceFiles()` to the `shadowJar` task. As a quick workaround you can also load the driver class explicitly before connecting:

```java
Class.forName("com.mysql.cj.jdbc.Driver");
```

## Cause 4: Tomcat or another application server

Tomcat's `DriverManager` is loaded by the server's class loader, and drivers in your app's `WEB-INF/lib` are not always visible to it, especially for DataSources defined in `context.xml`.

### Fix 4

Copy the driver JAR to `$CATALINA_HOME/lib` and restart Tomcat. For connections you open from your own code, calling `Class.forName(...)` with the driver class from the webapp also works.

## Cause 5: Spring Boot

Spring Boot reports a missing driver differently (`Failed to determine a suitable driver class`). If you see `No suitable driver` in a Spring app, the `spring.datasource.url` value is usually malformed; check it for typos and spaces.
