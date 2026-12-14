---
error: "SyntaxError: missing ) after argument list"
error_full: |
  Uncaught SyntaxError: missing ) after argument list
  /app/index.js:7
      console.log("Total: " total);
                  ^^^^^^^^^
  SyntaxError: missing ) after argument list
cat: javascript
description: "The JavaScript parser was reading the arguments of a function call and found something other than a comma or closing parenthesis: a missing +, comma or ), or a string broken by an unescaped quote."
tldr: "Go to the reported line and check the call's arguments: add the missing `+` or `,` between values, close every `(` and `{`, and escape quotes inside strings (or use template literals: `` `It's ${x}` ``). An editor with bracket matching or `node --check file.js` pinpoints it."
keywords: javascript syntaxerror missing ) after argument list unexpected string concatenation comma parenthesis unescaped quote template literal node chrome
related: [js-syntaxerror-unexpected-end-of-input, js-uncaught-syntaxerror-unexpected-token-lt, js-unexpected-token-in-json]
---
## What it means

When the parser sees `name(`, it expects arguments separated by commas and then `)`. If after an argument it finds anything else, it gives up with `missing ) after argument list` (that's the V8 wording used by Chrome and Node; Firefox shows the same text). Because the whole file fails to parse, nothing in it runs.

The location points at or just after the spot where the parser got confused. The actual mistake is usually on that line, sometimes on the line before.

Check a file without running it:

```bash
node --check app.js
```

## Cause 1: missing `+` in string concatenation

```javascript
console.log("Total: " total);      // SyntaxError
console.log("Total: " + total);    // fixed
console.log(`Total: ${total}`);    // template literal
```

## Cause 2: missing comma between arguments

```javascript
setTimeout(() => save() 500);      // SyntaxError
setTimeout(() => save(), 500);     // fixed
```

## Cause 3: unescaped quote inside a string

The string ends early and the rest looks like garbage:

```javascript
alert('It's done');        // the string is 'It'
alert("It's done");        // use the other quote type
alert('It\'s done');       // or escape it
alert(`It's done`);        // or a template literal
```

This is common when building HTML in JavaScript, or when a server template injects text with quotes into a script: `var name = '<%= user.name %>';` breaks for `O'Brien`. Serialize data with JSON instead: `var name = <%- JSON.stringify(user.name) %>;` (escape `<` too if the value can contain `</script>`).

## Cause 4: unbalanced parentheses or braces

Nested callbacks make it easy to lose one:

```javascript
items.forEach(function (item) {
  console.log(item);
};            // should be  });
```

Use your editor's bracket matching (VS Code highlights the matching bracket) or format the file with Prettier: if formatting fails, it reports the first unbalanced position.

## Cause 5: a statement inside an argument list

Arguments must be expressions. `if`, `for`, `var`/`let` and `return` are statements:

```javascript
console.log(if (ok) "yes");        // SyntaxError
console.log(ok ? "yes" : "no");    // ternary is an expression
```

## Cause 6: onclick and inline HTML attributes

```html
<button onclick="show("main")">Show</button>
```

The double quote inside closes the attribute. Use single quotes inside: `onclick="show('main')"`, or better, attach the handler with `addEventListener`.
