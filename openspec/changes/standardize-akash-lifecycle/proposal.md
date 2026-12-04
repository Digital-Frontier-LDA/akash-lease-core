# Change: Standardize Akash lifecycle safety

## Why

Paid Akash lifecycle calls (create, lease, close) are made from many repositories across Borduas-Holdings and Digital-Frontier-LDA, each with its own retry, recovery and close logic. The immediate risks are duplicate paid submissions after an ambiguous reply and wallet-wide closes that reach deployments the caller does not own. [ADR-0001](../../../docs/adr/0001-akash-foundation.md) accepts a hybrid foundation: upstream `akt` for approved reads, one lifecycle policy in `akash-lease-core`, and one credential-isolated trusted writer for every paid mutation.

## What Changes

This change carries both drafts from the plan:

- **`add-akash-lifecycle-contract`**
  - ADDED capability `akash-lifecycle-authorization`: `ProjectScope`, one-shot create/lease tickets, typed outcomes (including `PENDING`), exact bid and lease authority.
  - ADDED capability `akash-closure-proof`: `CloseAuthority`, mandatory protected set, `ClosureProof` from three independent finalized sources.
  - Commands: submit create, submit lease, reconcile, submit exact close, read proof.
- **`enforce-akash-trusted-writer`**
  - ADDED capability `akash-writer-custody`: the project write key and mutation egress belong to the authenticated writer only.
  - ADDED capability `akash-spend-controls`: a verified, server-enforced spend cap before the first paid write; short-workload runtime limits only where approved.
  - ADDED capability `akash-privileged-surfaces`: the other mutating and privileged surfaces go through the writer with exact authority: in-place update (`PUT /v1/deployments/{dseq}`, `MsgUpdateDeployment`), lease access credentials (`POST /v1/create-jwt-token`, `MsgCreateCertificate`, which grant `lease-shell` and `send-manifest`), and deposits and top-up (`POST /v1/deposit-deployment`, `autoTopUp`).
- Every SHALL requirement names a fail-first test that is written first and fails against the current caller before the requirement is implemented.
- **BREAKING** for callers: close-all, pattern-based closes, shared-wallet sweepers, auto-lease, create/lease retries and direct signing paths are removed once each caller migrates.

## Impact

- Affected specs: `akash-lifecycle-authorization`, `akash-closure-proof`, `akash-writer-custody`, `akash-spend-controls`, `akash-privileged-surfaces` (all new).
- Affected code: `akash-lease-core` (policy, schemas, conformance vectors); `just-akash` (thin Python sync/async adapters, later a thin TypeScript client); `df-cicd` (identity, credential and egress deployment); read-only operator and CI tooling uses the pinned `akt v1.1.2` asset.
- Callers migrate in waves tracked by the epic issue in this repository. Wave 1 hazard removal does not depend on this change.
- Out of scope: Akash provider infrastructure.
