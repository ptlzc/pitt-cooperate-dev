## Why

当前仓库已经开始沉淀结构化文档，但缺少一套可复用的插件化工作流来把用户输入、OpenSpec 变更、中文 docs 目录、概要设计、详细设计、实现和验收串成闭环。需要创建一个类似 `$restruct` 的多 agent plugin，将“先探索、再固化、后 apply 实施”的 OpenSpec 工作方式内化为标准流程。

## What Changes

- 新增一个 `devflow` plugin 方案，作为软件工程全生命周期文档与实施编排入口。
- 将 plugin 拆分为多个 skill，以区分规划、设计、实现和质量验收等阶段。
- 固化 OpenSpec-first 流程：用户需求先探索澄清，确认后通过 `$openspec-propose` 固化 proposal/design/specs/tasks，再由用户 apply 进入执行。
- 规定 `docs/` 下目录和文件必须使用中文内容，并以编号文件夹表达目录层级；每个目录必须包含 `index.md`。
- 定义多 agent 职责、输入输出、协作门禁和产物追踪矩阵。
- 将 OpenSpec 的变更产物要求、docs 标准、agent 拓扑和 managed 资源边界固化进 plugin references/templates。

## Capabilities

### New Capabilities

- `devflow-plugin-workflow`: 定义 `devflow` plugin 的 OpenSpec-first 生命周期、skill 拆分、入口行为和 apply 门禁。
- `chinese-docs-taxonomy`: 定义 `docs/` 中文目录结构、编号层级、`index.md` 规则、文档模板和追踪要求。
- `lifecycle-agent-collaboration`: 定义多 agent 的职责边界、输入输出、协作顺序、阶段门禁和交付报告。

### Modified Capabilities

None.

## Impact

- 新增本地 Codex plugin 源目录，预期由 `plugin-creator` scaffold 后补齐 skill、agent、references、templates、managed manifest 和同步脚本。
- 新增或更新个人 marketplace entry，使 plugin 可在 Codex UI 中安装和查看。
- 不改变现有应用代码；后续 apply 阶段才会创建 plugin 文件。
- 后续文档输出规范会影响 `docs/` 的目录命名、中文内容要求、`index.md` 编写方式和从 OpenSpec artifacts 到 docs 的追踪方式。
