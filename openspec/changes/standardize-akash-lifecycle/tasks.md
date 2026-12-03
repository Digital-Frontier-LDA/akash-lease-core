# Tasks

## 0. Wave 1 (independent of this change)

- [ ] 0.1 Remove create/lease retries in latitude-api-adapter (Digital-Frontier-LDA/latitude-api-adapter#637)
- [ ] 0.2 Remove wallet-wide close from strategy CLI and CI (Borduas-Holdings/strategy#18)
- [ ] 0.3 Make the inference-benchmark sweep report-only and remove the key from argv (Digital-Frontier-LDA/inference-benchmark#169)
- [ ] 0.4 Disable the console-air wallet-wide close script (tracked in this repository)

## 1. Survey and contract

- [ ] 1.1 Survey current `akash-lease-core` and `just-akash` interfaces (brownfield)
- [ ] 1.2 Complete the live caller census with read/write owners and migration dispositions
- [ ] 1.3 Publish versioned request, status and proof schemas
- [ ] 1.4 Publish shared negative conformance vectors for every scenario in this change
- [ ] 1.5 Write ADRs 0002 to 0009, one per safety rule

## 2. Lifecycle authorization (`akash-lifecycle-authorization`)

- [ ] 2.1 `ProjectScope` binding project UUID, chain and wallet
- [ ] 2.2 Durable one-shot create and lease tickets with fence and deadline
- [ ] 2.3 Typed outcomes with `PENDING` and an independent drain with alerting
- [ ] 2.4 Exact bid binding and approved price limit with auto-lease disabled

## 3. Closure proof (`akash-closure-proof`)

- [ ] 3.1 `CloseAuthority` from attributed create or signed exact retirement grant
- [ ] 3.2 Mandatory protected set, rechecked at dispatch
- [ ] 3.3 `ClosureProof` from two independent finalized LCDs and one independent finalized RPC

## 4. Writer custody and spend controls

- [ ] 4.1 Credential and egress isolation for the trusted writer (df-cicd)
- [ ] 4.2 Verified server-enforced spend cap before first paid write
- [ ] 4.3 Short-workload runtime limits only where approved; none for production or long-lived pools

## 5. Qualification

- [ ] 5.1 Run pinned `akt v1.1.2` against a fake endpoint with no live credentials: count requests after commit-then-lost-response and DELETE 429/502; verify capped pagination refuses
- [ ] 5.2 Prove credential isolation, spend limits, protected-DSEQ refusal and three-source finality with the writer
- [ ] 5.3 Bounded authorized qualification per migrated writer

## 6. Migration and retirement

- [ ] 6.1 Migrate Python writers (wave 2)
- [ ] 6.2 Migrate TypeScript writers as needed and remaining readers (wave 3)
- [ ] 6.3 Retire legacy write credentials, bulk-close commands and deprecated Console deposit calls
