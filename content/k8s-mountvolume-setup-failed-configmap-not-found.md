---
error: "MountVolume.SetUp failed for volume : configmap not found"
error_full: |
  Warning  FailedMount  12s (x7 over 44s)  kubelet  MountVolume.SetUp failed for volume "config" : configmap "app-config" not found
cat: kubernetes
description: "The pod mounts a ConfigMap (or Secret) as a volume, and that object doesn't exist in the pod's namespace, so the kubelet can't set up the volume and the pod stays in ContainerCreating."
tldr: "Check it exists in the same namespace: `kubectl get configmap app-config -n <ns>`. Create it (`kubectl create configmap app-config --from-file=config.yaml -n <ns>`) or fix the name in `volumes[].configMap.name`. If the volume is truly optional, set `optional: true`. The pod retries automatically once the ConfigMap appears."
keywords: kubernetes mountvolume.setup failed for volume configmap not found secret not found failedmount containercreating pod stuck namespace optional true helm kustomize configmapgenerator hash suffix kubectl describe pod
related: [k8s-createcontainerconfigerror, k8s-container-is-waiting-to-start, k8s-error-from-server-notfound]
---
## What it means

For each volume of type `configMap` or `secret`, the kubelet fetches the object and writes its keys as files before starting the containers. If the object can't be found, it records a `FailedMount` event and keeps retrying; the pod sits in `ContainerCreating` (`kubectl get pods`) until the object appears.

The Secret version is the same problem:

```
MountVolume.SetUp failed for volume "certs" : secret "tls-certs" not found
```

See the events:

```bash
kubectl describe pod <pod> -n <ns> | sed -n '/Events/,$p'
```

## Cause 1: it's in a different namespace

ConfigMaps and Secrets are namespaced and a pod can only use those in its own namespace.

```bash
kubectl get pod <pod> -n <ns> -o jsonpath='{.metadata.namespace}{"\n"}'
kubectl get configmap -A | grep app-config
```

If it lives in `default` but the pod runs in `prod`, create it in `prod` too:

```bash
kubectl get configmap app-config -n default -o yaml \
  | sed '/namespace:/d;/resourceVersion:/d;/uid:/d;/creationTimestamp:/d' \
  | kubectl apply -n prod -f -
```

## Cause 2: it was never created, or the name doesn't match

```bash
kubectl get configmap -n <ns>
```

Create it:

```bash
kubectl create configmap app-config --from-file=config.yaml -n <ns>
kubectl create secret generic tls-certs --from-file=tls.crt --from-file=tls.key -n <ns>
```

or compare the name in the pod spec with the object (typos, `app-config` vs `app-configs`):

```yaml
volumes:
  - name: config
    configMap:
      name: app-config      # must equal metadata.name of the ConfigMap
```

## Cause 3: Kustomize / Helm generated a different name

Kustomize `configMapGenerator` appends a content hash (`app-config-7g8k2m9t4c`) and rewrites references only in resources it manages. A Deployment applied separately still points at `app-config`. Apply everything through the same `kustomization.yaml`, or set `generatorOptions: { disableNameSuffixHash: true }`.

Helm charts often prefix names with the release (`myrelease-app-config`). Render and check:

```bash
helm template myrelease ./chart | grep -A3 'kind: ConfigMap'
```

## Cause 4: apply order / external creators

The pod was created before the ConfigMap, or the Secret is supposed to be created by another component (cert-manager, External Secrets, Sealed Secrets, a CI step) that hasn't run or failed. Check that component:

```bash
kubectl get certificate,externalsecret -n <ns>
kubectl describe certificate <name> -n <ns>
```

No pod restart is needed: once the object exists, the kubelet retries and the pod starts.

## Fix: make it optional

If the app can start without it:

```yaml
volumes:
  - name: config
    configMap:
      name: app-config
      optional: true
```

The volume is then mounted as an empty directory when the ConfigMap is missing.

## Related: env vars instead of volumes

When the missing ConfigMap/Secret is referenced via `env.valueFrom` or `envFrom`, the pod shows `CreateContainerConfigError` instead; see [CreateContainerConfigError](/kubernetes/k8s-createcontainerconfigerror/). A missing *key* in an existing ConfigMap used as a volume with `items:` produces a different FailedMount message naming the key.
