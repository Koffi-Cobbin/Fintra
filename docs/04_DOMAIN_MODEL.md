# 04 — Domain Model

Defines the core entities in Fintra and how they relate to each other.

## Entity list

- `Organization`
- `User`
- `Role`
- `FinancialAccount`
- `LedgerTransaction`
- `LedgerEntry`
- `Payment`
- `Payout`
- `Settlement`
- `Provider`
- `ExternalTransaction`
- `Rule`
- `Approval`
- `WebhookEvent`
- `ReconciliationRecord`
- `AuditEvent`

## The critical relationship

```
Payment
   │
   ├── ExternalTransaction
   │
   └── LedgerTransaction
              │
              └── LedgerEntries
                         │
                         └── FinancialAccount
```

**This separation is what allows Fintra to remain independent of MTN** (or any other provider). A `Payment` is a Fintra-domain concept: "the business wants to collect X from a customer." It has two children that never touch each other directly:

- An `ExternalTransaction`, which records provider-specific facts: MTN's reference ID, the raw callback payload, provider status codes. This is where provider vocabulary is allowed to leak in.
- A `LedgerTransaction`, which records Fintra-domain facts: which `FinancialAccount`s were debited and credited, by how much, and why. This is pure double-entry accounting and knows nothing about MTN.

If Fintra adds a second provider (a bank rail, say), `Payment` and `LedgerTransaction` do not change at all. Only a new `ExternalTransaction`-producing adapter is added. This is the same boundary described architecturally in `03_SYSTEM_ARCHITECTURE.md` and justified in `adr/003-provider-adapters.md`.

## Entity definitions

### Organization
The tenant boundary. Owns Users, FinancialAccounts, Payments, Payouts, and Rules. See `02_PRODUCT_REQUIREMENTS.md`.

### User / Role
A person who can authenticate against Fintra. A `Role` is the User's permission set *within a specific Organization* (a User can hold different roles in different Organizations). See `09_SECURITY_AND_COMPLIANCE.md` for the role list.

### FinancialAccount
A named, typed, currency-denominated virtual account belonging to an Organization. Its balance is never stored directly — it is always derived by summing posted `LedgerEntry` rows that reference it (see `05_LEDGER_SPECIFICATION.md`).

### LedgerTransaction / LedgerEntry
`LedgerTransaction` is the atomic unit of financial truth: a set of balanced debit/credit `LedgerEntry` rows that are posted together or not at all. See `05_LEDGER_SPECIFICATION.md` for the full specification.

### Payment
Represents a collection — an attempt to bring money into Fintra from a customer via a provider. Owns one `ExternalTransaction` and, upon success, exactly one `LedgerTransaction`.

### Payout
Represents money leaving Fintra to an external recipient (customer, supplier, employee). Follows an approval-gated state machine — see `06_PAYMENT_LIFECYCLE.md`.

### Settlement
Represents the provider's own batch settlement of funds to Fintra's bank/MoMo settlement account — the point where "money the provider says it owes us" becomes "money that has actually arrived." Used as an input to `ReconciliationRecord`s.

### Provider / ExternalTransaction
`Provider` identifies which payment rail (`MTN_MOMO`, later `BANK_X`, `CARD_Y`) a given `ExternalTransaction` belongs to. `ExternalTransaction` is the provider-fact record described above.

### Rule / Approval
`Rule` is a configurable piece of business logic — an allocation split, a transaction limit, a velocity limit — attached to an Organization. `Approval` is a record of a human (or automated) decision required before a `Rule`-gated action (typically a `Payout`) can proceed.

### WebhookEvent
An outbound notification Fintra sends to a business's registered endpoint when a financial event occurs. Persisted so delivery can be retried and audited independently of the event that triggered it.

### ReconciliationRecord
The output of comparing Fintra's internal ledger state against provider/settlement state for a given period or transaction set. Records matches, mismatches, and their resolution.

### AuditEvent
An immutable, append-only record of a significant action taken in the system — who did what, when, and to what resource. Written by every module (see `03_SYSTEM_ARCHITECTURE.md`), read by none of them in the transactional path.

## Entity relationship summary

```
Organization 1──* User (via Role)
Organization 1──* FinancialAccount
Organization 1──* Payment
Organization 1──* Payout
Organization 1──* Rule

Payment 1──1 ExternalTransaction
Payment 1──0..1 LedgerTransaction

Payout 1──1 ExternalTransaction
Payout 1──0..1 LedgerTransaction
Payout 1──* Approval

LedgerTransaction 1──* LedgerEntry
LedgerEntry *──1 FinancialAccount

Settlement 1──* ExternalTransaction
ReconciliationRecord *──* (LedgerTransaction, ExternalTransaction, Settlement)
```

## Open questions

- Should `Rule` be a generic, interpretable expression (more flexible, more risk) or a small closed set of parameterized rule types (safer, less flexible) in the MVP? Current lean: closed set — see `02_PRODUCT_REQUIREMENTS.md`'s allocation requirements, which are expressible without a general rules engine.
