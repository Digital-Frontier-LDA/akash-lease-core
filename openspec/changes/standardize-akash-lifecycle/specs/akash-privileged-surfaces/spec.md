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
- **WHEN** an update PUT returns 429, 5xx, 400, 404, 408, 422 or no response
- **THEN** zero retries are sent and the outcome is `PENDING`

### Requirement: Lease access credentials are exact-scoped
Issuing provider access credentials (`POST /v1/create-jwt-token`, `POST /v1/certificates`, `MsgCreateCertificate`) SHALL be done only by the trusted writer, SHALL be scoped to the exact owned lease (owner, DSEQ, GSEQ, OSEQ, provider), and SHALL NOT grant `lease-shell` or `send-manifest` access to other leases on the wallet.

**Fail-first test:** `test_lease_access_credential_is_exact_scoped`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Credential for a foreign lease
- **WHEN** a caller requests a JWT or certificate for a lease not attributed to its project
- **THEN** none is issued

#### Scenario: Wallet-wide credential
- **WHEN** a credential request has no exact lease scope
- **THEN** none is issued

#### Scenario: Certificate created outside the writer
- **WHEN** a caller or prototype script calls `POST /v1/certificates` directly
- **THEN** it has no credential to do so and no certificate is created

#### Scenario: Caller outside the writer
- **WHEN** PR code, ordinary CI or an SDK caller tries to create a JWT or certificate directly
- **THEN** it has no credential to do so and nothing is issued

### Requirement: Deposits and top-up are writer-only and capped
Deposits (`POST /v1/deposit-deployment`) and automatic top-up (`autoTopUp` on create, and standalone through `POST`/`PATCH /v2/deployment-settings`) SHALL be performed only by the trusted writer, only for an attributed deployment, within the verified spend cap, at most once per ticket and with no retry on an ambiguous response.

**Fail-first test:** `test_deposit_and_top_up_are_writer_only_and_capped`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Deposit beyond the cap
- **WHEN** a deposit would exceed the verified spend cap
- **THEN** zero deposit requests are sent

#### Scenario: autoTopUp requested by a caller
- **WHEN** a create request enables `autoTopUp` without an approved top-up policy within the cap
- **THEN** the writer rejects the request and sends nothing

#### Scenario: Ambiguous deposit response
- **WHEN** a deposit returns 429, 5xx, 400, 404, 408, 422 or no response
- **THEN** zero retries are sent and the outcome is `PENDING`

### Requirement: Durable one-send claim for close, update and deposit
Close, in-place update, deposit and a standalone `autoTopUp` setting change SHALL each use a durable one-send claim, like create and lease, so that concurrent requests and a restart send at most one request for the same operation. Tests SHALL inject commit-then-lost-reply and resubmit through the public entry point, not only check the HTTP retry loop.

**Fail-first test:** `test_close_update_deposit_send_once_across_callers_and_restart`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Concurrent requests
- **WHEN** two callers submit the same authorized close, update or deposit (it passes the authority and protected-set checks) at the same time, on an unclaimed claim
- **THEN** exactly one request is sent; an unauthorized or protected request still sends zero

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

### Requirement: Standalone autoTopUp is sent once and read back
A standalone `autoTopUp` change (`POST`/`PATCH /v2/deployment-settings`) SHALL be sent only by the writer under a one-send claim, only within an approved top-up policy and the verified cap. Disabling `autoTopUp` SHALL be allowed without an active policy or verified cap, under the same one-send claim and exact authority. A lost or ambiguous settings change SHALL stay `PENDING` and SHALL never be resent; `/v2/deployment-settings` is an off-chain Console database write with no chain transaction, finalized height or settings revision, so it is resolved only by Console's authoritative record of that exact request's final outcome, or by authoritative proof that the request cannot land. A plain read of the setting that may predate the request's outcome SHALL NOT resolve it; without such a record the change stays `PENDING` with its alert, and if it could leave `autoTopUp` on while the cap is not enforced, the writer uses the exact-close path in `akash-spend-controls`.

**Fail-first test:** `test_auto_top_up_setting_sends_once_with_read_back`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Lost reply on the settings change
- **WHEN** the settings `PATCH` is sent and its reply is lost
- **THEN** zero further settings requests are sent and the outcome stays `PENDING`
- **AND** a read that may predate the request's outcome does not resolve it; only Console's authoritative record of that request's final outcome, or proof it cannot land, does

#### Scenario: Disable without an active policy
- **WHEN** a top-up policy is revoked while `autoTopUp` is enabled on a deployment
- **THEN** the writer may send one disable request under a one-send claim without a policy or verified cap

#### Scenario: Top-up enabled outside the policy
- **WHEN** a caller asks to enable `autoTopUp` for a deployment with no approved top-up policy
- **THEN** zero settings requests are sent

### Requirement: Wallet probes mint no shell credential
Resolving the account or wallet address, or any other internal probe, SHALL use a read endpoint and SHALL NOT mint a JWT with `scope=["shell"]` or any wallet-wide provider credential.

**Fail-first test:** `test_wallet_probe_mints_no_shell_jwt`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Account address lookup
- **WHEN** the writer or an adapter resolves the wallet's account address
- **THEN** zero calls are made to `POST /v1/create-jwt-token`

#### Scenario: Probe asks for a shell scope
- **WHEN** any code path requests a JWT with `scope=["shell"]` without an exact lease scope
- **THEN** none is issued
