# ADR-002: Go for the Financial Core

## Status
Accepted

## Context

The financial core (`ledger`, `payments`, `payouts`, `reconciliation`, `rules` — see `03_SYSTEM_ARCHITECTURE.md`) needs a language that supports strict typing (to catch a class of bugs, like an accidental float/int mismatch on a monetary field, at compile time — see `11_ENGINEERING_STANDARDS.md`), predictable performance without unpredictable GC pauses affecting latency-sensitive payment flows, and straightforward concurrency primitives for the locking and coordination the ledger requires.

Alternatives considered included Node.js/TypeScript (team familiarity, fast iteration) and Java/Kotlin (mature financial-industry tooling, strong typing).

## Decision

Go is the language for the financial core (`backend/`).

## Rationale

- **Static typing with explicit error handling** fits the "financial logic must be explicit" principle in `11_ENGINEERING_STANDARDS.md` — Go's lack of exceptions forces every error path (including a failed provider call or a failed ledger post) to be handled or explicitly propagated, rather than silently swallowed.
- **Simple, predictable concurrency** (goroutines, channels) maps well onto the kind of coordination the ledger and provider layer need (concurrent request handling, controlled retry/backoff logic) without the complexity of, say, reactive stream abstractions.
- **Performance characteristics** (low memory overhead, fast startup, predictable latency) are well suited to a stateless API layer that needs to scale horizontally (`10_INFRASTRUCTURE.md`).
- **A single, opinionated toolchain** (formatting, module system, testing) reduces the number of "how should we do this" decisions the team needs to make repeatedly, which matters for a small team building a system where consistency directly supports correctness review (`11_ENGINEERING_STANDARDS.md`).
- Java/Kotlin's financial-industry tooling maturity was acknowledged as a genuine advantage but was judged not to outweigh Go's simplicity for a team building a modular monolith (ADR-004) from scratch, without pre-existing JVM infrastructure.

## Consequences

- Dashboard (Next.js/TypeScript) and Admin (Django/Python) remain in different languages from the core — this is accepted; those surfaces are not part of the financial core's correctness-critical path in the same way, and each is well suited to its own ecosystem's tooling.
- The team must maintain Go expertise as a core competency; this is treated as a deliberate investment given the language's centrality to the system's most important component.
