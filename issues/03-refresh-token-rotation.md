# 03 — Refresh-token rotation

## Goal

Sessions that survive access-token expiry without weakening security: rotating refresh tokens, stored hashed, revocable, with reuse detection. This is the token lifecycle the original implemented with a `sessions` table, rebuilt deliberately in Spring Security terms.

## Prerequisites

- Issue 02 (users, login, access JWT).

## Scope

- Flyway migration for `sessions`: UUID id, user foreign key with cascade delete, unique refresh-token hash, created/expires/revoked timestamps, indexes on hash and user.
- Login additionally creates a session and returns an opaque refresh token (long, random, not a JWT). Only its hash is stored; the raw token exists only in the response.
- `POST /api/v1/auth/refresh` — accepts the refresh token, looks it up by hash, and if valid: revokes the presented session, creates a new session, returns a fresh access token plus a new refresh token (rotation on every use).
- Reuse detection: presenting an already-revoked refresh token is treated as theft. Revoke all sessions for that user and return 401.
- `POST /api/v1/auth/logout` — revokes the presented session. Logout is idempotent.
- Expired sessions are rejected. A cleanup of long-expired rows may be a scheduled job or left to a later issue; rejection correctness is what matters here.
- Token transport is decided: refresh token in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie scoped to path `/api/v1/auth`, with an Origin check on refresh and logout as the CSRF defense. The access token is returned in the response body and kept in client memory only, never in local storage.

## Constraints

- The database must never contain a usable refresh token; a database leak must not hand out sessions.
- Rotation must be atomic: two simultaneous refreshes with the same token must not both succeed. Use a conditional update or locking so exactly one wins, and the loser follows the reuse path only if that is the intended semantics — decide, document, and test it.
- Access-token validation stays stateless; do not query the database on every request to validate the access JWT.

## Acceptance checks

- [ ] Login → refresh returns a new access token and a different refresh token; the old refresh token no longer works.
- [ ] Reusing a rotated-out token revokes all of the user's sessions; even the newest refresh token then fails.
- [ ] Logout makes the presented refresh token unusable; logging out twice does not error.
- [ ] An expired refresh token is rejected.
- [ ] Two parallel refreshes with the same token produce exactly one success.
- [ ] Tests assert the stored value is a hash, not the raw token.
## OWASP additions (A01, A07, A09)

- If refresh tokens travel in cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`, scoped path, and CSRF protection on refresh/logout. If they travel in the response body, document the client storage risk explicitly. Pick one; do not support both.
- Reuse detection and session revocation write audit log events with user id and correlation id, never the token itself.
- Additional acceptance: refresh and logout reject cross-site requests when cookie transport is chosen; audit events exist for reuse detection.
