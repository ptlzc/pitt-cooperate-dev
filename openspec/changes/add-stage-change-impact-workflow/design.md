## Context

`devflow` 当前已经把软件交付拆成 planning、design、apply、quality 等阶段，并要求 OpenSpec artifacts、Requirement Ledger、Design Handoff Packet 和中文 docs traceability 作为实施门禁。现有流程更关注“从前往后”的产出链路，但对“某个阶段已经发生变更”后的影响识别、下游重算、复核门禁和处置责任缺少明确协议。

典型场景是需求变更：如果只更新 `docs/1-需求与范围/` 或 Requirement Ledger，而没有同步复核概要设计、详细设计、数据/API 契约、实施计划、`tasks.md` 和验收证据，就会让后续阶段继续基于旧假设工作。这个变更要把“变更影响分析”变成 `devflow` 的标准阶段间工作流。

约束：

- 仍以 OpenSpec artifacts 和 `tasks.md` 作为 source of truth。
- 文档仍按中文编号 docs taxonomy 输出。
- 不引入新的外部依赖。
- 处置流程应以 skill/reference/template/agent prompt 为主，不改变 OpenSpec CLI 本身。

## Goals / Non-Goals

**Goals:**

- 定义阶段变更分类和默认下游影响范围。
- 新增 Change Impact Ledger，作为上游变更影响后续阶段的追踪载体。
- 规定变更发生后必须执行影响分析、处置动作、复核验证和状态收敛。
- 更新 `devflow` stage skills、references、templates 和 agents，使它们在继续产出前先处理变更影响。
- 在 docs 示例中说明需求变更如何影响设计、任务和验收。

**Non-Goals:**

- 不改 OpenSpec CLI 的行为。
- 不实现自动语义 diff 或自动生成完整迁移补丁。
- 不要求每次文案小修都强制重跑所有阶段；影响等级由 ledger 记录。
- 不改变业务系统技术栈或应用代码。

## Decisions

### Decision 1: 使用 Change Impact Ledger 作为统一追踪载体

每次阶段变更都通过 Change Impact Ledger 记录，而不是在各阶段文档中分散写备注。字段包括：

- `变更ID`
- `触发阶段`
- `变更摘要`
- `变更来源`
- `影响等级`
- `受影响阶段`
- `受影响 artifacts`
- `处置动作`
- `责任阶段/agent`
- `验证要求`
- `状态`

备选方案是只在 Requirement Ledger 或 Traceability Matrix 增加列，但这会混淆“原始需求追踪”和“后续变更处置”。独立 ledger 更利于质量阶段检查阻塞项。

### Decision 2: 定义阶段影响矩阵

在 `prompt-source.md` 或新增 reference 中固化默认影响矩阵：

| 触发阶段 | 默认需要复核的后续内容 |
| --- | --- |
| 需求/范围 | Requirement Ledger、Source Ledger、概要设计、详细设计、数据/API 契约、实施计划、`tasks.md`、验收证据 |
| 概要设计 | 详细设计、数据/API 契约、实施计划、`tasks.md`、验收证据 |
| 详细设计 | 数据/API 契约、实施计划、`tasks.md`、验收证据 |
| 数据/API 契约 | 详细设计相关章节、实施计划、`tasks.md`、测试和验收证据 |
| 实施任务 | 设计偏差记录、验证计划、验收证据、必要时回补 OpenSpec artifacts |
| 质量验收 | 缺陷来源阶段、相关 docs、tasks 和验证命令 |

矩阵是默认值；agent 可缩小或扩大影响范围，但必须写明依据。

### Decision 3: 用处置动作表达后续处理方式

Change Impact Ledger 中的处置动作使用固定枚举，便于质量阶段检查：

- `reconfirm`: 回到用户或来源材料确认。
- `revise`: 修改受影响文档或 artifact。
- `replan`: 重新拆任务或验证计划。
- `revalidate`: 重新跑验证或验收。
- `defer`: 明确延期，并记录风险和后续触发条件。
- `no-impact`: 明确判断无影响，并写明证据。

备选方案是自由文本处置，但难以被 `devflow-quality` 和 `docs_governor` 稳定检查。

### Decision 4: 将影响分析作为阶段继续前的门禁

当任一 skill/agent 发现用户修改了上游阶段或提出范围变化时，必须先输出 Change Impact Ledger 条目，再继续当前阶段产出。若存在状态不是 `closed` 或 `accepted` 的高影响条目，implementation agent 不得继续 apply。

这个门禁应写入：

- `devflow` 总入口 skill 的 lifecycle/gate。
- `devflow-plan` 对需求变更的处理。
- `devflow-design` 对设计变更的处理。
- `devflow-apply` 对 implementation drift 的处理。
- `devflow-quality` 的阻塞检查。
- orchestrator、implementation、QA、docs governor 等 agent instructions。

### Decision 5: 模板增加变更影响章节

`index-template.md` 和 acceptance docs 示例应增加“变更影响分析”章节或表格。这样每个阶段文档都能记录来自上游或本阶段的变更，以及对后续产物的处置。

## Risks / Trade-offs

- [Risk] 影响矩阵过度保守导致流程变慢 → Mitigation: 支持 `no-impact` 和 `defer`，但必须记录证据。
- [Risk] agent 把所有变更都升级为阻塞 → Mitigation: 定义影响等级和状态，只有高影响未处置项阻塞 apply。
- [Risk] ledger 与 Traceability Matrix 重复 → Mitigation: Change Impact Ledger 只记录变更处置，Traceability Matrix 继续记录需求到产物的静态追踪。
- [Risk] 用户直接要求实现时跳过分析 → Mitigation: `devflow-apply` 必须检查未关闭的 change-impact 条目。

## Migration Plan

1. 更新 `devflow` shared references，加入阶段影响矩阵、ledger 字段和处置动作。
2. 更新 `devflow`、`devflow-plan`、`devflow-design`、`devflow-apply`、`devflow-quality` 的 `SKILL.md`。
3. 更新 templates，加入 Change Impact Ledger 模板。
4. 更新 orchestrator、planning/design/apply/quality 相关 agents 的门禁和输出契约。
5. 更新 `managed-resources.json` 如新增 reference/template 文件。
6. 更新 docs 示例和 final report。
7. 运行 plugin validation、skill validation、sync、sync verify。

Rollback：还原本次新增的 references/templates/skill/agent/docs 变更，并重新 sync runtime copies。

## Open Questions

- 是否将 Change Impact Ledger 放在每个阶段文档内，还是默认放在 `docs/4-实施计划/` 或 `docs/5-质量验收/` 的统一表格中？当前设计建议两者都支持：阶段文档可局部记录，质量阶段汇总。
- 是否需要后续提供脚本自动检查未关闭的 Change Impact Ledger？本次先不实现脚本，只固化协议和模板。
