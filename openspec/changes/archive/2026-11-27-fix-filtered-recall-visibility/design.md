# Design: 全被过滤时的状态可见性

## 上下文

- `runOnce`（`plugin/dsh/src/index.ts:91-167`）是唯一产出「本步召回结果」的地方；`lastUsage` 由它写（全仓只有一个写入者，`index.ts:134`）。
- `buildUsage`（`usage-state.ts:118-135`）已实现三态：有注入 → `injected`；无注入但有被过滤 → `filtered`；候选为空 → `miss`。**判定逻辑不需要改。**
- `serveUsage`（`index.ts:895-943`）读 `st.injector.lastUsage()`，无则回 `EMPTY_USAGE`（`status:'miss'`）。
- `client.js` 已有三态文案与配色（`status: { injected, filtered, miss }`）与「被过滤」计数行 —— **客户端零改动**。
- 2026-11-02 的既有约束（`injector.test.ts:856-894`）：去重早退**不得**把上一步的真实结果覆盖成空。

## 决策

### D1：写入条件从「有注入」放宽为「有注入 或 有被过滤」

**选择**：

```
informative = rendered.includedIds.length > 0 || filteredCount > 0
```

**理由**：这两条正是「本步有信息量」的两个来源 —— 真的注入了，或者找到了但被安全规则拦下。前者是今天的行为；后者是本变更补齐的缺口。

**为什么不写成「任何一步都写」**：那正是 2026-11-02 那个 bug 的形状 —— 去重早退（`hits>0, safe>0, included=0, filteredCount=0`）会用空结果覆盖掉上一步的 `injected`。用两条显式条件把该情形排除在外，比事后补判据可靠。

**为什么不把「真 miss（候选 0）」也写进去**：技术上更贴近「本轮」，但它扩大改动面，且 MCP 抖动 / 超时也会落到候选 0，会重现同一类「空步覆盖真实结果」的风险。现状（保留上一次有信息量的结果）+ 本变更（补齐被过滤）已覆盖用户报告的症状，其余按 YAGNI 不做。

### D2：活动记录新增 `filtered` 语义，措辞与面板一致

`InjectionOutcome` 增可选字段 `filtered?: number`（只有 `filtered` 分支写），`recallSummary` 增分支：

```
自动召回 已过滤 <filtered> 条（候选 <candidates>）
```

**理由**：活动记录是审计面。今天记成「未命中」，等于把「安全规则正常工作」写成「什么都没找到」—— 同一份数据两种读法，排障时必然被带偏（本轮排查就是这么开始的）。

### D3：判定顺序 —— `filtered` 优先于 `all_seen`

早退分支的 `reason` 顺序定为：`miss` → `filtered` → `all_seen` → `nothing_new`。

**理由**：`filtered` 是「有东西但被拦」，`all_seen` 是「有东西但本会话已注入过」。混合情形下用户更需要知道「有东西被拦了」。`deduped` 只统计过滤后的安全条目（现状不变），两者不会互相污染。

### D4：不改客户端，不改判定语义

`filterInjectable`、`scopeAllowsRead`、`renderInjection` 的预算与去重逻辑均不动。本变更只改「什么时候写一次状态」与「记成什么」。

### D5：`projectPath` 落在本机 profile 补丁

DSH 的补丁语义（asar `patch/apply.js` 实测）：`- id: X` + `config:` 是**整对象替换**，不是深合并。因此 profile 补丁里必须重复该条目的全部 config 键。

**为什么不写进 `plugin/dsh/cordis.patch.yml`**：那是随包发布的默认配置，写死 `D:/Project/AI MemoryGLM` 会让所有安装者继承一台机器上的路径。机器相关的值属于机器。

### D6：测试策略

- **链路级**（必须打真 pre-step + 真端点）：`tools.get` 返回两条 `local_only` 命中 → 端点必须 `status:'filtered'`、`filteredCount:2`、`injected:[]`，活动记录 summary 含「过滤」且不含「未命中」。
- **部分过滤**：两条命中，一条可注入一条 `local_only` → `status:'injected'`、`filteredCount:1`、`injected.length===1`。
- **守卫（不可放松）**：既有 `injector.test.ts:856` 的「去重早退不覆盖」必须继续绿。
- **变异对照（主会话验收时做）**：把 `|| filteredCount > 0` 摘掉后，新增的 filtered 断言必须变红 —— 否则断言是空转的。

## 威胁模型与回滚

- 本变更不改变「谁能读到什么」：注入内容仍受 `filterInjectable` 与 `scopeAllowsRead` 双重约束；面板只多了一个状态词与一个计数，**不展示被过滤内容的正文**（spec 既有场景）。
- 回滚：只动 `plugin/dsh/src/index.ts`；回滚后重建 dist 并重启宿主即可回到现状。

## 与其他变更的关系

`add-memory-scope-visibility`（已归档）建了这道闸与三态判定；本变更是它的**收尾** —— 把已经写好但走不到的判定接进真实链路。无冲突，无顺序依赖。
