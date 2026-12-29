---
error: "error: unable to upgrade connection: container not found"
error_full: |
  error: unable to upgrade connection: container not found ("app")
cat: kubernetes
description: "`kubectl exec`, `attach` or `cp` reached the kubelet, but the named container isn't running in that pod right now. It's crashing/restarting, hasn't started yet, already finished, or you asked for the wrong container name."
tldr: "Check the pod: `kubectl get pod <pod>` and `kubectl describe pod <pod>`. If it's in CrashLoopBackOff or Completed, read `kubectl logs <pod> --previous` instead of exec-ing. Pass the right container with `-c <name>` (list them with `kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'`). To debug a crashing container use `kubectl debug`."
keywords: kubectl exec error unable to upgrade connection container not found pod crashloopbackoff kubectl logs previous kubectl debug -c container name attach cp
related: [k8s-crashloopbackoff, k8s-a-container-name-must-be-specified-for-pod, k8s-unable-to-forward-port-because-pod-is-not-running]
---
## What it means

`kubectl exec` opens a streaming connection: the API server "upgrades" the HTTP request and proxies it to the kubelet on the pod's node, which starts the command inside the running container. The kubelet looked for the container and couldn't find a running instance, so the upgrade failed.

Other variants from the same step:

- `unable to upgrade connection: pod does not exist` — the pod was deleted or replaced (new name) between `get` and `exec`.
- `unable to upgrade connection: Forbidden (user=...)`: the kubelet refused the user named in the parentheses, usually the API server's own kubelet client. See [unable to upgrade connection: Forbidden](/kubernetes/k8s-unable-to-upgrade-connection-forbidden/).

## Step 1: look at the pod's state

```bash
kubectl get pod <pod> -o wide
kubectl describe pod <pod>
```

Check `STATUS`, `RESTARTS` and the container's `State` / `Last State` in `describe`.

## Cause 1: the container is crashing or restarting

During CrashLoopBackOff the container is down most of the time, so `exec` fails. You can't exec into something that isn't running. Read the logs of the last run instead:

```bash
kubectl logs <pod> -c <container> --previous
```

Then fix the crash (see [CrashLoopBackOff](/kubernetes/k8s-crashloopbackoff/)). To get a shell anyway, create a debug copy of the pod with a different command:

```bash
kubectl debug <pod> -it --copy-to=<pod>-debug --container=<container> -- sh
```

## Cause 2: the pod has finished (Job, Completed)

Containers of a completed Job pod have exited and can't be exec'd into. Use `kubectl logs`, or run the image interactively:

```bash
kubectl run tmp --rm -it --image=<image> -- sh
```

## Cause 3: wrong container name

In multi-container pods, `-c` must name a container that exists in that pod (init containers only run before the main ones):

```bash
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'
kubectl exec -it <pod> -c <container> -- sh
```

## Cause 4: the container hasn't started yet

Right after creation (image pull, init containers still running) the main container doesn't exist yet. Wait until it's ready:

```bash
kubectl wait --for=condition=Ready pod/<pod> --timeout=120s
```

## Cause 5: the image has no shell

If the container runs but `sh` doesn't exist (distroless images), you get a different error, along the lines of `executable file not found in $PATH`. Use an ephemeral debug container that shares the pod:

```bash
kubectl debug -it <pod> --image=busybox --target=<container>
```
