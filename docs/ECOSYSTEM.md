# Ecosystem v1.0
AtlasCore (AtlasCore.Digital) is shared technology infrastructure. The Engine and BRAIN are complementary modules of the private core; AtlasWallet is a specialized watch-only boundary. Client applications are external consumers via scoped APIs, never internal core modules by affiliation. Checkout is a reusable session interface; Console is private human oversight. API and webhook domains and runtime topology are targets, not verified DNS or deployments.

```mermaid
flowchart LR
  C["Client applications"] --> E["AtlasCore Engine"]
  P["Authorized external providers"] <--> E
  U["Payer"] --> K["Checkout"] --> E
  E -. "async domain events" .-> B["BRAIN"]
  W["AtlasWallet"] -. "observations" .-> B
  B -.-> H["Agents"]
  H -. "proposals" .-> G["Policies / future executor"]
  G -. "authorized requests" .-> E
  O["Human console"] -.-> G
```
Dashed links describe target integration. Current Engine: BRL sandbox only. No payable PIX, live rail, settlement or wallet chain adapter. No presumption of client migration. Domain, client and deployment details are governed by the [technical documentation](https://github.com/AtlasGlobal-Tech/atlascore-docs).
