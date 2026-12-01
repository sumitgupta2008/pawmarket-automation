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

## Fresh verification — December 1, 2026

**71 tests: 70 passed, 1 failed; 0 skipped.** Ten existing test files were run with network access blocked and provider-related environment variables removed. No application or production changes were made.

The failure is an existing proxy restriction assertion: expected HTTP 503 but received 200 in the reusable TEST onboarding/worker-block test. Its cause and exploitability are unresolved. This prevents a clean security sign-off. See [test results](docs/test-results.json) and [technical review](docs/technical.md).

## Reading this repository

Start with [technical design and limitations](docs/technical.md) and [setup / verification guidance](docs/setup.md). This is not a runnable release of the marketplace. The architecture summarizes inspected implementation; it is not evidence of production deployment or live funds movement.
