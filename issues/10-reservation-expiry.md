# 10 — Reservation expiry

## Goal

Abandoned checkouts give their stock back. Orders stuck in `PENDING_PAYMENT` past their reservation expiry become `EXPIRED` and release their items, race-safe against a payment webhook arriving at the same moment.

## Prerequisites

- Issue 06 (reservations carry an expiry timestamp).
- Issue 09 (webhook transitions orders out of `PENDING_PAYMENT`; expiry must interlock with it).

## Scope

- A scheduled job runs periodically (interval is configuration) and finds `PENDING_PAYMENT` orders whose reservation expiry has passed, in bounded batches so one run cannot lock the whole table.
- For each candidate, in its own transaction:
  1. Conditionally transition the order `PENDING_PAYMENT → EXPIRED`. If zero rows updated, someone else (webhook, another instance) already handled it; skip without touching stock.
  2. Only if the transition succeeded, return each item's quantity to the book's stock.
- The job is safe to run on multiple application instances at once: the conditional transition is the lock. No distributed lock library, no leader election.
- Also handle the late-payment edge deliberately: if money arrives for an order that already expired, the webhook from issue 09 must not resurrect it or re-decrement stock. Decide the behavior (log for manual refund review is acceptable in test mode) and document it.
- Expiry duration and job interval are configuration with documented defaults. Tests must be able to trigger expiry without waiting real minutes (short durations or direct job invocation).

## Constraints

- Stock is released exactly once per order across all paths: payment failure, session expiry, and this job. The single conditional state transition is what guarantees it; do not add a second release path that bypasses it.
- Do not hold a transaction open across the whole batch. One order, one transaction.
- The job must not expire orders whose payment session is still legitimately payable. Keep the reservation window and the Stripe session lifetime consistent, and document the relationship.

## Acceptance checks

- [ ] An unpaid order past its expiry becomes `EXPIRED` and its stock returns to the books.
- [ ] Running the job twice, or on two instances simultaneously, releases stock once.
- [ ] Race test: webhook confirmation and expiry firing at the same time for the same order end in exactly one outcome — confirmed with stock kept, or expired with stock released — never both, never neither.
- [ ] A late payment event for an expired order does not change its status or stock, and is visible in logs.
- [ ] Orders still inside their reservation window are untouched.
