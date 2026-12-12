# 12 — OWASP hardening + verification

## Goal

Verify the API category by category against the OWASP Top 10:2025 and close the cross-cutting gaps before the production deploy in issue 13. No new domain features.

## Prerequisites

- Issues 02–11 (the surface being hardened exists, including auth, uploads, checkout, webhook, and reads).

## Scope, by category

- **A01 Broken Access Control:** an access-matrix test suite covering every endpoint against no token, USER token, ADMIN token, expired token, and another user's resource ids. Deny by default is proven, not assumed. Actuator beyond health is unreachable; OpenAPI is dev-only and disabled in production (enforced in 13). No code path fetches client-supplied URLs; SSRF non-applicability is stated in the README matrix.
- **A02 Security Misconfiguration:** security headers on API responses, CORS explicit allowlist with no wildcard-with-credentials, error bodies free of stack traces and SQL, production profile fails fast on missing/weak/default secrets.
- **A03 Software Supply Chain Failures:** dependency vulnerability scan as a CI gate with a documented severity threshold and suppression process; secret scan from issue 01 verified; actions, base images, and dependencies pinned. A deliberately vulnerable dependency in a scratch branch must fail CI.
- **A04 Cryptographic Failures:** JWT algorithm/issuer/audience/key-rotation tests from 02, refresh-token hashing and reuse tests from 03, Stripe signature and timestamp-tolerance tests from 09, TLS enforced in 13.
- **A05 Injection:** parameterized queries only, verified by review checklist; validation bounds on every input; pagination and sort allowlists; upload magic-byte and SVG rejection from 05; log-injection sanitization for user-controlled values written to logs.
- **A06 Insecure Design:** abuse cases as tests: credential stuffing burst, duplicate checkout flood, reservation hoarding, review spam, presigned-URL misuse. Rate limiting below is part of this.
- **A07 Authentication Failures:** rate limiting on login, register, refresh, checkout, and payment-session creation, with stricter limits on failures. A single-instance in-memory limiter is acceptable at this scale; document that limit and what changes behind multiple instances. Return 429 with a retry hint. Password policy and generic login errors from 02 are re-verified here.
- **A08 Software/Data Integrity Failures:** webhook signature, timestamp tolerance, event deduplication, and amount cross-check from 09; Flyway checksum validation on startup; immutable image tags from 14.
- **A09 Security Logging & Alerting Failures:** structured audit logs with correlation ids for auth failures, refresh reuse, admin actions, webhook rejections, and payment anomalies. Passwords, tokens, Stripe secrets, and full webhook payloads are never logged, proven by a log-capture test over a full checkout flow.
- **A10 Mishandling of Exceptional Conditions:** RFC 7807 problem details for every error category, request body size caps, pagination bounds, generic internal errors, constraint races returning documented statuses instead of 500s.
- **Coverage gate:** JaCoCo check bound to the build at 70% overall, executed in CI, with exclusions explicit and justified. Prove the gate by temporarily raising the minimum above current coverage and watching the build fail, then restoring it.

## Constraints

- Hardening must not change endpoint contracts from earlier issues; if a status code or body shape changes, update the owning issue's tests with it.
- Rate limiting must not break the concurrency tests from issues 06 and 07; test configuration accounts for it deliberately rather than disabling security wholesale in tests.

## Acceptance checks

- [ ] The access-matrix suite passes for every endpoint and credential combination.
- [ ] Hammering login beyond the limit returns 429; normal use is unaffected.
- [ ] CI fails on a deliberately vulnerable dependency and on a committed secret; both proofs documented.
- [ ] Production profile with a weak or default secret refuses to start.
- [ ] Logs from a full checkout flow contain correlation ids and audit events, and no secrets or tokens.
- [ ] CORS rejects a disallowed origin; oversized bodies are rejected early.
- [ ] Coverage gate proof performed; CI shows the JaCoCo check executing and passing.
- [ ] README OWASP matrix matches what the tests actually prove.
## Exact security defaults

- Rate limits (per source IP unless stated): login 5/minute per IP and per normalized email, register 5/hour per IP, refresh 30/minute per IP, checkout 20/minute per user, payment-session creation 10/minute per user, public catalog 300/minute per IP, Stripe webhook 300/minute per IP with signature failures capped at 20/minute. 429 responses carry `Retry-After`.
- Security headers on every API response: `Strict-Transport-Security: max-age=31536000; includeSubDomains` (HTTPS only), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` (dev Swagger UI is the documented exception), `Referrer-Policy: no-referrer`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, `Cache-Control: no-store` on authenticated and payment responses.
- CORS is disabled entirely: this API has no browser frontend in scope. Adding one later means an explicit single-origin allowlist from configuration, never a wildcard.
- Request body cap: 256 KB for JSON endpoints.
- Dependency gate: OWASP Dependency-Check, fail CVSS 7.0+, suppressions expire within 90 days. Secret gate: gitleaks, any finding fails.
- Audit metrics: Micrometer counters `security.auth.failures`, `security.refresh.reuse`, `payments.webhook.rejections`, `payments.anomalies`, admin-authenticated metrics endpoint only. Alert thresholds for issue 13: more than 20 auth failures in 5 minutes, any refresh-token reuse, any payment amount anomaly, health check failure.
