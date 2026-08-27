# 11 — Engineering Standards

Defines how developers should write Fintra. These are not stylistic preferences — each rule exists because violating it has a specific, plausible failure mode in a financial system.

## Financial logic must be explicit

Avoid hiding important accounting behavior behind excessive abstractions. A reviewer reading a diff that posts a `LedgerTransaction` should be able to see, in the diff itself or one hop away, exactly which accounts are debited and credited and why. Generic "framework magic" that computes ledger entries implicitly from unrelated configuration makes correctness reviews (and incident response) far harder than the abstraction is worth.

## No floating point

Never use `float64` (or any floating-point type) for monetary amounts, anywhere — request payloads, database columns, in-memory computation, logging. Floating point cannot represent many decimal fractions exactly, and even small representation errors are unacceptable when `SUM(DEBITS) = SUM(CREDITS)` is a hard invariant (see `05_LEDGER_SPECIFICATION.md`).

Use **integer minor units** (e.g., pesewas for GHS) for storage and arithmetic. If a computation genuinely requires fractional precision beyond minor units (e.g., percentage allocation math before rounding to the nearest minor unit), use a controlled decimal implementation with explicit, tested rounding rules — never an implicit float conversion.

## No mutation of posted ledger entries

Once a `LedgerEntry` is posted, it is never updated or deleted, by any code path, for any reason — including "fixing" incorrect data. Use compensating transactions (reversals/adjustments, per `05_LEDGER_SPECIFICATION.md`) instead. This rule has no exceptions; a one-off script to "just fix this one row" in production is exactly the failure mode this rule exists to prevent, and is covered further in `14_OPERATIONS_RUNBOOK.md`.

## No secrets in source code

Provider credentials, database credentials, signing keys, and any other secret MUST NOT appear in source control, in container images, or in plain environment files checked into a repository. Use:

- A **Secrets Manager** for anything long-lived and sensitive (provider API keys, database passwords, webhook signing secrets).
- **Environment configuration** injected at deploy time for environment-specific but non-secret values.

Code reviews MUST reject any diff that introduces a literal secret, even in a test fixture or a "temporary" debug log statement.

## Structured logging

Every significant operation should expose, as structured (not free-text) log fields:

- `request_id` — unique per inbound request, used to correlate all log lines produced while handling it.
- `trace_id` — the OpenTelemetry trace identifier, correlating logs with distributed traces across module and service boundaries (see `10_INFRASTRUCTURE.md`).
- `organization_id` — which Organization the operation is scoped to, required for any log line touching tenant data.
- `resource_id` — the specific `Payment`, `Payout`, `LedgerTransaction`, etc., being acted on, where applicable.

Log lines that touch money MUST include enough structured context to reconstruct "what happened to this specific transaction" without needing to correlate against application code — the log itself, combined with the `AuditEvent` trail, should be sufficient for incident response (see `14_OPERATIONS_RUNBOOK.md`).

## Additional standards

- **Module boundaries are enforced, not advisory.** Per `03_SYSTEM_ARCHITECTURE.md`, a package under `internal/` MUST NOT read or write another module's database tables directly.
- **All money-moving operations are idempotent by construction**, not by convention — see ADR-005 and `05_LEDGER_SPECIFICATION.md`.
- **Code that touches the `ledger` package requires review from someone with ledger domain context**, regardless of how small the change appears; the invariant tests in `12_TESTING_STRATEGY.md` are necessary but not sufficient — they don't catch every subtle domain error a human reviewer would.
- **Errors are handled explicitly.** Go's `error` returns are checked and either handled meaningfully or propagated with context (`fmt.Errorf("...: %w", err)`) — never silently discarded, especially in any code path that determines whether a financial operation succeeded.
