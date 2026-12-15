---
error: "nginx: [emerg] SSL_CTX_use_PrivateKey failed (SSL: key values mismatch)"
error_full: |
  nginx: [emerg] SSL_CTX_use_PrivateKey("/etc/nginx/ssl/example.com.key") failed (SSL: error:05800074:x509 certificate routines::key values mismatch)
  nginx: configuration file /etc/nginx/nginx.conf test failed
cat: web
description: "The private key in `ssl_certificate_key` does not belong to the first certificate in `ssl_certificate`. Either the wrong key file is configured, or the certificate bundle has the intermediate certificate before your server certificate."
tldr: "Compare the public keys: `openssl x509 -in cert.pem -noout -pubkey | openssl sha256` and `openssl pkey -in key.pem -pubout | openssl sha256`. If they differ, use the matching key (the one used for the CSR). If the bundle is in the wrong order, rebuild it server cert first: `cat example.com.crt intermediate.crt > fullchain.crt`. Then `sudo nginx -t && sudo systemctl reload nginx`."
keywords: nginx emerg ssl_ctx_use_privatekey failed key values mismatch x509 certificate routines 05800074 0b080074 x509_check_private_key fullchain order private key does not match certificate openssl modulus
related: [web-nginx-no-ssl-certificate-is-defined, web-err-ssl-protocol-error, web-net-err-cert-authority-invalid]
---
## What it means

A certificate contains a public key; the matching private key must be configured next to it. When nginx loads `ssl_certificate` it uses the **first** certificate in that file as the server certificate and checks it against `ssl_certificate_key`. If the key pair doesn't match, it refuses to start.

Older OpenSSL versions print the same error as `error:0B080074:x509 certificate routines:X509_check_private_key:key values mismatch`.

## Step 1: check whether the key matches

Compare a hash of the public key from each file (works for RSA and ECDSA keys):

```bash
openssl x509 -in /etc/nginx/ssl/example.com.crt -noout -pubkey | openssl sha256
openssl pkey -in /etc/nginx/ssl/example.com.key -pubout | openssl sha256
```

If the two hashes are identical, the key matches the first certificate in the file. If not, continue below.

See which certificate is first in the file:

```bash
openssl x509 -in /etc/nginx/ssl/example.com.crt -noout -subject -issuer
```

The subject should be your domain (`CN = example.com`), not the CA's intermediate (`CN = R11`, `Sectigo RSA Domain Validation...`, etc.).

## Cause 1: the bundle is in the wrong order

When a CA sends a server certificate and an intermediate/CA bundle separately, they must be concatenated **server certificate first**:

```bash
cat example.com.crt intermediate.crt > fullchain.crt
```

```nginx
ssl_certificate     /etc/nginx/ssl/fullchain.crt;
ssl_certificate_key /etc/nginx/ssl/example.com.key;
```

Reversing the order (`cat intermediate.crt example.com.crt`) produces exactly this error, because nginx then compares your key with the intermediate's public key.

Also make sure each certificate block ends with a newline; if `-----END CERTIFICATE----------BEGIN CERTIFICATE-----` ends up on one line, fix it with a text editor.

## Cause 2: the wrong private key

Common ways this happens:

- A new CSR (and key) was generated for the renewal, but the old key is still configured.
- Several sites share a directory and the paths point at another domain's key.
- The certificate was reissued in the CA's dashboard with a different CSR.

Find the right key by hashing each candidate:

```bash
for k in /etc/nginx/ssl/*.key; do
  echo "$k $(openssl pkey -in "$k" -pubout 2>/dev/null | openssl sha256)"
done
```

If no key matches, you no longer have it. Generate a new key and CSR and have the certificate reissued:

```bash
openssl req -new -newkey rsa:2048 -nodes \
  -keyout example.com.key -out example.com.csr -subj "/CN=example.com"
```

## Cause 3: Let's Encrypt files mixed up

With Certbot, always pair files from the same `live` directory:

```nginx
ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

Don't point at files under `archive/` with different numbers (`cert3.pem` with `privkey2.pem`); `live/` always links to the matching current pair. Using `chain.pem` as `ssl_certificate` also fails, because it only contains the intermediate.

## Apply and test

```bash
sudo nginx -t
sudo systemctl reload nginx
openssl s_client -connect example.com:443 -servername example.com </dev/null | head -20
```
