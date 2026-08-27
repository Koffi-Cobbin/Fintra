# 09 — Security & Compliance

## Authentication

Fintra supports multiple authentication mechanisms depending on the caller:

- **API Key** — the primary mechanism for server-to-server integration by businesses. Scoped to an Organization, revocable, never returned in plaintext after initial creation.
- **OAuth / service credentials** — for machine-to-machine access where a business needs scoped, delegated credentials (e.g., a business's own backend acting on behalf of a specific integration) rather than a single long-lived API key.
- **JWT / session authentication** — for human users of the dashboard and admin console, short-lived tokens issued after login, refreshed via a standard refresh-token flow.

All authentication mechanisms MUST resolve to a specific `(User or service identity, Organization, Role)` triple before any request reaches a domain module — there is no anonymous or organization-less authenticated state in Fintra.

## Authorization

Fintra uses **organization-scoped role-based access control (RBAC)**. A User's permissions are always evaluated relative to a specific Organization — the same User can be `ADMIN` in one Organization and `VIEWER` in another.

Roles:

- `OWNER` — full control, including billing and the ability to remove other Owners/Admins.
- `ADMIN` — full operational control (accounts, rules, users) short of billing/ownership transfer.
- `FINANCE` — can view all financial data and initiate payouts, subject to approval rules.
- `OPERATOR` — day-to-day operational access (initiating collections, viewing transactions) without payout initiation rights.
- `APPROVER` — can approve payouts flagged as `APPROVAL_REQUIRED` (see `06_PAYMENT_LIFECYCLE.md`); does not necessarily have broader operational access.
- `VIEWER` — read-only access to financial data.

Requirements:

- Every API endpoint MUST declare the minimum role required, and this MUST be enforced centrally (not re-implemented ad hoc per handler).
- A `Payout` requiring approval MUST NOT be approvable by the same User who created it, when the amount exceeds a configurable threshold — a maker-checker control, not just a role check.

## Financial controls

- **Transaction limits** — per-transaction maximum amounts, configurable per Organization and per account type.
- **Velocity limits** — maximum cumulative amount or count over a rolling window (e.g., per day), to bound exposure from a compromised credential or runaway automation.
- **Payout approvals** — see `06_PAYMENT_LIFECYCLE.md`'s `APPROVAL_REQUIRED` state; thresholds and required approver count are configurable `Rule`s per Organization.
- **Account suspension** — an Organization or a specific `FinancialAccount` can be suspended, immediately blocking new money-moving operations while leaving read access and existing in-flight operations to resolve to a terminal state.
- **Idempotency** — see `05_LEDGER_SPECIFICATION.md` and ADR-005; a security control as much as a correctness one, since it closes off a class of replay-based abuse.
- **Audit logs** — every authentication event, authorization decision (particularly denials), and financial state change produces an `AuditEvent` (see `04_DOMAIN_MODEL.md`), retained independently of the operational data it describes.

## Regulatory architecture

This is one of the most important open questions in the entire documentation pack, and it is deliberately not answered here because it is not an engineering decision:

> **Is a Fintra virtual account merely an internal ledger abstraction, or does Fintra actually hold/control customer funds?**

That distinction has major regulatory consequences — it determines whether Fintra needs a payments/e-money license in each market it operates in, whether customer funds need to be held in a segregated/safeguarded account at a licensed institution, and what disclosures and protections apply to businesses using Fintra.

Therefore, the production architecture must explicitly establish, before launch and not retroactively:

- **Who owns the money?** — legally, at each point in the flow (customer → clearing → merchant virtual account → payout).
- **Who holds the money?** — which regulated entity's bank/MoMo account the funds physically sit in at each point.
- **Who settles the money?** — which entity is party to settlement with MTN (and later, banks/card networks).
- **Who controls the account?** — who has the legal and technical ability to move funds out of the account(s) money actually sits in.
- **What licence is required?** — in each jurisdiction Fintra operates in, given the answers above.

**This must be resolved before production launch.** No amount of engineering correctness in the ledger substitutes for regulatory clarity — a perfectly balanced ledger sitting on top of an unlicensed money-holding arrangement is still a compliance failure. This question should be tracked as a standalone workstream with legal/compliance ownership, not folded into engineering sprints.

## Data protection

- Customer MSISDNs and any personally identifiable information collected as part of collections/payouts MUST be encrypted at rest and access-logged.
- Provider credentials (MTN API keys, subscription keys, access tokens — see `08_MTN_MOMO_PROVIDER.md`) MUST be stored in a secrets manager, never in source control or plain configuration files (see `11_ENGINEERING_STANDARDS.md`).
