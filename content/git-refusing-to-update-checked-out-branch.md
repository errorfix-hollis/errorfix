---
error: "remote: error: refusing to update checked out branch: refs/heads/main"
error_full: |
  remote: error: refusing to update checked out branch: refs/heads/main
  remote: error: By default, updating the current branch in a non-bare repository
  remote: is denied, because it will make the index and work tree inconsistent
  remote: with what you pushed, and will require 'git reset --hard' to match
  remote: the work tree to HEAD.
  To ssh://server/srv/app
   ! [remote rejected] main -> main (branch is currently checked out)
  error: failed to push some refs to 'ssh://server/srv/app'
cat: git
description: "You pushed to a repository that has a working tree, and the branch you pushed is the one checked out there. Git refuses because the files on disk would no longer match the branch."
tldr: "Push to a bare repository instead (`git init --bare app.git`), or on the target repo allow pushes that also update the files: `git -C /srv/app config receive.denyCurrentBranch updateInstead`. Alternatively push to a different branch: `git push origin main:incoming`."
keywords: git push refusing to update checked out branch remote rejected branch is currently checked out non-bare repository receive.denyCurrentBranch updateInstead bare repo deploy
related: [git-refusing-to-fetch-into-current-branch, git-failed-to-push-some-refs, git-remote-rejected-protected-branch]
---
## What it means

The remote you pushed to is a normal (non-bare) repository: it has a working directory with files checked out, and `main` is the checked-out branch. If Git moved `main` to your new commit, the files on disk and the index would still reflect the old commit, so the next `git status` there would show your whole push as "changes to undo". The default setting `receive.denyCurrentBranch=refuse` blocks this.

This usually comes up when using a server directory, a USB drive or a second clone on the same machine as a remote.

Check what kind of repo the remote is:

```bash
git -C /srv/app rev-parse --is-bare-repository   # false = has a working tree
```

## Fix 1: use a bare repository as the remote

A bare repo has no working tree, so any branch can be pushed. This is the normal setup for a shared or "central" repo:

```bash
# on the server
git clone --bare /srv/app /srv/app.git
# or start fresh: git init --bare /srv/app.git

# on your machine
git remote set-url origin ssh://server/srv/app.git
git push origin main
```

If you need the files deployed somewhere, check them out from the bare repo with a `post-receive` hook:

```bash
#!/bin/sh
# /srv/app.git/hooks/post-receive  (chmod +x)
git --work-tree=/var/www/app --git-dir=/srv/app.git checkout -f main
```

## Fix 2: let pushes update the working tree (updateInstead)

If you want the remote's files to follow every push (simple deploys, syncing two machines), run this **in the remote repository**:

```bash
git -C /srv/app config receive.denyCurrentBranch updateInstead
```

With `updateInstead` the push updates the branch *and* the working tree, but only if the remote working tree is clean. If someone edited files there, the push is rejected instead of overwriting them, so commit or discard those changes on the server first:

```bash
git -C /srv/app status
git -C /srv/app stash      # or commit
```

Avoid the values `ignore` or `warn`: they let the push through but leave the remote working tree stale, which is exactly the inconsistency the error protects against.

## Fix 3: push to a branch that isn't checked out

Push to a different branch name, then merge on the remote:

```bash
git push origin main:incoming
# on the remote
git -C /srv/app merge incoming
```

Or switch the remote repo to another branch (`git -C /srv/app switch --detach`) before pushing, though this is easy to forget.

## Fix 4: pull from the other side instead

For two working clones (e.g. laptop and desktop), it's often simpler to *pull* rather than push between them:

```bash
# on the machine with the checked-out branch
git pull laptop main
```

Pulling updates the working tree properly because it runs where the files live.
