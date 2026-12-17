---
error: "MongooseError: The `uri` parameter to `openUri()` must be a string, got \"undefined\""
error_full: |
  MongooseError: The `uri` parameter to `openUri()` must be a string, got "undefined". Make sure the first parameter to `mongoose.connect()` or `mongoose.createConnection()` is a string.
      at NativeConnection.createClient (/app/node_modules/mongoose/lib/drivers/node-mongodb-native/connection.js)
      at Mongoose.connect (/app/node_modules/mongoose/lib/mongoose.js)
cat: database
description: "mongoose.connect() received undefined instead of a connection string. Almost always process.env.MONGO_URI (or similar) isn't set: dotenv wasn't loaded, loaded too late, looked in the wrong folder, or the variable name doesn't match."
tldr: "Load env vars before anything reads them: put `require('dotenv').config()` (or `import 'dotenv/config'`) at the very top of your entry file, keep `.env` in the directory you start node from, and make sure the name matches exactly, e.g. `MONGO_URI=mongodb://127.0.0.1:27017/app`. Debug with `console.log(process.env.MONGO_URI)`. On Node 20.6+ you can also run `node --env-file=.env server.js`."
keywords: mongooseerror the uri parameter to openuri must be a string got undefined mongoose.connect process.env undefined dotenv config .env mongo_uri mongodb_uri env-file node express vercel render heroku environment variables
related: [db-mongodb-operation-buffering-timed-out-after-10000ms, db-mongodb-mongoparseerror-invalid-scheme, db-mongodb-server-selection-timed-out]
---
## What it means

Your code calls something like:

```js
mongoose.connect(process.env.MONGO_URI);
```

and `process.env.MONGO_URI` is `undefined` at that moment. Mongoose checks the type before connecting and throws this error. The problem is not MongoDB itself; it's that the environment variable never reached your Node process.

Debug it right before the call:

```js
console.log('MONGO_URI =', process.env.MONGO_URI);
```

## Cause 1: dotenv isn't loaded (or is loaded too late)

Node does **not** read `.env` files on its own (unless you use `--env-file`, see below). With the `dotenv` package:

```bash
npm install dotenv
```

```js
// server.js: first lines
require('dotenv').config();
const mongoose = require('mongoose');

mongoose.connect(process.env.MONGO_URI);
```

With ES modules, `import` statements are hoisted and evaluated before your code runs, so calling `dotenv.config()` in the body is too late if an imported module (e.g. `./db.js`) reads `process.env` at import time. Use the side-effect import as the first import:

```js
import 'dotenv/config';
import { connectDB } from './db.js';
```

## Cause 2: .env is in a different folder

`dotenv.config()` looks for `.env` in the **current working directory** (where you ran `node`), not next to the script. Running `node src/server.js` from the project root finds `./.env`; running from `src/` doesn't. Either start from the right folder or give an explicit path:

```js
const path = require('path');
require('dotenv').config({ path: path.join(__dirname, '..', '.env') });
```

Also check the file is really named `.env` and not `.env.txt` (Windows Explorer hides extensions) and that it's not inside `.gitignore`-excluded folders that never got copied to the server.

## Cause 3: the variable name or syntax doesn't match

`MONGODB_URI` in `.env` but `MONGO_URI` in code is a very common mismatch. The `.env` line should look like:

```ini
MONGO_URI=mongodb://127.0.0.1:27017/myapp
# or Atlas
MONGO_URI=mongodb+srv://user:pass@cluster0.example.mongodb.net/myapp
```

No spaces around `=`, and no `export` or semicolons needed.

## Cause 4: deployment has no .env

`.env` usually isn't committed, so on Render, Railway, Vercel, Heroku, Docker or CI the variable must be set in the platform's environment settings. For Docker:

```bash
docker run --env-file .env myapp
```

or `env_file: .env` in a Compose service. Redeploy/restart after adding variables.

## Option: Node's built-in --env-file

Node.js 20.6 and newer can load the file without dotenv:

```bash
node --env-file=.env server.js
```

## Fail fast with a clear message

```js
const uri = process.env.MONGO_URI;
if (!uri) throw new Error('MONGO_URI is not set');
await mongoose.connect(uri);
```

If the URI is set but malformed, you'll get a different error such as [Invalid scheme](/database/db-mongodb-mongoparseerror-invalid-scheme/) instead.
