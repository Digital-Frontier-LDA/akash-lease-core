# akash-spend-controls

## ADDED Requirements

### Requirement: Verified spend cap before first paid write
The writer SHALL verify deployed project write permissions, wallet binding and a server-enforced spend cap before the first paid write. Console funding and a caller-supplied deposit SHALL NOT establish the cap.

#### Scenario: Auto-funding with no verified cap
- **WHEN** a create is submitted for a project whose server-enforced spend cap has not been verified
- **THEN** the writer sends no create

### Requirement: Runtime limits only where approved
The writer SHALL apply short-workload runtime limits only to workloads approved for them, SHALL verify each such limit separately, and SHALL retain the independent exact drain, including for unleased creates. Production and long-lived pools SHALL receive no short-workload runtime default.

#### Scenario: Long-lived workload
- **WHEN** a create is submitted for a production or long-lived pool
- **THEN** no short-workload runtime limit is applied

#### Scenario: Unleased create
- **WHEN** a create succeeds but no lease is ever made
- **THEN** the independent drain still tracks the deployment until its exact closure is proven
