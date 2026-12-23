---
error: "MountVolume.SetUp failed for volume : secret not found"
error_full: |
  Warning  FailedMount  12s (x7 over 44s)  kubelet  MountVolume.SetUp failed for volume "tls" : secret "app-tls" not found
cat: kubernetes
description: "The pod mounts a Secret that doesn't exist in the pod's namespace (yet), so kubelet can't set up the volume and the pod stays in ContainerCreating. Create the Secret in the right namespace or mark it optional."
tldr: "Check `kubectl get secret app-tls -n <pod-namespace>`. Create it there (`kubectl create secret generic app-tls --from-file=... -n <ns>`), fix a typo in `secretName`, or wait for the controller that creates it (cert-manager, external-secrets). If the pod can run without it, set `optional: true` on the volume."
keywords: kubernetes mountvolume.setup failed for volume secret not found failedmount containercreating secretname namespace cert-manager tls secret optional true kubelet
related: [k8s-mountvolume-setup-failed-configmap-not-found, k8s-createcontainerconfigerror, k8s-container-is-waiting-to-start]
---
## What it means

A pod spec references a Secret in a `volumes:` entry. Before starting containers, kubelet fetches that Secret to populate the volume. If the Secret doesn't exist, kubelet keeps retrying, emits `FailedMount` events, and the pod stays in `ContainerCreating`.

See the events:

```bash
kubectl describe pod <pod> -n <ns>
kubectl get events -n <ns> --field-selector reason=FailedMount
```

Secrets referenced through `env.valueFrom.secretKeyRef` or `envFrom` fail differently, with `CreateContainerConfigError`.

## Cause 1: the Secret is in another namespace (or doesn't exist)

Pods can only use Secrets from their own namespace.

```bash
kubectl get secret app-tls -n <pod-namespace>
kubectl get secrets -A | grep app-tls
```

If it exists elsewhere, recreate it in the pod's namespace. Copy it (drop the metadata that ties it to the old namespace):

```bash
kubectl get secret app-tls -n other -o yaml \
  | sed -e '/namespace:/d' -e '/resourceVersion:/d' -e '/uid:/d' -e '/creationTimestamp:/d' \
  | kubectl apply -n <pod-namespace> -f -
```

Or create it fresh:

```bash
kubectl create secret generic app-config --from-file=config.json -n <ns>
kubectl create secret tls app-tls --cert=tls.crt --key=tls.key -n <ns>
```

## Cause 2: name mismatch

Compare the exact `secretName` in the pod spec with the real Secret name:

```yaml
volumes:
  - name: tls
    secret:
      secretName: app-tls
```

```bash
kubectl get pod <pod> -n <ns> -o jsonpath='{.spec.volumes[*].secret.secretName}'
```

Helm charts often build the name from the release name (`myrelease-app-tls`), so a renamed release or a values override can point at a Secret that was never created.

## Cause 3: the Secret is created by a controller that hasn't finished

- **cert-manager:** the TLS Secret appears only after the `Certificate` is issued. Check `kubectl get certificate -n <ns>` and `kubectl describe certificate <name> -n <ns>`; fix the issuer/ACME challenge and the pod starts once the Secret exists.
- **External Secrets / Sealed Secrets / Vault:** check the `ExternalSecret` or `SealedSecret` status and the controller logs.
- **Apply order:** with `kubectl apply -f dir/` the Deployment may be created first. That's fine; kubelet retries and the pod starts once the Secret is applied.

## Cause 4: the Secret is genuinely optional

If the app can run without it, tell Kubernetes so:

```yaml
volumes:
  - name: extra-certs
    secret:
      secretName: extra-certs
      optional: true
```

With `optional: true` the volume is mounted empty when the Secret is missing.

## Cause 5: service account token Secrets

Since Kubernetes 1.24, token Secrets are no longer generated automatically for service accounts. Old manifests that mount `<sa-name>-token-xxxxx` fail with this error. Use a projected service account token (mounted by default), or create a `kubernetes.io/service-account-token` Secret explicitly.

After fixing, the pod retries by itself. To speed it up, delete the pod so the Deployment creates a new one: `kubectl delete pod <pod> -n <ns>`.
