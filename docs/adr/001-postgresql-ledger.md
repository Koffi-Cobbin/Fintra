# ADR-001: PostgreSQL as the Authoritative Ledger Store

## Status
Accepted

## Context

The ledger (`05_LEDGER_SPECIFICATION.md`) is the single source of truth for where money is in the system. It requires strong transactional guarantees: atomic multi-row writes (a `LedgerTransaction`'s entries are posted together or not at all), row-level locking to prevent lost updates under concurrent access, and unique constraints to enforce idempotency at the database layer as a last line of defense (`05_LEDGER_SPECIFICATION.md`, ADR-005).

Alternatives considered included a NoSQL document store (for flexible schema and easier horizontal write scaling) and an event-sourced log with a separate read-model store (for a strong audit trail by construction).

## Decision

PostgreSQL is the authoritative store for the ledger and all core domain data.

## Rationale

- **ACID transactions** are a direct requirement of the ledger's atomicity guarantee, not a nice-to-have. PostgreSQL provides this natively; most NoSQL stores require significant application-level work to approximate it, and that work is exactly the kind of "reimplementing what the database already does correctly" that increases the risk of a subtle ledger bug.
- **Row-level locking** (`SELECT ... FOR UPDATE`) is a well-understood, battle-tested mechanism for the concurrency control the ledger needs (`05_LEDGER_SPECIFICATION.md`'s concurrency rules).
- **Unique constraints** give idempotency enforcement a database-level guarantee that doesn't depend on application code getting a race condition right under load.
- **Maturity and operational familiarity** — PostgreSQL's failure modes, backup/replication story, and tooling are extremely well understood, which matters for a system where "we're not sure how the database behaves under this failure" is not an acceptable answer.
- An event-sourced approach was considered attractive for audit-trail-by-construction, but was judged to add architectural complexity (a separate read model, eventual consistency between write and read sides) that isn't necessary given that `LedgerEntry` immutability and `AuditEvent` already provide the audit guarantees needed (`04_DOMAIN_MODEL.md`), without the added complexity.

## Consequences

- Vertical scaling and read-replica strategies must be planned for as ledger write volume grows; this is an accepted, deferred cost in exchange for transactional simplicity today (see `03_SYSTEM_ARCHITECTURE.md`'s note on `ledger` being the last module extracted into its own service, if ever).
- All schema migrations must follow the backward-compatible expand/contract pattern described in `10_INFRASTRUCTURE.md` to support rolling deploys.
