---
error: "TabError: inconsistent use of tabs and spaces in indentation"
cat: python
description: Your file mixes tab characters and spaces for indentation. Convert everything to spaces.
tldr: "Convert all tabs to 4 spaces: in VS Code use Ctrl+Shift+P → Convert Indentation to Spaces; on the command line `expand -i -t 4 file.py > tmp && mv tmp file.py`, then check that the blocks still line up."
keywords: taberror inconsistent tabs spaces indentation python 3 convert
related: [python-indentationerror-unexpected-indent]
---
## What it means

Python 3 refuses to guess how wide a tab is. If one block mixes tabs and spaces, it raises `TabError` instead of running code that might mean something different from what it looks like.

## Fix

Use spaces only (PEP 8 recommends 4 per level).

**VS Code:** Ctrl+Shift+P → *Convert Indentation to Spaces*, and set `"editor.insertSpaces": true`.

**PyCharm:** Edit → Convert Indents → To Spaces.

**Vim:** `:set expandtab` then `:retab`.

**Command line:**

```bash
expand -i -t 4 script.py > script_fixed.py && mv script_fixed.py script.py
```

`-i` converts only leading tabs, so tabs inside strings survive (it's a GNU option; macOS `expand` may not have it). The new file loses the executable bit, so run `chmod +x` again if the script needs it.

If you now get an `IndentationError`, the tabs were lined up with 8 spaces, not 4. Convert the original file with `-t 8` instead (get it back from Git or a backup, so keep one before you overwrite it), or fix those lines by hand.

## Find the tabs

```bash
grep -nP '\t' script.py
```

## Prevent it

Add an `.editorconfig` file to your project:

```ini
[*.py]
indent_style = space
indent_size = 4
```

Formatters like `black` or `ruff format` also keep indentation consistent. They can't repair a file that already raises `TabError`, because they refuse to parse it.
