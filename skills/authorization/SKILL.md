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
- Set the role on the server at signup, always to the default user role, and ignore or reject any role, admin or verified field in the signup body, because "signup pe admin" is one extra JSON field when the handler binds the whole body to the user record.
- Bind request bodies to an allowlist of fields the caller may set, never to the whole record, because mass assignment is how a profile update changes a role, balance or owner id that the form never showed.
- Check function-level authorization on every endpoint, not only object ownership, meaning a normal user calling an admin-only action directly, such as deleting users or approving payouts, gets a 403 even when the UI never shows the button, because hiding the button is not a check.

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

## JWT claims structure

- Keep the access token short-lived, meaning 15 minutes, because a stolen token is only useful for 15 minutes, and the refresh token is the thing that lasts.
- Sign with EdDSA (Ed25519), never RSA, because Ed25519 keys are 32 bytes, signatures are 64 bytes, and verification is faster than RSA at the same security level.
- Put only what the server needs to authorize in the token, meaning user id, roles and permissions, because a fat token is sent on every request and a token with personal data leaks it to every log.
- Never put secrets, passwords or full profile data in a JWT, because the payload is base64, not encrypted, and anyone holding the token can read it.
- Validate `iss`, `aud` and `exp` on every request, because a token issued for another service or an expired token must be rejected, not trusted.

```json
{
  "header": { "alg": "EdDSA", "typ": "JWT", "kid": "key-2026-12-01" },
  "payload": {
    "sub": "550e8400-e29b-41d4-a716-446655440000",
    "iss": "https://api.example.com",
    "aud": "https://app.example.com",
    "exp": 1765324800,
    "iat": 1765323900,
    "roles": ["moderator"],
    "permissions": ["posts:read", "posts:write", "comments:moderate"],
    "session_id": "sess_01J9K2M3N4P5Q6R7S8T9"
  }
}
```

- `sub` is the user id, a UUID, because the user id is the only identity the token needs.
- `roles` is the coarse role list, meaning `["user"]`, `["moderator"]` or `["admin"]`, because the role decides the broad access.
- `permissions` is the fine-grained list, meaning `posts:write`, because a permission check is cheaper than a database lookup on every request.
- `exp` is 15 minutes after `iat`, because 15 minutes is short enough to limit theft and long enough that normal use does not refresh constantly.
- `session_id` ties the token to a server-side session, because revoking the session revokes the token even before its 15 minutes are up.
- Rotate the signing key every 90 days and keep the old key for 24 hours after rotation, because tokens issued in the last 15 minutes still need the old key to verify.
- Reject a token whose `kid` is unknown, because an unknown key id means the token was not signed by this service.

## Refresh token rotation

- Issue a refresh token that lives 7 days and is stored server-side hashed with SHA-256, because a stolen refresh token database must not hand out usable tokens.
- Rotate on every use, meaning each refresh returns a new access token and a new refresh token, and the old refresh token is invalidated, because a token that never changes is a token that can be stolen once and used forever.
- Detect reuse, meaning a refresh token presented twice is proof of theft, because a legitimate client never uses the same refresh token twice.
- On reuse detection, revoke the whole token family, meaning every refresh token descended from the original, and force the user to log in again, because the thief may hold more than one token from the family.
- Store the token family as a chain, meaning each refresh token records its parent id, because revoking the family means walking the chain from the reused token back to the root.
- Send a security email on reuse detection, meaning "a sign-in from a new device was detected, log in again", because the real user must know their session was attacked.
- Set the refresh token cookie `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/auth/refresh`, because a cookie the JavaScript cannot read cannot be stolen by XSS, and a narrow path keeps it off every other request.

```js
// Refresh rotation with reuse detection (pseudocode)
async function refresh(oldToken) {
  const hash = sha256(oldToken);
  const record = await db.refreshTokens.findByHash(hash);
  if (!record) return error(401, "INVALID_REFRESH_TOKEN");
  if (record.used) {
    // reuse: the token was already rotated once, so this is theft
    await db.refreshTokens.revokeFamily(record.family_id);
    await sendSecurityEmail(record.user_id, "refresh token reuse detected");
    return error(401, "TOKEN_REUSE_DETECTED");
  }
  await db.refreshTokens.markUsed(record.id);
  const family = record.family_id;
  const newAccess = signAccessToken(record.user_id, { expMinutes: 15 });
  const newRefresh = randomToken(32);
  await db.refreshTokens.insert({ hash: sha256(newRefresh), family_id: family, parent_id: record.id, expires_at: now() + 7 * 86400 });
  return { access_token: newAccess, refresh_token: newRefresh };
}
```

- Never return a new refresh token without invalidating the old one, because two live refresh tokens from one login doubles the attack surface.
- Cap concurrent sessions at 5 per user, and revoke the oldest when the 6th is created, because a user with 50 live sessions has 50 stolen-token opportunities.

## Permission matrix example

- Write the matrix down before writing the code, because a matrix the team can read is a matrix the team can audit.
- Check the matrix on the server for every action, because the matrix is the policy and the code is the enforcement.
- Default every cell to deny, and add allows explicitly, because a missing cell must never allow access.

| Role | posts:read | posts:write | posts:delete | comments:moderate | users:manage | billing:view |
| --- | --- | --- | --- | --- | --- | --- |
| user | own + public | own | own | no | no | own |
| moderator | all | own | own | yes | no | no |
| admin | all | all | all | yes | yes | all |

- `own` means the resource belongs to the caller, checked by ownership, because a user can edit their own post and nobody else's.
- `all` means any resource, because an admin is trusted with every row.
- A moderator can moderate any comment but cannot manage users, because moderation and user management are different trust levels.
- Enforce the matrix with a helper, meaning `can(user, "posts:delete", post)`, because a one-line call at the top of every handler is the check that never gets forgotten.
- Test the matrix by listing every role against every action, because a table with an untested cell is a guess.

```js
// Permission check helper
const MATRIX = {
  user:      { "posts:read": "own", "posts:write": "own", "posts:delete": "own", "billing:view": "own" },
  moderator: { "posts:read": "all", "posts:write": "own", "posts:delete": "own", "comments:moderate": "all" },
  admin:     { "posts:read": "all", "posts:write": "all", "posts:delete": "all", "comments:moderate": "all", "users:manage": "all", "billing:view": "all" },
};
function can(user, action, resource) {
  for (const role of user.roles) {
    const scope = MATRIX[role]?.[action];
    if (scope === "all") return true;
    if (scope === "own" && resource?.owner_id === user.id) return true;
  }
  return false;
}
```

## IDOR test cases

- Run every test with two users, meaning user A owns the resource and user B tries to access it, because a test with one user cannot catch IDOR.
- Test the read, the update and the delete separately, because an endpoint can check ownership on read and forget it on delete.
- Test with a UUID that does not exist, because a 404 and a 403 must not leak whether the resource exists, so both return the same generic response.
- Test with the id in the body as well as the URL, because a handler that checks the URL id and trusts the body id is still vulnerable.

| # | Test | As user | Expected |
| --- | --- | --- | --- |
| 1 | GET /orders/{A's order} | B | 403, no order data |
| 2 | GET /orders/{A's order} | A | 200, order returned |
| 3 | PATCH /orders/{A's order} body {status: cancelled} | B | 403, order unchanged |
| 4 | DELETE /orders/{A's order} | B | 403, order still exists |
| 5 | GET /users/{A's id}/billing | B | 403, no billing data |
| 6 | POST /posts body {author_id: A's id} | B | 403 or author forced to B, never A's id |
| 7 | GET /orders/{random UUID, does not exist} | B | 404, same shape as a forbidden id |
| 8 | GET /orders/123 (sequential id guess) | B | 403, and ids are UUIDs, not sequential |

- Automate these tests in CI, meaning a test user A and a test user B created per run, because a manual IDOR test is a test that stops being run.
- Log every 403 with the user, the resource and the action, because a user probing other people's resources is a signal worth seeing.

## Worked example — a moderator deleting someone else's comment end to end

- Moderator calls `DELETE /api/v1/comments/c_789` with an access token that has 15 minutes left and `permissions: ["comments:moderate"]`.
- Server validates the token, meaning signature with Ed25519, `exp` not passed, `iss` and `aud` match, and the session is not revoked.
- Server loads the comment, checks `can(user, "comments:moderate", comment)`, the matrix says moderator has `all` for that action, so the check passes.
- The same call from a plain user fails the matrix check and returns 403, because the user role has no `comments:moderate` cell.
- Server deletes the comment, logs `moderator <id> deleted comment c_789 at <time>`, and returns 204.
- A week later the moderator's refresh token is presented twice: reuse is detected, the whole token family is revoked, the moderator is logged out everywhere, and a security email is sent.

## Pass/fail checklist

- [ ] Every endpoint checks authorization on the server before touching data.
- [ ] Access tokens expire in 15 minutes, are signed with EdDSA (Ed25519), never RSA.
- [ ] Refresh tokens rotate on every use, are stored hashed, and reuse revokes the whole family.
- [ ] A permission matrix exists and every role x resource x action cell is tested.
- [ ] All 8 IDOR test cases pass in CI with two test users.
- [ ] Admin actions are logged with who, what and when.
- [ ] No role or user id is trusted from the client; both come from the session or database.
- [ ] Signup and profile update bind only allowlisted fields, so a role or admin field in the body changes nothing, tested with a real request.
- [ ] Admin-only actions return 403 for a normal user's token when called directly, not only when reached through the UI.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
