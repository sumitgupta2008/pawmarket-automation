# PawMarket — Marketplace & Payment Infrastructure

A sanitised case study of a UK-focused marketplace backend. It follows an order through staged buyer payments, verified Stripe events, seller settlement and financial review.

## Architecture

```mermaid
flowchart LR
  A[Buyer and seller interfaces] --> B[Next.js server routes]
  B --> C[Supabase auth and financial records]
  B --> D[Stripe Checkout and Connect]
  D --> E[Signed webhook verification]
  E --> C
  C --> F[Commission and seller settlement]
  F --> D
  C --> G[Refund and dispute review]
  G --> H[Reconciliation and safeguards]
```

## Engineering focus

- Reservation and final-balance flows linked to the correct order.
- Signed webhook processing and idempotent financial operations.
- Commission calculations, seller transfers and reconciliation.
- Refund and dispute review foundations with role-based reviewer controls.

The documented payment journey uses **Stripe test mode**. This repository is a technical case study, not the private marketplace application. See [technical notes](docs/technical.md), [setup and verification](docs/setup.md), and the existing detailed evidence for boundaries and current limitations.
