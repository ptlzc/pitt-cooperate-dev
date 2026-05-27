## 1. Shared Protocol and Templates

- [x] 1.1 Add `skills/devflow/references/change-impact-workflow.md` with the stage impact matrix, Change Impact Ledger schema, disposition actions, status values, and apply/quality gates.
- [x] 1.2 Update `skills/devflow/references/prompt-source.md` to include the change-impact workflow in the lifecycle protocol and required ledgers.
- [x] 1.3 Update `skills/devflow/references/agent-topology.md` so orchestrator and specialist handoffs include Change Impact Ledger responsibilities.
- [x] 1.4 Update `skills/devflow/templates/index-template.md` with a reusable Change Impact Ledger section.
- [x] 1.5 Update `managed-resources.json` to include the new change-impact reference file.

## 2. Stage Skill Updates

- [x] 2.1 Update `skills/devflow/SKILL.md` to explain the stage-change impact workflow and gate behavior.
- [x] 2.2 Update `skills/devflow-plan/SKILL.md` to emit Change Impact Ledger entries when requirements or source material change after downstream artifacts exist.
- [x] 2.3 Update `skills/devflow-design/SKILL.md` to mark impacted detailed design, data/API contracts, implementation plan, tasks, and validation when design assumptions change.
- [x] 2.4 Update `skills/devflow-apply/SKILL.md` to block implementation when high-impact Change Impact Ledger entries are unresolved.
- [x] 2.5 Update `skills/devflow-quality/SKILL.md` to validate change-impact closure and report missing analysis as blocking gaps.

## 3. Custom Agent Updates

- [x] 3.1 Update `agents/devflow-orchestrator.toml` to require impact analysis before downstream continuation.
- [x] 3.2 Update `agents/project-intake-mapper.toml` and `agents/docs-taxonomy-planner.toml` to identify requirement/source changes and affected docs paths.
- [x] 3.3 Update `agents/summary-design-agent.toml`, `agents/detailed-design-agent.toml`, and `agents/data-contract-agent.toml` to record design and contract impact entries.
- [x] 3.4 Update `agents/implementation-planner.toml` and `agents/implementation-agent.toml` to replan or block on unresolved impact entries.
- [x] 3.5 Update `agents/qa-acceptance-agent.toml` and `agents/docs-governor.toml` to validate impact closure and docs traceability.

## 4. Documentation and Examples

- [x] 4.1 Update `docs/4-实施计划/index.md` with the stage impact matrix and default disposition workflow.
- [x] 4.2 Update `docs/5-质量验收/index.md` with change-impact closure checks and final report evidence.
- [x] 4.3 Add a requirement-change example showing how a changed requirement propagates to design, data/API contracts, `tasks.md`, and validation evidence.

## 5. Validation and Sync

- [x] 5.1 Run plugin validation for `/Users/lizc/.codex-src/plugins/devflow`.
- [x] 5.2 Run skill validation for all five Devflow skills.
- [x] 5.3 Validate managed manifest JSON and custom agent TOML syntax.
- [x] 5.4 Run `python3 /Users/lizc/.codex-src/plugins/devflow/scripts/sync_home.py` and `--verify`.
- [x] 5.5 Confirm OpenSpec task completion and summarize remaining risks.
