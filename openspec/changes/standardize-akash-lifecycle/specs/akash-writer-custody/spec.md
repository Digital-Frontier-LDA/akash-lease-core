# akash-writer-custody

## ADDED Requirements

### Requirement: Writer-only credential custody
Only the authenticated trusted writer SHALL hold the project write key and mutation egress. PR code, ordinary CI, human shells, subprocesses and SDK callers SHALL receive no write-capable key or wallet credential. The writer SHALL NOT pass the key to a child process by environment or argv, SHALL NOT follow a 3xx redirect with the key and SHALL strip `x-api-key` on any cross-origin request, and SHALL redact the key from errors and logs.

**Fail-first test:** `test_write_key_never_leaves_the_writer`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: PR job attempts a paid write
- **WHEN** a pull-request CI job tries to create, lease or close a deployment
- **THEN** it has no write-capable credential
- **AND** zero writes reach the chain or Console

#### Scenario: Bypass path attempts a paid write
- **WHEN** a bare `akt` invocation, an MCP write tool or a direct-chain signer tries to pay outside the writer
- **THEN** no credential is available to it and zero writes occur

#### Scenario: Child process
- **WHEN** the writer starts any child process
- **THEN** the key appears in neither the child's environment nor its argv

#### Scenario: Redirect or cross-origin request
- **WHEN** a Console request returns a 3xx redirect, or any request targets an origin other than the bound Console origin
- **THEN** the key is not sent to the new location

#### Scenario: Error and log redaction
- **WHEN** a request carrying the key fails and the error or request is logged
- **THEN** the logged text does not contain the key

### Requirement: Read-only tooling uses the pinned asset
Operator and CI read-only tooling SHALL use the pinned `akt v1.1.2` release asset with a recorded SHA-256 per platform, and SHALL NOT be given a write-capable key. Console reads that need a write-capable key SHALL go through a trusted read endpoint. A scan that reaches `akt`'s 100-page/10,000-row cap SHALL be treated as incomplete.

**Fail-first test:** `test_read_tooling_is_pinned_keyless_and_cap_aware`. It is written first and SHALL fail against the current caller before the requirement is implemented, then pass.

#### Scenario: Unpinned binary
- **WHEN** a CI job runs an `akt` binary whose SHA-256 does not match the recorded artifact
- **THEN** the job fails before any request is made

#### Scenario: akt given a write key
- **WHEN** a read-only job's environment contains a write-capable key
- **THEN** the job fails before invoking `akt`

#### Scenario: Scan hits the cap
- **WHEN** an `akt` scan reaches the 100-page/10,000-row cap with results remaining
- **THEN** the result is incomplete and no decision (closure, absence or ownership) is made from it
