# 11 — Order history and reviews

## Goal

Customers can see their orders and review books; admins can see all orders. This ports the remaining customer-facing modules from the original (`orders` read side, `reviews`, admin order listing) now that the purchase lifecycle is complete.

## Prerequisites

- Issue 06 (orders exist). Issues 08–10 make the statuses meaningful but are not hard blockers for the read endpoints.
- Issue 04 (books), issue 02 (auth).

## Scope

- Customer order reads:
  - `GET /api/v1/users/me/orders` — own orders, newest first, paginated, with status, total, item count.
  - `GET /api/v1/users/me/orders/{id}` — own order detail with items, price snapshots, and book summary. Another user's order returns 404, not 403, so existence is not leaked.
- Admin order reads:
  - `GET /api/v1/admin/orders` with status filter and pagination; `GET /api/v1/admin/orders/{id}` for detail. ADMIN role only.
- Reviews, porting the original model: rating, comment, soft-delete timestamp, unique constraint on `(user_id, book_id)` so one review per user per book is enforced by the database.
  - `GET /api/v1/books/{id}/reviews` — public, paginated, excludes soft-deleted.
  - `POST /api/v1/books/{id}/reviews` — authenticated; duplicate review returns 409.
  - `GET /api/v1/books/{id}/reviews/me`, update own review, delete own review (soft delete).
  - Admin can list and remove reviews. Admin dashboard and admin user management from the original stay out of scope.
- Decide and document whether reviewing requires a confirmed purchase of the book. Verified-purchase reviews are a nice differential; if adopted, the check is a query against confirmed orders, enforced in the service and covered by tests.

## Constraints

- Ownership checks live in the service/query layer (filter by user id in the query itself), not by fetching then comparing in a way that can be forgotten on the next endpoint.
- Rating bounds validated (for example 1–5) and backed by a database check constraint.
- Soft-deleted reviews disappear from public lists but remain for audit; re-reviewing after deleting your own review must have a defined behavior (restore, replace, or reject) — pick one and test it.

## Acceptance checks

- [ ] A user sees only their own orders; requesting another user's order id returns 404.
- [ ] Admin lists orders filtered by status; USER role gets 403.
- [ ] Second review by the same user on the same book returns 409, including under concurrent posts.
- [ ] Deleted reviews vanish from the public list; the re-review behavior matches the documented decision.
- [ ] If verified-purchase is adopted: reviewing without a confirmed order is rejected, and succeeds after a confirmed purchase.
