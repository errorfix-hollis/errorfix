---
error: "curl: (6) Could not resolve host"
error_full: |
  curl: (6) Could not resolve host: api.example.com
  curl: (6) Could not resolve host: application
cat: web
description: "curl exit code 6 means the hostname could not be turned into an IP address: a typo, broken quoting, no DNS, or a proxy/VPN problem. Here's how to find which one and fix it."
tldr: "Check the name actually printed after `Could not resolve host:`. If it's a word from your command (e.g. `application`), your quoting is broken: quote headers and data, and on Windows cmd use double quotes. Otherwise test DNS with `getent hosts api.example.com` (macOS: `dscacheutil -q host -a name api.example.com`), fix `/etc/resolv.conf` or your VPN, or bypass DNS with `curl --resolve api.example.com:443:1.2.3.4 https://api.example.com`."
keywords: curl 6 could not resolve host dns hostname resolve windows quotes single quotes cmd resolv.conf proxy docker container dns getent nslookup
related: [web-curl-7-failed-to-connect-connection-refused, linux-temporary-failure-in-name-resolution, git-could-not-resolve-host]
---
## What it means

Before connecting, curl asks the system resolver (or a proxy) for the IP address of the host in the URL. Exit code 6 (`CURLE_COULDNT_RESOLVE_HOST`) means that lookup failed. No TCP connection was attempted, so this is never a firewall, port or TLS problem.

First, read the host name curl prints. It tells you which of the causes below applies.

## Cause 1: broken quoting (the "host" is a piece of your command)

If the host is something like `application`, `Bearer`, `"name"` or `world}'`, curl took part of a header or JSON body as a URL. This is very common on Windows `cmd.exe`, which does not treat single quotes as quotes:

```bat
:: Wrong in cmd.exe: single quotes are literal, the string is split on spaces
curl -H 'Content-Type: application/json' -d '{"a":1}' https://api.example.com

:: Right in cmd.exe: double quotes outside, escaped quotes inside
curl -H "Content-Type: application/json" -d "{\"a\":1}" https://api.example.com
```

On Linux/macOS shells, single quotes work. The same symptom appears there when a line continuation `\` has a trailing space after it, or a variable holding the URL is empty. Print the command first with `set -x` or `echo "$URL"`.

Paste your command into the [curl to code tool](/tools/curl-to-code/) to see how its parts are parsed.

## Cause 2: typo or scheme mistakes in the URL

`https//example.com` (missing colon), `http://https://example.com`, or a stray space make curl look up a host that doesn't exist. Copy the host from the error and check it character by character.

## Cause 3: DNS not working on the machine

Test the resolver directly, without curl:

```bash
# Linux
getent hosts api.example.com
nslookup api.example.com
cat /etc/resolv.conf

# macOS
dscacheutil -q host -a name api.example.com
scutil --dns | head -20
```

If those fail too, it's a system DNS problem (no network, wrong nameserver, systemd-resolved down). See [Temporary failure in name resolution](/linux/linux-temporary-failure-in-name-resolution/). To check whether a specific DNS server works:

```bash
nslookup api.example.com 1.1.1.1
```

## Cause 4: the name only exists on another network

Internal names (`*.internal`, `*.corp`, `*.local`) resolve only through a VPN or a private DNS server. Connect the VPN, or check that the VPN's DNS is being used. Names ending in `.local` use mDNS, which plain DNS servers won't answer.

## Cause 5: inside a Docker container

A service name such as `db` or `api` resolves only on the same user-defined network (for example the default network Docker Compose creates). From the host machine, use `localhost` plus the published port instead. From one container to another, make sure both are on the same network:

```bash
docker network inspect <network> --format '{{range .Containers}}{{.Name}} {{end}}'
```

## Cause 6: a proxy is set

If `http_proxy`, `https_proxy` or `ALL_PROXY` is set, curl resolves the *proxy* host name, and the error may name the proxy instead of your target. Check with `env | grep -i proxy`; bypass for one call with `curl --noproxy '*' https://api.example.com`.

## Workaround: skip DNS for one request

If you know the IP, `--resolve` pins it while keeping the correct Host header and TLS name:

```bash
curl --resolve api.example.com:443:203.0.113.10 https://api.example.com/health
```
