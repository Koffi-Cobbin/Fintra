# 15 — Implementation Roadmap

## Phase 0 — Foundation

Repository structure, module boundaries (`03_SYSTEM_ARCHITECTURE.md`), local developer environment (`13_DEVELOPER_SETUP.md`), CI/CD skeleton, and the `FakePaymentProvider`. No real money movement yet — this phase exists to make every subsequent phase buildable on solid footing.

## Phase 1 — Ledger

The double-entry ledger (`05_LEDGER_SPECIFICATION.md`): `LedgerTransaction`/`LedgerEntry` posting, balance derivation, the global invariant checks, and the financial invariant test suite (`12_TESTING_STRATEGY.md`). Nothing in later phases is trustworthy until this phase is solid — this is deliberately the first thing built, not the first thing integrated with MTN.

## Phase 2 — Payment domain

`Organization`, `User`/`Role`, `FinancialAccount`, `Payment`, `Payout` domain objects and their state machines (`06_PAYMENT_LIFECYCLE.md`), built and fully testable against the `FakePaymentProvider` — no external dependency required to prove this phase correct.

## Phase 3 — MTN integration

The real `providers/mtn` adapter (`08_MTN_MOMO_PROVIDER.md`): authentication, Collections, Disbursements, status queries, callback handling, error mapping. Exercised first against MTN's sandbox per the certification path in `17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md`.

## Phase 4 — Reconciliation

Settlement ingestion, `ReconciliationRecord` generation, and the mismatch-handling processes described in `14_OPERATIONS_RUNBOOK.md`. This phase is what turns "the ledger is internally consistent" into "the ledger matches reality."

## Phase 5 — Rules and automation

Allocation rules (`02_PRODUCT_REQUIREMENTS.md`), transaction/velocity limits, and the approval workflow (`09_SECURITY_AND_COMPLIANCE.md`, `06_PAYMENT_LIFECYCLE.md`'s `APPROVAL_REQUIRED` state).

## Phase 6 — Developer platform

The public-facing API surface polish (`07_API_SPECIFICATION.md`), webhook delivery infrastructure, API key management, and developer-facing documentation/dashboard — the point at which external businesses can realistically self-serve integrate.

## Phase 7 — Production readiness

Full security review, resolution of the regulatory architecture question (`09_SECURITY_AND_COMPLIANCE.md`), production infrastructure hardening (`10_INFRASTRUCTURE.md`), load testing, and completion of MTN production certification (`17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md`).

## Phase 8 — Multi-rail payments

A second payment rail (bank transfer, and/or cards) integrated behind the same `PaymentProvider` interface, proving out the provider-adapter architecture (ADR-003) beyond a single implementation.

## Phase 9 — Risk and financial intelligence

Automated risk/fraud signals, anomaly detection on transaction patterns, and richer financial reporting/analytics for businesses built on top of the now-mature ledger and reconciliation data.

## Phase 10 — Embedded financial products

Products built on top of the platform rather than being the platform itself — e.g., working capital/lending products, savings/yield features — enabled by the account and ledger abstractions established from Phase 1 onward.

## The actual first milestone

**The first meaningful milestone is therefore not "integrate MTN."**

It is:

> **Build a correct financial ledger and account abstraction that can subsequently connect to MTN.**

This ordering is deliberate and reflected in the phase numbering above: Phase 1 (Ledger) comes before Phase 3 (MTN integration), and Phase 2 (Payment domain) is built and fully tested against the `FakePaymentProvider` before any real provider dependency is introduced. A team that inverts this order — building against MTN's sandbox first and retrofitting ledger correctness afterward — is very likely to end up with a ledger that reflects "whatever MTN's sandbox happened to return" rather than a ledger that is correct by construction.
