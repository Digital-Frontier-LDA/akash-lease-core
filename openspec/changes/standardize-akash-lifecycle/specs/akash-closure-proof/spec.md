# akash-closure-proof

## ADDED Requirements

### Requirement: Exact retirement authority
The writer SHALL close a deployment only with the attributed original create or an explicitly signed exact retirement grant for the chain, project, owner and DSEQ, and SHALL recheck fresh authority at dispatch. Because the Console close (`DELETE /v1/deployments/{dseq}`) is keyed by DSEQ only, the writer SHALL verify the key's bound project UUID and resolved wallet against the deployment owner before sending. Bulk, close-all or pattern matches SHALL grant no authority. A close DELETE SHALL be sent at most once and SHALL NOT be retried on 429, 5xx or any other non-2xx response (including 400, 404, 408 and 422) unless authoritative evidence shows nothing was broadcast.

**Fail-first test:** `test_close_requires_exact_fresh_authority_and_sends_once`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Pattern match without grant
- **WHEN** a caller requests close of deployments matching a name or label pattern
- **THEN** the writer rejects the request
- **AND** zero DELETEs are sent

#### Scenario: Foreign lease on same DSEQ
- **WHEN** a close is requested for a DSEQ whose lease is owned by another project or owner
- **THEN** zero DELETEs are sent

#### Scenario: Close without authority on an owned DSEQ
- **WHEN** a caller requests close of a DSEQ owned by the bound wallet with no attributed create and no exact grant
- **THEN** zero DELETEs are sent

#### Scenario: Stale or revoked authority
- **WHEN** the grant or attribution was valid at request time but is revoked, superseded or expired at dispatch
- **THEN** zero DELETEs are sent

#### Scenario: Unleased foreign-project DSEQ
- **WHEN** a close targets an unleased deployment created by another project on the same wallet
- **THEN** zero DELETEs are sent

#### Scenario: Wrong project or wallet behind a DSEQ-only delete
- **WHEN** the key's bound project UUID or resolved wallet does not match the deployment's owner
- **THEN** zero DELETEs are sent

#### Scenario: Close returns 429, 5xx or a post-commit 4xx
- **WHEN** an authorized close DELETE returns 429, 5xx, 400, 404, 408 or 422
- **THEN** zero DELETE retries are sent and the close outcome is `PENDING` until proof

### Requirement: Mandatory protected set
The writer SHALL apply a mandatory protected set to every close: the union of the built-in default protected DSEQs, the protected deployment families (including `flynn-*` and `fleet-*`) and any caller-supplied additions. A caller SHALL be able to add to the set but never remove from it, and an empty or missing caller set SHALL fail closed to the defaults. The writer SHALL refuse any close that reaches a protected deployment, whatever authority the caller presents, and SHALL refuse to bind a create to a protected DSEQ.

**Fail-first test:** `test_protected_set_is_non_overridable`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Protected deployment
- **WHEN** a close with a valid exact grant targets a protected DSEQ
- **THEN** zero DELETEs are sent and the refusal is recorded

#### Scenario: Empty caller override
- **WHEN** a caller passes an empty protected set and targets a default-protected DSEQ
- **THEN** zero DELETEs are sent

#### Scenario: Protected family
- **WHEN** a close targets a deployment in the `flynn-*` or `fleet-*` family without a grant naming it exactly
- **THEN** zero DELETEs are sent

#### Scenario: Protected DSEQ at create-bind
- **WHEN** a create ticket would bind to a protected DSEQ
- **THEN** the writer refuses the binding and sends nothing

### Requirement: Three-source closure proof
Closure SHALL be counted only when two independent finalized LCDs and one independent finalized RPC agree that the exact deployment, its groups, orders and leases, and its escrow are in a terminal state as defined in "Closure proof needs a complete identity-bound census". Independent SHALL mean separate failure domains: distinct hosts with distinct `default_node_id` values on the expected `chain_id`, served by at least two different operators and backends, so that no single operator, backend or node can supply the proof alone, each reading at an echoed height H greater than the deployment's last create height, with an exact `(owner, dseq)` lookup of both active and closed state. Escrow SHALL read `closed` in Akash `escrow/v1`. Console acknowledgement, a 404, truncated pagination or an unread source SHALL NOT establish closure.

**Fail-first test:** `test_closure_proof_requires_three_independent_finalized_sources`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Sources disagree or are incomplete
- **WHEN** any source returns 404, disagrees with the others, is stale, or a scan is truncated by a page or row cap
- **THEN** the proof is `UNRESOLVED`, never `CLEAN`

#### Scenario: Sources not independent
- **WHEN** two sources share a host or report the same `default_node_id`, all three are run by one operator or backend, or a source reports a different `chain_id`
- **THEN** the proof is `UNRESOLVED`

#### Scenario: Height not past the create
- **WHEN** a source's echoed height is not greater than the deployment's last create height
- **THEN** the proof is `UNRESOLVED`

#### Scenario: Escrow not closed
- **WHEN** deployment and leases read closed but `escrow/v1` does not report the account `closed`
- **THEN** the proof is `UNRESOLVED`

#### Scenario: All three sources agree
- **WHEN** two independent finalized LCDs and one independent finalized RPC report the exact deployment and its orders `closed`, its groups and leases each `closed` or `insufficient_funds`, and `escrow/v1` reports `closed`
- **THEN** the proof is `CLEAN`

### Requirement: Grants never override protection
No retirement grant or attributed create SHALL override the protected set. The writer SHALL establish protected-family membership from the authoritative deployment record, not from caller input, and SHALL refuse the close if it cannot establish membership.

**Fail-first test:** `test_grant_never_overrides_protected_families`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: flynn family with a valid exact grant
- **WHEN** a close for a `flynn-*` deployment carries a valid exact grant naming it
- **THEN** zero DELETEs are sent

#### Scenario: fleet family with a valid exact grant
- **WHEN** a close for a `fleet-*` deployment carries a valid exact grant naming it
- **THEN** zero DELETEs are sent

#### Scenario: Family membership cannot be established
- **WHEN** the writer cannot read the authoritative deployment record needed to decide family membership
- **THEN** zero DELETEs are sent and the refusal is recorded

### Requirement: Closure proof needs a complete identity-bound census
`CLEAN` SHALL require, from every source at one common finalized height, a complete census bound to the exact deployment identity: the deployment read `closed`; every order created for it read `closed`; every group and lease created for it read `closed` or `insufficient_funds` (on escrow depletion Akash sets the group and lease to `insufficient_funds`, closes the deployment and orders, and rejects a later `MsgCloseDeployment`); and the escrow account of that exact deployment read `closed`. `insufficient_funds` counts as terminal only when the deployment, its orders and its escrow all read `closed`. Agreement on a subset SHALL NOT establish closure.

**Fail-first test:** `test_closure_proof_requires_complete_identity_bound_census`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Closed subset with a missing group or lease
- **WHEN** three sources agree that the groups and leases they return are closed, but a group or lease created for the deployment is missing from the result
- **THEN** the proof is `UNRESOLVED`

#### Scenario: Deployment ended for insufficient funds
- **WHEN** escrow depletion left the groups and leases in `insufficient_funds`, and the deployment, its orders and `escrow/v1` read `closed`
- **THEN** those groups and leases count as terminal and the proof can be `CLEAN`
- **AND** a group or lease in `insufficient_funds` while the deployment, an order or the escrow is not `closed` keeps the proof `UNRESOLVED`

#### Scenario: Closed escrow of another deployment
- **WHEN** the escrow record read closed belongs to a different deployment than the one being proven
- **THEN** the proof is `UNRESOLVED`

#### Scenario: No common finalized height
- **WHEN** the sources' reads are not all at one common finalized height
- **THEN** the proof is `UNRESOLVED`

### Requirement: No server-side close outside the writer
No Console service SHALL close a managed deployment outside the writer. Before the first paid create the writer SHALL verify that Console's `cleanup-stale-deployments` job (`StaleManagedDeploymentsCleanerService`, which closes unleased deployments older than about 10 minutes across all managed wallets, trial or not) is disabled for, or excludes, the bound wallet, and SHALL recheck this on every paid write and on every drain cycle while any deployment it created is unleased. If the cleaner covers a bound wallet, the writer SHALL send no further paid create or lease and SHALL alert. Console instances operated by Digital-Frontier-LDA or Borduas-Holdings SHALL refuse `DELETE /v1/deployments/{dseq}` from a key that is not bound to the deployment's project and wallet.

**Fail-first test:** `test_no_console_server_close_outside_the_writer`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Stale cleaner covers the wallet
- **WHEN** the pre-flight check finds `cleanup-stale-deployments` enabled for the bound non-trial wallet
- **THEN** the writer sends no create

#### Scenario: Cleaner re-enabled after pre-flight
- **WHEN** the cleaner is re-enabled for the bound wallet after the first paid create
- **THEN** the next paid write or drain cycle detects it, no further paid create or lease is sent, and an alert is raised

#### Scenario: Unleased deployment waits past the cleaner window
- **WHEN** a create stays unleased for longer than the cleaner's age threshold
- **THEN** no close reaches it except an exact close sent by the writer

#### Scenario: Unbound key on a self-hosted Console
- **WHEN** a self-hosted Console receives `DELETE /v1/deployments/{dseq}` from a key not bound to that deployment's project and wallet
- **THEN** it refuses and nothing is broadcast
