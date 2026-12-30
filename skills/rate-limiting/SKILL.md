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
- Limit by account as well as by IP on login and OTP verification, meaning 5 OTP attempts per code and a lockout after repeated failures, because distributed guessing rotates IPs and only the per-account counter sees the whole attack.
- Treat credential stuffing as its own pattern, meaning many accounts tried once each from many IPs, so watch failure rate across accounts and step up CAPTCHA or MFA challenges when it spikes, because per-account limits never trip when each account is tried once.
- Cap request body size, upload size and expensive search or export endpoints, and set timeouts on slow queries, because application-layer denial of service needs no botnet when one request can make the server do minutes of work, including regex inputs that backtrack catastrophically (ReDoS), so user-supplied patterns are never compiled as regex and long inputs are rejected before matching.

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

## Middleware code

- Put the limit check in one middleware that wraps every route, because a limit added per handler is a limit forgotten on the next handler.
- Run the limit check before the handler and after authentication, because an authenticated limit is keyed by user and an anonymous limit is keyed by IP, and the key depends on knowing who the caller is.
- Skip the limit only for health checks, meaning `GET /health`, because a load balancer that cannot reach health checks takes the server out of rotation.
- Count the request even when it fails validation, because an attacker probing with bad requests is still load.
- Return the headers on every response, including the 429, because the client needs `Retry-After` most when it is blocked.

```js
// Generic rate-limit middleware (Express-style pseudocode, adapts to any stack)
async function rateLimit({ keyFn, limit, windowSec, store }) {
  return async (req, res, next) => {
    const key = keyFn(req); // e.g. `rl:login:${req.ip}` or `rl:ai:${req.user.id}`
    const now = Math.floor(Date.now() / 1000);
    const result = await store.checkAndIncrement(key, limit, windowSec, now);
    res.set("X-RateLimit-Limit", limit);
    res.set("X-RateLimit-Remaining", Math.max(0, limit - result.count));
    res.set("X-RateLimit-Reset", result.resetAt);
    if (result.count > limit) {
      res.set("Retry-After", result.resetAt - now);
      return res.status(429).json({
        error: { code: "RATE_LIMITED", message: "Too many requests, retry later" },
      });
    }
    next();
  };
}

// Wiring: different limits per endpoint type, one middleware each
app.post("/api/v1/auth/login", rateLimit({ keyFn: r => `rl:login:${r.ip}`, limit: 5, windowSec: 60 }), loginHandler);
app.post("/api/v1/auth/signup", rateLimit({ keyFn: r => `rl:signup:${r.ip}`, limit: 3, windowSec: 3600 }), signupHandler);
app.post("/api/v1/ai/chat", rateLimit({ keyFn: r => `rl:ai:${r.user.id}`, limit: 100, windowSec: 86400 }), aiHandler);
```

## Redis Lua scripts — atomic counters

- Run the check-and-increment in one Lua script, because a read-then-write in two round trips races: two servers can both read 99 and both allow request 100 and 101.
- Use `SET key value NX EX window` on first sight, then `INCR` on later hits, because the TTL set once at creation stops the key from living forever.
- Return the count and the reset time from the script, because the middleware needs both to set the headers without a second call.
- Keep the script under 20 lines and load it once with `SCRIPT LOAD`, because a script sent on every request wastes bandwidth and a long script is hard to audit.

```lua
-- Fixed window, atomic: KEYS[1] = counter key, ARGV[1] = window seconds, ARGV[2] = now (unix)
local count = redis.call("INCR", KEYS[1])
if count == 1 then
  redis.call("EXPIRE", KEYS[1], ARGV[1])
  return { count, tonumber(ARGV[2]) + tonumber(ARGV[1]) }
end
local ttl = redis.call("TTL", KEYS[1])
return { count, tonumber(ARGV[2]) + ttl }
```

```lua
-- Token bucket, atomic: KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refill per second, ARGV[3] = now (ms), ARGV[4] = tokens wanted
local data = redis.call("HMGET", KEYS[1], "tokens", "updated")
local tokens = tonumber(data[1]) or tonumber(ARGV[1])
local updated = tonumber(data[2]) or tonumber(ARGV[3])
local elapsed = math.max(0, tonumber(ARGV[3]) - updated) / 1000
tokens = math.min(tonumber(ARGV[1]), tokens + elapsed * tonumber(ARGV[2]))
local allowed = tokens >= tonumber(ARGV[4])
if allowed then tokens = tokens - tonumber(ARGV[4]) end
redis.call("HMSET", KEYS[1], "tokens", tokens, "updated", ARGV[3])
redis.call("EXPIRE", KEYS[1], 86400)
return { allowed and 1 or 0, tokens }
```

- Use the fixed-window script for login and signup, because simplicity beats precision there and the boundary burst is small at 5/min.
- Use the token-bucket script for user-facing APIs, because it allows a burst of 20 requests and refills at 2/second, which feels fast to real users and still caps the average.
- Set capacity 20 and refill 2/second as the default bucket, because that allows a page load's burst and holds the average to 120/minute.

## Distributed edge cases

- Assume clock skew of up to 2 seconds between servers and never trust a single server's clock for window boundaries, because a window computed from a fast clock lets extra requests through.
- Pass the timestamp from the server into the Lua script, meaning `Date.now()` at the middleware, because Redis time and app-server time can disagree by seconds.
- Treat Redis as a single point of failure and decide fail-open vs fail-closed per endpoint before launch, because the decision made during an outage is always the wrong one.
- Fail open for read endpoints, meaning allow the request and log a warning, because a Redis outage must not take the whole site down.
- Fail closed for login, signup, password reset and payment endpoints, meaning reject with 503, because an attacker who can knock out Redis must not get unlimited login attempts.
- Watch for hot keys, meaning one key getting thousands of writes per second, because a single popular IP or a single endpoint key can saturate one Redis shard.
- Split a hot key into 10 sub-keys, meaning `rl:login:{ip}:0` through `:9` chosen at random, and sum them on read, because spreading the writes across shards removes the hotspot.
- Use Redis Cluster with at least 3 nodes and a 1-second connection timeout, because a limiter that waits 30 seconds on a dead Redis is a limiter that times out every request.

## Concrete limits per endpoint type

- Login: 5 attempts per minute per IP and per account, then lock the account for 15 minutes after 10 failed attempts in an hour, because brute force needs many tries and real users mistype at most a few times.
- Signup: 3 per hour per IP and 1 per hour per email, because fake accounts are created in bulk and real users sign up once.
- Password reset: 3 per hour per email and 5 per hour per IP, because reset emails cost money and the endpoint is a spam vector.
- AI endpoints: 100 requests per day per free user and 1,000 per day per paid user, with a daily spend cap of ₹500 per free user and ₹5,000 per paid user, because one user can burn the whole AI budget in an hour.
- AI cost math: at ₹0.50 per 1,000 tokens and ~2,000 tokens per chat reply, one reply costs ~₹1, so 100 replies a day is ~₹100 per user per day, and 1,000 free users at the cap is ₹1,00,000 a day, which is why the cap and the alert exist.
- General reads: 100 per minute per user, 60 per minute per IP for anonymous users, because real users rarely hit it and scrapers do.
- Writes: 30 per minute per user, because a real user cannot meaningfully submit more than that.
- Global backstop: 1,000 requests per second for the whole app, with an alert at 70% and a page at 90%, because a flood that beats every per-user limit still needs a ceiling.

## Worked example — login brute-force protection end to end

- Attacker tries 5 passwords in a minute against one account from one IP: the 6th attempt gets 429 with `Retry-After: 60`.
- Attacker switches IPs and tries 10 more: the per-account counter hits 10 failures in the hour and the account locks for 15 minutes, returning 423 with "account temporarily locked".
- Legitimate user mistypes twice, then remembers the password: 2 of 5 attempts used, login succeeds, counter resets on success, because a successful login clears the failure count.
- Redis goes down during the attack: login fails closed with 503, reads keep working fail-open, and the on-call gets paged, because the fail-open/fail-closed decision was made before launch.
- Cost check: at 5 attempts per minute per IP, an attacker needs 12,000 IPs to try 60,000 passwords an hour, which is why the per-account lock matters more than the per-IP limit.

## Pass/fail checklist

- [ ] Every public endpoint has a limit, a key, and an algorithm listed.
- [ ] Login is 5/min per IP and per account, with a 15-minute lock after 10 failures per hour.
- [ ] Signup is 3/hour per IP, password reset 3/hour per email.
- [ ] AI endpoints have a per-user daily request cap and a daily spend cap in rupees.
- [ ] Counter check-and-increment runs in one Lua script, never read-then-write.
- [ ] Fail-open vs fail-closed is decided per endpoint and written down.
- [ ] 429 returns `Retry-After` and the standard error shape, never a 200.
- [ ] A burst test past the limit returns 429 and the headers show the remaining count dropping to 0.
- [ ] OTP verification is capped per code and per account, and login failure rate across accounts is monitored for credential stuffing.
- [ ] Body and upload sizes are capped, expensive endpoints have their own limits, and no user input is compiled as a regex.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
