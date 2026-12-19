---
error: "error: unable to forward port because pod is not running. Current status=Pending"
error_full: |
  error: unable to forward port because pod is not running. Current status=Pending
  error: unable to forward port because pod is not running. Current status=Failed
  error: unable to forward port because pod is not running. Current status=Succeeded
cat: kubernetes
description: "kubectl port-forward only works with a pod in phase Running. The pod you targeted is still Pending (not scheduled or still pulling its image), has finished (Succeeded), or crashed (Failed)."
tldr: "Check the pod: `kubectl get pod <name> -o wide` and `kubectl describe pod <name>` (read Events). Fix the scheduling/image problem, or forward to the workload instead of a fixed pod name so kubectl picks a running pod: `kubectl port-forward deploy/myapp 8080:80` or `kubectl port-forward svc/myapp 8080:80`."
keywords: kubectl port-forward unable to forward port because pod is not running current status pending failed succeeded completed deployment service svc pod name changed rollout
related: [k8s-crashloopbackoff, k8s-container-is-waiting-to-start, k8s-imagepullbackoff]
---
## What it means

`kubectl port-forward` tunnels a local port to a port inside one specific pod. Before connecting it checks the pod's **phase**, and refuses unless it is `Running`. The `Current status=` value is that phase:

- **Pending**: the pod exists but its containers haven't started: not scheduled yet, waiting for a volume, or pulling the image.
- **Succeeded**: all containers exited with code 0 (a Job, or a pod whose main process ended).
- **Failed**: containers exited with an error and won't be restarted.

## Step 1: look at the pod

```bash
kubectl get pod <pod> -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>     # read the Events at the bottom
kubectl logs <pod> -n <namespace> --all-containers
```

## Cause 1: Pending, the pod hasn't been scheduled

Events like `0/3 nodes are available: insufficient cpu`, `untolerated taint` or `pod has unbound immediate PersistentVolumeClaims` mean the scheduler has no node for it. Fix the resources, tolerations or PVC, and the pod becomes Running.

## Cause 2: Pending, still starting

Right after `kubectl apply` or a rollout the pod is Pending while the image is pulled. Wait for it, then forward:

```bash
kubectl wait --for=condition=Ready pod/<pod> -n <namespace> --timeout=120s
kubectl port-forward pod/<pod> 8080:80 -n <namespace>
```

If it stays in `ContainerCreating` or `ErrImagePull`/`ImagePullBackOff`, `describe` shows the reason (wrong image tag, missing pull secret, ConfigMap/Secret not found).

## Cause 3: you're using an old pod name

Deployments replace pods on every rollout. A pod name you copied earlier may now belong to a pod that is terminating or gone, or to a failed one left from a previous ReplicaSet.

### Fix: forward to the Deployment or Service

```bash
kubectl port-forward deploy/myapp 8080:80 -n <namespace>
kubectl port-forward svc/myapp 8080:80 -n <namespace>
```

kubectl resolves these to one running pod at start-up. Note it still pins that single pod: if the pod is restarted the forward breaks and you need to run the command again.

## Cause 4: Succeeded or Failed

A pod in `Succeeded` has nothing left to connect to: its process exited. Typical reasons:

- It's a **Job / CronJob** pod. Those are meant to finish; port-forward isn't useful there.
- The container's command runs and exits (e.g. `command: ["echo", "hi"]`, or a server that daemonises and returns). The main process must stay in the foreground.

For `Failed`, check why the container died:

```bash
kubectl logs <pod> -n <namespace> --previous
kubectl get pod <pod> -n <namespace> -o jsonpath='{.status.containerStatuses[*].state}'
```

A pod with `restartPolicy: Never` stays Failed; under a Deployment it would be restarted (and you'd usually see `CrashLoopBackOff`).

## Cause 5: wrong namespace or context

If a pod with the same name exists in a different namespace or cluster, you may be looking at one and forwarding to another. Be explicit:

```bash
kubectl config current-context
kubectl get pods -A | grep myapp
kubectl port-forward -n staging deploy/myapp 8080:80
```

Once the pod shows `Running` and `READY 1/1`, port-forward connects and prints `Forwarding from 127.0.0.1:8080 -> 80`.
