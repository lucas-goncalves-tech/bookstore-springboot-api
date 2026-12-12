# Bookstore Spring Boot API

A bookstore e-commerce API built with Java and Spring Boot, focused on the parts of e-commerce that are easy to get wrong: concurrent stock, payment confirmation, idempotent checkout, object storage, and deploying to a VPS.

This is a rebuild of the backend of [bookstore-fullstack-expressjs](https://github.com/lucas-goncalves-tech/bookstore-fullstack-expressjs) (Express + Prisma). The original already handled the stock race condition with an atomic conditional decrement inside a transaction. This version keeps that idea, moves it to Spring/JPA, and extends it to the full purchase lifecycle: reserve stock, take payment through a gateway in test mode, confirm or release stock from a webhook, and expire abandoned reservations without ever selling the same copy twice.

> Status: planned. This repository currently contains the project plan as sequential issues. Implementation follows the issues in order.

## Differentials

- **Concurrency at the database level.** Checkout decrements stock with one atomic conditional update (`stock >= quantity`) inside a transaction, merges duplicate items, processes items in a deterministic order to avoid deadlocks, and is proven by a concurrency test where many simultaneous buyers compete for the last copy and exactly one succeeds.
- **Payment correctness.** Orders start as `PENDING_PAYMENT` with stock reserved. Stripe runs in test mode only. The webhook, not the browser redirect, is the source of truth: signatures are verified, events are deduplicated, and stock is released exactly once on failure or expiry.
- **Idempotent checkout.** An `Idempotency-Key` header makes retries and double submits return the original order instead of creating a second one.
- **S3-compatible cover storage.** Book covers use the AWS SDK for Java against fakecloud locally (free, offline, no AWS account) and MinIO in the production compose. Same code, different endpoint by environment.
- **VPS-ready delivery.** CI from the first issue, a production Docker Compose with nginx as the only public entry point, TLS, healthchecks, backups, and CD that deploys a published image with a documented rollback.

## Stack

| Area | Choice |
|---|---|
| Language / runtime | Java 21 |
| Framework | Spring Boot 3.x (Web, Data JPA, Security, Validation, Actuator) |
| Build | Maven |
| Database | PostgreSQL, schema managed by Flyway |
| Auth | Short-lived access JWT + rotating refresh tokens stored hashed, with reuse detection |
| Payments | Stripe, test mode only |
| Object storage | AWS SDK for Java v2 (S3 client + presigner); fakecloud in dev, MinIO in production |
| Tests | JUnit 5, Mockito, Testcontainers (real PostgreSQL), JaCoCo coverage gate |
| Docs | springdoc-openapi |
| Delivery | Docker, Docker Compose, nginx, GitHub Actions, GHCR |

## Architecture

```text
                         ┌──────────────────────────────┐
   client ── HTTPS ────► │ nginx (only public port)     │
                         └──────────────┬───────────────┘
                                        │ reverse proxy
                         ┌──────────────▼───────────────┐
                         │ Spring Boot API              │
                         │ auth · catalog · orders      │
                         │ payments · reviews · storage │
                         └──┬────────────┬───────────┬──┘
                            │            │           │
                     ┌──────▼───┐  ┌─────▼─────┐  ┌──▼──────────────┐
                     │ Postgres │  │ S3 storage│  │ Stripe (test)   │
                     │ stock,   │  │ covers    │  │ checkout session│
                     │ orders,  │  │ fakecloud │  │ + webhook       │
                     │ sessions │  │ dev /     │  └─────────────────┘
                     └──────────┘  │ MinIO prod│
                                   └───────────┘
```

Package by feature: `auth`, `users`, `categories`, `books`, `orders`, `payments`, `reviews`, `storage`, and a small `shared` package for cross-cutting concerns. Money is `BigDecimal` in the domain and integer cents at the payment boundary, never floating point.

## Order lifecycle

```text
checkout ─► PENDING_PAYMENT ── webhook: paid ──────► CONFIRMED
                  │
                  ├── webhook: failed ─────────────► PAYMENT_FAILED (stock released)
                  └── reservation expires ─────────► EXPIRED        (stock released)
```

Stock is decremented when the reservation is created and returned only by the single state transition that moves the order out of `PENDING_PAYMENT` without payment. That transition is conditional, so a late webhook racing the expiry job cannot release the same stock twice or confirm an expired order.

## Roadmap

Work the issues in order. Each issue states its prerequisites, constraints, and acceptance checks, and only depends on earlier issues. The same plan is mirrored as GitHub issues #1–#14, with numbers matching the table below: https://github.com/lucas-goncalves-tech/bookstore-springboot-api/issues

| # | Issue | Outcome |
|---|---|---|
| 01 | [Base project, dev compose, CI](issues/01-base-project-dev-compose-ci.md) | App boots, health endpoint, PostgreSQL + fakecloud locally, CI runs tests |
| 02 | [Users and access-token auth](issues/02-users-and-access-token-auth.md) | Register/login, BCrypt, JWT, USER/ADMIN roles |
| 03 | [Refresh-token rotation](issues/03-refresh-token-rotation.md) | Rotating hashed refresh tokens, revocation, reuse detection |
| 04 | [Catalog: categories and books](issues/04-catalog-categories-and-books.md) | Public search/filter/pagination, admin CRUD, optimistic locking |
| 05 | [Book covers on S3 via fakecloud](issues/05-book-covers-s3-fakecloud.md) | Presigned upload/download, validation, cover replacement |
| 06 | [Checkout core: atomic stock reservation](issues/06-checkout-atomic-stock-reservation.md) | Race-safe reservation proven under concurrency |
| 07 | [Idempotent checkout](issues/07-idempotent-checkout.md) | Safe retries with `Idempotency-Key` |
| 08 | [Stripe test-mode checkout session](issues/08-stripe-test-checkout-session.md) | Hosted payment page for a pending order |
| 09 | [Payment webhook](issues/09-payment-webhook.md) | Signature verification, event dedupe, confirm/release stock |
| 10 | [Reservation expiry](issues/10-reservation-expiry.md) | Abandoned reservations release stock exactly once |
| 11 | [Order history and reviews](issues/11-order-history-and-reviews.md) | Customer order views, one review per user/book, admin orders |
| 12 | [Hardening](issues/12-hardening.md) | Error model, OpenAPI, rate limiting, coverage gate |
| 13 | [Production compose for a VPS](issues/13-production-compose-vps.md) | nginx + TLS, MinIO, backups, secrets by environment |
| 14 | [CD and portfolio polish](issues/14-cd-and-portfolio-polish.md) | GHCR image, SSH deploy, smoke test, rollback, final README |

## Configuration

All configuration comes from environment variables. Secrets are never committed; only placeholder names are documented. The full list grows issue by issue and includes database credentials, JWT signing secret, storage endpoint/bucket/keys, Stripe test keys and webhook secret, and public base URLs for payment redirects.

## Out of scope

- Frontend. This is an API; the original Next.js frontend is not ported.
- Admin dashboard and admin user management from the original. Catalog and order administration stay; reporting does not.
- Real money and real AWS. Payments are Stripe test mode, storage is fakecloud locally and MinIO on the VPS. Pointing the same S3 code at real AWS later is a configuration change, not a rewrite.
- Any cache or queue layer. PostgreSQL is the single source of truth for stock, orders, and sessions at this scale.

## Security notes

- Passwords hashed with BCrypt; refresh tokens stored only as hashes.
- Payment amounts are always computed server-side from database prices, never accepted from the client.
- Webhook payloads are trusted only after signature verification, and each event is processed at most once.
- In production only nginx publishes ports. The app, database, and object storage stay on the internal compose network.
