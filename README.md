# Scale Your Vibe Coded Backend

Backend skills for vibe-coded apps — APIs, rate limiting, authorization, state, caching, queues, realtime, load balancing, microservices, system design, Docker, Kubernetes, and CI/CD. Works for any platform, language, or framework: the backend rules are the same in Node, Python, Go, PHP, or any other stack, so a user planning, building, or scaling a project in any stack gets the work done the best way.

## What's inside

```
.
├── README.md
├── LICENSE
└── skills/
    ├── api-design/
    │   ├── SKILL.md      # REST APIs: routes, status codes, pagination, errors, versioning
    │   └── skill.yaml
    ├── rate-limiting/
    │   ├── SKILL.md      # Fixed/sliding window, token bucket, Redis limits, 429, cost protection
    │   └── skill.yaml
    ├── authorization/
    │   ├── SKILL.md      # RBAC/ABAC, roles, JWT vs sessions, IDOR prevention, admin guards
    │   └── skill.yaml
    ├── state-management/
    │   ├── SKILL.md      # Local/global/server/URL/form state, Zustand, Redux, React Query
    │   └── skill.yaml
    ├── redis-caching/
    │   ├── SKILL.md      # Cache-aside, keys/TTLs, sessions, stampede, invalidation
    │   └── skill.yaml
    ├── queues-background-jobs/
    │   ├── SKILL.md      # BullMQ/SQS/Celery, retries, dead-letter, idempotency, scheduling
    │   └── skill.yaml
    ├── websockets-realtime/
    │   ├── SKILL.md      # WebSockets vs SSE vs polling, rooms, auth, Redis adapter, reconnect
    │   └── skill.yaml
    ├── load-balancing/
    │   ├── SKILL.md      # Algorithms, health checks, sticky sessions, SSL, CDN, horizontal scale
    │   └── skill.yaml
    ├── microservices/
    │   ├── SKILL.md      # When to split, boundaries, gateway, sagas, observability
    │   └── skill.yaml
    ├── system-design/
    │   ├── SKILL.md      # Requirements, estimation, DB choice, scaling, trade-offs, failure
    │   └── skill.yaml
    ├── docker-kubernetes/
    │   ├── SKILL.md      # Dockerfiles, Compose, pods, deployments, ingress, probes, rollouts
    │   └── skill.yaml
    └── ci-cd-pipeline/
        ├── SKILL.md      # GitHub Actions: test on push, deploy on merge, secrets, rollback
        └── skill.yaml
```

## Skills in this repo

### 1. api-design — Build REST APIs That Don't Break Clients

- **Resources & routes** — plural nouns, verbs from HTTP, one-level nesting
- **Status codes** — 201 on create, 404/400/401/403/409/422 where they belong, never 200 for an error
- **Pagination** — cursor pagination for large lists, offset only for small ones, limit capped at 100
- **Errors** — one error shape everywhere, stable machine-readable codes, request ID for tracing
- **Versioning** — `/api/v1`, never break a field, deprecate with a sunset date
- **Safety** — auth on every endpoint, token in header, rate-limit headers, idempotency keys, OpenAPI docs

### 2. rate-limiting — Stop Abuse Before It Stops Your App

- **Algorithms** — fixed window, sliding window, token bucket, leaky bucket, when to pick each
- **Storage** — Redis counters for multi-server apps, in-memory only for single-server
- **Limits** — 100/min reads, 5/min login, 3–5/hr signup/reset, daily budget on AI endpoints
- **Headers** — `X-RateLimit-*` on every response, 429 with `Retry-After`
- **Cost protection** — spend caps and alerts, because an AI endpoint without a cap is a Denial of Wallet attack

### 3. authorization — Who Can Do What, Enforced on the Server

- **Authn vs authz** — who you are is not what you can do
- **RBAC / ABAC** — roles for most apps, attributes when ownership matters
- **IDOR prevention** — ownership check on every resource, test with a second user's token
- **Sessions vs JWT** — server sessions revoke instantly, JWTs must be short-lived
- **Admin** — server-side guards in middleware, log every admin action, fail closed

### 4. state-management — Keep App Data Simple and Predictable

- **Five kinds** — local, global, server, URL, and form state, each in its own place
- **Tools** — built-in state first, Zustand for global, Redux only when complex, React Query/SWR for server state
- **Mistakes** — no global state for everything, no duplicate server data, no derived data stored, no stale cache after mutation
- **Optimistic updates** — update immediately, roll back on error

### 5. redis-caching — Make Slow Endpoints Fast

- **Patterns** — cache-aside by default, write-through when reads must never miss
- **Keys & TTLs** — `user:123:profile` pattern, TTL on every key, never share a key across users
- **Uses** — caching, sessions, rate-limit counters, queues, pub/sub
- **Pitfalls** — cache stampede, cold cache on deploy, cached errors, single point of failure

### 6. queues-background-jobs — Stop Making Users Wait

- **Why** — email, images, AI calls, webhooks, and reports must not block the request
- **Tools** — BullMQ (Node), SQS (AWS), Celery (Python), DB queue for small apps
- **Retries** — exponential backoff, 3–5 attempts, then dead-letter queue with an alert
- **Idempotency** — every job runs twice safely, or it will charge twice

### 7. websockets-realtime — Live Updates Without Refresh

- **Transports** — WebSockets for two-way, SSE for one-way, polling only when realtime is not needed
- **Rooms** — one room per chat/document/user, permission checked on join
- **Scaling** — Redis adapter so a message on server A reaches a client on server B
- **Reconnect** — heartbeat, exponential backoff, resume with last-seen message ID

### 8. load-balancing — Spread Traffic So No Server Falls Over

- **Algorithms** — round robin, least connections, IP hash, weighted round robin
- **Health checks** — `/health` must mean the server can serve, not just that it is up
- **Sessions** — stateless with Redis, sticky sessions only as a last resort
- **Scale** — horizontal servers, read replicas, CDN for static assets

### 9. microservices — Split the App Only When It Earns It

- **When** — separate team, separate scaling need, separate failure domain; otherwise stay a modular monolith
- **Boundaries** — one domain per service, own database per service, never share a DB
- **Communication** — REST/gRPC for immediate answers, events/queues for the rest, API gateway as the entry
- **Transactions** — sagas with compensating actions, never two-phase commit
- **Observability** — request ID tracing, structured logs, timeouts, circuit breakers

### 10. system-design — Design Systems That Scale Before You Build Them

- **Requirements first** — features, then latency, availability, consistency, scale
- **Estimation** — users, requests/sec, reads vs writes, storage, bandwidth, with numbers
- **Pieces** — relational vs document vs key-value vs search, queue, CDN, picked by the data
- **Trade-offs** — CAP, consistency vs availability, cost vs complexity, named plainly
- **Failure** — timeouts, retries, circuit breakers, dead-letter, rollback plan

### 11. docker-kubernetes — Ship the Same App Everywhere

- **Docker** — small base image, multi-stage builds, `.dockerignore`, non-root user, no secrets in the image
- **Compose** — one command starts app + DB + Redis for local dev
- **Kubernetes** — Deployments, Services, Ingress, ConfigMaps, Secrets, liveness/readiness probes, resource limits
- **Rollouts** — rolling update, one-command rollback, test on staging first

### 12. ci-cd-pipeline — Test, Build and Deploy on Every Push

- **CI** — lint, type-check, unit tests, security checks on every push and PR, cached deps, failing tests block the merge
- **CD** — staging on every merge, production after staging passes, preview envs per PR, human approval for production
- **Secrets** — GitHub Secrets only, scoped per environment, rotate on leak
- **Rollback** — redeploy the last good commit, keep past deploys available

## Install

### Claude Code / OpenCode / Antigravity

Copy the skill folders into your skills directory:

```bash
# Example: OpenCode / Claude Code skills folder
cp -r skills/api-design skills/rate-limiting skills/authorization skills/state-management skills/redis-caching skills/queues-background-jobs skills/websockets-realtime skills/load-balancing skills/microservices skills/system-design skills/docker-kubernetes skills/ci-cd-pipeline ~/.config/opencode/skills/
```

Or clone the whole repo and point your tool at it:

```bash
git clone https://github.com/Adeen469/Scale-Your-Vibe-Coded-Backend.git
```

### Use it

Ask your AI assistant to build or scale the backend, for example:

> Use the api-design skill and design the API for my todo app.
>
> Use the redis-caching skill and make my slow endpoints fast.
>
> Use the ci-cd-pipeline skill and automate my deploys with GitHub Actions.

## Companion repos

- [Plan Your Website With AI](https://github.com/Adeen469/Plan-your-website-with-AI) — plan first
- [Build Secured Vibe Code Websites](https://github.com/Adeen469/Build-Secured-Vibe-Code-Websites) — secure it
- [Audit Your Vibe Coded Software](https://github.com/Adeen469/Audit-your-vibe-coded-software) — audit and test it
- [Rank and Grow Your Website](https://github.com/Adeen469/Rank-and-Grow-Your-Website) — rank it and grow it

## License

MIT — see [LICENSE](LICENSE).

## Author

Ansari Mohammed Adeen Sufyan ([@Adeen469](https://github.com/Adeen469))
