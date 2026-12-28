---
error: "http: server gave HTTP response to HTTPS client"
error_full: |
  Error response from daemon: Get "https://192.168.1.50:5000/v2/": http: server gave HTTP response to HTTPS client
cat: docker
description: "Docker always talks HTTPS to registries, but your private registry only serves plain HTTP. Either enable TLS on the registry or list it under insecure-registries in daemon.json."
tldr: "Best: put TLS on the registry. Quick fix: add `{\"insecure-registries\": [\"192.168.1.50:5000\"]}` to `/etc/docker/daemon.json` (Docker Desktop: Settings > Docker Engine), then `sudo systemctl restart docker`. Do this on every machine that pushes or pulls. containerd/Kubernetes nodes and buildx need their own config."
keywords: docker http server gave http response to https client insecure-registries daemon.json private registry 5000 push pull containerd hosts.toml buildkit buildx registry http
related: [docker-context-deadline-exceeded, docker-unauthorized-authentication-required, web-x509-certificate-signed-by-unknown-authority]
---
## What it means

When you `docker push` or `docker pull` `host:port/image`, the Docker daemon connects to the registry with HTTPS. Your registry (often `registry:2` started with `docker run -p 5000:5000 registry:2`) answers in plain HTTP, so the Go HTTP client in the daemon reports this error.

Registries on `localhost` / `127.0.0.0/8` are treated as insecure automatically, which is why pushing to `localhost:5000` works but `192.168.1.50:5000` or `myhost:5000` doesn't.

## Fix 1 (recommended): serve the registry over TLS

Put a real certificate on the registry, either directly:

```bash
docker run -d -p 5000:5000 --name registry \
  -v /certs:/certs \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  registry:2
```

or behind a reverse proxy (nginx, Caddy, Traefik) that terminates TLS. If you use a self-signed or internal-CA certificate, trust it on each client by copying the CA cert to `/etc/docker/certs.d/<host>:<port>/ca.crt`. No restart is needed for that.

## Fix 2: mark the registry as insecure

On every machine that talks to the registry, edit `/etc/docker/daemon.json` (create it if missing; keep it valid JSON and merge with existing keys):

```json
{
  "insecure-registries": ["192.168.1.50:5000"]
}
```

```bash
sudo systemctl restart docker
docker info | grep -A3 "Insecure Registries"
```

The entry must match exactly what you type in the image name, including the port. `myhost:5000` and `192.168.1.50:5000` are different entries.

**Docker Desktop:** Settings > Docker Engine, add the same key to the JSON there, then Apply & restart.

Traffic, including registry credentials, is unencrypted. Only use this on trusted networks.

## Fix 3: Kubernetes nodes using containerd

Kubelet pulls go through containerd, which ignores Docker's `daemon.json`. With the `config_path` registry setup (`/etc/containerd/certs.d`), create `/etc/containerd/certs.d/192.168.1.50:5000/hosts.toml`:

```toml
server = "http://192.168.1.50:5000"

[host."http://192.168.1.50:5000"]
  capabilities = ["pull", "resolve"]
```

Make sure `/etc/containerd/config.toml` points `config_path` at `/etc/containerd/certs.d`, then `sudo systemctl restart containerd`. The exact config section differs between containerd versions, so check the docs for yours. k3s, kind and minikube have their own registry options.

## Fix 4: docker buildx with the docker-container driver

A buildx builder runs BuildKit in its own container and doesn't read `daemon.json` either. Create a BuildKit config file `buildkitd.toml`:

```toml
[registry."192.168.1.50:5000"]
  http = true
```

(`insecure = true` is a different option, for HTTPS registries with a self-signed certificate. Don't combine it with `http`.)

```bash
docker buildx create --name lan --config buildkitd.toml --use
docker buildx build --push -t 192.168.1.50:5000/app:latest .
```

## Check

```bash
curl -v http://192.168.1.50:5000/v2/_catalog
```

If plain HTTP answers and HTTPS fails, this error is expected until one of the fixes above is applied.
