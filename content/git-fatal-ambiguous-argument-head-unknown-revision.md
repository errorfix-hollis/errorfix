---
error: "fatal: ambiguous argument 'HEAD': unknown revision or path not in the working tree."
error_full: |
  fatal: ambiguous argument 'HEAD': unknown revision or path not in the working tree.
  Use '--' to separate paths from revisions, like this:
  'git <command> [<revision>...] -- [<file>...]'
  fatal: ambiguous argument 'HEAD~1': unknown revision or path not in the working tree.
  fatal: ambiguous argument 'origin/main': unknown revision or path not in the working tree.
cat: git
description: "Git can't resolve the name you gave it as a commit, branch or file. Usually the repository has no commits yet, HEAD~1 goes back past the first commit, the branch was never fetched, or the clone is shallow."
tldr: "No commits yet: make one, or unstage with `git rm --cached <file>` instead of `git reset HEAD`. Undoing the only commit: `git update-ref -d HEAD`. Missing branch: `git fetch origin`, then use `origin/<branch>`. Shallow clone or CI: `git fetch --unshallow` (`fetch-depth: 0` in actions/checkout). Deleted file: put `--` before the path."
keywords: git fatal ambiguous argument head unknown revision or path not in the working tree head~1 head^ origin/main reset soft first commit shallow clone fetch-depth github actions
related: [git-fatal-bad-object, git-fatal-invalid-reference, git-pathspec-did-not-match]
---
## What it means

Commands such as `git log`, `git diff` and `git reset` accept both revisions and file paths. Git tried the word in quotes as a revision (commit, branch, tag), then as a file, and found neither. The word in quotes tells you which case below applies.

```bash
git rev-list --count HEAD              # how many commits are there?
git branch -a                          # which branches exist here?
git rev-parse --is-shallow-repository  # true = history is cut off
```

## Cause 1: 'HEAD' in a repository without commits

After `git init`, `HEAD` points to a branch that doesn't exist until the first commit. So `git reset HEAD file`, `git diff HEAD` and `git rev-parse HEAD` all fail. Make the first commit:

```bash
git add .
git commit -m "Initial commit"
```

If you only wanted to unstage a file before that commit:

```bash
git rm --cached file.txt      # add -r for a folder; the file stays on disk
```

## Cause 2: 'HEAD~1' or 'HEAD^' on the first commit

`git reset --soft HEAD~1` needs a parent commit, and the first commit has none. To undo the only commit and keep all files staged:

```bash
git update-ref -d HEAD
```

If you just want to change it, amend instead: `git commit --amend`. To see what the first commit contains, use `git show HEAD`, which doesn't need a parent.

## Cause 3: the branch isn't in your clone

`git log feature` or `git diff main..feature` fails if `feature` only exists on the server, or if the name is misspelled:

```bash
git fetch origin
git branch -a
git log origin/feature
git diff main..origin/feature
```

If `origin/main` itself is unknown, check `git remote -v` (is there a remote called `origin`?) and whether the default branch is `master` instead.

## Cause 4: shallow or single-branch clone (common in CI)

`git clone --depth 1` downloads one commit of one branch, so `HEAD~1` and other branches don't exist. Get the rest:

```bash
git fetch --unshallow              # full history of the current branch
git fetch origin feature:feature   # one extra branch
```

In GitHub Actions, `actions/checkout` fetches a single commit by default. Ask for everything:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
```

## Cause 5: the path was deleted or renamed

To see the history of a file that no longer exists, tell Git it's a path with `--`:

```bash
git log -- old/file.txt
```

The opposite problem, `both revision and filename`, happens when a branch and a file share a name. The same separator fixes it: `git log dev --` means the branch, `git log -- dev` means the file.

## In scripts

Test for a commit before using it:

```bash
if git rev-parse --verify -q HEAD >/dev/null; then
  git diff HEAD
fi
```
