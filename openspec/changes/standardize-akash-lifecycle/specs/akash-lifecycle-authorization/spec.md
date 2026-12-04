# akash-lifecycle-authorization

## ADDED Requirements

### Requirement: Project-scoped authority
The trusted writer SHALL authenticate each caller and bind its authority to an exact project UUID, chain ID and wallet, SHALL reject any request for another project, chain or wallet, and SHALL NOT fall back to another key or account (for example a numbered Console key) on any response, including 402 and 5xx.

**Fail-first test:** `test_authority_rejects_foreign_project_chain_wallet_and_never_falls_back`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Request names a different project
- **WHEN** an authenticated caller submits a create for a project UUID other than the one its authority is bound to
- **THEN** the writer rejects the request
- **AND** zero mutating requests are sent

#### Scenario: Wrong wallet or chain
- **WHEN** a request names the bound project but a different wallet or chain ID
- **THEN** the writer rejects the request and zero mutating requests are sent

#### Scenario: Unauthenticated caller
- **WHEN** a caller without valid authentication submits any mutating request
- **THEN** the writer rejects it and zero mutating requests are sent

#### Scenario: No account fallback
- **WHEN** a create sent with the bound key receives a 402 or 5xx
- **THEN** the writer sends nothing with any other key or account
- **AND** the outcome follows the pending rules

### Requirement: Claim before send
The writer SHALL atomically persist and consume one durable ticket for each create and each separate lease, binding run/attempt, project, owner and exact request bytes, and SHALL recheck the ticket's fence and deadline at the final dispatch boundary immediately before sending. Only the acknowledged winner of the claim SHALL send, and it SHALL send at most once.

**Fail-first test:** `test_claim_one_shot_create_and_lease_tickets`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Two callers race over one ticket
- **WHEN** two callers submit the same run/attempt create concurrently for a ticket that is unclaimed and valid
- **THEN** exactly one acknowledged winner passes the dispatch checks and sends exactly one create
- **AND** the other caller receives the existing ticket outcome and sends nothing

#### Scenario: Restart after claim
- **WHEN** the writer restarts after a ticket was claimed
- **THEN** no process can regain the spent ticket
- **AND** the outer caller retrying the same request causes zero additional sends

#### Scenario: Lease ticket retried
- **WHEN** a caller retries a lease whose ticket has already been consumed
- **THEN** zero additional lease POSTs are sent and the existing outcome is returned

#### Scenario: Claim commit unacknowledged
- **WHEN** the durable store does not acknowledge the claim commit, or its result is unknown
- **THEN** zero sends occur

#### Scenario: Request bytes changed
- **WHEN** a request reuses a run/attempt ticket with request bytes that differ from the bound bytes
- **THEN** the writer rejects it and zero sends occur

#### Scenario: Fence or deadline fails at dispatch
- **WHEN** the fence has advanced or the deadline has passed between claim and the final dispatch check
- **THEN** the writer sends nothing and records the ticket as expired or fenced

### Requirement: Pending is an outcome
The writer SHALL treat a lost reply, transport timeout or EOF, malformed response (including a malformed 200), 429, 5xx or any other non-2xx response (including 400, 404, 408 and 422) on a sent mutating request as spent and `PENDING`, unless authoritative evidence shows the request was rejected before anything was broadcast, SHALL NOT retry it, and SHALL resolve it only by authenticated attribution of that exact request to finalized chain identity or authoritative proof that it cannot land. SDL, group or time matches without the ticket's on-chain token SHALL be used for discovery only. An independent drain SHALL alert until no effect is proven (the request is proven unsent or authoritatively proven unable to land) or three-source closure of the exact deployment is proven as defined in `akash-closure-proof`; a single-source close report SHALL NOT clear it. For an on-chain mutation that creates no deployment (lease, update, deposit), the item SHALL clear only once that exact request is attributed to finalized chain state and bound to a live, unfenced run, or proven unable to land. A `PENDING` lease that lands after its run or ticket was fenced or expired SHALL NOT clear on attribution: its deployment is marked `cleanup_only` and closed under its exact authority with three-source closure proof (a protected deployment keeps alerting). A top-up setting change is an off-chain Console write and clears only under `akash-privileged-surfaces`; a `PENDING` enable that lands after a cap lapse or fence is disabled or its deployment closed under `akash-spend-controls`. The drain SHALL NOT clear a pending item on a 404 or ticket expiry alone.

**Fail-first test:** `test_ambiguous_mutation_stays_pending_without_retry`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

**Additional fail-first test:** `test_retirement_grant_does_not_resolve_the_original_create`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Committed create returns 502
- **WHEN** a create POST is committed on chain but the reply is a 502
- **AND** a sibling deployment matches the same SDL hash
- **THEN** the writer sends zero retries
- **AND** does not adopt the sibling deployment
- **AND** the outcome stays `PENDING` with an alert until exact attribution

#### Scenario: Transport timeout or EOF
- **WHEN** a create or lease POST times out or the connection ends before a response
- **THEN** zero retries are sent and the outcome is `PENDING`

#### Scenario: Malformed 200
- **WHEN** a mutating request returns 200 with a body that does not parse to the expected result
- **THEN** zero retries are sent and the outcome is `PENDING`

#### Scenario: 429 on a mutation
- **WHEN** a create or lease POST returns 429
- **THEN** zero retries are sent and the outcome is `PENDING`

#### Scenario: Post-commit 4xx
- **WHEN** a create, lease, update or deposit is committed on chain but the reply is 400, 404, 408 or 422 (for example because Console's read-back or `sendManifest` failed after the commit)
- **THEN** zero retries are sent and the outcome is `PENDING`

#### Scenario: Ambiguous lease POST
- **WHEN** a lease POST returns an ambiguous response
- **THEN** zero lease retries are sent and the lease outcome is `PENDING`

#### Scenario: Late chain inclusion with the ticket token
- **WHEN** a create that was recorded `PENDING` is later attributed under the rules of "A create success binds only its exact finalized transaction" (including, where the reply contained a DSEQ, that DSEQ matching)
- **THEN** the deployment is marked `cleanup_only`
- **AND** if it is not in the protected set, an exact close is submitted under that attribution; otherwise zero DELETEs are sent, the refusal is recorded and the alert stays active
- **AND** zero lease POSTs are sent for it

#### Scenario: Late token match conflicts with the reply DSEQ
- **WHEN** Console's reply contained DSEQ X and a later finalized create carrying the token has DSEQ Y
- **THEN** zero closes are sent under the ticket's authority and the ticket stays `PENDING` with its alert

#### Scenario: Late chain inclusion found only by SDL, group or time
- **WHEN** a pending create's possible deployment is found only by an SDL, group or time match, without this ticket's token
- **THEN** zero closes are sent under the ticket's authority
- **AND** a signed exact retirement grant naming that DSEQ MAY authorize cleanup of that DSEQ only; it SHALL NOT resolve the original create
- **AND** the original create stays `PENDING` and alerting until it is attributed and its closure is proven, or no effect is proven

#### Scenario: Candidate closed under a grant while the original create is unresolved
- **WHEN** a signed exact retirement grant names a candidate DSEQ and the writer closes it with three-source closure proven
- **AND** the original create has neither been attributed to that DSEQ nor been proven to have had no effect
- **THEN** the original create stays `PENDING` and its alert stays active
- **AND** the drain keeps looking for the original create's deployment

#### Scenario: Pending lease lands after its run was fenced
- **WHEN** a `PENDING` lease is later attributed on chain but its run or ticket was already fenced or expired
- **THEN** the alert does not clear on attribution; the deployment is marked `cleanup_only` and closed under its exact authority until three-source closure is proven, or keeps alerting if protected

#### Scenario: Drain refuses to clear on 404 or expiry
- **WHEN** the drain sees a 404 for a pending deployment, or the ticket deadline expires
- **THEN** the item stays pending and alerting until it is proven unsent, authoritatively proven unable to land, or three-source closure of its attributed deployment is proven

### Requirement: Exact bid and lease authority
Before leasing, the writer SHALL bind the exact bid ID (owner, DSEQ, GSEQ, OSEQ, provider and BSEQ), price and denomination, SHALL enforce the approved price limit and the vetted-provider allowlist, and SHALL operate with auto-lease disabled. Auto-lease being disabled on the deployed service SHALL be verified by an observable check before the first paid create.

**Fail-first test:** `test_lease_binds_exact_bid_and_auto_lease_is_observably_off`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Provider changes
- **WHEN** the bid presented for lease names a different provider than the bound bid
- **THEN** zero lease POSTs are sent

#### Scenario: Bid exceeds ceiling
- **WHEN** the bid price exceeds the approved limit or uses a different denomination
- **THEN** zero lease POSTs are sent

#### Scenario: BSEQ differs
- **WHEN** the bid matches on owner, DSEQ, GSEQ, OSEQ and provider but has a different BSEQ
- **THEN** zero lease POSTs are sent

#### Scenario: Provider not on the allowlist
- **WHEN** the selected bid's provider is not on the vetted-provider allowlist
- **THEN** zero lease POSTs are sent

#### Scenario: Auto-lease observed enabled
- **WHEN** the pre-flight check observes that the deployed service would auto-lease a create
- **THEN** the writer sends no create

### Requirement: Dispatch fence holds at the transport
Every writer SHALL enforce the fence and deadline in the actual transport it uses, so that no HTTP request byte leaves the process after the deadline has passed or the fence has been revoked, including when DNS resolution or the TLS handshake is slow. The test SHALL exercise the real transport, not a clock advanced before the send callback.

**Fail-first test:** `test_dispatch_fence_holds_at_the_transport`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: DNS or TLS paused past the deadline
- **WHEN** DNS resolution or the TLS handshake is held until after the ticket deadline expires
- **THEN** zero HTTP request bytes are sent

#### Scenario: Fence revoked during connect
- **WHEN** the fence is revoked while the connection is being set up
- **THEN** zero HTTP request bytes are sent and the ticket is recorded as fenced

### Requirement: A create success binds only its exact finalized transaction
Console (`POST /v1/deployments`) assigns the DSEQ and signs `MsgCreateDeployment` server-side. Token presence, owner and height alone can match a different finalized create, so attribution SHALL use the strongest evidence available:

- **Synchronous reply.** When Console's synchronous response supplies the signed transaction reference (from `signTx`), the writer SHALL record it and SHALL attribute the create only to the finalized transaction with that exact reference, whose `MsgCreateDeployment` carries this ticket's token on the bound chain, wallet and project and matches the reply's DSEQ.
- **Lost or reference-less reply.** Before sending, the writer SHALL mint an exclusive, non-reusable writer token for the ticket, durably record it with `pre_send_height` and the exact submitted artifact (the SDL bytes and their hash), and stamp it into the SDL as the placement profile name under `profiles.placement`, which Akash carries into the on-chain group name. The writer SHALL verify on the finalized create that every group name carries the token; if it does not, the create is not attributable and stays `PENDING`. A create SHALL then be attributed only when exactly one finalized `MsgCreateDeployment` on the bound chain, by the bound wallet for the bound project, above `pre_send_height`, carries the token, matches the recorded artifact, and has a complete group census whose every group matches the submitted groups. When the reply returned a DSEQ without a usable `signTx` reference, that DSEQ SHALL equal the matched create's DSEQ; if it conflicts, the writer SHALL bind nothing and the ticket SHALL stay `PENDING` with its alert.

Console's reply alone SHALL NOT attribute a create. A token SHALL never be reissued or reused by any ticket. When more than one finalized create carries the token, or any part of the match is unproven, the writer SHALL bind nothing and the ticket SHALL stay `PENDING` with its alert. A success whose finalized create lacks the token, including another create for the same SDL, SHALL bind nothing.

**Fail-first test:** `test_create_success_binds_only_the_exact_finalized_transaction`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

**Additional fail-first test:** `test_attribution_requires_exclusive_token_artifact_and_tx_reference`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Wrong finalized transaction
- **WHEN** a create returns a well-formed success whose finalized transaction is not this ticket's transaction
- **THEN** no deployment is bound, and zero lease and zero close requests are sent
- **AND** the ticket stays `PENDING` with its alert

#### Scenario: Another create for the same SDL
- **WHEN** a create returns a well-formed success pointing to a finalized create for the same SDL whose on-chain groups do not carry this ticket's token
- **THEN** no deployment is bound, and zero lease and zero close requests are sent
- **AND** the ticket stays `PENDING` with its alert

#### Scenario: Console reply DSEQ without the token
- **WHEN** Console replies with a DSEQ whose finalized groups do not carry this ticket's token, or whose create height is not above `pre_send_height`
- **THEN** no deployment is bound and zero lease and zero close requests are sent

#### Scenario: Another finalized create carries the same token
- **WHEN** two finalized creates carry this ticket's token, or one carries it but does not match the recorded artifact or the complete group census
- **THEN** no deployment is bound, and zero lease and zero close requests are sent
- **AND** the ticket stays `PENDING` with its alert

#### Scenario: Transaction reference present but different
- **WHEN** Console's synchronous response supplies a signed transaction reference and the finalized create carrying the token has a different reference
- **THEN** no deployment is bound and the ticket stays `PENDING` with its alert

#### Scenario: Reply DSEQ conflicts with the token match
- **WHEN** Console's reply returns a DSEQ but no usable `signTx` reference
- **AND** exactly one finalized create carries the token and matches the artifact and group census, but under a different DSEQ
- **THEN** no deployment is bound, and zero lease and zero close requests are sent
- **AND** the ticket stays `PENDING` with its alert

#### Scenario: Token matched on another chain, wallet or project
- **WHEN** a finalized create carrying the token is found on a chain, wallet or project other than the bound ones
- **THEN** no deployment is bound and the ticket stays `PENDING` with its alert

#### Scenario: Token reuse refused
- **WHEN** any ticket would be issued a token that was already issued
- **THEN** the writer refuses to mint it and sends nothing

#### Scenario: Token stamped before send
- **WHEN** the writer sends a create
- **THEN** the submitted SDL carries the ticket's token, and the token, `pre_send_height` and the exact submitted artifact were durably recorded before the first request byte
