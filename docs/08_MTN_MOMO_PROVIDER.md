# 08 — MTN MoMo Provider

This document explains the first provider implementation. It should be read alongside `04_DOMAIN_MODEL.md` (the `Payment`/`ExternalTransaction`/`LedgerTransaction` separation) and ADR-003 (why providers are implemented as adapters behind a common interface).

## What MTN's platform actually offers

MTN's developer documentation describes two separate product surfaces: **Collections**, for receiving payments from a customer's MoMo wallet, and **Disbursements**, for sending funds out to a wallet. Its sandbox environment is set up around subscription keys, API users and API keys, and short-lived access tokens obtained from those credentials. Fintra's `providers/mtn` package MUST treat Collections and Disbursements as distinct sub-clients internally, even though Fintra exposes them to its own customers as a single unified concept (`Payment` for collections, `Payout` for disbursements — see `07_API_SPECIFICATION.md`).

Because subscription keys, API user/API key pairs, and access tokens are all provider-specific credential concepts, none of this vocabulary is allowed to leak past the `providers/mtn` boundary — see `04_DOMAIN_MODEL.md` for why that separation matters.

## Location in the codebase

```
internal/providers/mtn/
```

## Responsibilities

The MTN adapter is responsible for everything that is specific to MTN, and nothing that is specific to Fintra's own domain model:

- **Authentication** — obtaining and refreshing access tokens using MTN's API user/API key and subscription key credentials.
- **Token management** — caching tokens for their validity window, refreshing proactively before expiry, and handling forced re-authentication if a token is rejected.
- **Collections** — translating a Fintra collection request into MTN's Collections request-to-pay shape, and translating MTN's response/status back into Fintra's own vocabulary.
- **Disbursements** — the same translation, for payouts.
- **Transaction status** — actively querying MTN for the status of a specific transaction, used both for normal polling and for resolving the timeout/ambiguity handling described in `06_PAYMENT_LIFECYCLE.md`.
- **Callback processing** — receiving and validating MTN's asynchronous webhook callbacks, and converting them into the same internal events that a status poll would produce (so the rest of the system doesn't care which of the two resolved the ambiguity).
- **Error mapping** — translating MTN-specific error codes into Fintra's own stable error vocabulary (see `07_API_SPECIFICATION.md`'s error model), so that a caller of the Fintra API never sees an MTN error code directly.
- **Provider-specific retry behavior** — MTN-specific knowledge of what's safe to retry, and with what backoff, lives entirely here. The rest of Fintra only knows "this operation may be retried" or "this operation must not be retried," expressed through the common interface below.

## The provider interface

Conceptually:

```go
type PaymentProvider interface {
    Collect(...)
    Payout(...)
    GetTransaction(...)
    HandleWebhook(...)
}
```

**The rest of Fintra only talks to this interface.** No package outside `providers/mtn` imports MTN-specific types. This is what makes ADR-003's claim — that adding a second provider does not require changing `payments`, `payouts`, or `ledger` — actually true rather than aspirational.

### Interface method responsibilities

- `Collect(...)` — initiate a collection; returns an `ExternalTransaction` reference and initial status. Must be safe to call exactly once per Fintra-level idempotency key (the adapter is responsible for mapping this to whatever idempotency mechanism, if any, MTN itself offers, and for its own internal deduplication otherwise).
- `Payout(...)` — initiate a disbursement; same shape and idempotency requirements as `Collect`.
- `GetTransaction(...)` — actively query current status by the provider's own transaction reference. This is the method called to resolve timeout ambiguity per `06_PAYMENT_LIFECYCLE.md`.
- `HandleWebhook(...)` — validate and parse an inbound MTN callback into a normalized internal status event.

## Sandbox → production path

MTN's platform is not simply "get an API key and go" — provisioning follows a distinct sandbox → application → approval → production process, and MTN's own documentation notes that some APIs require formal agreements and country-specific requirements on top of the technical integration. The full process for moving through this — including Fintra's own sandbox layer sitting in front of MTN's — is defined separately in `17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md`; this document only covers the technical shape of the adapter itself.

## Testing without MTN

Because the rest of Fintra depends only on the `PaymentProvider` interface, a `FakePaymentProvider` implementing the same interface can be swapped in for local development and CI, per `13_DEVELOPER_SETUP.md`. Contract tests (see `12_TESTING_STRATEGY.md`) verify that `providers/mtn`'s real implementation and the fake honor the same interface guarantees (idempotency, status semantics, error mapping shape) so that "works against the fake" is a meaningful signal about "will work against MTN."

## Open questions

- Exact MTN error-code-to-Fintra-error-code mapping table — to be filled in against MTN's current API reference during implementation, since provider error codes are the most likely thing to drift from documentation over time.
- Whether Collections and Disbursements sandbox credentials are provisioned per-Organization or centrally by Fintra on behalf of all Organizations in the MVP — affects both this adapter and `09_SECURITY_AND_COMPLIANCE.md`.
