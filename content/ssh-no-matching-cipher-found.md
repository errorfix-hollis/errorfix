---
error: "no matching cipher found"
error_full: |
  Unable to negotiate with 192.168.1.20 port 22: no matching cipher found. Their offer: aes128-cbc,3des-cbc,aes256-cbc
cat: ssh
description: "The server only offers old encryption ciphers (usually CBC modes) that your OpenSSH client no longer enables by default. Enable one explicitly for that host, or upgrade the server."
tldr: "For that host only: `ssh -o Ciphers=+aes128-cbc user@host`, or add `Host oldbox` / `Ciphers +aes128-cbc` to `~/.ssh/config`. Pick a cipher from the server's \"Their offer\" list that `ssh -Q cipher` also shows. The real fix is updating the server's SSH firmware/software."
keywords: ssh unable to negotiate no matching cipher found their offer aes128-cbc 3des-cbc aes256-cbc ciphers ssh -Q cipher old router switch openssh
related: [ssh-no-matching-key-exchange-method-found, ssh-no-matching-host-key-type-found, ssh-bad-configuration-option]
---
## What it means

Before logging in, the SSH client and server must agree on a symmetric cipher. Modern OpenSSH clients only enable strong ciphers (like `chacha20-poly1305@openssh.com`, `aes*-ctr`, `aes*-gcm@openssh.com`) by default. Old devices such as routers, switches, NAS boxes and legacy servers often only offer CBC ciphers, which were removed from the default list because of known weaknesses. With no overlap, the connection stops.

The `Their offer:` part lists what the server supports. Compare it with what your client can use:

```bash
ssh -Q cipher
```

Choose a cipher that appears in both lists, preferring `aes256-cbc` or `aes128-cbc` over `3des-cbc`.

## Fix 1: enable the cipher for one connection

The `+` prefix adds the cipher to the defaults instead of replacing them:

```bash
ssh -o Ciphers=+aes256-cbc admin@192.168.1.20
```

`scp` and `sftp` accept the same option:

```bash
scp -o Ciphers=+aes256-cbc file.txt admin@192.168.1.20:/tmp/
```

## Fix 2: make it permanent for that host only

In `~/.ssh/config`:

```
Host oldswitch
    HostName 192.168.1.20
    User admin
    Ciphers +aes256-cbc
```

Then just `ssh oldswitch`. Keep this scoped to the legacy host; don't add weak ciphers under `Host *`.

## Combined errors

Old devices usually also need legacy key exchange and host key algorithms. After fixing the cipher you may see [no matching key exchange method found](/ssh/ssh-no-matching-key-exchange-method-found/) or [no matching host key type found](/ssh/ssh-no-matching-host-key-type-found/). Add each option the same way:

```
Host oldswitch
    HostName 192.168.1.20
    Ciphers +aes256-cbc
    KexAlgorithms +diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
```

Use values taken from each error's `Their offer:` list.

## If your client doesn't list the cipher at all

If `ssh -Q cipher` doesn't include anything from the server's offer, your OpenSSH build no longer supports it. Options: connect from an older client or a container with an older OpenSSH version, or use a different SSH client for that one device.

## Proper fix: update the server

If you control the server, update its SSH software or firmware so it offers modern ciphers. On an OpenSSH server, check `Ciphers` in `/etc/ssh/sshd_config`; removing an old restrictive `Ciphers` line lets it use the modern defaults. Test with `sudo sshd -t` before restarting the service.
