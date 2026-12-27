---
error: "error: no context exists with the name: \"my-cluster\""
error_full: |
  error: no context exists with the name: "my-cluster"
cat: kubernetes
description: "kubectl couldn't find that context name in the kubeconfig it is reading: a typo, the context was never added (or was merged into a different file), or KUBECONFIG points somewhere else. Here's how to list, add and switch contexts correctly."
tldr: "List what kubectl actually sees: `kubectl config get-contexts -o name`. Use the exact name shown (cloud CLIs generate long names like `arn:aws:eks:...` or `gke_project_zone_name`). If it's missing, re-add credentials: `aws eks update-kubeconfig --name my-cluster --region eu-west-1`, `gcloud container clusters get-credentials my-cluster --region ...`, or `az aks get-credentials -g RG -n my-cluster`. Check `echo $KUBECONFIG` points at the right file(s)."
keywords: kubectl error no context exists with the name config use-context get-contexts kubeconfig KUBECONFIG merge eks update-kubeconfig gke get-credentials aks rename-context minikube kind docker desktop
related: [k8s-connection-to-the-server-localhost-8080-was-refused, k8s-you-must-be-logged-in-to-the-server-unauthorized, k8s-unable-to-connect-to-the-server-dial-tcp-i-o-timeout]
---
## What it means

A *context* in a kubeconfig file is a named combination of cluster, user and default namespace. `kubectl config use-context NAME`, `kubectl --context NAME ...` and tools like Helm or kubectx look the name up in the merged kubeconfig. This error means there's no entry called exactly that.

kubectl reads `~/.kube/config` by default, or every file listed in the `KUBECONFIG` environment variable (separated by `:` on Linux/macOS, `;` on Windows), merged together.

## Step 1: see the real context names

```bash
kubectl config get-contexts           # table, * marks the current one
kubectl config get-contexts -o name   # names only
kubectl config current-context
```

Names are case-sensitive and must match exactly. Cloud tools generate long names, so `my-cluster` isn't the context name:

- EKS: `arn:aws:eks:eu-west-1:123456789012:cluster/my-cluster`
- GKE: `gke_my-project_europe-west1_my-cluster`
- AKS: usually the cluster name (`my-cluster`)
- minikube: `minikube`; kind: `kind-<cluster>`; Docker Desktop: `docker-desktop`

Copy the name from the list:

```bash
kubectl config use-context gke_my-project_europe-west1_my-cluster
```

## Fix 1: give it a short name

```bash
kubectl config rename-context arn:aws:eks:eu-west-1:123456789012:cluster/my-cluster my-cluster
```

EKS can do this at creation: `aws eks update-kubeconfig --name my-cluster --region eu-west-1 --alias my-cluster`.

## Fix 2: the context was never added (new machine, CI, new shell)

Fetch credentials again; each tool writes a context into your kubeconfig and usually switches to it:

```bash
aws eks update-kubeconfig --name my-cluster --region eu-west-1
gcloud container clusters get-credentials my-cluster --region europe-west1 --project my-project
az aks get-credentials --resource-group my-rg --name my-cluster
minikube start          # or: minikube update-context
kind export kubeconfig --name my-cluster
```

## Fix 3: KUBECONFIG points at a different file

```bash
echo "$KUBECONFIG"
kubectl config view --minify      # what the current context resolves to
```

If you got a separate file (for example from a cluster admin or `k3s`'s `/etc/rancher/k3s/k3s.yaml`), either point at both:

```bash
export KUBECONFIG="$HOME/.kube/config:$HOME/Downloads/cluster.yaml"
kubectl config get-contexts
```

or merge them permanently:

```bash
cp ~/.kube/config ~/.kube/config.bak
KUBECONFIG="$HOME/.kube/config:$HOME/Downloads/cluster.yaml" \
  kubectl config view --flatten > /tmp/merged && mv /tmp/merged ~/.kube/config
chmod 600 ~/.kube/config
```

Watch for `sudo kubectl`: it reads root's `~/.kube/config`, not yours.

## Fix 4: CI and scripts

In CI the kubeconfig usually comes from a secret. Make sure the job writes it before kubectl runs and that the context name in your script matches the file. You can avoid hardcoding the name:

```bash
kubectl --kubeconfig ./ci-kubeconfig config get-contexts -o name
kubectl --kubeconfig ./ci-kubeconfig --context "$(kubectl --kubeconfig ./ci-kubeconfig config current-context)" get pods
```

Helm uses the same lookup: `helm --kube-context NAME` fails the same way if the name isn't in the kubeconfig.

## Validate the file

A YAML mistake can also hide contexts. Check the file with `kubectl config view` (it errors on invalid YAML) or the [YAML validator](/tools/yaml-validator/). Don't paste kubeconfigs into online tools: they contain credentials.
