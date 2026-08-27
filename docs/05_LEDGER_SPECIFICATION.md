# 05 — Ledger Specification

This is the financial heart of Fintra. If everything else in this pack is wrong, this document must still be right — the ledger is the one component the entire system's correctness depends on. See `adr/001-postgresql-ledger.md` for why PostgreSQL is the authoritative store.

## The central invariant

```
SUM(DEBITS) = SUM(CREDITS)
```

**Every posted transaction must balance.** This is not a business rule that can be relaxed under pressure — it is enforced structurally (a `LedgerTransaction` cannot be posted unless its entries balance) and verified continuously (see the financial invariant tests in `12_TESTING_STRATEGY.md`).

## Worked example

Customer pays GH₵1,000, split between the merchant, the platform, and tax reserve:

```
DEBIT
Settlement Clearing      1,000

CREDIT
Merchant Operating         800
Platform Revenue           150
Tax Reserve                  50
```

Reading this: money arrives from the outside world into a `Settlement Clearing` account (debit), and is simultaneously distributed across three internal accounts (credits). The sum of credits (800 + 150 + 50 = 1,000) exactly equals the debit. This single `LedgerTransaction` — containing four `LedgerEntry` rows — is posted atomically per the allocation requirements in `02_PRODUCT_REQUIREMENTS.md`.

## Rules

- **Posted ledger entries are immutable.** Once a `LedgerTransaction` is posted, none of its `LedgerEntry` rows are ever updated or deleted.
- **Corrections use reversal transactions.** To undo a posted transaction, post a new transaction with debits and credits swapped relative to the original. The history of "what happened and then what corrected it" is preserved rather than erased.
- **Money is represented using integer minor units.** GHS amounts are stored as integer pesewas (1 GHS = 100 pesewas). Floating point is never used for money — see `11_ENGINEERING_STANDARDS.md`.
- **Every transaction is atomic.** All entries in a `LedgerTransaction` are posted within a single database transaction; partial posting is not possible.
- **Every money-moving request is idempotent.** A retried request (same idempotency key) produces the same result exactly once, never a duplicate financial effect — see ADR-005.
- **Ledger state must be auditable.** Every posted transaction records who/what initiated it, when, and why (linked `AuditEvent`), sufficient to answer "why does this account have this balance" without guesswork.

## Account types

The ledger distinguishes between account types that represent different roles money plays as it moves through the system:

| Type | Purpose |
| --- | --- |
| `CLEARING` | Transient holding accounts representing money in transit from/to a provider (e.g., `Settlement Clearing`) |
| `MERCHANT` | Business-owned virtual accounts (Operating, Payroll, Tax, Reserve, Suppliers) |
| `REVENUE` | Fintra's own fee/revenue accounts |
| `SUSPENSE` | Accounts that hold entries pending investigation (e.g., unmatched reconciliation items) |

## Transaction types

Each `LedgerTransaction` carries a `type` describing why it was posted: `COLLECTION`, `PAYOUT`, `ALLOCATION`, `TRANSFER`, `REVERSAL`, `ADJUSTMENT`, `FEE`. The type drives which accounts are structurally valid participants and informs reconciliation matching logic.

## Entry types

Each `LedgerEntry` is either `DEBIT` or `CREDIT`. Sign convention follows standard double-entry accounting: for asset-like accounts (clearing, merchant balances), a debit increases the balance shown to the business and a credit decreases it, mirrored appropriately for liability/revenue-side accounts. This convention MUST be documented and applied consistently per account type — inconsistent sign handling is one of the most common sources of ledger bugs.

## Balance calculation

- **Balance** for a `FinancialAccount` is always derived, never stored as a mutable field: `SUM(credits) - SUM(debits)` (or the inverse, per the account's sign convention) over all posted `LedgerEntry` rows referencing it.
- **Available balance** = posted balance minus the sum of active `Holds`. This is the number shown to a business as "what you can spend right now."
- **Holds** represent reserved-but-not-yet-posted amounts (e.g., a payout that has passed approval and is in flight to the provider, but not yet confirmed). A hold is released either into a posted debit (on success) or removed entirely (on failure/timeout resolution).
- **Pending transactions** are `LedgerTransaction`s that have been created but not yet posted — they do not affect balance until posted. This state exists to support the "provider timeout ≠ failure" handling described in `06_PAYMENT_LIFECYCLE.md`.

## Reversals and adjustments

- A **reversal** is a new `LedgerTransaction` of type `REVERSAL` whose entries are the mirror image of the transaction being reversed, linked to it by reference. Net effect of original + reversal = zero, verified by the invariant tests in `12_TESTING_STRATEGY.md`.
- An **adjustment** is a manually-initiated `LedgerTransaction` of type `ADJUSTMENT`, used only for resolving reconciliation discrepancies through the process defined in `14_OPERATIONS_RUNBOOK.md` — never as a substitute for editing a posted entry.

## Concurrency and database locking

- Balance-affecting operations on a given `FinancialAccount` MUST take a row-level lock (`SELECT ... FOR UPDATE` on the account row, or equivalent) for the duration of the transaction that posts new entries against it, to prevent lost updates under concurrent requests.
- Lock ordering MUST be consistent (e.g., always lock accounts in ascending ID order within a multi-account transaction) to avoid deadlocks when a single `LedgerTransaction` touches multiple accounts.
- Idempotency keys MUST be checked and reserved (inserted with a unique constraint) inside the same database transaction that would post the resulting ledger entries, so that a concurrent duplicate request cannot race past the check (see ADR-005).

## Ledger invariants (continuously verified)

1. For every posted `LedgerTransaction`: `SUM(debit entries) == SUM(credit entries)`.
2. For every `(original, reversal)` pair: net effect across both transactions is zero.
3. For every idempotency key: exactly one financial effect is ever produced, regardless of retry count.
4. `SUM(all posted debit entries) == SUM(all posted credit entries)` across the entire ledger, at all times — the global balance check.

These invariants are not just documentation — they are executable tests, described in `12_TESTING_STRATEGY.md`, that MUST pass in CI before any change touching the `ledger` module is merged.
