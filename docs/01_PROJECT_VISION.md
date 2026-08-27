# 01 — Project Vision

## Objective

Build a **programmable financial infrastructure layer** that allows African businesses to manage money through APIs without having to build their own financial infrastructure — their own ledger, their own reconciliation logic, their own payment provider integrations, their own audit trail.

## The fundamental abstraction

```
Business
   │
   ▼
Fintra Accounts
   │
   ▼
Fintra Ledger
   │
   ▼
Financial Orchestration
   │
   ▼
Payment Rails
 ┌─┴───────┬────────┐
MoMo     Banks    Cards
```

A business integrates once, against Fintra's APIs. Fintra is responsible for translating that single integration into movements across whichever payment rails are relevant in a given market — starting with mobile money, and later banks and cards. The business should never need to know, or care, which rail actually moved the money.

## What Fintra provides

- **Virtual financial accounts** — logical, business-defined subdivisions of money (Operating, Payroll, Tax, Reserve, etc.) that exist independently of any single bank or MoMo wallet.
- **Double-entry ledger** — the single source of truth for where money is, at all times, with a mathematically enforced invariant that debits equal credits.
- **Collections** — receiving money from customers.
- **Payouts** — sending money to customers, suppliers, or employees.
- **Internal transfers** — moving money between a business's own virtual accounts.
- **Automated allocations** — rules that split incoming money across accounts (e.g., tax set-aside, revenue split).
- **Settlement** — reconciling what providers say happened against what the ledger says happened.
- **Reconciliation** — detecting and resolving discrepancies between internal and external state.
- **Financial rules** — configurable business logic (limits, approvals, allocations) that runs without custom code per customer.
- **APIs** — the only way businesses interact with Fintra.
- **Webhooks** — asynchronous notification of financial events.
- **Audit trails** — an immutable record of everything that happened to every dollar (cedi) that passed through the system.

## Why this matters

Financial infrastructure is deceptively hard to build correctly. Most African businesses that need to move money — marketplaces, payroll platforms, logistics companies, gig platforms — end up rebuilding the same fragile pieces: ad hoc ledgers implemented as a `balance` column on a `users` table, brittle direct integrations with a single mobile money provider, and reconciliation done by hand in a spreadsheet. These implementations tend to work until the business scales, at which point money starts to go missing or double-count, and nobody can explain why.

Fintra exists so that businesses can treat money movement as a solved problem and focus on their actual product.

## Long-term positioning

**Fintra is the financial operating layer that applications can build on.**

In its first version, this means a correct ledger, a clean account abstraction, and one production-grade payment rail (MTN MoMo). Over time, "operating layer" expands to mean multiple payment rails, embedded financial products, and infrastructure other platforms build their own financial features on top of (see `16_FUTURE_ARCHITECTURE.md`).

## Non-goals (for now)

To keep the vision honest, it is equally important to state what Fintra is explicitly **not** trying to be in its early phases:

- Fintra is not a consumer-facing wallet or banking app.
- Fintra is not (yet) a licensed deposit-taking institution — see `09_SECURITY_AND_COMPLIANCE.md` for why this question must be resolved before production launch.
- Fintra is not trying to support every African payment rail on day one. It is trying to prove the ledger and orchestration model correctly with a single rail first.
