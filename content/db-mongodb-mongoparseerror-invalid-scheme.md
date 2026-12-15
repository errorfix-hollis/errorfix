---
error: "MongoParseError: Invalid scheme, expected connection string to start with \"mongodb://\" or \"mongodb+srv://\""
error_full: |
  MongoParseError: Invalid scheme, expected connection string to start with "mongodb://" or "mongodb+srv://"
      at new ConnectionString (/app/node_modules/mongodb-connection-string-url/lib/index.js:...)
      at parseOptions (/app/node_modules/mongodb/lib/connection_string.js:...)
cat: database
description: "The MongoDB Node.js driver (used by Mongoose) received a connection string that doesn't begin with `mongodb://` or `mongodb+srv://`. Usually the environment variable has extra quotes or whitespace, is a different value than you think, or the scheme is misspelled."
tldr: "Log the exact value: `console.log(JSON.stringify(process.env.MONGODB_URI))`. Remove surrounding quotes and spaces (especially with `docker run --env-file`, which keeps quotes literally), make sure `dotenv` is loaded before connecting, and use a valid URI such as `mongodb://127.0.0.1:27017/mydb` or `mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/mydb`."
keywords: mongoparseerror invalid scheme expected connection string to start with mongodb:// mongodb+srv:// mongoose connect env variable dotenv quotes whitespace docker env-file atlas uri node
related: [db-mongodb-connect-econnrefused-27017, db-mongodb-server-selection-timed-out, db-mongodb-bad-auth-authentication-failed]
---
## What it means

The driver checks the first characters of the URI before doing anything else. Anything other than exactly `mongodb://` or `mongodb+srv://` at position 0 fails this check, including a leading space or a quote character.

Print the value with `JSON.stringify` so invisible characters show up:

```js
console.log(JSON.stringify(process.env.MONGODB_URI));
// "\"mongodb://127.0.0.1:27017/app\""   <- literal quotes
// " mongodb://127.0.0.1:27017/app"      <- leading space
```

If it prints `undefined`, the variable isn't set at all; Mongoose then reports a different error (the `uri` parameter must be a string).

## Cause 1: quotes kept as part of the value

`docker run --env-file` and some hosting dashboards treat the whole right-hand side literally, quotes included:

```bash
# .env used with docker run --env-file
MONGODB_URI="mongodb://mongo:27017/app"   # value starts with "
```

Fix: write it without quotes in files used that way:

```bash
MONGODB_URI=mongodb://mongo:27017/app
```

The same applies to values pasted into Heroku, Render, Vercel, Railway or Kubernetes Secret dashboards: paste the bare URI, without quotes.

## Cause 2: a typo in the scheme

```text
mongo://localhost:27017/app        # wrong scheme
mongodb//localhost:27017/app       # missing colon
mongodb:/localhost:27017/app       # one slash
mongodb+srv:/cluster0.x.mongodb.net
http://localhost:27017             # not a MongoDB URI
localhost:27017/app                # no scheme at all
```

Correct forms:

```text
mongodb://127.0.0.1:27017/app
mongodb://user:pass@db1.example.com:27017,db2.example.com:27017/app?replicaSet=rs0
mongodb+srv://user:pass@cluster0.abcde.mongodb.net/app?retryWrites=true&w=majority
```

`mongodb+srv://` must use a hostname only, with no port.

## Cause 3: the string is built from pieces that are empty

Template strings with missing variables silently produce bad URIs:

```js
const uri = `${process.env.DB_SCHEME}${process.env.DB_HOST}/app`;
// "undefinedlocalhost/app"
```

Validate config at startup:

```js
const uri = process.env.MONGODB_URI;
if (!uri || !/^mongodb(\+srv)?:\/\//.test(uri)) {
  throw new Error(`Bad MONGODB_URI: ${JSON.stringify(uri)}`);
}
await mongoose.connect(uri);
```

## Cause 4: dotenv loaded too late or from the wrong folder

If `require('dotenv').config()` runs after the module that reads the variable, or the process starts in another directory, the variable is missing or comes from somewhere else (e.g. an old value exported in your shell). Load it first and point at the file explicitly if needed:

```js
require('dotenv').config({ path: __dirname + '/.env' });
```

Check `echo $MONGODB_URI` in the shell too: an exported shell variable takes precedence over `.env`, because dotenv doesn't override existing variables by default.

## Cause 5: special characters in the password

An `@`, `:` or `/` in the username or password confuses URI parsing (often producing a different parse error). Percent-encode them, e.g. with the [URL encoder](/tools/url-encode-decode/): `p@ss` becomes `p%40ss`.
