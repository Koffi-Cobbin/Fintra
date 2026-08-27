# 10 — Infrastructure & Deployment

## Recommended initial stack

| Component | Technology |
| --- | --- |
| Core backend | Go |
| Database | PostgreSQL |
| Cache | Redis |
| Events | Kafka / Redpanda |
| API | REST/JSON |
| Internal RPC | gRPC where useful |
| Dashboard | Next.js + TypeScript |
| Admin | Django |
| Containers | Docker |
| IaC | Terraform |
| CI/CD | GitHub Actions |
| Observability | OpenTelemetry |
| Metrics | Prometheus |
| Dashboards | Grafana |

Rationale for the two most consequential choices (Go for the core, PostgreSQL for the ledger) is captured in `adr/002-go-financial-core.md` and `adr/001-postgresql-ledger.md` respectively — this document describes the resulting stack, not the reasoning.

## Initial infrastructure topology

```
                Load Balancer
                      │
                      ▼
                 Fintra API
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
      PostgreSQL    Redis       Kafka
          │
          ▼
      Ledger/Data
```

- The **Load Balancer** terminates TLS and distributes traffic across stateless Fintra API instances.
- **Fintra API** instances are stateless — all state lives in PostgreSQL, Redis, and Kafka/Redpanda — so instances can be scaled horizontally without coordination.
- **PostgreSQL** is the single authoritative store for the ledger and all core domain data (see ADR-001). It MUST run with synchronous replication or an equivalent durability guarantee sufficient for financial data — asynchronous-only replication is not acceptable for the ledger's primary store.
- **Redis** is used for caching and short-lived coordination (e.g., rate limiting, distributed locks for non-ledger operations) — never as a system of record for anything financial.
- **Kafka/Redpanda** backs the Event Bus described in `03_SYSTEM_ARCHITECTURE.md`, decoupling ledger posting from webhook delivery, notifications, and analytics consumers.

## Environments

Fintra runs in at least three environments, mirroring the certification path described in `17_PROVIDER_CERTIFICATION_AND_GO_LIVE.md`:

- **Local** — Docker Compose, `FakePaymentProvider`, no external network dependency (see `13_DEVELOPER_SETUP.md`).
- **Staging** — full stack, integrated with MTN's real sandbox, used for integration testing and provider certification.
- **Production** — full stack, integrated with MTN production credentials, real customer funds.

Environment parity matters more for Fintra than for a typical application: a code path that behaves differently under real database contention or a real provider's actual latency/error characteristics than it does locally is exactly the kind of gap that produces ledger bugs. Staging is therefore not optional or skippable in the deployment pipeline.

## Deployment

- Deployments are containerized (Docker) and provisioned via Terraform, with CI/CD (GitHub Actions) running the full test suite (see `12_TESTING_STRATEGY.md`) before any deploy.
- Database migrations MUST be backward-compatible with the currently-running version (expand/contract pattern) so that rolling deploys never require simultaneous code+schema cutover.
- No deploy pipeline may skip the financial invariant tests, regardless of the size or apparent risk of the change — see `12_TESTING_STRATEGY.md`.

## Observability

- **OpenTelemetry** traces every request end to end, tagged with `request_id`, `trace_id`, and `organization_id` (see `11_ENGINEERING_STANDARDS.md`), across module boundaries and into the provider layer.
- **Prometheus** collects metrics on API latency/error rates, ledger posting throughput and latency, provider call success/failure/timeout rates, and queue depth on the event bus.
- **Grafana** dashboards MUST include, at minimum: ledger invariant violations (should always be zero — an alert, not a dashboard number), provider error/timeout rates, and payout approval queue depth.

## Open questions

- Single-region vs. multi-region deployment for the MVP — deferred until transaction volume and latency requirements are clearer; the stateless API layer makes this a later decision that doesn't need to be made before launch.
