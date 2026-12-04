# ADR-0001 · A shared Akash foundation for Borduas-Holdings and Digital-Frontier-LDA

**Status** Accepted · 2026-12-03 · **Decider** Jonathan · Accepted from proposal revision 2.

## Context and options

The census covers 37 repositories (21 Python, 6 TypeScript, 8 CI/shell/Ansible, 2 Go). It inventories interfaces, policy, offline tooling and provider-side code. Count live callers and classify read/write authority separately before each migration. The immediate risks are duplicate paid submissions and wallet-wide closes.

- **A · Upstream only.** `akt` and `chain-sdk` cover official CLI and chain interfaces, but lack the required lifecycle authority, persistent claims and closure proof.
- **B · Internal CLI and SDK.** Retains policy and Python ergonomics at the cost of maintaining a second general-purpose CLI.
- **C · Hybrid (proposed).** Use upstream `akt` for approved operator and CI reads. Keep one lifecycle policy in `akash-lease-core` and one trusted write path. `just-akash` supplies thin Python sync/async transport; add a thin TypeScript client when needed, using the same conformance vectors. Use `chain-sdk` for typed chain reads where useful. [AEP-89](https://github.com/akash-network/AEP/blob/main/spec/aep-89/README.md)

## Mandatory enforcement for every migrated writer

1. **The trusted writer alone holds the project key.** Authenticate the caller and bind its authority to an exact project UUID, chain and wallet. PR code, ordinary CI, human shells, subprocesses and SDK callers get no write-capable key or wallet credential. CI and operators submit authorized requests to the writer. Console reads that need a write-capable key go through a trusted read endpoint. Platform controls enforce credential and egress isolation. A wrapper passing the key into a child fails this requirement. No bare `akt`, MCP write tools, direct-chain signing/broadcast or account-wide fallback for paid operations.
2. **Claim before send.** Atomically claim and consume one durable ticket for each create and separate lease, binding run/attempt, project, owner and exact request bytes. Only the acknowledged winner may send once, before the deadline. Restart, outer retries and duplicate callers cannot regain a ticket. Disable auto-lease and verify the deployed behavior. Before leasing, bind the exact bid to owner/DSEQ/group/order/provider, price and denomination and enforce the approved limit.
3. **Pending is an outcome.** A lost reply, timeout, malformed response or ambiguous 429/5xx leaves the claim spent and pending. Resolve only by authenticated attribution of that exact request to finalized chain identity or authoritative proof it cannot land. SDL/group/time matches supply discovery only. Keep an independent drain and an alert until no-effect is proven or the exact deployment is closed.
4. **Exact close and independent proof.** Require the original attributed create or an explicitly signed exact retirement grant for the chain, project, owner and DSEQ. Apply the mandatory protected set and recheck fresh authority at dispatch. Remove close-all and pattern-based writes. Count closure only once two independent LCDs and an independent RPC agree on the finalized deployment, groups, leases and escrow. Console acknowledgment, 404, scan truncation and unread sources cannot establish closure.
5. **Verify funding before the first paid write.** Prove deployed project write permissions, wallet binding and an enforceable spend cap. Verify any short-workload runtime limit separately and retain the independent exact drain, including for unleased creates. Console funding and a caller-supplied deposit cannot establish the cap. Production and long-lived pools get no short-workload runtime default.

## Release evidence and qualification

- Pin `akt v1.1.2` to signed release commit `71e2cd66afbba2ab7b0bd3d84ed921b9bead778c`. [Release and assets](https://github.com/akash-network/akt/releases/tag/v1.1.2) · [Exact source](https://github.com/akash-network/akt/tree/71e2cd66afbba2ab7b0bd3d84ed921b9bead778c)
- Reference CI asset `akt_1.1.2_linux_amd64.zip` SHA-256 `94edf4fa90f8477fd5c21b27855edc81e0a1a6a1572a336decf078385c8b1e26`. The downloaded archive matched the published checksum and its GitHub attestation verified. The extracted `akt` SHA-256 is `f07788cc392506678ca9116980a58fca535b509ecfd4f8d46218f29b8d1a6d3f`. Its Go build metadata reports the same commit with a clean build tree. Record and verify the artifact for every additional platform. [Published checksums](https://github.com/akash-network/akt/releases/download/v1.1.2/akt_1.1.2_checksums.txt)
- The pinned legacy create sends one POST but can adopt a new DSEQ based on a matching SDL hash. Its reconciliation scan has a 100-page/10,000-row cap and refuses when more results remain. A capped scan is incomplete evidence. [Create and recovery source](https://github.com/akash-network/akt/blob/71e2cd66afbba2ab7b0bd3d84ed921b9bead778c/internal/console/deployments.go#L25-L226)
- The pinned close calls the shared HTTP helper, which retries DELETE on generic 429/5xx. The later no-replay diagnostic does not establish one HTTP send. Its Console read-back cannot prove chain closure. Keep all mutations in the trusted writer. [Close source](https://github.com/akash-network/akt/blob/71e2cd66afbba2ab7b0bd3d84ed921b9bead778c/internal/console/deployments.go#L478-L562) · [HTTP retry source](https://github.com/akash-network/akt/blob/71e2cd66afbba2ab7b0bd3d84ed921b9bead778c/internal/console/client.go#L267-L420)
- Artifact provenance and source are verified. Binary behavior and deployed Console permissions remain qualification gates. Run the exact binary against a fake endpoint with no live credentials, count requests after commit-then-lost-response and DELETE 429/502, and verify capped pagination refuses. Separately prove credential isolation, spend limits, protected-DSEQ refusal and three-source finality with the writer before migrating any paid caller.

## Delivery order and consequences

1. **Wave 1 is independent of this ADR, SDK delivery and upstream changes.** Disable both `strategy` CI `down-all` calls and the unscoped CLI entry point. Remove the `console-air` wallet-wide closer and make the benchmark scan report-only. Remove its key from argv. Strip Latitude's create and lease retries at every layer, keeping bounded reads. Preserve exact receipt-based teardown and pause paid paths without it.
2. **Before migrating writers**, survey the current `akash-lease-core` and `just-akash` interfaces, review the OpenSpec for the enforced write boundary, and qualify the contracts above. Then migrate Python writers, TypeScript writers as needed, and remaining readers. Remove legacy write credentials and routes once migration is proven.
3. Keep the epic, OpenSpec and lifecycle ADRs in `akash-lease-core` (OpenSpec change: `openspec/changes/standardize-akash-lifecycle/`), with linked issues in each migrating repo. Retire bespoke bulk-close commands and deprecated Console deposit calls after the safe replacements are ready. Offer upstream pending-only recovery, protected exclusions, project-enforced close and better proof hooks. Upstream work does not change the local authority boundary.

## Successor ADRs

Each safety rule above gets its own ADR in this directory before the writers it governs migrate:

- 0002 Credential custody and write isolation
- 0003 Durable one-shot claims and dispatch fences
- 0004 Ambiguous outcomes and independent drain
- 0005 Exact bid and lease authority
- 0006 Exact retirement authority
- 0007 Protected leases and no broad close
- 0008 Three-source finality and complete reads
- 0009 Spend caps and runtime limits

The supporting census, hazard review and funding evidence referenced during review are held internally and are not published here.
