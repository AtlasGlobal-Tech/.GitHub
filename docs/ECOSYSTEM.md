# Ecosystem and domains

| Layer | Intended identity/domain | Responsibility | Current state |
| --- | --- | --- | --- |
| Core | AtlasCore · atlascore.digital | API, events, journal and reconciliation contracts | BRL sandbox |
| Core endpoints | api.atlascore.digital / hooks.atlascore.digital | API and event ingress | Proposed; DNS/TLS not verified |
| Wallet | AtlasWallet · atlaswallet.org / vault.atlaswallet.org | Public references and external-signing boundary | Metadata primitives |
| Brands | pagarpix.org, pixbrasil.org, nexpay.digital, atlaspay.world | Session presentation | Allowlisted slugs; hosting unconfigured |

Domains reproduce blueprint intent, not proof of ownership or live services.

```mermaid
flowchart TD
  C["Multi-brand checkout"] -->|"Session capability"| E["AtlasCore API"]
  M["Authenticated merchant"] -->|"Tenant credential"| E
  P["Provider account"] -->|"Signed events"| E
  E --> D["PostgreSQL and audit"]
  E -. "Future reference contract" .-> W["AtlasWallet boundary"]
```

Brand selects presentation; authentication establishes tenant. Provider account scopes event resolution/deduplication.

Multi-asset/multi-rail is strategic direction. DePix, Liquid assets, BTC, stablecoins, EUR, conversion and settlement are not implemented. Baseline uses BRL minor units only.

No merger with existing XPAY, MBWAY.PRO or PixBrasil repositories is assumed. Map tenant/store/license contracts, ownership and migration before connecting those systems.
