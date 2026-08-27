# 03 — System Architecture

This is one of the most important documents in the pack. It defines the shape of the system and the reasoning behind that shape — read `adr/004-modular-monolith.md` alongside this document for the "why."

## Initial architecture

We should **not** start with dozens of microservices. A financial system in its first year needs strong internal consistency (transactions that span "accounts," "ledger," and "payments" concepts) far more than it needs independent scaling of those concepts. Splitting too early trades away transactional simplicity for operational complexity we don't yet need.

Instead, Fintra starts as a single deployable service with strong internal module boundaries:

```
                 Fintra API
                     │
             ┌───────┴───────┐
             │               │
        Accounts         Payments
             │               │
             └───────┬───────┘
                     │
                Financial Core
                     │
          ┌──────────┼──────────┐
          │          │          │
       Ledger    Reconciliation Rules
          │          │          │
          └──────────┼──────────┘
                     │
                 Event Bus
                     │
              Provider Layer
                     │
              ┌──────┴──────┐
              │             │
           MTN MoMo       Banks
```

### Reading the diagram

- **Fintra API** is the only externally reachable surface. It never touches the database directly — it calls into domain modules.
- **Accounts** and **Payments** are the two primary domain modules exposed to the API layer. They orchestrate but do not themselves own ledger-posting logic.
- **Financial Core** is the boundary that everything financial passes through. It contains the **Ledger** (the source of truth), **Reconciliation** (comparing internal vs. external state), and **Rules** (allocation, limits, approvals).
- The **Event Bus** decouples the financial core from asynchronous consumers — webhook delivery, notifications, analytics — so that posting a ledger transaction never blocks on, or fails because of, a downstream consumer.
- The **Provider Layer** is the only part of the system that knows about a specific payment rail's API shape, auth mechanism, and quirks. Everything above it talks in Fintra's own vocabulary (see `08_MTN_MOMO_PROVIDER.md` and ADR-003).

## Initial implementation

A modular Go application, organized by domain module rather than by technical layer:

```
backend/
├── cmd/
└── internal/
    ├── accounts/
    ├── ledger/
    ├── payments/
    ├── payouts/
    ├── settlements/
    ├── reconciliation/
    ├── rules/
    ├── webhooks/
    ├── providers/
    │   └── mtn/
    └── audit/
```

### Module boundary rules

- Each package under `internal/` owns its own database tables and exposes a Go interface — other packages MUST NOT reach into another module's tables directly.
- `ledger` is the only package permitted to write rows that affect account balances. `payments`, `payouts`, and `rules` call into `ledger` to post transactions; none of them maintain their own notion of balance.
- `providers/mtn` implements a provider-agnostic interface (see `08_MTN_MOMO_PROVIDER.md`); no other package imports `providers/mtn` directly — they depend on the interface, not the implementation.
- `audit` is written to by every other module but read by none of them; it is an append-only sink, not a dependency.

This discipline is what makes the "later, individual modules can become independent services" statement below actually achievable, rather than aspirational.

## Later: extraction path

Later, individual modules can become independent services. Because module boundaries are enforced at the package level from day one (not introduced retroactively), extracting `ledger` or `reconciliation` into its own service later is a matter of replacing an in-process Go interface call with an RPC call — the module's internal logic and data ownership do not change. Candidates for first extraction, in likely order: `providers/mtn` (natural process boundary, different failure/retry profile), `reconciliation` (batch-oriented, different scaling shape), `ledger` (extracted last, once write volume genuinely requires it — see ADR-004 for the reasoning on why this is deliberately deferred).

## Cross-cutting concerns

- **Idempotency** is enforced at the API layer and re-verified at the ledger-posting layer (defense in depth) — see `05_LEDGER_SPECIFICATION.md` and ADR-005.
- **Observability** (structured logs, traces, metrics) is threaded through every module boundary via `request_id`, `trace_id`, and `organization_id` — see `11_ENGINEERING_STANDARDS.md`.
- **Every state-changing API call** MUST go through the Financial Core rather than mutating account or transaction state directly from the `accounts`/`payments` modules.
