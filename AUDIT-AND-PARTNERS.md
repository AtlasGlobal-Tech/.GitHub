# AtlasCore — Partner and auditor review guide
**Version 1.0 · 15 December 2026 · public, non-confidential.** This document is a review aid, not an audit opinion, regulatory assessment, or assurance certificate.

## 1. Scope and service boundaries
AtlasCore is an AI-native software infrastructure under development. The deterministic Engine currently simulates BRL payment lifecycles. BRAIN and policy decisions have a merged, CI-tested sandbox increment; wallet references, checkout and Console are bounded foundations. No live payment, settlement, custody, signing, conversion, agent financial execution, or service-level commitment is established by these repositories. A client uses scoped interfaces rather than internal database access, and independently owns its commercial product and obligations.

## 2. Architecture and responsibility
See [manifesto](MANIFESTO.md) and [ecosystem map](docs/ECOSYSTEM.md). The intended data flow is client request → authenticated Engine → authorized rail; validated domain events asynchronously reach BRAIN. Watch-only network observations are separately sourced. Agent proposals pass a policy boundary and a future executor. Human approval and external signing are distinct. The actual funds flow, legal entity roles and permissions must be verified separately for each contracted rail.

| Control family | Evidence available now | Evidence required for live review |
|---|---|---|
| Governance | Manifesto, ratified decisions, issues and revision history | Named accountable operators, signed release decision, change and exception records |
| Tenant and authentication | Engine sandbox tests and API contract | Scoped identity lifecycle, brand/host entitlement, credential rotation and negative tests |
| Event integrity | Sandbox HMAC, replay window, dedup and transaction tests | Actual provider protocol, replay/timeout recovery, settlement and reconciliation fixtures |
| Data security | Minimization design, hashed keys, public/sensitive separation | Data inventory, retention, access grants, encryption, backup/restore and incident evidence |
| Ledger | Synthetic minor-unit allocation and reversal | Accounting review, real fees, settlement proof, reconciliation, exception handling |
| Wallet | Public reference boundary and synthetic tests | Network/asset verification, signing-control review, independent test vectors |
| Agents | BRAIN scoped identities, policy evaluation and audit in merged sandbox source | Operational identity provisioning, provenance review, approval expiry, executor revalidation, revocation and security testing |
| Operations | Static deployment record and CI history | Runtime inventory, TLS, monitoring, quotas, recovery rehearsal, incident ownership |
| Corporate and contractual | Intended separation only | Entity registry evidence, ownership, applicable authorizations, provider agreements and actual fund-flow assessment |

## 3. Evidence navigation
- [Architecture Bible](https://github.com/AtlasGlobal-Tech/atlascore-docs) and [evidence baseline](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/delivery/STATUS.md).
- [Canonical decision register](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/architecture/DECISIONS.md).
- [Security controls](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/governance/SECURITY.md) and [release gates](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/delivery/ROADMAP.md).
- [Security disclosure](SECURITY.md). Private source and evidence access require authorization.

For each control, record scope/environment, revision, test or observation, date, reviewer, outcome (pass/fail/not tested/not applicable), exceptions and remediation owner. Never interpret a passing unit test as certification of infrastructure. The owner and reviewer must agree on evidence handling and confidentiality before any sensitive exchange.

## 4. Independent review checklist
1. Establish the specific product, client, environment, version and legal entity under review.
2. Trace a synthetic lifecycle and examine negative tests: duplicate event, invalid signature, unauthorized tenant, inconsistent amount, outage, recovery and rollback.
3. Review actual provider/rail permissions, chain observation evidence and settlement separately from payment state.
4. Verify administrative and agent identities, role grants, approval provenance and separation of duties.
5. Verify operational ownership, restore tests, privacy/retention, alerting and incident procedure.
6. Review commercial terms, legal obligations and actual control of funds with competent responsible parties.
7. Record open findings and require explicit release authorization. No production release solely on documentation.

Public materials are deliberately sanitized. Corporate documents, negotiated terms, real account details, signing secrets, customer data, operational endpoints not intended for public access, and incident artifacts are never committed here. This guide makes no assertion of external audit completion, KYB approval, or regulatory classification.
