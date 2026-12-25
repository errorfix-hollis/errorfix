---
error: "Internal error occurred: failed calling webhook"
error_full: |
  Error from server (InternalError): error when creating "ingress.yaml": Internal error occurred: failed calling webhook "validate.nginx.ingress.kubernetes.io": failed to call webhook: Post "https://ingress-nginx-controller-admission.ingress-nginx.svc:443/networking/v1/ingresses?timeout=10s": service "ingress-nginx-controller-admission" not found
  Internal error occurred: failed calling webhook "webhook.cert-manager.io": failed to call webhook: Post "https://cert-manager-webhook.cert-manager.svc:443/validate?timeout=30s": no endpoints available for service "cert-manager-webhook"
cat: kubernetes
description: "The API server must call an admission webhook (ingress-nginx, cert-manager, Istio, Kyverno, ...) before it accepts your object, and that call failed. Find which webhook it is, then fix its service and pods or remove a leftover webhook configuration."
tldr: "Find the webhook: `kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations`. Check its backing service and pods: `kubectl -n <ns> get svc,endpoints,pods`. If the controller is down, fix or restart it. If the app was uninstalled and the config is a leftover, delete it: `kubectl delete validatingwebhookconfiguration <name>`. On private GKE/EKS clusters, allow the control plane to reach the webhook pod port through the firewall."
keywords: kubernetes internal error occurred failed calling webhook failed to call webhook ingress-nginx admission validate.nginx.ingress.kubernetes.io cert-manager no endpoints available for service context deadline exceeded x509 validatingwebhookconfiguration mutatingwebhookconfiguration private cluster firewall
related: [k8s-error-from-server-notfound, k8s-x509-certificate-has-expired-or-is-not-yet-valid, k8s-unable-to-connect-to-the-server-dial-tcp-i-o-timeout]
---
## What it means

Admission webhooks are HTTPS endpoints that the API server calls before storing an object. Tools register them through `ValidatingWebhookConfiguration` and `MutatingWebhookConfiguration` resources. If the call fails and the webhook's `failurePolicy` is `Fail` (the common default), your `kubectl apply` or `helm install` is rejected.

The message names the webhook (`validate.nginx.ingress.kubernetes.io`, `webhook.cert-manager.io`, ...) and ends with the actual reason. Read that last part:

| Reason at the end | Meaning |
|-------------------|---------|
| `service "..." not found` | the webhook's service was deleted (often after uninstalling the tool) |
| `no endpoints available for service` | service exists but no ready pod behind it |
| `context deadline exceeded` / `i/o timeout` | API server cannot reach the pod (network/firewall) or the pod is too slow |
| `x509: certificate signed by unknown authority` / `certificate has expired` | the webhook's `caBundle` does not match its serving certificate |
| `connection refused` | pod running but not listening on the webhook port |

## Find the webhook configuration

```bash
kubectl get validatingwebhookconfigurations
kubectl get mutatingwebhookconfigurations
kubectl get validatingwebhookconfiguration ingress-nginx-admission -o yaml | grep -A6 clientConfig
```

`clientConfig.service` shows the namespace, name and port the API server calls.

## Cause 1: leftover config after uninstall

You removed ingress-nginx (or cert-manager, etc.) by deleting its namespace, but the cluster-scoped webhook configuration stayed. Every matching resource now fails. If the tool is really gone, delete the configuration:

```bash
kubectl delete validatingwebhookconfiguration ingress-nginx-admission
```

Uninstall with `helm uninstall` in future so cluster-scoped objects are removed too.

## Cause 2: the webhook pods are not ready

```bash
kubectl -n ingress-nginx get pods,svc,endpoints
kubectl -n ingress-nginx describe pod <controller-pod>
kubectl -n ingress-nginx logs <controller-pod>
```

Fix why the controller is not running (image pull, crash, scheduling), or restart it:

```bash
kubectl -n ingress-nginx rollout restart deployment ingress-nginx-controller
```

Right after installing cert-manager, its webhook takes a short while to become ready; wait for it before creating Issuers:

```bash
kubectl -n cert-manager wait --for=condition=Available deployment --all --timeout=120s
```

## Cause 3: control plane cannot reach the pod (timeouts)

On private GKE clusters, the control plane can only reach nodes on a few ports by default. The webhook service listens on 443 but forwards to the pod's container port (for ingress-nginx usually 8443), and that port must be allowed in a firewall rule from the control plane's CIDR to the nodes. Check the target port:

```bash
kubectl -n ingress-nginx get svc ingress-nginx-controller-admission -o jsonpath='{.spec.ports[*].targetPort}'
```

On EKS, check that the cluster security group allows traffic to that port on the nodes. With custom CNIs (e.g. Calico on EKS) where pods are not reachable from the control plane, the webhook pod may need `hostNetwork: true`; follow the tool's docs for that setup.

## Cause 4: certificate mismatch

The `caBundle` in the webhook config must sign the certificate the pod serves. This breaks after reinstalling or when a cert job failed. For ingress-nginx, the admission certificate is created by a job; reinstalling or upgrading the Helm release recreates it. For webhooks managed by cert-manager's CA injector, check that cert-manager itself is healthy.

## Temporary workaround

To unblock urgent deployments while you fix the webhook, you can change `failurePolicy` to `Ignore` in the configuration. This skips validation, so revert it once the webhook works again.
