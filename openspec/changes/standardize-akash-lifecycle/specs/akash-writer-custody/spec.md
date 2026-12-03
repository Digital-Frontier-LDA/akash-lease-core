# akash-writer-custody

## ADDED Requirements

### Requirement: Writer-only credential custody
Only the authenticated trusted writer SHALL hold the project write key and mutation egress. PR code, ordinary CI, human shells, subprocesses and SDK callers SHALL receive no write-capable key or wallet credential, and the writer SHALL NOT pass the key to a child process.

#### Scenario: PR job attempts a paid write
- **WHEN** a pull-request CI job tries to create, lease or close a deployment
- **THEN** it has no write-capable credential
- **AND** zero writes reach the chain or Console

#### Scenario: Bypass path attempts a paid write
- **WHEN** a bare `akt` invocation, an MCP write tool or a direct-chain signer tries to pay outside the writer
- **THEN** no credential is available to it and zero writes occur

### Requirement: Read-only tooling uses the pinned asset
Operator and CI read-only tooling SHALL use the pinned `akt v1.1.2` release asset with a recorded SHA-256 per platform, and SHALL NOT be given a write-capable key. Console reads that need a write-capable key SHALL go through a trusted read endpoint.

#### Scenario: Unpinned binary
- **WHEN** a CI job runs an `akt` binary whose SHA-256 does not match the recorded artifact
- **THEN** the job fails before any request is made
