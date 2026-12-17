---
error: "npm ERR! code ECONNRESET"
error_full: |
  npm ERR! code ECONNRESET
  npm ERR! syscall read
  npm ERR! errno ECONNRESET
  npm ERR! network request to https://registry.npmjs.org/react failed, reason: read ECONNRESET
  npm ERR! network This is a problem related to network connectivity.
  npm ERR! network In most cases you are behind a proxy or have bad network settings.
cat: npm
description: "The TCP connection to the npm registry was closed abruptly in the middle of a request. Usually a proxy, VPN, firewall or flaky network is cutting it off, or npm is configured with a stale proxy setting."
tldr: "Retry first. Then check proxy settings with `npm config get proxy` and `npm config get https-proxy`; remove stale ones with `npm config delete proxy` and `npm config delete https-proxy`, or set the correct proxy. On unstable networks raise retries: `npm config set fetch-retries 5` and `npm config set fetch-retry-maxtimeout 120000`, and lower parallelism with `npm config set maxsockets 5`."
keywords: npm err code econnreset read econnreset network request failed registry.npmjs.org proxy https-proxy vpn firewall corporate network fetch-retries maxsockets npm install socket hang up
related: [npm-err-code-etimedout, npm-err-code-err-socket-timeout, npm-self-signed-cert-in-chain]
---
## What it means

`ECONNRESET` is the operating system telling npm that the other side (or something in between) reset the connection. npm sent a request to the registry, and before the response finished, the socket was killed. On npm 10+ the same error is printed as `npm error code ECONNRESET`.

It is almost never a problem with your `package.json`. Look at the network path between your machine and `registry.npmjs.org` (or your private registry).

Quick checks:

```bash
npm ping                                  # can npm reach the registry?
curl -I https://registry.npmjs.org/react  # does plain HTTPS work?
npm config list                           # look for proxy, https-proxy, registry
```

## Cause 1: a stale or wrong proxy setting

A `proxy`/`https-proxy` left in `~/.npmrc` from an old job or VPN sends every request to a proxy that drops it. Environment variables `HTTP_PROXY` / `HTTPS_PROXY` are also used.

```bash
npm config get proxy
npm config get https-proxy
env | grep -i proxy
```

If you are **not** behind a proxy, remove them:

```bash
npm config delete proxy
npm config delete https-proxy
unset HTTP_PROXY HTTPS_PROXY http_proxy https_proxy
```

If you **are** behind a corporate proxy, set it explicitly (URL-encode special characters in the password):

```bash
npm config set proxy http://user:pass@proxy.company.com:8080
npm config set https-proxy http://user:pass@proxy.company.com:8080
```

A proxy that intercepts TLS usually produces a certificate error next; see [SELF_SIGNED_CERT_IN_CHAIN](/npm/npm-self-signed-cert-in-chain/).

## Cause 2: flaky Wi-Fi, VPN or a firewall killing long downloads

Large installs open many parallel connections. Unstable links, some VPN clients, and antivirus/firewall software with "web protection" may reset some of them.

Make npm more tolerant:

```bash
npm config set fetch-retries 5
npm config set fetch-retry-mintimeout 20000
npm config set fetch-retry-maxtimeout 120000
npm config set maxsockets 5
```

Then try again, ideally on a different network (e.g. a phone hotspot) or with the VPN off to see whether it's the network. Temporarily disabling HTTPS scanning in antivirus software is another quick test.

## Cause 3: IPv6 path is broken

If your machine has IPv6 but the route doesn't actually work, connections can be reset or hang. On Node.js 17+, try preferring IPv4:

```bash
NODE_OPTIONS=--dns-result-order=ipv4first npm install
```

If that fixes it, the real fix is on the network (router/ISP IPv6 settings).

## Cause 4: wrong registry URL or a private registry problem

```bash
npm config get registry
```

It should be `https://registry.npmjs.org/` unless you use a private registry. A typo, `http://` where the server only speaks HTTPS, or an overloaded Nexus/Artifactory/Verdaccio instance can reset connections. Reset to the default with:

```bash
npm config set registry https://registry.npmjs.org/
```

Also check project-level `.npmrc` files, which override your user settings.

## Cause 5: corrupted cache or half-finished install

After the network is fixed, clean leftovers and reinstall:

```bash
npm cache verify
rm -rf node_modules
npm install
```

Keep `package-lock.json` unless you intend to re-resolve versions.
