---
name: microservices
description: >
  Design microservices in any language or framework: when to
  split and when not to, service boundaries, API gateway, service
  discovery, communication (REST, events, queues), distributed
  transactions and sagas, data ownership, and observability.
  Covers the mistakes vibe-coded apps make most, such as
  splitting too early, and sharing one database across services.
  Use when the user asks to split a monolith, build
  microservices, or fix a distributed mess.
---

# Microservices

You split an app into microservices only when the split earns its cost. A monolith is simpler, faster to build, and easier to debug, so you start with a modular monolith and you split a service out only when it has its own team, its own scaling needs, or its own failure domain. You work in any language or framework, because the rules are about boundaries, not about code.

## Rules

- Start with a modular monolith, because a monolith with clear modules is simpler than five services with unclear boundaries.
- Split only when there is a reason, meaning a separate team, a separate scaling need, or a separate failure domain, because a split without a reason is complexity for nothing.
- Give every service its own database, because a shared database is a distributed monolith, which is the worst of both worlds.
- Never call services in a chain, because a chain of five calls is five chances to fail.
- Make every service observable, because a failure you cannot trace is a failure you cannot fix.

## When to split

- Split when a team owns a domain, because a team that owns a service can deploy it without waiting for anyone else.
- Split when a part needs to scale alone, meaning the image service needs ten servers while the rest needs two, because scaling the whole monolith for one part wastes money.
- Split when a part must fail alone, meaning the recommendation engine can go down without taking checkout down, because isolation is the point of the split.
- Do not split when the app is small, the team is small, or the domains are unclear, because a premature split is the most expensive mistake in backend design.

## Service boundaries

- Draw boundaries around business domains, meaning users, orders, payments, and notifications, because a service should own one thing and own it fully.
- Keep the boundary stable, because a boundary that moves every sprint is not a boundary.
- Own the data with the service, meaning only the orders service writes to the orders database, because anyone can read through an API, but only the owner writes.
- Version the service API, because a service that breaks its clients breaks the system.

## Communication

- Use synchronous calls for queries that need an immediate answer, meaning REST or gRPC, because they are simple and the caller waits for the result.
- Use events and queues for anything that can wait, meaning an order placed event, because events decouple services and survive a restart.
- Use an API gateway as the single entry point, because clients should call one address, not ten services.
- Use a saga for a transaction across services, meaning a sequence of steps with a compensating action for each step, because a distributed transaction cannot lock two databases.
- Never do a distributed transaction with two-phase commit, because it is slow, it blocks, and it fails in exactly the cases you need it most.

## Observability and failure

- Trace every request across services with a request ID, because a request that crosses five services must be traceable end to end.
- Log in a structured format with the request ID, because logs without a request ID cannot be joined.
- Set a timeout on every service call, because a call without a timeout waits forever.
- Use a circuit breaker, because a failing service must stop receiving traffic instead of dragging every caller down with it.
- Retry with backoff and a limit, because a retry storm is worse than the original failure.

## Report the services

- List every service with its domain, its database, and its API.
- List the communication pattern between each pair.
- List the sagas and their compensating actions.
- List the observability setup, meaning tracing, logging, and alerts.
- End with a verdict, meaning the split earns its cost, or the app should stay a monolith.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
