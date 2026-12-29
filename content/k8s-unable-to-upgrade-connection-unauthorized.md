---
error: "error: unable to upgrade connection: Unauthorized"
error_full: |
  error: unable to upgrade connection: Unauthorized
cat: kubernetes
description: "kubectl exec, attach or port-forward failed because the kubelet on the node rejected the API server's credentials. It is usually an expired or mismatched apiserver-kubelet-client certificate, or kubelet auth settings; here's how to check and fix it."
tldr: "Your own kubectl login is fine (`kubectl get pods` works); the failing hop is API server to kubelet. On kubeadm clusters run `sudo kubeadm certs check-expiration`; if `apiserver-kubelet-client` is expired, run `sudo kubeadm certs renew all` and restart the control-plane static pods. Also check the kubelet's `authentication`/`authorization` settings and `--kubelet-client-certificate`/`--kubelet-client-key` on the API server."
keywords: kubectl exec unable to upgrade connection unauthorized kubelet apiserver-kubelet-client certificate expired kubeadm certs renew port-forward attach logs kubelet authentication webhook 401
related: [k8s-unable-to-upgrade-connection-forbidden, k8s-x509-certificate-has-expired-or-is-not-yet-valid, k8s-you-must-be-logged-in-to-the-server-unauthorized]
---
## What it means

`kubectl exec`, `attach`, `port-forward` (and `logs`) are proxied: kubectl talks to the API server, and the API server opens a connection to the **kubelet** on the pod's node (port 10250) to stream the session. "Unauthorized" here is an HTTP 401 from the kubelet: it didn't accept the credentials the API server presented.

That's why other commands work:

```bash
kubectl get pods             # works: only talks to the API server
kubectl exec -it mypod -- sh # fails: API server -> kubelet
```

Compare with `unable to upgrade connection: Forbidden`, where the kubelet accepted the identity but it lacks permission; the message names the user, usually the API server's kubelet client. And if `kubectl get pods` also fails with Unauthorized, the problem is your kubeconfig, not the kubelet.

## Cause 1: expired apiserver-kubelet-client certificate (kubeadm)

The API server authenticates to kubelets with a client certificate, on kubeadm clusters `/etc/kubernetes/pki/apiserver-kubelet-client.crt`. kubeadm certificates are valid for one year. Check on a control-plane node:

```bash
sudo kubeadm certs check-expiration
sudo openssl x509 -noout -enddate -in /etc/kubernetes/pki/apiserver-kubelet-client.crt
```

Renew:

```bash
sudo kubeadm certs renew all
```

The control-plane components only load new certificates on restart. They run as static pods, so restart them by moving their manifests out and back:

```bash
sudo mkdir -p /tmp/manifests
sudo mv /etc/kubernetes/manifests/*.yaml /tmp/manifests/
sleep 20
sudo mv /tmp/manifests/*.yaml /etc/kubernetes/manifests/
```

Repeat on every control-plane node. Upgrading the cluster with `kubeadm upgrade` also renews certificates.

## Cause 2: the kubelet doesn't trust the certificate's CA

The kubelet verifies client certificates against its `authentication.x509.clientCAFile` (kubeadm: `/etc/kubernetes/pki/ca.crt`, set in `/var/lib/kubelet/config.yaml`). If the cluster CA was regenerated, or the node was joined to a different cluster, the API server's certificate is signed by a CA the kubelet doesn't know.

On the node:

```bash
sudo grep -A6 authentication: /var/lib/kubelet/config.yaml
```

Make sure `clientCAFile` points to the current cluster CA, then `sudo systemctl restart kubelet`.

## Cause 3: API server isn't sending a client certificate

The API server needs these flags (kubeadm sets them in `/etc/kubernetes/manifests/kube-apiserver.yaml`):

```
--kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt
--kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key
```

If they're missing on a hand-built cluster and the kubelet has anonymous auth disabled, every request is 401.

## Cause 4: kubelet webhook authentication fails

With `authentication.webhook.enabled: true`, the kubelet validates bearer tokens by asking the API server (TokenReview). If the kubelet can't reach the API server or its own credentials have expired, validation fails. Check the kubelet logs on the pod's node:

```bash
sudo journalctl -u kubelet --since "15 min ago" | grep -iE 'auth|certificate|x509'
```

Expired kubelet client certificates are rotated automatically when `rotateCertificates: true`; if rotation has been broken for a while, the node also shows `NotReady`.

## Find the node involved

```bash
kubectl get pod mypod -o wide       # NODE column
```

If only pods on one node fail, focus on that node's kubelet config and certificates.
