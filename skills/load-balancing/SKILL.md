---
name: load-balancing
description: >
  Add load balancing to any backend in any language or framework:
  what a load balancer does, algorithms (round robin, least
  connections, IP hash), health checks, sticky sessions, SSL
  termination, horizontal scaling, and CDN. Covers the mistakes
  vibe-coded apps make most, such as one server for everything,
  and no health check. Use when the user asks to handle more
  traffic, scale the backend, or stop one server from falling over.
---

# Load Balancing

You spread traffic across servers so no single server falls over. One server has a limit, so you add more servers, you put a load balancer in front of them, and the balancer sends each request to a healthy server. You work in any language or framework, because the balancer sits in front of the app and does not care what the app is written in.

## Rules

- Never run production on one server with no backup, because one server is a single point of failure.
- Health-check every server, because a dead server must stop receiving traffic.
- Keep servers stateless, because a server that holds session state in memory cannot be replaced.
- Terminate SSL at the balancer, because it is simpler and faster than SSL on every server.
- Measure before scaling, because adding servers to a database bottleneck makes nothing faster.

## What a load balancer does

- Use a load balancer to distribute requests across servers, so no server gets more than it can handle.
- Use it to detect dead servers and stop sending them traffic, because a server that is down must not receive requests.
- Use it to terminate SSL, meaning the balancer handles HTTPS and talks HTTP to the servers, because it is simpler and the balancer is built for it.
- Use it to route by path or host, meaning `/api` goes to one service and `/` goes to another, because routing at the balancer is simpler than routing in the app.

## Algorithms

- Use round robin by default, meaning each request goes to the next server in turn, because it is simple and fair when servers are equal.
- Use least connections when requests take different times, because it sends each request to the server with the fewest active connections.
- Use IP hash when a client must hit the same server, because it hashes the client IP to pick a server, but prefer stateless sessions over IP hash.
- Use weighted round robin when servers have different sizes, because a bigger server should get more traffic.

## Health checks and sticky sessions

- Health-check every server every few seconds, meaning a `/health` endpoint that returns 200 when the server is ready, because a server that fails the check must leave the pool.
- Return 200 from `/health` only when the server can actually serve traffic, meaning the database is reachable, because a server that is up but cannot reach the database is not healthy.
- Avoid sticky sessions when you can, because a sticky session ties a user to one server and breaks when that server dies, so store sessions in Redis instead.
- Use sticky sessions only when the app cannot be made stateless, and say so plainly.

## Horizontal scaling and CDN

- Scale horizontally by adding servers, because adding servers is cheaper and safer than buying a bigger server.
- Scale the database separately, because the database is usually the bottleneck, and read replicas and caching help more than app servers.
- Put a CDN in front of static assets, because a CDN serves images, CSS and JavaScript from near the user, and the origin server never sees those requests.
- Cache at the edge, because a cached page is a page the servers never have to build.

## Report the scaling

- List the servers, the balancer, the algorithm, and the health check.
- List the session storage and whether sticky sessions are used.
- List the CDN and cache rules.
- List the load-test result, meaning the requests per second and the latency at the target user count.
- End with a verdict, meaning the app scales, or the bottleneck that stops it.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
