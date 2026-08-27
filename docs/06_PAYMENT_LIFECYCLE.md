# 06 — Payment Lifecycle

Defines all financial state machines in Fintra. Every state transition described here MUST be represented as an explicit, persisted state (not inferred from other fields), and every transition MUST be recorded as an `AuditEvent`.

## Collection

```
CREATED
   ↓
PENDING
   ↓
PROCESSING
   ↓
SUCCESSFUL
```

- `CREATED` — the `Payment` record exists in Fintra; nothing has been sent to a provider yet.
- `PENDING` — the collection request has been submitted to the provider and is awaiting acceptance.
- `PROCESSING` — the provider has accepted the request and is executing it against the customer's wallet (e.g., waiting on customer PIN entry for MoMo).
- `SUCCESSFUL` — the provider has confirmed funds were collected. A `LedgerTransaction` is posted crediting the merchant's account(s) as part of the same operation that marks the `Payment` successful.

**Failure:**

```
PENDING → FAILED
```

A collection can also fail directly from `PENDING` (e.g., invalid customer number, insufficient funds, customer declined). A `FAILED` collection posts no `LedgerTransaction`.

**Reversal:**

```
SUCCESSFUL
     ↓
REVERSAL_PENDING
     ↓
REVERSED
```

A successful collection can later be reversed (e.g., chargeback, merchant-initiated refund). `REVERSAL_PENDING` exists because the reversal itself may require provider round-tripping before it's confirmed; `REVERSED` posts a `LedgerTransaction` of type `REVERSAL` per `05_LEDGER_SPECIFICATION.md`.

## Payout

```
CREATED
   ↓
APPROVAL_REQUIRED
   ↓
APPROVED
   ↓
SUBMITTED
   ↓
PROCESSING
   ↓
SUCCESSFUL
```

- `CREATED` — the `Payout` exists; not yet evaluated against approval rules.
- `APPROVAL_REQUIRED` — the `Payout` matched a `Rule` requiring one or more `Approval`s (e.g., amount above a threshold) before it can proceed. See `09_SECURITY_AND_COMPLIANCE.md`.
- `APPROVED` — all required approvals have been recorded. A **hold** is placed on the source `FinancialAccount` at this point (see `05_LEDGER_SPECIFICATION.md`) so the funds cannot be double-spent by another concurrent payout.
- `SUBMITTED` — the payout request has been sent to the provider.
- `PROCESSING` — the provider has accepted and is executing the disbursement.
- `SUCCESSFUL` — the provider has confirmed the funds were disbursed. The hold is released and converted into a posted debit `LedgerTransaction`.

A `Payout` that does not require approval (below any configured threshold) MAY move directly from `CREATED` to `APPROVED`, skipping `APPROVAL_REQUIRED` — the state machine still passes through `APPROVED` so downstream logic (hold placement) has a single consistent trigger point.

Payouts also have a `FAILED` terminal state, reachable from `SUBMITTED` or `PROCESSING` if the provider rejects or cannot complete the disbursement; the hold is released without becoming a posted debit.

## Critical rule: timeouts are not failures

**A provider timeout does not mean a transaction failed.**

```
Request
  ↓
Timeout
  ↓
UNKNOWN / PENDING
  ↓
Provider status query
       OR
Provider callback
```

If a request to a provider times out, Fintra has no evidence that the operation did *not* happen on the provider's side — only that it didn't get a response in time. Treating a timeout as a failure and retrying blindly can result in the same money movement happening twice.

**This prevents accidental double payments.** The required handling is:

1. On timeout, the `Payment` or `Payout` moves to (or remains in) `PENDING`/an explicit `UNKNOWN` sub-state — never directly to `FAILED` or `SUCCESSFUL`.
2. Fintra actively queries the provider's transaction status endpoint to resolve ambiguity, rather than waiting passively.
3. If a provider callback arrives independently, it is treated as authoritative and reconciled against any in-flight status query.
4. Only once the provider's authoritative status is known does the `Payment`/`Payout` transition to a terminal state (`SUCCESSFUL`, `FAILED`, or escalated per `14_OPERATIONS_RUNBOOK.md` if the provider itself cannot resolve the ambiguity within a bounded time).
5. Re-submission of the same logical request during this ambiguous window MUST be blocked by the idempotency mechanism (ADR-005) — the client-facing idempotency key does not change just because Fintra's internal state is uncertain.

## State machine implementation notes

- State transitions MUST be enforced by explicit code (a transition table or equivalent), not left to callers to "just set the right status." An illegal transition (e.g., `FAILED → SUCCESSFUL`) MUST be rejected at the domain layer.
- Every transition MUST be persisted with a timestamp, enabling accurate lifecycle timing analysis (e.g., "how long do payouts typically sit in `APPROVAL_REQUIRED`?") for operational tuning.
- Terminal states (`SUCCESSFUL`, `FAILED`, `REVERSED`) are exactly that — terminal. Any further change requires a new, separate transaction (a reversal or adjustment), never a mutation of the terminal record.
