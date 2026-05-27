# 需求与范围

> 来源追踪
> - OpenSpec 变更：`create-openspec-driven-devflow-plugin`
> - 来源材料：`proposal.md`, `design.md`, `docs/data-scene-collaboration-center.md`
> - 负责阶段：`plan`
> - 验证状态：`validated`

## 章节定位

本章节说明 `devflow-plan` 如何把自由输入、OpenSpec artifacts 和既有中文文档材料整理为 Requirement Ledger、Source Ledger 和中文 docs 目录计划。

## 需求清单

| 需求ID | 需求描述 | 来源材料 | 验收方式 |
| --- | --- | --- | --- |
| `REQ-PLAN-001` | 读取 OpenSpec artifacts 并形成需求追踪 | `proposal.md`, `design.md` | `devflow-plan/SKILL.md` 包含输入、流程和输出契约 |
| `REQ-DOCS-001` | 生成中文编号 docs 目录，每个目录包含 `index.md` | `specs/chinese-docs-taxonomy/spec.md` | `docs/` 下新增编号目录和索引文件 |
| `REQ-SOURCE-001` | 既有 `docs/data-scene-collaboration-center.md` 可作为需求来源材料进入 Source Ledger | 既有文档 | 本章节记录摄取方式 |

## `docs/data-scene-collaboration-center.md` 摄取方式

`devflow-plan` 处理该文件时应执行以下步骤：

1. 将文件登记为 `SRC-DATA-SCENE-001`，类型为既有 Markdown 来源材料。
2. 读取标题、功能模块表、流程说明、数据或金额校验信息，并保留中文领域词。
3. 为每个可落地需求生成 `REQ-DATA-SCENE-*` 编号，引用具体章节或表格。
4. 将来源映射到目标文档路径，例如 `docs/1-需求与范围/`、`docs/2-概要设计/` 或 `docs/3-详细设计/`。
5. 对无法从文档确认的范围、负责人、验收方式标记为未知项，不直接进入实现。

## Source Ledger 示例

| 来源ID | 文件/位置 | 类型 | 数量校验 | 提取状态 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `SRC-OPENSPEC-001` | `openspec/changes/create-openspec-driven-devflow-plugin/proposal.md` | OpenSpec proposal | 1 个文件 | 已提取 | 插件创建目标 |
| `SRC-OPENSPEC-002` | `openspec/changes/create-openspec-driven-devflow-plugin/design.md` | OpenSpec design | 1 个文件 | 已提取 | 生命周期和设计决策 |
| `SRC-DATA-SCENE-001` | `docs/data-scene-collaboration-center.md` | 既有 Markdown 文档 | 需按章节和表格复核 | 待具体需求任务提取 | 数据场景协同中心来源材料 |
