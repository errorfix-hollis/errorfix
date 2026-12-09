---
error: "java.net.UnknownHostException"
error_full: |
  java.net.UnknownHostException: api.example.com
  	at java.base/sun.nio.ch.NioSocketImpl.connect(NioSocketImpl.java:567)
  	at java.base/java.net.Socket.connect(Socket.java:751)
  java.net.UnknownHostException: api.example.com: Name or service not known
  java.net.UnknownHostException: Unable to resolve host "api.example.com": No address associated with hostname
cat: java
description: "The JVM could not resolve the hostname to an IP address. The name is wrong, DNS is not working where the code runs, or the request must go through a proxy."
tldr: "Check the exact host in the message (no `https://`, no path, no spaces). Test resolution where the code runs: `getent hosts api.example.com` or `nslookup api.example.com`. Fix DNS in the container/VM, set proxy properties (`-Dhttps.proxyHost=... -Dhttps.proxyPort=...`) on corporate networks, and on Android add the INTERNET permission."
keywords: java.net.unknownhostexception unknown host exception name or service not known unable to resolve host no address associated with hostname dns java spring docker android proxy
related: [java-connectexception-connection-refused, java-sockettimeoutexception-read-timed-out, linux-temporary-failure-in-name-resolution]
---
## What it means

Before opening a socket, Java resolves the hostname via the operating system resolver. `UnknownHostException` means that lookup failed. Nothing reached the server, so this is a name/DNS problem, not a firewall or port problem (that would be `ConnectException` or a timeout).

The text after the colon is the name Java tried to resolve. Read it carefully.

## Cause 1: the hostname is malformed

If the message says `UnknownHostException: https` or `UnknownHostException: api.example.com/v1`, a full URL was passed where only a host is expected, or a config value has a typo, whitespace or quotes.

```java
// wrong: host must not contain scheme or path
new Socket("https://api.example.com", 443);

// right
new Socket("api.example.com", 443);
// or let URI parse it
URI uri = URI.create("https://api.example.com/v1");
String host = uri.getHost();
```

In Spring/properties files check for trailing spaces and unresolved placeholders such as `${API_HOST}` ending up as the literal host.

## Cause 2: DNS doesn't work where the code runs

Test from the same machine or container:

```bash
getent hosts api.example.com
nslookup api.example.com
docker exec -it myapp getent hosts api.example.com
```

- **Docker:** containers on a user-defined network resolve other services by service/container name only on that network. Using `localhost` or a name from another network fails. Check `docker network inspect`.
- **Docker DNS:** if no names resolve inside containers, set DNS servers in `/etc/docker/daemon.json` (`"dns": ["1.1.1.1", "8.8.8.8"]`) and restart Docker.
- **Kubernetes:** service names are `service.namespace.svc.cluster.local`; a short name only works in the same namespace.
- **VPN / internal names:** internal hostnames only resolve with the VPN connected or the right search domain.

## Cause 3: you're behind a proxy

On corporate networks the machine cannot resolve external names directly; traffic must go through an HTTP proxy. Java does not use the OS/browser proxy by default.

```bash
java -Dhttps.proxyHost=proxy.corp.local -Dhttps.proxyPort=8080 \
     -Dhttp.proxyHost=proxy.corp.local -Dhttp.proxyPort=8080 \
     -Dhttp.nonProxyHosts="localhost|*.corp.local" -jar app.jar
```

Or try `-Djava.net.useSystemProxies=true`. For Maven and Gradle, configure the proxy in `~/.m2/settings.xml` or `gradle.properties` (`systemProp.https.proxyHost=...`).

## Cause 4: Android

`Unable to resolve host "...": No address associated with hostname` on Android usually means no network on the device/emulator, or the app lacks the permission:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Restarting the emulator (or using a cold boot) fixes emulators that lost DNS.

## Cause 5: stale or cached DNS

The JVM caches lookups. If a host's address changed or a failure was cached, set the TTL in `$JAVA_HOME/conf/security/java.security`:

```
networkaddress.cache.ttl=30
networkaddress.cache.negative.ttl=10
```

Then restart the application.
