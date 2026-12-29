---
error: "error: unable to upgrade connection: Forbidden"
error_full: |
  $ kubectl exec -it web-6d4b7c9f8-abcde -- sh
  error: unable to upgrade connection: Forbidden (user=kube-apiserver-kubelet-client, verb=create, resource=nodes, subresource=proxy)
cat: kubernetes
description: "kubectl exec, attach, port-forward or logs failed because the kubelet refused the API server's request (or RBAC refused yours). Usually the API server's kubelet-client identity lacks permission on the node. Grant it the kubelet-api-admin role or fix your own pods/exec RBAC."
tldr: "If the message says `user=kube-apiserver-kubelet-client`, bind that user to the built-in role: `kubectl create clusterrolebinding apiserver-kubelet-admin --clusterrole=system:kubelet-api-admin --user=kube-apiserver-kubelet-client`. If it names your own user or the error is `cannot create resource \"pods/exec\"`, grant `create` on `pods/exec` in a Role. Check with `kubectl auth can-i create pods/exec`."
keywords: kubernetes kubectl exec unable to upgrade connection forbidden kube-apiserver-kubelet-client nodes proxy system:kubelet-api-admin clusterrolebinding pods/exec rbac port-forward attach kubelet authorization webhook
related: [k8s-unable-to-upgrade-connection-container-not-found, k8s-error-from-server-forbidden, k8s-you-must-be-logged-in-to-the-server-unauthorized]
---
## What it means

`kubectl exec`, `attach`, `port-forward` and `logs` go through two hops:

1. **kubectl to API server**: checked by RBAC (`pods/exec`, `pods/portforward`, `pods/log`).
2. **API server to the kubelet** on the pod's node: the API server authenticates with a client certificate, and the kubelet asks the API server whether that identity may access `nodes/proxy` (and related subresources).

"unable to upgrade connection" means the second hop (the streaming connection) was refused. The text in parentheses tells you whose permission is missing. Kubernetes 1.32 and later print `subresource(s)=[proxy]` instead of `subresource=proxy`.

## Cause 1: the API server's kubelet client has no permission (most common)

```text
Forbidden (user=kube-apiserver-kubelet-client, verb=create, resource=nodes, subresource=proxy)
```

The kubelet runs with webhook authorization, and the identity the API server uses (`kube-apiserver-kubelet-client` on kubeadm clusters) isn't bound to a role that allows `nodes/proxy`. This happens on hand-built clusters, after restoring a cluster, or after someone deleted the binding.

**Fix:** bind it to the built-in role made for this:

```bash
kubectl create clusterrolebinding apiserver-kubelet-admin \
  --clusterrole=system:kubelet-api-admin \
  --user=kube-apiserver-kubelet-client
```

Use the user name exactly as printed in your error; on other distributions the client certificate may have a different common name. Verify:

```bash
kubectl auth can-i create nodes/proxy --as=kube-apiserver-kubelet-client
```

No restart is needed; retry `kubectl exec`.

## Cause 2: your own user lacks exec permission

The error then names your user or service account, or RBAC rejects it before the upgrade:

```text
Error from server (Forbidden): pods "web-..." is forbidden: User "dev@example.com" cannot create resource "pods/exec" in API group "" in the namespace "prod"
```

Check:

```bash
kubectl auth can-i create pods/exec -n prod
kubectl auth can-i create pods/portforward -n prod
```

**Fix:** grant it with a Role and RoleBinding (namespace-scoped):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-exec
  namespace: prod
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
  - apiGroups: [""]
    resources: ["pods/exec", "pods/attach", "pods/portforward"]
    verbs: ["create", "get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-exec
  namespace: prod
subjects:
  - kind: User
    name: dev@example.com
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-exec
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f pod-exec.yaml
```

The built-in `edit` and `admin` ClusterRoles already include exec; `view` does not.

## Cause 3: a policy engine or managed platform blocks exec

Admission/policy tools (OPA Gatekeeper, Kyverno) and some managed platforms can deny exec on certain namespaces even when RBAC allows it. The denial message usually names the policy. Ask the cluster admin or check the policy resources (`kubectl get constraints`, `kubectl get clusterpolicies`).

## Related errors

- `unable to upgrade connection: Unauthorized`: the kubelet didn't accept the API server's client certificate at all (expired or wrong CA). Check certificate expiry on the control plane: `sudo kubeadm certs check-expiration`.
- `unable to upgrade connection: container not found`: the container isn't running; see the related page.
