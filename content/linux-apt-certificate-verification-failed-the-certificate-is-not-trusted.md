---
error: "Certificate verification failed: The certificate is NOT trusted"
error_full: |
  Err:5 https://download.docker.com/linux/ubuntu jammy InRelease
    Certificate verification failed: The certificate is NOT trusted. The certificate issuer is unknown.  Could not handshake: Error in the certificate verification. [IP: 18.65.25.39 443]
  W: Failed to fetch https://download.docker.com/linux/ubuntu/dists/jammy/InRelease  Certificate verification failed: The certificate is NOT trusted. The certificate issuer is unknown.  Could not handshake: Error in the certificate verification. [IP: 18.65.25.39 443]
cat: linux
description: "apt could not verify the HTTPS certificate of a repository, usually because ca-certificates is missing or outdated, the clock is wrong, or a corporate proxy intercepts TLS. Fix the CA store instead of turning verification off."
tldr: "Install or refresh the CA bundle: `sudo apt install --reinstall ca-certificates && sudo update-ca-certificates` (temporarily switch the failing source to http:// if apt can't reach any mirror). Check the clock with `timedatectl`. Behind a TLS-inspecting proxy, copy its root CA to `/usr/local/share/ca-certificates/corp.crt` and run `sudo update-ca-certificates`."
keywords: apt certificate verification failed the certificate is not trusted issuer is unknown could not handshake ca-certificates update-ca-certificates proxy ubuntu debian docker
related: [linux-apt-release-file-is-not-valid-yet, linux-apt-no-pubkey, web-x509-certificate-signed-by-unknown-authority]
---
## What it means

apt downloads from `https://` sources through TLS and checks the server certificate against the system CA store (`/etc/ssl/certs`). `The certificate issuer is unknown` means no trusted root certificate signed the chain the server (or something in between) presented.

This is a TLS problem, not a GPG key problem: `NO_PUBKEY` and `EXPKEYSIG` errors are about repository signing keys and have different fixes.

Test the connection outside apt to see the real certificate:

```bash
curl -v https://download.docker.com/ -o /dev/null
openssl s_client -connect download.docker.com:443 -servername download.docker.com </dev/null | grep -E 'subject|issuer'
```

## Cause 1: ca-certificates missing or outdated

Common in minimal Docker images and old installs. Old root certificates expire and new ones are added only through package updates.

### Fix 1

```bash
sudo apt install --reinstall ca-certificates
sudo update-ca-certificates
```

If apt can't install anything because every source is `https://`, temporarily change the failing line in `/etc/apt/sources.list` or `/etc/apt/sources.list.d/*.list` (or `*.sources`) to `http://`, install `ca-certificates`, then switch back. apt still checks GPG signatures over HTTP.

In a Dockerfile, install it before adding HTTPS repositories:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
```

## Cause 2: wrong system clock

If the clock is far off, valid certificates look not-yet-valid or expired.

### Fix 2

```bash
timedatectl
sudo timedatectl set-ntp true
```

On VMs and Raspberry Pi devices without an RTC, make sure NTP sync works before running apt.

## Cause 3: corporate proxy or antivirus intercepting TLS

Tools like Zscaler, Netskope or a company firewall re-sign HTTPS traffic with their own root CA. Browsers trust it through company policy, but the Linux CA store does not.

### Fix 3

Get the proxy's root certificate (PEM format) from IT and add it:

```bash
sudo cp corp-root-ca.pem /usr/local/share/ca-certificates/corp-root-ca.crt
sudo update-ca-certificates
```

The file must have the `.crt` extension or `update-ca-certificates` ignores it. For Docker builds, `COPY` the certificate into the same folder in the image and run the command there too.

## Cause 4: a broken or misconfigured mirror

If only one repository fails and `curl -v` shows a certificate for a different host name, the mirror or its CDN is misconfigured. Switch to another mirror or the vendor's official URL.

## Last resort: disable verification for one host

Only for a host you trust, and only as a temporary workaround. In `/etc/apt/apt.conf.d/99insecure-host`:

```
Acquire::https::repo.example.com::Verify-Peer "false";
```

Remove it once the CA store is fixed. Package GPG signature checks still apply, but you lose transport security for that host.
