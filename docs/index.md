# 工程文档目录

> 来源追踪
> - OpenSpec 变更：`create-openspec-driven-devflow-plugin`
> - 来源材料：`openspec/changes/create-openspec-driven-devflow-plugin/*`
> - 负责阶段：`quality`
> - 验证状态：`validated`

## 目录定位

本目录展示 `devflow` 插件要求的中文编号文档结构示例。根目录保留既有材料 `data-scene-collaboration-center.md`，新增编号目录用于承载需求、设计、实施和验收文档。

## 内容导航

| 目录 | 内容摘要 | 来源 |
| --- | --- | --- |
| `docs/1-需求与范围/` | 需求来源、Requirement Ledger 和来源追踪方法 | `proposal.md`, `design.md`, `docs/data-scene-collaboration-center.md` |
| `docs/2-概要设计/` | 插件生命周期、模块边界和阶段职责 | `design.md`, `specs/devflow-plugin-workflow/spec.md` |
| `docs/3-详细设计/` | skill、agent、模板、同步脚本的详细结构 | `tasks.md`, `specs/lifecycle-agent-collaboration/spec.md` |
| `docs/4-实施计划/` | 任务拆分、验证命令和同步计划 | `tasks.md` |
| `docs/5-质量验收/` | 验收证据、实施报告和剩余风险 | 本次 apply 执行结果 |

## 追踪矩阵

| 需求ID | OpenSpec artifact | 文档路径 | 状态 |
| --- | --- | --- | --- |
| `REQ-DOCS-001` | `specs/chinese-docs-taxonomy/spec.md` | `docs/index.md` | 已验证 |
| `REQ-FLOW-001` | `specs/devflow-plugin-workflow/spec.md` | `docs/2-概要设计/index.md` | 已验证 |
| `REQ-AGENT-001` | `specs/lifecycle-agent-collaboration/spec.md` | `docs/3-详细设计/index.md` | 已验证 |
