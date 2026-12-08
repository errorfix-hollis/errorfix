---
error: "MongooseError: Operation `users.find()` buffering timed out after 10000ms"
error_full: |
  MongooseError: Operation `users.findOne()` buffering timed out after 10000ms
      at Timeout.<anonymous> (node_modules/mongoose/lib/drivers/node-mongodb-native/collection.js)
cat: database
description: "Mongoose queued your query because the model's connection was never opened (or failed to open), and gave up after 10 seconds. The query itself is usually fine; the connection is the problem."
tldr: "Make sure `await mongoose.connect(process.env.MONGODB_URI)` runs (and succeeds) before any query, log connection errors with `mongoose.connection.on('error', console.error)`, and make sure the model is registered on the same mongoose instance/connection you connected. For Atlas, allow your IP in Network Access."
keywords: mongoose buffering timed out after 10000ms operation find findone insertone mongooseerror connect atlas ip whitelist createconnection bufferCommands nextjs serverless
related: [db-mongodb-server-selection-timed-out, db-mongodb-connect-econnrefused-27017, db-mongodb-bad-auth-authentication-failed]
---
## What it means

Mongoose lets you call `User.find()` before the connection is ready: it *buffers* the operation and runs it once connected. If the model's connection is not open within 10 seconds, the buffered operation fails with this error.

So the message really means "this model has no working connection". The cause is one of: you never connected, the connection failed, or the model is bound to a different connection than the one you opened.

## Cause 1: `mongoose.connect()` is never called, or not awaited

Check that your entry point actually connects before serving requests:

```js
const mongoose = require('mongoose');

async function main() {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log('MongoDB connected');
  app.listen(3000);
}
main().catch(err => { console.error(err); process.exit(1); });
```

If `MONGODB_URI` is `undefined` (missing `.env`, `dotenv` not loaded first), `connect()` rejects, and an un-awaited promise hides that, so you only see the buffering timeout later.

## Cause 2: the connection fails and the error is swallowed

Log connection events so you see the real error (auth failure, DNS, timeout):

```js
mongoose.connection.on('error', err => console.error('Mongo error:', err));
mongoose.connection.on('disconnected', () => console.warn('Mongo disconnected'));
```

Typical real errors behind the timeout:

- **MongoDB Atlas IP allowlist**: your server's IP is not in *Network Access*. Add it (or `0.0.0.0/0` for testing only).
- **Wrong credentials / special characters in the password**: URL-encode them (see the [URL encoder](/tools/url-encode-decode/)).
- **Local server not running** or listening on IPv4 only while `localhost` resolves to `::1`: use `mongodb://127.0.0.1:27017/mydb`.

Test the URI outside your app:

```bash
mongosh "$MONGODB_URI" --eval 'db.runCommand({ ping: 1 })'
```

## Cause 3: model registered on a different connection

With `mongoose.createConnection()`, models must be created on *that* connection. A model built with `mongoose.model()` uses the default connection, which you never opened:

```js
// wrong
const conn = mongoose.createConnection(uri);
const User = mongoose.model('User', userSchema);   // default connection, never opened

// right
const conn = mongoose.createConnection(uri);
const User = conn.model('User', userSchema);
```

The same happens when two copies of mongoose exist (e.g. a shared package with its own `mongoose` dependency, or a monorepo). Check with `npm ls mongoose` and dedupe so there is a single instance.

## Cause 4: serverless / Next.js API routes

In serverless functions each cold start needs a connection, and hot reload can create many. Cache the connection promise and await it in every handler:

```js
let cached = global._mongoose;
if (!cached) cached = global._mongoose = { promise: null };

export async function dbConnect() {
  if (!cached.promise) cached.promise = mongoose.connect(process.env.MONGODB_URI);
  return cached.promise;
}

// in each route handler
await dbConnect();
const users = await User.find();
```

## Fail fast instead of waiting 10 seconds

To get an immediate error instead of a buffered timeout, disable buffering globally (before defining models):

```js
mongoose.set('bufferCommands', false);
```

Queries then throw right away if the connection is not ready, which makes the ordering bug obvious.
