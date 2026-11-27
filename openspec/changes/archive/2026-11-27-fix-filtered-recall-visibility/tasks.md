# Tasks: 全被过滤时的状态可见性

> 红线：`filterInjectable` / `scopeAllowsRead` / `buildUsage` 的判定逻辑一行不动；本变更只改「什么时候写状态、写成什么」。
> 红线：既有 `injector.test.ts` 的「去重早退不覆盖 lastUsage」断言**只许保留、不许改写**。

## 1. 插件实现（plugin/dsh/src/index.ts）

- [x] 1.1 `InjectionOutcome` 增可选字段 `filtered?: number`（仅 `filtered` 分支赋值），并更新接口注释说明它与 `usage.filteredCount` 的关系。
- [x] 1.2 `runOnce`：把 `if (rendered.includedIds.length > 0)` 的状态写入条件改为 `informative = includedIds.length > 0 || filteredCount > 0`；`lastInjectedItems` 仍只在有注入时更新。
- [x] 1.3 `runOnce` 早退分支的 `reason` 判定顺序改为 `miss → filtered → all_seen → nothing_new`，并在 `filtered` 分支带上 `filtered: filteredCount`。
- [x] 1.4 `recallSummary` 增 `filtered` 分支：`自动召回 已过滤 <filtered> 条（候选 <candidates>）`；其余分支措辞不变。
- [x] 1.5 `npx tsc -p tsconfig.json` 重建 `plugin/dsh/dist`（只改 src 不 build 等于没改）。

## 2. 测试（plugin/dsh/tests/injector.test.ts）

- [x] 2.1 新增：两条命中**全部** `sync_policy: 'local_only'` → 端点 `status === 'filtered'`、`label === '已过滤'`、`candidates === 2`、`filteredCount === 2`、`injected.length === 0`。
- [x] 2.2 新增：同一步的活动记录（`recent`）里最近一条 recall 的 summary 含「过滤」、不含「未命中」，且 `reason === 'filtered'`。
- [x] 2.3 新增：两条命中一条 `normal/encrypted`、一条 `normal/local_only` → `status === 'injected'`、`filteredCount === 1`、`injected.length === 1`。
- [x] 2.4 确认既有「去重早退不得覆盖 lastUsage」断言未改动且通过。

## 3. 配置（本机，非包内）

- [x] 3.1 备份 `D:/AIAgents_Data/DSH_DATA/profiles/desktop/cordis.patch.yml` 为 `.bak-pre-projectpath-<date>`。
- [x] 3.2 在该 profile 补丁追加 `- id: cairn-dsh-memory` + **完整** `config`（补丁是整对象替换），其中 `projectPath: "D:/Project/AI MemoryGLM"`；附注释说明为何必须重复全部键、为何不写进包内。
- [x] 3.3 确认 `plugin/dsh/cordis.patch.yml` **未**出现机器路径。

## 4. 验收（主会话独立复跑）

- [x] 4.1 `cd plugin/dsh && npx tsx --test tests/*.test.ts` 全绿，测试数只增不减。
- [x] 4.2 变异对照：临时摘掉 `|| filteredCount > 0` 后 2.1/2.2 必须变红；改回后全绿。
- [x] 4.3 `npm test`（根）全绿且与基线（865/864/0/1）一致，不以本变更为由减少。
- [x] 4.4 重启宿主后 `GET /plugins/cairn-dsh-memory/usage?debug=1` 在「命中全被过滤」的步骤返回 `status:'filtered'`；`project` 段为 `status:'ok'`。

## 5. 文档与归档

- [x] 5.1 `docs/M0-session-handoff.md` 追加本变更的结论与两条陷阱（补丁整对象替换、改 src 必 build + 重启）。
- [x] 5.2 `openspec validate fix-filtered-recall-visibility --strict` 通过。
- [x] 5.3 `openspec archive fix-filtered-recall-visibility` 并核对主规格校验（10/10 strict 通过）。