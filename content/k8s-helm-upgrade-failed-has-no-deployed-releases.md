---
error: "Error: UPGRADE FAILED: \"myapp\" has no deployed releases"
error_full: |
  Error: UPGRADE FAILED: "myapp" has no deployed releases
cat: kubernetes
description: "helm upgrade found no release it can upgrade: the release doesn't exist in this namespace or cluster, or it was uninstalled with --keep-history so only an uninstalled record is left."
tldr: "Check the namespace and context first: `helm list -A` and `kubectl config current-context`. If the release was never installed there, use `helm upgrade --install myapp ./chart -n myns`. If `helm history myapp -n myns` shows `uninstalled`, the same command installs it again, or `helm rollback myapp <REVISION> -n myns` brings the old revision back."
keywords: helm upgrade failed has no deployed releases helm history helm rollback helm uninstall keep-history uninstalled wrong namespace --install --atomic --rollback-on-failure kubernetes
related: [k8s-helm-another-operation-is-in-progress, k8s-helm-cannot-re-use-a-name-that-is-still-in-use, k8s-error-from-server-alreadyexists]
---
## What it means

`helm upgrade` needs an existing release to upgrade. Helm stores every revision as a Secret in the release's namespace (`sh.helm.release.v1.<name>.v<N>`). You get this error when:

- there is no release with that name in the namespace Helm is looking at, or
- the latest revision is `uninstalled`, because someone ran `helm uninstall --keep-history`.

A failed first install used to be the classic cause. Current Helm 3 and Helm 4 releases can upgrade a release whose latest revision is `failed`, so if you see this error after a failed install, update Helm or use Fix 3.

## Step 1: look at the history

```bash
helm list -A                      # every namespace
helm history myapp -n myns
kubectl config current-context
```

`Error: release: not found` from `helm history` means the release isn't in that namespace. After an uninstall with kept history you see:

```text
REVISION  STATUS       CHART        DESCRIPTION
1         uninstalled  myapp-1.0.0  Uninstallation complete
```

Uninstalled releases don't always show in the list. Use `helm list --uninstalled -n myns`.

## Fix 1: wrong namespace or kube context

Helm releases are namespaced. Without `-n`, `helm upgrade` uses the current context's namespace. Pass the namespace the release was installed in:

```bash
helm upgrade myapp ./chart -n myns
```

## Fix 2: the release doesn't exist yet, or was uninstalled

`--install` installs the chart when there is nothing to upgrade. It works for a missing release and for one that is `uninstalled`:

```bash
helm upgrade --install myapp ./chart -n myns --create-namespace
```

To bring back an uninstalled release with its old chart and values, roll back to that revision instead:

```bash
helm rollback myapp 1 -n myns
```

## Fix 3: start clean

If the history is of no use to you, remove it and install again:

```bash
helm uninstall myapp -n myns
helm install myapp ./chart -n myns
```

If the first install failed, find out *why* before you retry: `kubectl get pods -n myns`, `kubectl describe pod ...`, and `kubectl get events -n myns --sort-by=.lastTimestamp`.

## If the status is pending

With `pending-install` or `pending-upgrade` (a previous Helm process was killed) you get [another operation is in progress](/kubernetes/k8s-helm-another-operation-is-in-progress/) instead.

## Prevent it in CI

```bash
helm upgrade --install myapp ./chart -n myns --create-namespace \
  --atomic --timeout 10m
```

- `--install` creates the release if it doesn't exist.
- `--atomic` rolls back a failed upgrade, and uninstalls a failed first install. Helm 4 renamed it to `--rollback-on-failure`; `--atomic` still works there but is deprecated.

## Last resort: delete the release secrets

Deleting `sh.helm.release.v1.myapp.*` Secrets makes Helm forget the release while the Kubernetes objects stay. A fresh `helm install` then fails with "resource already exists ... invalid ownership metadata" unless you delete those objects or adopt them. Use `helm uninstall` instead whenever possible.
