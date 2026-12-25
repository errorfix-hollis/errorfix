---
error: "bash: syntax error near unexpected token"
error_full: |
  bash: syntax error near unexpected token `('
  ./script.sh: line 5: syntax error near unexpected token `$'\r''
  bash: syntax error near unexpected token `newline'
  ./deploy.sh: line 12: syntax error near unexpected token `fi'
cat: linux
description: "Bash's parser hit a token it didn't expect at that point: an unquoted parenthesis, a Windows line ending, a literal `<placeholder>`, or a missing `then`/`do`/`;`. The token in quotes tells you which."
tldr: "Look at the token: `('` means quote the filename or the script is run by the wrong shell; `$'\\r'` means Windows line endings (run `sed -i 's/\\r$//' script.sh`); `newline` means you typed a `<placeholder>` literally; `fi`/`done`/`then` means a missing `;` or keyword. Check scripts with `bash -n script.sh` and `shellcheck`."
keywords: bash syntax error near unexpected token ( newline $'\r' fi done then crlf windows line endings shellcheck bash -n sh dash parentheses filename quote
related: [linux-bad-interpreter-no-such-file, linux-permission-denied-running-script, linux-command-not-found]
---
## What it means

Bash read the command or script and, at the token shown in backquotes, found something that doesn't fit the grammar. The token in the message is the best clue; each common one has a typical cause.

Check a whole script without running it:

```bash
bash -n script.sh
shellcheck script.sh        # sudo apt install shellcheck
```

## Token `('`: unquoted parentheses

Parentheses are shell syntax. File names with them must be quoted or escaped:

```bash
rm My File (1).txt        # syntax error near unexpected token `('
rm "My File (1).txt"      # works
rm My\ File\ \(1\).txt    # also works
```

The same happens when pasting a URL or a regex with `(` unquoted. Wrap such arguments in single quotes.

In scripts, `(` errors also come from bash-only syntax run by another shell, for example arrays `arr=(a b c)` run with `sh script.sh`. On Debian/Ubuntu `sh` is dash, which reports `Syntax error: "(" unexpected`. Run it with bash:

```bash
bash script.sh
# or make sure line 1 is #!/bin/bash and run ./script.sh
```

## Token `$'\r'`: Windows line endings

The script was saved with CRLF line endings, so bash sees an extra carriage return (`\r`) on every line. Convert it:

```bash
sed -i 's/\r$//' script.sh
sed -i '' 's/\r$//' script.sh   # macOS (BSD sed)
# or
dos2unix script.sh
```

You can confirm with `file script.sh` ("with CRLF line terminators") or `cat -A script.sh` (lines end in `^M$`). Paste a script into the [line ending inspector](/tools/line-ending-whitespace-inspector/) to see them. To stop Git from re-adding them, add `*.sh text eol=lf` to `.gitattributes`.

## Token `newline`: a `<placeholder>` typed literally

Documentation writes `ssh-keygen -f <path>` or `git clone <url>`. Copying the angle brackets makes bash treat `<` and `>` as redirections with nothing after them:

```bash
git clone <https://github.com/user/repo.git>   # syntax error near unexpected token `newline'
git clone https://github.com/user/repo.git     # works
```

Replace the whole `<...>` including the brackets.

## Tokens `then`, `fi`, `do`, `done`, `else`: missing separator

`if`, `for` and `while` need a `;` or a newline before `then`/`do`:

```bash
if [ -f file ] then echo yes fi        # error
if [ -f file ]; then echo yes; fi      # correct

for f in *.txt do echo "$f" done       # error
for f in *.txt; do echo "$f"; done     # correct
```

`unexpected token 'fi'` or `'done'` can also mean an empty block (bash doesn't allow `then` followed directly by `fi`; put `:` inside), or an unclosed quote or `$(` earlier in the file that swallowed the keyword. The reported line is where bash noticed, not always where the mistake is: look a few lines above.

## Token in `.bashrc` or a sourced file

If the error appears on every new terminal, it comes from a startup file. The message includes the file and line, e.g. `/home/me/.bashrc: line 120: syntax error near unexpected token`. Fix that line, then reload with `source ~/.bashrc`.
