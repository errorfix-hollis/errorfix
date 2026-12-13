---
error: "no matching key exchange method found. Their offer: diffie-hellman-group1-sha1"
error_full: |
  Unable to negotiate with 192.168.1.1 port 22: no matching key exchange method found. Their offer: diffie-hellman-group1-sha1,diffie-hellman-group14-sha1
cat: ssh
description: "Your SSH client and the server share no key exchange (KEX) algorithm. Modern OpenSSH disables old SHA-1 based methods that legacy servers, routers and switches still only offer."
tldr: "Re-enable the algorithm the server offers, for that host only: `ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 user@host`, or add `KexAlgorithms +diffie-hellman-group1-sha1` under a `Host` block in `~/.ssh/config`. Long term, upgrade the server's SSH firmware/software."
keywords: ssh unable to negotiate no matching key exchange method found their offer diffie-hellman-group1-sha1 diffie-hellman-group14-sha1 KexAlgorithms legacy router switch cisco
related: [ssh-no-matching-host-key-type-found, ssh-kex-exchange-identification-connection-closed, ssh-bad-configuration-option]
---
## What it means

The first step of an SSH connection is agreeing on a key exchange algorithm. The client sends its list, the server sends its list (the part after `Their offer:`), and if there's no overlap the connection is aborted. Current OpenSSH clients no longer enable `diffie-hellman-group1-sha1` and other weak methods by default, while old devices (network gear, NAS boxes, old Linux/Unix servers) may offer nothing else.

The algorithm names in `Their offer:` tell you exactly what to enable. See what your client supports with:

```bash
ssh -Q kex
```

## Fix 1: enable the algorithm for one connection

The `+` prepends to the default list instead of replacing it:

```bash
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 admin@192.168.1.1
```

Same option works for `scp` and `sftp`:

```bash
scp -oKexAlgorithms=+diffie-hellman-group1-sha1 file.txt admin@192.168.1.1:/tmp/
```

## Fix 2: make it permanent for that host only

In `~/.ssh/config`:

```
Host oldswitch
    HostName 192.168.1.1
    User admin
    KexAlgorithms +diffie-hellman-group1-sha1
```

Then just `ssh oldswitch`. Keep it scoped to the `Host` that needs it — don't add weak algorithms under `Host *`.

## Fix 3: the next error appears (host key or cipher)

Old servers often fail at the next negotiation step too. Each message names its option:

- `no matching host key type found. Their offer: ssh-rsa,ssh-dss` → add `HostKeyAlgorithms +ssh-rsa` (and usually `PubkeyAcceptedAlgorithms +ssh-rsa` if you log in with an RSA key)
- `no matching cipher found. Their offer: aes128-cbc,3des-cbc` → add `Ciphers +aes128-cbc`

A full legacy block might look like:

```
Host oldswitch
    HostName 192.168.1.1
    KexAlgorithms +diffie-hellman-group1-sha1
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    Ciphers +aes128-cbc
```

If `ssh -Q kex` (or `ssh -Q cipher`) doesn't list the algorithm at all, your OpenSSH build no longer includes it and the `+` option won't help; use an older client or another SSH client for that device.

## Fix 4: system crypto policy (RHEL, Fedora, CentOS Stream)

On these distributions a system-wide crypto policy can block old algorithms even when you enable them in your config. The policy can be relaxed with `update-crypto-policies --set LEGACY`, but that weakens every TLS/SSH connection on the machine; prefer a per-host config or a separate client.

## Fix 5: upgrade the server (the real fix)

`diffie-hellman-group1-sha1` uses a 1024-bit group and SHA-1 and is considered weak. If you manage the device, update its firmware or SSH daemon, or enable modern algorithms (e.g. `curve25519-sha256`, `diffie-hellman-group14-sha256`) in its SSH settings so clients no longer need the workaround.
