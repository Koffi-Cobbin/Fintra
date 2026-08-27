# 14 — Operations Runbook

Defines what happens when things go wrong. This document is written for whoever is on call, under time pressure, and should not need to reason from first principles about ledger correctness in the middle of an incident.

## MTN outage

```
Detect outage
 ↓
Stop unsafe retries
 ↓
Keep unknown transactions pending
 ↓
Wait/query provider
 ↓
Reconcile
 ↓
Resume
```

1. **Detect outage** — via the provider error/timeout rate alerts described in `10_INFRASTRUCTURE.md`, or an explicit MTN status page/notification.
2. **Stop unsafe retries** — halt any automatic retry behavior for operations against MTN that are not confirmed idempotent-safe under outage conditions (e.g., pause background retry workers) rather than letting a naive retry loop hammer a struggling or recovering provider.
3. **Keep unknown transactions pending** — any `Payment`/`Payout` in an ambiguous state (per `06_PAYMENT_LIFECYCLE.md`'s timeout handling) stays in `PENDING`/`UNKNOWN`. **Do not** guess a terminal state to "unblock" the queue.
4. **Wait/query provider** — once MTN is reachable again, resolve ambiguous transactions via `GetTransaction` status queries (see `08_MTN_MOMO_PROVIDER.md`) rather than assuming success or failure.
5. **Reconcile** — cross-check resolved statuses against any settlement data received, per the reconciliation process this document also covers below.
6. **Resume** — re-enable normal retry/processing only once the backlog of ambiguous transactions has been resolved or explicitly triaged.

## Duplicate payout

```
Identify payout
 ↓
Check idempotency
 ↓
Check provider reference
 ↓
Check ledger
 ↓
Reconcile
 ↓
Escalate if necessary
```

1. **Identify payout** — the specific `Payout` record(s) suspected of being duplicated.
2. **Check idempotency** — was a distinct idempotency key used for each? If the same key was reused correctly, Fintra's idempotency guarantee (ADR-005) means only one financial effect should exist regardless of how many requests were sent — verify this held.
3. **Check provider reference** — do the suspected duplicate `Payout`s correspond to one or two distinct MTN transaction references? This distinguishes a Fintra-side duplicate from a provider-side duplicate.
4. **Check ledger** — how many `LedgerTransaction`s were actually posted? This is the ground truth for whether money actually moved twice, independent of how many API calls or provider requests were made.
5. **Reconcile** — if a genuine duplicate financial effect occurred, it is corrected via a reversal transaction (never a direct edit — see `05_LEDGER_SPECIFICATION.md` and `11_ENGINEERING_STANDARDS.md`).
6. **Escalate if necessary** — if funds have already left Fintra's control (confirmed disbursed by the provider) and cannot be reversed programmatically, escalate to whoever owns recipient-side recovery — this is no longer a purely technical problem.

## Ledger mismatch

If internal ledger state and external (provider/settlement) state disagree in a way that isn't explained by a normal in-flight transaction:

**Immediately stop affected financial workflows and preserve the evidence.**

- Halt further processing of the specific account(s)/transaction type(s) involved, to prevent the mismatch from compounding while it's being investigated.
- Preserve all relevant records (ledger entries, provider responses, `AuditEvent`s, raw callback payloads) exactly as they were found — do not "clean up" data before it's understood.

**Never "fix" the ledger by directly editing production records.** Every correction goes through a reversal or adjustment `LedgerTransaction`, fully attributable and auditable, per `05_LEDGER_SPECIFICATION.md`. A direct edit destroys the evidence needed to understand how the mismatch happened in the first place, and violates the immutability guarantee the entire system's auditability depends on.

## General incident principles

- **Prefer a stuck, ambiguous state over a wrong, confident one.** A transaction sitting in `PENDING` longer than expected is an operational inconvenience; a transaction incorrectly marked `SUCCESSFUL` or `FAILED` is a financial error that may already have downstream consequences by the time it's noticed.
- **Every manual intervention is itself an audited, ledger-visible action.** There is no "just this once, directly in the database" exception — see `11_ENGINEERING_STANDARDS.md`.
- **Escalation paths and specific on-call ownership** should be defined and kept current in the team's incident management tooling; this document defines the *shape* of the response, not the current roster.
