---
error: "Pod stuck in Terminating"
error_full: |
  $ kubectl get pods
  NAME                     READY   STATUS        RESTARTS   AGE
  web-7d4b9c8f6d-x2k9p     0/1     Terminating   0          3h
cat: kubernetes
description: "The pod has a deletion timestamp but hasn't been removed. Usually a finalizer is blocking it, the node it ran on is down or NotReady so the kubelet can't confirm the container stopped, or a volume can't be unmounted."
tldr: "Find out why with `kubectl describe pod <pod>` and `kubectl get pod <pod> -o jsonpath='{.metadata.finalizers}'`. Clear stuck finalizers: `kubectl patch pod <pod> -p '{\"metadata\":{\"finalizers\":null}}' --type=merge`. If the node is gone, force-delete: `kubectl delete pod <pod> --grace-period=0 --force`."
keywords: kubernetes pod stuck in terminating kubectl delete pod force grace-period=0 finalizers patch node notready kubelet volume unmount terminating forever
related: [k8s-namespace-stuck-in-terminating, k8s-multi-attach-error-for-volume, k8s-crashloopbackoff]
---
## What it means

Deleting a pod is a two-step process. The API server sets `metadata.deletionTimestamp` and the status shows `Terminating`. Then the kubelet on the pod's node stops the containers (sending SIGTERM, waiting up to `terminationGracePeriodSeconds`, then SIGKILL), cleans up volumes and tells the API server it's done. Only then — and only once the `metadata.finalizers` list is empty — is the object removed.

A pod stuck in `Terminating` means one of those steps isn't completing. Start here:

```bash
kubectl describe pod <pod> -n <ns>          # Events at the bottom
kubectl get pod <pod> -n <ns> -o jsonpath='{.metadata.finalizers}{"\n"}'
kubectl get pod <pod> -n <ns> -o wide       # which node?
kubectl get nodes
```

## Cause 1: the node is down or NotReady

If the node shows `NotReady` or `Unknown`, its kubelet can't report that the containers are gone, so the pod stays `Terminating` indefinitely (by design: Kubernetes can't be sure the process stopped). If the machine is really dead or removed:

```bash
kubectl delete pod <pod> -n <ns> --grace-period=0 --force
```

This removes the object from the API immediately **without** confirmation from the node. Only do it when you know the containers aren't running — for StatefulSets in particular, force-deleting a pod on a node that is still alive can lead to two pods with the same identity writing to the same storage.

If the node is permanently gone, delete the Node object too (`kubectl delete node <node>`), which lets its pods be garbage-collected.

## Cause 2: a finalizer is blocking deletion

If `.metadata.finalizers` is non-empty, some controller has to remove its entry first. If that controller was uninstalled or is broken, the pod waits forever. Once you've confirmed the controller is gone (or the cleanup it would do doesn't matter):

```bash
kubectl patch pod <pod> -n <ns> -p '{"metadata":{"finalizers":null}}' --type=merge
```

The same pattern applies to other stuck objects (PVCs with `kubernetes.io/pvc-protection`, custom resources). For whole namespaces, see the namespace guide.

## Cause 3: the container ignores SIGTERM or the grace period is long

If the node is healthy and there are no finalizers, check `terminationGracePeriodSeconds` and any `preStop` hook in the pod spec:

```bash
kubectl get pod <pod> -n <ns> -o jsonpath='{.spec.terminationGracePeriodSeconds}{"\n"}'
```

A pod with a 600-second grace period will legitimately sit in `Terminating` for 10 minutes if the app doesn't exit on SIGTERM. Fix the app to handle SIGTERM (a shell-form `CMD` in the Dockerfile often means PID 1 is `/bin/sh`, which doesn't forward signals — use the exec form `CMD ["myapp"]`), or shorten the grace period.

## Cause 4: volume unmount or runtime problems on the node

Events like `UnmountVolume.TearDown failed`, `device or resource busy`, or `failed to kill pod` point at the node itself. Check the kubelet logs there:

```bash
journalctl -u kubelet --since "30 min ago" | grep <pod>
```

Typical culprits are a hung NFS/CSI mount or a wedged container runtime. Restarting the CSI driver pod, or the kubelet/container runtime on that node, usually lets the pod finish terminating.

## A note on `--force`

`--grace-period=0 --force` is a last resort, not a first step. It hides the real cause (a broken controller, a dead node, a stuck mount), and the containers may keep running on the node if it's actually reachable.
