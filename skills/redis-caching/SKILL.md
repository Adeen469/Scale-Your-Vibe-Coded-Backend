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

## Report the caching

- List every cached endpoint with its key pattern, TTL and invalidation rule.
- List the before and after latency for each one.
- List the pitfalls checked and the fix for each.
- End with a verdict, meaning the cache is correct and fast, or the list of keys that are wrong.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
