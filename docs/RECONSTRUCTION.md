# Reconstruction record · 2026-12-14

Reviewed the entire supplied Markdown: 32,657 bytes, 1,047 extracted lines. It is a consolidated blueprint/code draft, not a chronological transcript. It ends with a mini-checkout request; no wallet or checkout code was supplied.

Initial inventory: .GitHub had one minimal README; the four product repositories were empty. Existing identities, visibility and history are preserved.

Retained: neutral engine/wallet/presentation separation; no server customer signing keys; tenant/brand model; audit and amount allocation; public/private boundary.

Reworked: tenant authentication, account-scoped events, integer money, locks/unique constraints, state transitions, signature rejection before persistence, explicit sandbox behavior.

Private engine docs record defects, API, migration, operations and release gates. Raw source is not published into public repos. No production DB, domain, deployment, payment or wallet is changed.
