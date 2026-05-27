## Why

当前 `devflow` 已经规定了“需求 → 设计 → 实施 → 验收”的阶段流，但缺少一个明确机制来判断某个阶段发生变更后会影响后续哪些产物、需要如何处置、是否必须回退到更早阶段重新确认。需求变更通常会连带影响概要设计、详细设计、数据/API 契约、实施计划和验收证据，因此需要把影响分析与处置流程固化为标准工作流。

## What Changes

- 新增阶段变更影响分析工作流，用于识别需求、概要设计、详细设计、数据/API 契约、实施任务、质量验收任一阶段变更后的下游影响。
- 定义 Change Impact Ledger，记录变更来源、影响范围、受影响 artifacts、处置动作、责任阶段、验证要求和状态。
- 要求 `devflow-plan`、`devflow-design`、`devflow-apply`、`devflow-quality` 在发现阶段变更时先输出影响分析，再继续修改后续产物。
- 增加“回退/重算/确认”门禁：上游变更影响下游时，必须标记受影响文档、设计包、任务或验收证据为需复核，不能只改当前阶段。
- 增加文档模板和 agent 协作规则，说明不同阶段变更后的默认处置路径。

## Capabilities

### New Capabilities

- `stage-change-impact-workflow`: 定义 Devflow 各阶段变更后的影响分析、处置动作、门禁和追踪要求。

### Modified Capabilities

None.

## Impact

- 影响 `devflow` plugin 的 stage skills、shared references、templates 和 custom agent instructions。
- 影响中文 docs 目录中的实施计划、质量验收和追踪矩阵示例。
- 不引入外部依赖，不改变业务应用代码。
- 后续实施时需更新 `/Users/lizc/.codex-src/plugins/devflow` source-of-truth，并重新运行 plugin/skill validation 与 sync verify。
