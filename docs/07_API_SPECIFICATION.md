# 07 — API Specification

The external Fintra API. This is the only interface businesses integrate against — **the developer using Fintra should not need to know that MTN is underneath**, per the domain separation described in `04_DOMAIN_MODEL.md`.

## Conventions

- Base path: `/api/v1`
- All request/response bodies are JSON.
- All monetary amounts in requests/responses are integers in minor units (see `05_LEDGER_SPECIFICATION.md`), with a separate `currency` field (ISO 4217, e.g., `"GHS"`).
- All authenticated requests carry an API key or bearer token (see `09_SECURITY_AND_COMPLIANCE.md`).
- All requests that move money MUST include an `Idempotency-Key` header.
- Timestamps are ISO 8601 UTC.

## Accounts

### Create a financial account

```
POST /api/v1/accounts

{
  "name": "Operating",
  "type": "OPERATING",
  "currency": "GHS"
}
```

Returns the created `FinancialAccount`, including its derived `balance` and `available_balance` (both `0` at creation).

### Get / list accounts

```
GET /api/v1/accounts
GET /api/v1/accounts/{id}
```

Returns current balance and available balance, computed per `05_LEDGER_SPECIFICATION.md`.

## Collections (Payments)

```
POST /api/v1/payments
Idempotency-Key: order-123

{
  "amount": 100000,
  "currency": "GHS",
  "customer_msisdn": "+233...",
  "destination_account_id": "acct_...",
  "provider": "MTN_MOMO"
}
```

Returns a `Payment` in state `CREATED` or `PENDING`. Clients SHOULD poll `GET /api/v1/transactions/{id}` or, preferably, subscribe to webhooks to learn of state changes rather than polling aggressively. See `06_PAYMENT_LIFECYCLE.md` for the full state machine.

## Payouts

```
POST /api/v1/payouts
Idempotency-Key: payout-123

{
  "amount": 50000,
  "currency": "GHS",
  "source_account_id": "acct_...",
  "recipient_msisdn": "+233...",
  "provider": "MTN_MOMO"
}
```

Returns a `Payout`. If the amount matches an approval `Rule`, the returned state is `APPROVAL_REQUIRED` and the payout will not be submitted to any provider until approved through the corresponding approval endpoint (not shown here — see `09_SECURITY_AND_COMPLIANCE.md`).

## Transactions

```
GET /api/v1/transactions
GET /api/v1/transactions/{id}
```

A unified view over `Payment`s and `Payout`s (and, where relevant, internal `Transfer`s), each annotated with its current lifecycle state and, once posted, a reference to its `LedgerTransaction`. This is the primary endpoint for a business reconciling its own records against Fintra.

Supports filtering by `status`, `type`, `account_id`, and a date range, and is paginated using cursor-based pagination (`?cursor=...`).

## Webhooks

```
POST /api/v1/webhooks/provider/{provider}
```

This inbound path is how providers (e.g., MTN) notify Fintra of asynchronous events — it is not called by Fintra's customers. Fintra's customers instead **receive** outbound webhooks at a URL they register per Organization, carrying a `WebhookEvent` payload (event type, resource id, resource state) whenever a `Payment`, `Payout`, or `Transfer` changes state.

Outbound webhook requirements:

- Every delivery MUST be signed (HMAC over the raw body using a per-Organization secret) so recipients can verify authenticity.
- Delivery MUST be retried with exponential backoff on non-2xx responses, and failures MUST be visible to the Organization (e.g., in the dashboard) rather than silently dropped.
- Webhook delivery is **at-least-once** — receivers MUST treat `WebhookEvent`s as idempotent by `event_id`, exactly as Fintra itself does for provider callbacks.

## Error model

All error responses share a consistent shape:

```
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "...",
    "request_id": "..."
  }
}
```

`code` is a stable machine-readable identifier (documented per endpoint); `message` is human-readable and MUST NOT be the only way a client distinguishes error cases; `request_id` ties the error back to server-side logs and traces (see `11_ENGINEERING_STANDARDS.md`).

## Idempotency semantics

- The `Idempotency-Key` header is required on all money-moving `POST` requests (`/payments`, `/payouts`, internal transfers).
- A repeated request with the same key and the same Organization returns the original response (same status code, same body) without re-executing the operation.
- A repeated request with the same key but a *different* request body is treated as a client error (`409 Conflict` / `IDEMPOTENCY_KEY_REUSED`), since silently ignoring the difference would hide a client bug.
- Idempotency keys are scoped per Organization and MUST be treated as unique for a bounded retention window (operationally defined, but MUST be long enough to safely cover provider timeout/retry windows described in `06_PAYMENT_LIFECYCLE.md`).

## Versioning

The `/v1` prefix is the only versioning mechanism for the MVP. Breaking changes require a new version prefix; additive, backward-compatible changes (new optional fields, new endpoints) do not.
