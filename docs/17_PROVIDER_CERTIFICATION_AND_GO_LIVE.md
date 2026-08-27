# 17 — Provider Certification and Go-Live

This document was flagged as an important addition to the pack: MTN's platform is not a simple "get a key and integrate" process. Its current platform has a distinct sandbox → application → approval → production flow, and MTN's own documentation notes that some APIs can require formal agreements and country-specific requirements on top of the pure technical integration. This document defines exactly how Fintra moves a provider integration — starting with MTN MoMo — from local development through to full production traffic.

## The path

```
Local
  ↓
Fintra Sandbox
  ↓
MTN Sandbox
  ↓
Integration Certification
  ↓
Compliance/KYC
  ↓
Production Credentials
  ↓
Controlled Production
  ↓
Full Production
```

### Local

Development against `FakePaymentProvider` only (see `13_DEVELOPER_SETUP.md`). No network dependency on MTN. This is where the majority of `providers/mtn`'s logic is built and unit-tested against the shared `PaymentProvider` interface contract.

### Fintra Sandbox

Fintra's own staging environment (see `10_INFRASTRUCTURE.md`), running the real `providers/mtn` adapter code but not yet pointed at live MTN production credentials. Used to validate Fintra-side behavior (ledger posting, state machines, webhook delivery) end to end with realistic latency and error characteristics before involving MTN's environment at all.

### MTN Sandbox

The `providers/mtn` adapter is pointed at MTN's actual sandbox environment, using sandbox subscription keys and API user/API key credentials (see `08_MTN_MOMO_PROVIDER.md`). This is where Fintra first exercises real request/response shapes, real token issuance/refresh behavior, and real (simulated) transaction outcomes from MTN's side, rather than Fintra's own approximation of them.

### Integration Certification

MTN's own certification process for a given integration — verifying that the adapter correctly handles the request/response contract, authentication, callbacks, and required error handling before being considered eligible for production credentials. Specific certification requirements and test scripts are defined by MTN and must be tracked against MTN's current documentation at the time certification is pursued, since these requirements are provider-controlled and can change independently of anything in this pack.

### Compliance/KYC

Business-level compliance requirements — which may include formal agreements and country-specific requirements per MTN's own documentation — required before production credentials are issued. This step is largely outside engineering's control and should be tracked as a parallel workstream (owned by whoever owns `09_SECURITY_AND_COMPLIANCE.md`'s regulatory architecture question) rather than blocking engineering work on later phases.

### Production Credentials

MTN issues production subscription keys and API user/API key credentials once sandbox certification and compliance/KYC are both complete. These are provisioned into Fintra's secrets manager (see `11_ENGINEERING_STANDARDS.md`) and are never handled outside of that mechanism.

### Controlled Production

Production traffic is enabled but deliberately limited — e.g., a small allow-list of pilot Organizations, conservative transaction/velocity limits (see `09_SECURITY_AND_COMPLIANCE.md`), and heightened monitoring. The goal of this stage is to observe real production behavior (real customer wallets, real settlement timing, real error rates) under bounded risk before removing the guardrails.

### Full Production

Controlled-production limits are lifted once the pilot period has demonstrated correct behavior across the failure modes described in `12_TESTING_STRATEGY.md` and `14_OPERATIONS_RUNBOOK.md` — no ledger invariant violations, no unresolved reconciliation mismatches, webhook/callback handling behaving as expected under real load.

## Ownership and gating

- No stage in this path may be skipped, including under commercial pressure to "just launch." Each stage exists to surface a class of problem (technical, contractual, or compliance) that is cheaper to find at that stage than at the next one.
- Movement from **Compliance/KYC** onward MUST be jointly gated by engineering and whoever owns the regulatory architecture question in `09_SECURITY_AND_COMPLIANCE.md` — production credentials should not be requested, let alone used, while that question remains unresolved.
- This document, like `08_MTN_MOMO_PROVIDER.md`, should be revisited against MTN's current documentation before each real certification attempt, since provider-side process details are outside Fintra's control and can change over time.
