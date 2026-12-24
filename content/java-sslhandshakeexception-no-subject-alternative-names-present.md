---
error: "javax.net.ssl.SSLHandshakeException: No subject alternative names present"
error_full: |
  javax.net.ssl.SSLHandshakeException: No subject alternative names present
  	at java.base/sun.security.ssl.Alert.createSSLException(Alert.java:131)
  	...
  Caused by: java.security.cert.CertificateException: No subject alternative names present
  	at java.base/sun.security.util.HostnameChecker.matchIP(HostnameChecker.java:...)
cat: java
description: "Java checked the server certificate against the host you connected to and found no Subject Alternative Name that matches. Usually you connect by IP address to a certificate issued for a hostname. Connect by the right name or reissue the certificate with a SAN."
tldr: "Connect using the hostname the certificate was issued for (`https://api.example.com`, not `https://10.0.0.5`). If you must use an IP or internal name, reissue the cert with a SAN: `openssl req ... -addext \"subjectAltName=DNS:myhost,IP:10.0.0.5\"` or `keytool -genkeypair ... -ext SAN=dns:myhost,ip:10.0.0.5`. Don't disable hostname verification outside a local test."
keywords: java sslhandshakeexception no subject alternative names present certificateexception san ip address hostname verification keytool ext san openssl subjectaltname spring resttemplate
related: [java-pkix-path-building-failed, java-sslhandshakeexception-received-fatal-alert-handshake-failure, web-err-cert-common-name-invalid]
---
## What it means

After the TLS handshake, Java verifies that the certificate belongs to the host in your URL. It looks only at the certificate's **Subject Alternative Name (SAN)** extension for IP addresses (the old Common Name is not accepted for IPs).

Two related messages:

- `No subject alternative names present`: the certificate has **no SAN at all**, and you connected by IP address. (For hostnames Java can still fall back to the CN; for IPs it never does.)
- `No subject alternative names matching IP address 10.0.0.5 found` / `No subject alternative DNS name matching host found`: the cert has SANs, but none match what you typed.

See what the server actually presents:

```bash
openssl s_client -connect 10.0.0.5:443 -servername myhost </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName
```

## Fix 1: use the name the certificate was issued for

The most common cause is a URL like `https://10.0.0.5:8443/` while the cert is for `api.internal.example.com`. Use that hostname. If DNS doesn't resolve it, add it to `/etc/hosts` (or DNS) rather than switching to the IP:

```text
10.0.0.5  api.internal.example.com
```

## Fix 2: reissue the certificate with SAN entries

Self-signed certificate with OpenSSL (1.1.1 or newer):

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt \
  -subj "/CN=myhost" \
  -addext "subjectAltName=DNS:myhost,DNS:localhost,IP:10.0.0.5,IP:127.0.0.1"
```

Java keystore with keytool:

```bash
keytool -genkeypair -alias server -keyalg RSA -keysize 2048 -validity 365 \
  -keystore server.p12 -storetype PKCS12 \
  -dname "CN=myhost" \
  -ext SAN=dns:myhost,dns:localhost,ip:10.0.0.5,ip:127.0.0.1
```

For an internal CA, put the SANs in the CSR and make sure the CA copies the extension into the signed certificate. Then make clients trust the new cert (see [PKIX path building failed](/java/java-pkix-path-building-failed/)).

## Fix 3: localhost in development

Spring Boot or Tomcat with a cert made for a hostname, called from a test as `https://127.0.0.1`: either call `https://localhost` and include `DNS:localhost` in the cert, or include `IP:127.0.0.1`. Both entries in the commands above cover this.

## Fix 4: HttpsURLConnection and the IP-literal case

Connecting with an IP literal skips SNI, so a server hosting several sites may return its *default* certificate instead of the one you expected. That cert may have no SAN for your IP. Connecting by hostname also fixes this.

## What not to do

Replacing the `HostnameVerifier` with one that always returns `true` (or a trust-all `TrustManager`) makes the error go away but allows any man-in-the-middle to impersonate the server. Only consider it for a throwaway local test, never in shipped code.
