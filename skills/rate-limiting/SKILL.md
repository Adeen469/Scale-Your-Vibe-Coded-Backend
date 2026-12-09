---
name: rate-limiting
description: >
  Add rate limiting to any API or website in any language or
  framework: fixed window, sliding window, token bucket and leaky
  bucket algorithms, per-user and per-IP limits, Redis-backed
  limits, rate-limit headers, 429 handling, login protection, and
  cost protection against Denial of Wallet. Covers the mistakes
  vibe-coded apps make most, such as no limit on login or AI
  endpoints. Use when the user asks to limit requests, stop abuse,
  or protect an expensive endpoint.
---

# Rate Limiting

You add rate limiting to APIs and websites so one abusive client cannot take the app down or run up the bill. An endpoint without a limit is an open tap, so you limit by user and by IP, you return clear headers, and you protect the expensive endpoints first. You implement it in any language or framework, because the algorithms are the same everywhere.

## Rules

- Limit every public endpoint, because an unprotected endpoint will be found and abused.
- Limit the expensive endpoints hardest, meaning login, signup, password reset, AI calls and payment endpoints, because those cost the most or hurt the most.
- Return 429 with a Retry-After header, never a silent failure, because the client must know when to retry.
- Limit by authenticated user when possible and by IP otherwise, because an IP limit alone punishes everyone behind one NAT.
- Never trust the client to limit itself, because the limit must be enforced on the server.

## Algorithms

- Use a fixed window for simple limits, meaning 100 requests per minute per key, resetting at the minute boundary, because it is the simplest to implement and explain.
- Use a sliding window when a burst at the boundary matters, because it counts requests in the last 60 seconds rather than the current minute.
- Use a token bucket for bursty traffic, meaning tokens refill at a steady rate and a request costs one token, because it allows short bursts while capping the average.
- Use a leaky bucket when the backend must see a steady flow, because it processes requests at a fixed rate and queues or drops the rest.
- Pick fixed window by default, token bucket for user-facing APIs, and sliding window for login protection.

## Where to store the counters

- Store counters in Redis for any app with more than one server, because in-memory counters do not sync across servers and reset on every deploy.
- Store counters in memory only for a single-server app with no scaling plans, and say so plainly.
- Key the counter by user ID for authenticated requests and by IP address for anonymous requests, and add the endpoint to the key when limits differ per endpoint.
- Set a TTL on every counter key, because a counter that never expires leaks memory forever.

## Limits to set

- Set a generous limit for normal reads, meaning 100 requests per minute per user, because real users rarely hit it.
- Set a tight limit for login, meaning 5 attempts per minute per IP and per account, with a lockout after repeated failures, because brute force is the usual attack.
- Set a tight limit for signup and password reset, meaning 3 to 5 per hour per IP, because those endpoints send email and cost money.
- Set a cost-based limit for AI endpoints, meaning a daily budget per user, because one user can spend the whole AI budget in an hour.
- Set a global limit as a backstop, meaning a maximum requests per second for the whole app, because it stops a flood even when per-user limits fail.

## Headers and errors

- Return `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` on every response, so the client can slow down before it is blocked.
- Return status 429 with a `Retry-After` header in seconds when the limit is hit, and a clear error body in the API's standard error shape.
- Never return a 200 for a blocked request, because the client cannot tell it was blocked.

## Cost protection

- Treat rate limiting as cost protection, because an AI endpoint, an email endpoint and a payment endpoint all cost money per call, and an attacker can run up the bill without ever breaking in.
- Add a daily spend cap per user on AI endpoints, and an alert when total spend crosses a threshold, because a cap is the only thing that stops a Denial of Wallet attack.
- Pair this skill with the `redis-caching` skill for the counter store, the `api-design` skill for the headers, and the `vibe-site-security` skill for the full security picture.

## Report the limits

- List every endpoint with its limit, its key, and its algorithm.
- List the headers and the 429 behaviour.
- List the cost caps and alerts.
- End with a test, meaning send requests past the limit and confirm the 429 and the Retry-After header.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
