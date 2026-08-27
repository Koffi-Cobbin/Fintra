# 13 — Developer Setup

A developer should be able to clone the repository and run Fintra locally without needing MTN sandbox access, real cloud infrastructure, or coordination with anyone else.

## Local infrastructure

```
Docker Compose
├── PostgreSQL
├── Redis
└── Redpanda
```

These three services are the minimum required to run Fintra locally end to end (mirroring the production topology in `10_INFRASTRUCTURE.md`, using Redpanda as the local Kafka-compatible substitute).

### Optional local services

```
MinIO       # S3-compatible object storage, for any file/document workflows
MailHog     # local email capture, for testing notification flows
Prometheus  # local metrics scraping
Grafana     # local dashboards mirroring production panels
```

These are not required for the core financial flow but are available via the same Docker Compose setup for developers working on adjacent features.

## The FakePaymentProvider

There should also be a `FakePaymentProvider` — an implementation of the same `PaymentProvider` interface described in `08_MTN_MOMO_PROVIDER.md` — which can simulate:

- `SUCCESS`
- `PENDING`
- `FAILED`
- `TIMEOUT`
- `DUPLICATE_WEBHOOK`
- `REVERSED`

**This means developers don't need MTN sandbox access for every test.** The fake is driven deterministically (e.g., by encoding the desired scenario in the test customer MSISDN or a request header), so that every failure mode described in `12_TESTING_STRATEGY.md` can be exercised locally, on demand, without network access or MTN's cooperation.

## Getting started

1. Clone the repository.
2. `docker compose up -d` to start PostgreSQL, Redis, and Redpanda (and any optional services you need).
3. Run database migrations against the local PostgreSQL instance.
4. Start the Fintra API (`backend/cmd/...`) configured to use `FakePaymentProvider` by default in local development.
5. Run the test suite (see `12_TESTING_STRATEGY.md`) to confirm the environment is correctly set up — a clean checkout with a working local stack should pass the full suite with no manual intervention.
6. Walk through the MVP flow from `02_PRODUCT_REQUIREMENTS.md` locally: create an organization, create accounts, initiate a collection against the `FakePaymentProvider` (using its `SUCCESS` scenario), observe the posted ledger transaction, initiate a payout, and observe reconciliation.

## Configuration

- Local configuration is provided via environment variables, loaded from a `.env` file that is git-ignored (never committed) — see `11_ENGINEERING_STANDARDS.md`'s "no secrets in source code" rule, which applies even to local-only, non-sensitive-but-still-not-committed configuration as a matter of habit.
- Switching from `FakePaymentProvider` to the real MTN sandbox adapter locally (for developers specifically working on the MTN integration) is a configuration flag, not a code change — this is a direct consequence of the provider interface boundary described in `08_MTN_MOMO_PROVIDER.md`.

## Troubleshooting

New developers hitting issues should check, in order: that all three required Docker Compose services report healthy, that migrations have been applied to the local database, and that the API is configured to point at the local (not staging/production) database and provider. Most "it doesn't work locally" issues trace back to one of these three.
