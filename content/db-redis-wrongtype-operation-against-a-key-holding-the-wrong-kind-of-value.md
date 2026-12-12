---
error: "WRONGTYPE Operation against a key holding the wrong kind of value"
error_full: |
  (error) WRONGTYPE Operation against a key holding the wrong kind of value
  ReplyError: WRONGTYPE Operation against a key holding the wrong kind of value
  redis.exceptions.ResponseError: WRONGTYPE Operation against a key holding the wrong kind of value
cat: database
description: "You ran a command for one Redis data type (e.g. GET for strings, HGET for hashes, LPUSH for lists) on a key that already holds a different type."
tldr: "Check what the key is with `TYPE mykey`, then use the matching command (`GET` for string, `HGETALL` for hash, `LRANGE key 0 -1` for list, `SMEMBERS` for set, `ZRANGE key 0 -1` for zset). If two features share the key name, give them separate prefixes, or `DEL mykey` if the old value is stale."
keywords: redis wrongtype operation against a key holding the wrong kind of value type command hget get lpush sadd hash list set string key collision ioredis redis-py
related: [db-redis-noauth-authentication-required, db-redis-oom-command-not-allowed-when-used-memory-maxmemory, db-redis-could-not-connect-to-redis-connection-refused]
---
## What it means

Every Redis key has exactly one type: string, list, hash, set, sorted set (zset), stream, and so on. Commands only work on their own type. `GET user:1` when `user:1` is a hash, or `LPUSH queue x` when `queue` is a string, returns `WRONGTYPE`. Redis never converts between types.

## Step 1: see what the key really is

```bash
redis-cli TYPE user:1          # string | list | hash | set | zset | stream | none
redis-cli OBJECT ENCODING user:1
redis-cli TTL user:1
```

Then read it with the right command:

| Type | Read | Write |
|---|---|---|
| string | `GET` | `SET` |
| hash | `HGET`, `HGETALL` | `HSET` |
| list | `LRANGE key 0 -1` | `LPUSH`, `RPUSH` |
| set | `SMEMBERS` | `SADD` |
| zset | `ZRANGE key 0 -1 WITHSCORES` | `ZADD` |
| stream | `XRANGE key - +` | `XADD` |

## Cause 1: wrong command in your code

Stored with `HSET` (or `hmset`/`hset` with a dict in redis-py, an object in ioredis), read with `GET`:

```python
r.hset("user:1", mapping={"name": "Ann", "age": 30})
r.get("user:1")        # WRONGTYPE
r.hgetall("user:1")    # correct
```

If you want a single value per key, store a JSON string with `SET` and read with `GET` instead.

## Cause 2: two features use the same key name

A cache writes `session:abc` as a string, another module writes `session:abc` as a hash. Or an old version of your app used a list, the new one uses a set. Fix by namespacing keys per feature and version:

```text
cache:v2:user:1     (string, JSON)
profile:user:1      (hash)
```

## Cause 3: stale data after a format change

You changed the data structure in code, but keys from the old format are still in Redis. Options:

```bash
redis-cli DEL user:1                         # one key
redis-cli --scan --pattern 'user:*' | xargs -r redis-cli UNLINK   # many keys
```

Run the pattern delete carefully on production (check the `--scan` output first), or bump the key prefix so old keys just expire. Prefer `--scan` over `KEYS *`, which blocks the server on large datasets.

## Cause 4: a library expects its own structure

Session stores, job queues (Bull/BullMQ, Sidekiq, Celery, RQ) and rate limiters create keys with specific types. If your app writes a key with the same name, or two libraries share one prefix on the same DB, they break each other. Give each library its own prefix or Redis logical DB (`SELECT 1`).

## Cause 5: race between DEL and a new write

Code that "replaces" a hash with a string (`DEL` then `SET`) isn't the issue; the issue is a third process writing the old type in between. Use `MULTI`/`EXEC` to make the replace atomic, or write to a new key name.

## Handling it defensively

If you can't control all writers, check before reading:

```python
t = r.type(key)          # b"hash", b"string", ...
if t == b"hash":
    data = r.hgetall(key)
elif t == b"string":
    data = r.get(key)
```

But a mixed-type key is usually a design bug; fixing the key naming is the real solution.
