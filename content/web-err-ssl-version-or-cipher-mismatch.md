---
error: "ERR_SSL_VERSION_OR_CIPHER_MISMATCH"
error_full: |
  This site can't provide a secure connection
  example.com uses an unsupported protocol.
  ERR_SSL_VERSION_OR_CIPHER_MISMATCH
cat: web
description: "The browser and the server couldn't agree on a TLS version or cipher suite, so the handshake failed. Usually the server only offers old TLS 1.0/1.1 or weak ciphers, has no certificate configured for that hostname, or a CDN hasn't issued the certificate yet."
tldr: "Test the server: `openssl s_client -connect example.com:443 -servername example.com`. On the server, enable TLS 1.2 and 1.3 (nginx: `ssl_protocols TLSv1.2 TLSv1.3;`), make sure a certificate is configured for that exact hostname, and on Cloudflare wait for the edge certificate to become Active. As a visitor, update the browser and disable antivirus HTTPS scanning."
keywords: err_ssl_version_or_cipher_mismatch unsupported protocol chrome edge tls 1.0 1.1 1.2 1.3 cipher suite ssl_protocols ssl_ciphers nginx apache cloudflare certificate sni openssl s_client
related: [web-err-ssl-protocol-error, web-err-cert-common-name-invalid, web-nginx-no-ssl-certificate-is-defined]
---
## What it means

During the TLS handshake the browser sends the protocol versions and cipher suites it accepts; the server must pick one it also supports. Chrome and Edge show `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` ("uses an unsupported protocol") when there is no overlap, or when the server aborts the handshake in a way that looks like it. Modern browsers no longer accept TLS 1.0 and 1.1 at all, so a server stuck on those fails here. Firefox shows similar errors as `SSL_ERROR_NO_CYPHER_OVERLAP` or `SSL_ERROR_UNSUPPORTED_VERSION`.

## Diagnose from the command line

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

Look at the line with the protocol and cipher (`New, TLSv1.3, Cipher is ...`; `Cipher is (NONE)` means no agreement), and whether a certificate chain is printed. To test specific versions:

```bash
openssl s_client -connect example.com:443 -servername example.com -tls1_2 </dev/null
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null
```

If both fail, the server does not support any version modern browsers use. For a complete report of a public site, online tests such as SSL Labs list every protocol and cipher.

## Cause 1: server only allows TLS 1.0/1.1 or old ciphers

nginx:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
```

Apache (`mod_ssl`):

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
```

Remove custom `ssl_ciphers`/`SSLCipherSuite` strings copied from old guides that list only RC4, 3DES or other legacy ciphers; the defaults of a current OpenSSL are fine, or use a generator such as Mozilla's SSL Configuration Generator. Then test and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Very old server software (OpenSSL 0.9.8/1.0.0, old Java, old IIS) may not support TLS 1.2 at all and needs upgrading, or a reverse proxy in front of it.

## Cause 2: no certificate for this hostname

If the server has no certificate (or no matching virtual host) for the name you requested, it may have nothing to negotiate with and the browser reports this error. Check that a `server` block with `listen 443 ssl`, the right `server_name` and `ssl_certificate` / `ssl_certificate_key` exists for this hostname. (If nginx has another HTTPS site on the same address, it answers with that site's certificate and the browser shows `ERR_CERT_COMMON_NAME_INVALID` instead.) The `-servername` option in the openssl test above exercises SNI the same way the browser does.

## Cause 3: Cloudflare or another CDN hasn't issued the edge certificate

Right after adding a domain or subdomain, the CDN's certificate may still be pending. In Cloudflare, check SSL/TLS > Edge Certificates: the status should be Active. The free Universal certificate covers the apex and first-level subdomains (`example.com`, `www.example.com`), but not deeper names such as `a.b.example.com`, which then fail with this error until you add a certificate covering them.

## Cause 4: something between you and the server

Antivirus "HTTPS scanning", corporate TLS-inspection proxies and old VPN clients can break handshakes. Test from another network or device. If it only fails on one machine, disable HTTPS scanning in the antivirus, update the browser, and check the OS date and time.

## Cause 5: wrong port or a non-TLS service

Connecting with `https://` to a port that doesn't speak TLS usually gives [ERR_SSL_PROTOCOL_ERROR](/web/web-err-ssl-protocol-error/) instead. Make sure 443 (or your custom port) is actually the TLS listener.
