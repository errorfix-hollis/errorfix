---
error: "Load key: error in libcrypto"
error_full: |
  Load key "/home/runner/.ssh/id_ed25519": error in libcrypto
  git@github.com: Permission denied (publickey).
  fatal: Could not read from remote repository.
cat: ssh
description: "OpenSSH found the key file but couldn't parse it. The file is usually damaged in transit: Windows line endings, a missing final newline, lost line breaks or a truncated copy, most often when the key comes from a CI secret or was pasted by hand."
tldr: "Check the key with `ssh-keygen -y -f ~/.ssh/id_ed25519`. Fix line endings and the final newline: `tr -d '\\r' < key > key.fixed && echo >> key.fixed`. In CI write the secret with `printf '%s\\n' \"$SSH_PRIVATE_KEY\" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519`. Convert PuTTY .ppk keys with `puttygen key.ppk -O private-openssh -o id_rsa`."
keywords: ssh load key error in libcrypto private key invalid format crlf newline github actions gitlab ci secret ssh-keygen -y puttygen ppk openssh private key base64 deploy key
related: [ssh-load-key-invalid-format, ssh-permission-denied-publickey, git-permission-denied-publickey]
---
## What it means

When `ssh` loads an identity it hands the file to the crypto library (OpenSSL/LibreSSL). `error in libcrypto` means that library rejected the contents. SSH then skips the key and you get `Permission denied (publickey)`.

The key itself is usually fine; the **file** is not. Test it directly, which prints the public key if the file is valid:

```bash
ssh-keygen -y -f ~/.ssh/id_ed25519
```

Check for the usual damage:

```bash
head -1 ~/.ssh/id_ed25519      # should be -----BEGIN OPENSSH PRIVATE KEY----- (or RSA/EC)
tail -c 50 ~/.ssh/id_ed25519 | od -c | tail -3   # look for \r and a final \n
wc -l ~/.ssh/id_ed25519        # a one-line key means line breaks were lost
```

## Cause 1: Windows line endings (CRLF)

Copying a key through Windows, a web form or some editors turns `\n` into `\r\n`. Strip them:

```bash
tr -d '\r' < ~/.ssh/id_ed25519 > /tmp/k && mv /tmp/k ~/.ssh/id_ed25519
chmod 600 ~/.ssh/id_ed25519
```

The [line ending inspector](/tools/line-ending-whitespace-inspector/) shows CRLF and trailing whitespace if you'd like to check visually (only use it with test keys, never paste a real private key into a website).

## Cause 2: missing final newline (CI secrets)

CI systems often trim the trailing newline from secrets. Some OpenSSH versions refuse a key whose last line `-----END ... KEY-----` isn't followed by a newline.

GitHub Actions:

```yaml
- run: |
    mkdir -p ~/.ssh
    printf '%s\n' "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_ed25519
    chmod 600 ~/.ssh/id_ed25519
```

GitLab CI: store the key as a variable of type **File** and ensure it ends with an empty line, or use the same `printf '%s\n'` trick. `echo "$KEY"` also adds a newline, but `echo -n` does not.

## Cause 3: line breaks were lost

If the secret was stored as a single line (spaces instead of newlines), the PEM body can't be decoded. Re-save the secret by pasting the whole file content including the BEGIN/END lines. A robust alternative is to store it base64-encoded:

```bash
base64 -w0 ~/.ssh/id_ed25519          # store this output as the secret (GNU base64)
echo "$SSH_KEY_B64" | base64 -d > ~/.ssh/id_ed25519
```

## Cause 4: wrong file (public key or PuTTY key)

- `IdentityFile` or `-i` pointing at the `.pub` file instead of the private key.
- A PuTTY key (first line `PuTTY-User-Key-File-...`). Convert it:

```bash
puttygen key.ppk -O private-openssh -o ~/.ssh/id_rsa
```

On Windows, use PuTTYgen: Load, then Conversions > Export OpenSSH key.

## Cause 5: truncated or edited key

A key that was cut off while copying, or edited by hand, can't be repaired. Generate a new one and register the public key where it's needed:

```bash
ssh-keygen -t ed25519 -C "deploy@ci"
```

After fixing the file, verify end to end:

```bash
ssh -T git@github.com
```
