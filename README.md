# PawMarket — Backend & Payment Automation

**Zerex · Next.js · Supabase · Stripe Connect (TEST mode)**

A sanitized engineering case study of an existing private marketplace backend. This repository deliberately contains documentation and aggregate verification evidence only. Application source, database records, provider identifiers and operational logs are excluded.

## Architecture

```mermaid
flowchart LR
 A[Buyer and seller UI] --> B[Next.js server routes]
 B --> C[Supabase auth and database]
 B --> D[Stripe TEST checkout / Connect]
 D --> E[Raw-body signature verification]
 E --> F[Verified event processing]
 F --> C
 C --> G[Transfer and reconciliation workers]
 G --> D
 C --> H[Refund review and dispute holds]
 H --> D
```

## Verified implementation

| Area | Evidence inspected | Status |
|---|---|---|
| Reservation and final balance | Checkout routes; final-balance module and tests | Implemented for TEST workflows |
| Webhook verification | Raw body, Stripe signature, event-mode checks | Implemented; focused offline tests passed |
| Seller transfers and commissions | Dispatcher, money calculations, reconciliation | Implemented; mocked/offline coverage |
| Refund/dispute workflows | Policy/allocation modules, financial events and schema tests | Implemented foundations and review flows; no production claim |
| Reconciliation and idempotency | Event records, checkout keys and transfer reconciliation tests | Implemented; focused offline coverage |
| Production launch | Roadmap requires isolated systems and hosted beta | Not verified; not claimed |

## Verified TEST sale and automated transfer

- £200 sale price; £10 seller commission; exactly one automated £190 GBP seller transfer.
- Buyer payments: £25 reservation + £181 final payment = £206, including buyer fees.
- Historical Stripe TEST verification recorded a completed first dispatch and matching reconciliation record.
- The seller's Stripe TEST balance received £190. No bank payout was verified.
- Simulated TEST handover evidence was used under scoped authorization; this is not production sales revenue or genuine handover evidence.
- See [sanitized milestone evidence](docs/verified-test-milestone.md). No customer or provider identifiers are published.

## Fresh verification — December 1, 2026

**72 tests: 72 passed, 0 failed; 0 skipped.** Eleven existing test files were run with network access blocked and provider-related environment variables removed. Only the outdated proxy regression test was corrected; application security controls and production were unchanged.

The proxy deliberately routes session-based refund review to the route's authentication, reviewer and origin checks. The old test incorrectly expected that path to be blocked like a worker endpoint. The revised test verifies this distinction and preserves denials for bearer credentials, unsupported methods, path suffixes and restricted test modes. See [test results](docs/test-results.json) and [technical review](docs/technical.md).

## Reading this repository

Start with [technical design and limitations](docs/technical.md) and [setup / verification guidance](docs/setup.md). This is not a runnable release of the marketplace. The architecture summarizes inspected implementation; it is not evidence of production deployment or live funds movement.
