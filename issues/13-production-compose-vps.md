# 13 — Production compose for a VPS

## Goal

The whole system runs on one VPS with Docker Compose: nginx as the only public door, TLS, the app, PostgreSQL, and MinIO for cover storage. Ready to deploy by hand here; automation is issue 14.

## Prerequisites

- Issue 05 (storage is endpoint-configured, so MinIO is a configuration change).
- Issue 12 (production exposure decisions for docs/actuator, logging, headers).

## Scope

- Multi-stage Dockerfile for the app: build with Maven, run on a slim JRE image as a non-root user, with a container healthcheck against the Actuator health endpoint.
- Production compose with services:
  - `nginx` — publishes 80/443, reverse-proxies to the app, sets forwarded headers, caps request body size, terminates TLS.
  - `app` — production profile, no published ports, configuration entirely from environment, depends on healthy database and storage.
  - `postgres` — no published ports, named volume, credentials from environment.
  - `minio` — S3-compatible storage for covers, no published ports except through nginx if presigned URLs must be reachable by browsers. Think this through: presigned URLs are opened by the client, so the storage endpoint in those URLs must resolve publicly. Route a storage subdomain/path through nginx, and make the public endpoint a separate configuration value from the internal one.
- TLS with Let's Encrypt (certbot) and automatic renewal, or an equivalently documented approach. HTTP redirects to HTTPS.
- Bucket initialization for MinIO as an explicit one-shot step, with a private bucket policy; covers are served through presigned URLs as designed in issue 05.
- Secrets live in an environment file on the VPS that is never committed; the repo documents variable names and placeholder values only. Stripe keys remain test keys.
- Backups: scheduled `pg_dump` to a volume (and MinIO data volume noted), with a documented restore procedure that has actually been tried once against a throwaway database.
- Resource limits and log rotation configured so a small VPS does not fill its disk or get OOM-killed by one container.

## Constraints

- Only nginx publishes ports. If `docker compose ps` shows the app, database, or MinIO bound to a host port, the issue is not done.
- fakecloud does not appear in production. It is a dev/test emulator; production storage is MinIO, and the README states what that does and does not prove versus real S3 (durability, IAM, availability).
- The same image that CI tests is the image that runs here. No building from source on the VPS.
- Database migrations run on app startup via Flyway; a failed migration must fail the deploy loudly, not leave a half-migrated schema serving traffic.

## Acceptance checks

- [ ] On a fresh VPS (or a local simulation of one), compose brings the stack up and the API answers over HTTPS with a valid certificate.
- [ ] Only nginx ports are reachable from outside; app/database/MinIO ports refuse external connections.
- [ ] Full flow works in production mode: register, login, admin creates a book, cover upload through presigned URL, checkout, Stripe test payment, webhook confirmation. Webhook delivery to the public URL is verified with a real test event.
- [ ] Restarting the stack preserves data (volumes) and the app recovers without manual steps.
- [ ] A backup is taken and restored into a scratch database; row counts match.
- [ ] Killing the app container results in it restarting and health returning to UP.
## OWASP additions (A02, A04, A09)

- OpenAPI and Swagger UI are disabled in the production profile. This is decided here, not left open from issue 12.
- The app refuses to start in production with missing, short, or development-default secrets, including the JWT key, database password, storage keys, and Stripe keys.
- Backups are encrypted at rest with a key stored outside the VPS backup volume, and the restore test decrypts them.
- nginx sends the security headers defined in issue 12; the deploy checklist includes where logs live and which audit events to alert on.
- Additional acceptance: starting prod compose with a development-default secret fails fast; an external scan shows security headers and no OpenAPI surface.
## Exact security defaults

- Logs: Docker `json-file` driver, `max-size: 10m`, `max-file: 5` per service. A cron job every 5 minutes checks health and the audit thresholds from issue 12 and appends breaches to an alerts log on the VPS. Log-based alerting without a paging service, stated honestly.
- Backups: daily `pg_dump` plus MinIO volume snapshot, encrypted with **age** to a public key whose private key stays off the VPS, retention 7 daily and 4 weekly, restore test decrypts with the offline key.
