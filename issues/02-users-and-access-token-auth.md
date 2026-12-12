# 02 — Users and access-token auth

## Goal

Users can register and log in, passwords are stored safely, and protected endpoints require a short-lived access JWT with a role claim. This ports the original `users` and `auth` modules, minus refresh tokens, which get their own issue next.

## Prerequisites

- Issue 01 (base project, Flyway, Testcontainers, CI).

## Scope

- Flyway migration for `users`: UUID primary key, unique email, name, password hash, role (`USER`/`ADMIN`), created timestamp, plus the ban fields from the original (`ban_reason`, `banned_at`) so the model does not need a disruptive change later.
- `POST /api/v1/auth/register` — validates name/email/password, rejects duplicate email with 409, stores a BCrypt hash, returns the created user without the hash.
- `POST /api/v1/auth/login` — verifies credentials, returns a signed access JWT (short expiry, minutes not days) containing subject = user id and the role. Signing secret from environment.
- `GET /api/v1/users/me` — returns the authenticated user; 401 without a valid token.
- Stateless Spring Security filter chain: register/login/health public, everything else authenticated by default. Role checks prepared for admin endpoints in later issues.
- Banned users cannot log in. There is no ban endpoint yet; the check exists so the field is not dead weight.
- An admin account can be seeded from environment variables on first boot, only when no admin exists. No hardcoded admin password anywhere.

## Constraints

- Never log or return the password hash. Error responses for login must not reveal whether the email exists.
- Access token expiry is short on purpose; issue 03 adds refresh so users are not logged out every few minutes.
- Email uniqueness is enforced by the database constraint, not only by a service-level check, so two simultaneous registrations cannot both succeed.

## Acceptance checks

- [ ] Register then login returns a JWT; `GET /api/v1/users/me` with it returns the same user.
- [ ] Wrong password and unknown email both return the same generic 401.
- [ ] Duplicate email registration returns 409, including under two simultaneous requests.
- [ ] A token with a tampered signature or expired expiry is rejected with 401.
- [ ] A banned user with correct credentials cannot log in.
- [ ] Integration tests cover the above against Testcontainers PostgreSQL and CI stays green.
## OWASP additions (A04, A07)

- Password policy: 12 to 128 characters, rejected if equal to the email or on a small embedded common-password denylist. No composition rules that push users toward predictable patterns.
- JWT: fixed algorithm allowlist (no `alg` negotiation from the token), issuer and audience claims validated, issued-at/expiry with small clock skew, signing key at least 32 bytes from the environment, and a `kid`-based rotation path accepting the previous key during a documented window.
- Login failures are generic and timing-similar for unknown email versus wrong password. Credential-stuffing rate limits land in issue 12; account lockout is deliberately not used, because it lets an attacker lock out victims.
- The seeded admin exists only when its environment variables are set, has no default password, and seeding is disabled in the production profile unless explicitly enabled for first boot.
- Additional acceptance: weak password rejected; token with wrong issuer, audience, or algorithm rejected; login error bodies identical for unknown email and wrong password.
## Exact security defaults

- Common-password denylist: an embedded resource with at least the 1,000 most common passwords, checked case-insensitively at registration. No external breach-lookup service in this project.
- JWT: HS256 only, `iss` = `bookstore-api`, `aud` = `bookstore-clients`, access token lifetime 15 minutes, clock skew allowance 60 seconds, `kid` header required, previous signing key accepted only via `JWT_SECRET_PREVIOUS` during a rotation window of at most 24 hours.
- Admin seeding runs only under an explicit `seed-admin` profile with `ADMIN_EMAIL` and a policy-compliant `ADMIN_PASSWORD` set; it never runs in the plain production profile.
