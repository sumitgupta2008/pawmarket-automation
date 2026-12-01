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

## Unresolved test failure

Existing payments-connect-checkout.test.mjs test 'reusable TEST proxy admits only the exact onboarding path and preserves worker blocks' failed at its worker-path response assertion (expected 503, actual 200). Investigate route authorization versus proxy blocking expectations before security approval. No production exploit or root cause is established by this assertion alone. Fixing the private application is outside this profile-preparation change.

## Deployment status

The inspected roadmap requires seven days of hosted private beta, workers independent of the owner's laptop, TEST/production separation and launch approval. Those gates were not audited as completed. No availability, customer volume, revenue, production settlement or performance metrics are asserted.

No historical application screenshots were selected: inspected demo-assets are pet images, not technical evidence. No private operational log or real customer record is included.
