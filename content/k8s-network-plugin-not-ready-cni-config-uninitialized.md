---
error: "container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized"
error_full: |
  NAME     STATUS     ROLES           AGE   VERSION
  node-1   NotReady   control-plane   5m    v1.30.2

  Ready  False  KubeletNotReady  container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized
cat: kubernetes
description: "The node is NotReady because no working CNI (pod network) plugin is configured. On a fresh kubeadm cluster this simply means you haven't installed a network add-on yet; on an existing node the CNI config or binaries are missing or the CNI pod is failing."
tldr: "On a new cluster install a CNI add-on (Flannel, Calico, Cilium...) matching your `--pod-network-cidr`, e.g. `kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml`. Otherwise check `ls /etc/cni/net.d /opt/cni/bin` on the node, the CNI pods with `kubectl get pods -A -o wide`, then `sudo systemctl restart containerd kubelet`."
keywords: kubernetes k8s node notready networkpluginnotready cni plugin not initialized cni config uninitialized container runtime network not ready kubeadm flannel calico cilium /etc/cni/net.d /opt/cni/bin coredns pending containerd kubelet
related: [k8s-failedcreatepodsandbox, k8s-nodes-had-untolerated-taint, k8s-container-is-waiting-to-start]
---
## What it means

The kubelet asks the container runtime (containerd or CRI-O) whether pod networking is ready. The runtime looks for a CNI configuration in `/etc/cni/net.d/` and plugin binaries in `/opt/cni/bin/`. If none is usable, it reports `NetworkReady=false`, and the kubelet marks the node `NotReady`. Older Docker-based clusters showed the same condition as `network plugin is not ready: cni config uninitialized`.

Symptoms: `kubectl get nodes` shows `NotReady`, CoreDNS pods stay `Pending`, and the node has the taint `node.kubernetes.io/not-ready`.

See the condition:

```bash
kubectl describe node node-1 | grep -A8 Conditions
```

## Cause 1: no CNI installed yet (new kubeadm cluster)

`kubeadm init` deliberately does not install a pod network. Its output tells you to deploy one. Pick one add-on and use the CIDR you passed to `kubeadm init --pod-network-cidr`.

Flannel (expects `10.244.0.0/16` by default):

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

For Calico or Cilium, follow the install page of the version you choose (operator manifest or Helm chart), and set the pod CIDR to match. Use the [subnet calculator](/tools/subnet-calculator/) to check that the pod CIDR doesn't overlap your node or service networks.

Then watch the node turn Ready:

```bash
kubectl get pods -A -o wide | grep -Ei 'flannel|calico|cilium'
kubectl get nodes -w
```

## Cause 2: CNI pods crash on this node

If the CNI is installed but this node stays NotReady, its CNI DaemonSet pod is probably failing:

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=node-1
kubectl -n kube-flannel logs ds/kube-flannel-ds
```

Typical Flannel error: `Error registering network: failed to acquire lease: node "node-1" pod cidr not assigned`, which means the cluster was initialised without `--pod-network-cidr` (or a different one). Typical Calico errors relate to IP autodetection picking the wrong interface or BGP being blocked by a firewall.

## Cause 3: config or binaries missing on the node

On the node itself:

```bash
ls -l /etc/cni/net.d/      # should contain e.g. 10-flannel.conflist or 10-calico.conflist
ls /opt/cni/bin/           # should contain bridge, host-local, loopback, portmap...
```

- Empty `/opt/cni/bin`: install the standard CNI plugins package (on many distros `containernetworking-plugins` or `kubernetes-cni`), or copy them from the CNI plugins release.
- containerd looking elsewhere: check `bin_dir` / `conf_dir` in the CNI section of `/etc/containerd/config.toml`.
- Leftover config from an old CNI (e.g. you switched from Calico to Flannel): remove the stale files from `/etc/cni/net.d/`.

Restart the runtime and kubelet after fixing:

```bash
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

## Cause 4: after kubeadm reset / reinstall

`kubeadm reset` does not clean up CNI config. Old files in `/etc/cni/net.d/` and leftover interfaces (`cni0`, `flannel.1`) can break the new cluster. Remove them before re-running `kubeadm init`:

```bash
sudo rm -rf /etc/cni/net.d/*
sudo ip link delete cni0 2>/dev/null
sudo ip link delete flannel.1 2>/dev/null
```

## Don't just remove the taint

Removing the `not-ready` taint lets pods schedule, but they will fail with [FailedCreatePodSandbox](/kubernetes/k8s-failedcreatepodsandbox/) because there's still no network. Fix the CNI first.
