# 08 — Stripe test-mode checkout session

## Goal

A pending order can be paid through Stripe's hosted checkout page, in test mode only, for learning purposes. This issue creates the payment session; confirming the result is the webhook's job in issue 09.

## Prerequisites

- Issue 06 (orders in `PENDING_PAYMENT` with server-computed totals).
- Issue 07 (idempotent checkout) so a retried order creation cannot spawn duplicate payment attempts for different orders.

## Scope

- Stripe Java SDK configured from environment: secret key (test key only, `sk_test_...`), currency, success and cancel URLs. The application refuses to start, or at minimum refuses payment creation, if a live key is configured. This project never moves real money.
- `POST /api/v1/orders/{id}/payment-session` for the order owner:
  - Only for orders in `PENDING_PAYMENT` whose reservation has not expired; otherwise 409.
  - Creates a Stripe Checkout Session with line items built from the order's price snapshots, converted to integer cents. Amounts come from the database, never from the client.
  - Passes an idempotency key derived from the order id to Stripe, so retrying session creation does not create duplicate sessions for the same attempt. Decide how a genuinely new attempt after an expired session gets a new key, and document it.
  - Stores the Stripe session id (and payment intent id when available) on the order or a payments table, with enough state to reconcile in issue 09.
  - Returns the hosted checkout URL.
- Creating a session does not change the order status. Only the webhook (issue 09) confirms payment. The success redirect page proves nothing and the API must not treat it as proof.

## Constraints

- Test mode only, enforced in code, not just by convention. Document the test card flow (for example `4242 4242 4242 4242`) in the README for manual verification.
- No card data ever touches this API. Hosted checkout keeps card handling entirely on Stripe's side; do not add endpoints that accept card numbers.
- Secrets come from the environment and are never logged. Stripe errors are mapped to a clean API error without leaking internal details.
- Currency is configuration. If the test account cannot charge the configured currency, document the fallback used for the demo instead of hardcoding around it silently.

## Acceptance checks

- [ ] Owner of a pending order receives a Stripe test checkout URL; the amount on the hosted page equals the order total.
- [ ] Paying with the test card completes on Stripe's side while the order remains `PENDING_PAYMENT` until issue 09 lands — this is expected at this stage and documented as such.
- [ ] Another user's order, an expired reservation, and an already-confirmed order each return the documented error instead of a session.
- [ ] Retrying session creation for the same attempt does not create a second Stripe session.
- [ ] Starting the app with a live-mode key configured fails fast with a clear message.
- [ ] Tests mock the Stripe client; CI never calls the real Stripe API.
## OWASP additions (A01, A06)

- Success and cancel URLs come only from server configuration allowlists. No request parameter can influence the redirect target; an open redirect through the payment flow is a failure of this issue.
- Session metadata carries the order id, and issue 09 cross-checks it against the stored session before confirming anything.
- Additional acceptance: a payment-session request containing a foreign redirect URL is rejected or ignored per the documented contract, and the hosted page still returns to the configured URL.
