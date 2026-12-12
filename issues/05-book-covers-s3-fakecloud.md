# 05 — Book covers on S3 via fakecloud

## Goal

Book cover images stored in S3-compatible object storage, replacing the original Cloudinary integration. Locally the S3 endpoint is fakecloud (free, offline, no AWS account); the same code later points at MinIO in production (issue 13) by configuration only.

## Prerequisites

- Issue 01 (fakecloud in dev compose).
- Issue 04 (books exist to attach covers to).

## Scope

- AWS SDK for Java v2: `S3Client` and `S3Presigner` configured from environment — endpoint URL, region, bucket, access key, secret key — with path-style access enabled so local endpoints work. In dev the endpoint is `http://localhost:4566` with dummy credentials.
- Bucket creation is an explicit, idempotent setup step for dev (documented command or startup check in dev profile only). The application must not silently create buckets in production.
- Admin flow for covers:
  - `POST /api/v1/admin/books/{id}/cover-upload` returns a short-lived presigned PUT URL plus the object key, after validating the declared content type and size limits.
  - `POST /api/v1/admin/books/{id}/cover-confirm` records the uploaded key on the book after verifying the object exists and its actual content type/size are acceptable. Replacing a cover deletes the previous object.
  - `DELETE /api/v1/admin/books/{id}/cover` removes the object and clears the reference.
- Book responses expose a cover URL generated as a presigned GET with a bounded expiry, or a stable application URL that redirects to one. Pick one approach and document why. Never expose storage credentials or a permanently public bucket.
- Object keys are server-generated (for example `covers/{bookId}/{uuid}.jpg`). Client-supplied filenames are never used as keys.
- Accepted types are an allowlist (JPEG, PNG, WebP) with a maximum size, enforced at confirm time against the real object, not only against what the client declared.

## Constraints

- fakecloud is a dev/test emulator, not production storage. State in the README what it does not prove: real IAM policies, real S3 availability, durability, and cost behavior. Identity and networking in production are covered by the MinIO setup in issue 13, not by fakecloud.
- Before assuming an S3 operation behaves the same in fakecloud, check its services/parity documentation: https://fakecloud.dev/docs/
- A failed confirm (missing object, wrong type, oversize) must not leave the book pointing at a bad object, and should clean up the rejected upload.
- Only ADMIN can request upload URLs or change covers.

## Acceptance checks

- [ ] With dev compose running, an admin obtains a presigned URL, uploads a JPEG directly to fakecloud with it, confirms, and the book response serves a working cover URL.
- [ ] Uploading a non-image or oversize file is rejected at confirm and the object is removed.
- [ ] Replacing a cover deletes the old object from the bucket (verified by listing objects).
- [ ] An expired presigned URL no longer works.
- [ ] USER role cannot obtain an upload URL.
- [ ] Integration tests run against fakecloud or a Testcontainers S3-compatible substitute and do not touch any real AWS endpoint.
## OWASP additions (A01, A05)

- Content type is verified by magic bytes at confirm time, not by the declared header or file extension. SVG is rejected outright; a stored SVG is script content served from your storage domain.
- The presigned PUT binds content type and maximum content length, expires within five minutes, and is scoped to the single server-generated key. The presigned GET sets a safe content disposition and `nosniff` response headers.
- Bucket stays private in every environment; there is no public-read policy at any stage.
- Additional acceptance: a renamed executable or an SVG with an image extension is rejected at confirm and deleted; a presigned PUT cannot be reused for a different key or a larger body.
## Exact security defaults

- Maximum cover size 5 MB. Accepted magic bytes: JPEG, PNG, WebP only. Presigned PUT expires in 5 minutes and binds the exact declared content length and content type. Presigned GET expires in 15 minutes.
