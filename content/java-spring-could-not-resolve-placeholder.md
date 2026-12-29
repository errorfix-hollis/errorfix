---
error: "Could not resolve placeholder in value"
error_full: |
  org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'apiClient': Injection of autowired dependencies failed
  Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'api.key' in value "${api.key}"
cat: java
description: "A @Value(\"${...}\") or ${...} placeholder refers to a property that isn't defined in any property source Spring loaded. Define it, fix the name or active profile, or give it a default."
tldr: "Add the property to `application.properties`/`application.yml` (`api.key=...`) or set it as an environment variable (`API_KEY=...`). Check the file is in `src/main/resources` and the right profile is active (`--spring.profiles.active=dev`). For optional values use a default: `@Value(\"${api.key:}\")` or `@Value(\"${api.key:default}\")`."
keywords: spring could not resolve placeholder in value @Value illegalargumentexception application.properties application.yml profile environment variable default value placeholderresolutionexception spring boot test
related: [java-failed-to-load-applicationcontext, java-spring-field-required-a-bean-of-type-that-could-not-be-found, java-spring-failed-to-configure-a-datasource]
---
## What it means

When Spring creates a bean with `@Value("${api.key}")` (or a `${...}` in XML, `@PropertySource` or another property), it looks the key up in the `Environment`: application properties/YAML, profile-specific files, environment variables, system properties and command-line args. If none has it and there's no default, startup fails with this error. The name in quotes is the missing key.

Spring Framework 6.2 and later report it as a `PlaceholderResolutionException` (a subclass of `IllegalArgumentException`); the cause is the same.

## Cause 1: the property isn't defined

```properties
# src/main/resources/application.properties
api.key=abc123
```

```yaml
# or application.yml
api:
  key: abc123
```

Common slip-ups:

- the file is in the wrong folder (`src/main/java`, project root) instead of `src/main/resources`,
- YAML indentation puts the key under a different parent (validate with the [YAML validator](/tools/yaml-validator/)),
- typos: `api.Key` vs `api.key`, `app-name` vs `appName` in `@Value` (`@Value` matching is stricter than `@ConfigurationProperties` binding).

## Cause 2: it's only in a profile file

If the key is only in `application-dev.yml`, it's missing whenever `dev` isn't active. Check the startup log line `The following 1 profile is active: "..."` and activate the profile:

```bash
java -jar app.jar --spring.profiles.active=dev
SPRING_PROFILES_ACTIVE=dev ./mvnw spring-boot:run
```

Or move shared keys to `application.yml`.

## Cause 3: expected from an environment variable

Spring Boot maps env vars with relaxed binding: `API_KEY` satisfies `api.key`, `SPRING_DATASOURCE_URL` satisfies `spring.datasource.url`. Make sure the variable is actually present in the process (Docker `environment:`, Kubernetes `env:`, IDE run configuration). A `.env` file is **not** read by Spring Boot by itself.

A common pattern is a placeholder with an env var inside the properties file:

```properties
api.key=${API_KEY}
```

This fails if `API_KEY` isn't set. Give it a default: `api.key=${API_KEY:}`.

## Cause 4: tests

`@SpringBootTest` loads `src/test/resources/application.properties` instead of the main one if that file exists, so keys only in main are missing. Add them there, or set them per test:

```java
@SpringBootTest(properties = "api.key=test")
// or
@TestPropertySource(properties = "api.key=test")
```

Slice tests and plain unit tests don't load properties at all; pass values via constructors instead.

## Fix: defaults for optional values

```java
@Value("${api.key:}")               // empty string if missing
private String apiKey;

@Value("${api.timeout:5000}")       // default 5000
private int timeout;
```

For groups of settings prefer type-safe binding:

```java
@ConfigurationProperties(prefix = "api")
public record ApiProperties(String key, int timeout) {}
```

and enable it with `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties(ApiProperties.class)`.

## Cause 5: custom property files

`@PropertySource("classpath:custom.properties")` only works for files on the classpath, and doesn't support YAML out of the box. For external files use `spring.config.import=optional:file:./custom.properties` in application.properties.
