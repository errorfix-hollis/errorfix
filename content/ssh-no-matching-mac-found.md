---
error: "Unable to negotiate: no matching MAC found"
error_full: |
  Unable to negotiate with 192.168.1.20 port 22: no matching MAC found. Their offer: hmac-sha1,hmac-md5
cat: ssh
description: "Your SSH client and the server share no message authentication (MAC) algorithm, usually because an old device only offers hmac-sha1/hmac-md5. Enable one of the server's MACs for that host only, or update the server."
tldr: "For that host only: `ssh -o MACs=+hmac-sha1 user@host`, or in `~/.ssh/config` add `Host oldbox` / `MACs +hmac-sha1`. List what your client supports with `ssh -Q mac`. The proper fix is updating the server's SSH software or its `MACs` line in sshd_config."
keywords: ssh unable to negotiate no matching mac found their offer hmac-sha1 hmac-md5 hmac-sha2-256 macs ssh -q mac ssh config sshd_config legacy router switch
related: [ssh-no-matching-cipher-found, ssh-no-matching-key-exchange-method-found, ssh-no-matching-host-key-type-found]
---
## What it means

SSH protects every packet with a MAC (message authentication code) algorithm, agreed during connection setup. The client sends its list, the server sends its list (`Their offer:`), and if no algorithm is in both, the connection stops before authentication.

Modern OpenSSH no longer offers old MACs like `hmac-md5` by default, and some hardened configs also drop `hmac-sha1`. Old routers, switches, NAS boxes and embedded devices often offer nothing else. The reverse happens too: a hardened server that only allows `*-etm@openssh.com` MACs rejects old clients.

See what your client supports:

```bash
ssh -Q mac
ssh -G user@host | grep -i '^macs'     # what it will offer to this host
```

## Fix 1: allow the server's MAC for that one host

Pick an algorithm from `Their offer:` that also appears in `ssh -Q mac`. Prefer `hmac-sha1` over `hmac-md5` if both are offered.

One-off:

```bash
ssh -o MACs=+hmac-sha1 admin@192.168.1.20
```

The `+` appends to the default list instead of replacing it.

Permanently, but only for that device, in `~/.ssh/config`:

```
Host oldswitch
    HostName 192.168.1.20
    User admin
    MACs +hmac-sha1
```

Old devices usually also need older ciphers, key exchange and host key types. If the next attempt fails with `no matching cipher found` or `no matching key exchange method found`, add those for the same host (see the related pages below).

`scp` and `sftp` accept the same option: `scp -o MACs=+hmac-sha1 file admin@192.168.1.20:`.

## Fix 2: the algorithm isn't in `ssh -Q mac`

If the server only offers something your client build doesn't include at all (for example `hmac-md5` or `hmac-ripemd160` on some distributions or FIPS-mode systems), adding it to the config won't help. Options:

- Update the device firmware so it offers SHA-2 MACs.
- Connect from a machine or container with a client build that still supports it.
- On FIPS systems, MD5-based MACs are blocked by policy on purpose.

## Fix 3: you control the server

Check what sshd allows:

```bash
sudo sshd -T | grep -i '^macs'
```

If `/etc/ssh/sshd_config` (or a file in `/etc/ssh/sshd_config.d/`) has a restrictive `MACs` line that your clients can't match, include a modern widely supported set:

```
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha2-256,hmac-sha2-512
```

Validate and reload:

```bash
sudo sshd -t && sudo systemctl reload ssh     # service is "sshd" on RHEL/Fedora
```

Keep an existing session open while you change this, so a mistake doesn't lock you out.

## Fix 4: old client, modern server

If you get this error from an old client (an outdated PuTTY, an old library such as early Paramiko/JSch, or an old OpenSSH), update the client. Weakening a modern server's MAC list to suit an old client is a last resort.
