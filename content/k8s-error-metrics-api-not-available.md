---
error: "error: Metrics API not available"
error_full: |
  $ kubectl top pods
  error: Metrics API not available
cat: kubernetes
description: "`kubectl top` reads CPU and memory from the Metrics API (`metrics.k8s.io`), which is served by metrics-server. It isn't installed, isn't running, or its APIService is unavailable."
tldr: "Install metrics-server: `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` (on minikube: `minikube addons enable metrics-server`). Then check `kubectl get apiservice v1beta1.metrics.k8s.io` shows `True`. On kind/local clusters with self-signed kubelet certs add `--kubelet-insecure-tls` to its args."
keywords: kubernetes kubectl top error metrics api not available metrics not available yet metrics-server install apiservice v1beta1.metrics.k8s.io kubelet-insecure-tls hpa
related: [k8s-the-server-doesnt-have-a-resource-type, k8s-oomkilled, k8s-0-nodes-are-available-insufficient-cpu]
---
## What it means

`kubectl top nodes` / `kubectl top pods` and the HorizontalPodAutoscaler don't measure anything themselves. They query the `metrics.k8s.io` API, which Kubernetes doesn't provide out of the box. An add-on, usually **metrics-server**, registers that API and collects resource usage from each kubelet.

Related messages:

- `error: Metrics API not available` – the API isn't registered or not reachable.
- `error: metrics not available yet` – the API is there but has no data yet (just installed, or scraping is failing).
- HPA events like `failed to get cpu utilization: unable to get metrics for resource cpu`.

## Fix 1: install metrics-server

Check whether it's there:

```bash
kubectl get deployment metrics-server -n kube-system
kubectl get apiservice v1beta1.metrics.k8s.io
```

Install the official manifest:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system rollout status deployment/metrics-server
```

Managed and local distributions often have their own switch:

```bash
minikube addons enable metrics-server
```

Many managed clusters (e.g. GKE, AKS) ship metrics-server already; on EKS it may need to be added. Docker Desktop's Kubernetes and kind don't include it.

After it's running, wait a minute or so for the first scrape, then retry `kubectl top nodes`.

## Fix 2: the APIService is not Available

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
# NAME                     SERVICE                      AVAILABLE                  AGE
# v1beta1.metrics.k8s.io   kube-system/metrics-server   False (MissingEndpoints)   5m
```

`MissingEndpoints` means the metrics-server pod isn't Ready. `FailedDiscoveryCheck` means the API server can't reach it (network policy, firewall between control plane and nodes, or a private cluster that blocks the port). Look at the pod:

```bash
kubectl -n kube-system get pods -l k8s-app=metrics-server
kubectl -n kube-system logs deploy/metrics-server
kubectl describe apiservice v1beta1.metrics.k8s.io
```

## Fix 3: kubelet certificate errors (kind, kubeadm labs, k3s variants)

A very common log line:

```
x509: cannot validate certificate for 172.18.0.2 because it doesn't contain any IP SANs
```

metrics-server verifies kubelet serving certificates, and local clusters often use self-signed ones. For test clusters, add the flag to the container args:

```bash
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

This disables TLS verification of kubelets, so for production prefer issuing proper kubelet serving certificates instead.

## Fix 4: "metrics not available yet" for a specific pod

If nodes show metrics but one pod doesn't, it may have just started, or it may have exited. `kubectl top` only reports running containers. Also check you're in the right namespace: `kubectl top pods -n <namespace>` or `-A`.
