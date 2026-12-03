# akash-lifecycle-authorization

## ADDED Requirements

### Requirement: Project-scoped authority
The trusted writer SHALL authenticate each caller and bind its authority to an exact project UUID, chain and wallet, and SHALL reject any request for another project, chain or wallet.

#### Scenario: Request names a different project
- **WHEN** an authenticated caller submits a create for a project UUID other than the one its authority is bound to
- **THEN** the writer rejects the request
- **AND** zero mutating requests are sent

### Requirement: Claim before send
The writer SHALL atomically persist and consume one durable ticket for each create and each separate lease, binding run/attempt, project, owner and exact request bytes, and SHALL check the ticket's fence and deadline before sending. Only the acknowledged winner of the claim SHALL send, and it SHALL send at most once.

#### Scenario: Two callers race over one ticket
- **WHEN** two callers submit the same run/attempt create concurrently
- **THEN** exactly one acknowledged winner sends exactly one create
- **AND** the other caller receives the existing ticket outcome and sends nothing

#### Scenario: Restart after claim
- **WHEN** the writer restarts after a ticket was claimed
- **THEN** no process can regain the spent ticket
- **AND** the outer caller retrying the same request causes zero additional sends

#### Scenario: Deadline passed
- **WHEN** a claimed ticket's deadline has passed before dispatch
- **THEN** the writer sends nothing and records the ticket as expired

### Requirement: Pending is an outcome
The writer SHALL treat a lost reply, timeout, malformed response or ambiguous 429/5xx on a mutating request as spent and `PENDING`, SHALL NOT retry it, and SHALL resolve it only by authenticated attribution of that exact request to finalized chain identity or authoritative proof that it cannot land. SDL, group or time matches SHALL be used for discovery only. An independent drain SHALL alert until no effect is proven or the exact deployment is closed.

#### Scenario: Committed create returns 502
- **WHEN** a create POST is committed on chain but the reply is a 502
- **AND** a sibling deployment matches the same SDL hash
- **THEN** the writer sends zero retries
- **AND** does not adopt the sibling deployment
- **AND** the outcome stays `PENDING` with an alert until exact attribution

### Requirement: Exact bid and lease authority
Before leasing, the writer SHALL bind the exact bid to owner, DSEQ, group, order, provider, price and denomination, SHALL enforce the approved price limit, and SHALL operate with auto-lease disabled and verified disabled on the deployed service.

#### Scenario: Provider changes
- **WHEN** the bid presented for lease names a different provider than the bound bid
- **THEN** zero lease POSTs are sent

#### Scenario: Bid exceeds ceiling
- **WHEN** the bid price exceeds the approved limit or uses a different denomination
- **THEN** zero lease POSTs are sent
