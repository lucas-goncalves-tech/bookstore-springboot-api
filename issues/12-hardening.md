# 12 — Hardening

## Goal

Make the API behave like a product instead of a demo: consistent errors, documented endpoints, abuse resistance, and a coverage gate in CI. No new domain features in this issue.

## Prerequisites

- Issues 02–11 (the surface being hardened exists).

## Scope

- Consistent error model across all endpoints, RFC 7807 problem details: type/title/status/detail plus field-level validation errors. Every error path from earlier issues (400 validation, 401, 403, 404, 409 conflicts, 422 idempotency mismatch) speaks the same format. Internal errors return a generic problem without stack traces or SQL details.
- OpenAPI documentation with springdoc: endpoints grouped by feature, security scheme declared, error responses documented. Swagger UI available in dev; decide and document its production exposure (disabled or admin-only) in issue 13's configuration.
- Rate limiting on sensitive endpoints (login, register, refresh, checkout, payment-session creation). A single-instance in-memory limiter is acceptable at this scale; document that limit explicitly instead of pretending it is distributed. Return 429 with a retry hint.
- Security headers and CORS: explicit allowed origins from configuration, no wildcard-with-credentials. Request size limits so oversized bodies are rejected early.
- Logging: structured, with a correlation id per request, and a hard rule that passwords, tokens, Stripe secrets, and full webhook payloads are never logged.
- JaCoCo coverage gate in CI: the build fails below the agreed threshold (start at 70% line coverage on the whole project). Exclusions, if any, are listed explicitly with reasons; the concurrency and webhook tests from earlier issues count toward it.
- Dependency and secret hygiene: CI fails if a committed file matches obvious secret patterns, and dependencies are checked for known vulnerabilities with a documented tool choice.

## Constraints

- Hardening must not change endpoint contracts from earlier issues; if a status code or body shape changes, update the earlier issue's acceptance checks and the tests together.
- Rate limiting must not break the concurrency tests; test configuration accounts for it deliberately rather than disabling security wholesale in tests.

## Acceptance checks

- [ ] Sample errors from each category return the same problem-details shape in tests.
- [ ] OpenAPI document renders all endpoints with the JWT security scheme; a reader can call the API from the docs alone.
- [ ] Hammering login beyond the limit returns 429; normal use is unaffected.
- [ ] Logs from a full checkout flow contain a correlation id and no secrets or tokens.
- [ ] CI fails when coverage drops below the gate (verify by temporarily excluding a tested class or lowering a test, then revert).
- [ ] CORS rejects a disallowed origin in a test.
