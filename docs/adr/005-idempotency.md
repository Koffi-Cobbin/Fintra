# ADR-005: Idempotency for All Money Movement

## Status
Accepted

## Context

Financial systems that talk to external providers over an unreliable network face an unavoidable ambiguity: a request can be sent, the network can fail before a response is received, and the caller cannot distinguish "the operation never happened" from "the operation happened, but the response was lost" (`06_PAYMENT_LIFECYCLE.md`'s timeout handling). Naive retry logic in this situation risks moving money twice. Equally, callers of the Fintra API face the same ambiguity when calling Fintra itself.

## Decision

Every money-moving operation in Fintra — both inbound (the public API, via `Idempotency-Key`, `07_API_SPECIFICATION.md`) and outbound (Fintra's calls to providers, via the `PaymentProvider` interface, `08_MTN_MOMO_PROVIDER.md`) — is idempotent by construction. A given idempotency key produces exactly one financial effect, regardless of how many times the operation is requested or retried, enforced at the database layer via a unique constraint checked within the same transaction that posts ledger entries (`05_LEDGER_SPECIFICATION.md`).

## Rationale

- **This is the direct, structural fix for the ambiguity described above** — rather than trying to make retries "safe" through careful, ad hoc reasoning about each call site, idempotency makes retries safe by construction, everywhere, uniformly.
- **Defense in depth**: idempotency is checked both at the API layer (rejecting a reused key with a different body) and re-verified at the ledger-posting layer (`03_SYSTEM_ARCHITECTURE.md`), so that a bug in one layer's enforcement doesn't produce a duplicate financial effect on its own.
- **It directly enables the "timeout is not failure" handling** in `06_PAYMENT_LIFECYCLE.md` — Fintra can safely re-query or even safely retry an ambiguous operation because idempotency guarantees the retry cannot double the effect, even if the original request actually succeeded.
- **It is also a security control**, not just a correctness one — it closes off a class of replay-based abuse against the payout endpoint in particular (`09_SECURITY_AND_COMPLIANCE.md`).

## Consequences

- Every new money-moving endpoint or provider interaction added to Fintra must be designed with idempotency from the start, not retrofitted — this is treated as a non-negotiable requirement in code review, on the same level as the "no floating point for money" rule (`11_ENGINEERING_STANDARDS.md`).
- Idempotency key retention windows must be long enough to cover realistic provider ambiguity windows (`07_API_SPECIFICATION.md`), which requires periodic review as real-world provider timeout/retry behavior is observed in staging and production.
