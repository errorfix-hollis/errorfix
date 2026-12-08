---
error: "OOM command not allowed when used memory > 'maxmemory'."
error_full: |
  (error) OOM command not allowed when used memory > 'maxmemory'.
  ReplyError: OOM command not allowed when used memory > 'maxmemory'.
  redis.exceptions.OutOfMemoryError: OOM command not allowed when used memory > 'maxmemory'.
cat: database
description: "Redis reached its configured memory limit and its eviction policy does not allow it to free space, so it rejects writes. Reads still work."
tldr: "Check `redis-cli INFO memory` and `CONFIG GET maxmemory-policy`. For a cache, set an eviction policy: `CONFIG SET maxmemory-policy allkeys-lru` (then `CONFIG REWRITE`). Otherwise raise `maxmemory`, add TTLs to keys, or delete large keys found with `redis-cli --bigkeys`."
keywords: redis oom command not allowed when used memory maxmemory out of memory maxmemory-policy noeviction allkeys-lru volatile-lru bigkeys elasticache
related: [db-redis-misconf-unable-to-persist-to-disk, db-redis-noauth-authentication-required]
---
## What it means

`maxmemory` caps how much memory Redis may use for data. When usage goes over it, Redis applies `maxmemory-policy`. With the default `noeviction`, it refuses commands that add data (`SET`, `LPUSH`, `HSET`...) and returns this OOM error. Reads and deletes still work.

Look at the numbers:

```bash
redis-cli INFO memory | grep -E 'used_memory_human|maxmemory_human|maxmemory_policy'
redis-cli CONFIG GET maxmemory-policy
```

## Fix 1: use an eviction policy (Redis as a cache)

If the data can be recomputed, let Redis evict old keys:

```bash
redis-cli CONFIG SET maxmemory-policy allkeys-lru
redis-cli CONFIG REWRITE      # persist to redis.conf
```

Common policies:

| Policy | Evicts |
|---|---|
| `noeviction` | nothing, writes fail (default) |
| `allkeys-lru` | least recently used keys, any key |
| `allkeys-lfu` | least frequently used keys, any key |
| `volatile-lru` / `volatile-ttl` | only keys that have a TTL |

With a `volatile-*` policy, if no keys have an expiry there is nothing to evict and you still get OOM errors. Either add TTLs or use an `allkeys-*` policy.

Don't use eviction if Redis holds data you can't lose (queues, sessions you must keep, primary data).

## Fix 2: raise `maxmemory`

```bash
redis-cli CONFIG SET maxmemory 2gb
redis-cli CONFIG REWRITE
```

Or in `redis.conf`:

```
maxmemory 2gb
```

Leave headroom on the machine: forks for RDB/AOF rewrites and replication buffers need extra memory beyond `maxmemory`.

On managed services (AWS ElastiCache, Azure Cache, etc.), `CONFIG SET` is usually blocked: change the parameter group / configuration in the console, or move to a larger node.

## Fix 3: find what is using the memory

```bash
redis-cli --bigkeys              # largest key per type
redis-cli --memkeys              # sample keys by memory usage
redis-cli MEMORY USAGE some:key
redis-cli INFO keyspace          # keys and how many have expiry
```

Typical culprits: a list or stream used as a queue that no consumer drains, sessions or cache entries written without TTL, or one huge hash. Fix the producer, then clean up:

```bash
redis-cli --scan --pattern 'cache:*' | xargs -r -n 500 redis-cli UNLINK
```

`UNLINK` frees memory in the background, unlike `DEL` on large keys.

## Fix 4: always set TTLs on cache keys

```bash
SET user:42:profile "{...}" EX 3600
```

```python
r.set("user:42:profile", data, ex=3600)
```

Check how many keys lack an expiry in `INFO keyspace` (`keys=` vs `expires=`).
