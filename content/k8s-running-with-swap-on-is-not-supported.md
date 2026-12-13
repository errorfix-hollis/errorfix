---
error: "running with swap on is not supported, please disable swap"
error_full: |
  [ERROR Swap]: running with swap on is not supported. Please disable swap
  [preflight] If you know what you are doing, you can make a check non-fatal with `--ignore-preflight-errors=...`
  failed to run Kubelet: running with swap on is not supported, please disable swap! or set --fail-swap-on flag to false
cat: kubernetes
description: "The kubelet (or kubeadm's preflight check) found active swap on the node. By default the kubelet refuses to start with swap enabled, because memory limits and eviction assume memory can't be swapped out."
tldr: "Turn swap off now with `sudo swapoff -a`, and permanently by commenting out swap lines in `/etc/fstab`: `sudo sed -i '/\\sswap\\s/ s/^/#/' /etc/fstab`. Then `sudo systemctl restart kubelet` (or re-run `kubeadm init`/`join`). Verify with `swapon --show` (no output = off)."
keywords: kubernetes kubelet running with swap on is not supported please disable swap kubeadm preflight ERROR Swap swapoff -a fstab fail-swap-on failSwapOn zram swap.img
related: [k8s-connection-to-the-server-localhost-8080-was-refused, k8s-network-plugin-not-ready-cni-config-uninitialized, k8s-pod-evicted-low-on-resource]
---
## What it means

The kubelet checks `/proc/swaps` at startup. If any swap device or file is active and the kubelet is configured with its default `failSwapOn: true`, it exits with this error and the node never becomes Ready. `kubeadm init` and `kubeadm join` run the same check as a preflight step (`[ERROR Swap]`).

See what's active:

```bash
swapon --show
cat /proc/swaps
free -h
```

## Fix 1: disable swap now

```bash
sudo swapoff -a
sudo systemctl restart kubelet
```

That only lasts until the next reboot.

## Fix 2: disable swap permanently

Comment out swap entries in `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i '/\sswap\s/ s/^/#/' /etc/fstab
grep swap /etc/fstab        # lines should now start with #
```

Ubuntu cloud/server installs often use a swap file (`/swap.img`); after commenting it out you can delete it:

```bash
sudo rm /swap.img
```

Reboot and confirm `swapon --show` prints nothing.

## Fix 3: swap that isn't in fstab

If swap comes back after reboot, something else enables it:

- **zram** (Fedora and some Ubuntu flavours, Raspberry Pi OS): check `swapon --show` for `/dev/zram0`. On Fedora, remove the generator package: `sudo dnf remove zram-generator-defaults`. On other systems disable the service that sets it up (e.g. `systemctl list-units | grep -i zram`).
- **systemd swap units**: list them with `systemctl list-units --type swap`, then mask the unit, e.g. `sudo systemctl mask dev-sda3.swap` (use the unit name shown).
- **Raspberry Pi OS dphys-swapfile**: `sudo dphys-swapfile swapoff && sudo systemctl disable dphys-swapfile`.

## Fix 4: kubeadm preflight

After disabling swap, run `kubeadm init` / `kubeadm join` again. You can skip the check with `--ignore-preflight-errors=Swap`, but then the kubelet itself will still fail to start unless you also configure it to allow swap (Fix 5).

## Fix 5: run with swap on purpose

Newer Kubernetes versions support swap on Linux nodes. To let the kubelet start with swap enabled, set this in the kubelet configuration (on kubeadm nodes `/var/lib/kubelet/config.yaml`):

```yaml
failSwapOn: false
```

Then `sudo systemctl restart kubelet`. How pods may actually use swap is controlled by `memorySwap.swapBehavior` and depends on your Kubernetes version — check the "Swap memory management" page of the Kubernetes documentation for your release before enabling it in production. The older command-line form is the `--fail-swap-on=false` kubelet flag.

## Check the node

```bash
sudo journalctl -u kubelet -n 50 --no-pager
kubectl get nodes
```

The node should move to `Ready` once the kubelet is running and the CNI plugin is installed.
