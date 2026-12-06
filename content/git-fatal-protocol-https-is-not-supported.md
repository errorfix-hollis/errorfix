---
error: "fatal: protocol 'https' is not supported"
error_full: |
  Cloning into 'project'...
  fatal: protocol ''https' is not supported
cat: git
description: "Git didn't recognise the URL scheme because the URL has an invisible or extra character in front of `https` (a stray quote, a pasted control character, a space), or the remote URL saved in the repo is malformed."
tldr: "Retype the URL by hand instead of pasting it: `git clone https://github.com/user/repo.git`. In Git Bash on Windows, paste with right-click or Shift+Insert, not Ctrl+V. For an existing repo, fix the stored remote: `git remote set-url origin https://github.com/user/repo.git`."
keywords: git fatal protocol https is not supported clone push git bash ctrl+v paste invisible character remote set-url url quote windows
related: [git-could-not-resolve-host, git-fatal-remote-not-found, git-could-not-read-from-remote-repository]
---
## What it means

Git picks a transport based on the text before `://`. It knows `https`, `http`, `ssh`, `git` and `file`. If the scheme it reads is anything else, even `https` with one extra invisible byte in front, it reports that protocol as unsupported. Look closely at the message: `''https'` (two quotes) or an odd gap before `https` shows there's something extra.

## Cause 1: Ctrl+V in Git Bash on Windows

The classic case. In Git Bash (mintty), pressing Ctrl+V can insert a literal control character before the pasted text. It's invisible in the terminal but becomes part of the URL.

Fix: delete the command and type the URL by hand, or paste with **right-click → Paste** or **Shift+Insert**.

## Cause 2: quotes or characters copied with the URL

Copying from a chat, document or web page can bring along smart quotes (`“https://...”`), zero-width spaces, or a leading space inside quotes:

```bash
git clone "https://github.com/user/repo.git"     # fine
git clone " https://github.com/user/repo.git"    # broken: space inside the quotes
git clone ‘https://github.com/user/repo.git’     # broken: curly quotes
```

Type plain ASCII quotes or none at all.

## Cause 3: a bad URL saved in the repository

If clone worked but `git push`/`git pull` fail, the stored remote URL is broken. Inspect it for hidden bytes:

```bash
git remote -v
git config --get remote.origin.url | od -c | head
```

`od -c` shows each byte; anything before `h t t p s` is the culprit. Replace the URL:

```bash
git remote set-url origin https://github.com/user/repo.git
git remote -v
```

Also check `.git/config` and your global config for `url.<base>.insteadOf` rules that rewrite URLs:

```bash
git config --show-origin --get-regexp 'url\..*insteadof'
```

## Cause 4: Git built without HTTPS support

Rare, but a minimal or self-compiled Git may lack the HTTPS helper. That usually shows up as `fatal: unable to find remote helper for 'https'` rather than this message. Install Git from your package manager (`sudo apt install git`) or the official installer, which include it.

## Cause 5: GUI tools and IDEs

If the error comes from an IDE or GUI client, the URL field there probably contains the stray character. Clear the field and type the URL again, or check the remote in the repository settings.

To decode a URL that was copied with `%`-escapes or other odd characters, the [URL encoder/decoder](/tools/url-encode-decode/) helps spot what's really there.
