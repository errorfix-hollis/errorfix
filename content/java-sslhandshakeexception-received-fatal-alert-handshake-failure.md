---
error: "javax.net.ssl.SSLHandshakeException: Received fatal alert: handshake_failure"
error_full: |
  javax.net.ssl.SSLHandshakeException: Received fatal alert: handshake_failure
  	at java.base/sun.security.ssl.Alert.createSSLException(Alert.java:131)
  	at java.base/sun.security.ssl.Alert.createSSLException(Alert.java:117)
  	at java.base/sun.security.ssl.TransportContext.fatal(TransportContext.java:365)
cat: java
description: "The server rejected the TLS handshake: no shared protocol or cipher suite, a client certificate is required, or SNI is missing. Turn on handshake debugging to see which, then fix the JVM or server config."
tldr: "Run with `-Djavax.net.debug=ssl:handshake` to see what failed. Usual fixes: upgrade the JDK (old Java 8 builds lack TLS 1.3 / modern ciphers), allow the protocol with `-Djdk.tls.client.protocols=TLSv1.2`, provide the client certificate keystore for mutual TLS, or check `jdk.tls.disabledAlgorithms` in `java.security`."
keywords: java javax.net.ssl.sslhandshakeexception received fatal alert handshake_failure tls cipher suites protocol version client certificate mutual tls sni java 8 javax.net.debug jdk.tls.client.protocols
related: [java-pkix-path-building-failed, java-socketexception-connection-reset, web-err-ssl-version-or-cipher-mismatch]
---
## What it means

During the TLS handshake the *server* sent a `handshake_failure` alert and closed the connection. Unlike `PKIX path building failed` (the client didn't trust the server's certificate), this means the server couldn't agree on terms with your Java client. Newer JDKs print the alert name twice: `(handshake_failure) Received fatal alert: handshake_failure`.

First see what's going on. Run the app with:

```bash
java -Djavax.net.debug=ssl:handshake -jar app.jar
```

Look at the `ClientHello` (protocols and cipher suites Java offered) and whether the server sent a `CertificateRequest`. Compare with what the server supports:

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com -tls1_2
openssl s_client -connect api.example.com:443 -servername api.example.com -tls1_3
nmap --script ssl-enum-ciphers -p 443 api.example.com
```

## Cause 1: no common protocol or cipher suite

Old JVMs (early Java 8, Java 7) offer old protocols and ciphers; modern servers accept only TLS 1.2/1.3 with ECDHE + AES-GCM or ChaCha20. Older Java 8 builds also lack TLS 1.3 entirely.

Fix: upgrade to a current JDK (17 or 21) or at least the latest Java 8 update. Check what you run:

```bash
java -version
```

If the JVM supports the protocol but doesn't enable it by default, set it explicitly:

```bash
java -Djdk.tls.client.protocols=TLSv1.2,TLSv1.3 -jar app.jar
```

Leave out `TLSv1.3` on old builds that don't support it, because an unknown name makes every TLS connection fail. A pure version mismatch often shows up as `Received fatal alert: protocol_version` instead.

For `HttpsURLConnection` the property `https.protocols` is also honored.

The opposite also happens: a legacy server that only speaks TLS 1.0/1.1 or old ciphers, which modern JDKs disable in `jdk.tls.disabledAlgorithms` (in `$JAVA_HOME/conf/security/java.security`, or `jre/lib/security/java.security` on Java 8). The right fix is upgrading the server. Re-enabling weak protocols in `java.security` works but weakens security.

## Cause 2: the server requires a client certificate (mutual TLS)

If the debug output shows the server requested a certificate and Java sent none, you need a keystore with your client certificate and private key (with TLS 1.3 the alert is usually `certificate_required`):

```bash
java -Djavax.net.ssl.keyStore=/path/client.p12 \
     -Djavax.net.ssl.keyStorePassword=changeit \
     -Djavax.net.ssl.keyStoreType=PKCS12 \
     -jar app.jar
```

Create the PKCS12 file from PEM files:

```bash
openssl pkcs12 -export -in client.crt -inkey client.key -out client.p12 -name client
```

## Cause 3: SNI not sent

Servers hosting many domains (CDNs, load balancers) often fail the handshake if the client doesn't send the hostname (SNI). Java sends SNI automatically when you connect by hostname. It does not when you connect by IP address, or when a custom `SSLSocketFactory` creates sockets without the host. Connect using the DNS name. If you previously set `-Djsse.enableSNIExtension=false`, remove it.

## Cause 4: crypto restrictions on very old Java 8

Java 8 builds before 8u161 shipped with limited-strength crypto policy, so AES-256 suites were unavailable. Upgrade the JDK; installing the old "JCE Unlimited Strength" policy files is only needed on those outdated builds.

## Cause 5: a proxy or TLS inspection box in the middle

Corporate proxies that intercept TLS may reject your client's handshake. Compare by running the same `openssl s_client` from the same machine, and check `https.proxyHost` / `HTTPS_PROXY` settings.
