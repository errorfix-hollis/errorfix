---
error: "OpenSSL SSL_read: Connection was reset, errno 10054"
error_full: |
  fatal: unable to access 'https://github.com/user/repo.git/': OpenSSL SSL_read: Connection was reset, errno 10054
  error: RPC failed; curl 56 OpenSSL SSL_read: Connection was reset, errno 10054
cat: git
description: "The HTTPS connection to the Git server was closed abruptly mid-transfer (10054 is the Windows code for connection reset by peer). Usually a flaky network, VPN, proxy or firewall/antivirus interfering, and sometimes a large push."
tldr: "Retry first. Then check proxy settings (`git config --global --get http.proxy`, unset stale ones with `git config --global --unset http.proxy`), try `git config --global http.sslBackend schannel` on Windows, or switch the remote to SSH. Never fix it by setting `http.sslVerify false`."
keywords: git openssl ssl_read connection was reset errno 10054 windows github unable to access rpc failed curl 56 proxy vpn schannel http.version postbuffer ssh clone push
related: [git-failed-to-connect-to-github-com-port-443, git-rpc-failed-curl-92-early-eof, git-could-not-resolve-proxy]
---
## What it means

`errno 10054` is Windows' `WSAECONNRESET`: the other side (or something in between) reset the TCP connection while Git was reading the TLS stream. Git and its bundled curl/OpenSSL did nothing wrong; the connection was cut. The usual suspects are, in order: a temporary network glitch, a proxy or VPN, security software inspecting HTTPS traffic, and long transfers being killed.

First, just retry the same command. If it works the second time, it was transient.

## Fix 1: check proxy settings

A proxy configured in Git (or in environment variables) that is no longer valid, or a missing proxy on a corporate network, causes resets.

```bash
git config --global --get http.proxy
git config --global --get https.proxy
echo %HTTP_PROXY% %HTTPS_PROXY%      # cmd.exe
```

Remove stale settings:

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

If your network requires a proxy, set the correct one:

```bash
git config --global http.proxy http://proxy.example.com:8080
```

Also try disconnecting the VPN (or connecting it, if the network requires it) and testing again.

## Fix 2: use the Windows TLS backend (schannel)

Git for Windows can use either OpenSSL or Windows' native TLS stack. Schannel uses the Windows certificate store and tends to cooperate better with corporate proxies and antivirus HTTPS scanning:

```bash
git config --global http.sslBackend schannel
```

Switch back with `git config --global http.sslBackend openssl`.

## Fix 3: switch to SSH

SSH uses a different port and protocol, so it often bypasses whatever breaks HTTPS:

```bash
git remote set-url origin git@github.com:user/repo.git
ssh -T git@github.com
```

If port 22 is blocked, GitHub also accepts SSH on port 443 via `ssh.github.com`:

```
# ~/.ssh/config
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

## Fix 4: large clones and pushes

Long transfers are more likely to be cut. For clones, fetch less history:

```bash
git clone --depth 1 https://github.com/user/repo.git
cd repo && git fetch --unshallow     # later, if you need full history
```

For pushes, push in smaller pieces (e.g. a few commits at a time with `git push origin <commit>:main`). Forcing HTTP/1.1 sometimes helps with proxies that handle HTTP/2 badly:

```bash
git config --global http.version HTTP/1.1
```

Raising `http.postBuffer` is often suggested; it only matters for servers or proxies that don't accept chunked uploads, so try it last and remove it if it doesn't help.

## Fix 5: antivirus and firewall

Security suites with "HTTPS scanning" or "web shield" features intercept TLS. Temporarily disable that feature to test, then add an exception for `git.exe` (and `git-remote-https.exe`).

## Don't disable SSL verification

`git config http.sslVerify false` does not fix a connection reset, and it removes protection against man-in-the-middle attacks. For certificate errors (a different problem), see [SSL certificate problem: unable to get local issuer certificate](/git/git-ssl-certificate-problem-unable-to-get-local-issuer-certificate/).
