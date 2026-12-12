# 04 — Catalog: categories and books

## Goal

The public catalog and its administration: categories and books with search, filtering, pagination, soft delete, and optimistic locking on edits. This ports the original `categories`, `books`, and admin book/category modules. Cover images arrive in issue 05; checkout arrives in issue 06.

## Prerequisites

- Issue 02 (auth and roles). Issue 03 is not strictly required but should land first to keep the sequence honest.

## Scope

- Flyway migrations for `categories` (unique name, unique slug, short description) and `books` (title, author, description, price as `NUMERIC(10,2)`, stock integer default 0, nullable category with `ON DELETE SET NULL`, created timestamp, soft-delete timestamp, version column for optimistic locking). Indexes on title, author, category.
- Public endpoints:
  - `GET /api/v1/categories` and `GET /api/v1/categories/{slug}`.
  - `GET /api/v1/books` with pagination and filters: search text, category, min/max price. Only in-stock, non-deleted books are listed publicly, matching the original behavior.
  - `GET /api/v1/books/{id}` — 404 for missing, soft-deleted, or out-of-stock books on the public route.
- Admin endpoints (ADMIN role only):
  - Create/update/delete categories; slug derived from name, uniqueness enforced by the database.
  - Create/update books, including stock and price; soft-delete books. Admin listing includes out-of-stock and soft-deleted books.
- Money is `BigDecimal` end to end. Price must be positive; stock cannot be negative, enforced in validation and by a database check constraint.
- Optimistic locking: updating a book with a stale version returns 409 instead of silently overwriting another admin's change.

## Constraints

- A normal USER token must get 403 on every admin route; no token gets 401.
- Pagination parameters are bounded (page size has a maximum) so a client cannot request the whole table in one call.
- Do not expose JPA entities directly in responses; use DTOs so internal fields (version handling, deleted timestamp) are a deliberate choice, not an accident.

## Acceptance checks

- [ ] Public list hides out-of-stock and soft-deleted books; admin list shows them.
- [ ] Search, category, and price filters combine correctly and pagination metadata is accurate.
- [ ] Creating a category with a duplicate slug returns 409.
- [ ] Two admins editing the same book from the same version: first succeeds, second gets 409.
- [ ] Negative stock or non-positive price is rejected with 400, and a direct database insert violating the check constraint also fails.
- [ ] USER role receives 403 on admin routes in tests.
