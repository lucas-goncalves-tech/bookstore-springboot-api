# 07 — Idempotent checkout

## Goal

Retrying checkout is safe. A double click, a client timeout retry, or a load-balancer retry with the same idempotency key returns the original order instead of reserving stock twice. The original had no protection here; this is one of the deliberate improvements.

## Prerequisites

- Issue 06 (checkout creates a `PENDING_PAYMENT` order).

## Scope

- `POST /api/v1/orders` accepts an `Idempotency-Key` header. Decide and document whether it is required or optional; required is the stronger contract for a payment-adjacent endpoint.
- Persist idempotency records: user id, key, a hash of the canonical request payload, the created order id, created timestamp. Unique constraint on `(user_id, key)` in the database — the constraint is the mechanism, not an application-level check.
- Behavior:
  - First request with a key: normal checkout from issue 06, record stored in the same transaction as the order.
  - Same user, same key, same payload: return the original order response without reserving stock again.
  - Same user, same key, different payload: 422 (or 409 — pick one and document it). Never silently create a second order.
  - Same key from a different user: independent; keys are scoped per user.
- Concurrent duplicates: two simultaneous requests with the same key and payload produce one order. The loser of the unique-constraint race must recover and return the winner's order, not a 500.
- Retention: records can be cleaned up after a documented window (for example 24 hours). Cleanup may be a simple scheduled delete; correctness within the window is what matters.

## Constraints

- The payload hash must be computed from a canonical form (merged, sorted items from issue 06), so the same logical order sent with lines in a different order is recognized as the same payload.
- Idempotency must not resurrect an expired or failed order into a new reservation. Replaying a key returns the original order in its current state; paying again is a new checkout with a new key.

## Acceptance checks

- [ ] Same key + same payload twice: one order in the database, stock decremented once, both responses reference the same order id.
- [ ] Same key + different payload: rejected, no new order, stock unchanged.
- [ ] Two parallel requests with the same key and payload: exactly one order, both responses succeed with that order.
- [ ] Different key + same payload: a second, independent order is created.
- [ ] Replay after the original order expired returns that expired order, not a fresh reservation.
