# 09 — Payment webhook

## Goal

Stripe tells the API the payment result through a webhook, and the API reacts exactly once: confirm the order on success, release the reserved stock on failure. This is where the reservation from issue 06 meets reality.

## Prerequisites

- Issue 08 (checkout sessions exist and their ids are stored).
- Issue 06 (stock reservation and order states).

## Scope

- `POST /api/v1/payments/stripe/webhook` — public route, protected by Stripe signature verification using the webhook signing secret from the environment. The raw request body must be used for verification; parsing and re-serializing JSON first will break signatures.
- Handle at least: checkout session completed/paid, checkout session expired, and payment failure events relevant to the session flow chosen in issue 08. Unknown event types are acknowledged with 200 and ignored.
- Event deduplication: a `processed_stripe_events` table with the Stripe event id as primary key. Inserting the event and applying its effect happen in one transaction; a duplicate delivery hits the constraint and is acknowledged without re-applying anything.
- State transitions are conditional updates, for example: move the order from `PENDING_PAYMENT` to `CONFIRMED` only if it is still `PENDING_PAYMENT`. Zero rows updated means another path (expiry in issue 10, an earlier event) already decided the order's fate; log it and acknowledge.
- On payment failure or session expiry for a still-pending order: transition to `PAYMENT_FAILED` (or `EXPIRED` for session expiry — keep the mapping consistent with issue 10) and return each item's quantity to stock, in the same transaction, exactly once.
- Amount sanity check: the paid amount reported by Stripe must equal the order total in cents. A mismatch must not confirm the order; log it as an anomaly for manual review.

## Constraints

- Never trust an unverified payload. A bad signature returns 400 and changes nothing.
- The webhook must be safe under duplicate, out-of-order, and concurrent deliveries of the same event. Stripe retries; your handler will see repeats in real life, so test for them.
- Respond quickly and do the work in the transaction; do not call Stripe back from inside the webhook transaction.
- For local development, document forwarding events with the Stripe CLI (`stripe listen --forward-to ...`) in the README. The signing secret from the CLI differs from the dashboard one; document which is used where.

## Acceptance checks

- [ ] Paying a test session flips the order to `CONFIRMED` via the webhook, with stock staying decremented.
- [ ] Delivering the same event twice (Stripe CLI resend or a test replay) changes nothing the second time.
- [ ] Two concurrent deliveries of the same event confirm the order once.
- [ ] A failed/expired session releases the reserved stock back to the books.
- [ ] A request with an invalid signature returns 400 and leaves the order untouched.
- [ ] An event whose amount does not match the order total does not confirm the order.
- [ ] Tests use signed fixture payloads; CI does not depend on Stripe's network.
## OWASP additions (A04, A08, A09)

- Signature verification enforces Stripe's timestamp tolerance (five minutes) so a captured webhook cannot be replayed later; event-id deduplication from this issue is the second replay guard.
- Signature failures, amount mismatches, and unknown-order events write audit log entries with event id and reason, never the signing secret or full payload.
- Additional acceptance: a correctly signed but stale-timestamp delivery is rejected; an audit entry exists for each rejection class.
