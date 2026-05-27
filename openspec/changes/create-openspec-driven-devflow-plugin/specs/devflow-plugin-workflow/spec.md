## ADDED Requirements

### Requirement: Plugin shall use OpenSpec-first lifecycle
The `devflow` plugin SHALL treat OpenSpec proposal, design, specs, and tasks artifacts as the default source of truth for planning and implementation.

#### Scenario: User starts from a free-form requirement
- **WHEN** a user provides an unstructured requirement to `devflow`
- **THEN** the plugin guides exploration and requires the confirmed intent to be solidified through OpenSpec artifacts before implementation

#### Scenario: User has existing OpenSpec artifacts
- **WHEN** a user invokes a `devflow` stage with an existing OpenSpec change
- **THEN** the plugin reads the relevant proposal, design, specs, and tasks before producing docs or implementation actions

### Requirement: Plugin shall split workflow into stage skills
The plugin SHALL provide separate stage skills for planning, design, implementation, and quality validation, while keeping an orchestration entry that explains and dispatches the flow.

#### Scenario: User requests planning
- **WHEN** a user requests planning or document structure
- **THEN** the planning skill produces docs taxonomy, source ledger, and OpenSpec artifact mapping without implementing code

#### Scenario: User requests implementation
- **WHEN** a user requests implementation after apply approval
- **THEN** the implementation skill uses `tasks.md` as the execution plan and reports completed tasks, changed files, and validation results

### Requirement: Implementation shall require apply approval
The plugin MUST NOT execute implementation tasks until the user has approved entering the apply stage or explicitly asks to implement an apply-ready OpenSpec change.

#### Scenario: Change is not apply-ready
- **WHEN** the required OpenSpec artifacts are missing or incomplete
- **THEN** the plugin refuses implementation and reports the missing artifacts

#### Scenario: Change is apply-ready
- **WHEN** the OpenSpec change has completed required artifacts and the user asks to apply
- **THEN** the plugin may execute the approved tasks within the declared scope
