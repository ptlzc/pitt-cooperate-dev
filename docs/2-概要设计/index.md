# 概要设计

> 来源追踪
> - OpenSpec 变更：`create-openspec-driven-devflow-plugin`
> - 来源材料：`design.md`, `specs/devflow-plugin-workflow/spec.md`
> - 负责阶段：`design`
> - 验证状态：`validated`

## 章节定位

本章节描述 `devflow` 插件的生命周期边界和模块职责，作为后续详细设计与实施任务的上层抽象。

## 生命周期

```mermaid
flowchart LR
  A[探索澄清] --> B[OpenSpec 固化]
  B --> C[中文 docs 规划]
  C --> D[概要/详细/数据契约设计]
  D --> E[用户 apply]
  E --> F[tasks.md 实施]
  F --> G[质量验收]
```

## 模块边界

| 模块 | 职责 | 非目标 |
| --- | --- | --- |
| `devflow` | 总入口、阶段分派、source-of-truth 说明 | 不替代 OpenSpec CLI |
| `devflow-plan` | 需求摄取、Source Ledger、docs taxonomy | 不写实现代码 |
| `devflow-design` | 概要设计、详细设计、数据/API 契约 | 不执行 `tasks.md` |
| `devflow-apply` | apply 后按 `tasks.md` 实施 | 不越过用户授权 |
| `devflow-quality` | 验证文档、追踪、任务和证据 | 不伪造缺失验证 |

## 关键决策

| 决策 | 结果 | 来源 |
| --- | --- | --- |
| 插件名 | `devflow` | `design.md` Decision 1 |
| skill 拆分 | 总入口加 planning/design/apply/quality 四阶段 | `design.md` Decision 2 |
| docs 目录 | 中文编号树，每级 `index.md` | `design.md` Decision 3 |
| 实施门禁 | 仅 apply-ready OpenSpec change 可执行 | `specs/devflow-plugin-workflow/spec.md` |
