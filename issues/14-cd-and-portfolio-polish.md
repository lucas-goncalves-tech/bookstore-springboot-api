# 14 — CD and portfolio polish

## Goal

Pushing to main ships the API to the VPS automatically, safely, with a way back. Then the README is finished so a recruiter or interviewer understands the project in two minutes.

## Prerequisites

- Issue 13 (production compose proven by hand).
- Issue 01 (CI) and issue 12 (coverage gate) — CD extends the existing pipeline, it does not replace it.

## Scope

- CI extension: on merge to main, after tests and the coverage gate pass, build the Docker image and push it to GHCR tagged with the commit SHA (and `latest` only as a convenience pointer, never as the deploy reference).
- CD job: deploy the exact SHA-tagged image to the VPS over SSH — pull the image, update the compose environment to that tag, `docker compose up -d`, then smoke-test the public health endpoint and one authenticated happy-path call. A failed smoke test fails the pipeline visibly.
- Rollback: documented one-command procedure to redeploy the previous SHA tag, and it is actually exercised once. Database migrations must be backward-compatible enough that the previous image can run against the new schema, or the rollback notes state the exception honestly.
- Secrets for CD (SSH key, registry credentials) live in GitHub Actions secrets; the VPS accepts key-only SSH for a non-root deploy user with the minimum permissions needed.
- Branch protection on main: CI required before merge. Document the setting in the README since it lives in GitHub configuration, not in the repo files.
- Final README pass:
  - Architecture diagram and order lifecycle kept accurate against what was built.
  - Local development instructions that a stranger can follow: prerequisites, dev compose, environment variables, running tests, Stripe CLI webhook forwarding, test card.
  - A short "design decisions" section: atomic conditional decrement vs locking strategies, idempotency, webhook as source of truth, fakecloud/MinIO instead of real AWS, and what would change at larger scale.
  - Demo checklist or screenshots/GIF of the flow if a public demo instance exists; if not, state that plainly instead of linking a dead URL.

## Constraints

- Deploys are immutable and traceable: the running image tag always identifies one commit. No `latest` deploys, no editing files on the VPS by hand.
- The pipeline must not deploy when tests or the coverage gate fail, and must not deploy from pull requests.
- Stripe stays in test mode in the deployed demo. The README says so where a visitor will see it before trying to pay.

## Acceptance checks

- [ ] Merging to main produces a GHCR image tagged with the commit SHA and deploys it to the VPS without manual steps.
- [ ] The smoke test runs against the public HTTPS URL after deploy and its result decides pipeline success.
- [ ] Rolling back to the previous SHA works using only the documented procedure.
- [ ] A deliberately failing test blocks image publication and deployment.
- [ ] A stranger following only the README can run the project locally and complete a test purchase end to end.
- [ ] The design-decisions section explains the concurrency and payment choices in the author's own words.
## OWASP additions (A03, A08)

- CI permissions stay least-privilege per job; only the deploy job can read the SSH secret, and no job runs with write-all tokens.
- Actions remain pinned to commit SHAs, the deployed image is referenced by digest in the deploy record, and an SBOM is generated for the published image.
- SSH host key verification uses a pinned known-hosts entry; `StrictHostKeyChecking=no` is not acceptable.
- Additional acceptance: a pull request from a fork cannot access deploy secrets; the deploy log records the exact image digest that went live.
## Exact security defaults

- SBOM: CycloneDX Maven plugin generates the SBOM in CI and it is stored with the image build artifacts.
- Deploy records the image digest; rollback redeploys a previous digest, never a moving tag.
