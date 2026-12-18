---
error: "ErrImageNeverPull: Container image is not present with pull policy of Never"
error_full: |
  NAME                     READY   STATUS              RESTARTS   AGE
  myapp-6d4f8b7c9d-x2k4p   0/1     ErrImageNeverPull   0          12s

  Warning  ErrImageNeverPull  kubelet  Container image "myapp:1.0" is not present with pull policy of Never
cat: kubernetes
description: "The pod uses `imagePullPolicy: Never`, so the kubelet will only use an image already in the node's container runtime, and that image isn't there. Typical with minikube, kind or k3s when the image was built with your local Docker instead of being loaded into the cluster."
tldr: "Load the image into the cluster node: `minikube image load myapp:1.0`, `kind load docker-image myapp:1.0`, or for k3s `docker save myapp:1.0 | sudo k3s ctr images import -`. Make sure the tag in the manifest matches exactly. Or push the image to a registry and use `imagePullPolicy: IfNotPresent`."
keywords: kubernetes errimageneverpull container image is not present with pull policy of never imagepullpolicy never minikube image load kind load docker-image k3s ctr images import local image
related: [k8s-imagepullbackoff, k8s-container-is-waiting-to-start, k8s-crashloopbackoff]
---
## What it means

With `imagePullPolicy: Never` the kubelet never contacts a registry. It looks for the image in the container runtime **on the node where the pod was scheduled**. If it isn't there, the container can't start and the pod shows `ErrImageNeverPull`.

Your laptop's Docker image cache is usually *not* the node's cache. minikube, kind and k3s nodes have their own runtime (often containerd), so `docker build` on the host doesn't make the image visible to them.

Confirm:

```bash
kubectl describe pod <pod> | grep -A3 Events
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'
```

## Fix 1: load the image into the cluster

minikube:

```bash
minikube image load myapp:1.0
minikube image ls | grep myapp
```

Or build straight into minikube's runtime:

```bash
eval $(minikube docker-env)     # only when minikube uses the docker runtime
docker build -t myapp:1.0 .
```

kind:

```bash
kind load docker-image myapp:1.0            # add --name <cluster> if not "kind"
docker exec -it kind-control-plane crictl images | grep myapp
```

k3s (containerd):

```bash
docker save myapp:1.0 | sudo k3s ctr images import -
sudo k3s crictl images | grep myapp
```

Plain containerd node (kubeadm):

```bash
sudo ctr -n k8s.io images import myapp.tar
```

Kubernetes uses containerd's `k8s.io` namespace; importing without `-n k8s.io` puts the image where the kubelet won't see it.

Then delete the pod so the ReplicaSet recreates it:

```bash
kubectl delete pod <pod>
```

## Fix 2: the tag doesn't match

The name must match exactly what's in the runtime. `myapp` in the manifest means `docker.io/library/myapp:latest`; if you loaded `myapp:1.0`, it won't match. Use the same explicit tag in both places, and avoid `:latest` for local images.

## Fix 3: multi-node clusters

The image must exist on every node that can run the pod. `kind load docker-image` loads into all nodes of the cluster by default; for other setups import it on each node, or pin the pod with a `nodeSelector` while testing. A registry is simpler at that point.

## Fix 4: use a registry instead

If the image is in a registry, `Never` is the wrong policy:

```yaml
containers:
  - name: myapp
    image: registry.example.com/myapp:1.0
    imagePullPolicy: IfNotPresent
```

If you omit `imagePullPolicy`, Kubernetes defaults to `Always` for `:latest` (or no tag) and `IfNotPresent` otherwise. If pulling then fails, see [ImagePullBackOff](/kubernetes/k8s-imagepullbackoff/).

## Architecture mismatch

On Apple Silicon, an image built for `arm64` loaded into an `amd64` node (or the reverse) loads fine but then crashes with `exec format error`. Build with `docker build --platform linux/amd64` for such nodes.
