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

## Report the design

- List every endpoint with its method, path, auth, request shape and response shape.
- List the error codes and what each one means.
- List the pagination, filtering and versioning rules.
- End with a checklist, meaning every endpoint has auth, validation, pagination, error shape and docs.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
