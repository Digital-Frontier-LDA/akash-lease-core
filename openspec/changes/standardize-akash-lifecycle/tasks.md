# Tasks

## 0. Wave 1 (independent of this change)

- [ ] 0.1 Remove create/lease retries in latitude-api-adapter (Digital-Frontier-LDA/latitude-api-adapter#637)
- [ ] 0.2 Remove wallet-wide close from strategy CLI and CI (Borduas-Holdings/strategy#18)
- [ ] 0.3 Make the inference-benchmark sweep report-only and remove the key from argv (Digital-Frontier-LDA/inference-benchmark#169)
- [ ] 0.4 Remove the console-air wallet-wide close script and every invocation of it, not just disable it, and confirm no remaining caller passes a key on argv (Digital-Frontier-LDA/akash-lease-core#64; code in Digital-Frontier-LDA/console-air, whose issues are disabled)
- [ ] 0.5 Stop the latitude-api-adapter reaper (`scripts/reap_akash_deployments.py`) from closing active deployments outside its local allowlist; make it report-only until it uses exact authority

## 1. Survey and contract

- [ ] 1.1 Survey current `akash-lease-core` and `just-akash` interfaces (brownfield)
- [ ] 1.2 Complete the live caller census with read/write owners and migration dispositions
- [ ] 1.3 Publish versioned request, status and proof schemas
- [ ] 1.4 Publish shared negative conformance vectors for every scenario in this change
- [ ] 1.5 Write ADRs 0002 to 0009, one per safety rule
- [ ] 1.6 Before implementation, name each fail-first test's baseline (the concrete caller code path found in 1.1 and 1.2, or a harness in this repository that reproduces it) and record the 1.1 and 1.2 results in this change

## 1a. Fail-first tests (one per SHALL requirement, each written first and shown failing)

- [ ] 1a.1 `test_authority_rejects_foreign_project_chain_wallet_and_never_falls_back`
- [ ] 1a.2 `test_claim_one_shot_create_and_lease_tickets`
- [ ] 1a.3 `test_ambiguous_mutation_stays_pending_without_retry` (includes a pending lease that lands after its run was fenced: no clear, exact close)
- [ ] 1a.4 `test_lease_binds_exact_bid_and_auto_lease_is_observably_off`
- [ ] 1a.5 `test_close_requires_exact_fresh_authority_and_sends_once`
- [ ] 1a.6 `test_protected_set_is_non_overridable`
- [ ] 1a.7 `test_closure_proof_requires_three_independent_finalized_sources`
- [ ] 1a.8 `test_write_key_never_leaves_the_writer`
- [ ] 1a.9 `test_read_tooling_is_pinned_keyless_and_cap_aware`
- [ ] 1a.10 `test_first_paid_write_requires_verified_cap_permissions_and_binding`
- [ ] 1a.11 `test_runtime_limits_apply_only_where_approved`
- [ ] 1a.12 `test_update_requires_exact_authority_and_sends_once`
- [ ] 1a.13 `test_lease_access_credential_is_exact_scoped`
- [ ] 1a.14 `test_deposit_and_top_up_are_writer_only_and_capped`
- [ ] 1a.15 `test_dispatch_fence_holds_at_the_transport`
- [ ] 1a.16 `test_create_success_binds_only_the_exact_finalized_transaction`
- [ ] 1a.17 `test_grant_never_overrides_protected_families`
- [ ] 1a.18 `test_closure_proof_requires_complete_identity_bound_census` (includes a deployment ended for insufficient funds)
- [ ] 1a.19 `test_close_update_deposit_send_once_across_callers_and_restart`
- [ ] 1a.20 `test_issued_credential_cannot_reach_other_leases_or_operations`
- [ ] 1a.21 `test_paid_write_requires_live_verified_enforcement`
- [ ] 1a.22 `test_no_console_server_close_outside_the_writer`
- [ ] 1a.23 `test_every_paid_write_rechecks_project_wallet_and_non_trial`
- [ ] 1a.24 `test_auto_top_up_setting_sends_once_with_read_back`
- [ ] 1a.25 `test_wallet_probe_mints_no_shell_jwt`
- [ ] 1a.26 `test_attribution_requires_exclusive_token_artifact_and_tx_reference` (includes a reply DSEQ without a usable `signTx` reference that conflicts with the token match: stays `PENDING`)
- [ ] 1a.27 `test_retirement_grant_does_not_resolve_the_original_create`
- [ ] 1a.28 `test_cap_lapse_disables_top_up_and_still_allows_close` (includes a read showing off while an earlier enable is unresolved)
- [ ] 1a.29 `test_cumulative_ceiling_survives_grant_reload`

Notes: 1a.3 includes post-commit 400/404/408/422 responses. 1a.16 uses the per-ticket SDL token and `pre_send_height` as its on-chain observable.

## 2. Lifecycle authorization (`akash-lifecycle-authorization`)

- [ ] 2.1 `ProjectScope` binding project UUID, chain and wallet
- [ ] 2.2 Durable one-shot create and lease tickets with fence and deadline
- [ ] 2.3 Typed outcomes with `PENDING` and an independent drain with alerting
- [ ] 2.4 Exact bid ID binding (including BSEQ), approved price limit and vetted-provider allowlist, with auto-lease observably disabled
- [ ] 2.5 Exclusive, non-reusable per-ticket token, `pre_send_height` and the exact submitted artifact recorded before every create; attribution by Console's signed transaction reference when the reply supplies it, otherwise only by exactly one finalized create on the bound chain, wallet and project carrying the token, matching the artifact and the complete group census
- [ ] 2.6 A retirement grant authorizes cleanup of its named DSEQ only; the original pending create stays pending until attributed and closure-proven, or no effect is proven

## 3. Closure proof (`akash-closure-proof`)

- [ ] 3.1 `CloseAuthority` from attributed create or signed exact retirement grant
- [ ] 3.2 Mandatory, non-overridable protected set (defaults plus `flynn-*`/`fleet-*` families), rechecked at dispatch and at create-bind
- [ ] 3.3 `ClosureProof` from two independent finalized LCDs and one independent finalized RPC

## 4. Writer custody and spend controls

- [ ] 4.1 Credential and egress isolation for the trusted writer (df-cicd)
- [ ] 4.2 Verified spend cap before first paid write, with the exact funding path and an approved cumulative ceiling that grant reloads cannot bypass
- [ ] 4.3 Short-workload runtime limits only where approved, with a `dry_run` enforcer; none for production or long-lived pools

## 4a. Privileged surfaces (`akash-privileged-surfaces`)

- [ ] 4a.1 In-place deployment update under exact close authority, sent once
- [ ] 4a.2 JWT and certificate issuance scoped to the exact owned lease
- [ ] 4a.3 Deposits and `autoTopUp` writer-only and within the verified cap
- [ ] 4a.4 `POST /v1/certificates` writer-only and exact-scoped
- [ ] 4a.5 Standalone `autoTopUp` (`/v2/deployment-settings`) under a one-send claim with boolean read-back
- [ ] 4a.6 Wallet probes (for example `just_akash/api.py` `account_address`) use reads and mint no `shell` JWT
- [ ] 4a.7 Recheck `(project_uuid, wallet, non_trial)` on every paid write
- [ ] 4a.8 Disable or exclude the bound wallets from Console's `cleanup-stale-deployments`; make the Digital-Frontier-LDA and Borduas-Holdings Akash-Console instances refuse unbound-key `DELETE /v1/deployments/{dseq}`

## 5. Qualification

- [ ] 5.1 Run pinned `akt v1.1.2` against a fake endpoint with no live credentials: count requests after commit-then-lost-response and DELETE 429/502; verify capped pagination refuses
- [ ] 5.2 Prove credential isolation, spend limits, protected-DSEQ refusal and three-source finality with the writer, using sources in separate failure domains (distinct hosts, node IDs, operators and backends, as defined in `akash-closure-proof`)
- [ ] 5.3 Bounded authorized qualification per migrated writer

## 6. Migration and retirement

- [ ] 6.1 Migrate Python writers (wave 2)
- [ ] 6.2 Migrate TypeScript writers as needed and remaining readers (wave 3)
- [ ] 6.3 Retire legacy write credentials, bulk-close commands and deprecated Console deposit calls
- [ ] 6.4 Retire or move behind exact authority every shared-wallet sweeper and closer found in the inventory:
  - [ ] just-akash: `cleanup_stale.py`, `bulk_close.py`, `close_orphans.py` (shared-wallet DELETE with no project, protected-set or grant check)
  - [ ] Blazing-Back: `cleanup-stale-akash.yml`, `cleanup-unlinked-akash.yml`, `akash_sweep_stale_runner.py`, `admin/mass_operations.py`
  - [ ] blazing: `close_pools_*.py`, `akash-stale-sweep.sh`
  - [ ] gh-akash-action: `close-deployment.ts`
  - [ ] DePIN-LiveAutobidder: `reap_orphans`
  - [ ] akash-github-runner: `reusable-akash-escrow-reaper.yml`
  - [ ] inference-benchmark: `run_quant_sweep_gemma4_no_think.sh`
- [ ] 6.5 Migrate or retire shell, YAML and prototype writers, which 6.1 and 6.2 (Python and TypeScript) do not cover:
  - [ ] Blazing-Back: `deploy_akash_consul.sh`, `test_deploy_manual.sh`
  - [ ] Flynn: `research/frontier/*.sh`
  - [ ] DePin-Autobidder: `proto/test_akash_api.py` (includes `POST /v1/certificates`)
