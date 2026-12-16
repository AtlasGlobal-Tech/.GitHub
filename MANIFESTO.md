# AtlasCore — Institutional and architectural manifesto
Version 1.0 · 15 December 2026 · for partners, reviewers and auditors.

## Purpose
AtlasCore is an AI-native software infrastructure for reliable operational data, deterministic processing and governed automation. We intend to help applications use common technology services while retaining their own commercial identity, authorization, contractual obligations and data boundaries. Payments are the first vertical; additional domains require their own explicit contracts and security assessment.

## Architecture principles
1. **Determinism before automation.** The Engine owns authenticated transaction state and audit records. BRAIN receives normalized observations and context asynchronously. AI output cannot confirm settlement or override payment verification.
2. **Independence and interoperability.** Modular adapters, versioned interfaces, tenant-scoped identity and explicit brand entitlements. Client platforms, whether affiliated or independent, consume resources as clients; no privileged access by affiliation.
3. **Sovereignty and minimized data.** Watch-only observation is distinct from signing and funds control. Customer signing keys are not held by the AtlasCore runtime. The intended external signer remains under authorized holder control. Non-custodial intent is not a legal determination.
4. **Policy-bound agents.** Deny by default, explicit identity, narrow tools, limits, approval provenance, execution revalidation and audit. Agents do not access operational databases directly. External content is untrusted. Financial execution is not enabled in the current foundation.
5. **Security and resilience.** Separate environments, least privilege, authenticated provider events, idempotency, recovery, monitoring and tested restore. Failure of intelligence modules must not block deterministic operations.
6. **Integrity of evidence.** Distinguish payment confirmation, settlement, reconciliation, allocations, revenue and treasury. A journal entry or on-chain observation alone is not proof of entitlement, fund movement or revenue.
7. **Truthful communication.** Describe actual and intended capabilities distinctly. Corporate structure, licenses, custody classification, KYB, settlement terms and service levels require separate verifiable evidence. No claim of certification or authorized financial service follows from this manifesto.
8. **Accountability.** Human operators are intended to supervise changes through a private console; owners approve material decisions and live release. No secrets or customer records in Git.

## Product boundaries
| Product | Function | Current maturity |
|---|---|---|
| AtlasCore Engine | Deterministic orchestration and allocation journal | Sandbox BRL |
| AtlasCore BRAIN | Streams, structured memory, policy decisions | Sandbox foundation merged, CI validated; runtime deployment pending |
| AtlasWallet | Public-reference primitives, future network observation and external signing | Primitive library |
| Checkout | Presentation of authorized sessions | Sandbox viewer |
| Console | Private oversight and approval UX | Synthetic read-only demo; authentication and live integrations pending |
| Institutional site | Public communication | Static site deployment |

## Operating model
The organization maintains technology and public documentation. Client applications own their commercial interfaces and obligations. Authorized external providers execute their contracted rails. Marketing channels are separate from operational data. A separate review must establish the actual entities, responsibilities, data processing agreements, flow of funds, beneficial control, risk limits, and incident ownership before any real service is launched.

## Audit approach
For any claimed capability, ask for a revision, test results, environment, scoped permissions, release authorization and accountable owner. Design documents are not independent assurance. Private evidence must be shared through authorized channels, never placed in public repositories. Review [governance](docs/GOVERNANCE.md), [roadmap](docs/ROADMAP.md), [security disclosure](SECURITY.md) and the [technical Bible](https://github.com/AtlasGlobal-Tech/atlascore-docs).

## Strategic product direction — V2.0
Our focus is reusable infrastructure for payments, owner-controlled digital assets, agent-assisted commerce and trusted data flows. The wallet and ramp services are development targets, with separate responsibilities for operators and counterparties. See the [canonical product strategy](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/strategy/VISION.md) and [operating model](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/strategy/LEGAL-OPERATING-MODEL.md). The public manifesto is not a substitute for current corporate records, private KYB, contractual eligibility or a release approval.
