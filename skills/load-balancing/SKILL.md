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

## L4 vs L7 load balancing

- Use L4 (transport layer) when you need raw speed and the balancer does not need to look inside the request, because L4 routes on IP and port only, adds under 1 ms of latency, and handles millions of connections per second.
- Use L7 (application layer) when routing depends on the request itself, meaning path, host, header, or cookie, because only L7 can send `/api` to one pool and `/` to another, or route by `Authorization` header.
- Use L4 for TCP services that are not HTTP, meaning databases, game servers, and raw TCP, because L7 only understands HTTP.
- Use L7 when you need SSL termination, header rewriting, rate limiting per path, or sticky sessions by cookie, because L4 cannot see any of that.
- Remember the cost: L7 parses every request, so it uses 2-5x the CPU of L4 at the same request rate, and it adds 1-5 ms of latency; budget for that when sizing the balancer.
- Remember the failure mode: an L7 balancer that mis-parses a request returns a 502, while an L4 balancer passes the bytes through and the backend decides; test L7 with the real traffic shape, not just a health check.
- Use L4 in front of L7 when traffic is huge, because L4 spreads the load across several L7 balancers, and each L7 balancer only handles its share.

| | L4 | L7 |
|---|---|---|
| Sees | IP, port, TCP | URL, headers, cookies, body |
| Latency added | < 1 ms | 1-5 ms |
| Routes by | IP + port | Path, host, header, cookie |
| SSL termination | No | Yes |
| Best for | Raw TCP, huge throughput | HTTP routing, sticky cookies, rate limits |

## NGINX upstream config

- Use `least_conn` when requests take different times, because round robin sends the same count to a slow server and a fast server, while `least_conn` sends each request to the server with the fewest active connections.
- Set `max_fails=3 fail_timeout=30s` on each server, because a server that fails 3 times in 30 seconds is taken out of the pool for 30 seconds.
- Set `proxy_connect_timeout 2s`, `proxy_send_timeout 5s`, `proxy_read_timeout 10s`, because a connect that takes longer than 2 seconds means the server is dead, and a read that takes longer than 10 seconds means the request is stuck.
- Set `keepalive 32` on the upstream, because reusing connections to the backends avoids a new TCP handshake and TLS handshake per request, which costs 1-3 ms each.
- Set `client_max_body_size 10m`, because the default 1 MB rejects legitimate uploads, and a 413 error looks like a bug in the app.

```nginx
# /etc/nginx/conf.d/app.conf — 3 backends, least_conn, health-aware
upstream app {
    least_conn;
    server 10.0.0.11:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.13:3000 max_fails=3 fail_timeout=30s backup; # only used when the others are down
    keepalive 32;
}

server {
    listen 443 ssl;
    server_name app.example.com;
    ssl_certificate /etc/ssl/app.example.com.crt;
    ssl_certificate_key /etc/ssl/app.example.com.key;
    ssl_protocols TLSv1.2 TLSv1.3; # never TLS 1.0 or 1.1
    client_max_body_size 10m;

    location /api/ {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_send_timeout 5s;
        proxy_read_timeout 10s;
        proxy_next_upstream error timeout http_502 http_503; # retry the next server, once
        proxy_next_upstream_tries 2;
    }

    location /health {
        access_log off;
        return 200 "ok\n";
    }
}
```

## HAProxy config

- Use HAProxy when you need the most control over health checks, queueing, and connection limits, because its health-check language and stats page are richer than NGINX's, and it is the standard choice for pure TCP and high-connection L4/L7 work.
- Set `maxconn 50000` globally and `maxconn 10000` per backend server, because a backend that accepts more connections than it can serve queues them and times out, and the balancer must shed load before the backend does.
- Set `timeout connect 2s`, `timeout client 30s`, `timeout server 30s`, because a client that is idle for 30 seconds is gone, and a server that does not answer in 30 seconds is stuck.
- Set `option httpchk GET /health` with `http-check expect status 200`, because a server that returns 200 only when its database is reachable is the only server that should receive traffic.

```haproxy
# /etc/haproxy/haproxy.cfg — 3 backends, leastconn, active health checks
global
    maxconn 50000
    log stdout local0

defaults
    mode http
    timeout connect 2s
    timeout client 30s
    timeout server 30s
    option httplog

frontend http_in
    bind *:80
    bind *:443 ssl crt /etc/ssl/app.example.com.pem alpn h2,http/1.1
    http-request redirect scheme https unless { ssl_fc }
    default_backend app

backend app
    balance leastconn
    option httpchk GET /health
    http-check expect status 200
    default-server inter 5s rise 2 fall 3 maxconn 10000
    cookie SERVERID insert indirect nocache # sticky session by cookie
    server web1 10.0.0.11:3000 cookie s1 check
    server web2 10.0.0.12:3000 cookie s2 check
    server web3 10.0.0.13:3000 cookie s3 check backup
```

## Health check config

- Check every server every 5 seconds (`interval 5s`), because a 30-second interval leaves a dead server in the pool for 30 seconds, and a 1-second interval floods a small server with checks.
- Mark a server up after 2 consecutive successes (`rise 2`), because one success after a restart can be a fluke, and 2 proves it is stable.
- Mark a server down after 3 consecutive failures (`fall 3`), because one failure can be a single slow request, and 3 proves the server is dead.
- Set the check timeout to 2 seconds, because a health check that takes longer than 2 seconds means the server is too slow to serve traffic anyway.
- Return 200 from `/health` only when the server can serve traffic, meaning the database answers a `SELECT 1` in under 1 second, because a server that is up but cannot reach the database is not healthy.
- Keep the health endpoint cheap: no auth, no heavy query, response under 10 ms, because a check that costs 100 ms every 5 seconds per server is a tax on every backend.
- Log health-check failures as alerts, not as noise, because a server flapping between up and down is the first sign of a dying server.

## Sticky session options

- Prefer no sticky sessions, because a stateless server behind a round-robin balancer survives any server dying, and sessions live in Redis where any server can read them.
- Use cookie-based stickiness when the app cannot be made stateless, because the balancer inserts a cookie (`SERVERID=s1`) on the first response and routes later requests by it, and the client needs no change.
- Use IP hash when cookies are not possible, meaning a client that strips cookies, because the balancer hashes the client IP to pick a server, but a NAT with 1,000 users behind one IP sends all of them to one server.
- Set a sticky-cookie expiry of 1 hour or less, because a cookie that lives for a day pins a user to a server that may have been replaced hours ago.
- Remember the failure mode: a sticky user whose server dies loses the session unless the session is also in Redis, so sticky sessions are a convenience, never a replacement for shared session storage.
- Test the failover: kill one backend and confirm sticky users are re-routed and re-authenticated, not stuck on a dead server.

## SSL termination notes

- Terminate SSL at the balancer, because one certificate on the balancer is simpler than a certificate on every server, and the balancer's hardware is built for TLS handshakes.
- Use TLS 1.2 and TLS 1.3 only, because TLS 1.0 and 1.1 are broken and browsers warn on them.
- Redirect HTTP to HTTPS at the balancer with a 301, because a redirect in the app is a redirect the balancer could have done before the request reached the app.
- Set `Strict-Transport-Security: max-age=31536000; includeSubDomains` on HTTPS responses, because it tells browsers to never use plain HTTP for the domain again.
- Renew certificates automatically with Let's Encrypt and a 30-day expiry alert, because a certificate that expires at 3 AM is an outage that was scheduled weeks in advance.
- Pass `X-Forwarded-Proto: https` to the backends, because the app must know the original request was HTTPS, or it generates `http://` links and redirects in a loop.
- Keep the balancer-to-backend traffic on a private network, because plain HTTP inside a private VPC is acceptable, and plain HTTP across the public internet is not.

## Concrete numbers

- Size one backend at 1,000-5,000 requests per second for a typical Node.js API, and 5,000-20,000 for Go or Rust, because the number decides how many servers the balancer needs, not the other way round.
- Set `worker_connections 4096` in NGINX, because the default 512 caps a balancer at about 500 concurrent connections.
- Set the balancer's `maxconn` to 50,000, and each backend's `maxconn` to 10,000, because the balancer must shed load before the backends drown.
- Retry a failed request on the next server at most once (`proxy_next_upstream_tries 2`), because retrying a request that writes data can charge a customer twice.
- Set the client body limit to 10 MB, the proxy connect timeout to 2 seconds, the send timeout to 5 seconds, and the read timeout to 10-30 seconds, because those numbers fail fast on a dead server and give a slow server room to finish.
- Keep the health-check interval at 5 seconds, rise 2, fall 3, timeout 2 seconds, because those numbers detect a dead server in 15 seconds and confirm a recovered server in 10 seconds.
- Budget the balancer itself: one NGINX instance handles 10,000-50,000 concurrent connections on 2 CPU cores and 2 GB RAM, so run two balancers in active-passive with a floating IP, because one balancer is a single point of failure.

## Worked example: 3 servers behind NGINX end to end

- Run 3 identical Node.js servers on 10.0.0.11, 10.0.0.12, 10.0.0.13, port 3000, each holding 2 GB RAM, because that is the smallest setup that survives one server dying.
- Put one NGINX balancer in front with the `upstream app` config above, `least_conn`, `max_fails=3 fail_timeout=30s`, and `proxy_next_upstream_tries 2`, because a request that hits a dead server must be retried once on a live one.
- Give every server a `/health` endpoint that returns 200 only when `SELECT 1` on the database succeeds in under 1 second, and check it every 5 seconds with rise 2 and fall 3, because a server that cannot reach the database must leave the pool in 15 seconds.
- Store sessions in Redis, not in memory, so no sticky sessions are needed and any server can serve any user, because a server that dies must not take its users' sessions with it.
- Terminate TLS 1.2/1.3 at NGINX, redirect HTTP to HTTPS, and pass `X-Forwarded-Proto` to the backends, because the app must generate HTTPS links.
- Load-test with 3,000 requests per second for 10 minutes: expect p95 latency under 200 ms, zero 502s, and all 3 servers within 10% of each other's request count, because `least_conn` balances uneven request times.
- Kill 10.0.0.12 mid-test and confirm: the health check removes it within 15 seconds, in-flight requests retry once on another server, p95 stays under 300 ms, and the other 2 servers absorb the load, because that is the whole point of the balancer.

## Pass/fail checklist

- [ ] At least 2 backend servers, and the app still works when any one is killed.
- [ ] Health check runs every 5 seconds, rise 2, fall 3, timeout 2 seconds, and returns 200 only when the database is reachable.
- [ ] A dead server stops receiving traffic within 15 seconds of dying.
- [ ] Failed requests retry at most once on another server, and never retry a write twice.
- [ ] SSL terminates at the balancer with TLS 1.2/1.3 only, HTTP redirects to HTTPS, and `X-Forwarded-Proto` reaches the backends.
- [ ] Sessions live in Redis, not in server memory, and no sticky session is required.
- [ ] Load test hits the target requests per second with p95 under 200 ms and zero 502s.
- [ ] A second balancer exists or is planned, because one balancer is a single point of failure.

## Report the scaling

- List the servers, the balancer, the algorithm, and the health check.
- List the session storage and whether sticky sessions are used.
- List the CDN and cache rules.
- List the load-test result, meaning the requests per second and the latency at the target user count.
- End with a verdict, meaning the app scales, or the bottleneck that stops it.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
