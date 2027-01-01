---
error: "java.net.SocketException: Connection reset"
error_full: |
  java.net.SocketException: Connection reset
      at java.base/sun.nio.ch.NioSocketImpl.implRead(NioSocketImpl.java:328)
      at java.base/sun.nio.ch.NioSocketImpl.read(NioSocketImpl.java:355)
      at java.base/java.net.Socket$SocketInputStream.read(Socket.java:964)
cat: java
description: "The other side (or something in between, like a load balancer or firewall) closed the TCP connection abruptly with a RST while your code was reading or writing. Most often it's a stale pooled connection, a TLS mismatch, or the server crashing or rejecting the request."
tldr: "If it happens on the first request after idle time: the pool reused a connection the server already closed; evict idle connections sooner than the server's keep-alive timeout and retry idempotent requests. If it happens during the TLS handshake: enable TLS 1.2+ / upgrade the JDK and debug with `-Djavax.net.debug=ssl:handshake`. For JDBC/HikariCP set `keepaliveTime` below the idle timeout of the DB, proxy or firewall, and `maxLifetime` below any hard connection limit."
keywords: java net socketexception connection reset by peer read write httpclient okhttp resttemplate hikaricp jdbc maxlifetime keep-alive idle timeout tls handshake load balancer rst spring
related: [java-sockettimeoutexception-read-timed-out, java-connectexception-connection-refused, java-pkix-path-building-failed]
---
## What it means

TCP has two ways to close a connection: a graceful FIN, or an immediate RST ("reset"). Java throws `SocketException: Connection reset` when it receives a RST while reading; `Connection reset by peer` or `Broken pipe` usually appear on writes. The connection *was* established (unlike [Connection refused](/java/java-connectexception-connection-refused/)), and then killed.

Where it happens in the stack trace tells you a lot:

- inside `SSLSocketImpl` / handshake classes - a TLS problem (Cause 2)
- reading a response from an HTTP client or JDBC driver, often after idle time - a stale connection (Cause 1)
- always on one specific request - the server rejects or crashes on it (Cause 3)

## Cause 1: stale keep-alive / pooled connection

HTTP clients and DB pools reuse connections. If the server, a load balancer or a NAT gateway dropped an idle connection (commonly after 60-350 seconds), the next request on it gets a reset. Typical sign: it fails occasionally, on the first call after a quiet period, and a retry works.

Fix: expire idle connections *before* the remote side does, and retry idempotent requests.

Apache HttpClient 5:

```java
CloseableHttpClient client = HttpClients.custom()
    .evictExpiredConnections()
    .evictIdleConnections(TimeValue.ofSeconds(30))
    .build();
```

OkHttp:

```java
OkHttpClient client = new OkHttpClient.Builder()
    .connectionPool(new ConnectionPool(5, 30, TimeUnit.SECONDS))
    .retryOnConnectionFailure(true)
    .build();
```

HikariCP (JDBC): `keepaliveTime` pings idle connections, so set it below the shortest idle timeout on the path (MySQL `wait_timeout`, a cloud proxy, a NAT gateway). Set `maxLifetime` a little shorter than any limit on a connection's total age, and longer than `keepaliveTime`. In milliseconds:

```properties
spring.datasource.hikari.max-lifetime=1500000
spring.datasource.hikari.keepalive-time=120000
```

## Cause 2: TLS handshake rejected

Servers that require TLS 1.2+ or modern ciphers may reset connections from old clients (Java 7/8 with old defaults). Debug the handshake:

```bash
java -Djavax.net.debug=ssl:handshake -jar app.jar
```

Fixes: upgrade to a current JDK update, or, on Java 7, enable TLS 1.2 explicitly with `-Dhttps.protocols=TLSv1.2` (for `HttpsURLConnection`; Java 8 already enables it). Don't list `TLSv1.3` on builds that lack it: Java rejects unknown protocol names with an exception. Also check you're not speaking plain HTTP to an HTTPS port or the reverse.

## Cause 3: the server rejected or crashed on the request

Check the **server's** logs for the same timestamp. Common reasons:

- request body or headers exceed a server limit
- the server process crashed or restarted (deploys, OOM kills)
- the server's own timeout hit while your client was still sending
- rate limiting or a WAF dropping the connection

Reproduce with curl to separate client from server issues:

```bash
curl -v https://api.example.com/endpoint
```

## Cause 4: firewall, proxy or VPN

Corporate proxies, security appliances and VPNs can inject resets. If it works from another network, configure the proxy for the JVM (`-Dhttps.proxyHost=... -Dhttps.proxyPort=...`) or ask the network team.

## Cause 5: your own code closed the socket

Closing an `InputStream`/`Response` in one thread while another thread still reads, or returning a connection to the pool before reading the whole response body, can cause resets on the next use. Always consume or close response bodies with try-with-resources.

## Retry carefully

A reset during a request means you don't know if the server processed it. Retry automatically only for idempotent requests (GET, PUT, DELETE) or when the API supports idempotency keys.
