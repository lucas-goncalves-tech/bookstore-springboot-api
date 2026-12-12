# 01 — Base project, dev compose, CI

## Goal

A Spring Boot application that boots, answers a health check, talks to PostgreSQL, and is verified by CI on every push. Everything later builds on this base, so it comes first, including the test infrastructure.

## Prerequisites

None. This is the first issue.

## Scope

- Java 21, Spring Boot 3.x, Maven. Starters: Web, Data JPA, Security, Validation, Actuator. PostgreSQL driver and Flyway on the classpath from the start, even before the first real table.
- Package by feature from day one: `auth`, `users`, `categories`, `books`, `orders`, `payments`, `reviews`, `storage`, `shared`. Empty feature packages are fine; do not invent domain code yet.
- A dev Docker Compose with two services:
  - PostgreSQL with a named volume and credentials from environment variables.
  - fakecloud, the free local AWS emulator, reachable at `http://localhost:4566`. It is only used for S3 later (issue 05), but it belongs in the dev environment from the beginning so nobody reaches for a real AWS account. Check the fakecloud docs for the install/run step: https://fakecloud.dev/docs/
- Configuration by environment variable with sensible local defaults documented in the README. No secret values committed.
- Actuator health endpoint exposed; other actuator endpoints not publicly exposed.
- One smoke integration test using Testcontainers with a real PostgreSQL container, proving the app context loads against a real database. Tests must not require the dev compose to be running.
- GitHub Actions CI workflow: on push and pull request, set up Java 21, run the Maven test phase, and upload the JaCoCo report as an artifact. No coverage gate yet (issue 12), no Docker image build yet (issue 14).

## Constraints

- No domain endpoints in this issue. A health check is enough.
- No real AWS, no AWS account, no paid service. fakecloud only, port 4566.
- Spring Security is on the classpath, so decide explicitly what is public (health) instead of leaving the default generated-password behavior in place.
- Hibernate must not auto-create the production schema (`ddl-auto` validate or none). Flyway owns the schema from the first migration, even if that migration is nearly empty.

## Acceptance checks

- [ ] Dev compose starts PostgreSQL and fakecloud; fakecloud answers on port 4566.
- [ ] Application boots against the compose database and the health endpoint reports UP, including the database indicator.
- [ ] `mvn test` passes locally with only Docker available (Testcontainers), without the dev compose running.
- [ ] CI is green on GitHub and the JaCoCo report artifact exists.
- [ ] No committed file contains a real secret; configuration is environment-driven.
## OWASP additions (A02, A03)

- Commit the Maven wrapper (`mvnw`, `mvnw.cmd`, `.mvn/wrapper/`) and a `.gitignore` covering `target/`, `.env`, and IDE files in this issue, even though later issues are where they pay off.
- Pin dependency versions, GitHub Actions to full commit SHAs, and compose image tags. No floating `latest` anywhere.
- CI runs with least-privilege permissions (`contents: read` until issue 14 needs more) and includes a secret scan that fails the build on committed secrets.
- Additional acceptance: committing a fake secret in a scratch branch fails CI; remove the branch after proving it.
## Exact security defaults

- Secret scanner: **gitleaks** in CI, pinned action SHA, default ruleset, fail on any finding.
- Dependency scanner: **OWASP Dependency-Check** Maven plugin, gated in issue 12, fail on CVSS 7.0 or higher. Suppressions live in one reviewed file, each with a reason and an expiry date at most 90 days out; expired suppressions fail the build.
