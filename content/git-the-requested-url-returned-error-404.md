---
error: "fatal: unable to access: The requested URL returned error: 404"
error_full: |
  remote: Repository not found.
  fatal: unable to access 'https://github.com/user/repo.git/': The requested URL returned error: 404
cat: git
description: "The Git server answered 404 Not Found for the repository URL. Either the URL is wrong, or the repository is private and your credentials don't grant access, so the host pretends it doesn't exist."
tldr: "Check the URL with `git remote -v` and fix it with `git remote set-url origin https://github.com/OWNER/REPO.git`. If the repo is private, make sure your stored credential or token belongs to an account with access (clear the old one from the credential manager), or switch to SSH: `git remote set-url origin git@github.com:OWNER/REPO.git`."
keywords: git requested url returned error 404 repository not found unable to access private repo token github gitlab remote set-url clone push
related: [git-the-requested-url-returned-error-403, git-the-requested-url-returned-error-401, git-fatal-authentication-failed]
---
## What it means

Git talks to the remote over HTTPS and the server returned HTTP 404. GitHub, GitLab and Bitbucket return 404 (not 403) for private repositories you are not allowed to see, so that nobody can probe which private repos exist. That means a 404 has two very different causes: the URL really is wrong, or you are authenticated as the wrong user (or not at all).

## Cause 1: typo or renamed/moved repository

Print the URL Git is using:

```bash
git remote -v
```

Compare it with the "Clone" URL shown on the repository page. Common mistakes: wrong owner (your user instead of the organisation), wrong case or a missing `-`, or a repository that was renamed, transferred or deleted. Fix it:

```bash
git remote set-url origin https://github.com/OWNER/REPO.git
```

## Cause 2: private repo and wrong (or no) credentials

If the URL opens fine in your browser while logged in, Git is authenticating as someone else. Typical situations: you have two GitHub accounts, a cached credential belongs to an old account, or a fine-grained token was not granted access to this repository.

Test which identity is being sent by clearing the stored credential so Git asks again:

```bash
# Git Credential Manager / any helper
printf "protocol=https\nhost=github.com\n\n" | git credential reject
```

On Windows you can also remove the `git:https://github.com` entry in **Credential Manager**; on macOS, delete the `github.com` entry from **Keychain Access**.

Then retry and log in with an account that has access. When a token is used as the password, check that it:

- has the `repo` scope (classic token), or
- explicitly lists this repository with **Contents** permission (fine-grained token), and
- is authorised for the organisation if it uses SAML SSO.

## Cause 3: you need to be added to the repo

If you can't open it in the browser either, ask an owner to add you as a collaborator or to the team. For forks and pull requests, push to your own fork instead:

```bash
git remote add fork https://github.com/YOURUSER/REPO.git
git push fork my-branch
```

## Fix 4: use SSH instead of HTTPS

SSH avoids cached HTTPS credentials entirely and uses your key:

```bash
git remote set-url origin git@github.com:OWNER/REPO.git
ssh -T git@github.com     # shows which account the key belongs to
```

If `ssh -T` greets a different username than expected, the key is attached to the wrong account.

## Cause 5: wrong path on self-hosted servers

On GitLab, subgroups are part of the path (`gitlab.com/group/subgroup/repo.git`). On self-hosted servers behind a reverse proxy, a missing path prefix (for example `/gitlab/`) also produces 404. Copy the clone URL from the web UI rather than typing it.
