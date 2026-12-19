# AtlasGlobal-Tech · Institutional manifesto
**AtlasCore — Private AI-Native Infrastructure** · Architecture baseline 1.0 · 15 December 2026

AtlasCore develops modular software for data-stream orchestration, deterministic operations, watch-only telemetry, and policy-bound agentic workflows. Payment orchestration is its first intended application vertical; the architecture is not limited to payments.

![AtlasCore architectural map](assets/atlascore-manifesto.svg)

Start with the [manifesto](MANIFESTO.md), [partner and auditor review guide](AUDIT-AND-PARTNERS.md), [governance](docs/GOVERNANCE.md), [ecosystem](docs/ECOSYSTEM.md), [roadmap](docs/ROADMAP.md) and [canonical technical documentation](https://github.com/AtlasGlobal-Tech/atlascore-docs).

| Repository | Responsibility |
|---|---|
| [atlascore-engine](https://github.com/AtlasGlobal-Tech/atlascore-engine) | Deterministic engine, BRAIN, policy evaluation and journal (private) |
| [atlaswallet-core](https://github.com/AtlasGlobal-Tech/atlaswallet-core) | Watch-only primitives and external-signing boundary (private) |
| [checkout-multi-brand](https://github.com/AtlasGlobal-Tech/checkout-multi-brand) | Multi-brand sandbox checkout presentation |
| [atlascore-landingpage](https://github.com/AtlasGlobal-Tech/atlascore-landingpage) | Institutional website |
| [atlascore-console](https://github.com/AtlasGlobal-Tech/atlascore-console) | Private operational cockpit, synthetic read-only demo |
| [atlascore-docs](https://github.com/AtlasGlobal-Tech/atlascore-docs) | Architecture, decisions, schemas, delivery criteria and technical evidence |
| .GitHub | Public institutional governance and organization profile |

**Status:** development foundation. Payment engine is BRL sandbox only; BRAIN foundation is merged and CI-validated in the sandbox source; wallet network connectors and agent execution are not implemented. The roadmap is not a representation of live services, licensing, independent audit, or contractual partnership.

Historical reconstruction documents are retained as evidence of the original baseline. Where they conflict with architecture 1.0, use the current manifesto and ratified decisions in atlascore-docs. Private links require access. See [security](SECURITY.md) and [contributing](CONTRIBUTING.md).

## Product strategy V2.0 — 16 December 2026
[Technology and service portfolio](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/strategy/VISION.md) · [Wallet infrastructure evaluation](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/architecture/WALLET-INFRASTRUCTURE.md) · [Partner diligence and operating model](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/strategy/LEGAL-OPERATING-MODEL.md).

AtlasCore.Digital is the institutional presentation. Engine, BRAIN and private Console form the technology core. AtlasWallet and DePix.Center are specialist product directions; independent commercial applications integrate through scoped contracts. Liquid is the initial wallet evaluation target. No prospective partner relationship, custody, regulatory authorization or live operation is implied.

## Canonical AtlasCore documentation
[AtlasCore Architecture Bible](https://github.com/AtlasGlobal-Tech/atlascore-docs) is the official cross-project source of truth. Read [Phase II](https://github.com/AtlasGlobal-Tech/atlascore-docs/blob/main/PHASE-II.md) and its roadmap before changes. Local executable contracts, tests and release evidence remain authoritative for the actual deployed revision; report discrepancies rather than assuming planned capabilities are live. Keep sensitive implementation details private.
