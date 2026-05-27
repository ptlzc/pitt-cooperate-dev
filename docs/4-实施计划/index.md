# 实施计划

> 来源追踪
> - OpenSpec 变更：`create-openspec-driven-devflow-plugin`
> - 来源材料：`tasks.md`
> - 负责阶段：`apply`
> - 验证状态：`validated`

## 章节定位

本章节记录本次 apply 的任务拆分、验证命令和同步顺序。实际任务完成状态以 `openspec/changes/create-openspec-driven-devflow-plugin/tasks.md` 为准。

## 任务拆分

| 分组 | 任务范围 | 输出 |
| --- | --- | --- |
| Scaffold | 1.1-1.4 | 插件目录、manifest、agents 目录、managed manifest |
| Stage Skills | 2.1-2.5 | 五个 `SKILL.md` |
| References/Templates | 3.1-3.6 | 生命周期、agent、docs、管理边界和模板 |
| Custom Agents | 4.1-4.10 | 十个 TOML agent 定义 |
| Sync/Validation | 5.1-5.5 | sync script、plugin/skill validation、runtime copy verification、marketplace check |
| Acceptance Docs | 6.1-6.3 | 中文 docs 示例、摄取说明、实施报告 |

## 验证命令

| 命令 | 目的 |
| --- | --- |
| `/tmp/devflow-validate-venv/bin/python scripts/validate_plugin.py /Users/lizc/plugins/devflow` | 验证 plugin manifest 和 skill manifests |
| `/tmp/devflow-validate-venv/bin/python /Users/lizc/.codex/skills/.system/skill-creator/scripts/quick_validate.py <skill_dir>` | 验证每个 skill frontmatter |
| `python3 -m json.tool /Users/lizc/plugins/devflow/managed-resources.json` | 验证 managed manifest JSON |
| `python3 - <<'PY' ... tomllib ... PY` | 验证 agent TOML |
| `python3 /Users/lizc/plugins/devflow/scripts/sync_home.py --verify` | 验证 runtime copies 与 source 一致 |

## 回滚/前滚

| 场景 | 处理 |
| --- | --- |
| 需要停用插件 | 从 `/Users/lizc/.agents/plugins/marketplace.json` 移除 `devflow` entry，并删除 runtime copies |
| 需要修改插件 | 修改 `/Users/lizc/plugins/devflow` source 后重新运行 sync 和 verify |
| Codex 未加载新 skill | 重启 Codex 会话以加载 runtime copies |
