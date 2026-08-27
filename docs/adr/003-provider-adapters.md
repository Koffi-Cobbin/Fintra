# ADR-003: Provider Adapter Architecture

## Status
Accepted

## Context

Fintra's stated long-term vision (`01_PROJECT_VISION.md`, `16_FUTURE_ARCHITECTURE.md`) is to support multiple payment rails — MTN MoMo first, then banks and cards. The MVP (`02_PRODUCT_REQUIREMENTS.md`) integrates only MTN MoMo, but the architecture must not make adding a second provider expensive or risky.

The core risk being designed against: provider-specific vocabulary and quirks (MTN's Collections/Disbursements split, its subscription-key/API-user auth model, its specific error codes) leaking into Fintra's own domain model, such that adding a second provider requires touching `payments`, `payouts`, `ledger`, or the public API.

## Decision

Every payment provider is implemented as an adapter behind a single common `PaymentProvider` interface (`Collect`, `Payout`, `GetTransaction`, `HandleWebhook` — see `08_MTN_MOMO_PROVIDER.md`). No code outside a given provider's own package (e.g., `internal/providers/mtn/`) is permitted to depend on that provider's specific types or vocabulary. The domain separation between `Payment`/`ExternalTransaction` (provider-facing) and `LedgerTransaction` (Fintra-domain) described in `04_DOMAIN_MODEL.md` is the data-model expression of this same decision.

## Rationale

- **Isolating provider-specific detail** to a single package is what makes ADR-002's language choice and ADR-004's modular-monolith structure sustainable as more providers are added — the "expensive" parts of adding a provider (auth, error mapping, retry semantics) are contained, not spread across the codebase.
- **Testability**: a `FakePaymentProvider` implementing the same interface enables the entire financial core to be developed and tested without any real provider dependency (`13_DEVELOPER_SETUP.md`), and contract tests ensure the fake and real adapters honor the same guarantees (`12_TESTING_STRATEGY.md`).
- **Directly supports the future architecture's Payment Router** (`16_FUTURE_ARCHITECTURE.md`), which by construction requires providers to be swappable/routable behind a common interface.

## Consequences

- The `PaymentProvider` interface must be designed to accommodate providers with meaningfully different capabilities (e.g., a card network's different failure/retry semantics compared to MoMo) without becoming either too generic to be useful or requiring frequent breaking changes as new providers are added — this is an ongoing design tension, not a one-time decision.
- Provider-specific edge cases that don't fit the common interface cleanly must be resolved by extending the interface thoughtfully (affecting all providers) rather than by adding provider-specific escape hatches into calling code — the latter is exactly the leak this ADR exists to prevent.
