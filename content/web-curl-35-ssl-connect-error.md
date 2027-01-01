---
error: "curl: (35) SSL connect error"
error_full: |
  curl: (35) OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to example.com:443
  curl: (35) error:0A00010B:SSL routines::wrong version number
  curl: (35) schannel: next InitializeSecurityContext failed: Unknown error (0x80092012) - The revocation function was unable to check revocation for the certificate.
cat: web
description: "curl exit code 35 means the TLS handshake failed before any HTTP was exchanged. The detail after the code tells you why: a plain HTTP port, a proxy or firewall cutting the connection, TLS version mismatch, or Windows revocation checks."
tldr: "Run `curl -v https://host/` and read the line after `(35)`. `wrong version number` = you're talking HTTPS to a plain-HTTP port (use `http://` or the right port). `SSL_ERROR_SYSCALL` / `unexpected eof` = the connection was cut (firewall, proxy, wrong SNI, server down); test with `openssl s_client -connect host:443 -servername host`. Windows schannel revocation errors: add `--ssl-no-revoke`. Version problems: try `--tls-max 1.2`."
keywords: curl 35 ssl connect error ssl_error_syscall wrong version number unexpected eof while reading schannel initializesecuritycontext 0x80092012 ssl-no-revoke tls handshake openssl s_client tlsv1.2 proxy
related: [web-curl-60-ssl-certificate-problem, web-err-ssl-protocol-error, web-ssl-error-rx-record-too-long]
---
## What it means

Error 35 (`CURLE_SSL_CONNECT_ERROR`) is a failure during the TLS handshake. The TCP connection worked, but curl and the server never agreed on an encrypted session. Certificate *validation* failures usually show as error 60 instead. The message after `(35)` comes from the TLS library (OpenSSL, Schannel on Windows, Secure Transport/LibreSSL on macOS) and points to the cause.

Get the details:

```bash
curl -v https://example.com/
openssl s_client -connect example.com:443 -servername example.com
```

## Cause 1: `wrong version number` (HTTPS to an HTTP port)

```
curl: (35) error:0A00010B:SSL routines::wrong version number
```

The server answered with plain HTTP, which OpenSSL can't parse as TLS. Typical cases:

- `https://localhost:8080` when the app serves plain HTTP on 8080: use `http://`
- port 80 with `https://`, or a custom port that isn't TLS
- an `https_proxy` value written as `https://proxy:3128` for a proxy that only speaks HTTP: use `http://proxy:3128`

```bash
curl http://localhost:8080/
```

## Cause 2: `SSL_ERROR_SYSCALL` or `unexpected eof while reading`

The connection was closed mid-handshake. Common reasons:

- a firewall, corporate proxy or DPI box blocking or resetting TLS to that host
- the server requires SNI and you connected by IP: use the hostname, or `--resolve example.com:443:1.2.3.4` to force an IP while keeping the name
- a load balancer with no certificate configured for that hostname
- the backend is down or overloaded behind the TLS terminator

Compare from another network, and check with `openssl s_client` as above: if it also closes immediately, the problem is on the network or server side, not in curl.

## Cause 3: TLS version or cipher mismatch

Very old servers only offer TLS 1.0/1.1, which modern OpenSSL builds refuse by default; very new client builds can also refuse weak ciphers. The verbose output shows the attempted version. `--tlsv1.2` sets the *minimum* version and `--tls-max` the maximum, so narrow it down like this:

```bash
curl -v --tls-max 1.2 https://example.com/     # works? the server or a middlebox mishandles TLS 1.3
curl -v --tlsv1.3 https://example.com/         # TLS 1.3 only
# test only: allow TLS 1.0/1.1 on an OpenSSL 3 build
curl -v --tlsv1.0 --ciphers DEFAULT@SECLEVEL=0 https://example.com/
```

If only legacy TLS works, the real fix is upgrading the server's TLS configuration.

## Cause 4: Windows schannel revocation check

curl on Windows uses Schannel and checks certificate revocation. Behind proxies that block CRL/OCSP endpoints you get `0x80092012` ("unable to check revocation") or `0x80092013`. Test with:

```bash
curl --ssl-no-revoke https://example.com/
```

For git on Windows the equivalent setting is `git config --global http.schannelCheckRevoke false`. Prefer fixing proxy access to the revocation endpoints.

## Cause 5: client certificate required (mTLS)

If the server demands a client certificate, a TLS 1.2 handshake fails without one (`alert handshake failure`). With TLS 1.3 you usually get error 56 with `alert certificate required`, and nginx answers with an HTTP 400 page instead. Provide the certificate:

```bash
curl --cert client.crt --key client.key https://api.example.com/
```

## Cause 6: outdated curl/OpenSSL

Old curl builds (common on old distros and Docker base images) may lack TLS 1.3 or current ciphers. Check `curl -V` and update the package or base image.
