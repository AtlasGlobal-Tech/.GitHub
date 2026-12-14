# Reconstruction delivery · 2026-12-14

All five repositories were populated on main while preserving prior history and visibility. The four product repositories were empty before reconstruction. The supplied material is a consolidated blueprint, not a complete chronological Gemini transcript.

| Repository | Delivery | Validation |
| --- | --- | --- |
| .GitHub | Profile, governance, ecosystem, roadmap, issue/PR defaults | Links and publication verified |
| atlascore-engine | Authenticated BRL sandbox, account-scoped events, allocation/history, SQL, API/OpenAPI, audit and runbooks | TypeScript + five tests on PostgreSQL 16 passed; concurrency covered |
| atlaswallet-core | Bounded watch-only references and intent metadata | Two tests and TypeScript build passed |
| checkout-multi-brand | Branded capability session viewer, no payable PIX | Two contract tests and static build passed |
| atlascore-landingpage | Portuguese technical presentation and documentation links | Content/anchor test and static build passed |

Engine and wallet dependencies are pinned from the successful CI dependency receipts. Workflows have read-only permissions and do not deploy. Engine locked CI also exercises PGlite and migration/provisioning. See each repository STATUS.md and Actions for exact revision evidence.

Visual/browser/mobile/accessibility review remains pending because the execution computer became unavailable before inspection. Branch protection, private vulnerability reporting and domain/DNS settings are not configured by these files.

No live payment, real wallet/signing, conversion, billing execution, real settlement, DNS change, production DB migration or deployment was performed. [Realignment agenda](REALIGNMENT.md) records the next decisions.
