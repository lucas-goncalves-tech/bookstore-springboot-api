# 06 — Checkout core: atomic stock reservation

## Goal

The heart of the project. An authenticated user checks out a list of books; stock is reserved atomically so the same copy can never be sold twice, and the order waits for payment. This ports and improves the original order creation, whose conditional decrement inside a transaction is the idea being carried over.

## Prerequisites

- Issue 04 (books with price and stock).
- Issue 02 (authenticated user).

## Scope

- Flyway migrations for `orders` and `order_items`:
  - Order: UUID id, user foreign key (`ON DELETE SET NULL`, matching the original), total `NUMERIC(10,2)`, status enum starting at `PENDING_PAYMENT`, reservation expiry timestamp, created timestamp.
  - Order item: order foreign key with cascade delete, book foreign key (`ON DELETE SET NULL`), quantity, price-at-time snapshot.
  - Database check constraint `stock >= 0` on books if not already added in issue 04.
- `POST /api/v1/orders` accepts a non-empty list of `{bookId, quantity}` with quantity at least 1, and in a single transaction:
  1. Merges duplicate entries for the same book into one line. The original did not do this; two lines for the same book must behave as one reservation.
  2. Sorts lines by book id so concurrent multi-book orders lock rows in the same order and cannot deadlock each other.
  3. Reserves stock with one atomic conditional update per book: decrement only where `stock >= quantity`. Zero rows updated means insufficient stock (or missing/deleted book — distinguish 404 from 409 deliberately, before or after the update, and document the choice).
  4. Snapshots each book's current price into the order item and computes the total with `BigDecimal`. The original accumulated the total in floating point; do not repeat that.
  5. Creates the order as `PENDING_PAYMENT` with a reservation expiry (for example 15 minutes; make it configuration).
- Any failure rolls back everything: no partial reservation, no orphan order.
- Response contains the order id, status, items with price snapshots, total, and reservation expiry. Payment itself is issue 08; until then the order simply waits and issue 10 will expire it.

## Constraints

- Correctness must come from the database, not from JVM locks or `synchronized`. The design must still be correct with two application instances running.
- Do not read stock, check it in Java, then write it back. That read-check-write sequence is the race this issue exists to eliminate.
- Prices and totals come from the database, never from the request body.
- Keep the transaction short: no external calls (payment, storage) inside it.

## Acceptance checks

- [ ] Checkout with valid items returns 201, decrements stock, and the total equals the sum of price snapshots times quantities.
- [ ] Quantity above stock returns 409 and leaves stock and orders unchanged.
- [ ] A multi-item order where one item is out of stock reserves nothing at all.
- [ ] Duplicate lines for the same book are merged and reserved once for the summed quantity.
- [ ] Concurrency test: stock 1, at least 20 simultaneous checkouts from different users, exactly one succeeds, the rest get 409, final stock is 0. Run it against Testcontainers PostgreSQL, not a mock.
- [ ] Concurrency test with two multi-book orders listing the same books in opposite order completes without deadlock.
- [ ] Changing a book's price after checkout does not change the existing order total.
