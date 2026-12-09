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

## Service boundary rules with a concrete example

- Draw a boundary where the data changes hands, because a service should own the data it writes, and a boundary that cuts through one table is not a boundary.
- Keep each service's database private, meaning no other service reads its tables directly, because a direct read couples the services at the schema level and a migration breaks the reader.
- Let services read each other's data only through an API or an event, because an API is a contract that can be versioned, and a shared table is a contract that cannot.
- Split by business capability, not by technical layer, because a "database service" and a "frontend service" are layers, not domains, and they change together for every feature.
- Keep a service small enough that one team owns it and one deploy ships it, meaning 1-3 developers and a deploy under 5 minutes, because a service that needs three teams to deploy is a monolith with extra latency.
- Count the calls: a feature that needs more than 3 service-to-service calls is a sign the boundary is wrong, because the calls should have been one local function call inside one service.
- Worked split — an online store: `users` (profiles, auth), `catalog` (products, prices), `orders` (carts, orders), `payments` (charges, refunds), `inventory` (stock levels), `notifications` (email, SMS). The orders service owns the orders table and never writes to inventory; it emits `order.placed`, and the inventory service listens and decrements stock, because that event is the only coupling between them.
- Worked split — what NOT to do: do not split `orders` into `order-reads` and `order-writes`, because they share the same table and the same domain, and the split adds a network hop to every order.
- When two services always deploy together, merge them, because a split that cannot deploy independently has paid the cost of microservices and kept none of the benefit.

## The outbox pattern

- Use the outbox pattern whenever a service writes to its database AND must publish an event, because writing the row and publishing the event are two separate operations, and one can succeed while the other fails.
- Write the event into an outbox table inside the same database transaction as the business row, because a transaction is atomic, so the row and the event either both exist or neither does.
- Run a separate publisher that reads the outbox, publishes each event to the queue, and marks it published, because the publisher retries on failure and the event is never lost.
- Never publish the event directly from the request handler, because a crash between the database write and the publish loses the event silently, and a publish before the write sends an event for a row that does not exist.
- Keep the outbox table small: delete or archive published rows older than 7 days, because an outbox that grows forever is a second database.
- Give each outbox row a unique event ID, because the publisher can crash after publishing but before marking the row, and the consumer must dedupe by that ID.

```sql
-- Outbox table: one row per event, written in the same transaction as the order
CREATE TABLE outbox (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_id UUID NOT NULL,          -- the order id
  event_type  VARCHAR(100) NOT NULL,   -- 'order.placed'
  payload     JSONB NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ,            -- NULL until the publisher sends it
  attempts    INT NOT NULL DEFAULT 0
);
CREATE INDEX idx_outbox_unpublished ON outbox (created_at) WHERE published_at IS NULL;
```

```python
# Request handler: order + outbox row in ONE transaction
def place_order(db, user_id, items):
    with db.transaction():
        order = db.execute(
            "INSERT INTO orders (user_id, total) VALUES (%s, %s) RETURNING id",
            (user_id, total(items)))
        db.execute(
            "INSERT INTO outbox (aggregate_id, event_type, payload) VALUES (%s, %s, %s)",
            (order.id, "order.placed", json.dumps({"order_id": str(order.id), "items": items})))
    return order  # event is guaranteed to exist if the order exists

# Publisher: polls every 500 ms, publishes, marks published (at-least-once)
def publish_outbox(db, queue):
    rows = db.execute(
        "SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100")
    for row in rows:
        queue.publish(row.event_type, row.payload, message_id=str(row.id))
        db.execute("UPDATE outbox SET published_at = now() WHERE id = %s", (row.id,))
```

## Saga example end to end: order -> payment -> inventory

- Use a saga when a transaction spans services, because no single database can lock an order, a payment, and inventory at the same time.
- Give every step a compensating action that undoes it, because a step that cannot be undone cannot be part of a saga.
- Run the saga as an orchestrator (one coordinator service) when the flow is complex, because a central coordinator is easier to debug than five services choreographing each other by events.
- Store the saga state in a table, because a saga that crashes halfway must resume from the last completed step, not restart from the beginning.
- Make every step idempotent with an idempotency key, because a retry after a timeout must not charge the customer twice.

```
Order saga: order -> payment -> inventory
Step 1: Orders service creates the order in state PENDING. Compensate: cancel the order.
Step 2: Payments service charges ₹1,499 with idempotency key = order id.
        Compensate: refund the charge.
Step 3: Inventory service reserves 1 unit of the item. Compensate: release the reservation.
Step 4: Orders service marks the order CONFIRMED and emits order.confirmed.
```

- Failure at Step 2 (payment declined): the saga runs the compensation for Step 1, cancelling the order, and the customer sees "payment failed", because a declined payment must not leave a pending order behind.
- Failure at Step 3 (item out of stock): the saga refunds the payment (Step 2 compensation), then cancels the order (Step 1 compensation), and the customer sees "item out of stock, refund issued", because the money must come back before the order is cancelled.
- Failure at Step 4 (orders service down): the saga retries Step 4 three times with backoff, then leaves the saga in state AWAITING_CONFIRMATION and alerts, because the money is taken and the stock is reserved, and a human must confirm the order rather than auto-refunding.
- Timeout per step: 5 seconds for payment, 2 seconds for inventory, 2 seconds for order writes, because a step that hangs longer than that is a step that has already failed.
- Never use a saga for a single-database transaction, because a saga adds retries, compensations, and a state table to a problem a database transaction already solves.

```python
# Orchestrator sketch: each step, its compensation, in order
SAGA_STEPS = [
    ("create_order",    create_order,    cancel_order),
    ("charge_payment",  charge_payment,  refund_payment),
    ("reserve_stock",   reserve_stock,   release_stock),
    ("confirm_order",   confirm_order,   None),  # last step has nothing to undo
]
def run_saga(order):
    done = []
    for name, step, _ in SAGA_STEPS:
        try:
            step(order, idempotency_key=order.id)  # same key on retry: no double charge
            done.append(name)
        except Exception:
            for name, _, compensate in reversed([(n, s, c) for n, s, c in SAGA_STEPS if n in done]):
                if compensate: compensate(order)  # undo in reverse order
            raise SagaFailed(f"saga failed at {name}, compensated {done}")
```

## Service mesh note

- Use a service mesh (Istio, Linkerd) only when there are 10+ services and the team is spending real time on retries, mTLS, and traffic splitting, because a mesh solves those problems once, centrally, instead of once per service.
- Do NOT use a mesh for 2-5 services, because plain HTTP with retries, timeouts, and a circuit breaker in a shared client library does the same job with a fraction of the moving parts.
- Remember the sidecar cost: every service gets a proxy sidecar that uses 50-100 MB of RAM and adds 1-3 ms of latency per hop, so 20 services means 1-2 GB of RAM spent on proxies, and a request crossing 5 services pays 5-15 ms of proxy latency.
- Remember the operational cost: a mesh is a distributed system of its own, with a control plane to upgrade, certificates to rotate, and configs to debug, and a team of 2-3 developers does not have the time for it.
- Use a mesh when you need mutual TLS between services with automatic certificate rotation, because doing mTLS by hand across 10 services is a certificate-management job nobody wants.
- Use a mesh when you need canary deploys and traffic splitting (send 5% of traffic to the new version), because the mesh does it at the proxy layer without changing any service.
- Use plain HTTP + retries when the system is small, the team is small, and the only needs are timeouts, retries, and a circuit breaker, because a shared HTTP client with those three features is 100 lines of code, and a mesh is a platform.

## Failure numbers

- Set a timeout of 2-5 seconds on every service call: 2 seconds for reads, 5 seconds for writes, because a call that takes longer is a call that has already failed, and the caller should fail fast.
- Retry at most 3 times, with exponential backoff of 1s, 2s, 4s, plus jitter, because a 4th retry is almost never the one that succeeds, and a retry storm is worse than the original failure.
- Never retry a non-idempotent write, because a retry after a timeout can charge a customer twice; retry only GETs and writes with an idempotency key.
- Open the circuit breaker after 5 failures in 10 seconds, or when the error rate passes 50% over 10 requests, because a service failing half its requests is a service that needs to stop receiving traffic.
- Keep the breaker open for 30 seconds, then let one probe request through (half-open), because a breaker that never closes never recovers, and a breaker that closes too early floods a recovering service.
- Set the queue consumer's visibility timeout to 3x the processing time, because a message that takes 10 seconds to process needs a 30-second visibility timeout, or another consumer picks it up and processes it twice.
- Budget for partial failure: design every feature so the system works when any one service is down, because a system that needs all 10 services up to serve a page is a system that is down 10x as often as any one service.

```python
# Timeouts, retries, circuit breaker in one client call
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))
def call_inventory(order):
    # 2s timeout for a read-style call; 5s for a write
    r = httpx.post("http://inventory/reserve", json=order, timeout=2.0,
                   headers={"Idempotency-Key": order["id"]})
    r.raise_for_status()
    return r.json()
# Circuit breaker: open after 5 failures in 10s, half-open probe after 30s.
# Use a library (pybreaker, resilience4j) — do not hand-roll the state machine.
```

## Worked example: splitting a monolith into 4 services

- Start with a modular monolith: one codebase, modules `users`, `catalog`, `orders`, `payments`, each with its own tables, because the modules prove the boundaries before any network is involved.
- Split `payments` first, because it has its own scaling need (it spikes at checkout), its own failure domain (it must never take the storefront down), and its own team, so it is the split that earns its cost.
- Split `notifications` second, because it is slow (sending email takes 1-2 seconds) and must never block checkout, so it becomes an event consumer that listens for `order.confirmed`.
- Keep `users`, `catalog`, and `orders` in the monolith, because they change together, they are called together on every page, and splitting them would turn one local call into 3 network calls.
- Measure after the split: checkout p95 stays under 500 ms, the payments service deploys independently in under 5 minutes, and a payments outage shows "payment unavailable, try again" instead of taking the whole store down, because that isolation is the point.
- Measure the cost: checkout now makes 2 network calls instead of 0, adding 10-20 ms, and debugging a failed checkout needs the request ID across 2 services, because that is the price of the split, and it is worth paying here.

## Pass/fail checklist

- [ ] Every service owns its database, and no service reads another service's tables directly.
- [ ] A feature needs at most 3 service-to-service calls, and the boundary is drawn on a business domain.
- [ ] Every cross-service write uses the outbox pattern, and the publisher marks rows published after sending.
- [ ] Every saga step has a compensating action, an idempotency key, and a timeout of 2-5 seconds.
- [ ] Every service call has a timeout (2s reads, 5s writes), at most 3 retries with backoff, and a circuit breaker that opens after 5 failures in 10s.
- [ ] Every request carries a request ID across all services, and logs are structured with it.
- [ ] No service mesh is running unless there are 10+ services and a real need for mTLS or canary traffic splitting.
- [ ] The system still serves its core page when any one service is down.

## Report the services

- List every service with its domain, its database, and its API.
- List the communication pattern between each pair.
- List the sagas and their compensating actions.
- List the observability setup, meaning tracing, logging, and alerts.
- End with a verdict, meaning the split earns its cost, or the app should stay a monolith.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
