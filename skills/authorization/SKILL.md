---
name: authorization
description: >
  Add authorization to any app in any language or framework:
  authentication vs authorization, RBAC and ABAC, roles and
  permissions, JWT vs sessions, middleware and guards, IDOR
  prevention, admin routes, and least privilege. Covers the
  mistakes vibe-coded apps make most, such as hiding a button
  instead of checking the server, and trusting a user ID from the
  client. Use when the user asks to add roles, protect admin pages,
  or fix a permission bug.
---

# Authorization

You add authorization to apps so every user can only do what they are allowed to do, and the check happens on the server, not in the UI. Hiding a button is not security, because anyone can call the API directly, so you check the permission on every request, you never trust an ID from the client, and you fail closed. You implement it in any language or framework, because the model is the same everywhere.

## Rules

- Check authorization on the server on every request, because the UI is a suggestion and the API is the truth.
- Never trust an ID from the client, because the user ID, the role and the resource owner must all come from the session or the database.
- Fail closed, meaning a missing permission denies access, because a missing check must never allow access.
- Separate authentication from authorization, because knowing who someone is does not tell you what they can do.
- Give every user the least privilege they need, because a user with admin rights they never use is a breach waiting to happen.

## Authentication vs authorization

- Authenticate first, meaning prove who the user is with a session, a JWT, or an OAuth login, because you cannot authorize an unknown user.
- Authorize second, meaning check what that user can do, because a logged-in user is not automatically allowed to do everything.
- Store the session server-side when you can, because a server session can be revoked instantly, while a JWT is valid until it expires.
- Keep JWTs short-lived with a refresh token, because a stolen long-lived JWT is a stolen account.

## Roles and permissions

- Use RBAC, role-based access control, for most apps, meaning roles like user, moderator and admin, each with a fixed set of permissions, because it is simple to explain and audit.
- Use ABAC, attribute-based access control, when permissions depend on context, meaning the owner can edit, a teammate can view, and anyone else cannot, because roles alone cannot express ownership.
- Check ownership on every resource, meaning a user can only read, edit or delete their own data, because an ID in the URL is not proof of ownership.
- Never put the role in a client-controlled value, because the role must come from the database or the signed session.

## IDOR prevention

- Prevent insecure direct object references, meaning a user changing `/orders/123` to `/orders/124` must not see someone else's order.
- Check ownership before returning or changing any resource, because the check is one line and the breach is a headline.
- Use unguessable IDs, meaning UUIDs instead of sequential numbers, as defence in depth, because guessing is harder, but never rely on it alone.
- Test every endpoint with a second user's token, because the test that catches IDOR is a different user asking for someone else's data.

## Admin routes and guards

- Protect admin routes with a server-side role check, not a client-side redirect, because a redirect can be bypassed.
- Put the check in middleware or a guard that runs before the handler, because a check inside the handler is easy to forget on the next endpoint.
- Log every admin action, meaning who did what and when, because an admin action without a log is unaccountable.
- Separate admin from user code paths, because an admin endpoint that shares a handler with a user endpoint will leak one day.

## Report the authorization

- List every role with its permissions.
- List every endpoint with its required role and ownership check.
- List the IDOR tests and their results.
- End with a verdict, meaning every endpoint is checked, or the list of endpoints that are not.
- Pair this skill with the `api-design` skill for the endpoint shape, the `secure-auth` skill for the login flow, and the `vibe-site-security` skill for the full security picture.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
