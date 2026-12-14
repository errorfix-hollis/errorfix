---
error: "the object has been modified; please apply your changes to the latest version and try again"
error_full: |
  Error from server (Conflict): Operation cannot be fulfilled on deployments.apps "web": the object has been modified; please apply your changes to the latest version and try again
cat: kubernetes
description: "An update was sent with an old resourceVersion: someone else (a controller, another kubectl, an operator) changed the object after you read it. Kubernetes rejects the write with HTTP 409 Conflict to prevent overwriting their change."
tldr: "Re-read the object and retry. With kubectl, use `kubectl apply -f` (or `kubectl patch`) instead of `kubectl replace` with an exported file, and delete `metadata.resourceVersion` from saved YAML. In Go controllers wrap updates in `retry.RetryOnConflict` or use Patch instead of Update."
keywords: kubernetes kubectl operation cannot be fulfilled the object has been modified please apply your changes to the latest version conflict 409 resourceversion optimistic concurrency retry.RetryOnConflict controller-runtime operator
related: [k8s-error-from-server-alreadyexists, k8s-field-is-immutable, k8s-error-from-server-notfound]
---
## What it means

Every Kubernetes object has `metadata.resourceVersion`, which changes on every write. An *update* (PUT) includes the version you read. If the stored object has a newer version, the API server refuses with 409 Conflict and this message. This is optimistic concurrency: it stops you from silently overwriting changes made between your read and your write.

It's normal for this to happen occasionally on busy objects (Deployments being scaled by an HPA, objects reconciled by an operator, Nodes, objects with frequently changing `status`).

## Cause 1: `kubectl replace` or `kubectl edit` with stale data

`kubectl get -o yaml > web.yaml`, edit, then `kubectl replace -f web.yaml` sends the old `resourceVersion`. If anything changed the object meanwhile, it fails. Same with a `kubectl edit` session left open for a while.

Fixes:

```bash
# just retry with fresh data
kubectl edit deployment web

# or apply / patch, which don't require you to send the whole current object
kubectl apply -f web.yaml
kubectl patch deployment web -p '{"spec":{"replicas":3}}'
kubectl scale deployment web --replicas=3
```

If you keep exported YAML in Git, remove the server-managed fields (`metadata.resourceVersion`, `uid`, `creationTimestamp`, `managedFields`, `status`) so the files don't pin an old version.

## Cause 2: your controller/operator updates a cached object

In client-go or controller-runtime, objects from the informer cache can be out of date. A typical log line from an operator reconciler:

```
Reconciler error ... Operation cannot be fulfilled on myresources.example.com "foo": the object has been modified
```

Usually it's harmless: returning the error requeues the request and the next reconcile reads the fresh object. To handle it explicitly, re-read and retry:

```go
import "k8s.io/client-go/util/retry"

err := retry.RetryOnConflict(retry.DefaultRetry, func() error {
    var dep appsv1.Deployment
    if err := c.Get(ctx, key, &dep); err != nil {
        return err
    }
    dep.Spec.Replicas = ptr.To[int32](3)
    return c.Update(ctx, &dep)
})
```

Or use a patch, which doesn't send `resourceVersion` and therefore doesn't conflict on unrelated changes:

```go
orig := dep.DeepCopy()
dep.Spec.Replicas = ptr.To[int32](3)
err := c.Patch(ctx, &dep, client.MergeFrom(orig))
```

Update `status` through the status subresource (`c.Status().Update` / `c.Status().Patch`) so spec and status writers don't keep colliding.

## Cause 3: two tools managing the same field

An HPA and your CI pipeline both setting `replicas`, or two operators reconciling the same object, will fight and conflict repeatedly. Make one owner per field: e.g. remove `replicas` from the manifest when an HPA manages it. Check who manages what with:

```bash
kubectl get deployment web -o yaml --show-managed-fields
```

## Cause 4: CI/CD scripts doing get-modify-replace

Scripts that read an object, change it with `sed` or `yq`, then `kubectl replace` should switch to `kubectl apply`, `kubectl patch` or `kubectl set image deployment/web app=myimage:1.2`, or retry on conflict.
