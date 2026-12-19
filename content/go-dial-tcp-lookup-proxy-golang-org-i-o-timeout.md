---
error: "dial tcp: lookup proxy.golang.org: i/o timeout"
error_full: |
  go: github.com/gin-gonic/gin@v1.9.1: Get "https://proxy.golang.org/github.com/gin-gonic/gin/@v/v1.9.1.mod": dial tcp: lookup proxy.golang.org: i/o timeout
  go: example.com/app imports github.com/google/uuid: Get "https://proxy.golang.org/github.com/google/uuid/@v/list": dial tcp 142.250.185.81:443: i/o timeout
cat: go
description: "The go command couldn't reach the module proxy (proxy.golang.org) to download dependencies. Either DNS lookup failed (lookup ... i/o timeout) or the TCP connection timed out (dial tcp IP:443), typically because of a firewall, a corporate proxy, a blocked network (proxy.golang.org is blocked in mainland China), or broken DNS in a container/WSL."
tldr: "Test with `curl -I https://proxy.golang.org`. If it's blocked, switch to a reachable proxy: `go env -w GOPROXY=https://goproxy.cn,direct` (or `https://goproxy.io,direct`). Behind a corporate proxy set `HTTPS_PROXY=http://proxy.corp:8080`. If DNS is the issue (WSL, Docker), fix `/etc/resolv.conf` or the Docker daemon DNS. For private modules set `GOPRIVATE`."
keywords: go dial tcp lookup proxy.golang.org i/o timeout go mod download go get go mod tidy goproxy goproxy.cn goproxy.io https_proxy corporate proxy firewall china dns resolv.conf wsl docker build sum.golang.org gosumdb goprivate
related: [go-verifying-module-reading-sum-golang-org-410-gone, go-missing-go-sum-entry, go-module-found-but-does-not-contain-package]
---
## What it means

By default `go get`, `go mod download` and `go mod tidy` fetch modules through the proxy set in `GOPROXY`, which is `https://proxy.golang.org,direct`. The error shows which step failed:

- `lookup proxy.golang.org: i/o timeout`: the **DNS** query got no answer.
- `dial tcp <ip>:443: i/o timeout`: DNS worked but the **TCP connection** never completed (firewall, blocked IP, missing proxy).
- `connection refused` / `connection reset`: something actively blocked it.

Check your current settings and test the connection directly:

```bash
go env GOPROXY GOSUMDB GOPRIVATE GOFLAGS
curl -sS -I https://proxy.golang.org
nslookup proxy.golang.org
```

## Cause 1: proxy.golang.org is blocked in your region (e.g. China)

### Fix 1: use a mirror proxy

```bash
go env -w GOPROXY=https://goproxy.cn,direct
# or
go env -w GOPROXY=https://goproxy.io,direct
```

`go env -w` writes to your Go env file, so it persists across shells. `,direct` means: if the proxy returns not found, fetch from the source repository directly.

Checksum verification also contacts `sum.golang.org`. If that is blocked too, you'll get a similar timeout for `sum.golang.org`. Some mirrors proxy the checksum database as well; otherwise set `GOSUMDB` to a reachable mirror rather than turning verification off.

## Cause 2: corporate proxy or firewall

Go uses the standard proxy environment variables:

```bash
export HTTPS_PROXY=http://proxy.corp.example:8080
export HTTP_PROXY=http://proxy.corp.example:8080
export NO_PROXY=localhost,127.0.0.1,.corp.example
go mod download
```

On Windows (PowerShell): `$env:HTTPS_PROXY="http://proxy.corp.example:8080"`.

If your company runs an internal module proxy (Artifactory, Athens, Nexus), point `GOPROXY` at it:

```bash
go env -w GOPROXY=https://artifactory.corp.example/api/go/go-remote,direct
```

## Cause 3: DNS broken in WSL or Docker

`lookup ... i/o timeout` while the browser on the same machine works usually means the resolver *inside* WSL or the container is wrong.

WSL: check `/etc/resolv.conf`; VPN clients often break the auto-generated one. Test with `nslookup proxy.golang.org 1.1.1.1`. If that works, fix the nameserver (in WSL you can disable auto-generation with `generateResolvConf = false` under `[network]` in `/etc/wsl.conf` and write your own resolv.conf).

Docker builds: set DNS for the daemon in `/etc/docker/daemon.json`:

```json
{ "dns": ["1.1.1.1", "8.8.8.8"] }
```

then `sudo systemctl restart docker`. Or build with host networking: `docker build --network=host .`

## Cause 4: private modules going through the public proxy

For internal repositories (e.g. `github.com/mycorp/...` private, or a self-hosted Git server), the public proxy can't fetch them anyway. Tell Go to bypass the proxy and checksum DB for those paths:

```bash
go env -w GOPRIVATE=github.com/mycorp/*,git.corp.example
```

## Cause 5: offline or air-gapped builds

If the machine has no internet at all, download modules elsewhere and vendor them:

```bash
go mod vendor            # on a connected machine, commit vendor/
go build -mod=vendor ./...
```

With `GOPROXY=off`, Go uses only the local cache and fails fast instead of timing out.

## Retry on flaky networks

Transient timeouts happen on slow connections. Simply re-running `go mod download` resumes from the cache; modules already downloaded aren't fetched again.
