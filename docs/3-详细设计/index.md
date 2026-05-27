# 详细设计

> 来源追踪
> - OpenSpec 变更：`create-openspec-driven-devflow-plugin`
> - 来源材料：`tasks.md`, `specs/lifecycle-agent-collaboration/spec.md`
> - 负责阶段：`design`
> - 验证状态：`validated`

## 章节定位

本章节记录本次生成的 skill、reference、template、agent 和同步脚本结构，便于后续维护 source-of-truth 与 runtime copies。

## 文件结构

| 类型 | 路径 | 说明 |
| --- | --- | --- |
| Plugin manifest | `/Users/lizc/plugins/devflow/.codex-plugin/plugin.json` | 插件元数据、能力、默认 prompt |
| Stage skills | `/Users/lizc/plugins/devflow/skills/devflow*` | 生命周期入口和四个阶段 skill |
| Shared references | `/Users/lizc/plugins/devflow/skills/devflow/references/*.md` | 流程协议、agent 拓扑、docs 规则、管理边界 |
| Templates | `/Users/lizc/plugins/devflow/skills/devflow/templates/*.md` | docs 树和设计文档模板 |
| Agents | `/Users/lizc/plugins/devflow/agents/*.toml` | orchestrator 与九个 specialist agent |
| Sync script | `/Users/lizc/plugins/devflow/scripts/sync_home.py` | 部署和验证 `$CODEX_HOME` runtime copies |

## Agent 协作

```mermaid
flowchart TD
  O[devflow_orchestrator] --> I[project_intake_mapper]
  I --> T[docs_taxonomy_planner]
  I --> S[summary_design_agent]
  S --> D[detailed_design_agent]
  S --> C[data_contract_agent]
  D --> P[implementation_planner]
  C --> P
  P --> A[implementation_agent]
  A --> Q[qa_acceptance_agent]
  T --> G[docs_governor]
  Q --> G
```

## 数据契约

本插件不引入业务数据库。核心数据契约是文档化 ledgers：

| 契约 | 必填字段 | 消费方 |
| --- | --- | --- |
| Requirement Ledger | `需求ID`, `需求描述`, `来源材料`, `未知项`, `验收方式` | design/apply/quality agents |
| Source Ledger | `来源ID`, `文件/位置`, `类型`, `数量校验`, `提取状态` | docs taxonomy 和 traceability |
| Design Handoff Packet | requirement IDs, contracts, tasks mapping, validation commands, rollback notes | implementation agent |
| Delivery Evidence | changed files, commands, outputs, risks | quality stage |
