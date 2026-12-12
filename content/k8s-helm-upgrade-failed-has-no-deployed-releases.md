---
error: "Error: UPGRADE FAILED: \"myapp\" has no deployed releases"
error_full: |
  Error: UPGRADE FAILED: "myapp" has no deployed releases
cat: kubernetes
description: "Helm found history for the release but no revision in the deployed state, usually because the first install failed, so it has nothing to upgrade from."
tldr: "Inspect with `helm history myapp -n myns` and `helm list -a -n myns`. If only failed revisions exist, remove them with `helm uninstall myapp -n myns` and install again. If an older revision was deployed, `helm rollback myapp <REVISION> -n myns` first. Use `--atomic` on install/upgrade so failed attempts roll back."
keywords: helm upgrade failed has no deployed releases helm history helm rollback helm uninstall failed release pending-install --atomic --install kubernetes
related: [k8s-helm-another-operation-is-in-progress, k8s-helm-cannot-re-use-a-name-that-is-still-in-use, k8s-error-from-server-alreadyexists]
---
## What it means

Helm 3 stores every revision of a release as a Secret in the release's namespace (`sh.helm.release.v1.<name>.v<N>`). An upgrade starts from the latest revision with status `deployed`. If every revision is `failed`, `superseded` without a deployed one, or the history was pruned, Helm refuses with this error.

## Step 1: look at the history

```bash
helm list -a -n myns              # -a shows failed/pending releases too
helm history myapp -n myns
kubectl get secrets -n myns -l owner=helm,name=myapp
```

Typical output when the first install failed:

```text
REVISION  STATUS   CHART          DESCRIPTION
1         failed   myapp-1.0.0    Release "myapp" failed: timed out waiting for the condition
```

## Fix 1: first install failed — uninstall and reinstall

There's no good revision to keep, so start clean:

```bash
helm uninstall myapp -n myns
helm install myapp ./chart -n myns
```

Before reinstalling, find out *why* it failed, or it will fail again: `kubectl get pods -n myns`, `kubectl describe pod ...`, and `kubectl get events -n myns --sort-by=.lastTimestamp`. Common reasons: image pull errors, failing readiness probes with `--wait`, a hook Job that never completes.

If `helm uninstall` leaves resources behind (for example PVCs, or objects with `helm.sh/resource-policy: keep`), delete or reuse them deliberately.

## Fix 2: a deployed revision exists further back

If the history shows something like `3 deployed ... 4 failed ... 5 failed` but the deployed revision got lost to pruning or manual Secret deletion, roll back to the last good one you can see:

```bash
helm rollback myapp 3 -n myns
helm upgrade myapp ./chart -n myns
```

## Fix 3: wrong namespace or kube context

Helm releases are namespaced. Running `helm upgrade` without `-n` uses the current context's namespace, which may hold a different (broken) release with the same name. Always pass `-n` and check `kubectl config current-context`.

## Fix 4: release stuck in pending state

If the status is `pending-install` or `pending-upgrade` (a previous Helm process was killed), you'll usually see `another operation (install/upgrade/rollback) is in progress` instead. Roll back or uninstall as described on that page, then upgrade.

## Prevent it in CI

```bash
helm upgrade --install myapp ./chart -n myns --create-namespace \
  --atomic --timeout 10m
```

- `--install` creates the release if it doesn't exist.
- `--atomic` rolls back (or uninstalls, on first install) when the operation fails, so you're not left with a release that has only failed revisions.
- `--history-max` (default 10) limits stored revisions. Keep it high enough that a deployed revision stays in history.

## Last resort: delete the release secrets

Deleting `sh.helm.release.v1.myapp.*` Secrets makes Helm forget the release while the Kubernetes objects stay. A fresh `helm install` then fails with "resource already exists ... invalid ownership metadata" unless you delete those objects or adopt them. Use `helm uninstall` instead whenever possible.
