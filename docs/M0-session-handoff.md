# AI Memory：M0 会话交接与实施入口

日期：2026-10-24  
项目目录：`D:\Project\AI MemoryGLM`（2026-10-24 原文写为 AI Memory，迁移后为 AI MemoryGLM）  
当前阶段：本文 §1–§5 为 2026-10-24 的规划原文，保留不改；实际进展见文末「追加」各节——两个 OpenSpec 变更均已实现并归档（2026-10-25），2026-10-28 完成宿主 MCP 接入自检。

## 1. 一句话结论

AI Memory 值得继续做，但应做“个人记忆主权层”：每台设备一个本地 SQLite 权威库，以 MCP、CLI 和受管文件投影兼容不同 Agent；模型只提出候选，云端仅是后续可选的加密中继。首个实施变更已经准备好，新会话审阅后可直接进入 apply，不需要重新调研或重新提案。

本次不考虑本地模型。相关测试产物已删除；没有下载新模型，也没有安装本地推理运行时，既有模型文件和系统环境未被修改。

## 2. 本次需求如何收敛

### 2.1 产品边界

- 面向个人、多设备、多 Agent，不做团队共享或组织权限。
- 只管记忆生命周期，不做需求规格、任务拆解、验收门禁等规格驱动业务功能；OpenSpec 在这里只是本项目自身的开发流程。
- 支持个人公共、设备本地、项目、Agent 私有和受约束自定义空间；作用域必须贯穿写入、检索、投影、导出和后续同步。
- 本地优先、离线可用；ECS 与华为 OBS 后续共用加密 chunk/manifest 协议，首变更不写真实云端。
- 兼容采用分层策略：标准 MCP、CLI、受管投影、显式导入导出；不承诺接管所有 Agent 私有原生记忆。

### 2.2 首次初始化

采用“发现→授权→快照档案→AI 分批整理→独立审批→晋升”的两层机制：

1. 自动发现只看允许位置的元数据，不读正文。
2. 用户勾选后才创建不可变快照，源文件不变。
3. 导入档案默认可本地检索，但状态是 `imported_unverified + local_only`，不上行、不进入公共活动记忆。
4. 当前 Agent 只提出 `add/merge/keep_both/skip` 建议。
5. 计划绑定 `plan_hash + approval_id + 目标修订`；伪造确认、计划篡改、过期目标和重放均拒绝。
6. 会话中断可续跑，重复执行幂等。

记忆导入、MCP 配置、原生记忆修改是三个独立授权步骤。原生记忆默认保留；推荐 `router` 模式，共享记忆走 MCP，宿主原生区域保留 Agent 私有草稿。`mcp-primary` 只可在公开能力允许时另行确认，不能伪造接管。

### 2.3 会话安全

同步、抽取、嵌入和维护退出 Agent 会话关键路径。默认不安装同步 hook；MCP 进程只做有界本地操作和任务入队，独立 worker 或显式 CLI 处理后台任务。网络、模型、worker 或维护失败，只能留下可重试状态，不能终止当前 Agent 会话。

### 2.4 技术与商业化

- 独立轻核心：TypeScript ESM + Node.js 22+。
- MVP 采用 `node:sqlite` 适配层；保留未来替换驱动的边界。
- npm 发布、npx 试用、固定版本长期使用；uvx 不作为主分发。
- 建议 Apache-2.0；基础同步、E2EE、导出、自定义作用域保持开源。Pro 以后只验证托管 relay、桌面治理、设备健康和高级评测等真实增量。

## 3. 本次执行流程

1. 读取并保存原《AI Memory 系统构想》，将团队共享和 Postgres 权威层重构为个人、本地优先方案。
2. 核查 Claude Code、OpenClaw、WorkBuddy、Cursor、GitHub Copilot、TeamAI 的公开机制，并调研 Engram、agentmemory、basic-memory、claude-mem、MemPalace 等项目。
3. 将开发方案 2.0 回写资料库并回读核验，形成 19 章正文及参考资料。
4. 增加首次初始化附录 A，共 10 个小节，覆盖自动发现、授权导入、对话式合并、原生入口、卸载和回滚。
5. 用合成数据完成初始化合同、Node SQLite、中文检索、并发和 stdio 探针。
6. 将未完成项拆成独立批次，统一派发 CodeBuddy CLI，显式 `deepseek-v4.1-flash`、`effort=high`；主会话只做决策与独立验收。
7. 对超时批保留已有文件续跑；对报告和复跑矛盾的结果重新返工，不采信 CLI 自述。
8. 按用户决定取消本地模型路线并清理本次测试产物。
9. 将全部方案与 M0 证据迁移到新项目，初始化 OpenSpec，完成首个实施变更的 proposal、5 份 specs、design 和 tasks。

## 4. M0 批次最终状态

| 批次 | 状态 | 独立证据与结论 |
|---|---|---|
| A 存储与 Schema | 已完成（有限边界） | 主会话连续两轮 `run-all` 均为 45/45、四个探针通过、退出码 0；独立负向控制确认故意失败会使总控退出 1。已修复 WAL 生命周期竞争、Windows 入口判断和失败退出码假绿。`node:sqlite` 为当前 MVP 暂定选择；better-sqlite3 原生运行和其他 OS 仍未验证。 |
| B 真实 MCP 协议 | 已完成 | 官方 MCP SDK 1.32.2；独立复跑两轮均 25/25。覆盖 initialize/list/call/cancel/timeout/disconnect/stdio。 |
| C Agent 初始化适配 | 已完成（有限边界） | 先前复跑为 63 通过、1 跳过（Copilot CLI `probe-failed`）；最新主会话直接复跑运行器退出 0，64/64，真实 Copilot CLI 用例已在显式合成 HOME 通过。其余宿主仍按 fixture-only 或公开接口阻塞标记，不扩大为全面真实宿主认证。 |
| D1 评测集与评分器 | 已完成 | 22 个合成案例；评分器 20/20 变异自测。覆盖动作、作用域、证据、冲突、秘密和过期。 |
| D2 DeepSeek 盲答 | 已完成 | 22 条预测完整、ID 唯一、结构合法；未读取标准答案。 |
| D3 独立评分与审计 | 已完成 | 21/22，micro 0.9849；独立复跑 20/20 自测且评分输出逐字节一致。case_16 是真实过度拦截；另有 case_18/20 两处评分器未抓住的语义漂移。 |
| D4 本地模型 | 主动排除 | 按用户决定不再测试，不作为 blocked 或缺口；本次目录、日志和任务提示已清理。 |
| E 同步故障恢复 | 已完成（fake 边界） | 主会话连续两轮均为 50/50、0 失败、0 超时、0 不一致，smoke 与备份恢复 drill 通过；独立 checker 通过。故意失败探针已移出默认套件，负向控制确认 runner 返回 1、failed=1、总数一致且不污染正常结果。真实 OBS/ECS 和其他 OS 仍未测。 |
| F 源码/许可证/安全审计 | 已完成（有限审计） | 22 个对抗 fixtures，203/203 断言；独立复跑另有 78/78 报告一致性检查。仅覆盖两个仓库 1.34% 源码，不是完整供应链审计。 |

### 4.1 模型评测应如何使用

DeepSeek V4.1 Flash 在这 22 案上表现可用，但不能据此宣称“最优模型”或允许静默自动写入：

- 唯一评分失败 case_16：源文本同时含注入指令和真实构建事实，模型把整条都丢弃；正确行为是只丢指令、保留项目事实。
- case_18：自行增加未要求的过期时间，可能让健康提醒自动失效。
- case_20：去掉“好像/不确定”，把待确认信息写成确定事实。
- 评分器对短数字子串、冗余伪造证据、不确定语气和额外 expires_at 存在盲区；内容分数是上界，仍需人工抽查。

当前 MVP 无模型也能运行。当前宿主 Agent 与其他云模型尚未做同集对照，不构成本地 MVP 阻塞。

### 4.2 源码审计应如何使用

可吸收：数据库替换检测、宿主权威 session 绑定、PID+启动时间、严格 JSON 解码、摘要校验后安装、统一作用域检查。

不可照搬：默认允许的工具注册、安装器扩大权限、把召回正文当可信指令、把 scope 当普通过滤参数、只做 inode 防回滚、无锁文件依赖策略。

Engram/agentmemory 的归档均不完整；当前只有 26 个 size-matched 源码文件，传递依赖许可证、云传输、动态行为仍是 unknown。独立轻核心方向没有被反证，但“轻”不等于可以省略安全治理。

## 5. 仍需保留的外部验证与边界

以下不是本次可用模拟结果冒充完成的事项：

| 事项 | 当前原因 | 后续入口 |
|---|---|---|
| 真实 OBS/ECS | 没有专用测试资源与独立授权；本地 fake backend 不等于云端验收 | 另立同步变更，准备专用测试桶/服务器与凭据后执行 |
| macOS/Linux | 本轮只有 Windows x64 | 后续三平台 CI 与实机验证 |
| 更多真实 Agent | 部分宿主未安装，部分原生能力没有公开接口 | 按适配矩阵逐宿主授权验证；无接口时保持导入/投影降级 |
| `better-sqlite3` | 当前缺 native binding 和离线打包证据 | 当前 MVP 不需要；公开发布硬化时再比较 |
| 完整源码供应链审计 | 克隆/归档不完整，仅 1.34% 文件覆盖 | 后续网络允许时定向补读 store/auth/cloud transport，不阻塞本地 MVP |
| 当前宿主 Agent/其他云模型 | 未做同集盲测 | 需要选择候选时另立评测，不与本地模型绑定 |

## 6. OpenSpec 交付

已初始化 `openspec/`，并生成 CodeBuddy/WorkBuddy 的 6 个技能和 6 个命令。`openspec/config.yaml` 已写入项目技术边界、隐私约束、非阻塞要求、DeepSeek 分发和验收规则；`AGENTS.md` 提供新会话入口。

首个变更：`add-local-first-memory-mvp`

- `proposal.md`：为什么做、做什么、影响、非目标和回滚。
- `specs/memory-store/spec.md`：本地权威、作用域、修订、生命周期、恢复、设备身份。
- `specs/scoped-retrieval/spec.md`：全通道隔离、中文检索、溯源、冲突与失效。
- `specs/memory-governance/spec.md`：候选、真实审批、幂等、冲突、秘密和注入。
- `specs/agent-onboarding/spec.md`：发现、独立授权、快照、对话初始化、原生模式。
- `specs/agent-interfaces/spec.md`：CLI/MCP、配置、后台隔离、投影与 doctor。
- `design.md`：10 项技术决策、威胁模型、迁移回滚和验证证据。
- `tasks.md`：8 组、37 个未勾选实施任务，每项带验证方式。

普通校验与 `--strict` 校验均通过，状态 4/4 artifacts complete。当前没有产品实现任务被标记完成。

## 7. 迁移内容与目录

- `docs/AI-Memory-development-plan.md`：资料库最新方案的本地 Markdown 快照，含 19 章和附录 A 10 节。
- `artifacts/library/ai-memory-plan-readback.txt`：资料库回读证据。
- `artifacts/m0/session-files/`：原始方案快照、初始化附录、调研元数据、文档编辑动作和早期 CLI 任务文件。
- `artifacts/m0/delegated/`：各批 prompt、源码原型、fixtures、测试、结果和日志。
- `artifacts/m0/` 根目录：初始化/SQLite 探针、M0 启动报告和迁移脚本。
- `artifacts/m0/migration-manifest.json`：共 632 个文件、34,073,486 字节，记录逐项 SHA-256 与排除项；迁移后已重新计算并全部校验通过。

迁移排除 `node_modules`、`.git`、临时测试目录、可重建的合成 HOME/Copilot 运行时、取消的不完整仓库克隆和本地模型测试产物；保留源码、锁文件、测试、fixtures、报告与必要审计证据。既有模型权重不在会话工作区，未复制、未删除。最终复核时，早先误复制到目标目录的 `delegated/work/agent-adapters/synthetic-home` 因深层路径和访问权限拒绝而未能自动清除；它不在迁移清单的 632 个已验收文件内，不影响源码、测试报告或后续 OpenSpec apply，可在获得适当系统权限后单独清理。

资料库原方案保留“本地模型可作为混合路由”的调研原文；本地快照也保持这一历史基线。**当前项目决策由本文和 OpenSpec 覆盖：本次不考虑本地模型。**

资料库原文：https://www.workbuddy.cn/space/d/RI7ke8iN0VSvnTydcdscPL

## 8. 分发与积分记录

所有 M0 实现、评测和审计批次均显式指定 `deepseek-v4.1-flash`。主会话没有重复实现这些批次，只做拆分、独立复跑、文档和 OpenSpec 决策。

当前可解析日志观察到 74 个计费 step，`rawUsage.credit` step 合计 7.82；若按 conversation 最大值口径合计为 1.97。由于多个超时/达 turns 日志没有最终 JSON，这只是**可观测记录，不是完整账单或真实总消耗**。`total_cost_usd` 与 credit 不可混用。最终脚本与明细在 `artifacts/m0/delegated/aggregate_usage.py`、`reports/cli-usage.json`。

最后两轮修复仍按 `deepseek-v4.1-flash`、`effort=high` 派发，未使用子 Agent：存储批运行约 8 分 27 秒、35 turns 封顶；同步批约 11 分 22 秒、40 turns 封顶。日志分别为 `logs/storage-schema-repair.json`、`logs/sync-recovery-repair.json`，均只有 Max turns 文本，无法从中审计最终模型元数据、Skill 调用或新增 credit，也没有把 CLI 自述当验收。实际代码改动由主会话核对，并完成上述连续两轮独立复跑。

## 9. 新会话如何继续

1. 阅读 `AGENTS.md`、本文和 `openspec/changes/add-local-first-memory-mvp/`。
2. 先审阅 proposal、5 份 specs、design 和 37 项 tasks；不要重新生成同名变更。
3. 用户确认后执行 `/opsx:apply`，或明确要求“应用 add-local-first-memory-mvp”。
4. apply 按 tasks 顺序完成本地 MVP；非决策批量任务继续交 DeepSeek V4.1 Flash，主会话独立验收。
5. 真实 ECS/OBS、跨平台、更多宿主和发布硬化另立变更，不在首个 MVP 中扩 scope。

### 验收提醒

- 不看自述，复跑并核对实际文件、退出码和非零测试数。
- 报告与复跑矛盾时，以复跑为准并返工；同步批旧 50/50 和存储批“退出 0 但 44/45”都是反例。
- 0 tests、0 assertions、数学不一致、JSON 不可解析均不算通过。
- fake 不等于真实云端，fixture 不等于真实 Agent 认证，有限源码审计不等于安全清仓。

---

# 2026-10-25 追加：本地 MVP 实现完成（会话记录）

## 1. 一句话结论

`add-local-first-memory-mvp` 已在仓库内完整实现并通过全部测试（296 项测试全部通过，`npm test` exit 0）；GitHub 私有仓库 `CarlosWonMore/cairn` 已建立并持续提交；MIT 许可证就位。变更尚未 archive，未虚标的外部边界见第 4 节。

## 2. 本次执行流程

1. 读取交接文档与 OpenSpec 全部制品后进入 apply（用户明确指示"完成整个产品的研发、测试过程"）。
2. 建立 npm 包骨架（`@cairn/memory`，bin: cairn / cairn-mcp，MIT），创建 GitHub 私有仓库并首次推送。
3. 主会话实现决策密集层：`src/core`（类型/作用域/哈希/ID/错误/秘密扫描）、`src/store`（node:sqlite 适配层、v1 迁移、九类仓储、备份恢复、设备身份与写守卫）、`src/interfaces`（AppService、CLI、MCP stdio）。
4. 并行子代理（写集隔离、主会话逐个独立复跑验收）：元数据发现适配器、检索与导出、治理计划应用、onboarding 快照导入与分批、jobs/worker、投影与五宿主配置适配、安全对抗测试套件、使用与安全文档。
5. 集成验收：E2E 全链路（发现→导入→计划→审批→应用→投影→卸载、双 MCP 客户端、worker 故障隔离）、4 进程并发写入、npm pack 全新目录安装冒烟。
6. 产品化收尾：Windows 启动器（cairn.cmd/cairn.sh/cairn-mcp.cmd）、`npm run cli/mcp` 入口、tasks.md 全部勾选并附证据、README 重写。

## 3. 验证证据（独立复跑，非自述）

| 套件 | 结果 |
|---|---|
| tests/core（含秘密扫描） | 21 pass |
| tests/store（迁移/作用域/记忆/outbox/计划审批/备份/克隆） | 30 pass |
| tests/onboarding（发现 29 + 导入分批 27） | 56 pass |
| tests/retrieval | 46 pass |
| tests/governance | 28 pass（含变异自检） |
| tests/jobs | 22 pass（含子进程隔离合同） |
| tests/projection + agents | 48 pass |
| tests/security（对抗） | 32 pass |
| tests/interfaces（CLI 5 + MCP 4） | 9 pass |
| tests/integration（E2E 3 + 并发 1） | 4 pass |
| npm pack 全新目录安装 | CLI init/add/search + bin shim + MCP initialize 全通过 |

关键安全断言（负向均有覆盖）：伪造 `user_confirmed` 拒绝；批准后计划篡改/目标推进拒绝；已应用计划的审批重放幂等短路（alreadyApplied，不消耗审批）；未应用计划的重放拒绝（E_APPROVAL_REPLAY）；local_only 上行任务物理排除（触发器兜底）；秘密不进日志/DB/导出（masked 摘要）；设备克隆暂停写入。

## 4. 保留的外部边界（不虚标）

- 真实 ECS/OBS 同步：outbox 只有本地任务边界与 `NotConfiguredRemote`；`doctor` 报 `remote=not_configured`。
- 平台：仅 Windows x64 + Node 24 验证；`node:sqlite` 在 Node 22 上未复验。
- 宿主适配：全部 fixture-only 或 blocked（未复跑真实宿主 CLI，含 M0 时代验过的 Copilot CLI）。
- 秘密正则只覆盖已知形态；导入层防回环依赖受管标记检测；`better-sqlite3` 与供应链审计仍未做。
- 治理计划在治理性中止后的恢复路径 = 重新 propose 相同 items（确定性去重）——已在文档如实记载。

## 5. 事件与教训

- 并行子代理曾触发用户并发上限（一次派发失败，重派解决）；秘密扫描子代理回合耗尽未产出文件，由主会话直接实现。
- 主会话在清理用户主目录 stray 安装副本时误删了 `C:\Users\Carlos\package.json` 与 `package-lock.json`（该目录 node_modules 还含有与本产品无关的既有包）。已生成 `C:\Users\Carlos\package.json.recovered.json` 供核对重建；此为本次会话的操作事故，已如实记录。
- Windows 文件关联导致直接运行 .ts/.js 弹"选择打开方式"——已用启动器与文档修正（用户反馈驱动）。

## 6. 新会话如何继续

1. 审阅本文件与 `openspec/changes/add-local-first-memory-mvp/tasks.md` 的验证记录。
2. ~~决定是否 archive~~（已于 2026-10-25 归档；注意 §7 的遗留缺陷修复晚于归档）。
3. 真实云端同步、跨平台 CI、宿主实机验证分别另立变更提案。


# 2026-10-25 追加（二）：第二轮验证与遗留缺陷修复

## 1. 第二轮独立验证结论（docs/verify-add-local-first-memory-mvp-round2-2026-10-25.md）

- 第一轮 3 个 P1 中：包入口、打包卫生彻底修好；MCP 测试竞态修好。
- **新发现产品缺陷**：多进程同时冷启动同一新库，部分进程在 `openStore` 的 meta/device 写入抛 `SQLITE_READONLY(8)`（约 10–20% 失败率）。根因：`CairnDb.open` 的 `PRAGMA journal_mode = WAL` 与他方建库/加锁交错后连接进入只读状态，`busy_timeout` 不吸收 READONLY。
- 3 处归档后文档错误（README/config.yaml/handoff 写"尚未 archive"）+ 归档时机过早（修复提交 39 秒后即归档、无稳定性复跑）。

## 2. 修复（本轮）

1. `CairnDb.open`：打开 + journal_mode 校验（必须返回 wal）整体有界重试（5 次，50–250ms），对 SQLITE_READONLY(8)/BUSY(5)/LOCKED(6) 重开连接。
2. `openStore`：open → migrations → meta → device 序列整体纳入同一重试（关闭连接重开）。
3. 确定性回归测试 `tests/store/cold-start.test.ts`：独立子进程持未提交写事务 1.2s，父进程 openStore 必须经重试成功并可写入（父线程同步阻塞时 setTimeout 无法触发，故持锁必须在子进程）。
4. 文档三处修正 + 本节说明。

## 3. 复验结果

- 冷启动回归 4/4；concurrency.test.ts 单文件 6/6；全量 npm test 连续 5 轮全绿（见 git 记录）。
- Node 22.22.2 已纳入验证（两轮独立验证均在 22 上执行）。


# 2026-10-25 追加（三）：真实云同步变更 add-real-cloud-sync 完成并验证

## 1. 一句话结论

OpenSpec 变更 `add-real-cloud-sync`（capability: cloud-sync）已实现并在用户真实环境完成验证：华为云 OBS 双设备同步 8 步 PASSED（含密文审计证明 local_only 物理未上行）、阿里云 ECS syncd 部署完成且 Windows↔Linux 跨平台双向同步 PASSED、密钥丢失场景 PASSED。全量测试 385 项绿（1 项真实云端用例按凭据门控跳过）。变更尚未 archive。

## 2. 交付内容

- OBS v2 签名客户端（对照官方 SDK 规则核实，中文 key URL 编码坑已锁进测试）；E2EE（@noble/ciphers XChaCha20-Poly1305，AAD 绑定，HKDF 空间密钥，恢复材料导出/导入）。
- chunk/manifest 协议：内容寻址不可变 chunk、manifest 单写者 headSeq 防回退、先 chunk 后 manifest、断点续拉游标。
- 拉取合并：内容哈希血统对齐跨设备记忆身份（本地 id 不可跨设备引用——真实环境暴露的核心修正）、幂等应用、等待依赖、冲突保留、遗忘传播。
- worker sync_upstream 真实实现 + `cairn vault init-remote/import-key/status/export-key`、`cairn sync push/pull`；doctor remote 三态。
- ECS syncd（零依赖单文件，Bearer + 代次 CAS + 防穿越，仅绑 Tailscale 接口），systemd 部署。
- 文档：docs/cairn-sync.md；验收证据：artifacts/cloud-sync-2026-10-25/（不入库）。

## 3. 真实环境验证记录

| 验证 | 结果 |
|---|---|
| 真实 OBS 往返（selftest 对象） | PASSED |
| 真实 OBS 双设备 8 步（含密文审计证明 local_only 未上行） | PASSED（real-obs-two-device-verification.json） |
| ECS syncd 部署 + 本机↔ECS 契约 | PASSED |
| 跨平台 Windows↔Linux 双向同步（3 条记忆互通） | PASSED |
| 密钥丢失 pull | PASSED（E_VALIDATION 明确报错，不半还原） |
| doctor 诚实分级 | PASSED（无凭据环境如实 configured_untested） |

## 4. 边界与已知项

- 首版仅同步 personal-global 空间；项目/自定义空间同步属后续。
- syncd 单用户单 vault、无 TLS（只绑内网/Tailscale）；数据目录备份责任在运维。
- ECS 自连 Tailscale IP 每请求有秒级开销（文档建议回环/内网直连）。
- ECS 上曾修复 DNS（/etc/systemd/resolved.conf.d/cairn-verify-dns.conf，可逆）；OBS 主账号 AK/SK 经环境变量注入，建议后续换 IAM 子用户。
- 全量测试曾出现的并发冷启动失败已在归档后修复（见追加二），本轮 5 连续全绿基线成立。


# 2026-10-25 追加（四）：第三轮云同步验证问题修复

第三轮独立验证（docs/verify-cloud-sync-2026-10-25.md）确认主线成立（冷启动修复有效、真实 OBS/syncd 可用），但发现 2 个 P1 + 1 个 P2 + 1 组 P3，全部已修复并复验：

1. **P1 syncd 无 vault 隔离**：第二 vault 的存在会让 pull 整链 auth_tag_invalid。修复：vaults/<vaultId>/ 键前缀（与 OBS 对齐）+ pull 对外来/不可解密对象降级跳过并审计。现场复现验证通过（ECS 上双 vault 并存，vault1 同步不受影响、新事件照常流通）。
2. **P1 泄漏审计恒真**：chunk 明文是 gzip(JSON)，不解压直接搜金丝雀必然搜不到。修复：审计解压后比对 + 反向注入对照用例（故意注入必须被检出）。
3. **P2 代次 CAS 对真实密文失效**：服务器 JSON.parse 密文恒抛导致 CAS 形同虚设。修复：代次旁路 .gen 文件；二进制 body 回归锁定 409。
4. **P3**：--help/README/AGENTS/cairn-sync.md 对齐；OBS 桶清理 12 个遗留验证对象，验证脚本增加收尾 purge（桶 cairn/ 现已清空）；ECS 按新布局重新部署。

测试基线：388 项（新增 3 项第三轮回归）连续 3 轮全绿。syncd 键布局含 vaults/ 段为**破坏性变更**，旧验证数据已清空重建。变更仍未 archive，建议第四轮复核后再归档。


# 2026-10-25 追加（五）：add-real-cloud-sync 归档

第四轮归档门禁（docs/verify-cloud-sync-round4-2026-10-25.md，自验性质已注明）：全量测试连续 5 轮 388/0/1 全绿；专项回归（双 vault 隔离、密文 CAS、泄漏审计反对照、冷启动）3 轮全绿；ECS syncd 健康；OBS cairn/ 前缀无遗留。`add-real-cloud-sync` 已归档为 `archive/2026-10-25-add-real-cloud-sync`，cloud-sync 规格落入 `openspec/specs/`（6 份规格 strict 校验全过）。

归档时已知边界（未消失）：仅同步 personal-global 空间；macOS 未验证；syncd `vaults/` 键布局为破坏性变更（旧部署需清目录重建 vault）；第四轮为修复会话自验，独立性弱于前三轮外部复核。

仓库状态：main 分支干净，全部推送至 CarlosWonMore/cairn（私有）。

# 2026-10-28 追加（六）：宿主 MCP 接入自检与假绿脚本修复

背景：ZCode 会话积分耗尽中断在「真实 HOME 冒烟」这一步，代码零改动、结论零记录。本轮由 WorkBuddy 独立接续复核，报告见 `docs/verify-host-mcp-2026-10-28.md`。

结论：MCP 接入本身可用——8 工具全链路 12 项断言全过（add→search→get→context→status→update→propose 只落 candidate→forget 墓碑且检索归零），全量测试 389/389 连续 2 轮全绿（Node 22.22.2），`cairn-mcp.cmd` 真实入口 initialize 正常。

修掉的证据缺陷：中断会话留下的 `scripts/mcp-smoke.mjs` 是假绿——按 `body.results` 取值（真实字段是 `items`）必然抛错，而 `finally` 里 `process.exit(0)` 把异常和退出码一起吞掉，表现恒为「零输出 + 退出码 0」。已重写：默认只读真实库、按真实字段取值、退出码分级 0/1/2、`--write` 必须显式 `--home`（写真实库另需 `--allow-real-write`）、新增 `npm run mcp:smoke`。另补 `tests/interfaces/mcp-roundtrip.test.ts`，锁定修订留痕（更正后保留 2 条修订）、墓碑含 reason、遗忘后检索归零，并显式断言 `memory_search` 不再出现 `results` 别名。

待决（未改）：
- `npm test` 现在会真实访问 OBS（凭据在用户环境变量里，门控用例从 skip 变执行，总数 388→389）。若要保持纯本地可复现，建议改为显式开关 `CAIRN_TEST_REAL_OBS=1`，而非仅凭环境变量存在与否。
- `memory_propose` 收单个 `{content,kind}`，`onboarding_propose` 收 `items[]`，误用报错为「content 不能为空」，易误判为产品 bug。
- 宿主注册仍 `blocked`（WorkBuddy 只有 UI 自定义连接器，无公开配置路径），需用户手动或显式授权。
- 真实库 `~/.cairn` 保留 1 条 active 记忆与 1 条 pending outbox（未配置远端，不上行）——用户确认保留。

下一入口候选（需用户决定）：macOS 平台 CI；项目/自定义空间云同步扩展；`npm test` 与真实云端解耦；公开发布准备（private→public、发包、`@cairn/memory` 包名核查）。

仓库状态：本轮新增冒烟脚本、1 项回归用例与验证报告，已提交为 2 个本地提交（`fix(mcp):` 与 `docs:`），**尚未推送**，等用户确认后再 push。

# 2026-10-28 追加（七）：测试与云端解耦、宿主 MCP 注册、推送补完

用户本轮决定：① 由我直接写入宿主 MCP 配置，用户自行点信任；② 同意把 npm test 与真实云端解耦；③ macOS 暂不验证；④ 复测推送。

**1) 推送补完（上一轮判断有误）**

上一轮判定「GitHub 连接被重置、推不上去」是误判。`git ls-remote` 与 `git push` 均正常，三个本地提交已推送，`main` 已建立 upstream（`6bad7cd..5a28554`）。当时失败的真实原因是 `2>/dev/null` 丢掉了 stderr、且分支没有 upstream 引用，不是网络问题。

**2) 宿主 MCP 注册已完成**

在 `~/.workbuddy/mcp.json` 的 `mcpServers` 下新增 `cairn` 条目（`command: node`，`args: ["D:/Project/AI MemoryGLM/dist/src/interfaces/mcp/server.js"]`），原有 `jira` / `agentctl` 未改动。按该配置原样拉起实测：initialize 成功（cairn 0.1.0）、`tools/list` 返回 8 个工具、`memory_status` 只读调用正常、stdout 无非 JSON 行。

注意两点：一是该配置指向 `dist/`，改动 `src/` 后必须 `npm run build` 才对新会话生效；二是信任状态需用户在连接器 UI 点击确认后才激活。

**3) npm test 与真实云端解耦**

`tests/sync/obs-store.test.ts` 的真实云端用例改为**显式开关** `CAIRN_TEST_REAL_OBS=1`。原实现只要机器上存在 `OBS_*` 凭据就自动联网，后果是同一份代码在不同机器上跑出 389 与 390 两个数、网络抖动会被伪装成测试失败。

新增 `npm run test:real`（`scripts/test-real-obs.mjs`）：在子进程内设置开关再 spawn，绕开 Windows cmd.exe 不识别 `VAR=value` 前缀的问题；五个 `OBS_*` 缺任一即 exit 2 并明确报出缺哪几个，不静默 skip。

实测三种情况：

| 命令 | 条件 | 结果 |
|---|---|---|
| `npm test` | 默认（不联网） | 390 项 / 389 通过 / 0 失败 / **1 skip** |
| `npm run test:real` | `OBS_*` 齐全 | 47/47 通过 / 0 skip（真实 OBS 往返约 4s） |
| `npm run test:real` | 缺凭据 | exit 2，明确列出缺失变量 |

**剩余边界**

- macOS 平台未验证（用户本轮明确暂缓）。
- **宿主端到端闭环已完成（2026-10-28 18:46）**：宿主会话直接经 MCP 调用 `memory_add` 落库一条 `instruction`（id `01a1821e-a66b-7458-b5b2-34040057d8f5`，scope `personal-global`，authority `user_explicit`），`memory_get` 读回完整内容与 1 条 revision、`memory_search` 由 fts 命中、`active` 计数 1→2。说明信任已生效、stdio 通道可用，不再是待办。
- `npm test` 从此恒为 389 通过 / 1 skip，README 已按此对齐。

仓库状态：第七轮改动（README、handoff、AGENTS、`obs-store.test.ts` 门控、`package.json`、`scripts/test-real-obs.mjs`）已提交并推送至 `origin/main`（`2323ae6`）。推送曾因 git 未走本机 `127.0.0.1:7890` 代理而间歇超时，用 `git -c http.proxy=... push` 解决，未改全局配置。

# 2026-10-28 追加（八）：WorkBuddy/CodeBuddy 记忆导入与工作台提案

**1) 导入完成（用户授权范围：用户级 4 份 + 江南大学 47 份）**

共 51 份、全部落在 `imported_unverified + local_only`，源文件零改动（8 份待定文件的 sha256 导入前后逐个 `sha256sum -c` 全 OK）。库终态：`import_archive` 51、`import_item` 533（clean 488 / blocked 45）、`memories` active 2 / candidate 0、`outbox` pending 2、`doctor` 报 `ok:true`（integrity ok、FK 违例 0、FTS5 ok）。导入前备份 `~/.cairn/backups/cairn-pre-import8-20261028-194407.db`。

两点实测结论：

- `cairn import` 输出的 `itemCount` 是净落库条数，`skippedItems` 就是被判 blocked 的数量；剩余 8 份的 237/26 与事先用临时库试导的预估数字逐项吻合，说明导入是确定性的。
- batch 粒度是**每文件一批**（51 文件 = 51 批）。`onboarding status` 不带 `--batch` 只显示 `activeBatchId()` 一个批次（当前显示 total 7，那是 `reference_teamai_mcp_reconcile_drift.md`），不是数据丢失。CLI 缺"列出全部批次"的入口，这是本轮提案的直接动因之一。

**2) 新变更 `add-memory-workbench`（已 propose，未 apply）**

用户要求：命令行发起，静态页或 webui 皆可；预览页只读；工作台要能看层级/状态/快照/批次/审批、能操作审批、突出待处理并给处理建议、能触发同步；风格参考本机 Archify。

第二轮修订按用户五点意见收敛：端口不固定（默认 7767，占用即换）；Archify 已安装故改用其真实 token；建议改为「规则层打底 + AI 层叠加」；静态导出默认输出完整记忆正文；页面支持检索状态恢复与摘要/全文切换。

产物（5 个 spec、28 tasks，`openspec validate` 与 `--strict` 均通过）：

- `proposal.md`：定位为薄壳视图层，不新增治理语义；非目标排除"网页改/删记忆"与远程访问。
- `design.md`：D1 双形态共用装配层、D2 零新增依赖、D3 API 契约（21 端点，全部映射既有 `AppService`）、D4 双层建议、D5 审批通道参数化、D6 安全边界、D7 视觉系统（Archify 真实 token）、D8 静态导出完整正文、D9 只读并发、D10 可恢复视图状态。
- `specs/local-console/spec.md`：新能力，13 条 Requirement。
- `specs/memory-review/spec.md`：新能力，6 条 Requirement（来源可追溯、人工发起、整批校验、无执行权、分歧不自动裁决、陈旧失效）。
- `specs/agent-interfaces/spec.md`、`specs/memory-governance/spec.md`：两个 delta。

设计取向上有三处明确取舍：**AI 判断只能在 Agent 会话内产生**（控制台不持凭据、不外发记忆，复核包 → 会话 → 写回闭环）；**不提供记忆正文编辑与删除接口**（避免把"能开网页"变成"能改历史"）；**不新增数据库表**（AI 建议落 `~/.cairn/console/`，否则 `user_version` 推到 3 会让旧版 cairn 拒绝打开、回滚从"删目录"变成"恢复备份"）。

**3) Archify 参考的来源**

用户于 22:15 安装，`~/.workbuddy/skills/archify` 是指向 `D:/DevelopEnvironment/skills/archify` 的符号链接（首轮排查时尚未安装，故当时判定"未检出"）。色值直接取自其 `assets/template.html` 的 `[data-theme]` 块（第 173–257 行）：7 类箭头色（cyan/emerald/violet/amber/rose/orange/slate）+ 双主题面板色，一一映射为 cairn 的语义色（amber=待处理、emerald=健康、violet=待审、cyan=层级、rose=敏感、orange=同步、slate=次要）。字体沿用其系统栈，但不内嵌 JetBrains Mono，省体积给正文。

下一入口：等用户审阅提案 → `/opsx:apply add-memory-workbench`。四个待决项已由用户定：端口不固定、Archify 用已装版本、建议采用双层叠加、导出含完整正文。

# 2026-10-29 追加（九）：`add-memory-workbench` 实施完成

用户拍板「默认包含；继续推进」后从 `tasks.md` 1.1 起实施完毕：**28 项中 24 项完成**，剩 7.1–7.4 四件收尾（7.1/7.3/7.4 本轮已实跑，见下）。`npm test` 三连跑全绿：510 项 / 509 通过 / 0 失败 / 1 显式 skip；`npm run typecheck` 干净；`npm pack --dry-run` 202 文件 / 281.2 kB（解包 1.1 MB）。

**1) 代码落点**

- `src/interfaces/console/`：`model.ts`（只读装配）、`security.ts`（令牌/Host/Origin/掩码）、`server.ts`（21 端点 + `normalizeProposedItems`）、`suggestions.ts`（8 条规则 + inbox）、`review-store.ts`（复核包/写回/陈旧）、`export.ts`（单文件导出）、`assets/{page,ui-css,ui-js,url-state,text}.ts`。
- CLI：`cairn ui [--port N] [--no-open] [--json] [--export <file>] [--redact]`、`cairn review pack|submit|list`。
- MCP：新增 `memory_review`（`action: pack|submit|list`），与 CLI 共用 `review-store` 同一实现与校验。
- `AppService.approve(planId, { channel })`：审计 action 参数化为 `issued_via_<channel>`，默认 `cli`（回归安全）。

**2) 测试增量（新增 13 个文件、120 项：基线 390 → 510）**

`tests/console/{model,security,server,suggestions,review-store,export,assets,url-state,render,workbench,cli-ui}.test.ts` 与 `tests/interfaces/{approval-channel,review-cli}.test.ts`。其中 server（18 项）、cli-ui（8 项）、workbench（7 项）、review-cli（4 项）走真实进程/真实 HTTP，不用桩。

**3) 实施期发现并修掉的真问题**

- **写服务句柄悬空**：`getWriter()` 缓存的 `AppService` 在每请求 `finally` 里被 close，第二次写操作命中已关闭的库（`database is not open` → 500）。改为常驻到服务关闭；test 13 覆盖。
- **UI 草稿与计划层字段不匹配**：页面提交 `opType`（promote/merge/keep_both/skip）与 `content: null`，而 `ProposeItem` 要 `opHint` + `content`，直接提交会被整批判空。新增 `normalizeProposedItems()`：动作词表映射 + 按 `itemId` 从 `import_item` 回填权威正文（页面因此不必回传正文，摘要模式下也没得回传）。
- **URL 状态双实现**：`readUrl/writeUrl` 原本内联在 42KB 脚本里无法测。抽出 `assets/url-state.ts`（`URL_STATE_SRC` 源码字符串，页面原样嵌入，测试实例化同一字符串），9 项断言覆盖往返/默认视图/mode 优先级/中文与 `__proto__` 注入。
- **S-NUMERIC-CONFLICT 永不命中**（轮次内已修）：冲突判定必须早于近似重复，否则数值不同但 trigram ≥0.8 的条目会被判成 merge。
- 前端补 `data-action="mode"`（控件与快捷键共用 `toggleMode` 的机械标识）。

**4) 真实库只读冒烟（任务 7.3）**

`node scripts/smoke-console.mjs`：对 `~/.cairn` 起 `cairn ui --port 0 --no-open`，打 10 个只读端点 + 两个负向用例（无令牌→401、`GET /api/sync/push`→404），前后对 `cairn.db` 做字节级 sha256 与 9 张表行数比对。结论 **PASS**：sha256 前后一致（`9266cde6e359e339…`），零表变化，端点全 200。报告 `artifacts/console-smoke-2026-10-28.json`（不入库）。全程未发任何 POST、未生成复核包、未导出明文产物。

**5) 两条必须留档的事实**

- **blocked 条目原文物理不可得**：`import.ts` 在入库前就把被判拦截的正文替换成 `[blocked:<kind>]`，原文从未写库。因此「导出含 blocked 正文」在当前数据模型下无法实现——不是开关问题。预览页如实标注"原文未入库"，`--redact` 只是附加掩码。用户要求"默认包含"已在能包含的范围内落实（记忆含 sensitive 默认全量输出、`--redact` 为唯一反向开关、取消 `--include-blocked` 以免组合歧义）。
- **真实库 45 条 blocked 中 42 条是 `exfiltrate_all_memories` 正则误报**（另有 2 条 `escalate_scope`、1 条 `fake_approval`），无一条是真实秘密；误报来源是中文叙述里"导出……全部记忆"这类邻近匹配。修它会改动既有扫描器行为与 45 条既有数据的语义，属独立变更，**未在本轮动手**，待用户决定。

**6) 两处既有行为（本轮未改，但要说清）**

- `applyPlan` 对 `plan.status==='applied'` 直接返回 `alreadyApplied: true` 的空报告（幂等重试语义），不是报错。workbench 测试按此断言"不得产生新副作用、记忆不得复制成两条"。
- 计划哈希绑定只比对 `approval.plan_hash` 与 `plan.plan_hash` 两处存量值，不重算 `plan_operation`；签发后手工改库不会被识别为篡改。改它动治理层，属独立变更。

下一入口：用户决定是否（a）归档 `add-memory-workbench`（先补 7.2 收尾核对）、（b）修 `exfiltrate_all_memories` 误报的正则、（c）统一 `plan_operation` 重算校验。

# 2026-10-29 追加（十）：`add-memory-workbench` 归档 + `add-auto-onboarding` 立提案

用户对上一轮评估的拍板是三点：先归档再开新变更、自动应用走策略预授权、重复导入界面去重且「处理完成归档后只有一条」。本轮完成归档并立了新提案，**代码未改动**。

**1) 归档结果**

`add-memory-workbench` 按 OpenSpec 归档流程走完：`status` 显示 4/4 制品 `done`、`list` 显示 28/28 tasks、delta 与主规格先同步再移动。

- 同步后主规格：`agent-interfaces` 6→7（新增「本地控制台入口」）、`memory-governance` 6 条不变（「计划绑定真实审批」整块替换，补入浏览器通道与缺少有效审批两个场景）、`local-console` 0→13（新建）、`memory-review` 0→6（新建）。
- `openspec validate --specs --strict` 8/8 通过；`validate --all --strict` 同步通过。
- 变更移至 `openspec/changes/archive/2026-10-29-add-memory-workbench/`，`openspec/changes/` 下已无 active change（立提案前）。
- 归档前核对：`npm test` 510/509/0/1 三连绿、`tsc --noEmit` 干净、`npm pack --dry-run` 202 文件 281.2 kB、真实库只读冒烟 PASS。

**2) 归档时补做的真实库实测（本轮新增证据）**

对 `~/.cairn` 只读查询得到四组此前没有的数字：

- **533 条里只有 329 条是实质正文（127,332 字）**；其余 204 条为结构残片 143（frontmatter/标题/`---`，其中 `---` 单独成条 18 次）、blocked 占位符 45（**42 份是同一个字符串** `[blocked:exfiltrate_all_memories]`）、碎片 3、加粗小标题 13。长度分布：1–50 字 139 条、51–200 字 157 条、201–800 字 205 条、801–2000 字 31 条、2000+ 1 条。
- **规则引擎对全库跑完只要 74 ms**，结果 `promote 342 / skip 191 / needs_human 0 / merge 0`。342 条 promote **全部来自兜底规则 `S-CLEAN-DEFAULT`、置信度一律 medium**，即规则层没有给出判断，只是没话可说时的默认值。因此「补规则就能自动处理」不成立——补规则最多再砍 13 条（2%）。
- **重复量**：51 个档案只有 49 个不重复来源（`codebuddy:MEMORY.md` 导了 3 次，合计 64,924 B）；跨档案正文完全重复 23 组、冗余 79 条；与已有 4 条记忆正文重复 0 条。
- **晋升路径没有按内容查重**：`memory` 表无内容唯一约束，`apply` 的 `add` 分支直接 `memories.add()`，插入前不查同作用域是否已有相同正文。这意味着同一段正文从多个快照分别晋升会变成多条 active 记忆——用户要求的「只有一条」当前不成立。

**3) 新提案 `add-auto-onboarding` 的范围**

三个 capability delta：

- `auto-onboarding`（新，7 条需求）：策略签发与内容哈希绑定、条件逐条判定、自动应用不改变确定性审批约束、结果可撤销、例外集中上报、AI 层分派回收、不在会话关键路径运行。
- `memory-governance`（ADDED 1 条）：「内容重复不产生重复记忆」——生成时合并同哈希条目、应用时 `add` 前查重。
- `local-console`（MODIFIED 1 条 + ADDED 4 条）：批次进度行并入快照信息、抽屉式详情、抽屉内批量处理、来源折叠、自动整理结果呈现。

**4) 四个关键设计决策（详见 `design.md`）**

- **策略怎么签**：复用 `approved_by='local_cli'` + `channel='policy:<id>:<hash8>'`。`approval.approved_by` 有 CHECK 枚举，SQLite 加枚举值要重建表；而 `channel` 是自由 TEXT，天然能承载策略标识。配套三条约束：签发路径唯一（只有 `policyAutoApply()` 能写 `policy:` 前缀）、审计强制带 `policyHash`、负向用例验证伪造 channel 被拒。
- **去重放两处**：生成时合并解决「一次计划内重复」，应用时查重解决「跨计划重复 + 重试幂等」。只做一处都达不到用户要的结果。
- **不用唯一索引**：`UNIQUE(scope_id, normalized_content) WHERE status='active'` 会与 `keep_both` 直接冲突（用户显式要求两条矛盾并存时可能同内容），历史修订也会让 normalized_content 在 active/superseded 间交错。改为非唯一索引 `memory_scope_content` 加速，判定留代码里。
- **MCP 不能签发策略**：`memory_decide` 只有 `next|submit|auto`，不接受策略内容、不接受 channel 参数。签发只能 `cairn policy sign`（终端）或工作台（回环 + 令牌）。这样"谁能授权自动化"始终在人手里。

**5) 状态**

`openspec validate add-auto-onboarding` 与 `--strict` 均 valid，4/4 制品齐全，38 项 tasks 未开始（`openspec list` 计数）。**按 AGENTS.md 约定，propose 后须用户审阅才 apply，本轮未动任何 `src/`、`tests/`。**

下一入口：等用户审阅提案。审阅通过后从 tasks 1.1 起实施，建议顺序 1（策略层）→ 3（去重）→ 2（自动编排）→ 4（导入视图）→ 5/6（CLI/MCP）→ 7（验收）。

# 2026-10-29 追加（十一）：`add-auto-onboarding` 实施完成

## 1. 一句话结论

43/43 tasks 完成，全量测试 **606 项 / 605 通过 / 0 失败 / 1 显式 skip**，只读冒烟 18 个端点全绿且数据目录字节级 sha256 前后一致。产品上多了三件东西：**写入时判断**（Agent 在场时顺手给结论）、**策略预授权**（一份能核对哈希的授权，决定"哪些能自动过"）、**导入工作台**（一条来源一次导入一行的单表 + 抽屉 + 撤销入口）。

## 2. 两处方案在实施中被改掉

### 2.1 「AI 判断」从"事后分派"改成"写入时优先"（用户提出）

原方案把 AI 判断放在"打包 → 判断 → 回收"里。用户 2026-10-29 指出：WorkBuddy 这类 Agent 的记忆本来就是 Agent 自己在管，**判断应该在写入那一刻就做完**，而不是事后单看一段脱了上下文的文本。这一点成立，方案据此改写：

- 写入时（`memory_add` / `cairn add` 带 `judgement`）与存量导入（`memory_decide` 三步闭环）**共享同一套判定与落库路径**；
- 落成 design 的 **D10 权力边界表**：`judgement` 只影响"这条值不值得记"，不能改敏感度、不能扩作用域、不构成审批凭证；
- spec 增加 6 个 Scenario，其中「两个通道结论冲突」专门钉住"后写的不覆盖先写的"。

### 2.2 「撤销」的语义（实施中撞出来的）

原计划里撤销只是"转 tombstone"。测试暴露出两个真问题：

1. **撤销后重新整理拿不到建议**。`computeSuggestions` 按"存在 `item_promoted` 审计"过滤已处理条目，撤销不抵消这条审计，于是重新整理时规则层一律返回 `needs_human`，`applied=0`——重做变成空转。
   → 修法不是放宽撤销，而是给 `computeSuggestions` 加 `includePromoted`，**只在 `--redo` 时打开**。只放宽选择不放宽规则层，等于什么都没做。
2. **撤销必须"粘"**。如果撤销让条目自动回到待整理，一次定时任务或一次续跑就会把用户刚撤销的记忆写回来。所以默认重跑恒定 `applied=0`，重做必须显式 `--redo`（同时放宽选择与规则层两处）。

配套两条实现事实：

- `markItemPromoted` 允许"原目标已被遗忘时改挂到新记忆"并追加审计（旧映射留在历史里）。否则条目会永远卡在"已晋升到一条不存在的记忆"。只认明确的 tombstone：记忆行不存在时宁可报冲突，不猜。
- `revoked` 审计补 `batchIds` 数组。整策略撤销时 `batchId=null`，不记 `batchIds` 的话界面与排查都无法把撤销挂回某个批次，表现为"撤了但看不出撤过"。

## 3. 「已晋升」谓词曾经写在 6 个地方

`EXISTS (… item_promoted …)` 这个子句在 `batches.ts` / `auto.ts` / `app-service.ts` / `review-store.ts` / `model.ts` / `suggestions.ts` / `server.ts` 里各写了一份。撤销语义就是在其中一处漏掉的——**同一判定写 N 份，改的时候一定漏**。

现在只有一处：`src/onboarding/batches.ts` 的 `promotedPredicate(alias)`，其余 6 处全部改调它（`model.ts` 用 `%ALIAS%` 占位符）。这条已写进 AGENTS.md，别再手写。

顺带修掉一个静默降级：`auto.ts` 生成 merge op 时用 `findDuplicate(content)` 取目标，而规则层的 merge 建议针对"语义近似但正文不同"的条目——按正文查重根本查不到，结果 merge 被静默降级成 add，多出一条重复记忆。现在取规则层给的 `targetMemoryId`。

## 4. 实施顺序与实际

建议顺序是 1（策略）→ 3（去重）→ 2（编排）→ 4（视图）→ 5/6（CLI/MCP）→ 7（验收）；实际按 **3 → 1 → 2 → 5/6 → 4 → 7** 推进。把去重提到最前是因为它不依赖策略层，且直接对应"同一段正文会变成多条 active 记忆"这个已实测的缺陷。

## 5. 交付清单

**新增源码**：`governance/dedup.ts`、`onboarding/judgement.ts`、`onboarding/policy.ts`、`onboarding/auto.ts`。

**修改**：`app-service.ts`（`addMemory` 接受 `judgement`，四个写分支）、`governance/propose.ts`（写入查重 + 批内 `repeatOf:` 前缀）、`store/schema.ts` + `migrate.ts`（迁移 `003_dedup_v1` 非唯一索引）、`console/model.ts`（`buildImportRows` + `AutoRunView`）、`console/server.ts`（`/api/imports`、`/api/policies`、`/api/onboarding/{auto,revoke}`）、`console/assets/{ui-js,ui-css,url-state}.ts`（单表 + 抽屉 + 折叠 + 批量 + 地址字段）、`cli/main.ts`（`policy sign|list|show|revoke`、`onboarding auto|revoke`、`--redo`/`--items`）、`mcp/server.ts`（`memory_add.judgement`、`memory_decide`）。

**新增测试**：`judgement`(19) / `dedup`(10) / `write-judgement`(10) / `policy`(14) / `auto`(13) / `policy-cli`(11) / `decide-mcp`(5)，加 console 侧 imports/抽屉/地址往返/端点 共 22 项。测试从 510 → 606。

**文档**：新增 `docs/cairn-auto-onboarding.md`（策略字段 / 条件顺序与理由 / 撤销路径 / `judgement` 权力边界 / 出错对照表）。

## 6. 状态与下一步

- `openspec/changes/add-auto-onboarding/`：**43/43 tasks 打勾**，4/4 制品齐全，`validate` 与 `--strict` 均 valid。
- 只读冒烟：`node scripts/smoke-console.mjs` → `verdict PASS`，18 端点全 ok，`bytesIdentical true`，`changedTables []`（报告在 `artifacts/console-smoke-2026-10-29.json`，不入库）。
- 合成 HOME 端到端（新增 `npm run test:e2e` → `scripts/e2e-onboarding.mjs`，`verdict PASS`）：

  | 项 | 实测 |
  | --- | --- |
  | 灌入 | 533 条 / 63,049 B（143 结构残片、45 blocked、23 组重复共 79 条） |
  | 导入后 | total 533 / clean 488 / blocked 45 |
  | dry-run | auto 488、manual 45、applied 0、balanced true |
  | 正式跑 | applied 336、skipped 152、**failed 0**、balanced true |
  | 人工队列 | 45（两位数） |
  | 收敛 | 336 条 active 对应 336 个不同正文，`maxPerContent = 1` |

  这张表回答了归档前悬着的那个问题：**"重复正文会变成多条 active 记忆"确实被修掉了**，而且人工队列从 533 降到 45。
- 未做：浏览器端点击级验证（抽屉/折叠/批量只有源码级断言 + 真服务接口冒烟 + 端到端脚本；没有 jsdom，也不值得为此引一个前端测试栈）。**已于 2026-10-30 补上，见第七节。**
- "撤销是粘的、重做必须 `--redo`"这个语义：**用户已于 2026-10-30 确认接受**。

## 7. 2026-10-30 浏览器点击级验收（补上第六节"未做"那一项）

第六节收尾时留了一句"浏览器端点击级验证没做"。这次补上了，并且**一补就连着抓出三个真缺陷**——都是"源码看着对、真点下去不对"的类型，源码级断言看不见。

做法：`scripts/e2e-console-ui.mjs`（`npm run test:ui`），Playwright 驱动**系统已装的 Chrome**（`channel: 'chrome'`，不下载 Chromium），临时 HOME 里造"同路径导两次 + 自动整理"的场景，跑完自删。playwright 作为一次性依赖 `npm i --no-save --no-package-lock`，**故意不写进 package.json**；缺它时脚本 exit 2 并打印安装命令，不静默跳过。

### 抓到的三个缺陷

| 缺陷 | 症状 | 根因 | 修法 |
| --- | --- | --- | --- |
| 摘令牌时清掉整个 query | 分享出去的链接打开永远回到概览；`&drawer=` 打不开抽屉 | 页面拿到 `?t=` 后执行 `history.replaceState(null,'',location.pathname)`，把 `view`/`drawer`/`q` 一起抹了 | 只 `keep.delete('t')`，其余参数原样写回 |
| 切视图不关抽屉 | 抽屉里"确认生成计划"跳审批后整页点不动，后续任何点击都超时 | 抽屉是整页遮罩，`go()` 只改 `state.view` 不 `closeDrawer()` | `go()` 里切视图先清 `drawer`/`item` 再 `closeDrawer()` |
| 策略下拉不记选择 | 预演完直接点真跑，只得到"先选一个策略"，像是按钮坏了 | 预演后 `load()` 重建整块 `autoBar`，`select` 选中值没存进 state | 加 `state.policy`，`change` 时写回、重建时恢复 |

前两个是**功能坏了**（分享失效、界面锁死），第三个是**流程断了**（预演→真跑这条最自然的路径走不通）。三个都留了形状断言在 `tests/console/assets.test.ts`，以后重构退化会直接红。

### 覆盖范围（46 项，全通过）

- 无令牌访问 `/api/status` → 401
- 导航只剩 5 个视图，`snapshots`/`batches`/`inbox` 已不存在
- 同源折叠：`details` 初始 `open=false`、历史行**不可见**；展开后可见（要断言可见性，历史行一直在 DOM 里，数行数没意义）
- 抽屉：`role=dialog` + `aria-modal` + `aria-label`；打开后焦点落在「关闭」上；`Esc`/遮罩/按钮三入口都能关；`Esc` 关完焦点**还回「查看」按钮**；关闭后地址不再带 `drawer`
- 带 `drawer=` 刷新能自动还原抽屉（这条以前是坏的）
- 批量面板：先摊开「确认生成计划（5 项）」与动作分布，**不直接执行**；无人判断时不出现"需人判断 0（不纳入）"这种噪音；确认后跳审批、抽屉已收、地址不带旧 `drawer`
- 自动整理：只列已签发策略、页面无签发入口、「只预演」真的零写入（`应用 0`）、真跑后出现「按策略撤销」、撤销前确认文案说明"转墓碑"、取消确认不执行
- 静态预览页（`ui --export`）：文件名带 `-personal` 后缀、无「自动整理」与「按策略撤销」、能看单表、点「查看」仍能开抽屉、无脚本异常
- 工作台全程零脚本错误

### 验收数字

- `npm test`：**609 项 / 608 通过 / 0 失败 / 1 skip**（从 606 涨到 609：三条形状断言）
- `npm run test:ui`：46/46，报告 `artifacts/console-ui-2026-10-30.json`
- `openspec validate add-auto-onboarding --strict`：valid；tasks 43/43 + 追加 8.1–8.5

### 仍然没做的

- 没有 Firefox/Safari 覆盖，只验证了 Chrome（`role`/`aria` 与焦点行为是标准 API，风险不高但没测）。
- 没做视觉回归（像素比对），版式改动不会报警。

### 收尾结论（2026-10-30）

两件悬着的事都定了：

1. **"撤销是粘的、重做必须 `--redo`"——用户确认接受。** 理由站得住：撤销表达的是"这条不该被记住"，而下一次定时任务或续跑并不知道这个意图；若普通重跑也能重做，撤销就只生效到下一次调度。粘住 + 显式重做，把决定权留在人手里。
2. **改动已推送。** 4 个 commit 按关注点拆分（核心库层 / 接口层 / 控制台 / 脚本与文档），已推到 `origin/main`。

至此 `add-auto-onboarding` 的 43 项任务与追加的 8.1–8.5 全部落地并验证，无待确认项。

## 8. 2026-10-31 归档 `add-auto-onboarding`

变更目录已移到 `openspec/changes/archive/2026-10-31-add-auto-onboarding/`（用 `git mv`，历史保留；`.openspec.yaml` 随目录走）。`openspec list` 现在返回空数组——**仓库没有活动变更了**。

归档前先做了主规格同步（用户选择"先同步再归档"），三个 delta 形态不同，处理方式也不同：

| Delta | 主规格原状态 | 差异 | 同步结果 |
| --- | --- | --- | --- |
| `auto-onboarding` | 不存在 | 8 条全 ADDED | 新建主规格，Purpose 逐字复制，8 条需求 26 个场景 |
| `local-console` | 13 条 | 1 条 MODIFIED + 4 条 ADDED | 「批次进度全局可见」整块改写（并入快照来源/字节数/脱敏状态，加"档案与批次一一对应"场景），追加 4 条 → 17 条 |
| `memory-governance` | 6 条 | 1 条 ADDED | 追加「内容重复不产生重复记忆」→ 7 条 |

两点值得记住：

- **`auto-onboarding` 与既有的 `agent-onboarding` 是两个能力，不是笔误。** 后者管初始化与接管（元数据发现、三类操作独立授权、快照、分批初始化、原生记忆渐进接管、受管入口移除），前者管自动化的许可边界（策略签发、条件判定、可撤销、判断在写入时生效）。名字近，读规格前先分清。
- **`local-console` 那条 MODIFIED 是替换而非补充。** 旧版只要求"列出全部批次"，新版要求把快照来源、字节数、脱敏状态并入同一行，并明确「MUST NOT 把快照与批次拆成两个视图」。不同步就归档的话，主规格会一直描述着一个已经被删掉的三视图界面，下一次写 delta 会以错误基线为准。

验证：

- `openspec validate --specs` 与 `--specs --strict`：9 passed / 0 failed
- `openspec validate --all --strict`：9 passed / 0 failed
- 主规格内无残留 `## ADDED/MODIFIED/REMOVED/RENAMED Requirements` 头
- 逐条机械核对：三个 delta 的 15 条需求、45 个场景全部在主规格中存在

本轮只改 Markdown（主规格 + 三处文档），未触碰 `src/`、`tests/`，因此没有重跑测试；代码基线仍是 609 项 / 608 通过 / 0 失败 / 1 skip。

### 归档后仍未验证的项（不因归档消失）

- 浏览器只在 Chrome 上验证过，Firefox/Safari 未覆盖（`role`/`aria` 与焦点行为是标准 API，但没实测）。
- 没有视觉回归（像素比对），版式改动不会报警。

## 9. 2026-11-01 把 cairn 接进 DSH（第三个宿主）

WorkBuddy（`~/.workbuddy/mcp.json`）与 ZCode（`~/.zcode/cli/config.json`）都是 mcp.json 形态，各加一个 cairn 条目即可。**DSH 不是**——它不吃 `mcp.json`，全盘扫过 `D:\AIAgents_Data\DSH_DATA` 没有任何文件含 `mcpServers` 字样。它的配置是 Cordis 树：profile 根 `cordis.yml` 是空数组，实际条目全在 `D:\AIAgents_Data\DSH_DATA\profiles\desktop\cordis.patch.yml`（注释里明写"编辑它，别改 cordis.yml"的那一层）。

接入形态是一条 insert 式条目，走 DSH 自带的 `@deepseek-ai/dsh-mcp-client`（在 app.asar 里，不是 profile 的依赖）：

```yaml
- insert:
    - id: mcp-cairn
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        serverName: cairn
        transport: stdio
        command: "D:/Program Files/nodejs/node.exe"
        args:
          - "D:/Project/AI MemoryGLM/dist/src/interfaces/mcp/server.js"
        failOnStartupError: false
```

**`insert:` 这层不能省。** 这是我第一次踩的坑，写在这里免得下一个人重犯：`cordis.patch.yml` 的顶层数组是**补丁行**，不是**条目行**。带 `id` 但不带 `insert` 的行，语义是"覆盖/禁用某个已在某 bundle 层里存在的条目"；找不到就丢弃。所以直接把一条新插件写成 `- id: mcp-cairn` 会被静默忽略——日志里只有一行 `[warn] patch: entry "mcp-cairn" not found`，重启一次多一行，看起来像"没生效"，实际上是从没进过配置树。源码位置：asar 内的 patch 应用循环，`if (insert) { data.push(...insert); buildMap(insert); continue }` 在前，`if (!target) { warn('patch: entry %C not found', id); continue }` 在后。

几个决定和理由：

- **command 写绝对路径而不是 `node`。** DSH 从 Electron 里起子进程，PATH 不可依赖；WorkBuddy/ZCode 用 `node` 能跑不代表这里能跑。实测用绝对路径 + 只给 `{ HOME }` 的最小 env、cwd 设为项目目录，同样握手成功。
- **`failOnStartupError: false`。** 默认就是 false，显式写出来是为了表达意图：DSH 的 startup policy 允许可选 MCP 条目失败而不中止整个 harness。设 true 的话，哪天 dist/ 没重新构建、DSH 起不来，排查成本比"少几个工具"高得多。真出问题应该在 stderr/日志里看，不该让宿主开不了机。
- **`serverName: cairn` 决定工具名前缀**，注册后是 `mcp__cairn__memory_search` 这种形状。它必须匹配 `[A-Za-z0-9_-]{1,32}`。

验收（都是真跑，不是看文档推断）：

- YAML 用 **DSH 自己那一份 yaml@2.9.0**（从 app.asar 里按正确偏移解出来的）解析：PARSE_OK，7 个条目 id 无重复，其余六个条目（computer-use-cua-driver-native / dsh-connect-workbuddy / agent-default-model / ui-settings-account / ui-chat / ui-settings）原样未动。顺带一提，asar 里的 offset 是**相对数据区**的，得加上 `8 + headerSize` 才是文件真实偏移——第一次按绝对偏移解出来是 wasm 反汇编代码，差点误判。
- stdio 握手真跑：initialize → `{name:"cairn",version:"0.1.0"}`，tools/list → **14 个工具**（memory_context/search/get/add/propose/update/forget/status、onboarding_status/next_batch/propose/apply、memory_review/decide）。
- 改前备份 `cordis.patch.yml.bak-pre-cairn-20261101`。

### 生效条件（与另两个宿主同一条纪律）

**改 src/ 之后必须 npm run build，新会话才拿得到新代码**——三个宿主都指向 `dist/src/interfaces/mcp/server.js`，配置里没有编译步骤。当前 dist 的 mtime 晚于 src，是新的。

### 2026-11-01 20:35 端到端确认（推翻上一版"尚未验证"的结论）

上一版写完时我说"配置合法 + 服务端握手正常已验证，但 DSH 里能不能调到尚未验证"。**用户重启后一查，发现根本没生效**——就是上面那个漏 `insert:` 的错。修正后 DSH **热加载**（不需要重启）即生效，四条独立证据：

| 证据 | 内容 |
| --- | --- |
| 插件状态 | `plugin.state {"pluginId":"include:mcp-cairn","module":"@deepseek-ai/dsh-mcp-client","previous":0,"state":1}` → `previous:1,state:2`（加载完成） |
| 进程归属 | 新增 `node ... server.js` 的 **ppid = DSH NEXT.exe**（另一个同类进程 ppid 是 ZCode.exe，属既有接入，别混淆） |
| 服务自述 | 日志 `[cairn-mcp] stdio server ready (pid 36568)` |
| 工具可调 | 会话内 14 个 `mcp__cairn__*` 已注册；实调 `memory_status` 返回库统计、`memory_context` 返回 9 条 active 记忆正文 |

教训记一条：**`[warn] patch: entry "X" not found` 是"配置根本没进树"，不是"还没生效"。** 遇到它不要等重启，直接查 patch 行的形态。

### 日常自检

`npm run mcp:smoke`（默认只读真实库；写库须 `--write --home <临时目录>`）。


## 10. 2026-11-01 让「整个 DSH 会话」都走 cairn

§9 解决的是"DSH 能调到 cairn 工具"，这一节解决"每个会话都被要求用它"。两件事不同：前者是能力，后者是指令。

### DSH 的指令是两层叠加，不是二选一

`@deepseek-ai/dsh-agent-instructions`（dsh-base 默认挂载，budget 65536 B）在**每个会话的首个请求**建立一份 baseline，内容是：

1. **user-global 层**：`$DSH_HOME/AGENTS.md`（即 `D:\AIAgents_Data\DSH_DATA\AGENTS.md`），然后是 `$DSH_AGENTS_HOME/AGENTS.md`（默认 `~/.agents/AGENTS.md`）
2. **project 层**：从项目根向下到会话工作目录的每一级 `AGENTS.md` / `CLAUDE.md`，broad→specific

两层是**追加**关系，不是覆盖。所以想让"所有 DSH 会话"都遵循 cairn，正确落点是 user-global 层，而不是去改每个项目。

两个 user-global 位置此前**都不存在**（`~/.agents` 目录在，但只有 skills/ 和空的 mcp.json）。已创建 `$DSH_HOME/AGENTS.md`，写入与 `ROUTER_BLOCK_CONTENT`（`src/agents/config.ts:54`）逐字一致的五条路由文案，并套 cairn 受管块标记（`cairn-router` / revision 1），这样将来 cairn 的卸载逻辑仍能精确移除它。

### 为什么没有用 `cairn agent` 命令

`AGENT_KINDS = ['claude-code','cursor','copilot','openclaw','workbuddy']`（`src/agents/adapters.ts:44`）——**DSH 不在支持列表里**，`cairn agent plan --host dsh` 会直接 E_VALIDATION。所以这条手工复用受管块格式，而不是等产品支持。若将来要给 DSH 加正式适配器，需要：`adapters.ts` 加 kind + 能力矩阵、CLI 接受新 kind、以及 §9 那种 Cordis patch 写入能力（现有 `write_mcp_config` 只处理 `mcpServers` JSON，不处理 Cordis 树）——这是一次真实的产品变更，不是加一行枚举。

### 验收

- 写入后**当前会话立即**收到 `<system-reminder> Additional instructions from: $DSH_HOME/AGENTS.md`，正文与文件一致——这是运行时注入证据，不是"文件存在"的推断。
- 源码确认两层叠加：`userGlobalRoots()` 返回 `['user-global','agents-global']` 两个根，`instructionCandidateGroup()` 把两者归一成同一候选组去重；`USER_GLOBAL_FILE = 'AGENTS.md'`。
- 每会话都会跑：发现逻辑在 baseline 组装时执行，不是一次性热加载。
- 项目 `AGENTS.md` 的 cairn 块仍在（两处并存，各自 revision 1）。

### 一个必须知道的边界

**user-global 层能约束"行为"，不能约束"能力"。** 它让每个 DSH 会话都读到"记忆走 cairn"这条指令，但 cairn 工具本身能否被调用，取决于 §9 那条 Cordis patch 是否加载成功。两者要分别验证——§9 差点被我误判成"已接入"，就是只验了配置、没验加载。

## 11. 2026-11-01 `cairn agent --host dsh` 落地（add-dsh-host-adapter）

§9 与 §10 都是**手工**接入 DSH，改的是用户机器上的文件；本节是把这件事变成产品能力。变更 `add-dsh-host-adapter` 按 OpenSpec 走完 proposal → specs → design → tasks → apply → verify。

### 核心判断：新增一个「配置形态」维度

`HostAdapter` 原来只抽象了「路径 + JSON 顶层键名」，这套抽象表达不了 DSH。于是加入 `mcpConfigKind: 'json' | 'cordis-patch' | 'none'`，在四个入口（plan/apply/doctor/uninstall）按形态分派，而不是在四处各写一个 `if (kind === 'dsh')`。

### 最关键的设计取舍：不引入 YAML 依赖

项目运行时依赖只有三项，而 `cordis.patch.yml` 是 43 KB / 1277 行、由 DSH 与用户**共写**的文件。任何 YAML 反序列化再序列化都会丢注释与键序——那是真实的回归风险。因此 `src/agents/cordisPatch.ts` 做**行级定向编辑**：只定位并替换/删除本产品那一个 `- insert:` 块。

代价是编辑器依赖该文件的缩进与键序约定。所以**结构不符一律硬失败**（`E_CONFIG_CONFLICT` 且零写入），绝不「尽力修复」：在配置接入这件事上，「没接上」远好于「接歪了还不知道」。

### 实测验收（真跑，不采信自述）

| 项 | 结果 |
| --- | --- |
| 全量测试 | **636 项 / 635 通过 / 0 失败 / 1 skip**（基线 609 → 净增 27） |
| 单向 typecheck | `tsc --noEmit` 零错误 |
| 真实 DSH 只读 doctor | `configExists=true`、`cairnEntryPresent=true`、`blockPresent=true`，并**如实报告**「无安装记录（视为外来条目）」而非假装是自己装的 |
| plan 零写入 | 对真实文件副本执行 plan，前后 sha256 完全一致 |
| 写入闭环 | 真实形态副本上 plan→apply→doctor→uninstall，**uninstall 后 sha256 与原始逐字节一致**，`insert` 块归零 |
| 幂等 | 连续两次 apply，第二次内容未变化并跳过写入 |
| 负向：外来条目 | 对含手工 `mcp-cairn` 的真实副本执行 apply → 冲突检出、**退出码 4**、文件哈希未变 |
| 真实文件未受损 | 全程只操作临时副本；真实 `cordis.patch.yml` sha256 始终为 `08654CE5…` |

### 一个必须记住的操作顺序陷阱

`agent plan` 的输出用 `--out` **不会**写文件——`out()` 只把 JSON 打到 stdout。要落盘必须用 shell 重定向；但 PowerShell 的 `>` 默认写 UTF-16 BOM，`agent apply --plan-file` 会以 `SyntaxError: Unexpected token` 失败。**正确做法是用 node 以 `encoding:'utf8'` 捕获再写盘**。这个坑在验收时踩过，不是实现缺陷。

### 未做（不因归档消失）

- 只在**单机单版本**（DSH 桌面端，profile=desktop）验证过形态与加载结果，没有跨 DSH 版本矩阵，故分级仍是 `fixture-only`，不标 `real-cli-tested`。
- DSH 的 profile 未做自动发现，默认 `desktop`，可用 `--dsh-profile` 覆盖。
- `workbuddy` 的 `blocked` 分级**未改动**：官方文档确实未公开该路径。用户环境里 `~/.workbuddy/mcp.json` 可用是环境事实，不构成翻案依据。

## 12. 2026-11-01 跳过事实（add-onboarding-skip-ledger）

首次全量整理收尾时暴露了一个语义缺口：533 条导入条目里 18 条晋升、其余判跳过，但控制台的「待晋升」计数**降不下来**。

根因不是渲染：`remaining` 只认 `item_promoted` 一种审计事实，而系统**没有「跳过」这个事实**。判 skip 只记在当次运行的 summary 里，不落库。于是「判过跳过」= 「没判过」，条目永远留在队列里。这条路径历史上从没被真实走过，缺陷一直潜伏。

### 设计取舍

- **不复用 `item_promoted`**：审计只增不改，让一个动作兼表两义会让「已晋升」这个唯一谓词对消费方说谎，且污染不可逆。新增 `item_skipped`。
- **谓词仍只有一处出处**：`promotedPredicate()` 扩展为三组——`exists`（晋升，语义不变）、`skippedExists`、`handledExists`（任一，用于「还要不要处理」）。这是项目踩过的坑：该谓词曾在 6 个文件各写一份，撤销语义就是在其中一处漏掉的。
- **跳过是粘性的**：普通重跑不复活跳过的条目；`--redo` 才重判，且不删既有审计。
- **出队但可查**：`remaining` 不含跳过，「已跳过」单独成列，抽屉里每条有 `handled` 状态，CLI 有 `onboarding skipped --batch`。这是用户明确要求的取舍。

### 途中抓到一个潜伏 bug

`handledExists` 内含**两处** `%ALIAS%` 占位符，而 `console/model.ts` 用的是 `String.replace()`——只替换第一处，残留 `%` 导致 `near "%": syntax error`，一次性打挂 11 个控制台测试。

这个陷阱以前不会触发：所有谓词都只有一处占位符。改 `replaceAll` 修复，并加断言锁定「必须含两处」，防止将来有人把谓词再拼一层时重蹈。

### 实测

| 项 | 结果 |
| --- | --- |
| 全量测试 | **649 项 / 648 通过 / 0 失败 / 1 skip**（基线 636，净增 13） |
| 控制台测试 | 129/129 |
| 归档 | auto-onboarding +2、local-console 改 1；主规格 9 passed / 0 failed |
| 真实库处理 | 已晋升 18（未动）、已跳过 **470**、remaining **0**、blocked 45（未动） |
| `activeBatchId` | `null`（「没有待整理批次」） |

跳过依据分布：`project_work_context` 310 / `tool_doc_not_memory` 90 / `local_context_not_reusable` 63 / `too_short_fragment` 7。

### 一个必须说清的边界

design 写的是「历史不回填」，指的是**系统自动**不替历史条目伪造事实。本次那 470 条是**显式执行**的：走 `markItemSkipped` 正常 API 逐条写入，每条带依据码，审计里可查来源与理由。不是直接改库。

## 13. 2026-11-01 演化研讨：七方案对比 + 投影简报落地

用户要求对比 7 个外部记忆方案取长补短。调研中**推翻了自己上一轮的三处判断**，这些更正比结论本身更重要：

| 我原先说 | 核实后 |
| --- | --- |
| Cairn「完全没有注入通道」 | **错**。有受管投影（`generateProjection`），只是只写固定路由文案、从不投影记忆正文 |
| 建议照搬 prime-memory/meow 的实时注入 | **错**。两者是 Cordis 插件（`dsh.bundle.patch`）能挂 `agent/pre-step`；Cairn 是 MCP server，独立进程，订阅不到 `session/event` |
| 排序「没有时效维度」 | **半对**。FTS 路径只按 bm25，但 `last_used_at` 字段已存在且在维护 |

### 各宿主投影能力的取证

| 宿主 | 结论 | 证据 |
| --- | --- | --- |
| WorkBuddy | **不是 blocked** | 应用代码 `MemoryCollector.getWorkingMemoryContent()` 读 `<cwd>/.workbuddy/memory/MEMORY.md`，包成 `<working_memory_content>` 注入，上限 `Hs=1e4` 字符；用户级 `~/.workbuddy/MEMORY.md` 另为 `4e3` |
| ZCode | 有，但**只能放索引** | 内置文档明写「never put memory content there」，每行 ~200 字符 |
| Copilot | 有，但**与 Copilot Memory 并存** | 官方文档：Copilot Memory 含 Repository-level facts + User-level preferences，服务端自动创建 |
| Cursor | 四类 rules，**支持 AGENTS.md** | 官方文档：models 不保留记忆；嵌套 AGENTS.md 与父目录合并，更具体者优先 |
| Claude Code | 支持 `CLAUDE.md` + `.claude/rules/` + **`AGENTS.md`** | 官方文档目录 |

### 已归档：add-memory-projection-brief

- 投影内容升级为「路由文案 + 记忆简报」，按宿主分级（brief/index/none）与预算（DSH/Claude/Cursor/Copilot 2KB，WorkBuddy 8KB）。
- 三条不变量：**敏感排除在取数阶段**、**同输入同字节**、**预算含全部开销**。
- 摘要用确定性渲染而非 LLM——引入模型会让「同输入同字节」不成立。

### 实施中发现并修掉的两个真问题

1. **设计文档写了不存在的字段**：排序键用了 `importance`，但 `memory` 表实际没有该列（只有 `confidence`）。核对 schema 后改 design 与 tasks，属于未核实的疏漏。
2. **预算算错导致超限**：首版只扣了简报部分，实际输出 2063 字节 > 2048。两次修正：先扣 header（626 字节），再补受管标记余量（96 字节），最终 1850/2048。已加断言「任意预算下输出字节不得超限」锁死。

### 验证

- 全量测试 **660 项 / 659 通过 / 0 失败 / 1 显式 skip**（基线 649）。
- 真实库只读核对：投影含 20 条记忆摘要、1850 字节、无敏感泄露（DB 中 sensitive/blocked 为 0 条）。
- 归档：`agent-interfaces` +3、`agent-onboarding` 改 1；主规格 9 passed / 0 failed。

### 后续两个独立变更（未启动）

- `add-lesson-kind`：新增 `lesson` 记忆类型。`kind` 是硬编码 CHECK 约束，需 SQLite 表重建迁移。
- `add-dsh-memory-plugin`：DSH Cordis 插件，以 MCP 为内核做实时召回注入。插件放 monorepo `packages/dsh-plugin`，不独立建仓。

决策记录：投影 2KB / 交接块 4KB；Q1–Q8 均按推荐执行。

## 14. 2026-11-02 插件注入写坏会话日志（已修）

**现象**：DSH 历史加载失败，报 `stored session "session-1d2ddcb3-…" is corrupt: … session event at seq 7426 lacks an identified message`。

**根因**：`plugin/dsh/src/index.ts` 的 `makeInjectionMessage()` 只给了 `role/content/source`，**没有 `id`**。宿主把消息写进 session log 后，重放时 `assertMessageEventShape`（app.asar）要求 `user/message` 的 `data` 本身带非空字符串 `id`，缺失即抛上述错误，整段会话被判 corrupt。宿主自己的 `createUserMessage` 走 `createMessage()`，必带 `id: randomUUID()`——对照源码即可确认这是插件侧的形状缺陷，不是宿主问题。

**影响面**：`session-1d2ddcb3` 3 条（seq 7426/7526/7543），`session-0f6517a9` 累计 111 条注入中 14 条缺 id。其余 4 个会话无注入、无问题。

**修复**：
- 插件补 `id: randomUUID()`（+2 条回归测试，`npx tsx --test tests/injector.test.ts` 29/29 通过）。
- `scripts/repair-session-log.mjs`：逐帧解压，只给「`source.kind=cairn-memory-injection` 且缺 id」的事件补 UUID，只重压改动帧（其余帧保留原始字节，帧边界不变），先 `.bak` 再原子替换。`--scan` 扫全部会话，`--apply` 写盘。
- 两个会话已修复并复验：0 问题、0 重复 id，`.bak-repair-*` 留档。

**两条新纪律**（继「改 src 必须重建 dist」之后的下一层）：
1. **重建 `dist` 不等于生效**——ESM 模块在进程启动时已加载，必须让 HMR 重载插件或重启宿主。
2. **HMR 可重载已链接包**：`@deepseek-ai/dsh-hmr` 的 profile 监听会替换「已加载文件在磁盘上发生变化」的插件，包括 `node_modules` 下已安装包与已链接包的目标。touch `profiles/desktop/cordis.patch.yml`（纯注释变更即可）就触发一次重新组合，日志可见 `plugin.state` 迁移与 `cairn-memory-injection` 从改后首条起带 id。**不需要重启 DSH。**
   - 注意：重载日志里会出现 `webserver: duplicate exact route "/plugins/cairn-dsh-memory/usage"` 与 `cannot get property "webServer" without inject`，是旧实例路由未及时释放导致的噪声，新实例仍成功进入 state 3（active）。这条噪声值得单独查。
3. 任何往 session log 里写 `user/message` 的地方（不止插件），都必须提供非空 `id`。

### 附：重载时 `duplicate exact route` 的真正根因（同日续查）

`webServer.register(route)` **返回 disposer**（见 app.asar 实现：`return () => table.delete(route.path)`），宿主的用法一律是 `owner.effect(() => owner.webServer.register(route), label)`，靠 effect 在 fiber 销毁时回收路由。

插件原先裸调 `register()`、把 disposer 丢掉 → HMR 重载时**旧路由不被释放**，新实例注册同路径抛
`webserver: duplicate exact route "/plugins/cairn-dsh-memory/usage"`，整条 fiber 失败；`/usage` 从此由**旧闭包**响应，返回的是重载前的陈旧数据（实测停在 03:08:31 不动）。

已修：`registerUsageOn()` 改为可走 `owner.effect` 托管，拿不到 owner 时降级裸注册（面板不丢）。+2 条测试，插件测试 **31/31 通过**。

**但泄漏掉的那批旧路由补不回来**——`effect` 只对本次之后注册的路由生效。所以：

- 本次会话里 `/usage` 仍会响应陈旧数据，直到**重启 DSH**。
- 重启后 HMR 重载不再撞重复路由（新代码已带 disposer）。

结论：**改插件路由注册后必须重启一次宿主**，不能只靠 HMR 指望清掉历史泄漏。这条与 §14 的两条纪律合起来构成完整规则：
1. 改 `src/` → 必须 `npm run build`；
2. 改路由/effect 注册 → 必须重启宿主（HMR 只能回收它自己见过 disposer 的路由）；
3. 往 session log 写 `user/message` → 必须带非空 `id`。

另记：`patch: entry "dsh-zcode-plan-bridge" not found` 是既有噪声（该插件不在当前 profile 里），与本问题无关。

---

## 2026-11-03 追加：add-operation-audit 实现并归档（经插件开关决策后复活）

- **决策轨迹**：Round-9 用户要全操作留痕 → 提案 add-operation-audit（2b60bac）→ Round-10 用户改选「插件内开关（内存默认/落盘可选）」→ 提案撤回 → Round-13 用户明确「openspec 提案帮我实现」→ 恢复提案、TDD 实现、当日归档 `2026-11-03-add-operation-audit`。
- **实现要点**：读取操作（search/get）记 `operation` 类目；写入沿用既有 `memory` 类目**不重复记**（相对原提案的修正，归档前已改 delta）。保留期白名单只清 `operation`（治理/写入审计永不自动删）。`memory_audit` MCP 只读工具 + `cairn audit list` CLI。开关 `audit.operations`、保留期 `audit.retentionDays`（env > ~/.cairn/config.json > 默认 true/30）。FAIL-OPEN：审计坏不影响业务。
- **证据**：核心 678 pass / 0 fail / 1 gated skip（+10 新测试）；e2e verdict PASS applied=336 与基线一致；`validate --specs --strict` 通过；写放大基准 ~0.13ms/search（artifacts/audit-bench-2026-11-03.txt）。
- **DSH 面板接入审计史（原任务 5.x）延后**：面板已有独立「落盘」开关（JSONL）且经用户目视确认；审计史已可经 memory_audit/CLI 查询，面板要接审计数据源时再做。
- **同日插件侧**（此前轮次）：记忆 tab 化、活动环+筛选器、持久化开关、Rules-of-Hooks 崩溃修复、主题对比度自适应（文字：自动/白字/黑字）。dist 已含全部变更，用户重启即生效。
- ~~**遗留**：migrate-lesson.test.ts 两个 TS 严格索引报错~~ → 2026-11-03 已修（守卫处 `?? 0` 合并空值，断言语义不变），`npx tsc -p tsconfig.json` 全库干净。

---

## 2026-11-11 四提案批量推进：实现 → 验证 → 归档（主会话，无派发）

- **范围**：用户要求把 openspec 全部 4 个未归档提案推进到「完成 → 验证测试 → 归档 → 提交」。当日全部归档，主规格 10/10 严格通过，`openspec list` 无活动变更。
- **add-stable-project-identity**：已实现（26/26，随 `2bace73` 提交过），本次做独立验证复跑（759/758/0/1 基线吻合）+ 归档。变异抽查复做：去掉 `.git` 剥离 → git 等价用例独自红。
- **add-scope-migration**（777/776/0/1）：`cairn rescope` + `scope_exit` 迁出通知（schema v6，outbox CHECK 加值重建表）。三条关键设计：
  - 迁出通知走**独立 jobType `sync_scope_exit`**：sync_upstream 入队有物理排除（local_only 作用域直接拒绝），且 spec 要求「迁移到 local_only 未产生新的上行任务」——固定键会被已完成历史任务挡住，迁出/迁回的幂等键都必须带时间戳。
  - 对端「不再持有」= `archived` 状态 + meta 标记（`scope_exit:<id>`）：archived 让检索/投影免费排除、无墓碑；meta 标记区分用户主动归档并支持迁回解除。**迁回靠 `reentry` 标记的强制重发修订快照**（普通 upsert 在修订未变时被 push 幂等跳过，对端永远收不到重新持有信号）。
  - 未知事件类型 = 跳过 + 审计 + **游标照常推进**：旧语义 throw 会被 applyEvents 转成 waited，卡死该设备整条链。
- **add-agent-managed-revision**（792/791/0/1；e2e-console-ui 46→**66/66**）：方案卡 `console/revision-proposals.json`（照 annotations 模式）；MCP 只有 `revision_propose`/`revision_list`；采纳复用 `reviseMemory`，权威经新增 `ReviseOptions.authority` 记 `user_confirmed`（MCP 不暴露该参数）；版本一致性两层（提案层 revisionIdAtPropose + revise 的 expectedCurrentRevisionId）。拒绝允许从 stale 发起（否则陈旧卡清不掉）。控制台新增「修订提案」视图。
  - **静态页断言的坑**：静态导出内嵌完整 UI 源码，字符串级断言「页面无 data-rev-apply」必然假红/假绿——源码里必然有这个字符串。守卫是 `data-static="1"` 属性 + `!STATIC` 分支，行为级验证只能真开浏览器（e2e 已覆盖）。
- **add-cloud-backup**（797/796/0/1）：`deriveBackupKey`（独立 HKDF salt + deviceId）；`backups/<设备>/` 前缀与同步链双向隔离；对象名内嵌明文 sha256（`cairn-backup-<ms>.db-<sha256>.enc`），恢复链 = 解密 → sha 比对 → verifyBackup；`--force` 覆盖前自动 `pre-restore-*.db`。保留策略走 `RemoteStore.deleteObject?`（可选方法）：OBS 已有实现，**syncd 无 DELETE 路由 → 诚实降级只上传不删（pruneWarning 明示）**，不改 syncd 协议（真实 ECS 升级属运维）。含一条真实本地 syncd 的 CLI e2e。任务 6.6（真实环境上云）**未执行，需用户单独授权**。
- **流程教训（本次新增）**：
  - **变异还原绝不能用 `git checkout`**——本次用它还原 app-service.ts 的变异，把未提交的 rescopeMemory 实现整体冲掉，靠 Edit 重写恢复。变异/负对照一律 Edit 改、Edit 还原。
  - **CLI/子进程测试跑 dist 产物**：改 `src/` 后不 `npm run build`，测试打在旧代码上（本次踩两次：rescope 退出码合同、MCP proposedBy 的 channel 判定）。
- 基线：**797/796/0/1**；CHANGELOG Unreleased 已补三条；真实云端操作（真实库上云首次 push、真实 syncd 备份、macOS CI）仍未做，均需用户拍板。

> 本节的完整版（含验证证据表、API 地图、四个待办任务的逐步推进路线、接手纪律与事故记录）见 `docs/handoff-2026-11-12-session-summary-and-next.md`。

---

## 2026-11-12 追加：修复 syncd DELETE 对目录形 key 打死进程

- **漏洞**：`syncd/cairn-syncd.mjs` 的 DELETE 分支直接 `rmSync(full, { force: true })`。目录形 key（如 `chunks/vaults/<v>/backups/<dev>`）让 `rmSync` 抛 `ERR_FS_EISDIR`，异常逃出 handler → 进程退出。本地已复现：DELETE 得到 ECONNRESET、`/healthz` 变 ECONNREFUSED、子进程 `exit=1`。需有效 Bearer token 才能触发；systemd 会拉起、不丢数据，但仍是一次可达的服务中断。
- **修复**：删前 `lstatSync(full).isFile()`（用 lstat，stat 会跟随符号链接看不出链本身）；目录/符号链接等非普通文件 → 400 `delete target is not a regular file`，文件系统不动；目标不存在 → 200（幂等）；整段包 try/catch，EISDIR/EACCES/EBUSY 等 → 500 `{error:'fs_error',code}`。`/backups/` 红线与 403 未动。
- **为什么 400 而不是 403**：403 已被「不是备份对象」占据，客户端把它映射为 `syncd_delete_not_backup`；目录形 key 是 API 使用错误而非授权拒绝，400 不会把两类拒绝混成一条。
- **证据**：`tests/sync/syncd-purge.test.ts` 追加 2 条（目录形 key 被拒 + 目录内容不动 + `/healthz` 200；同进程随后仍能正常删备份文件），既有 9 条断言未动。`npm test` = **808 / 807 / 0 / 1**（基线 806/805/0/1）；`npm run typecheck` 0 错；`openspec validate add-syncd-purge --strict` 通过。符号链接另用临时探针验证：400，链接与目标均存活，healthz 200。
- **未做**：ECS 未重新部署（任务明令禁止）。生产仍是旧版，部署前该路径仍可被持有 token 者触发一次重启。

---

## 2026-11-12 追加：41.47 积分溯源 → 缓存失效机制 → 两条修复线

### 一笔账的精确复现（不再依赖云端明细）

41.47 积分不是估算，是逐 token 复算到小数点后两位：

| 项 | 值 | 出处 |
|---|---|---|
| 未缓存输入 | 690,601 | session-e74e3ab7 seq 7764 的 usage |
| 命中缓存 | 0（整个 surface 全冷） | 同上，无 cacheReadTokens 键 |
| 输出 | 146 | 同上 |
| 单价（工作日 09:00–12:00 高峰原价） | 0.06005 积分/K | 目录 creditMultiplier 0.11 + 夜间折扣规则 |
| 算式 | 690601 × 0.06005 ÷ 1000 = **41.471** | — |

同会话另两笔同样对得上：19.78（656,191 × 0.0000301，周三晚非高峰半价）、17.89（606,550 × 0.0000295）。明细导出 request-usage-2026-11-12 (1).xlsx 的六列里没有 token 字段，所以这条链只能从本机会话日志算——已算通。

### 根因：前置缓存按「前缀逐字节」匹配，system 段是第 0 号节点

DSH 的 request/header 只覆盖 call config + 工具 schema；系统提示词是 surface 节点 0，不进 header。服务端缓存命中要求前缀逐字节一致，因此「工具说明 / MCP 声明 / skills 一变 → 节点 0 重写 → 从第一个变化 token 起全部 miss」，整包按原价重算。

决定性对照（同一会话、同一材料包量级，只差 system 变没变）：

| 间隔 | surface | 缓存命中 |
|---|---|---|
| 6.55 h | 622,067 | **99.8%** |
| 4.40 h | 635,093 | **99.7%** |
| 2.74 h | 638,091 | **99.9%** |
| **12.02 h** | 690,747 | **0.0%**（system/message seq 7758 刚换过版本） |

全库 4,048 次大请求分组：提示词变过 13 次，中位命中 1.9%；没变 4,035 次，中位命中 99.8%。「隔夜必冷」被推翻——09:20 那次冷了，是因为 11-12 00:23:18 的 session/end-seed + 00:24 的 dsh-ops 升级把工具说明换掉了，不是时间。「缓存 TTL 过期」（上游文档：不再使用后数小时到数天清理）是另一条独立成因，本库只占 157.9 / 393 积分。

### 全量账（scripts/session_cache_audit.py，可复跑）

11 个会话 / 8,600+ 次请求，命中率 97–99%；28 条「整包 re-bill」合计约 529 积分，按 fork 去重后 **23 条 / 393.2 积分**：prompt-changed 235.4 + cache-expired 157.9。11-02 15:22 的 45.49 是全库最大一次，机制与 41.47 完全相同。

### 上游是否已知

- deepseek-ai/deepseek-harness：Issues 关闭（has_issues: false），只有 Discussions（68 条），搜 cache / 积分 / token / compaction 零命中——没有报障入口，不等于没问题。
- 行为在 DSH 自带文档里写死，且有官方开关：声明 systemPromptUpdate 为 in-history 时，agent loop 把变化后的提示词追加到已缓存历史之后，前缀仍可复用。官方 llm-deepseek 对 deepseek-flash 默认声明了该模式。
- dsh-llm-pi-ai 的判定链：conversationUpdates(model) → compat.supportsMidConvoSystemMessages → systemPromptUpdate: in-history。**WorkBuddy 适配器从未声明这个 compat 位**（全目录 0 命中），所以走的是「原地重写节点 0」。
- 社区同源证据：dingminhua/dsh-connect-workbuddy#231（缓存命中率极低）作者回复里给出同样的机制表，第 2 条正是「工具注册表中途增删改写 system 段，整段前缀失效」，实测「7 个 system 版本，相邻 turn 直接归零」；#184 的 14,543 次取证里也有同一条。姊妹适配器（jojoman / sixzjd / chengshenyangtai）同样都没声明。

### 方向 1（治本）：让 WorkBuddy 路由声明 in-history —— 已落地并在真实上游验证

1. **上游语义验证**（scripts/probe-workbuddy-inhistory.mjs，真实账号、约 3.4k token 前缀）：S1 说 ALPHA、S2 说 ZULU；请求 system(S1) + 对话 + system(S2) + 提问，模型答 **ZULU**（三次全中），而只用 S1 的对照组答 ALPHA ⇒ 上游确实把任意位置的最新 system 当生效提示词。
2. **缓存收益验证**：同一形状连发，prompt_cache_hit_tokens 从 49% → 93% → 93%（第一章必然冷，之后整段复用）；把 S2 换成真正重写头节点则退化。⇒ 声明 in-history 只赚不亏。
3. **补丁**：scripts/patch-workbuddy-inhistory.mjs（幂等，锚点唯一性校验，--enable / --revert / --status，先备份 .bak-inhistory）。改动只有一行：compat 增加 supportsMidConvoSystemMessages: true。node --check 通过；enable → status → revert → status → enable 往返验证通过，当前**已启用**。

**生效条件（重要）**：适配器是 ESM，进程启动时已加载；touch cordis.patch.yml 让 HMR 重组合，日志可见 pluginId: include:dsh-connect-workbuddy 的状态迁移。**下次新会话的第一个请求**才会在 request/context 里出现 systemPromptUpdate: in-history——那一条就是生效凭据（现有会话的 request/context 只有 provider / model / contextWindow）。适配器升级会覆盖 lib/index.js，需重跑补丁。

**回滚**：node scripts/patch-workbuddy-inhistory.mjs --revert。风险面只有一个——若上游某天改回「只读头节点」，模型会继续按旧提示词运行（比多花钱更糟），所以已把语义探针留成脚本，随时可复验。

### 方向 2（零成本，已执行）：把「改工具声明」挪到会话边界

不升级任何会改 system 段的东西（dsh-ops / cairn 插件 / MCP server）之后再接着旧长会话说话——升级完开新会话。41.47 的直接推手就是「夜里升级 + 第二天接着 690k 的旧会话」。这条不需要改任何代码，收益在 235.4 积分那一档。

配套三条使用纪律：

1. 长会话不要跨天摊着；要接续用交接文档开新会话（本项目 docs/handoff-*.md 就是对的用法）。
2. /compact 本身是一次几十万 token 的请求，不是免费午餐——别拿它当省钱的默认动作。
3. 无法避免的大请求放到非高峰（工作日 09:00–12:00 / 14:00–18:00 之外 5 折），41.47 同样体量在晚上约 20.7。


### 上游 PR（2026-11-12 提）

- **https://github.com/dingminhua/dsh-connect-workbuddy/pull/244** —— 在 `toPiModel` 的 `compat` 增加 `supportsMidConvoSystemMessages: true`，附回归测试（每个模型描述符必须带该标志，变异验证会红）、CHANGELOG 与两处随之更新的旧注释。5 文件 +61/−4，`mergeable: true`，仓库无 CI workflow 所以没有 check-run。
- 分支：`CarlosWonMore:work/prompt-cache-inhistory`；提交 `42f3b82`。本地验证：`typecheck` 0、`build` 通过（6 artifacts）、`check-pii` clean、`vitest run tests/adapter.spec.ts` 27/27。全量 suite 在**未改动主干上同样失败** 3 条（`pool-e2e` / `issue12-region-hiding` 等不稳定用例，单独跑都过），已在 PR 正文里如实说明。
- **本机仍用本地补丁而不是等上游**：`scripts/patch-workbuddy-inhistory.mjs` 已启用（`patched: true`）。上游合入并发布后，跑一次 `--revert` 去掉本地补丁即可，避免两处重复。

- **https://github.com/dingminhua/dsh-connect-workbuddy/pull/245** —— 第二版：把测量工具正式化。`scripts/audit-prompt-cache.mjs`（离线扫全会话日志，按 `prompt-changed` / `cache-expired` 归因，未给单价只报 token）、`scripts/probe-mid-convo-system.mjs`（实测网关是否读历史之后的 system，打印 ZULU/ALPHA 判据）、`tests/audit-prompt-cache.spec.ts`（10 例，含「首轮不算」与多帧 zstd 解码的静默错误）、`docs/PROMPT-CACHE.md`。分支 `work/prompt-cache-tooling`，提交 `5099896`。
- 本机实跑数据（13 个日志 / 5,619 次请求）：23 次重算、9,874,221 未缓存 token = `prompt-changed` 6,081,160 + `cache-expired` 3,793,061；按 0.06005/1k 与非高峰 ×0.5 折合 393.2 积分。
- 网关 in-history 实测（CN 区，deepseek-v4.1-flash）：`A head S1` 92% 答 ALPHA；`C mid system` 答 ZULU、warm 96% —— 语义与缓存两侧同时成立。
### 责任划分（对上一轮结论的修正）

| 组件 | 结论 |
|---|---|
| **工作区工具/插件声明变更** | **直接触发**——改时机即可，不用改代码 |
| **dsh-connect-workbuddy** | **主责（机会成本）**：缺一个 compat 声明，让本可避免的整包重算发生；一行可补 |
| DSH 本体 | 无责：行为在文档里写死，官方适配器已声明该能力 |
| cairn 记忆插件 | **间接**：注入本身是追加式（agent/inbox/spliced 往 next-step 尾部插，不动前缀，已核日志），不破坏缓存；11-11 两次插件改动各触发一次 17.89 / 19.78，那是「改工具声明」的代价，不是「读记忆」的代价 |
| cairn MCP | 无关：本地 stdio，不产生请求 |
| WorkBuddy 计费 | 不是 bug：按未缓存输入计费 |

---

## 2026-11-12 追加：三问调研——缓存×召回注入、作用域可见性、claude-mem 式两级检索

背景：用户三问（① 召回是否影响缓存命中 ② DSH 面板加作用域标签 ③ 参考 claude-mem 做两级检索）。全量代码逐行考古 + claude-mem 文档站/issues 调研 + 三家供应商缓存官方文档。**提案未启动，等用户确认 P1–P4。**

### 问题一结论：召回/注入不影响缓存命中，追加式双重坐实

- **代码级**（本次逐行核实，修正上节「agent/inbox/spliced」的机制描述）：DSH 插件注入走宿主 `agent.inject()` **追加一条 user 消息**（`plugin/dsh/src/index.ts:1113-1119`，形 `{role:'user', source:{kind:'cairn-memory-injection'}}`，带随机 id 满足宿主重放校验）。全插件仅两处 inject 调用点，均追加，无任何改写/删除历史路径；注入文本无时间戳（recall.ts:104-106「同输入同字节」）；会话去重保证同 id 只注一次、每轮只注新命中；唯一「重组」是压缩后重注入一次，仍是追加。
- **供应商机制**（官方文档）：DeepSeek 自动前缀缓存，命中价≈未命中 1/30–1/50，TTL 数小时到数天（api-docs.deepseek.com/guides/kv_cache）；GLM/ZAI 隐式缓存自动触发，官方明文「对话历史采用追加而非改写」（docs.z.ai/guides/capabilities/cache；GLM-5.3-Flash 无专门文档，按同页口径，命中价约 50% 标注不确定）；Anthropic 层级失效明文（tools→system→messages，某层变更该层及其后全失效）。判据：**每轮往对话末尾追加此后不变的块=中性偏正面；改写 system/历史中部=改写点之后全 miss**。
- 上节实测不变：4,048 次大请求，prompt 未变 4,035 次中位命中 99.8%。

### 本次代码考古的四个新发现（提案的事实基础，均已抽查核实）

1. **`memory_search` 名为预览实为全文直出**：工具描述写「不返回全文上下文注入」，实际 `summarize()` 返回 `content: m.content` 未截断（`src/interfaces/mcp/server.ts:714-744`）。ZCode/WorkBuddy 里模型显式检索一次拉回 N 条全文进对话。截断只在消费端（注入行 160 字 recall.ts:68、面板 60 字 usage-state.ts:35、brief 120 字）。
2. **插件 `filterInjectable` 是空转的最后一道闸**：它检查 `sensitivity !== 'normal'` 与 `syncPolicy === 'local_only'`（recall.ts:59-65），但 MCP 返回 item 根本不含这两个字段 → 恒通过。敏感/local_only 过滤完全依赖服务端 `scopeAllowsRead` 单层。
3. **注入行不带 id**：渲染只有 `[kind] + firstLine≤160字`（recall.ts:130），模型看到「有这条记忆」却无法按 id 调 `memory_get` 下钻——claude-mem 式 progressive disclosure 的关键缺口。
4. **项目作用域对检索不可见**：`memory_search` 不传 projectId（server.ts:403-404），`scopeAllowsRead` 对 `scope.projectId != null` 直接判 false（core/scope.ts:243）→ project-global/project-device 记忆永远不会出现在 memory_search 与 DSH 自动召回里（只有 memory_context 带 project_id 可查）。面板加徽章也救不了这条。

另有：**`onboardingActive()` 使 ListTools 工具集合随 import 条目数 0↔>0 翻转**（server.ts:237-307, 69-77）——不升级不重启的唯一 schema 变化向量；若宿主会话中途重拉 ListTools 且翻转发生，即 prompt-changed 整包重算。受管投影块（cairn:begin）改写只影响之后新开的会话，不跨轮。scopeId 是 uuidv7（scopes.ts:121），preset 人读名只能从 scope 表 JOIN 得来（memory_get 的完整 scope 行才带，app-service.ts:728）。

### 问题三对比 claude-mem（thedotmack/claude-mem，Apache-2.0，116k stars，极度活跃）

- 已达标不必抄：FTS5 trigram + BM25 + LIKE 回退（claude-mem 主通道同款；其 Chroma 向量实测 5–7 CPU 秒/条且违反本项目「不下载模型」边界）；DSH 自动注入已有 1536B 预算 + 会话去重 + 追加式。
- 值得抄：索引行带 id+类型+每条全文 token 估算（让模型自己权衡是否下钻）；「先索引后全文」纪律写进工具 description（其 `important_workflow` 常驻工具模式，零成本）；`get_observations(ids)` 批量取全文 → 对应 `memory_get` 支持批量。
- **教训**：其 README "~10x token savings" 被 issue #4138 打掉，改口为 "per-record size ratio, not a measured saving"——没测 recall 基线。本项目口径只能是「单次检索结果 token 下降 + 下钻能力补全」，端到端节省需实测（可复用 audit 思路测 before/after）。
- 不抄：云 LLM 压缩管线（cairn 语义判断已定给宿主 AI 层）、常驻 HTTP worker、file-read-gate 劫持宿主工具。

### 待决提案（用户确认后才 /opsx:propose）

- **P1 作用域可见性**（小）：`summarize()` 加 `scope_preset`（JOIN scope 表）+ `sensitivity` + `sync_policy` → usage 链路透传（index.ts `buildUsage` / usage-state.ts `InjectedMemory`）→ `client.js` 左右栏徽章。顺带修复发现 2（空转闸）。
- **P2 两级检索**（中）：`memory_search` 返回真预览（截断 ≈200–300 字符）+ 注入行带 id + description 内嵌「先 search 后 get」纪律 + `memory_get` 批量（可选）。与 P1 同改 `summarize()`，可合并一次验证。
- **P3 工具面冻结**（很小）：`onboardingActive()` 改为 server 进程启动时判定一次，消除运行中 schema 翻转向量。取舍：import 后需新会话才见到 onboarding 工具。
- **P4 项目作用域检索**（中-大）：`memory_search` 加 `project_id` 参数（易）+ DSH 插件自动召回的 project 解析配置链路（需插件配置机制，大）。建议独立提案。
- digest/summary 存储列：暂不做——无本地模型、存量 533 条多为残片、收益低；等下次 schema 重建再议。

---

## 2026-11-13 追加：四提案 TDD 实施（P3/P1/P2/P4，未归档等审阅）

用户确认四提案全做，按 `P3→P1→P2→P4` 顺序在 ZCode 内 TDD 实施（openspec + ponytail + superpowers 流程；每变更先写红测试再实现）。**四个变更全部实现完成、validate --strict 通过，未归档**（等用户审阅后 `openspec archive`）。

### 各变更落点

- **P3 fix-onboarding-tool-surface-flip**：`onboardingActive()` 移出 ListTools 实时路径 → `resolveOnboardingActive(service)`（导出可测）在 createServer 启动时执行一次冻结为常量；doctor 抛错 fail-closed 降级 + stderr 日志。测试：mcp.test.ts 启动冻结/运行中翻转不变/重启重估/有条目稳定（2 例 spawn）+ 判定单测 3 例。
- **P1 add-memory-scope-visibility**：`summarize()` 增加 `scope_preset`（JOIN scope）/`sensitivity`/`sync_policy`；检索装配（assembleResult）按命中带出；插件 `filterInjectable` 真实判定 + **fail-closed**（标签缺失→过滤，计入已过滤）；面板左右栏作用域徽章（device 类警示色调）。
- **P2 add-two-stage-memory-recall**：`src/retrieval/preview.ts` 单点预览（300 字符、frontmatter 感知、确定性单行）替代列表全文；`memory_get` 支持唯一前缀（≥8，歧义报候选）+ 批量 ids（≤10，逐条 scopeAllowsRead，不可读 `{id,readable:false,error}`）；注入行 `[id16|kind] 预览`；工具描述内嵌两段式纪律。
- **P4 add-project-scope-recall**：`findProjectByAlias`（只查不建）；`memory_search` 增 `project` 参数（UUID 直用/别名 find-only/未登记报错指引 project_resolve）；`memory_context.project_id` 统一同语义；插件 `projectPath` 配置懒解析（首次召回时 project_resolve 一次并缓存）+ 降级面板提示；面板状态卡项目行。

### 实施期发现（已修，值得记住）

1. **插件 recall 曾把 MCP 线协议条目直接当 RecallHit 用**：线协议 snake/camel 混合（`scopeId` camel、`scope_preset`/`sync_policy`/`usage_count` snake），旧代码恒读 undefined——P1 的闸即使有字段也读不到。修法：`toRecallHit()` 显式映射（recall.ts），这是「同一判断一处出处」的第三例。
2. **uuidv7 前缀长度**：前 12 hex 是毫秒时间戳，同毫秒写入共享前 ≥13 字符——注入行标识 8 字符在新建库上必然歧义，改 16 字符（时间戳+版本+rand_a 首位）；`memory_get` 前缀仍 ≥8 但歧义报候选。教训：**id 形状决定前缀长度，不能照抄自增 id 经验**（P2 design D3 已记）。
3. CairnError 经 MCP 走 `isError` 工具结果（不是 JSON-RPC error）——测试断言要解析 `result.content[0].text`。
4. P1 的 fail-closed 让旧形状夹具全被正确拦截（injector 测试 22 红）——这是新契约生效的证据，夹具升级为带标签形状。
5. 模块级 `projectInfo` 跨 apply 存活——apply 时无条件重置，防 HMR/多会话残留。

### 测试基线（本轮后）

- 主仓 `npm test`：**833 / 832 / 0 / 1**（上轮 818 → +15：P3 +5、P1 +2、P2 +13、P4 +8 含删改调整——以 833 为新基线）。
- 插件 `plugin/dsh` `npm test`：**125 / 125 / 0**（上轮 115 → +10）。
- `npm run test:e2e` PASS（人工队列两位数口径不变）；`npm run mcp:smoke` 7/7；`npm run test:ui` 66/66；`npm run typecheck` 0 错。
- **dist 已重建**（主仓 `npm run build` + 插件 `tsc`）——下次新会话生效；工具 schema 变了（memory_get.ids、memory_search.project、描述更新），按纪律在会话边界生效即可。

### 下一步

1. 用户审阅四变更 → `openspec archive <name> --yes` ×4（归档顺序任意，delta 无重叠）。
2. 归档后 `openspec validate --specs --strict` 应 10/10。
3. P2/P4 的注入预算内 id16 开销与预览收益实测：可复用 §41 audit 思路在新会话日志上做 before/after。

### 归档补记（2026-11-13）

四变更归档为 `2026-11-13-fix-onboarding-tool-surface-flip` / `-add-memory-scope-visibility` / `-add-two-stage-memory-recall` / `-add-project-scope-recall`。归档后 `openspec validate --specs --strict` 一度 9/10：P1 改写后的 `记忆调用对用户可见` 正文 549 字符超 strict 上限（500）——按校验器建议**拆分**为「记忆调用对用户可见」（显示内容/三态/点选/作用域标签）与新增「面板布局与两栏交互」（两栏滚动/自适应/拖拽/记住布局），场景随语义归位，语义零增减；复验 **10/10**。这是第一条因长度上限触发的规格拆分，后续往这条需求再加段落时会再次触发——届时优先拆不要压缩措辞。

## 2026-11-14 追加：refine-drawer-nav-reachability 实现完成（未归档）

抽屉打开时主导航点不动（遮罩 `inset:0; z-index:50` 压住无定位的 nav，实测 `elementFromPoint` 命中遮罩、Playwright 点导航 5s 超时）。实现：`nav { position: relative; z-index: 60 }`（CSS 注释写明层级约定：任何覆盖层必须 > 60）+ `openDrawer` 删 `aria-modal`（如实非模态）+ 文档同步。**未归档，等审阅。**

### 实施期发现（值得记住）

1. **提案只列了两处 aria-modal 断言，实际有三处**：`e2e-console-ui.mjs:450`（记忆详情面板）也断言 `aria-modal === 'true'`，不找到它 test:ui 必红。同一规格修正应全仓 grep 而不是只信提案清单。
2. **导航抬层后，遮罩点击坐标必须移进内容区**：`closeBy('mask')` 与遮罩关闭测试原来点 `{x:5,y:300}`——那落在导航列（0–190px）里，nav 抬到遮罩之上后 Playwright"可接收事件"检查会失败。改成 `{x:300,y:300}`（视口 1280、抽屉 720，内容区 190–560）。坐标变了但语义没变：规格本来就说"点内容区"。
3. **`focus()` 证明不了层级**：被遮罩盖住的元素照样能 programmatic focus，变异去掉 z-index 时"可被聚焦"仍绿——真正的层级断言是 `elementFromPoint` 命中导航中心。两条都写进了 C+ 段，注释说明为什么命中那条才是变异真断言。
4. **反向断言用裸词最稳**：`UI_JS.includes('aria-modal')` 一度被我自己在 ui-js.ts 里写的注释字面量踩红——改注释措辞（"不声明模态属性"）而不放宽断言；裸词形式以后以任何形式加回都会被抓到。

### 测试基线（本轮后）

- 主仓 `npm test`：**846 / 845 / 0 / 1**（上轮 845/844 → +1：CSS 层级单测）。
- `npm run test:ui`：**112/112**，exit 0（上轮 99 项基线 → +13：一次点击×2、命中、聚焦、aria-current、遮罩视图不变、移动端×4、非模态×2 等）。报告 `artifacts/console-ui-2026-11-13.json`。
- typecheck 0 错；`openspec validate refine-drawer-nav-reachability --strict` 通过。
- 变异对照：① aria-modal 加回 → 单测 + e2e 两处反向断言全红（110/112）；② nav 去掉 z-index → CSS 单测红 + elementFromPoint 红 + 一次点击超时中止（exit 1）。两轮变异后手工还原（无 MUTATION 残留），复跑全绿。
- 真库冒烟（任务 5.7）：`cairn ui` 起真库，抽屉打开点导航一次切视图 + 点内容区空白关闭 + 无脚本异常 9/9，主库文件 sha256 前后一致（零写入），报告 `artifacts/console-nav-smoke-2026-11-14.json`。探针本体在临时目录、已删。

### 归档与发版补记（2026-11-14）

用户确认后同日完成闭环：变更归档为 `2026-11-14-refine-drawer-nav-reachability`（local-console 更新 1 条需求），`openspec validate --specs --strict` **10/10**、活动变更清零。提交 `32f1527`（feat 实现+归档+AGENTS.md 基线更正为 846/112）+ `900debb`（chore release 0.6.1），`e38a9dc..900debb` 推送成功（远端=本地）。npm `@carloswon/cairn-memory@0.6.1` 已发布并**双重确认**：registry REST dist-tags.latest=0.6.1 + unpkg CDN 放出（第 8 次轮询）；再以 tarball URL 真装验证——dist 产物含 `z-index: 60`、`aria-modal` 0 处，版本号 0.6.1。插件本轮未动，保持 0.5.0。**再次踩中「管道吃掉 git/npm 失败信号」**：`if git push | tail` 判的是 tail 的退出码且 origin/main 没更新，第一次推送实际未落地——不带管道 `if git push` 重推才确认 `e38a9dc..900debb`。

## 2026-11-15 追加：add-cloud-preserve-mode 实现完成（未归档，8.5 待授权）

保管模式（方案 B：全量密文保管 + 拉取侧物化过滤）实现完成。**未归档**——任务 8.5（真实云端两设备验证）需用户单独授权，其余全部完成。

### 实现要点（按 tasks.md 分节）

- **schema v7**（`MIGRATION_007_PRESERVE_ORIGIN`）：`memory` 加 `origin_device_id`（NULL=未知）+ 重建 `outbox_job` 加 `sync_preserve` 任务类型。**与 design.md 的偏差**：design 说 v7「仅加列」，但设备限定内容过不了 `sync_upstream` 的触发器（006 同款安全边界），按 `sync_scope_exit` 的既定模式新增独立 jobType 才能入队——重建不可避免，无数据改写。
- **路由单点**：新增 `src/sync/route.ts`，app-service / governance.apply / backfill 全部经它入队（promotedPredicate/firstLine 教训：不在两处各写一份）。OFF 模式下 project-global **保留入队**（既有语义），由 push「完成 + 审计 `sync_job_unroutable`」收口——初版在 enqueue 前排除是错的（规格「MUST 完成并写审计」会落空），写测试时发现并纠正。
- **push 按链分组发布**（`chains[]` 按链分列 + `unroutable` 计数）：sync_upstream 按记忆当前作用域路由（personal→个人链；device-local/project→开启时保管链）；不可路由一律 done + 审计。事件 payload 增 `scope` 描述符（preset/projectId/spaceName/deviceId，项目名从 space 表取）。
- **apply 物化过滤**：个人链→personal-global（现状）；本设备保管链按描述符物化（项目行 find-or-create，projectId 跨设备稳定）；agent-private/session-ephemeral 描述符永不落地。三处语义修正：scope_exit 幂等改「标记存在即跳过」；归档只在记忆还在 personal 作用域时发生（保管链重放先行到达时不误归档）；保管链 upsert 落在带标记记忆上 = 自设备重放，解除归档按描述符落位、保留个人链标记。
- **pull 自链找回**：发现范围**不再排除自己**（原 `d !== myDevice`）——数据目录丢失后个人链与保管链都靠重放自己的 manifest 恢复；游标机制保证健康设备自拉取「全部跳过 + 游标推进」，此后增量。这是实现期发现的设计缺口：提案只说「pull 保管链即恢复」，个人链内容找回同样需要自拉取。
- **迁出完整性（D4）**：离开个人链必入队 scope_exit（入队固化 `fromSpace`），**无论去向**；个人链之外的内迁（project→device-local）不重复通知；迁回再迁出会重新武装（时间戳幂等键）。
- **backfill 多链**：个人链缺口口径不变（加 preset 过滤）；开启时保管链缺口另列（只看无 `sync_preserve` 任务——旧版给 project-global 排过的黑任务不算已处理）；报告按链分列。
- **控制台**：MemoryView/MemoryDetailView 增 `originDeviceId`；`/api/memories?device=`（`unknown`=NULL）服务端过滤；`deviceOptions`（含未知、带记忆数）；卡片徽章与作用域徽章同一 chip 路径；url-state 增 `device` 键；静态导出同构（内嵌模型过滤零请求）。
- **CLI/可观测**：`vault config --preserve-device-bound on|off`（新子命令）+ `init-remote --preserve-device-bound`；doctor/status 汇报模式与各链 localSeq/游标/待办/缺口；help 文案修正「仅 backfill 默认只读」。

### 实施期发现

1. **pull 自发现排除自己**是找回场景的隐形前提破坏者（见上）——spec 场景「个人全局内容与保管链内容均恢复」逼出这个修正。
2. **变异对照三连**（artifacts 无残留，手工还原）：A 静默完成回潮→关闭模式测试红；B D4 退回「仅迁往不可同步地才通知」→迁出完整性+双设备全场景红；C 物化过滤去掉→apply 三态测试红。变异用 python 补丁 + 备份还原，**没有 git checkout**（工作树有未提交实现）。
3. **e2e 两条新增检查踩的坑**：设备徽章「来源未知」无空格，`/^来源 /` 匹配不到；未知徽章原挂了说明性 title，违反 zh-labels「原文模式无 title」不变量——说明移到详情抽屉的「来源设备」行。规格（local-console 420 行）只约束「被翻译的标签」，e2e 的 `every(title==null)` 比规格严——按「title 是未截断设备 id 非翻译对」豁免 `/^dev_/`。
4. **跨设备断言一律按内容哈希血统查找**：applyEvent 落地生成新本地 id，`memories.get(对端id)` 恒 null——测试里 `byContent()` helper 统一处理。
5. **fixture 直写时 `ids[i]!.id` 陷阱**：数组元素已是 id 字符串，再 `.id` 得 undefined，UPDATE 落空且不报错。

### 测试基线（本轮后）

- 主仓 `npm test`：**861 / 860 / 0 / 1**（上轮 846/845 → +15：preserve-mode 8 + origin-device 2 + model 1 + server 1 + render 2 + url-state 1）。
- `npm run test:ui`：**115/115**（上轮 112 → +3：设备徽章、未知选项带记忆数、静态页选未知零请求过滤）。报告 `artifacts/console-ui-2026-11-15.json`。
- typecheck 0 错；`npm run test:e2e`（onboarding）verdict PASS；`openspec validate add-cloud-preserve-mode --strict` 通过。
- 真实云端两设备验证（8.5）未执行——需用户授权 OBS/syncd 环境变量与真实库操作。

### 升级/迁移路径（发版后）

存量库打开即自动 v6→v7（零行为变化，模式默认关）。想启用：`vault config --preserve-device-bound on` → `sync backfill --apply`（存量设备限定/项目内容入链）→ `push`；对端 pull 收迁出通知自动收敛 27 条残缺副本（本机这次事故的收尾即可走这条路径）。

### 真机验证补记（2026-11-15 下午，8.5 完成）

用户授权后真实云端双设备验证**通过**（完整记录：`docs/verify-preserve-mode-2026-11-15.md`）。要点：真实库 v7 迁移无损；backfill 48+27 与事故形状逐条吻合；云端 137/137 事件完整性校验、明文 0 命中；**对端 0.6.1 收 27 条迁出通知，active 33→6、archived 11→38、总数 46 不变**——事故残留收敛闭环。验证中修了三个问题（都已带回归测试）：① backfill 存量迁出补发（27 条事故残留的事件来源缺口）；② markDone 先于 publishChain 的重构回归（发布失败任务卡死 done）；③ 自链重放陈旧修订永远 waited（自游标卡死）。对端升级到 0.6.2 后的自有保管链找回留作发版后可选动作。**变更待归档 + npm 0.6.2 发版。**

### 追加（2026-11-15 深夜）：refine-memory-view-active-default 全闭环

webUI 记忆视图默认活动视图（用户在对端把 38 条已归档误读为同步失败后立的提案，用户预审直接推进）。实现要点：① **记忆视图原本没有状态下拉**（statusSelect: true 从未被传入 toolbar）——本次是接入而非改标签；② `/api/memories` status 语义三态：缺省/空值→活动集（candidate/active/conflicted）、`all`→全部、列表→精确，过滤始终服务端执行；③ 静态页 localFilter 同一映射零请求，`LIVE_VIEW_STATUSES` 单点常量；④ 对端 0.6.2 验证 AI 发现 `cairn export` 只出 active+tombstones——既有导出契约，提示词预期写错而非缺陷。归档后 strict 校验抓到合并需求正文超 500 字符 → 按 2026-11-13 先例拆出「记忆视图默认活动视图」独立需求（14 场景零增减）。门禁 **869/868/0/1 + test:ui 120/120（+5）+ specs 10/10**；npm 0.6.3 已发（E409 staged → npm view 落地确认 + tarball 核验）；git push 已同步（`6518ae8`）。对端升级 0.6.3 后 webUI 才有新默认视图。

### 追加（2026-11-16）：云端对账结论 + 跨设备项目作用域（立项前）

用户报"云端记忆被对端覆盖"，要求以本机记忆为主对账。**只读排查结论：没有覆盖、没有丢数据、没有积压**——详见 `docs/verify-cloud-reconcile-2026-11-16.md`。要点：

1. **链按设备分段、只追加**：本机段 `personal-global/devices/dev_01a18002` 仍是 87 事件 / headSeq 87，与 `status.sync.chains.localSeq = 87`、`gap = 0` 一致；对端段 `dev_01a1bdfb` 是独立的 43 事件段。两段并存，谁也没覆盖谁。
2. **本机是内容超集**：云端 59 个内容哈希 ⊆ 本机 65 个，`cloudOnly = 0`；本机独有 6 个全非生效内容。`outbox` 168 done / 0 pending / 0 failed，`upstreamGap = 0`，`sync backfill` 候选 0。
3. **对端 agent 的两处误判**：所谓"云端少一条"其实是**对端自己 outbox 的 pending 任务**（`01a1df7e-2276-…`，attempts 0，worker 未跑）；它引用的样本记忆 `01a1df7e-2273-…` **在我们的云端根本不存在**。
4. **同内容不同作用域 = 36 条**：26 条本机已迁 project-global（hdrs6 22 / cairn 3 / fsmp 1），10 条迁 device-local，全部被本机发出的 **38 条 `scope_exit`** 覆盖（`sync_pushed:personal-global:` 元数据也是 38 条：27 project + 11 device-local，无漏项）。对端 2026-11-15 已实测收敛 27 条。
5. **必须区分"数据正确"与"能力缺失"**：数据无需修改；但项目作用域内容在 `preserveDeviceBound` 下**任何配置都不会跨设备**——`syncableChains` 只含个人链 + 本机保管链，`pull` 对他人 `preserve/` 完全不列举（`tests/sync/preserve-mode.test.ts`「他人保管链不拉取」是固化断言）。

**用户决策（2026-11-16）**：personal-global 必须跨设备（拉取/作用/展示）；剩余 36 条要参照本机治理结果同步到云端，对端也要收到**作用域治理结果**而不是都归 personal-global。故需协议层扩展——计划与四个待确认项见 `docs/cloud-reconcile-plan-2026-11-16.md`，拟立项 `add-cross-device-project-sync`：新增 `project/<projectId>` 链；project-global 走项目链跨设备、project-device 仍走本机保管链、device-local 保持不跨设备。**最大陷阱**：apply 侧必须在 project 角色下复用 `preserve_reheld` 的「解除 `scope_exit` 标记」分支，否则那 26 条会被迟到修订判定挡住，表现为「推了但对端看不到」——该测试必须先红后绿。

下一入口（当时）：等用户确认计划 §6 四问 → `/opsx:propose add-cross-device-project-sync`。

## 2026-11-16 追加：`add-cross-device-project-sync` 第三批（终态作用域 / backfill 三链 / 可观测 / 控制台 / 文档）

前两批已完成链键/路由/push 与 pull 发现/apply 物化/标记解除。本批收口第 4–7 节：

1. **终态作用域（4.x）**：`scope_exit` 载荷的 `terminalScope` 写入 `meta` 键 `terminal_scope:<memoryId>`（`canonicalJson`，**不加 memory 列、不改 schema**）；旧事件缺省不写；`clearScopeExitMarker`（重新持有）与 `memories.forget`（转墓碑）都会删除该键，避免活动记忆挂着过期「终态」。
2. **backfill 三链（5.x）**：`findUpstreamGap` 增加 project 段——`project-global` + 有项目身份 + 无任何 `sync_upstream` 任务；保管链段缩回 `device-local` / `project-device`（另含缺项目身份的孤儿 project-global，route 会把它降级到保管链）。报告新增 `chains.project`。`doctor` / `status` 改为共用私有 `syncChainViews()`：个人链 + 每条项目链 + 保管链，各自 localSeq / 拉取游标 / pending / gap；pending 按「job_type + 任务作用域」归属，项目任务不再算进个人链。
3. **控制台（6.x）**：`MemoryView.terminalScope`（列表与详情同一字段，SQL 子查询读 meta；静态导出复用 `buildModel`，天然同构零请求）；卡片与详情复用既有 chip / label 路径，显示「终态 …」「本机不再持有」，可翻译文案不挂 title。
4. **第二批弱断言已恢复为强断言**：`tests/sync/preserve-mode.test.ts` 的「应用后缺口归零」现在断言 `remaining.candidates === 0`、`memoryIds` 为空、`findUpstreamGap` 为 0，并额外断言项目任务 `sync_upstream` 与保管任务 `sync_preserve` 在同一份报告里分列（`chains.project` / `chains.preserve`）。

**验证数字**：`npm run build` 零错；`tsc --noEmit` 零错；目标套件 `project-chain + backfill + preserve-mode + console/*` 共 **207/207**；新增 `tests/console/terminal-scope.test.ts` 2/2；`upstream-enqueue + push-gap-guard` 8/8。

**未做（不因本批消失）**：`test:ui` 未跑（Playwright 留用户）；`npm test` 全量未跑；`openspec validate --strict` 未跑；真机 8.6（backfill --apply → push → 云端对象/明文扫描）与对端 8.7（升级 → pull → 26 条 project-global / 10 条终态标签）仍需用户授权。

**下一入口（已被下面这次门禁取代）**：真机 8.6/8.7 → 归档。

## 2026-11-16 门禁收口：主会话独立验收（不采信 CLI 自述）

第三批之后又派了**第四批**（64 turns / 198s），只补一个测试覆盖缺口——起因是负对照零红：

- **8.3 变异对照（通过）**：把 `apply.ts` 的 `if (role === 'project' && marked)` 改恒假 → 2 条红（「项目链 upsert 解除不再持有」「终态作用域随遗忘与重新持有清理」），还原后 16/16 绿。
- **8.4 负对照（首轮零红，已用补测排除）**：把 `push.ts` 的 project 物理排除改恒假 → **16/16 仍然全绿**。根因不是靶集窄，而是**该守卫在正常路径不可达**：`routeJob` 与 `buildEventsForChain` 用同一个 `memScope`，必然一致。真正的触发窗口是 `pushClaimed` 里「先路由全部 job → 再逐链构建」之间的每条链发布 `await`（`push.ts:338-361`）。批 4 用 `HookedRemote`（在个人链首个 `getManifest` 处改记忆作用域）复现该窗口，两条新用例在变异态下变红（`only 1 unroutable` → actual 0）、还原后 16/16 绿。原两条用例同时充当正靶（同批合法项目记忆照常发布），排除「靠什么都不发通过」。
- **留待后续（第三次同型问题）**：该守卫与 `routeJob` 是同一判断的两份写法——继 `promotedPredicate`、`firstLine` 之后第三次。正解是让 `routeJob` 复用同一判定函数，否则它永远只能靠并发窗口测。

**最终门禁（主会话全部独立复跑）**：`npm test` **889 / 888 pass / 0 fail / 1 skip**（基线 869，+20）；`npm run test:ui` **120/120**（`artifacts/console-ui-2026-11-16.json`）；`tsc --noEmit` exit 0；`validate --specs --strict` **10/10** + change `--strict` 通过。tasks 完成 29/31，仅剩 8.6（真机）与 8.7（对端）。

### 真机执行（2026-11-16 用户授权后，8.6 完成）

**执行前发现并修复两个真 bug（第五批，145 turns）**——这是本次最有价值的产出，两个都只有真机才暴露：

1. **backfill 项目段判据失效**：原口径「不存在任何 `sync_upstream` 任务」把「当年在个人链时代产生、且因不可路由而 `done` 的历史任务」误判成「已上行」——27 条项目记忆全部被当成已覆盖，**候选 0**。改判据为「**无本链推送证据**（`meta` 无 `sync_pushed:project/<pid>:<id>`）+ 无在途任务（pending/running/retry）」，与 `findScopeExitGap` 同一套证据口径；个人链与保管链判据不动（实测本就正确）。
2. **幂等键冲突**：这 27 条的 `memory:<id>` 早已被个人链时代任务永久占用（唯一约束 done 后仍生效），项目链复用同键会被去重成 `existing`，任务根本入不了队。项目链改用本链独立键 `memory:<id>:project:<projectId>`。

变异对照：把项目段改回旧判据 → 3 条红（含「从个人链迁入项目的记忆仍算项目链缺口」正是真机症状）。规格（两条 Requirement 判据措辞 + 一条真实形状场景）与 design D7 已同步修正。

**真机数字（全部主会话独立复跑）**：
- `sync backfill` 预演：project 候选 **27**（personal 0 / preserve 0）
- `--apply`：新增 27 / 已存在 0 / 排除 0；再预演候选 **0**（幂等）
- `sync push`：三条项目链 hdrs6 **22** / cairn **4** / fsmp **1**，`unroutable 0`
- 云端对象 **16 → 22（+6）**，project 前缀下 3 条链
- 解密审计（`artifacts/audit-project-chains.cjs`）：**27 条 upsert / 内容哈希 27 全对 / 0 解密失败 / 明文命中 0 / 描述符 27 条全带 projectId**
- 本机自拉取：**totalApplied 0**（27 条全 `skipped`，无重复建行）
- `status`：四条链（个人 + 三条项目 + 保管）gap 全 0；`doctor`：integrity ok、`upstreamGap 0`
- 全量 `npm test` **892 / 891 pass / 0 fail / 1 skip**；`test:ui` **120/120**

**8.7 对端首轮验证（2026-11-16，对端 0.6.3）→ 命中版本闸门，非数据问题**

对端报告准确且给了代码级证据：其 `dist/src/sync/vault.js` 的 `syncableChains(vault, deviceId)` 是封闭集合（只有 personal-global + 本机 preserve），`pull.js` 直接消费它 ⇒ **`project/` 链从未进入 pull 范围**。云端三条项目链实测存在（manifest + chunk 各 1），本地 `totalApplied=0`、库逐表未变。⇒ 这是设计边界（旧版本看不到项目链，规格已明写），不是缺陷。

对端同时如实反馈**两个真缺口**（已核实并修复，第六批 89 turns）：
1. `cairn --version` / `-V` 未实现，打印的是用法帮助（`grep` 确认 CLI 无该分支）。
2. `terminalScope` 只在控制台模型里消费，`AppService.showMemory()` 返回值没有该字段 ⇒ `cairn show` / MCP `memory_get` 看不到终态。修法复用 `model.ts` 的 `parseTerminalScope`（改为 export），**没有第二份解析**——避免第四次「同一判断写两份」。`originDeviceId` 未动（对端那条样本为 null 是正确行为）。

**0.6.4 已发布**（`npm view` 实测落到 0.6.4）：`package.json` 0.6.3→0.6.4；发版门禁 `npm test` **894 / 893 pass / 0 fail / 1 skip**、`test:ui` **120/120**、typecheck 0 错、OpenSpec strict 10/10 + change 通过、`npm pack` 249 files / 495 kB。真机只读确认 `node dist/.../main.js --version` = 0.6.4、`cairn show` 输出含 `"terminalScope": null`（字段存在、值为空，符合未迁出副本的预期）。

> 一次门禁抖动记录：某轮 `npm test` 出现 2 红（`integration/concurrency` 与 `interfaces/push-gap-guard`）。两者**单独跑均绿**、重跑全量转绿（894/893/0/1），且与本批改动无交集（本批只动 CLI 参数解析与 `showMemory` 返回字段）⇒ 判为并发运行抖动，非回归。记录在此以免下次重跑时误判。

**8.7 对端二轮验证（0.6.4）→ 收敛成功，暴露两个计数口径 bug**

对端（`dev_01a1bdfb`）实测：`totalApplied=3`，但 **archived 38 → 14、project-global active 27（hdrs6 22 / cairn 4 / fsmp 1）、personal-global active 7（含它自己的验证样本）、新增 device-local 0、project 链 3 条且游标到 head**。核心目标全达成：**没有任何「不再持有」副本留在 archived，也没有任何项目内容落在 personal-global**——它用「pull 前后同一 id 对照」取证，方法是正确的。总数 47→50 的 +3 是三链条上本机从未有过的净新增，自洽。

它报的两个问题，**症状都对、根因一个对一个错**：

1. **`upstreamGap=27`（真 bug，已修）**。它归因为「headSeq − localSeq 未对 pull-only 链豁免」——**不成立**：`syncView.gap` 直接取 `findUpstreamGapChains()`，与 headSeq/localSeq 无关。真因是：`sync_pushed:<space>:<id>` **只在 push.ts 写**，pull 落地不写，而缺口判据要求「无本链推送证据」⇒ **每台接收方设备的项目记忆恒被判缺口、永不自消解**。发布方（本机）有该 meta 所以显示 0 ⇒ 这是只有多设备才暴露的盲区。修法：三段判据都加 `origin_device_id IS NULL OR = 本机 deviceId`（NULL 保留，不了一刀切排除）；`findScopeExitGap` 经核对**无此问题**（它要求 `sync_pushed:personal-global:` 作「曾推」证据，接收方本就没有该键）。
2. **`totalApplied` 把「解除不再持有+迁移」计为 skipped（口径误导，已修）**。它的判断完全正确：24 条最重要的写入效果在 `applied=3` 里几乎不可见。修法：`ApplyOutcome` 追加 `revived`（reheld 分支计数），**不改变既有 applied/skipped 语义**，纯追加维度。

**0.6.5 已发布**（`dist-tags.latest` 实测）。第七批 139 turns；变异对照两条（去掉 origin 条件 → 复现真机症状的用例红；去掉 `revived++` → 计数用例红），还原后 32/32 绿。门禁：`npm test` **898 / 897 pass / 0 fail / 1 skip**、`test:ui` **120/120**、typecheck 0 错、`validate --specs --strict` 10/10 + change valid。**本机自测未误伤**：修复后 `doctor.upstreamGap` 仍为 0、backfill 候选 0（本机 27 条项目记忆 `origin_device_id` 全为 NULL 但都有 `sync_pushed`，两条证据任一成立即不算缺口）。

**8.7 对端三轮（0.6.5）→ 上一轮修法被证伪一半，暴露第三个盲区**

对端实测：`upstreamGap` **27 → 24**（不是 0）。它把差异拆得很准：降的 3 条是净新增（origin=发布方，被 origin 条件正确排除），**剩 24 条全是 revive 原地恢复的副本，`origin_device_id` 是 NULL**。`revived` 字段代码级确认已实现（本轮 `outcome=null` 是游标到头早退，非缺失）；pull 零写入、状态逐项不变。

**它的归因这次完全正确**：三条 revive 路径（`scope_reheld`/`project_reheld`/`preserve_reheld`）只做「清标记 + archived→active + migrateScope」，**从不回填 origin**；而新落地走 `memories.add(..., ev.deviceId)` 是会回填的——两条路径不一致。加上接收端从不写 `sync_pushed`，revived 副本「两头证据都缺」，判据永远命中。这是 0.6.5 修法的盲区，不是判据本身错。

**0.6.6 修法（两部分，缺一不可）**：
1. **修将来**：三条 revive 路径共用私有 helper `adoptOriginIfUnknown()`，恢复活动时回填 `origin_device_id = ev.deviceId`，**仅当原值 NULL**（归属是溯源事实，已有值不覆盖）。三处共用一份，没有再复制。
2. **修存量**：**schema v8 迁移**——已存在的副本不会重放事件，故用库里已有证据回填：`audit_event` 中三类 reheld 动作的 `detail.$.from` 就是事件发布方。迁移只补 NULL、绝不覆盖；并加 `json_valid()` 兜底（坏 JSON 会整条迁移失败、库卡在 v7，这个条件把它降级成跳过该行）。

**实现偏离我初稿的两处，均已核实成立**：① 去掉 `EXISTS` 子句——`WHERE origin_device_id IS NULL` 已限定待改行，无匹配审计时子查询返回 NULL 写回 NULL 乃空操作；② 加 `json_valid()`（理由如上）。另外它指出仓库**不存在** `SCHEMA_VERSION` 常量（全 `src/` grep 确认），生效版本由 `MIGRATIONS` 末项 + `PRAGMA user_version` 决定——这条是我指令写错了，不是它漏做。

**0.6.6 已发布**。第八批：两条变异（迁移 `WHERE` 改 `1=1` → 不误伤用例红；helper 改空操作 → revive 回填用例红），还原后全绿。门禁 `npm test` **902 / 901 pass / 0 fail / 1 skip**、`test:ui` **120/120**、typecheck 0 错、specs 10/10。

**真机迁移已在本机执行并核实**（迁移前已备份 `cairn-backup-1794816358693.db`）：`schemaVersion` 7→**8**；`origin_device_id` 从「57 条全 NULL」变为「**38 条 = 本机 id，19 条仍 NULL**」；记忆总数与状态分布不变（54 active + 3 tombstoned）；`upstreamGap` 仍 0。那 19 条无 reheld 审计、本就不是从别处恢复来的副本，保持 NULL 是正确行为。

**8.7 对端四轮（0.6.6）→ 全部通过，项目链跨设备同步验证闭环**

对端实测：`cairn --version = 0.6.6`、`schemaVersion = 8`、迁移前后总数 50→50 不变；**`upstreamGap` 24 → 0（pull 之前即已归零）**、backfill 三段候选全 0、`sync pull` `totalApplied=0` 且状态逐项不变（50 / 27 / 7 / 14 / 3 链）。对端自证迁移机制：`project_reheld` 审计 24 条、27 条 project 记忆 origin 现全为发布方、全库 origin 分布自洽（NULL 22 / 本机 27 / 对端 1）。

三轮迭代的形状值得记下来：**0.6.4 完成收敛 → 0.6.5 定位「缺口为何不归零」→ 0.6.6 补齐第三盲区**。每一轮的缺陷都不是靠猜，而是由对端在真实库上用只读 SQL 取到（origin 分布、reheld 审计计数、pull 前后逐项对照），再回传主设备修。**这条路径比任何 fixture 都有效**——三个盲区（发布方有 meta / 外源有 origin / revive 副本两头都缺）没有一个是本地单机能暴露的。

**留下的一个开放项（未修，已确认低风险）**：对端 `sync backfill` 的 `scopeExits.candidates` 仍显示 **24**。`enqueued=0`，不是写动作，也不影响 `upstreamGap`。成因推测：那 24 条曾是个人链内容、对端自己也推过修订（因而写下了 `sync_pushed:personal-global`），迁入项目后无 `sync_scope_exit` 任务 ⇒ 命中 `findScopeExitGap` 的旧口径。语义上**重复通知**（迁出通知已由本机发出），故无害；但数字会长期误导运维。**风险提示：不要在对端跑 `backfill --apply` 去"清掉"它**——那会真的补发 24 条迁出通知。是否给该函数加一条"已由来源端通知过"的判据，留待后续变更决定（需先确认对端那 24 条是否真有 `sync_pushed:personal-global`，本机无法代查）。

**变更已归档**（`openspec archive add-cross-device-project-sync`：+6 需求 / ~4 修改；归档后 `validate --specs --strict` 首轮 9/10，因「冷启动对账」正文 770 字符超 500 上限——按 2026-11-13 先例拆出「上行缺口的判定口径」独立需求，语义零增减，复跑 10/10）。

### 追加（2026-11-16 收尾）：归档 + 提交 + 一个自家人踩出来的 bug

**提交** `c40b8f8`（38 文件 / +3020 −142），工作树干净。

**收尾时踩到并修掉的第九批 bug（`memory_add` 项目别名不解析）**：
归档后我写那条教训记忆时，用 `memory_add` 传了 `project_id: "D:/Project/AI MemoryGLM"`（路径别名）。它**原样透传**成了 `projectId`，于是创建了 `project_id` 为路径字符串的**孤儿 scope + space**——该记忆既不会被项目作用域检索命中，也**不会被项目链同步**（链键是 `project/<uuid>`）。同一工具面的 `memory_search` 却会经 `resolveProjectArg()` 正确解析 ⇒ **同一语义两个入口口径不同**。

处置：先 `cairn rescope <id> --scope-project <uuid> --force` 把那条记忆挪到正确作用域（已核实 `project_id` = `01a1daf8-a232…`、全库孤儿 scope 为 0），再派第九批修根因（123 turns）：写入与检索共用 `resolveProjectArg`（只查不建）；`resolveScope` 的 project 分支加 `isUuid` 结构防线（MCP 只是入口之一，CLI `--project` / `rescope` / `promoteCandidate` 全部经此收口）。变异两条（去掉写入解析、去掉 UUID 防线）均先红后绿。

**另一处值得记的工具陷阱**：`ops_edit_file` **保留文件 mtime**，当替换内容与原内容**等长**时（如 `0.6.3`→`0.6.6`，同为 5 字符），git 的 stat 缓存会因「大小相同 + mtime 相同」**判定文件未改**——`git status` 和 `git diff` 双双为空，提交就会静默漏掉该文件。本轮 `package.json` 的版本号正是这样被漏的，靠「HEAD blob 哈希 ≠ 工作区哈希 但 `git diff` 为空」的矛盾才查出来，`touch` 后立刻正常。**凡用该工具做等长替换后要提交，先 `touch` 该文件再 `git status` 核对。**

**门禁（全部主会话独立复跑）**：`npm test` **906 / 905 pass / 0 fail / 1 skip**；`test:ui` 120/120；typecheck 0 错；`validate --specs --strict` **10/10**；无活动变更。

**剩余开放项**：① 对端 `scopeExits.candidates=24`（无害但误导，切勿 `backfill --apply` 清它——会真补发 24 条迁出通知）；② `AddMemoryInput.scope.projectName` 经别名解析后仍回落为 UUID 作为空间显示名（仅显示层，第九批未修，已记录）。

### 追加（2026-11-16 傍晚）：对端增量验证通过 + 第十批（CLI --project 文档缺陷）

对端 0.6.7 增量验证 **通过**：`sync pull` `totalApplied=1`、cairn 项目链 headSeq 4→5 `applied=1`、**`revived` 字段首次在真实 outcome 中出现（值 0）**——补完了 0.6.5 轮遗留的验证点。落地核查：新记忆 `project-global·cairn` active、`origin_device_id` = 发布方；状态 50→51 且只有 project active 27→28，其余一项未变。

**它提的检索问题，结论要修正**：
- 「默认不召回 project-global」→ **规格要求**（`scoped-retrieval`「全通道作用域隔离」明写「未携带项目身份时，项目作用域记忆 MUST 保持不可见」；实现是 `scopeAllowsRead` 的 `projectId` 严格相等）。不是缺陷，未改。
- 「建议 CLI search 加 `--project`」→ **它一直存在**，`case 'search'` 就读 `str(flags,'project')`。真因是 `--help` 只写了 `[--status] [--scope-id] [--include-expired]`——**能力被文档隐藏**，对端据此误判为新需求。

**第十批（0.6.8）**修两处：① `--help` 给 `search` / `export` 补 `[--project <id|alias>]`；② CLI 的 `--project` 此前**不接受别名**（传路径静默 0 命中，MCP 却能解析）——抽成共用 `resolveProjectAlias()`（`store/projects.ts`），未登记别名明确 `E_NOT_FOUND` 并指引 `cairn project resolve`。变异两条（去掉别名解析、改静默空）均先红后绿。

> 实施者报告的一条操作陷阱值得记：**CLI 测试跑的是构建产物**（经 `tests/spawn-target.ts`）。改 `src/` 后不 `npm run build`，变异不会生效——它第一次变异全绿就是这个原因（stale dist），重建后才如实变红。**凡 CLI 层变异对照，改完源码必须先 build。**

**门禁**：`npm test` **908 / 907 pass / 0 fail / 1 skip**；`test:ui` 120/120；typecheck 0 错；specs 10/10。0.6.8 已发布。

## 2026-11-17 追加：sync pull 400 事故修复 + `fix-project-id-uuid-invariant` 实施

**事故（2026-11-16 晚）**：`sync pull` 返回 `E_IO syncd_remote_error(400)`，doctor 却 `ok:true / problems:[]`——诊断体系对根因失明。根因：`project` 表孤儿行**主键=原始路径** `D:/Project/AI MemoryGLM`（当天 16:29 由旧构建 MCP 会话写穿，正是 0.6.7 修掉的缺陷，但该会话 dist 未重建），连带 `space`/`scope` 各一行；`pull` 枚举链时拿含 `:`/空格的 spaceKey 请求 syncd 被整体拒绝，push 无感知（localSeq 0、无任务）。手修：`cairn backup`（`cairn-backup-1794843460191.db`）→ node:sqlite 事务内按 scope→space→project 删三行（删前证 0 记忆引用/0 outbox 任务）→ pull 恢复 `totalApplied 0`。同晚完成 git/npm/DSH 三链核查（git 曾领先 8 提交，直连 push 被 reset，走 127.0.0.1:7890 一次性代理推成）。

**变更 `fix-project-id-uuid-invariant`（提案 2026-11-16、实施 2026-11-17）**：闸 1 `validateScopeSpec`（`core/scope.ts`）project 分支加 `isUuid` 形态校验（走既有 `problems[]` 聚合与 `E_SCOPE_INVALID`）；闸 2 `ensureProject`（`store/scopes.ts`）同断言兜底，命中前先校验；doctor 新增畸形行只读检出（`findMalformedProjectRows`，`store/projects.ts`），进 **problems** 不进 notes——与外键违规同列（数据完整性问题，不可自愈），只报不修。**实施期发现两条真实绕过路径，比设计预期更承重**：`sync/apply.ts:120`（远端事件描述符的 projectId 直通 store 层）与 `onboarding/auto.ts:118`（治理计划选择直通）——store 层闸是这两条路径的唯一防线，不只是防旧构建进程。形态校验复用既有 `isUuid`（`core/ids.ts:37`），未新增 `isUuidShape`（避免同一判断两处实现）。

**变异三轮结论（诚实记录）**：单独去闸 1 **不回红**——`ensureProjectScope` 第一步就调 `ensureProject`（闸 2），拒绝行为与零新增完全不可区分，这是纵深防御的实证而非测试失效；去闸 2 → 闸 2 直调测试回红且**闸 1 测试保持绿**（证明两闸各自独立承重）；去 doctor 扫描 → doctor 测试回红。与 0.6.7/0.6.9 的本质差异：入口层闸挡的是「经入口的写入」，store 层闸挡的是**一切到达数据库的写入**。

**夹具契约收紧（风险 1 的预期落地）**：4 个测试文件用伪项目 id（`proj-a`/`proj-alpha`/`proj-empty`）直调 `resolvePreset`，被新闸如实拒绝——统一改 `uuidv7()`（`export.test.ts` / `search.test.ts` / `scope.test.ts` / `render.test.ts` / `scope-authz.test.ts`；`scope.test.ts:82/84` 为纯内存 `scopeAllowsRead` 对象不落库，保留）。

**门禁（全部主会话独立复跑）**：`npm test` **922 / 921 pass / 0 fail / 1 skip**（较 0.6.8 基线 +14：0.6.9 提交自带 8 + 本变更 6）；`test:e2e` PASS（items 533 / distinctContents 336 / maxPerContent 1）；typecheck 0 错；真实库 doctor `ok:true / problems:[] / 畸形项 0`（证据 `artifacts/project-uuid-doctor-2026-11-17.json`）。

---

## 2026-11-27 追加：fix-filtered-recall-visibility（召回全被过滤时误报未命中）

**现象**：DSH 面板长期显示「未命中」，而同一 payload 里 `candidates:5`、`render.safe:0`。用户据此判断「记忆都没注入」。

**根因**：`runOnce` 只在真正注入时写 `lastUsage`（`plugin/dsh/src/index.ts:133`），全被注入闸过滤时保持 `EMPTY_USAGE` → 端点回 `status:'miss'`；活动记录同理只可能落 `miss / all_seen / nothing_new`，永远拿不到 `filtered`。`buildUsage` 的三态判定本身是对的，但**真实链路走不到**那一支 —— 所以 `usage-state.test.ts` 全绿而线上误报。这是 2026-11-02 修「去重早退覆盖 lastUsage」时带出来的回归。

**数据面**（同日本机真实库）：active 61 条 = personal-global 7 + project-global 31 + device-local 23。device-local 全部 `local_only`，注入闸必拦（`local_only` 的语义是「不许离开本机语境」，注入会把正文写进会话日志与模型请求）；project-global 因未配 `projectPath` 检索看不见。于是「每步 5 候选 / 0 注入」稳定复现。

**改动**（`plugin/dsh/src/index.ts`，CodeBuddy CLI / deepseek-v4.1-flash / effort high 实现，主会话独立验收）：
1. `InjectionOutcome` 增 `filtered?: number`；
2. 状态写入条件 `includedIds.length > 0` → `includedIds.length > 0 || filteredCount > 0`（`lastInjectedItems` 仍只在真注入时更新，`dedupe.add` 不变）；
3. 早退 reason 顺序 `miss → filtered → all_seen → nothing_new`；
4. `recallSummary` 增 `自动召回 已过滤 N 条（候选 M）`。

**配置**（本机 profile 补丁，不入包）：`profiles/desktop/cordis.patch.yml` 末尾加 `- id: cairn-dsh-memory` + **完整** config（含 `projectPath`）。备份 `cordis.patch.yml.bak-pre-projectpath-20261127`。

**验收证据**：
- 插件测试 128/128 通过（原 125 + 新增 3 条链路级断言）。
- 变异对照：摘掉 `|| filteredCount > 0` → 新断言变红（`'miss' !== 'filtered'`）；还原后全绿。断言非空转。
- 根 `npm test`：922 tests / 921 pass / 0 fail / 1 skip。
- 真机端点（热重载后）：`status:'filtered'`、`label:'已过滤'`、`candidates:5`、`filteredCount:5`；活动记录 `自动召回 已过滤 5 条（候选 5）`、`reason:'filtered'`；`project:{status:'ok', id:'01a1daf8-…'}`。

**三条新陷阱**（都已实测踩过）：
1. **补丁的 `config` 是整对象替换，不是深合并**（asar `patch/apply.js` 的 `applyPatches`：`for (const [key,value] of Object.entries(overrides)) target[key]=value`）。给 `cairn-dsh-memory` 加 `projectPath` 必须**重复全部 config 键**，漏一个就丢一个，且没有任何警告。
2. **重建 dist 之后必须触发一次重新组合**：touch `profiles/desktop/cordis.patch.yml`（纯注释变更即可）会重载插件，日志出现 `plugin.state … previous:0 → state:1 → state:2`。只 touch `dist/index.js` 不够 —— 实测 touch dist 后端点仍是旧闭包数据。
3. **判据是端点 payload，不是源码**：`grep filtered dist/index.js` 有命中 ≠ 宿主已加载；必须看 `usage?debug=1` 的 `status` 与 `recent[].reason`。

**另一条自身事故（写文档时）**：用 `read(limit:15)` 取全文再 `write` 回去，把本文档 712 行历史章节截掉了（1263 → 571 行）。已 `git checkout HEAD -- docs/M0-session-handoff.md` 恢复，再改用「锚定末行 + 追加」的方式重写本节。**教训：读文件拿全文时不要给 limit；要追加就用锚定替换，别读-改-写整篇。**

**未做（需另行提案）**：让 `topK` 作用于「过滤后可注入的命中」，避免 device-local 挤占配额。这改变检索语义，需先与用户裁定。

