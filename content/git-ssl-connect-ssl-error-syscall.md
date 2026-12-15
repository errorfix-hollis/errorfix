---
error: "fatal: unable to access: LibreSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443"
error_full: |
  fatal: unable to access 'https://github.com/user/repo.git/': LibreSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443
  fatal: unable to access 'https://github.com/user/repo.git/': OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443
cat: git
description: "The TLS handshake with the Git server was cut off at the network level before it completed. Something between you and the server (a proxy setting, VPN, firewall, antivirus or flaky network) dropped the connection; it is rarely a problem with the repository."
tldr: "Check for a stale proxy: `git config --global --get http.proxy` and `env | grep -i proxy`; remove it with `git config --global --unset http.proxy` (and `https.proxy`). Test with `curl -v https://github.com`. Turn VPN/antivirus web filtering off to test, or switch the remote to SSH: `git remote set-url origin git@github.com:user/repo.git`."
keywords: git fatal unable to access libressl ssl_connect ssl_error_syscall in connection to github.com 443 openssl macos proxy vpn firewall http.proxy https_proxy curl ssh
related: [git-failed-to-connect-to-github-com-port-443, git-openssl-ssl-read-connection-was-reset-errno-10054, git-could-not-resolve-proxy]
---
## What it means

`SSL_ERROR_SYSCALL` means the TLS library got an error from the operating system (usually "connection reset" or an unexpected EOF) while it was in the middle of the handshake. In other words, the TCP connection opened, but it was closed before HTTPS could be established. `LibreSSL` appears on macOS because Apple's system curl/git use it; Linux shows `OpenSSL`.

First see whether it is Git-specific or affects everything:

```bash
curl -v https://github.com 2>&1 | tail -20
GIT_CURL_VERBOSE=1 GIT_TRACE=1 git ls-remote https://github.com/user/repo.git
```

If curl fails the same way, the issue is your network path, not Git.

## Cause 1: a proxy configured in Git or the environment

An old corporate or local proxy setting is the most common culprit, especially after changing networks:

```bash
git config --global --get http.proxy
git config --global --get https.proxy
env | grep -i proxy
```

Remove what you no longer need:

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY
```

Also check `~/.bash_profile`, `~/.zshrc` and repository-level config (`git config --show-origin --get-regexp proxy`).

If you **do** need a proxy, make sure the scheme and port are right, e.g. `git config --global http.proxy http://proxy.corp:8080`. Pointing `http.proxy` at a local tool (VPN client, Clash, Charles) that isn't running produces this error.

## Cause 2: VPN, firewall or antivirus interfering

Security software that inspects HTTPS, or a VPN with a broken route, can reset connections mid-handshake. Test by temporarily disconnecting the VPN or disabling web filtering, or try another network (e.g. a phone hotspot). If that works, add an exception for `github.com` (or your Git host) in that tool.

## Cause 3: unreliable network or MTU problems

Intermittent failures that succeed on retry point at the network. Large handshakes can fail on links with a bad MTU (some VPNs and PPPoE connections). Retrying, switching networks, or lowering the VPN interface MTU helps. For large clones, the related errors are [RPC failed; curl 92](/git/git-rpc-failed-curl-92-early-eof/) and [connection was reset](/git/git-openssl-ssl-read-connection-was-reset-errno-10054/).

## Fix: use SSH instead of HTTPS

SSH avoids the HTTPS proxy path entirely:

```bash
git remote set-url origin git@github.com:user/repo.git
ssh -T git@github.com
```

If port 22 is blocked on your network, GitHub accepts SSH on port 443 via `ssh.github.com`. Add to `~/.ssh/config`:

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

## Cause 4: the server or host itself

Check the host's status page (for GitHub, githubstatus.com). For self-hosted GitLab/Gitea behind a load balancer, an HTTPS listener that is misconfigured or overloaded can drop handshakes; test with `openssl s_client -connect git.example.com:443 -servername git.example.com`.
