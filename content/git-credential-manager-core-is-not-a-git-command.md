---
error: "git: 'credential-manager-core' is not a git command."
error_full: |
  git: 'credential-manager-core' is not a git command. See 'git --help'.
  git: 'credential-manager' is not a git command. See 'git --help'.
cat: git
description: "Your Git config names a credential helper (Git Credential Manager) that isn't installed or isn't on the PATH under that name. Git then falls back to prompting, or fails in non-interactive shells."
tldr: "See where the helper is set: `git config --show-origin --get-all credential.helper`. Point it at a helper that exists, e.g. `git config --global credential.helper manager` (Git for Windows / GCM installed), `osxkeychain` on macOS, or `store`/`cache` on Linux. Remove stale entries with `git config --global --unset-all credential.helper`."
keywords: git credential-manager-core is not a git command credential-manager credential helper git credential manager gcm wsl credential.helper manager osxkeychain store cache see git --help
related: [git-fatal-authentication-failed, git-password-authentication-removed, git-could-not-read-username-terminal-prompts-disabled]
---
## What it means

For `credential.helper = foo`, Git runs a program named `git-credential-foo`. If no such program is on the `PATH` (or in Git's exec path), Git prints `'credential-foo' is not a git command`.

Git Credential Manager (GCM) was originally called "Git Credential Manager Core" and installed as `git-credential-manager-core`; current releases use `git-credential-manager`. Old configs, guides and dotfiles still reference the old name, and copying a Windows `.gitconfig` to Linux or WSL brings along helper names that don't exist there.

## Step 1: find which config sets it

```bash
git config --show-origin --get-all credential.helper
```

You may see several entries from system, global (`~/.gitconfig`) and repo config. Git runs them in order, so a broken one prints the error even if another works.

Check what's installed:

```bash
git credential-manager --version        # current GCM
git credential-manager-core --version   # old name
which git-credential-manager git-credential-manager-core
```

## Fix 1: Windows (Git for Windows)

Git for Windows bundles GCM. Set the current name:

```bash
git config --global --unset-all credential.helper
git config --global credential.helper manager
```

If the system config (`C:\Program Files\Git\etc\gitconfig`) still has `manager-core`, edit it in an admin shell or reinstall/update Git for Windows, which rewrites it.

## Fix 2: macOS

Use the built-in Keychain helper, or install GCM:

```bash
git config --global credential.helper osxkeychain
# or
brew install --cask git-credential-manager
```

## Fix 3: Linux

Either install GCM and let it configure itself:

```bash
git-credential-manager configure
```

(after installing the package from the GCM releases page), or use a built-in helper:

```bash
git config --global credential.helper 'cache --timeout=3600'   # memory, 1 hour
git config --global credential.helper store                    # plain text in ~/.git-credentials
```

`store` saves tokens unencrypted; prefer `cache`, GCM, or SSH keys on shared machines.

## Fix 4: WSL using the Windows credential manager

In WSL you can reuse the Windows GCM. Its location depends on the Git for Windows version, so find it first:

```bash
ls "/mnt/c/Program Files/Git/mingw64/bin/" | grep credential
```

Then point Git at the exact file you found:

```bash
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"
```

The escaped space is needed because Git runs helper values through the shell.

## Fix 5: remove the helper entirely

If you use SSH remotes (`git@github.com:...`), you don't need a credential helper:

```bash
git config --global --unset-all credential.helper
git remote set-url origin git@github.com:OWNER/REPO.git
```

After fixing, run a `git fetch`; Git will prompt once and the helper will store the credential. For GitHub, use a personal access token or GCM's browser login, not your account password.
