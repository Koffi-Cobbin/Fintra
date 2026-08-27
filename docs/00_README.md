# Fintra — Developer Documentation Pack

> Programmable financial infrastructure for African businesses

This is the entry point for the Fintra engineering team. It indexes every document in the pack and explains how the repository is organized.

## Repository layout

```
fintra/
│
├── docs/
│   ├── 00_README.md
│   ├── 01_PROJECT_VISION.md
│   ├── 02_PRODUCT_REQUIREMENTS.md
│   ├── 03_SYSTEM_ARCHITECTURE.md
│   ├── 04_DOMAIN_MODEL.md
│   ├── 05_LEDGER_SPECIFICATION.md
│   ├── 06_PAYMENT_LIFECYCLE.md
│   ├── 07_API_SPECIFICATION.md
│   ├── 08_MTN_MOMO_PROVIDER.md
│   ├── 09_SECURITY_AND_COMPLIANCE.md
│   ├── 10_INFRASTRUCTURE.md
│   ├── 11_ENGINEERING_STANDARDS.md
│   ├── 12_TESTING_STRATEGY.md
│   ├── 13_DEVELOPER_SETUP.md
│   ├── 14_OPERATIONS_RUNBOOK.md
│   ├── 15_IMPLEMENTATION_ROADMAP.md
│   ├── 16_FUTURE_ARCHITECTURE.md
│   ├── 17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md
│   │
│   └── adr/
│       ├── 001-postgresql-ledger.md
│       ├── 002-go-financial-core.md
│       ├── 003-provider-adapters.md
│       ├── 004-modular-monolith.md
│       └── 005-idempotency.md
│
├── backend/     # Go modular monolith (financial core, APIs, providers)
├── dashboard/   # Next.js + TypeScript customer-facing dashboard
├── admin/       # Django internal admin / ops console
└── infra/       # Terraform, Docker, CI/CD definitions
```

## How to use this pack

| If you want to... | Read... |
| --- | --- |
| Understand what Fintra is and why it exists | `01_PROJECT_VISION.md` |
| Know what the first version must do | `02_PRODUCT_REQUIREMENTS.md` |
| Understand the system's shape | `03_SYSTEM_ARCHITECTURE.md` |
| Understand the core entities | `04_DOMAIN_MODEL.md` |
| Understand how money is tracked | `05_LEDGER_SPECIFICATION.md` |
| Understand payment/payout state machines | `06_PAYMENT_LIFECYCLE.md` |
| Integrate with the Fintra API | `07_API_SPECIFICATION.md` |
| Understand the MTN MoMo integration | `08_MTN_MOMO_PROVIDER.md` |
| Understand auth, RBAC, and regulatory posture | `09_SECURITY_AND_COMPLIANCE.md` |
| Understand the deployed stack | `10_INFRASTRUCTURE.md` |
| Know how to write code for Fintra | `11_ENGINEERING_STANDARDS.md` |
| Know how financial code is tested | `12_TESTING_STRATEGY.md` |
| Run Fintra locally | `13_DEVELOPER_SETUP.md` |
| Respond to an incident | `14_OPERATIONS_RUNBOOK.md` |
| Understand delivery phasing | `15_IMPLEMENTATION_ROADMAP.md` |
| See where the architecture is heading | `16_FUTURE_ARCHITECTURE.md` |
| Move a provider integration to production | `17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md` |
| Understand why a major decision was made | `adr/` |

## Document conventions

- **MUST / SHOULD / MAY** follow RFC 2119 usage: MUST is a hard requirement, SHOULD is a strong default that can be deviated from with justification, MAY is optional.
- All monetary amounts in examples are expressed in **integer minor units** (pesewas for GHS) unless explicitly noted otherwise.
- Diagrams are kept as plain-text ASCII so they render identically in terminals, PRs, and static site generators.
- Every document that describes a subsystem includes an "Open Questions" section where relevant — these are deliberately left unresolved and tracked as engineering or compliance decisions.

## Ownership

Each document should have a named owner (a team or role) once the org grows beyond the founding engineers. Until then, all documents are jointly owned by the founding engineering team and MUST be kept in sync with the actual implementation — a documentation pack that drifts from reality is worse than no documentation pack.
