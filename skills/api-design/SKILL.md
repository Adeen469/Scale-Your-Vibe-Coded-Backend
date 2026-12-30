---
name: api-design
description: >
  Design clean REST APIs for any language or framework: resources
  and routes, HTTP verbs and status codes, pagination and
  filtering, versioning, error format, idempotency,
  authentication, rate-limit headers, and OpenAPI documentation.
  Covers the mistakes vibe-coded APIs make most, such as GET
  requests that change data, 200 for every error, and no
  pagination. Use when the user asks to build an API, design
  endpoints, or fix a messy backend.
---

# API Design

You design clean REST APIs that any client can use without guessing. A good API is predictable, so the same pattern works on every endpoint, errors mean the same thing everywhere, and a client written once keeps working when the API grows. You design for any language or framework, because the rules are the same in Node, Python, Go, PHP, or any other stack.

## Rules

- Name resources with plural nouns, never verbs in the path, because the HTTP verb is the action.
- Use the right status code for every response, because 200 for an error breaks every client.
- Paginate every list endpoint, because an unpaginated list is a denial-of-service on your own database.
- Version the API from day one, because a breaking change without a version breaks every client at once.
- Never trust the client, because every input is validated on the server, every price is checked on the server, and every permission is checked on the server.

## Resources and routes

- Model the API as resources, meaning `/users`, `/orders`, `/posts`, with nested resources only one level deep, such as `/users/123/orders`.
- Use GET for reading, POST for creating, PUT or PATCH for updating, and DELETE for deleting, and never use GET to change data.
- Use query parameters for filtering, sorting and searching, meaning `/posts?status=published&sort=created_at&order=desc`, and keep the path clean.
- Return the created resource in a POST response with status 201, and return 204 with no body for a successful DELETE.
- Use 404 for a missing resource, 400 for a bad request, 401 for missing authentication, 403 for missing permission, 409 for a conflict, 422 for a validation error, and 500 only for a real server failure.

## Pagination and filtering

- Paginate with cursor pagination for large lists, meaning `?cursor=abc&limit=20`, because offset pagination gets slow and skips rows when data changes.
- Use offset pagination only for small, stable lists, meaning `?page=2&limit=20`, and cap the limit at 100.
- Return pagination metadata with every list, meaning the next cursor, the total count when cheap, and the limit used.
- Filter on the server, never by sending the whole table to the client, because the client cannot filter what it should never have received.

## Errors

- Return every error in the same shape, meaning `{ "error": { "code": "VALIDATION_FAILED", "message": "Email is required", "details": [...] } }`, so the client can handle it once.
- Give each error a stable machine-readable code, because the message is for humans and the code is for the client.
- Never leak internals in an error, meaning no stack traces, no SQL, and no file paths in production.
- Log the full error on the server with a request ID, and return the request ID to the client, so a bug report can be traced.

## Versioning and compatibility

- Version with a URL prefix, meaning `/api/v1/users`, because it is the simplest version that works everywhere.
- Never break an existing field, because removing or renaming a field breaks every client that uses it, so add new fields and deprecate old ones instead.
- Deprecate with a warning header and a sunset date, and give clients at least one release cycle to move.
- Keep the response shape stable, meaning the same field always has the same type, because a field that is sometimes a string and sometimes an object breaks every client.

## Authentication and safety

- Authenticate every endpoint except the ones that must be public, because an open endpoint is a door with no lock.
- Send the token in the Authorization header, never in the URL, because URLs are logged everywhere.
- Return rate-limit headers on every response, meaning `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`, and return 429 with a `Retry-After` header when the limit is hit.
- Make mutating requests idempotent with an `Idempotency-Key` header, because a retried payment must not charge twice.
- Document the API with OpenAPI, because a documented API is a usable API, and generate the docs from the code so they never go stale.
- Validate ranges, not only types, on every numeric field, meaning quantity is an integer from 1 to a cap, amounts are positive, and page size is capped, because a correctly typed -1 still breaks orders, balances and pagination.
- Bind request bodies to an explicit allowlist of fields and reject unknown fields, because mass assignment turns an extra field in the JSON into a changed role, price or owner.
- Return the same response shape and timing for existing and non-existing accounts on auth-adjacent endpoints, because different errors enumerate your users for attackers.

## Timeouts

- Set a timeout on every call your API makes to another service, meaning database, payment, email and AI calls each get a deadline, because a call with no timeout hangs your request, your worker and eventually your whole server.
- Pick timeouts from the numbers, meaning 2 seconds for reads and 5 seconds for writes to internal services, 10 seconds maximum for third-party APIs, because a timeout longer than the user will wait only ties up connections.
- Set a server-side request timeout too, meaning the API itself answers 504 instead of holding the connection open forever, because clients retry and pile up behind a hung endpoint.
- Retry only idempotent requests after a timeout, with backoff and at most 3 attempts, because a timed-out POST may have succeeded on the server and a blind retry can double-charge.
- Make the timeout shorter than the caller's timeout at every hop, meaning if the client waits 10 seconds, your API must give up on its dependencies by 8, because the inner call must fail first so the outer layer can still return a clean error.

## Report the design

- List every endpoint with its method, path, auth, request shape and response shape.
- List the error codes and what each one means.
- List the pagination, filtering and versioning rules.
- End with a checklist, meaning every endpoint has auth, validation, pagination, error shape and docs.

## OpenAPI 3 example — one resource, fully specified

- Write the OpenAPI document first, then the code, because a spec written after the code never matches the code.
- Keep one OpenAPI file per API version, meaning `openapi/v1.yaml`, and lint it in CI with `npx @redocly/cli lint`, because a broken spec breaks every generated client.
- Version the spec with the API, meaning a v2 gets a new file, because mixing versions in one document confuses every tool.
- Include an error schema every endpoint references, because an error shape documented once is an error shape clients can rely on.
- Document every error code the endpoint can return, meaning 400, 401, 403, 404, 409, 422 and 429, because an undocumented error is an unhandled error in the client.

```yaml
openapi: 3.0.3
info:
  title: Example Users API
  version: 1.0.0
servers:
  - url: https://api.example.com/api/v1
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    User:
      type: object
      required: [id, email, created_at]
      properties:
        id:
          type: string
          format: uuid
          example: 550e8400-e29b-41d4-a716-446655440000
        email:
          type: string
          format: email
          example: maalik@example.com
        name:
          type: string
          maxLength: 100
          example: Maalik Ansari
        role:
          type: string
          enum: [user, moderator, admin]
          default: user
        created_at:
          type: string
          format: date-time
    CreateUser:
      type: object
      required: [email, name]
      properties:
        email:
          type: string
          format: email
          maxLength: 254
        name:
          type: string
          minLength: 1
          maxLength: 100
        role:
          type: string
          enum: [user, moderator]
          # never allow the client to create an admin
    Error:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          example: VALIDATION_FAILED
        message:
          type: string
          example: Email is required
        details:
          type: array
          items:
            type: object
            properties:
              field: { type: string, example: email }
              issue: { type: string, example: must be a valid email }
        request_id:
          type: string
          example: req_01J9K2M3N4P5Q6R7S8T9
paths:
  /users:
    get:
      summary: List users
      security: [{ bearerAuth: [] }]
      parameters:
        - { name: cursor, in: query, schema: { type: string } }
        - { name: limit, in: query, schema: { type: integer, default: 20, maximum: 100 } }
      responses:
        "200":
          description: Page of users
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: "#/components/schemas/User" }
                  next_cursor: { type: [string, "null"] }
        "401": { $ref: "#/components/responses/Unauthorized" }
        "429": { $ref: "#/components/responses/TooManyRequests" }
    post:
      summary: Create a user
      security: [{ bearerAuth: [] }]
      parameters:
        - { name: Idempotency-Key, in: header, required: false, schema: { type: string, format: uuid } }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/CreateUser" }
      responses:
        "201":
          description: User created
          content:
            application/json:
              schema: { $ref: "#/components/schemas/User" }
        "409":
          description: Email already exists
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Error" }
        "422":
          description: Validation failed
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Error" }
  /users/{id}:
    get:
      summary: Get one user
      security: [{ bearerAuth: [] }]
      parameters:
        - { name: id, in: path, required: true, schema: { type: string, format: uuid } }
      responses:
        "200":
          description: One user
          content:
            application/json:
              schema: { $ref: "#/components/schemas/User" }
        "404":
          description: No user with that id
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Error" }
```

- Reuse the `Error` schema on every endpoint, because copy-pasting the error shape per endpoint guarantees drift.
- Mark `role: admin` as not creatable in the request schema, because a client that can set its own role is a privilege-escalation bug.
- Cap `limit` at 100 in the spec itself, because the spec is the contract the client reads first.

## Webhooks

- Design webhooks as events, meaning `user.created`, `order.paid`, `payment.failed`, because the receiver routes on the event name.
- Send every webhook with a signature header, meaning `X-Webhook-Signature: t=1699999999,v1=<hex>`, because an unsigned webhook can be faked by anyone.
- Sign with HMAC-SHA256 over `timestamp + "." + raw_body` using a per-receiver secret, and verify with a constant-time compare, because a timing attack on the compare leaks the signature.
- Reject any webhook older than 5 minutes, because a replayed webhook from last week must not re-fire an action.
- Retry with exponential backoff, meaning attempts at 0s, 1 min, 5 min, 15 min, 1 h, 6 h, then stop after 6 attempts over ~24 h, because a receiver that is down for an hour must not lose the event.
- Retry only on 5xx and timeouts, never on 4xx, because a 400 means the receiver rejected the payload and retrying it changes nothing.
- Send an `Idempotency-Key` header on every delivery, meaning the receiver dedupes on it, because a retry that arrives twice must not charge twice.
- Include the event id, event type, timestamp and API version in every payload, because the receiver needs all four to route, dedupe and parse safely.

```js
// Verify a webhook signature (language-neutral pseudocode)
function verifyWebhook(rawBody, signatureHeader, secret) {
  const [t, v1] = parseHeader(signatureHeader); // t=1699999999,v1=abc...
  if (Math.abs(Date.now() / 1000 - t) > 300) return false; // older than 5 min
  const expected = hmacSha256(secret, t + "." + rawBody);
  return timingSafeEqual(expected, v1);
}
```

## Cursor pagination code

- Encode the cursor as opaque base64, meaning `base64(JSON({ created_at, id }))`, because the client must never parse or construct a cursor.
- Sort by `(created_at DESC, id DESC)` and filter `WHERE (created_at, id) < (cursor.created_at, cursor.id)`, because a stable tiebreak on id stops rows from being skipped or repeated when two rows share a timestamp.
- Default the page size to 20 and cap it at 100, and clamp any larger request to 100 instead of erroring, because a client asking for 10,000 rows is a load problem, not a validation problem.
- Fetch `limit + 1` rows, return the first `limit`, and set `next_cursor` from the extra row, because fetching one extra row is the cheapest way to know a next page exists.
- Return `next_cursor: null` on the last page, because the client needs a clear end signal, not an empty page guess.

```js
// Opaque cursor encode / decode
function encodeCursor(row) {
  return Buffer.from(JSON.stringify({ c: row.created_at, i: row.id })).toString("base64url");
}
function decodeCursor(cursor) {
  const { c, i } = JSON.parse(Buffer.from(cursor, "base64url").toString("utf8"));
  if (!c || !i) throw new Error("INVALID_CURSOR");
  return { created_at: c, id: i };
}

// List handler: limit 20 default, 100 max, fetch limit + 1
async function listUsers({ cursor, limit = 20 }) {
  limit = Math.min(Math.max(parseInt(limit) || 20, 1), 100);
  const where = cursor ? "WHERE (created_at, id) < ($1, $2)" : "";
  const params = cursor ? [decodeCursor(cursor).created_at, decodeCursor(cursor).id] : [];
  const rows = await db.query(
    `SELECT * FROM users ${where} ORDER BY created_at DESC, id DESC LIMIT $${params.length + 1}`,
    [...params, limit + 1]
  );
  const hasMore = rows.length > limit;
  const page = hasMore ? rows.slice(0, limit) : rows;
  return { data: page, next_cursor: hasMore ? encodeCursor(page[page.length - 1]) : null };
}
```

## Worked example — a `POST /orders` endpoint end to end

- Client sends `POST /api/v1/orders` with `Idempotency-Key: 550e8400-...`, `Authorization: Bearer <token>`, body `{ "items": [{ "product_id": "p_123", "qty": 2 }], "currency": "INR" }`.
- Server validates the body, meaning `qty` is an integer 1–99, `product_id` exists, and the price is looked up from the database, never taken from the client.
- Server checks the idempotency key, meaning a repeat of the same key returns the stored 201 response instead of creating a second order.
- Server creates the order in one transaction, returns 201 with the order object, and fires a `order.created` webhook signed with HMAC-SHA256.
- Client reads `X-RateLimit-Remaining: 97` on the response, and on a 429 it waits the `Retry-After: 60` seconds before retrying.
- Six months later a new field `gift_message` is added to the response, the old fields stay untouched, and no client breaks, because adding is compatible and removing is not.

## Pass/fail checklist

- [ ] Every endpoint has a method, path, auth rule, request schema and response schema in OpenAPI.
- [ ] Every list endpoint uses cursor pagination with limit default 20 and max 100.
- [ ] Every error uses the shared `Error` schema with a stable code and a request id.
- [ ] Every mutating endpoint accepts `Idempotency-Key` and returns the stored response on replay.
- [ ] Every webhook is HMAC-signed, timestamp-checked within 5 minutes, and retried at most 6 times over ~24 h.
- [ ] No endpoint returns 200 for an error, no stack trace or SQL leaks in production errors.
- [ ] OpenAPI spec lints clean in CI and matches the live API.
- [ ] Every outbound call has a timeout (2 s reads, 5 s writes, 10 s max third-party), the server answers 504 past its own deadline, and retries happen only on idempotent requests.
- [ ] Numeric fields validate range as well as type, request bodies bind to a field allowlist with unknown fields rejected, and auth-adjacent errors do not enumerate accounts.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
