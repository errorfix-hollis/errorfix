---
error: "SSL: error:0480006C:PEM routines::no start line"
error_full: |
  nginx: [emerg] cannot load certificate "/etc/ssl/example.crt": PEM_read_bio_X509_AUX() failed (SSL: error:0480006C:PEM routines::no start line:Expecting: TRUSTED CERTIFICATE)
  Error: error:0480006C:PEM routines::no start line
  code: 'ERR_OSSL_PEM_NO_START_LINE'
cat: web
description: "OpenSSL opened the file but found no matching -----BEGIN ...----- line. The file is in DER format, is the wrong file, or is damaged. Convert it with openssl or point the setting to the right file."
tldr: "Run `head -1 file.crt`. It should be `-----BEGIN CERTIFICATE-----`. If you see binary data, convert it: `openssl x509 -inform DER -in file.crt -out file.pem`. If it says `PRIVATE KEY` or `PKCS7`, you've used the wrong file for the certificate setting."
keywords: openssl pem routines no start line expecting trusted certificate 0480006C err_ossl_pem_no_start_line pem_read_bio_x509_aux nginx cannot load certificate node der p7b
related: [web-nginx-ssl-ctx-use-privatekey-failed-key-values-mismatch, web-nginx-no-ssl-certificate-is-defined, web-curl-60-ssl-certificate-problem]
---
## What it means

PEM files are text and start with a line such as `-----BEGIN CERTIFICATE-----`. OpenSSL read the whole file without finding the one it needs. `Expecting:` tells you which kind it was looking for. (`TRUSTED CERTIFICATE` in nginx's message is normal; an ordinary `CERTIFICATE` is accepted.)

Look at the file:

```bash
head -1 example.crt
file example.crt
```

| First line | Meaning |
|---|---|
| `-----BEGIN CERTIFICATE-----` | right type; see Causes 3 and 4 |
| `-----BEGIN PRIVATE KEY-----` | this is the key, not the certificate |
| `-----BEGIN PKCS7-----` | a certificate bundle (`.p7b`), see Cause 1 |
| `-----BEGIN CERTIFICATE REQUEST-----` | a CSR; you need the certificate your CA sent back |
| unreadable characters | binary DER or PKCS#12, see Cause 1 |
| nothing | the file is empty |

Readable text above the BEGIN line, such as `Bag Attributes`, is harmless.

## Cause 1: the certificate is in another format

The file extension doesn't tell you the format: a `.crt` or `.cer` file can be text or binary.

```bash
# DER certificate to PEM
openssl x509 -inform DER -in example.cer -out example.pem

# DER private key to PEM
openssl pkey -inform DER -in example.key -out key.pem

# .p7b bundle to PEM
openssl pkcs7 -print_certs -in example.p7b -out example.pem

# .p12 / .pfx to PEM certificate and key
openssl pkcs12 -in example.p12 -nokeys -out example.pem
openssl pkcs12 -in example.p12 -nocerts -noenc -out key.pem
```

`-noenc` writes the key without a passphrase, so restrict it: `chmod 600 key.pem`. In OpenSSL versions before 3.0 the option is called `-nodes`.

The `openssl x509` command in OpenSSL 3 detects DER by itself. So `openssl x509 -in example.crt -noout -subject` can succeed while nginx or Node still rejects the file. Trust `head -1`.

## Cause 2: certificate and key are swapped

In nginx, check that each setting points to the right file:

```nginx
ssl_certificate     /etc/ssl/example.pem;   # BEGIN CERTIFICATE
ssl_certificate_key /etc/ssl/key.pem;       # BEGIN PRIVATE KEY
```

```bash
sudo nginx -t
```

In Node, `cert` takes the certificate and `key` the private key.

## Cause 3: the text was damaged by copy and paste

The BEGIN line must have exactly five dashes on each side, start at the left margin and be on its own line. These all cause the error:

- spaces in front of the lines, for example after pasting from YAML
- the whole certificate on one line
- a missing dash

Remove leading spaces with:

```bash
sed 's/^[[:space:]]*//' example.crt > fixed.pem
```

Then check it:

```bash
openssl x509 -in fixed.pem -noout -subject -dates
```

## Cause 4: the file is UTF-16

If `file` says `UTF-16`, convert it. The text can look almost normal in a terminal:

```bash
iconv -f UTF-16 -t UTF-8 example.crt > example.pem
```

Windows line endings (CRLF) are not a problem for OpenSSL.

## Cause 5: a certificate in an environment variable

Many `.env` files and dashboards store the line breaks as the two characters `\n`. Turn them back into real ones:

```js
const cert = process.env.TLS_CERT.replace(/\\n/g, '\n');
```

## The key gives a different message

With OpenSSL 3, a bad private key usually shows `error:1E08010C:DECODER routines::unsupported` instead. The checks are the same, but look at the key file.
