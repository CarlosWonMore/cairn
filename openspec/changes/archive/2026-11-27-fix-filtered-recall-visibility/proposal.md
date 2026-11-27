# Proposal: 召回全被过滤时面板与活动记录不得显示「未命中」

## Why

**已验证事实（2026-11-27 本机真实库 + 面板端点实测）**：

DSH 插件的「本步召回结果」在**命中但全部被注入闸拦下**时不写状态，于是面板退回 `EMPTY_USAGE` 并显示「未命中」，活动记录也记成「未命中」。同一步的面板端点里三项数据自相矛盾：

```json
"reason":"nothing_new",
"lastRecall":{"queries":5,"candidates":5},
"render":{"hits":5,"safe":0,"included":0},
"status":"miss","candidates":0,"filteredCount":0
```

- `candidates: 5` 说明这一步**确实召唤回来了 5 条**；
- `safe: 0` 说明 5 条**全部**被 `filterInjectable`（`recall.ts:95-102`：`sensitivity` 必须为 `normal`、`syncPolicy` 不得为 `local_only`，字段缺失按 fail-closed 拦截）挡掉；
- 但端点顶层 `status` 是 `miss`、`candidates` 是 `0` —— 因为 `lastUsage` **只在真正注入时写入**（`index.ts:133`），全被过滤时保持上一次的 `EMPTY_USAGE`。

本机现状让这件事**每一步都发生**：active 记忆 61 条，其中 device-local 23 条（`local_only`，注入闸必拦）、project-global 31 条（未配置 `projectPath`，检索根本看不见）、personal-global 7 条（唯一可注入）。用与插件同一套 `memory_search` 实测：查询词「注入」命中 4 条全部 device-local、「召回」命中 1 条 device-local、「记忆」命中 6 条里只有 1 条可注入且排在 `topK:5` 之外。**于是「每步 5 条候选、每步 0 条注入、面板恒显示未命中」是稳定复现的。**

这直接违反主规格 `agent-interfaces` 的既有要求（第 211 行）：「系统 MUST 区分「未命中」「已过滤」「已注入」三种状态；MUST NOT 把「找到了但被安全规则排除」呈现为与「没有找到」相同的状态。」

**回归来源（已核实，不是新设计）**：2026-11-02 修「去重早退覆盖 lastUsage」时，把 `filtered` 这一支一起改掉了。`buildUsage`（`usage-state.ts:118-135`）的三态判定本身是正确的，单元测试 `usage-state.test.ts:29` 也覆盖了它 —— 但**真实链路根本走不到**「全被过滤」这一次调用，所以测试全绿而线上误报。

## What Changes

- **插件在「命中但全部被过滤」时也写一次本步状态**，使端点与面板显示 `filtered` / 「已过滤」并给出被过滤条数；活动记录新增 `filtered` 语义，不再记成「未命中」。
- **保留 2026-11-02 的约束**：去重早退（同一记忆本会话已注入过、本步没有新的可注入项）**仍然不得**覆盖上一步的真实结果。
- **不改注入闸本身**：`filterInjectable` 的判定一行不动；`local_only` / 敏感内容仍然不注入。本变更只让**既有判定结果变得可见**。
- **不改面板客户端代码**：`client.js` 已有 `filtered` 的文案与配色分支，状态一旦正确流转即自动生效。
- **配置侧（非规格变更）**：在本机 DSH profile 补丁里启用既有配置项 `projectPath`，使 project-global 记忆可进入召回（「项目身份只来自显式配置」的规格已在 `add-project-scope-recall` 归档）。

### 明确不做的事（红线）

- **不放宽任何注入或读取边界**：不新增「local_only 也能注入」的通道；`scopeAllowsRead` 与 `filterInjectable` 的判定语义一行不动。
- **不把机器路径写进待发布的包**：`projectPath` 落在本机 profile 补丁，不写进 `plugin/dsh/cordis.patch.yml`（否则 npm 安装者会继承 `D:/Project/AI MemoryGLM`）。
- **不从工作目录自动推断项目身份**：规格明确要求项目身份只来自显式配置或显式参数。
- **不改检索排序 / topK 语义**（用户提出的第 3 项「让 topK 作用于过滤后可注入的命中」不在本变更内，需另行提案裁定）。
- **不新增状态枚举**：仍是 `injected / filtered / miss` 三态。

## Impact

- Affected specs: `agent-interfaces`（MODIFIED「记忆调用对用户可见」）
- Affected code: `plugin/dsh/src/index.ts`（`runOnce` 的状态写入条件、`InjectionOutcome` 增可选 `filtered`、`recallSummary` 新分支）
- 不涉及 MCP server / 数据库 / schema；不涉及根 `src/`
- 测试影响：`plugin/dsh/tests/injector.test.ts` 新增「全被过滤」「部分过滤」两条链路级断言；既有「去重早退不覆盖」必须继续绿
- 生效条件：改 `src/` 后必须 `npx tsc -p tsconfig.json` 重建 `plugin/dsh/dist`，并重启 DSH 宿主（ESM 模块启动时已加载）

## 风险与回滚

| 风险 | 处置 |
|---|---|
| 又出现「空步覆盖真实结果」的老 bug | 写入条件是**显式的两条**（有注入 或 有被过滤），去重早退两条都不满足；既有回归测试（injector.test.ts:856）作为守卫，必须绿 |
| 把「预算连一行都放不下」（`nothing_new`）误标成已过滤 | 该路径 `filteredCount === 0`，不写状态，行为与今天一致 |
| 面板显示「已过滤」但用户不知道原因 | 面板已有「被过滤」计数行；本变更让它与状态同源 |
| 回滚 | 单文件回滚 `plugin/dsh/src/index.ts` + 重建 dist；状态退回现状（恒显示未命中） |
