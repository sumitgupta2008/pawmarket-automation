# Design, evidence and boundaries

## Payment integrity

Inspected the payment webhook route: raw request text is passed to signature verification before processing; missing or invalid signatures return 400. Verified event processing is separated from request handling. The Stripe client explicitly requires a TEST key, and tests check rejection of live events.

Reservation and final-balance routes and modules separate staged checkout. Existing checkout tests verify stable idempotency keys and reject altered financial payloads. Money logic uses minor currency units; commission and refund allocation are checked separately.

Seller-transfer dispatch and reconciliation have existing tests using injected provider doubles. Financial-event handling retrieves provider objects before reconciliation. Dispute/refund schema tests establish protections and foundations, not complete live operational coverage.

## Evidence map (private source paths, no source included)

- src/app/api/payments/webhook/route.js; src/lib/payments/webhook.server.mjs
- src/lib/payments/stripe.server.mjs; checkout.server.mjs; final-balance.server.mjs
- src/lib/payments/seller-transfer-dispatcher.server.mjs
- src/lib/payments/payment-transfer-reconciliation.server.mjs
- src/lib/payments/financial-event-reconciliation.server.mjs
- src/lib/payments/refund-policy.mjs; refund-allocation.mjs
- Ten test filenames and aggregate results are listed in test-results.json.

## Resolved proxy regression test

The old test treated the exact session-based refund-review path as a globally disabled worker route. The proxy deliberately lets GET/POST requests without an Authorization header reach updateSession and the route. A proxy pass-through response does not authorize a refund.

- Corrected only tests/payments-connect-checkout.test.mjs in the private local checkout.
- Preserved assertions blocking transfer dispatch and onboarding suffixes; added refund-path suffix, unsupported-method and bearer-header denials.
- Verified isolated-reservation and submission-only modes still block refund review.
- Existing refund-policy tests verify unauthenticated 401, non-reviewer 403, cross-origin 403 and execution-disabled 503 responses.
- Added the existing refund-review-auth-boundaries test to the portfolio verification run; it rejects worker bearer requests before session/data access.
- Final focused offline run: 72 passed, 0 failed, 0 skipped. Targeted lint passed. No application code, credentials, database, provider state or production system changed.

This resolves a stale test expectation; it does not claim a full production security audit.

## Deployment status

The inspected roadmap requires seven days of hosted private beta, workers independent of the owner's laptop, TEST/production separation and launch approval. Those gates were not audited as completed. No availability, customer volume, revenue, production settlement or performance metrics are asserted.

No historical application screenshots were selected: inspected demo-assets are pet images, not technical evidence. No private operational log or real customer record is included.
