---
error: "MongoServerError: not authorized on db to execute command"
error_full: |
  MongoServerError: not authorized on mydb to execute command { find: "users", filter: {}, lsid: { id: UUID("...") }, $db: "mydb" }
  pymongo.errors.OperationFailure: not authorized on mydb to execute command { insert: "orders", ... }, full error: {'ok': 0.0, 'errmsg': 'not authorized on mydb to execute command ...', 'code': 13, 'codeName': 'Unauthorized'}
cat: database
description: "MongoDB accepted the connection but the logged-in user has no role that allows this command on this database (error code 13, Unauthorized). Check which user you are, then grant the right role or fix authSource in the connection string."
tldr: "Check who you are with `db.runCommand({connectionStatus: 1})`. If the user lacks rights, run (as an admin) `db.getSiblingDB('admin').grantRolesToUser('app', [{ role: 'readWrite', db: 'mydb' }])`. If you are not authenticated at all, add credentials and the right `authSource` to the URI, e.g. `mongodb://app:pass@host:27017/mydb?authSource=admin`."
keywords: mongodb mongoservererror not authorized on to execute command code 13 unauthorized command requires authentication grantrolestouser readwrite authsource admin mongoose pymongo atlas roles
related: [db-mongodb-bad-auth-authentication-failed, db-mongodb-server-selection-timed-out, db-mongodb-mongoparseerror-invalid-scheme]
---
## What it means

The server has access control enabled. Your client connected and either did not authenticate, or authenticated as a user whose roles do not include this action (`find`, `insert`, `createIndexes`, `listDatabases`, ...) on the database named in the message (`not authorized on mydb`). The error code is `13` (`Unauthorized`).

A related message, `command find requires authentication`, means no user is logged in on that connection at all.

If the password is wrong you would get [bad auth / Authentication failed](/database/db-mongodb-bad-auth-authentication-failed/) instead, so the credentials themselves were accepted (or not sent).

## Step 1: see who you are

In `mongosh` connected the same way your app connects:

```js
db.runCommand({ connectionStatus: 1 })
```

`authenticatedUsers` empty means you are not logged in. Otherwise check `authenticatedUserRoles`.

As an admin, inspect the user:

```js
db.getSiblingDB("admin").getUser("app")      // if the user was created in admin
db.getSiblingDB("mydb").getUser("app")       // if created in mydb
```

## Cause 1: the user has no role on this database

A user with `readWrite` on `test` cannot write to `mydb`. Grant the role on the right database (run as a user with `userAdmin`/`root`):

```js
db.getSiblingDB("admin").grantRolesToUser("app", [
  { role: "readWrite", db: "mydb" }
])
```

Common built-in roles: `read`, `readWrite`, `dbAdmin` (indexes, stats), `readAnyDatabase`, `readWriteAnyDatabase`, `clusterMonitor`. `listDatabases` across the server needs a cluster-wide role such as `readAnyDatabase`, or the client should only list databases it has privileges on.

Run `grantRolesToUser` against the database where the user was **created**, which is not necessarily the one it accesses.

## Cause 2: not authenticated (missing credentials or wrong authSource)

The driver authenticates against `authSource`, which defaults to the database in the URI path. If the user was created in `admin` but the URI says `/mydb`, add `authSource`:

```
mongodb://app:S3cret@db.example.com:27017/mydb?authSource=admin
```

Mongoose:

```js
await mongoose.connect(process.env.MONGODB_URI);  // URI includes credentials + authSource
```

Special characters in the password (`@`, `:`, `/`, `%`) must be percent-encoded in the URI; the [URL encoder](/tools/url-encode-decode/) does that.

## Cause 3: read-only or restricted user in MongoDB Atlas

In Atlas, database users are managed in the UI under *Database Access*, not with `createUser` in the shell. Edit the user and give it *Read and write to any database* or a custom role on the specific database. Shared tiers do not allow some admin commands at all regardless of role.

## Cause 4: the command needs more than readWrite

Admin operations fail even for `readWrite` users: creating users (`userAdmin`), `serverStatus`/`currentOp` (`clusterMonitor`), `enableSharding`, or running against the `admin`/`config` databases. Grant the specific role or run those tasks with an admin account.

## Cause 5: auth was just enabled

After turning on `security.authorization: enabled` in `mongod.conf`, every client that connected without credentials starts failing with this error. Create users first, then enable auth, then update every connection string.
