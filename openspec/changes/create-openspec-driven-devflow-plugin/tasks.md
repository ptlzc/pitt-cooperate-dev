## 1. Scaffold Plugin

- [x] 1.1 Run `plugin-creator` scaffold for `devflow` with skills, scripts, assets, and personal marketplace entry.
- [x] 1.2 Update `~/plugins/devflow/.codex-plugin/plugin.json` metadata, display name, description, category, capabilities, keywords, and default prompts.
- [x] 1.3 Create `~/plugins/devflow/agents/` for managed custom agent definitions.
- [x] 1.4 Create `~/plugins/devflow/managed-resources.json` to declare shared skill, reference, template, script, and agent source files.

## 2. Implement Stage Skills

- [x] 2.1 Create `skills/devflow/SKILL.md` as the orchestration entry and workflow explanation skill.
- [x] 2.2 Create `skills/devflow-plan/SKILL.md` for requirement intake, OpenSpec artifact reading, docs taxonomy planning, and source ledger generation.
- [x] 2.3 Create `skills/devflow-design/SKILL.md` for概要设计、详细设计、数据库/API 契约和 Mermaid 图生成.
- [x] 2.4 Create `skills/devflow-apply/SKILL.md` for apply-approved implementation driven by `tasks.md`.
- [x] 2.5 Create `skills/devflow-quality/SKILL.md` for docs validation, traceability validation, task completion checks, and delivery reporting.

## 3. Implement Shared References and Templates

- [x] 3.1 Create `skills/devflow/references/prompt-source.md` with the OpenSpec-first lifecycle protocol.
- [x] 3.2 Create `skills/devflow/references/agent-topology.md` with orchestrator and specialist collaboration contracts.
- [x] 3.3 Create `skills/devflow/references/docs-taxonomy.md` with Chinese docs directory rules and `index.md` abstraction rules.
- [x] 3.4 Create `skills/devflow/references/managed-scope.md` describing source-of-truth, runtime copies, and sync rules.
- [x] 3.5 Create `skills/devflow/templates/docs-tree.md` with the default Chinese numbered `docs/` hierarchy.
- [x] 3.6 Create `skills/devflow/templates/index-template.md` and design document templates for requirement,概要设计,详细设计,数据契约,实施计划,质量验收.

## 4. Implement Custom Agents

- [x] 4.1 Create `agents/devflow-orchestrator.toml` to enforce Requirement Ledger, Design Handoff Packet, and apply gate.
- [x] 4.2 Create `agents/project-intake-mapper.toml` to extract requirements, sources, assumptions, unknowns, and traceability IDs.
- [x] 4.3 Create `agents/docs-taxonomy-planner.toml` to produce Chinese docs structure and `index.md` plans.
- [x] 4.4 Create `agents/summary-design-agent.toml` for architecture, module boundaries, and high-level Mermaid diagrams.
- [x] 4.5 Create `agents/detailed-design-agent.toml` for module details, workflows, interface contracts, and nonfunctional notes.
- [x] 4.6 Create `agents/data-contract-agent.toml` for database prototypes, ERD, API/data contracts, and migration notes.
- [x] 4.7 Create `agents/implementation-planner.toml` for PR slices, task dependencies, validation commands, and rollback notes.
- [x] 4.8 Create `agents/implementation-agent.toml` with write behavior restricted to apply-approved `tasks.md` scope.
- [x] 4.9 Create `agents/qa-acceptance-agent.toml` for test strategy, acceptance evidence, and risk register validation.
- [x] 4.10 Create `agents/docs-governor.toml` for docs consistency, Chinese directory validation, `index.md` coverage, and traceability matrix checks.

## 5. Sync and Validation

- [x] 5.1 Create `scripts/sync_home.py` to copy managed skills and agents into `$CODEX_HOME` without treating runtime copies as source-of-truth.
- [x] 5.2 Run plugin validation with `python3 scripts/validate_plugin.py ~/plugins/devflow` from the `plugin-creator` skill directory.
- [x] 5.3 Run skill validation for each generated skill where the local validator is available.
- [x] 5.4 Run `scripts/sync_home.py --verify` after sync to confirm runtime copies match managed source files.
- [x] 5.5 Confirm the personal marketplace entry can display `devflow` in Codex UI.

## 6. Acceptance Documentation

- [x] 6.1 Add a generated example docs plan using `docs/1-需求与范围/`, `docs/2-概要设计/`, `docs/3-详细设计/`, `docs/4-实施计划/`, and `docs/5-质量验收/`.
- [x] 6.2 Document how `docs/data-scene-collaboration-center.md` can be ingested as source material by `devflow-plan`.
- [x] 6.3 Produce a final implementation report listing created plugin files, validation commands, sync status, and remaining risks.
