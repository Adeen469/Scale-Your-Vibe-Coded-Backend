---
name: redis-caching
description: >
  Use Redis in any backend in any language: caching patterns
  (cache-aside, write-through, write-behind), keys and TTLs,
  sessions, rate limiting, queues and pub/sub, eviction policies,
  cache stampede and invalidation pitfalls. Covers the mistakes
  vibe-coded apps make most, such as caching without a TTL, and
  caching per-user data under a shared key. Use when the user asks
  to make the app faster, add caching, or use Redis.
---

# Redis Caching

You use Redis to make slow endpoints fast, because a cached response costs almost nothing and a database query costs time on every request. You cache what is read often and changes rarely, you set a TTL on everything, and you invalidate on write, because a stale cache is worse than no cache. You work in any language, because Redis speaks the same commands everywhere.

## Rules

- Set a TTL on every key, because a key without a TTL lives forever and leaks memory.
- Never cache per-user data under a shared key, because one user will see another user's data.
- Invalidate on write, because a cache that is not invalidated serves stale data.
- Cache the result, not the query, because caching the rendered response saves the most work.
- Measure before and after, because caching that does not speed anything up is complexity for nothing.

## What Redis is

- Use Redis as an in-memory data store, meaning it keeps data in RAM, so reads take under a millisecond.
- Use it for caching, sessions, rate limiting, queues and pub/sub, because those are the jobs where speed matters most.
- Remember Redis is not a database replacement, because it is volatile by default and a restart can lose data, so the database stays the source of truth.

## Caching patterns

- Use cache-aside by default, meaning the app checks Redis first, falls back to the database on a miss, and writes the result to Redis, because it is the simplest pattern and the cache only holds what is actually read.
- Use write-through when reads must never miss, meaning the app writes to Redis and the database together, because the cache is always warm, but every write costs a Redis call.
- Use write-behind when writes are frequent and reads can lag, meaning the app writes to Redis and Redis flushes to the database later, because it is fast, but a crash can lose writes.
- Pick cache-aside unless you have a reason not to, because it is the pattern that fails safest.

## Keys and TTLs

- Name keys with a pattern, meaning `user:123:profile`, `posts:page:2`, or `session:abc`, because a pattern makes keys findable and deletable by prefix.
- Set a TTL that matches how fast the data changes, meaning minutes for a feed, hours for a profile, and days for rarely changed data.
- Use short TTLs for data that must be fresh, because a short TTL is a simple invalidation strategy.
- Never use the same key for different users, because a shared key is a data leak.

## Sessions, rate limiting, queues and pub/sub

- Store sessions in Redis, because a session in Redis works across servers and can be revoked by deleting the key.
- Store rate-limit counters in Redis, because counters must sync across servers, and pair this with the `rate-limiting` skill.
- Use Redis lists or streams for simple job queues, because a queue in Redis is fast and simple, and pair this with the `queues-background-jobs` skill for anything bigger.
- Use Redis pub/sub for real-time events, because it broadcasts a message to every subscriber, and pair this with the `websockets-realtime` skill.

## Pitfalls

- Avoid a cache stampede, meaning a thousand requests hitting the database at once when a popular key expires, by using a lock, a stale-while-revalidate pattern, or a random jitter on the TTL.
- Avoid a thundering herd on deploy, because a cold cache after a restart means every request hits the database, so warm the cache or deploy gradually.
- Avoid caching errors, because a cached 500 means the error persists until the TTL ends, so only cache successful responses.
- Avoid a single point of failure, because one Redis instance going down takes the cache with it, so use a managed Redis with failover for production.

## Redis commands with real syntax

- Use these exact commands as the building blocks, because every pattern in this skill is one of them.

```bash
# Cache-aside: set with expiry in one atomic call (never SET then EXPIRE separately)
SETEX user:123:profile 3600 '{"name":"Adeen","plan":"free"}'
GET user:123:profile

# Read-and-delete atomically (one-time tokens, claim-then-process)
GETDEL otp:9876543210

# Set only if absent: distributed lock / claim a job once
SET lock:report:2026-12-09 "worker-7" NX EX 30

# Atomic counter: rate limiting, view counts, sequence numbers
INCR pageviews:post:42
INCRBY api:usage:user:123 5

# Sorted set: leaderboard, ranked feed, delayed jobs
ZADD leaderboard:quiz 1250 "user:123"
ZREVRANGE leaderboard:quiz 0 9 WITHSCORES   # top 10
ZRANK leaderboard:quiz "user:123"            # a user's rank

# Hash: group related fields under one key, expire the whole hash at once
HSET session:abc user_id 123 theme dark
HGETALL session:abc

# Never scan the whole keyspace in production
SCAN 0 MATCH "user:*:profile" COUNT 100      # cursor-based, safe
KEYS "user:*"                                 # BLOCKS the server, dev only
```

- Prefer `SET key value EX seconds NX` over `SETNX` plus a separate `EXPIRE`, because the two-step version can crash between the calls and leave a lock with no expiry.
- Use `SCAN` with `COUNT 100` in production, because `KEYS` blocks the single-threaded server until it finishes, and on a large dataset that is seconds of downtime.

## Eviction policies and maxmemory

- Set `maxmemory` explicitly, meaning `maxmemory 2gb` for a small app and `maxmemory 8gb` for a busy one, because the default is unlimited and Redis will grow until the machine runs out of RAM.
- Use `allkeys-lru` when the cache is the only thing in Redis, because it evicts the least-recently-used key of any kind when memory fills.
- Use `volatile-lru` when Redis also holds sessions or locks that must never be evicted, because it only evicts keys that have a TTL, leaving persistent keys alone.
- Use `volatile-ttl` when keys have very different TTLs and the shortest-lived should go first, because it evicts the key closest to expiring.
- Never use `noeviction` in a cache, because writes start failing with OOM errors the moment memory fills.
- Set `maxmemory-policy` in the config file, not at runtime, because a runtime change is lost on restart.
- Alert when memory usage passes 80% of `maxmemory`, because evictions start soon after and latency spikes when they do.

## Cluster vs Sentinel: when each fits

- Use a single Redis instance for a small app under ~10,000 requests per minute, because one instance handles that easily and replication adds nothing.
- Use Sentinel with 1 primary + 2 replicas + 3 Sentinels for high availability on a dataset under ~25 GB, because Sentinel promotes a replica on failure and the data stays on one node.
- Use Cluster with a minimum of 3 primary nodes + 3 replicas (6 nodes total) when the dataset is over ~25 GB or throughput is over ~100,000 ops/sec, because Cluster shards data across nodes and scales horizontally.
- Expect Sentinel failover in 5–30 seconds, because Sentinels need a quorum to agree the primary is down before promoting a replica.
- Expect Cluster failover in 1–10 seconds per shard, because the replica of the failed shard promotes itself without a quorum vote.
- Never run Cluster with fewer than 3 primary nodes, because a 2-node cluster cannot reach quorum and a single node failure takes the cluster down.
- Use a managed Redis (Upstash, Memorystore, ElastiCache) for production unless the team already runs Redis, because managed failover, backups, and patching are not work you want to own.

## Cache stampede protection

- Use a lock plus background refresh for hot keys, because a thousand requests hitting the database when one popular key expires is the stampede.
- Set a lock with `SET lock:key "1" NX EX 10`, meaning only the first request rebuilds the cache while the rest wait or serve stale data, because only one worker should ever rebuild a key.
- Serve stale data while rebuilding, meaning keep the old value for up to 60 seconds past expiry and refresh it in the background, because a slightly stale answer is better than a dead database.
- Add random jitter to TTLs, meaning a base TTL of 3,600 seconds plus a random 0–300 seconds, because identical TTLs make many keys expire at the same instant.
- Warm the cache after a deploy or restart, meaning pre-load the top 100 hottest keys before traffic arrives, because a cold cache after a restart is the same stampede as an expiry.
- Never let a stampede reach the database, because a database that falls over under 1,000 simultaneous queries takes minutes to recover.

## TTL rules per data type

- Use 30–60 seconds for a live feed or a trending list, because the data changes every minute and a stale feed is obvious.
- Use 5–15 minutes (300–900 seconds) for a search result page, because search results change slowly and a short TTL keeps them fresh enough.
- Use 1–6 hours (3,600–21,600 seconds) for a user profile or a product page, because those change rarely and a stale profile is rarely noticed.
- Use 24 hours (86,400 seconds) for rarely changed reference data, meaning categories, countries, or a static config, because it almost never changes.
- Use 15–30 minutes (900–1,800 seconds) for a session, refreshed on every request, because a session that never refreshes logs the user out mid-task.
- Use 5–10 minutes (300–600 seconds) for an OTP or a one-time token, because a longer-lived OTP is a security hole.
- Use 0 seconds (no cache) for a balance, a stock count, or a payment status, because a stale balance is a financial error.
- Always set a TTL, even a long one, because a key without a TTL is a memory leak.

## Worked example: caching a product page end to end

- The product page `/api/products/42` is read 10,000 times a day and written a few times a week, so it is a cache-aside candidate.
- On a request, the app runs `GET product:42`; on a hit it returns the cached JSON in under 1 ms, and the database is never touched.
- On a miss, the app acquires `SET lock:product:42 "1" NX EX 10`, reads the database (120 ms), writes `SETEX product:42 3600 <json>` (1-hour TTL with 0–300 s jitter), releases the lock, and returns the result.
- While the lock is held, other requests serve the stale value if one exists, or wait up to 100 ms for the lock, because a stampede must never reach the database.
- On a product update, the write path runs `DEL product:42` immediately after the database commit, because invalidation on write beats waiting for the TTL.
- The product's price is part of the cached JSON, but the stock count is fetched live from the database on every request, because a stale stock count oversells.
- Result: p95 latency drops from 180 ms to 4 ms, database reads for this endpoint drop from 10,000/day to ~30/day, and a product edit is visible within 1 second.

## Pass/fail checklist

- [ ] Every key has a TTL, and the TTL matches the data type (30–60 s feed, 1–6 h profile, 24 h reference data, 5–10 min OTP, no cache for balances).
- [ ] Keys follow a pattern (`user:123:profile`) and per-user data never shares a key.
- [ ] `SETEX` or `SET ... EX` is used instead of `SET` then `EXPIRE`; locks use `SET ... NX EX`.
- [ ] No `KEYS` in production code; all scans use `SCAN` with `COUNT 100`.
- [ ] `maxmemory` is set (2 GB small, 8 GB busy) and the eviction policy matches the data (`allkeys-lru` for pure cache, `volatile-lru` when sessions must survive).
- [ ] Hot keys have stampede protection: lock, stale-while-revalidate, or TTL jitter of 0–300 s.
- [ ] Writes invalidate the affected keys immediately after the database commit.
- [ ] Only successful responses are cached; errors are never cached.

## Report the caching

- List every cached endpoint with its key pattern, TTL and invalidation rule.
- List the before and after latency for each one.
- List the pitfalls checked and the fix for each.
- End with a verdict, meaning the cache is correct and fast, or the list of keys that are wrong.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
