---
error: "Makefile: *** missing separator. Stop."
error_full: |
  Makefile:2: *** missing separator.  Stop.
  Makefile:2: *** missing separator (did you mean TAB instead of 8 spaces?).  Stop.
cat: linux
description: "make can't parse the line named in the error. Almost always a command is indented with spaces instead of a tab character. Replace the leading spaces with one tab."
tldr: "Go to the line number in the message and replace the leading spaces with a real tab. To fix a file indented with 4 spaces: `perl -pi -e 's/^ {4}/\\t/' Makefile` (Linux and macOS). Check with `cat -et Makefile`: a correct command line starts with `^I`."
keywords: makefile missing separator stop did you mean tab instead of 8 spaces tabs vs spaces recipe vscode vim expandtab cat -et recipeprefix gnu make
related: [linux-syntax-error-near-unexpected-token, linux-bad-interpreter-no-such-file, python-taberror-inconsistent-use-of-tabs]
---
## What it means

Every command in a make rule must start with a tab. If a line starts with spaces, make doesn't see it as a command. It then looks for a separator such as `:` or `=`, finds none, and stops. The number after `Makefile:` is the line.

```make
all:
    echo hi      # 4 spaces: missing separator
```

## Step 1: make the whitespace visible

Tabs and spaces look the same in most editors. This works on Linux and macOS:

```bash
cat -et Makefile
```

```
all:$
    echo hi$        <- spaces: wrong
^Iecho hi$          <- ^I is a tab: right
```

You can also paste the file into the [line ending and whitespace inspector](/tools/line-ending-whitespace-inspector/).

## Fix 1: replace the spaces with a tab

For one line, delete the indentation and press Tab, provided your editor inserts real tabs. For a whole file indented with 4 spaces:

```bash
perl -pi -e 's/^ {4}/\t/' Makefile
```

Change the `4` if the file uses 2 or 8. This changes every line that starts with that many spaces, so check the result with `git diff`.

Code copied from a web page, a chat or a PDF often has its tabs converted to spaces, which is why a Makefile that "looks identical" can fail.

## Fix 2: stop your editor from inserting spaces

**.editorconfig** (many editors support it, some through a plugin):

```ini
[Makefile]
indent_style = tab
```

**VS Code**, in `settings.json`:

```json
"[makefile]": {
  "editor.insertSpaces": false,
  "editor.detectIndentation": false
}
```

**Vim**, in `~/.vimrc`:

```vim
autocmd FileType make setlocal noexpandtab
```

## Cause 2: the line isn't a rule or a command

If the line has a tab, or isn't meant to be a command, look for something that doesn't belong in a Makefile:

- **Merge conflict markers** such as `<<<<<<< HEAD`. Resolve the conflict and remove them.
- **A shell command outside a rule.** `echo hi` at the start of a line isn't valid. Move it under a target.

## Alternatives without tabs

A short rule can go on one line, after a semicolon:

```make
hello: ; @echo hello
```

GNU make can also use another character instead of the tab:

```make
.RECIPEPREFIX = >
all:
> @echo hi
```

This needs GNU make 3.82 or newer. The `make` that comes with macOS is 3.81, so avoid it in projects that Mac users build. Check yours with `make --version`.

## Related message: "recipe commences before first target"

This is the reverse problem: a line starts with a tab, but there's no target above it. Remove the tab, or add the missing target line.
