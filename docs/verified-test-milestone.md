# Verified Stripe TEST milestone

- Sale price: GBP 200.00.
- Seller commission: GBP 10.00 (5% of the sale price).
- Automated seller transfer: GBP 190.00, exactly once in the recorded TEST transfer group.
- Buyer capture stages: GBP 25.00 reservation and GBP 181.00 final payment; GBP 206.00 total includes buyer fees.
- Recorded verification: one completed dispatch on its first attempt, one matching reconciliation record and GBP 190.00 available in the connected seller's Stripe TEST balance.
- Bank payout: not verified; none was recorded in that verification.
- Scope: historical isolated Stripe TEST journey using scoped authorization and simulated TEST inspection/handover. No production revenue, real-world handover or live-money transfer is claimed.

## Evidence reviewed

The private project's recorded verification in the existing 'Fix Migration 26 compatibility' chat states the exact amounts, provider transfer confirmation, dispatch count and reconciliation result. A subsequent seller-dashboard verification reconfirms the GBP 200 sale, GBP 10 commission and GBP 190 transferred. Local checkpoint e74807e preserves the settlement implementation.

This preparation rechecked those historical records and the implementation checkpoint; it did not initiate a new payment, query Stripe afresh, transfer money or disclose provider/customer identifiers. Raw private evidence stays outside this repository.
