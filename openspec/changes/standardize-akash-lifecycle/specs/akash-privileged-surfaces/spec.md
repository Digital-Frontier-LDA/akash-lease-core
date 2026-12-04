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
