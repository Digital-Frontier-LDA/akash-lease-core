# akash-closure-proof

## ADDED Requirements

### Requirement: Exact retirement authority
The writer SHALL close a deployment only with the attributed original create or an explicitly signed exact retirement grant for the chain, project, owner and DSEQ, and SHALL recheck fresh authority at dispatch. Bulk, close-all or pattern matches SHALL grant no authority.

#### Scenario: Pattern match without grant
- **WHEN** a caller requests close of deployments matching a name or label pattern
- **THEN** the writer rejects the request
- **AND** zero DELETEs are sent

#### Scenario: Foreign lease on same DSEQ
- **WHEN** a close is requested for a DSEQ whose lease is owned by another project or owner
- **THEN** zero DELETEs are sent

### Requirement: Mandatory protected set
The writer SHALL apply a mandatory protected set to every close and SHALL refuse any close that reaches a protected deployment, whatever authority the caller presents.

#### Scenario: Protected deployment
- **WHEN** a close with a valid exact grant targets a protected DSEQ
- **THEN** zero DELETEs are sent and the refusal is recorded

### Requirement: Three-source closure proof
Closure SHALL be counted only when two independent finalized LCDs and one independent finalized RPC agree on the exact deployment, groups, leases and escrow being closed. Console acknowledgement, a 404, truncated pagination or an unread source SHALL NOT establish closure.

#### Scenario: Sources disagree or are incomplete
- **WHEN** any source returns 404, disagrees with the others, is stale, or a scan is truncated by a page or row cap
- **THEN** the proof is `UNRESOLVED`, never `CLEAN`

#### Scenario: All three sources agree
- **WHEN** two independent finalized LCDs and one independent finalized RPC report the exact deployment, groups and leases closed and escrow settled
- **THEN** the proof is `CLEAN`
