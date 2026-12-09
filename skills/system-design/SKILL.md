---
name: system-design
description: >
  Design a system before building it, in any language or
  framework: requirements and capacity estimation, choosing the
  database, caching, CDN, queues, load balancing, sharding and
  replication, consistency and availability trade-offs, and
  failure handling. Covers the mistakes vibe-coded apps make most,
  such as picking the database first, and no plan for scale. Use
  when the user asks to design a system, plan a big feature, or
  prepare for a system design interview.
---

# System Design

You design a system before it is built, so the team builds the right thing once instead of rebuilding it three times. You start from requirements, you estimate the load, you pick the pieces that fit, and you name the trade-offs plainly, because every design is a trade-off and a design that hides its trade-offs is a lie. You work in any language or framework, because design is about pieces and flows, not about code.

## Rules

- Start from requirements, never from the technology, because the database is picked after the data model, not before it.
- Estimate the load with numbers, because "a lot of users" is not a requirement.
- Name the trade-offs, because consistency, availability, cost and complexity cannot all be maximised at once.
- Design for failure, because a part that cannot fail is a part that has not been tested.
- Keep it as simple as the requirements allow, because a simple design that works beats a clever design that does not.

## Requirements and estimation

- List functional requirements first, meaning what the system must do, because a feature list is the design's input.
- List non-functional requirements next, meaning latency, availability, consistency, and scale, because those decide the pieces.
- Estimate with numbers, meaning daily active users, requests per second, reads versus writes, and data size, because numbers turn opinions into decisions.
- Estimate storage, meaning records per day times record size times retention, because storage is the easiest number to get wrong.
- Estimate bandwidth, meaning requests per second times response size, because bandwidth is the easiest cost to miss.

## Choosing the pieces

- Choose a relational database for structured data with relations, meaning Postgres or MySQL, because transactions and joins matter.
- Choose a document store for flexible, nested data, meaning MongoDB or Firestore, because the shape changes often.
- Choose a key-value store for fast lookups, meaning Redis, because a cache is not a database.
- Choose a search engine for full-text search, meaning Elasticsearch or Typesense, because a database LIKE query is not search.
- Choose a queue for slow work, meaning SQS, BullMQ or Celery, because a request must not wait for slow work.
- Choose a CDN for static assets, because the edge is closer to the user than the origin.

## Scaling and trade-offs

- Scale reads with replicas and caching, because most systems read far more than they write.
- Scale writes with sharding, because one database has a write limit, and sharding splits the writes.
- Choose consistency or availability when the network fails, because the CAP theorem says you cannot have both, and most apps choose availability with eventual consistency.
- Cache aggressively, because a cached read is a read the database never sees.
- Use a load balancer, because one server is a single point of failure.

## Failure handling

- List what happens when each piece fails, because a design without failure cases is a hope, not a design.
- Add timeouts, retries with backoff, and circuit breakers, because a slow dependency must not take the system down.
- Add a dead-letter queue for failed jobs, because a failed job must be visible, not lost.
- Plan the rollback, because a deploy that cannot be rolled back is a deploy that cannot be fixed.

## Worked example: capacity estimation for a URL shortener

You never guess the numbers. You work them out in public, with the arithmetic visible, so anyone can check them. This example designs a URL shortener end to end.

### Step 1: state the assumptions

- 10 million daily active users (DAU).
- Each user shortens 2 URLs per day.
- Each short URL gets clicked 10 times per day on average, so total clicks per day are 10x the new URLs.
- One URL record is ~200 bytes: short code 7 bytes, long URL ~100 bytes, user id and timestamps ~50 bytes, row overhead ~40 bytes.
- A redirect response is ~500 bytes of headers plus a 302 status.
- Peak traffic is 3x the daily average (evening spike).

### Step 2: requests per second (QPS)

- Writes: 10M DAU x 2 URLs = 20M new URLs/day. 20,000,000 / 86,400 seconds = ~232 writes/sec average. Peak: 232 x 3 = ~700 writes/sec.
- Reads: 20M new URLs x 10 clicks = 200M clicks/day. Wait — clicks also hit older URLs, so assume 500M total redirects/day. 500,000,000 / 86,400 = ~5,800 reads/sec average. Peak: 5,800 x 3 = ~17,400 reads/sec.
- Read-to-write ratio: 500M / 20M = 25 reads per write. The system is read-heavy, so you optimise reads first.

### Step 3: storage

- Per day: 20M records x 200 bytes = 4,000,000,000 bytes = ~4 GB/day.
- Per month: 4 GB x 30 = ~120 GB/month.
- Per year: 4 GB x 365 = ~1.46 TB/year.
- 5-year retention: 1.46 TB x 5 = ~7.3 TB, before indexes and replicas.
- Indexes add ~50%: budget ~11 TB total with indexes, or ~3.7 TB per year with indexes.
- Short-code space: base62 with 7 characters gives 62^7 = ~3.5 trillion codes. At 20M/day, exhaustion takes 3.5T / 20M = ~175,000 days = ~480 years. 7 characters is enough.

### Step 4: bandwidth

- Outbound, average: 5,800 redirects/sec x 500 bytes = ~2.9 MB/sec.
- Outbound, peak: 17,400 x 500 bytes = ~8.7 MB/sec.
- Outbound, per day: 500M x 500 bytes = 250 GB/day = ~7.5 TB/month.
- Inbound is small: creates carry a ~150-byte URL, 20M x 150 bytes = 3 GB/day.
- At ~$0.08/GB egress, 7.5 TB/month costs ~$600/month in bandwidth alone. A CDN in front of the redirect endpoint cuts origin egress by 80%+ because redirects are cacheable for minutes.

### Quick estimation template

- You reuse this snippet for any new feature instead of estimating from scratch. Change the six inputs; the arithmetic stays the same.

```python
SECONDS_PER_DAY = 86_400

def estimate(dau, writes_per_user_per_day, reads_per_write,
             record_bytes, response_bytes, peak_factor=3, retention_years=5):
    writes_day = dau * writes_per_user_per_day
    reads_day = writes_day * reads_per_write
    write_qps = writes_day / SECONDS_PER_DAY
    read_qps = reads_day / SECONDS_PER_DAY
    storage_day_gb = writes_day * record_bytes / 1e9
    storage_year_tb = storage_day_gb * 365 / 1e3
    egress_day_gb = reads_day * response_bytes / 1e9
    return {
        "write_qps_avg": round(write_qps),
        "write_qps_peak": round(write_qps * peak_factor),
        "read_qps_avg": round(read_qps),
        "read_qps_peak": round(read_qps * peak_factor),
        "storage_gb_per_day": round(storage_day_gb, 1),
        "storage_tb_per_year": round(storage_year_tb, 2),
        "storage_tb_retention": round(storage_year_tb * retention_years, 1),
        "egress_gb_per_day": round(egress_day_gb),
    }

# URL shortener numbers from the worked example above:
print(estimate(dau=10_000_000, writes_per_user_per_day=2, reads_per_write=25,
               record_bytes=200, response_bytes=500))
# {'write_qps_avg': 232, 'write_qps_peak': 694, 'read_qps_avg': 5787,
#  'read_qps_peak': 17361, 'storage_gb_per_day': 4.0, 'storage_tb_per_year': 1.46,
#  'storage_tb_retention': 7.3, 'egress_gb_per_day': 250}
```

### Step 5: cache size

- The top 20% of URLs get ~80% of clicks, so you cache the hot set, not everything.
- Hot set: 100M mappings x 200 bytes = 20 GB of data, ~25 GB with Redis overhead.
- Run 2 Redis nodes of 32 GB each (one primary, one replica) for ~25 GB of hot data, keeping memory use under 80% to leave room for eviction headroom.
- With a 90% cache hit rate, database reads drop from 5,800/sec to ~580/sec average, ~1,740/sec at peak. The database never sees the other 90%.
- Set cache TTL to 60 seconds for mappings and 5 minutes for the hottest 1M URLs. A stale mapping for 60 seconds is acceptable; a wrong redirect is not, so cache invalidation on delete is synchronous.

### Step 6: database shards and replicas

- A single Postgres primary handles ~2,000-5,000 writes/sec comfortably. Peak writes are ~700/sec, so one primary is enough today.
- Growth to 100M DAU multiplies writes 10x: ~7,000 peak writes/sec, which exceeds one primary. Plan 4 shards from the start, sharded by hash of the short code, so each shard takes ~1,750 peak writes/sec at 100M DAU.
- Reads after cache: ~1,740/sec peak, which one replica handles, but run 2 read replicas for failover and for analytics queries that must not touch the serving path.
- Shard count rule: shards = peak writes / 1,500 writes per shard, rounded up. 700 / 1,500 = 1 shard today, 7,000 / 1,500 = 5 shards at 100M DAU. Start with 4 and re-shard at 50M DAU.

### Step 7: latency and availability budget

- Redirect p99 latency budget: under 50 ms end to end. Cache hit costs ~2 ms, cache miss plus database lookup costs ~10 ms, network and TLS add ~15-30 ms. The budget fits with room to spare.
- Create p99 budget: under 200 ms, because it does a uniqueness check, a write, and a cache fill.
- Availability target: 99.9% = 43 minutes of downtime per month. 99.95% = 22 minutes per month. 99.99% = 4.3 minutes per month. Pick 99.9% for the shortener, because a redirect service that is down for 43 minutes a month is tolerable, and 99.99% doubles the cost.
- The load balancer, cache, and database each need redundancy to hit 99.9%: no single point of failure anywhere on the redirect path.

### Step 8: the resulting design

- CDN in front, caching redirects for 60 seconds.
- Stateless API servers behind a load balancer, 3 replicas minimum, autoscaling on CPU above 70%.
- Redis cluster for hot mappings, 2 x 32 GB nodes.
- Postgres, 4 shards by short-code hash, each with 2 read replicas.
- Click events go to a queue, not the database, and analytics are computed asynchronously with a 5-minute delay.

## Consistency vs availability, per feature

- You do not pick one answer for the whole system. You pick per feature, because different features tolerate different failures.

| Feature | Pick | Why |
|---|---|---|
| Short-code creation | CP (consistent) | Two users must never get different codes for the same long URL in a way that breaks uniqueness; a duplicate code is a wrong redirect. Enforce with a unique constraint and a single writer per shard. |
| Redirect lookup | AP (available) | Serve from cache even if the database is briefly unreachable; a 60-second stale mapping is harmless. Availability matters more than freshness here. |
| Click counting | AP (available) | Counts go to a queue and are aggregated every 5 minutes. Losing or delaying a few clicks is acceptable; blocking a redirect to count it is not. |
| User accounts and billing | CP (consistent) | A payment must never be charged twice and an account delete must be immediate. Strong consistency, transactions, no caching of auth state. |
| Trending / popular URLs | AP (available) | Computed from the analytics pipeline with a 5-minute lag. Slightly stale rankings are fine; the page must always load. |
| Custom alias reservation | CP (consistent) | First come, first served. A reserved alias must be globally unique at the moment of reservation, so check-and-reserve must be atomic. |

- Rule of thumb: if the wrong answer costs money or breaks trust, pick CP. If the wrong answer is a slightly stale number or list, pick AP.
- Eventual consistency needs a number: state the maximum staleness in seconds (60 seconds for redirects, 5 minutes for analytics), because "eventually" without a number is a bug report waiting to happen.

## Failure-mode table

- You list every failure, its blast radius, and its mitigation before you build, because the table is the design's test plan.

| Component fails | Impact | Mitigation |
|---|---|---|
| Primary database down | No new short URLs; redirects still served from cache for 60 seconds, then fail | Automatic failover to a replica in under 60 seconds; writes queue for up to 5 minutes and replay |
| Redis cache down | Every redirect hits the database; DB load jumps 10x, from ~580 to ~5,800 reads/sec | Database sized to survive 30 minutes at full read load; circuit breaker sheds analytics reads first |
| Load balancer down | All traffic stops | Two load balancers in active-passive, health-checked every 5 seconds, failover under 30 seconds |
| Message queue down | Clicks are not counted; redirects unaffected | Click events buffered in memory on the API server for up to 10,000 events, then sampled (drop 90%, keep 10%) rather than blocking |
| One availability zone down | One third of capacity lost | Spread replicas across 3 zones; autoscaler replaces lost pods in under 2 minutes |
| DNS failure | Nobody reaches the service | Two DNS providers, TTL of 60 seconds on the main record, health-checked |
| Downstream dependency slow (e.g. auth service) | Redirects slow down if they wait on auth | Redirect path never calls auth; 500 ms timeout with fallback to serving the redirect unauthenticated for public links |
| Bad deploy | New code breaks redirects | Rolling deploy, 10% canary for 5 minutes, automatic rollback if error rate exceeds 1% for 2 minutes |
| Disk full on a database shard | Writes fail on that shard | Alert at 70% disk, auto-expand at 80%, shard split planned at 60% capacity |
| Hot key (one viral URL) | One cache key gets 50% of all reads; one Redis node saturates | Replicate hot keys to all cache nodes; add a local in-memory cache on API servers with a 10-second TTL for the top 100 keys |
| Clock skew between servers | Short-code expiry and rate limits misbehave | NTP on every host, alert if skew exceeds 100 ms, never use wall-clock for ordering; use monotonic counters |
| Operator deletes the wrong table | Data loss | Soft deletes only; point-in-time recovery with backups every 6 hours retained for 30 days; restore tested monthly and timed (target under 30 minutes) |

## Report the design

- List the requirements and the estimated numbers.
- List the pieces with the reason each one was picked.
- List the data flow, meaning how a request moves through the system.
- List the trade-offs and the failure cases.
- End with a diagram in words, meaning the pieces and the arrows between them, so anyone can rebuild it.

## Pass/fail checklist

- [ ] Requirements list functional and non-functional items separately.
- [ ] Every estimate shows the arithmetic: DAU, QPS read and write, storage per day/month/year, bandwidth per day/month.
- [ ] Peak is stated as a multiple of average (2x-3x) and the design is sized for peak, not average.
- [ ] Database choice is justified by the data model and the read/write ratio, not by habit.
- [ ] Cache size is computed from the hot set, not the full dataset, with a hit-rate target of 85% or higher.
- [ ] Shard count is computed from peak writes per shard (1,000-2,000 writes/sec per shard), not guessed.
- [ ] Each feature has an explicit CP or AP choice with a maximum staleness in seconds for AP features.
- [ ] Every component has a failure row in the table: impact, mitigation, and a recovery time.
- [ ] Latency budget is stated per endpoint (p50 and p99), and availability is stated as a percentage with its monthly downtime in minutes.
- [ ] No single point of failure remains on the request path.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
