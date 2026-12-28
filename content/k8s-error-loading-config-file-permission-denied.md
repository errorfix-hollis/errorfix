---
error: "error: error loading config file: permission denied"
error_full: |
  error: error loading config file "/etc/rancher/k3s/k3s.yaml": open /etc/rancher/k3s/k3s.yaml: permission denied
  error: error loading config file "/home/me/.kube/config": open /home/me/.kube/config: permission denied
  error: error loading config file "/etc/kubernetes/admin.conf": open /etc/kubernetes/admin.conf: permission denied
cat: kubernetes
description: "kubectl found a kubeconfig file but your user can't read it, usually because it belongs to root. Copy it to ~/.kube/config and make yourself the owner."
tldr: "Copy the admin config to your home and own it: `mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $(id -u):$(id -g) ~/.kube/config`, then `export KUBECONFIG=~/.kube/config`. With kubeadm the source is `/etc/kubernetes/admin.conf`. If `~/.kube/config` itself is owned by root, only the `chown` is needed."
keywords: kubectl error loading config file permission denied k3s.yaml kube config admin.conf kubeconfig k3s kubeadm chown write-kubeconfig-mode helm yaml
related: [k8s-connection-to-the-server-localhost-8080-was-refused, k8s-you-must-be-logged-in-to-the-server-unauthorized, k8s-error-no-context-exists-with-the-name]
---
## What it means

This is an ordinary file permission problem on your machine; kubectl hasn't contacted the cluster yet. The path in the message is the file it tried to open. kubectl uses the `--kubeconfig` flag, then the `KUBECONFIG` variable, then `~/.kube/config`.

```bash
echo "$KUBECONFIG"
ls -l ~/.kube/config
id -un
```

## Fix 1: k3s (`/etc/rancher/k3s/k3s.yaml`)

k3s writes its kubeconfig as root with mode 600. Give your user a private copy:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config
kubectl get nodes
```

The `kubectl` bundled with k3s reads `/etc/rancher/k3s/k3s.yaml` by default, so the `export` matters. Add it to `~/.bashrc` or `~/.zshrc` to keep it. The `cp` replaces an existing `~/.kube/config`, so back that up first if you use other clusters.

k3s renews the certificates in its own file when it starts, but not in your copy. If the copy stops working much later, copy it again.

You can instead make k3s write a readable file, in `/etc/rancher/k3s/config.yaml`:

```yaml
write-kubeconfig-mode: "0644"
```

Then run `sudo systemctl restart k3s`. This file gives full admin access to the cluster, so with 0644 every user on the machine is a cluster admin. Only do that on a personal test machine.

## Fix 2: kubeadm (`/etc/kubernetes/admin.conf`)

These are the commands `kubeadm init` prints at the end:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

If `KUBECONFIG` still points to `/etc/kubernetes/admin.conf`, run `unset KUBECONFIG` and remove the export from your shell profile.

## Fix 3: `~/.kube/config` is owned by root

This happens when the file was created with `sudo` and never handed over. Take back the whole folder:

```bash
sudo chown -R $(id -u):$(id -g) ~/.kube
chmod 600 ~/.kube/config
```

Avoid solving it with `sudo kubectl`: root has its own home directory and usually its own (or no) kubeconfig, so you'd swap this error for another one.

## Same prefix, different ending

`error loading config file` is followed by the real reason:

- `yaml: line 3: found a tab character that violates indentation`, or another `yaml:` message: the file is readable but not valid YAML. Fix that line. Kubeconfigs contain credentials, so check them locally rather than pasting them into a website.
- `read ...: is a directory`: the path is a folder. With Docker, this can happen when you bind-mount a kubeconfig that doesn't exist on the host and an empty directory is created in its place. Remove the directory and mount the real file.

If the file doesn't exist at all, the message is `error: stat <path>: no such file or directory` when you passed `--kubeconfig`. Correct the path.
