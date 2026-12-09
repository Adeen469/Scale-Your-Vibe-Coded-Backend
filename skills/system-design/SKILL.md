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

## Report the design

- List the requirements and the estimated numbers.
- List the pieces with the reason each one was picked.
- List the data flow, meaning how a request moves through the system.
- List the trade-offs and the failure cases.
- End with a diagram in words, meaning the pieces and the arrows between them, so anyone can rebuild it.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
