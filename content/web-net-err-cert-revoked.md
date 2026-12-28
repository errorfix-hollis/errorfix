---
error: "NET::ERR_CERT_REVOKED"
error_full: |
  Your connection is not private
  Attackers might be trying to steal your information from example.com (for example, passwords, messages, or credit cards).
  NET::ERR_CERT_REVOKED
cat: web
description: "Chrome refuses the site because its TLS certificate was revoked by the CA. Old Chrome versions on macOS also showed it for certificates that break Apple's rules. Site owners must reissue the certificate; here is how."
tldr: "Site owner: issue a new certificate and reload the server (`sudo certbot certonly --force-renewal -d example.com` then `sudo systemctl reload nginx`). On macOS with an old Chrome and a self-made dev cert, update Chrome and regenerate the cert with a subjectAltName, `extendedKeyUsage = serverAuth` and validity of 825 days or less (or use mkcert). Visitors can't bypass this in Chrome."
keywords: net err_cert_revoked chrome your connection is not private certificate revoked ocsp crl lets encrypt revocation certbot force-renewal macos 825 days self-signed mkcert
related: [web-net-err-cert-authority-invalid, web-net-err-cert-date-invalid, web-err-cert-common-name-invalid]
---
## What it means

The browser got a certificate it considers revoked. Chrome does not offer the "Proceed anyway" link for this error, so neither you nor your visitors can click through.

There are two very different situations:

1. **The CA really revoked the certificate.** CAs revoke certificates when the private key may have leaked, when they find a mis-issuance, or when the owner asks for it.
2. **An old Chrome on macOS with a self-signed or internal certificate.** macOS enforces extra rules for TLS server certificates, such as a maximum validity. Old Chrome versions used the macOS verifier and could show `NET::ERR_CERT_REVOKED` when a certificate failed them even though nobody revoked it. Chrome has since moved to its own certificate verifier (rolled out on macOS in Chrome 105 to 108), so update Chrome first.

## Check what the certificate is

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

If the issuer is a public CA (Let's Encrypt, DigiCert, Sectigo...), it's case 1. If it's your own CA or self-signed and you're on a Mac with an old Chrome, it's probably case 2.

## Fix 1: reissue a revoked public certificate (site owner)

A revoked certificate can't be "un-revoked"; you need a new one. With Certbot:

```bash
sudo certbot certonly --force-renewal -d example.com -d www.example.com
sudo systemctl reload nginx     # or apache2 / your server
```

`--force-renewal` is needed because Certbot otherwise skips certificates that aren't close to expiry. If the revocation was due to a key compromise, generate a new private key too (Certbot creates a new key on renewal by default unless `--reuse-key` was set).

For a commercial CA, request a reissue in their dashboard, then install the new certificate and full chain. Check the result:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -serial -dates
```

The serial number should differ from the revoked one. Also make sure every server behind the load balancer / CDN got the new certificate.

## Fix 2: macOS and self-made development certificates

Apple's requirements for TLS server certificates trusted on macOS include:

- the hostname must be in the **subjectAltName** (the Common Name alone is not accepted),
- an **extendedKeyUsage** containing `serverAuth`,
- a validity period of **825 days or less**,
- RSA keys of at least 2048 bits and a SHA-2 signature.

Generate a compliant self-signed certificate:

```bash
openssl req -x509 -newkey rsa:2048 -sha256 -days 365 -nodes \
  -keyout dev.key -out dev.crt -subj "/CN=myapp.test" \
  -addext "subjectAltName=DNS:myapp.test,DNS:localhost,IP:127.0.0.1" \
  -addext "extendedKeyUsage=serverAuth"
```

(`-addext` needs OpenSSL 1.1.1 or newer; the macOS system LibreSSL may differ, so use Homebrew OpenSSL if it complains.)

Easier: use [mkcert](https://github.com/FiloSottile/mkcert), which creates a local CA and compliant certificates:

```bash
mkcert -install
mkcert myapp.test localhost 127.0.0.1
```

## Visitors: what you can do

If a public site shows this, the owner must fix it. You can only wait, or contact them. Don't try to work around it by disabling certificate checks.

One exception: TLS-inspecting antivirus or corporate proxies replace site certificates with their own. If many unrelated sites show certificate errors at once, check that software, and test from another network.
