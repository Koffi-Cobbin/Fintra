# 02 — Product Requirements

Defines what the first version (MVP) must actually do. This document is intentionally scoped tighter than the vision — it describes the smallest complete slice that proves the model end to end.

## Organizations

Every entity in Fintra is scoped to an **Organization** — the tenant boundary.

```
Organization
├── Users
├── Accounts
├── Payments
├── Payouts
└── Rules
```

Requirements:

- An Organization MUST be the top-level tenant boundary for authorization, billing, and data isolation.
- A User MUST belong to at least one Organization and MAY belong to more than one, with a distinct role per Organization (see `09_SECURITY_AND_COMPLIANCE.md` for RBAC roles).
- All financial resources (accounts, payments, payouts, rules) MUST be scoped to exactly one Organization; cross-organization references are not permitted.

## Virtual accounts

A business can create multiple named virtual accounts to represent different pools of money, for example:

- Operating
- Payroll
- Tax
- Reserve
- Suppliers
- Settlement

Requirements:

- An Organization MUST be able to create an arbitrary number of virtual `FinancialAccount`s, each with a name, type, and currency.
- A `FinancialAccount` MUST always have a balance that is fully derived from posted ledger entries — never a mutable counter.
- Account types in the MVP SHOULD include at minimum: `OPERATING`, `PAYROLL`, `TAX`, `RESERVE`, `SUPPLIERS`, `SETTLEMENT`. This list MUST be extensible without a schema migration (i.e., not a hard-coded enum with no escape hatch).

## Collections

A business can initiate a collection to receive money from a customer.

```
Customer
    ↓
Payment Request
    ↓
MoMo
    ↓
Fintra
    ↓
Merchant Account
```

Requirements:

- The API MUST allow an Organization to request money from a customer's mobile money wallet (a "collection").
- Every collection request MUST be idempotent (see `05_LEDGER_SPECIFICATION.md` and ADR-005).
- A successful collection MUST result in a balanced ledger transaction crediting the merchant's designated account(s).

## Payouts

```
Fintra
   ↓
Payout
   ↓
Provider
   ↓
Customer / Supplier / Employee
```

Requirements:

- The API MUST allow an Organization to initiate a payout from one of its virtual accounts to an external recipient.
- A payout MUST NOT be submitted to a provider until any required approval workflow has completed (see `06_PAYMENT_LIFECYCLE.md`).
- A payout MUST debit the source `FinancialAccount` only once a corresponding ledger transaction is posted — never optimistically before the provider confirms submission.

## Allocation

Businesses can define rules that automatically split incoming money across accounts. Example: GH₵1,000 received, split 70% Operating / 20% Reserve / 10% Tax.

```
GH₵1,000 received

70% → Operating
20% → Reserve
10% → Tax
```

Requirements:

- The system MUST support percentage-based allocation rules applied automatically to successful collections.
- Allocation MUST be expressed as a set of ledger entries generated atomically alongside the original collection's posting — not as a separate, later transfer that could fail independently and leave funds unallocated.
- Rounding remainders (percentages that don't divide evenly into integer minor units) MUST be deterministically assigned (e.g., to the first-listed destination account) so that the sum of allocated amounts always exactly equals the original amount.

## MVP acceptance criteria

The first complete, demonstrable flow through the system is:

```
Create organization
        ↓
Create financial accounts
        ↓
Initiate collection
        ↓
Receive provider response
        ↓
Post ledger transaction
        ↓
Allocate funds
        ↓
Create payout
        ↓
Receive payout status
        ↓
Reconcile
```

The MVP is considered complete when this entire flow can be executed:

1. Against the `FakePaymentProvider` in a local/CI environment with deterministic results (see `13_DEVELOPER_SETUP.md`).
2. Against the real MTN MoMo sandbox in a staging environment.
3. With full ledger correctness verified by the financial invariant tests described in `12_TESTING_STRATEGY.md`.

## Explicitly out of scope for MVP

- Multiple payment rails (banks, cards) — MTN MoMo only.
- Multi-currency ledgers (GHS only).
- Automated risk/fraud scoring.
- Self-serve dashboard billing.
- Embedded financial products (lending, savings yield).

These are deferred to later roadmap phases — see `15_IMPLEMENTATION_ROADMAP.md`.
