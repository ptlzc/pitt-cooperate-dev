## ADDED Requirements

### Requirement: Orchestrator shall use a requirement ledger before fan-out
The `devflow_orchestrator` SHALL require a Requirement Ledger before invoking specialist agents for docs, design, implementation planning, or quality validation.

#### Scenario: Requirement ledger is missing
- **WHEN** no valid Requirement Ledger exists
- **THEN** the orchestrator reports the missing evidence and stops before generating final design or implementation output

#### Scenario: Requirement ledger exists
- **WHEN** a valid Requirement Ledger exists
- **THEN** the orchestrator passes it to specialist agents as the shared context and source mapping

### Requirement: Specialist agents shall declare input and output contracts
Each specialist agent SHALL define its responsibility, required inputs, expected outputs, edit permission, and handoff conditions.

#### Scenario: Agent completes its stage
- **WHEN** a specialist agent finishes a stage
- **THEN** it returns structured output that the next stage can consume without guessing hidden assumptions

### Requirement: Design handoff shall gate implementation
The workflow SHALL require a Design Handoff Packet before any implementation agent writes code or modifies project files.

#### Scenario: Design handoff is incomplete
- **WHEN** implementation is requested but architecture, detailed design, data/API contracts, or tasks are incomplete
- **THEN** the implementation agent refuses to proceed and lists the missing handoff items

#### Scenario: Design handoff is complete
- **WHEN** all handoff items are complete and the user applies the change
- **THEN** the implementation agent can execute tasks and report changed files and validation commands

### Requirement: Quality stage shall validate docs and delivery traceability
The quality stage SHALL validate docs hierarchy, `index.md` coverage, OpenSpec-to-doc traceability, task completion, and verification evidence.

#### Scenario: Quality validation finds gaps
- **WHEN** required docs, traceability links, task checkboxes, or validation evidence are missing
- **THEN** the quality agent reports blocking gaps and recommended fixes before final delivery
