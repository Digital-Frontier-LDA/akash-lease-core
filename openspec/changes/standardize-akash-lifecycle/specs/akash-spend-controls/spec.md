# akash-spend-controls

## ADDED Requirements

### Requirement: Verified spend cap before first paid write
The writer SHALL verify deployed project write permissions, wallet binding, a non-trial account and an enforced spend cap before the first paid write. A cap qualifies only if it is enforced outside the caller: (a) the on-chain `DepositAuthorization` `spend_limits` (plural; read as `onchain_authz_spend_limits` in `funding.py`) granted to the writer's signer, never the singular `spend_limit`, which is a `uakt:0` decoy, read from finalized chain state on the bound chain; or (b) a Console project spend limit, only once Console is confirmed to enforce it server-side and it is read back from Console for the bound project. Until (b) is confirmed, only (a) qualifies. Because Console can reload or replace the same grant (automatic recharge), a per-grant read alone SHALL NOT satisfy the cap: the writer SHALL verify the exact funding path (granter, grantee and grant that pay for the write) and SHALL enforce an approved cumulative ceiling on the project's total spend, counting every refill, reload and replacement of the grant, and SHALL send no paid write once that ceiling would be exceeded.

**Additional fail-first test:** `test_cumulative_ceiling_survives_grant_reload`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass. Console funding, a caller-supplied deposit or a raw `deploy_credit` value alone SHALL NOT establish the cap.

**Fail-first test:** `test_first_paid_write_requires_verified_cap_permissions_and_binding`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Auto-funding with no verified cap
- **WHEN** a create is submitted for a project with no qualifying cap verified from its authoritative source
- **THEN** the writer sends no create

#### Scenario: Automatic recharge restores the grant
- **WHEN** cumulative spend has reached the approved ceiling and Console reloads or replaces the grant so its `spend_limits` read passes again
- **THEN** the writer sends no paid write and raises an alert

#### Scenario: Funding path differs
- **WHEN** the grant that would pay for the write is not the verified granter, grantee and grant
- **THEN** the writer sends no paid write

#### Scenario: Permissions or wallet binding not verified
- **WHEN** the deployed project's write permissions or wallet binding do not match the declared configuration
- **THEN** the writer sends no create

#### Scenario: Caller deposit or deploy credit only
- **WHEN** the only evidence of a cap is a caller-supplied deposit or a `deploy_credit` value
- **THEN** the writer sends no create

#### Scenario: Trial account
- **WHEN** the Console account is a trial account subject to trial auto-close
- **THEN** the writer sends no create

### Requirement: Runtime limits only where approved
The writer SHALL apply short-workload runtime limits only to workloads approved for them, SHALL verify each such limit separately (the enforcer SHALL support a `dry_run` that reports what it would close without closing), and SHALL retain the independent exact drain, including for unleased creates. Production and long-lived pools SHALL receive no short-workload runtime default.

**Fail-first test:** `test_runtime_limits_apply_only_where_approved`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Long-lived workload
- **WHEN** a create is submitted for a production or long-lived pool
- **THEN** no short-workload runtime limit is applied

#### Scenario: Unleased create
- **WHEN** a create succeeds but no lease is ever made
- **THEN** the independent drain still tracks the deployment until its exact closure is proven

#### Scenario: Enforcer dry run
- **WHEN** the runtime-limit enforcer runs with `dry_run`
- **THEN** it reports the deployments it would close and sends zero DELETEs

#### Scenario: Unapproved limit
- **WHEN** a caller requests a runtime limit for a workload not approved for one
- **THEN** the writer rejects the request and sends nothing

### Requirement: Paid writes need live verified enforcement
Each paid write SHALL proceed only when the spend cap and any applicable runtime limit are verified enforced by the deployed revision at the time of the write; otherwise the writer SHALL refuse before spending and keep the independent drain. A successful dry run SHALL NOT count as enforcement. A close that ends spending and disabling `autoTopUp` SHALL NOT be gated by spend-cap or runtime enforcement; they keep the exact-authority, project and wallet binding and protected-set checks and still go through the writer. When the writer finds the cap no longer enforced, it SHALL disable `autoTopUp` on every deployment for which it enabled it, each under a one-send claim, and SHALL alert. The disable SHALL fence or follow every earlier enable for that deployment: no read SHALL count as confirming `autoTopUp` off until every earlier enable has a final outcome, because a read after the disable can show off before an earlier enable lands. Until then the alert SHALL stay active and, where the writer holds exact close authority, it SHALL use the exact-close path. Each disable claim is bound to an observed enabled state: whenever a read ordered after all earlier settings outcomes shows `autoTopUp` enabled while the cap is not enforced, a new disable claim is allowed. If `autoTopUp` cannot be confirmed disabled (for example a disable is proven unable to land), the writer SHALL submit an exact close of that deployment under its authority, or for a protected deployment SHALL keep alerting until a person acts.

**Additional fail-first test:** `test_cap_lapse_disables_top_up_and_still_allows_close`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

**Fail-first test:** `test_paid_write_requires_live_verified_enforcement`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Enforcer passes dry run but is inactive when deployed
- **WHEN** the short-workload enforcer reports success in dry run but is not active in the deployed revision
- **THEN** the writer sends no paid write and the independent drain keeps tracking existing deployments

#### Scenario: Cap stops being enforced after preflight
- **WHEN** the spend cap verified at preflight is no longer enforced at the time of the paid write
- **THEN** the writer refuses before spending and the independent drain keeps running

#### Scenario: Close still allowed when the cap lapses
- **WHEN** the cap is not enforced and the drain asks to close an attributed, unprotected deployment
- **THEN** the writer sends the exact close after the authority, binding and protected-set checks

#### Scenario: Enabled autoTopUp when the cap lapses
- **WHEN** the writer finds the cap no longer enforced while `autoTopUp` is enabled on deployments it manages
- **THEN** it sends one disable request per deployment under a one-send claim and raises an alert

#### Scenario: Pending enable lands after the cap lapses
- **WHEN** an enable is still `PENDING` when the cap lapses and later lands enabled
- **THEN** the disable is ordered after that outcome, or a new disable claim is made once an ordered read shows `autoTopUp` enabled

#### Scenario: Read shows off while an earlier enable is unresolved
- **WHEN** after a cap-lapse disable a read shows `autoTopUp` off but an earlier enable is still `PENDING`
- **THEN** the deployment is not counted as disabled, the alert stays active, and the writer submits an exact close where it holds the authority

#### Scenario: Disable cannot land
- **WHEN** a cap-lapse disable is proven unable to land and an ordered read still shows `autoTopUp` enabled
- **THEN** the writer makes a new disable claim or submits an exact close of the deployment; a protected deployment keeps alerting

### Requirement: Credential binding rechecked on every paid write
On every paid write (create, lease, update, deposit, top-up setting and close), not only the first, the writer SHALL re-resolve the key's `(project_uuid, wallet, non_trial)` at dispatch and SHALL send nothing if any of them differs from the bound values.

**Fail-first test:** `test_every_paid_write_rechecks_project_wallet_and_non_trial`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Key rebound after the first write
- **WHEN** after a successful first write the key resolves to a different project UUID or wallet
- **THEN** the next paid write sends nothing and an alert is raised

#### Scenario: Account becomes trial
- **WHEN** the account resolves as trial at dispatch of a later paid write
- **THEN** the writer sends nothing
