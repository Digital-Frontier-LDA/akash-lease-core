# akash-privileged-surfaces

## ADDED Requirements

### Requirement: In-place deployment update goes through the writer
An in-place update (`PUT /v1/deployments/{dseq}`, `MsgUpdateDeployment`) SHALL be sent only by the trusted writer, under the same exact authority as a close (attributed create or exact grant, protected set, fresh authority at dispatch), at most once and with no retry on an ambiguous response.

**Fail-first test:** `test_update_requires_exact_authority_and_sends_once`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Update of an unattributed DSEQ
- **WHEN** a caller requests an update for a DSEQ with no attributed create or exact grant
- **THEN** zero PUTs are sent

#### Scenario: Update of a protected DSEQ
- **WHEN** an update targets a protected deployment
- **THEN** zero PUTs are sent

#### Scenario: Ambiguous update response
- **WHEN** an update PUT returns 429, 5xx or no response
- **THEN** zero retries are sent and the outcome is `PENDING`

### Requirement: Lease access credentials are exact-scoped
Issuing provider access credentials (`POST /v1/create-jwt-token`, `MsgCreateCertificate`) SHALL be done only by the trusted writer, SHALL be scoped to the exact owned lease (owner, DSEQ, GSEQ, OSEQ, provider), and SHALL NOT grant `lease-shell` or `send-manifest` access to other leases on the wallet.

**Fail-first test:** `test_lease_access_credential_is_exact_scoped`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Credential for a foreign lease
- **WHEN** a caller requests a JWT or certificate for a lease not attributed to its project
- **THEN** none is issued

#### Scenario: Wallet-wide credential
- **WHEN** a credential request has no exact lease scope
- **THEN** none is issued

#### Scenario: Caller outside the writer
- **WHEN** PR code, ordinary CI or an SDK caller tries to create a JWT or certificate directly
- **THEN** it has no credential to do so and nothing is issued

### Requirement: Deposits and top-up are writer-only and capped
Deposits (`POST /v1/deposit-deployment`) and automatic top-up (`autoTopUp`) SHALL be performed only by the trusted writer, only for an attributed deployment, within the verified spend cap, at most once per ticket and with no retry on an ambiguous response.

**Fail-first test:** `test_deposit_and_top_up_are_writer_only_and_capped`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Deposit beyond the cap
- **WHEN** a deposit would exceed the verified spend cap
- **THEN** zero deposit requests are sent

#### Scenario: autoTopUp requested by a caller
- **WHEN** a create request enables `autoTopUp` without an approved top-up policy within the cap
- **THEN** the writer rejects the request and sends nothing

#### Scenario: Ambiguous deposit response
- **WHEN** a deposit returns 429, 5xx or no response
- **THEN** zero retries are sent and the outcome is `PENDING`

### Requirement: Durable one-send claim for close, update and deposit
Close, in-place update and deposit SHALL each use a durable one-send claim, like create and lease, so that concurrent requests and a restart send at most one request for the same operation. Tests SHALL inject commit-then-lost-reply and resubmit through the public entry point, not only check the HTTP retry loop.

**Fail-first test:** `test_close_update_deposit_send_once_across_callers_and_restart`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Concurrent requests
- **WHEN** two callers submit the same close, update or deposit at the same time
- **THEN** exactly one request is sent

#### Scenario: Commit then lost reply, resubmitted
- **WHEN** a close, update or deposit is committed but its reply is lost, and the caller resubmits through the public entry point
- **THEN** zero further requests are sent and the outcome is `PENDING`

#### Scenario: Restart then resubmit
- **WHEN** the writer restarts after the claim and the operation is resubmitted
- **THEN** zero further requests are sent

### Requirement: Issued credentials enforce the requested scope
The writer SHALL verify that a credential issued for a valid exact request cannot reach another lease or an unapproved operation, and SHALL refuse issuance when the upstream credential cannot enforce the requested scope.

**Fail-first test:** `test_issued_credential_cannot_reach_other_leases_or_operations`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Valid credential used against another lease
- **WHEN** a credential issued for one exact lease is presented to another lease on the same wallet
- **THEN** the access is refused

#### Scenario: Valid credential used for an unapproved operation
- **WHEN** a credential issued for an approved operation is used for `lease-shell` or `send-manifest` that was not approved
- **THEN** the access is refused

#### Scenario: Upstream cannot enforce the scope
- **WHEN** the upstream JWT or certificate mechanism cannot restrict the credential to the requested lease and operation
- **THEN** no credential is issued
