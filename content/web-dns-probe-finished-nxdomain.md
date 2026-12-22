---
error: "DNS_PROBE_FINISHED_NXDOMAIN"
error_full: |
  This site can't be reached
  Check if there is a typo in example.com.
  DNS_PROBE_FINISHED_NXDOMAIN
cat: web
description: "The DNS server answered that the domain does not exist (NXDOMAIN). Check for typos, then flush the DNS cache, change DNS servers, or, if you own the site, fix the missing DNS record or nameservers."
tldr: "Check the spelling, then test with `nslookup example.com 1.1.1.1`. If public DNS resolves it, flush your cache (`ipconfig /flushdns` on Windows, `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` on macOS, `resolvectl flush-caches` on Linux), clear chrome://net-internals/#dns and check the hosts file. If public DNS also fails, the domain has no A/CNAME record, wrong nameservers, or has expired."
keywords: dns_probe_finished_nxdomain this site cant be reached nxdomain chrome dns flush ipconfig flushdns change dns 1.1.1.1 8.8.8.8 domain not found dns record nameservers
related: [web-dns-probe-finished-no-internet, web-err-name-not-resolved, linux-temporary-failure-in-name-resolution]
---
## What it means

Before connecting, the browser asks a DNS resolver for the domain's IP address. `NXDOMAIN` ("non-existent domain") is a definite answer: the resolver says the name does not exist. Chrome shows `DNS_PROBE_FINISHED_NXDOMAIN` for that.

So the question is whether the domain really has no record, or only **your** resolver says so. Ask a public resolver directly:

```bash
nslookup example.com 1.1.1.1
nslookup example.com 8.8.8.8
dig example.com +short          # macOS/Linux
```

- **Public DNS returns an IP**: the problem is on your machine or network (Fixes 2-5).
- **Public DNS also says NXDOMAIN** (`** server can't find example.com: NXDOMAIN`): the problem is the domain itself (Fix 6).

## Fix 1: check the address

Typos (`gogle.com`), a wrong top-level domain (`.co` vs `.com`) or an internal host name used outside the company network all give NXDOMAIN. Internal names like `intranet.corp` only resolve on the company network or VPN.

## Fix 2: flush the DNS cache

A cached negative answer can linger after the record was created.

Windows (Command Prompt as administrator):

```bat
ipconfig /flushdns
```

macOS:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

Linux with systemd-resolved:

```bash
resolvectl flush-caches
```

Chrome also has its own cache: open `chrome://net-internals/#dns` and click **Clear host cache**.

## Fix 3: check the hosts file

An entry in the hosts file overrides DNS. A wrong or stale entry can break a site:

- Windows: `C:\Windows\System32\drivers\etc\hosts`
- macOS/Linux: `/etc/hosts`

Remove or correct lines that mention the domain.

## Fix 4: change DNS servers

Your ISP's or router's resolver may be broken or filtering the domain. Set a public resolver such as `1.1.1.1` / `1.0.0.1` (Cloudflare) or `8.8.8.8` / `8.8.4.4` (Google) in your network adapter settings or in the router, then flush the cache again.

In Chrome, **Settings > Privacy and security > Security > Use secure DNS** lets you pick a DNS-over-HTTPS provider for the browser only.

## Fix 5: VPN, proxy, or security software

VPNs, ad blockers that work at DNS level (Pi-hole, NextDNS) and antivirus web filters can return NXDOMAIN on purpose for blocked domains. Disconnect the VPN or check the blocklist logs.

## Fix 6: you own the domain

If public resolvers also return NXDOMAIN:

```bash
dig NS example.com +short          # which nameservers are authoritative?
dig @<nameserver> www.example.com  # does that server have the record?
whois example.com                  # registered? expired?
```

Common causes:

- **No record for that name**: you created `example.com` but not `www.example.com` (or the other way round). Add an A/AAAA record or a CNAME.
- **Wrong nameservers**: the registrar still points to old nameservers, so the records you edit at your new DNS host are never used. Update the nameservers at the registrar.
- **Domain expired or not yet registered**: renew it at the registrar.
- **Just changed**: new records usually appear within minutes, but resolvers that cached the NXDOMAIN answer keep it until the negative-cache TTL (from the zone's SOA record) runs out.
