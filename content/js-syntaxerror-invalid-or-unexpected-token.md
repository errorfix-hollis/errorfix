---
error: "Uncaught SyntaxError: Invalid or unexpected token"
error_full: |
  Uncaught SyntaxError: Invalid or unexpected token (at app.js:12:15)
cat: javascript
description: "The JavaScript parser found a character it can't use at all: usually curly \"smart\" quotes, a string broken across lines, or an invisible Unicode character. Here is how to find the exact character and fix it."
tldr: "Go to the line and column in the message. Replace curly quotes (“ ” ‘ ’) with straight quotes, use a template literal (backticks) for strings that span lines, and remove invisible characters such as a zero-width space. Find them with `grep -nP '[^\\x00-\\x7F]' app.js`."
keywords: uncaught syntaxerror invalid or unexpected token javascript smart quotes curly quotes unterminated string literal zero width space u+200b nbsp bom chrome node
related: [js-syntaxerror-unexpected-identifier, js-syntaxerror-unexpected-end-of-input, js-uncaught-syntaxerror-unexpected-token-lt]
---
## What it means

This is V8's message (Chrome, Edge, Node.js) when the tokenizer meets a character or sequence that can't start any valid token. Unlike `Unexpected token '<'` or `Unexpected identifier`, the parser doesn't even know what the thing is. Because it fails while parsing, **nothing in that file runs**.

Firefox reports similar problems as `illegal character` or `unterminated string literal`.

Use the location: `app.js:12:15` is line 12, column 15. In DevTools, click the link to jump there.

## Cause 1: curly "smart" quotes

Code copied from Word, Google Docs, Slack, a blog or a PDF often has typographic quotes:

```js
const name = “Alice”;      // SyntaxError
const msg = ‘hi’;          // SyntaxError
```

### Fix 1

Replace them with straight quotes `"`, `'` or backticks. In VS Code, use **Find** (Ctrl+F) with regex enabled and search for `[“”‘’]`. Turn off "smart quotes" in the app you copy from, or paste through a plain-text editor.

## Cause 2: a string broken across lines

Normal string literals can't contain a raw line break:

```js
const html = "<div>
  hello
</div>";                    // SyntaxError
```

### Fix 2

Use a template literal, or `\n`:

```js
const html = `<div>
  hello
</div>`;

const text = "line one\nline two";
```

The same happens when a quote is missing, so the string runs to the end of the line.

## Cause 3: invisible characters

A zero-width space (U+200B) or a control character looks like nothing in the editor but breaks parsing. A non-breaking space (U+00A0) and a byte order mark (U+FEFF) are harmless here, because JavaScript treats them as whitespace. They usually come from copy-paste out of web pages and chat apps.

### Fix 3

Find any non-ASCII bytes:

```bash
grep -nP '[^\x00-\x7F]' app.js
```

Or paste the line into the [line ending and whitespace inspector](/tools/line-ending-whitespace-inspector/), which shows hidden characters. Delete the character and retype that part. VS Code highlights many of these by default (`editor.unicodeHighlight` settings).

## Cause 4: a character that isn't valid JavaScript

Examples: a stray `@` or `# ` outside a string, such as a Python-style `# comment` (`#name` without the space gives `Private field '#name' must be declared in an enclosing class` instead), a backslash at the start of a line, or `—` (em dash) instead of `-`:

```js
const total = price — discount;   // SyntaxError: em dash
```

### Fix 4

Replace it with the intended ASCII character, or put the text in a string.

## Cause 5: the file isn't JavaScript

A binary file or one saved in UTF-16 fails this way when it's loaded as a script. Open the URL from the Network tab and check what the browser actually received. If it starts with `<`, see the `Unexpected token '<'` guide instead.
