---
error: "FailedCreatePodSandBox: Failed to create pod sandbox"
error_full: |
  Warning  FailedCreatePodSandBox  12s (x4 over 50s)  kubelet  Failed to create pod sandbox: rpc error: code = Unknown desc = failed to setup network for sandbox "3f1c...": plugin type="calico" failed (add): error getting ClusterInformation: connection is unauthorized: Unauthorized
cat: kubernetes
description: "The kubelet could not create the pod's sandbox (the pause container plus its network namespace), so no app containers start. Almost always a CNI networking problem on that node, sometimes a missing pause image or a container runtime problem."
tldr: "Run `kubectl describe pod POD` and read the full FailedCreatePodSandBox message: it names the failing part. For `failed to setup network` errors check the CNI pods (`kubectl get pods -n kube-system -o wide`) on that node and restart them; for IP exhaustion free IPs or scale the subnet; for `failed to get sandbox image` make the pause image pullable. Check `journalctl -u kubelet` and `journalctl -u containerd` on the node."
keywords: kubernetes k8s failedcreatepodsandbox failed to create pod sandbox rpc error failed to setup network for sandbox cni calico flannel cilium aws vpc cni failed to assign an ip address pause image sandbox image containerd kubelet
related: [k8s-container-is-waiting-to-start, k8s-crashloopbackoff, k8s-imagepullbackoff]
---
## What it means

Before starting your containers, the kubelet asks the container runtime (containerd or CRI-O) to create a *pod sandbox*: a small `pause` container that holds the pod's network namespace. The runtime then calls the CNI plugin to give the pod an IP address. If either step fails, the event `FailedCreatePodSandBox` appears and the pod stays in `ContainerCreating`.

The useful part is the text after `desc =`. Get it with:

```bash
kubectl describe pod POD -n NS          # Events section
kubectl get events -n NS --field-selector reason=FailedCreatePodSandBox
kubectl get pod POD -n NS -o wide       # which node?
```

If only pods on one node fail, the problem is on that node.

## Cause 1: CNI plugin not running or unhealthy

Messages like `failed to setup network for sandbox`, `plugin type="calico" failed`, `failed to find plugin "..." in path [/opt/cni/bin]`, `no such file or directory` for a CNI socket, or `connection is unauthorized` (Calico) point to the CNI.

```bash
kubectl get pods -n kube-system -o wide | grep -E 'calico|flannel|cilium|weave|aws-node'
kubectl logs -n kube-system CNI_POD_ON_THAT_NODE
```

**Fix:**

- Restart the CNI pod on that node: `kubectl delete pod -n kube-system CNI_POD` (the DaemonSet recreates it).
- On a new cluster, make sure a CNI is installed at all and its config exists on the node in `/etc/cni/net.d/`.
- Flannel's `open /run/flannel/subnet.env: no such file or directory` means flannel isn't running on that node (or the cluster's pod CIDR doesn't match flannel's config).
- Calico `Unauthorized` errors usually mean the node's CNI token is stale; restarting the `calico-node` pod on that node refreshes it.

## Cause 2: no free IP addresses

On AWS EKS with the VPC CNI the message mentions `failed to assign an IP address to container`. The node reached its per-instance IP/ENI limit or the subnet is out of addresses. Other CNIs report IPAM errors such as `no IP addresses available in range set`.

**Fix:** lower pods per node or use larger instances, add subnets/IP space, or enable the CNI's prefix delegation feature. For host-local IPAM, stale IP reservations left after a crash can be removed from `/var/lib/cni/networks/<network>/` (only for IPs whose pods no longer exist).

## Cause 3: the pause (sandbox) image can't be pulled

```
failed to get sandbox image "registry.k8s.io/pause:3.9": failed to pull image ...
```

Air-gapped nodes or blocked registries can't fetch the pause image. **Fix:** allow access to the registry, or push the image to your mirror and point the runtime at it. For containerd, the setting is `sandbox_image` in `/etc/containerd/config.toml` (the exact section depends on the containerd version); restart containerd afterwards.

## Cause 4: container runtime problems

Errors mentioning `cgroup`, `runc`, `OCI runtime`, `context deadline exceeded` or a full disk come from the runtime itself. On the node:

```bash
journalctl -u kubelet --since "15 min ago"
journalctl -u containerd --since "15 min ago"
df -h /var/lib/containerd /var/lib/kubelet
```

A mismatch between the kubelet's and the runtime's cgroup driver (both should be `systemd` on systemd hosts) causes sandbox failures on freshly built nodes. Fix the config and restart both services.

## Cause 5: security policies and resource limits

`hostNetwork`, sysctls in `securityContext`, or a `RuntimeClass` that doesn't exist on the node also fail at sandbox creation. The message names the setting; remove it or define the RuntimeClass/allow the sysctl on the node.

If a single node keeps failing and you can't find the cause, cordon and drain it (`kubectl drain NODE --ignore-daemonsets --delete-emptydir-data`) and replace or reboot it.
