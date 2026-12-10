---
error: "error: RPC failed; HTTP 413 curl 22 The requested URL returned error: 413"
error_full: |
  Enumerating objects: 1532, done.
  Writing objects: 100% (1532/1532), 312.40 MiB | 8.10 MiB/s, done.
  error: RPC failed; HTTP 413 curl 22 The requested URL returned error: 413
  send-pack: unexpected disconnect while reading sideband packet
  fatal: the remote end hung up unexpectedly
  Everything up-to-date
cat: git
description: "The HTTP server (or a reverse proxy/CDN in front of it) rejected your push because the request body was too large. HTTP 413 means \"Payload Too Large\". Git can't fix this on the client side; you either raise the server limit or push less at once."
tldr: "If you run the server: raise the proxy limit, e.g. nginx `client_max_body_size 0;` (or a large value like `1g`) in the Git server block, then `sudo nginx -s reload`. Otherwise push over SSH instead of HTTPS, push history in smaller chunks (`git push origin <older-commit>:refs/heads/main`), and move big binaries to Git LFS."
keywords: git error rpc failed http 413 curl 22 request entity too large payload too large push nginx client_max_body_size gitlab gitea bitbucket server reverse proxy cloudflare git lfs large push
related: [git-rpc-failed-curl-92-early-eof, git-remote-end-hung-up-unexpectedly, git-gh001-large-files-detected]
---
## What it means

A `git push` over HTTPS sends all new objects as one pack in an HTTP POST. A server, load balancer or proxy on the way has a maximum request body size; when the pack is larger, it answers `413 Payload Too Large` (`Request Entity Too Large`) and Git aborts. The final `Everything up-to-date` is misleading: nothing was pushed.

It typically appears when pushing a repository for the first time, after committing large files, or when migrating a repo with long history to a self-hosted server.

Check how big the push is:

```bash
git count-objects -vH
```

## Fix 1: raise the limit on the proxy (self-hosted Git)

Self-hosted GitLab, Gitea, Forgejo, Bitbucket Server or a plain `git http-backend` is often behind nginx, whose default `client_max_body_size` is only 1 MB:

```nginx
server {
    server_name git.example.com;
    client_max_body_size 0;      # 0 = no limit; or e.g. 2g
    # ...
}
```

```bash
sudo nginx -t && sudo nginx -s reload
```

If the server runs in Kubernetes behind ingress-nginx, set the annotation on the Ingress:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
```

Check every hop: an outer proxy, load balancer or CDN can have its own limit. Cloudflare limits request bodies by plan (100 MB on Free), which a large push easily exceeds; push via a hostname that isn't proxied, or use SSH. The server application itself may also have a limit; see its docs for its maximum push/upload size setting.

## Fix 2: push over SSH

SSH doesn't go through the HTTP proxy, so its body limit doesn't apply:

```bash
git remote set-url origin git@git.example.com:team/repo.git
git push -u origin main
```

## Fix 3: push in smaller pieces

If you can't change the server, push older commits first so each request is smaller:

```bash
git log --oneline --reverse | awk 'NR % 500 == 0 {print $1}'   # pick checkpoints
git push origin <commit-sha>:refs/heads/main
git push origin <later-sha>:refs/heads/main
git push origin main
```

Each push only sends objects the server doesn't have yet. This doesn't help if a single commit alone is too large.

## Fix 4: stop pushing large files

Big binaries (videos, datasets, build outputs, `node_modules`) make the pack huge. Find them:

```bash
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
  | awk '$1=="blob" && $3 > 10485760' | sort -k3 -n
```

Track new ones with Git LFS (`git lfs track "*.zip"`), and remove ones already in history with `git filter-repo` before pushing. Add build folders to `.gitignore` (the [gitignore generator](/tools/gitignore-generator/) has templates).

## Not the same as `curl 92` or `early EOF`

`HTTP 413` is an explicit size rejection. Errors like `RPC failed; curl 92 HTTP/2 stream was not closed cleanly` or `early EOF` are connection problems; see [RPC failed curl 92](/git/git-rpc-failed-curl-92-early-eof/).
