# 16 — Future Architecture

This document is deliberately speculative. It exists so that early architectural decisions (module boundaries in `03_SYSTEM_ARCHITECTURE.md`, the provider adapter pattern in ADR-003) can be made with a plausible end state in mind, without pretending the end state is designed in detail today.

## Where Fintra could evolve

```
                       FINTRA
                          │
                   Developer APIs
                          │
                  Financial Accounts
                          │
                       Ledger
                          │
             ┌────────────┼────────────┐
             │            │            │
           Rules         Risk      Reconciliation
             │            │            │
             └────────────┼────────────┘
                          │
                   Payment Router
                          │
       ┌──────────────────┼──────────────────┐
       │                  │                  │
     MTN MoMo            Banks             Cards
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
                  African Financial
                     Ecosystem
```

The key structural difference from the MVP architecture (`03_SYSTEM_ARCHITECTURE.md`) is the introduction of a **Payment Router** sitting above multiple provider rails, and a **Risk** module sitting alongside **Rules** and **Reconciliation** as a first-class consumer of ledger and transaction data. The **Ledger** and **Financial Accounts** abstractions, however, are unchanged in kind from the MVP — this is intentional: those are the two pieces that must be right from Phase 1 (`15_IMPLEMENTATION_ROADMAP.md`) precisely because everything else is expected to be rebuilt or extended around them over time.

## What Fintra could provide infrastructure for

At this stage, Fintra could potentially provide infrastructure for:

- Marketplaces
- Payroll platforms
- Education platforms
- Logistics
- Agriculture
- Gig platforms
- SaaS platforms
- Remittance products
- Embedded finance

Each of these is, structurally, a business that needs the same primitives Fintra already provides in the MVP (virtual accounts, a ledger, collections, payouts, allocation rules) — the differentiation across these verticals is in workflow and product surface, not in the underlying financial infrastructure. This is the basis for the "financial operating layer" positioning described in `01_PROJECT_VISION.md`.

## How this document should be used

- Not as a specification — nothing here is committed or scheduled (see `15_IMPLEMENTATION_ROADMAP.md` for what's actually planned).
- As a check on early decisions — when making a Phase 0–7 architectural choice, it's worth asking "does this choice foreclose the Payment Router / multi-rail future, or does it stay compatible with it?" The provider adapter interface (`08_MTN_MOMO_PROVIDER.md`, ADR-003) is a direct example of a Phase 0 decision made with this future state in mind.
- As a living document — it should be revisited and revised as the platform actually grows, rather than treated as a fixed prophecy.
