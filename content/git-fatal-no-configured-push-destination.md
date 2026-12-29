---
error: "fatal: No configured push destination."
error_full: |
  fatal: No configured push destination.
  Either specify the URL from the command-line or configure a remote repository using

      git remote add <name> <url>

  and then push using the remote name

      git push <name>
cat: git
description: "Your local repository has no remote that git push can use. Add one with git remote add origin <url>, then run git push -u origin main."
tldr: "Run `git remote -v`. If it prints nothing, create an empty repository on your Git host and run `git remote add origin <url>`, then `git push -u origin main`. Replace `main` with the branch shown by `git branch --show-current`."
keywords: git fatal no configured push destination git remote add origin git push specify the url from the command-line configure a remote repository
related: [git-no-upstream-branch, git-does-not-appear-to-be-a-git-repository, git-fatal-remote-not-found]
---
## What it means

You ran `git push` without saying where to push, and Git couldn't work it out. Usually the repository was created with `git init` and was never connected to GitHub, GitLab or another server. Your commits are safe locally.

Check first:

```bash
git remote -v
```

## Cause 1: no remote yet

`git remote -v` prints nothing. Create an empty repository on your Git host, without a README or license so the histories don't conflict, then:

```bash
git remote add origin https://github.com/USER/REPO.git
git push -u origin main
```

`-u` links your branch to the remote one, so a plain `git push` works from then on. Get the branch name with:

```bash
git branch --show-current
```

If you use the GitHub CLI, one command creates the repository, adds the remote and pushes:

```bash
gh repo create REPO --private --source=. --push
```

If the push fails with `src refspec main does not match any`, you either have no commits yet or your branch has another name.

## Cause 2: you're in a different repository

You may be in a nested folder where `git init` was run by accident. Print the root of the current repository:

```bash
git rev-parse --show-toplevel
```

If that's not the project you expected, `cd` to the right folder and push from there. Before you delete an accidental `.git` folder, check with `git log` that it has no commits you need.

## Cause 3: several remotes, but none is named origin

With exactly one remote, Git uses it whatever its name is. With two or more and none called `origin`, a branch without an upstream has no default, and you get this error even though `git remote -v` lists remotes.

Name the remote once and save it as the upstream:

```bash
git push -u github main
```

Or choose a default for all branches in this repository:

```bash
git config remote.pushDefault github
```

Or rename one of them:

```bash
git remote rename github origin
```

## Cause 4: the remote was removed

After `git remote remove origin`, the branch's upstream setting goes too. Add the remote again and push with `-u`:

```bash
git remote add origin https://github.com/USER/REPO.git
git push -u origin main
```

If you only wanted to change the address, you don't need to remove anything:

```bash
git remote set-url origin https://github.com/USER/NEW-REPO.git
```

## Similar errors

- `'origin' does not appear to be a git repository`: you ran `git push origin main`, but there's no remote called `origin`. The fix is the same as Cause 1.
- `The current branch main has no upstream branch`: the remote exists, but the branch isn't linked to it. Run `git push -u origin main`.
