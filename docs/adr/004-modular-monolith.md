# ADR-004: Modular Monolith Before Microservices

## Status
Accepted

## Context

Fintra's financial core has strong internal consistency requirements — posting a `LedgerTransaction` that spans account, payment, and ledger concepts benefits enormously from being a single atomic database transaction (`05_LEDGER_SPECIFICATION.md`). A microservices architecture split along those same lines from day one would turn many of these atomic operations into distributed transactions or sagas, trading a solved problem (database transactions) for a much harder one (distributed consistency), before the system has the scale that would justify the trade.

## Decision

Fintra starts as a single deployable Go application (`backend/`) with strong internal module boundaries enforced at the package level (`03_SYSTEM_ARCHITECTURE.md`), not as a set of independently deployed microservices.

## Rationale

- **Correctness first.** In a financial system, the cost of a distributed-consistency bug (money that's "in between" two services' inconsistent views of the world) is far higher than the cost of a monolith's operational limitations (coarser deployment granularity, shared scaling).
- **Enforced module boundaries make future extraction cheap.** Because each package under `internal/` owns its own tables and exposes only a Go interface to other packages (`03_SYSTEM_ARCHITECTURE.md`), extracting a module into its own service later is a matter of replacing an in-process interface call with an RPC call — not a redesign. This is what makes "modular monolith" a deliberate staging decision rather than technical debt.
- **Operational simplicity for a small team.** A single deployable is far easier to reason about, deploy, and debug than a distributed system, and the team's size and the system's maturity in the MVP/early phases don't yet justify the operational overhead microservices bring.
- **The likely extraction order is already anticipated** (`03_SYSTEM_ARCHITECTURE.md`): `providers/mtn` first (natural process boundary, different failure profile), `reconciliation` next (batch-oriented, different scaling shape), and `ledger` last, if ever — extracted only once write volume genuinely requires it, not preemptively.

## Consequences

- Module boundary discipline (`internal/` package rules in `03_SYSTEM_ARCHITECTURE.md`) is not optional or aspirational — violating it (e.g., one module reaching into another's database tables directly) directly undermines the premise this ADR depends on, and must be caught in code review.
- The team must resist the temptation to prematurely extract services for reasons of perceived architectural purity rather than actual, measured scaling need.
