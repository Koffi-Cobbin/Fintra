# 12 — Testing Strategy

Testing gets special treatment in Fintra because **financial errors are fundamentally different from ordinary application bugs**. A UI bug produces an annoyed user; a ledger bug produces money that is wrong, and by the time it's noticed it may already have been paid out, reported to a business as their balance, or used as the basis for a tax calculation. The testing strategy below reflects that asymmetry.

## Unit tests

Test, at minimum:

- Ledger balancing
- Allocation
- State transitions (see `06_PAYMENT_LIFECYCLE.md`)
- Idempotency
- Reversals
- Provider mappings (error codes, status translation — see `08_MTN_MOMO_PROVIDER.md`)
- Reconciliation matching logic

### Financial invariant tests

These are not ordinary unit tests — they are properties that MUST hold across *any* generated scenario, not just hand-picked examples, and SHOULD be implemented as property-based tests where the tooling supports it:

- **For every posted transaction:** `debits == credits`.
- **For every reversal:** `net effect == 0` (original transaction + its reversal sums to zero across every affected account).
- **For duplicate requests:** `one request → one financial effect`, regardless of how many times the same idempotency key is retried, concurrently or sequentially.

These invariant tests MUST run in CI on every change to the `ledger`, `payments`, `payouts`, or `rules` packages, and a failure here MUST block merge — no exceptions, no "we'll fix it in a follow-up."

## Integration tests

Use a **real PostgreSQL** instance (not a mock or an in-memory substitute) — locking behavior, constraint enforcement, and transaction isolation are exactly the properties most likely to differ between a real database and a fake one, and are exactly the properties the ledger depends on.

Test:

- Transactions (multi-statement atomicity, rollback behavior)
- Locking (row-level locks under concurrent access — see `05_LEDGER_SPECIFICATION.md`)
- Constraints (unique constraints backing idempotency keys, foreign key integrity)
- Migrations (forward migration correctness, and that migrations are safe to run against production-shaped data)
- Concurrent operations (two requests racing to post against the same account, same idempotency key, or same approval)

## Failure tests

A financial system's correctness is defined as much by how it behaves when things go wrong as by how it behaves in the happy path. Simulate, deliberately and regularly:

- **MTN outage** — provider unreachable entirely; verify the system enters the safe holding pattern described in `14_OPERATIONS_RUNBOOK.md` rather than failing open or closed incorrectly.
- **Network timeout** — verify the `PENDING`/`UNKNOWN` handling in `06_PAYMENT_LIFECYCLE.md`, including that no duplicate submission occurs on retry.
- **Duplicate webhook** — verify webhook processing is idempotent by `event_id`, and that a replayed callback produces no additional ledger effect.
- **Database failure** — verify in-flight operations fail safely (no partial ledger writes) and recover correctly once the database is available again.
- **Worker restart** — verify no in-flight operation is lost or double-processed when a background worker (e.g., a webhook delivery or reconciliation worker) restarts mid-operation.
- **Event-bus outage** — verify that Kafka/Redpanda being unavailable delays webhook delivery and downstream consumers without blocking or corrupting ledger posting itself (per the decoupling described in `03_SYSTEM_ARCHITECTURE.md`).
- **Delayed provider callback** — verify a callback arriving long after a status query already resolved the transaction is handled idempotently and doesn't reopen a terminal state.

## Test environment notes

- The `FakePaymentProvider` (see `13_DEVELOPER_SETUP.md`) is the primary tool for exercising failure tests deterministically and without depending on MTN's sandbox availability or cooperation.
- Contract tests verify that `providers/mtn`'s real implementation and `FakePaymentProvider` honor the same `PaymentProvider` interface guarantees, so failure tests written against the fake remain meaningful signal about real-provider behavior (see `08_MTN_MOMO_PROVIDER.md`).
- Staging tests against MTN's actual sandbox (see `10_INFRASTRUCTURE.md` and `17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md`) are a required, separate layer — passing against the fake is necessary but not sufficient for provider-facing confidence.

## What "well tested" means for a Fintra change

A change to core financial logic is not considered adequately tested until it has: a unit test for the specific behavior changed, an invariant test confirming the ledger properties above still hold, and — if it touches provider interaction or concurrency — an integration or failure test covering the relevant failure mode. Test coverage percentage is not the metric that matters here; invariant and failure-mode coverage is.
