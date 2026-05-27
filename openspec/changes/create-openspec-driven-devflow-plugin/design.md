## Context

当前仓库已经包含 `openspec/`、`docs/` 和由 Excel sheet 转换出的功能梳理文档，但缺少一套可复用的插件来规范“需求输入 → 探索澄清 → OpenSpec 固化 → 中文工程文档 → 实施 → 验收”的完整流程。目标 plugin 应类似 `$restruct`：以 skill 作为入口，以 references 固化协议，以 custom agents 处理专业阶段，以 managed manifest 管理共享资源。

约束：
- `docs/` 下目录名称和文档内容必须使用中文，允许 `index.md` 作为固定索引文件名。
- plugin 默认以 OpenSpec 的 proposal/design/specs/tasks 作为规格和任务源。
- 用户确认前只探索和固化方案；用户 apply 后才进入实现。
- 可拆成多个 skill 区分规划、设计、实施和验收阶段。

## Goals / Non-Goals

**Goals:**
- 创建 `devflow` plugin 的实现方案，包含多 skill、多 agent、references、templates、managed manifest 和同步脚本。
- 固化 OpenSpec-first 生命周期：探索澄清后用 `$openspec-propose` 生成 artifacts，用户 apply 后执行任务。
- 规范中文 docs 目录树、`index.md` 抽象层级、文档模板和追踪矩阵。
- 定义多 agent 的职责、输入输出、协作门禁和交付报告。

**Non-Goals:**
- 不在 proposal 阶段直接创建 plugin 文件。
- 不替代 OpenSpec CLI；plugin 只编排和固化基于 OpenSpec 的工作流。
- 不规定具体业务系统技术栈。

## Decisions

### Decision 1: 使用 `devflow` 作为 plugin 名称

`devflow` 足够短，语义覆盖开发生命周期，不与 `$restruct` 的重构审计职责重叠。备选名称 `software-flow` 更直白但较长，`docflow` 又过度偏文档，无法覆盖 apply 实施阶段。

### Decision 2: 拆分为阶段 skill，而不是单一入口

plugin SHALL 包含：
- `devflow-plan`: 需求材料整理、OpenSpec artifacts 读取、docs 目录规划。
- `devflow-design`: 概要设计、详细设计、数据/API 契约文档生成。
- `devflow-apply`: 在用户 apply 后执行实现任务。
- `devflow-quality`: 验证文档结构、追踪矩阵、测试和验收结果。

同时保留 `devflow` 总入口 skill，用于解释流程、分派阶段和给出下一步命令。

### Decision 3: docs 目录使用中文编号树

目录名称使用“编号-中文标题”，例如 `docs/1-需求与范围/1.1-业务背景/index.md`。这样既保留稳定排序，又满足中文目录要求。每个目录必须有 `index.md`，其描述粒度必须介于父目录和子目录之间。

### Decision 4: OpenSpec artifacts 是默认输入源

`proposal.md`、`design.md`、`specs/**/*.md`、`tasks.md` 是 plugin 的默认 source of truth。用户直接给自由文本时，先由探索/规划阶段形成需求 ledger；确认后仍需通过 `$openspec-propose` 固化，再由 apply 阶段实施。

### Decision 5: agent 采用阶段门禁

`devflow_orchestrator` 先要求 `project_intake_mapper` 形成 Requirement Ledger，再调用 docs、设计、数据契约、实施计划、质量验收等 specialist agents。没有有效 ledger 时不得进入实现阶段；没有用户 apply 许可时不得执行写代码任务。

## Risks / Trade-offs

- 中文目录包含特殊字符可能影响部分脚本处理 → 统一使用 UTF-8，并以编号前缀保证排序。
- 多 skill 增加维护成本 → 使用 shared references 和 managed manifest 避免协议漂移。
- agent 输出可能与 OpenSpec artifacts 不一致 → 通过 Traceability Matrix 记录每个文档/任务来源。
- apply 阶段误改未授权文件 → `devflow-apply` 必须以 `tasks.md` 和用户确认作为写入门禁。

## Migration Plan

1. 使用 `plugin-creator` scaffold `devflow` plugin。
2. 添加阶段 skill、custom agents、references、templates、managed manifest 和同步脚本。
3. 更新个人 marketplace entry。
4. 运行 plugin validation。
5. 运行同步脚本，将 skill 和 agents 部署到 `$CODEX_HOME`。

Rollback：删除或停用 marketplace entry，并移除 `~/plugins/devflow` 及同步到 `$CODEX_HOME` 的运行副本。

## Open Questions

- 默认 plugin source 放在 `~/plugins/devflow`，并通过个人 marketplace 暴露给 Codex UI；如后续需要团队共享，再迁移到 `.codex-src/plugins/devflow` 或 Git 仓库。
- `devflow-apply` 只在用户明确 apply 或要求实施 apply-ready change 后写入文件，并且必须再次确认任务范围来自 `tasks.md`。
