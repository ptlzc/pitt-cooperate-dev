## ADDED Requirements

### Requirement: Workflow shall track stage changes with a Change Impact Ledger
The Devflow workflow SHALL record stage changes in a Change Impact Ledger before continuing downstream work.

#### Scenario: Requirement changes after design exists
- **WHEN** a user changes requirements after overview or detailed design has been produced
- **THEN** the workflow records a Change Impact Ledger entry that identifies the changed requirement, source evidence, affected design artifacts, affected tasks, required disposition actions, responsible stage, validation requirement, and status

#### Scenario: Design changes after implementation planning exists
- **WHEN** overview design, detailed design, or data/API contract changes after implementation planning exists
- **THEN** the workflow records affected implementation plan entries, `tasks.md` items, validation commands, and acceptance evidence before implementation continues

### Requirement: Workflow shall classify downstream impact by stage
The Devflow workflow SHALL use a default stage impact matrix to identify which downstream artifacts must be reviewed after a stage change.

#### Scenario: Requirement stage changes
- **WHEN** a requirement, source ledger, scope, assumption, or acceptance criterion changes
- **THEN** the workflow marks overview design, detailed design, data/API contracts, implementation plan, `tasks.md`, and quality evidence as requiring impact review unless the Change Impact Ledger records `no-impact` with evidence

#### Scenario: Data contract changes
- **WHEN** a data model, API contract, migration rule, or compatibility decision changes
- **THEN** the workflow marks related detailed design, implementation plan, `tasks.md`, tests, and acceptance evidence as requiring impact review

### Requirement: Workflow shall require explicit disposition actions
Every Change Impact Ledger entry SHALL include a disposition action selected from a controlled set.

#### Scenario: Downstream artifact requires update
- **WHEN** a stage change invalidates or changes a downstream artifact
- **THEN** the ledger records `revise`, `replan`, or `revalidate` for the affected artifact and assigns a responsible stage or agent

#### Scenario: Stage change has no downstream impact
- **WHEN** a stage change is judged not to affect a downstream artifact
- **THEN** the ledger records `no-impact` and includes the evidence used for that judgment

#### Scenario: Impact is deferred
- **WHEN** a downstream impact is intentionally not handled in the current change
- **THEN** the ledger records `defer`, the risk, the owner, and the future trigger condition

### Requirement: Apply stage shall block on unresolved high-impact stage changes
The Devflow apply workflow MUST NOT continue implementation while high-impact stage changes remain unresolved.

#### Scenario: Unresolved requirement impact exists
- **WHEN** `devflow-apply` finds a Change Impact Ledger entry from requirements with status other than `closed` or `accepted`
- **THEN** it refuses implementation and reports the affected artifacts and required disposition actions

#### Scenario: All impacts are resolved
- **WHEN** all high-impact ledger entries are `closed` or `accepted`
- **THEN** `devflow-apply` may continue with the approved `tasks.md` scope

### Requirement: Quality stage shall validate change impact closure
The Devflow quality workflow SHALL validate that stage changes have been analyzed, dispositioned, and reflected in affected artifacts.

#### Scenario: Quality finds missing impact analysis
- **WHEN** changed requirements, design, contracts, tasks, or validation evidence exist without corresponding Change Impact Ledger entries
- **THEN** `devflow-quality` reports a blocking gap before final delivery

#### Scenario: Quality finds complete impact closure
- **WHEN** each stage change has affected artifacts, disposition actions, validation evidence, and closed or accepted status
- **THEN** `devflow-quality` includes change-impact closure in the delivery report

### Requirement: Stage skills shall surface impact workflow in their output contracts
The Devflow stage skills SHALL include change-impact handling in their workflow and output contracts.

#### Scenario: Planning skill receives changed requirements
- **WHEN** `devflow-plan` receives revised requirements or source material after design or implementation planning exists
- **THEN** it outputs a Change Impact Ledger and recommends which downstream design or task artifacts must be regenerated or reviewed

#### Scenario: Design skill receives changed design assumptions
- **WHEN** `devflow-design` changes architecture, detailed workflow, or contract assumptions
- **THEN** it updates the Design Handoff Packet with impacted tasks, validation commands, and downstream review status
