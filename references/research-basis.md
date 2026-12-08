# 研究依据：v0.4.0 五项机制的来源

本文件是 context-relay 的"配方"——记录每条机制**为什么长这样、出处是什么**，供未来维护者（含未来的我）判断哪些能改、哪些有实证撑着，不轻易回退。

来源：2026-12-08 调查 Interoperable Context 工作组（微信 winkrun《AI工程化》→ 一手核实）+ 论文精读。**URL 标注 ✅ = 我本机复核 HTTP 200 存在；⚠️ = 仅研究员检索、未逐一本机复核，采用前再验。**

## 战略背景

- 工作组公告（纯倡导信，无 spec/repo）：✅ https://interoperable-context.org/letter
- 背后实体 OpenAI→AAIF(Linux Foundation, 含 Anthropic)：https://aaif.io/projects
- 关键定位：工作组引用的 AGENTS.md 被实证证明对成功率无提升、反多耗 20%+ 推理（⚠️ 2607.27250 / 2602.11988）；而它划为"可私有不必互操作"的会话/记忆，才是实测 42–63% 收益处。**context-relay 站在缝隙上：携带活的工作状态，不写静态说明文。**

## 机制 ↔ 论文映射

### 硬规则 10「落盘≠生效」
- ✅ I Told You Not To（2612.09551）：AGENTS.md 里明写、每次进 system prompt 的规则，仍 38% 被违反；同规则紧邻任务重申 <2%。1,138 配对运行/5 比较。
- → 推论：契约写进文件不等于接收方照做。约束须在接收方**紧邻任务位置重放**，回执须**逐条复述**才算接收。

### 硬规则 11「边界元数据不可压缩」
- ✅ Facts Without Rules（2608.29028）：摘要优先保操作性事实，**削弱管辖其用法的边界元数据**（权限/保密/有效期）；边界标记存活率与事实存活率 Pearson r≈0；自由文本 σ_b≈0.80 压到 25 词即崩；双模型复现，人工 κ=0.74。
- → 推论：约束/授权/有效期独立成"永不摘要保留区"，单独测存活率，不能靠"事实保住了"推断。

### 硬规则 12「交接前先静默 + 校验 + 声明副作用/续作授权」
- ✅ Runtime-Independent Persistent Agents（2609.00546）：quiesce→checkpoint→validate→bind→rehydrate→resume 六阶段 + continuation authority + fenced migration。我原只有 checkpoint/rehydrate 两段。
- ✅ Resume Means Resume（2608.03836）：5 个主流框架对"resume 时已发生副作用算完成还是重做"给 5 种答案，无一有机器可校验契约。
- → 推论：交接前加 quiesce（停止写入的一致性时刻）与 validate（完整性校验）；契约声明副作用语义（at-most-once/exactly-once/幂等键）与唯一 continuation owner。

### Checkpoint 字段「状态-证据分离 / 可寻址 / Merkle」
- ✅ Semantic Context Handoff（2611.24357）：state–evidence separation——紧凑语义状态常驻，底层证据独立可寻址、按需回灌，不需二次摘要/检索。
- ✅ Portable Agent Memory（2605.11032）：内容寻址 + Merkle-DAG provenance + capability-based access + **抗注入 rehydration**（接收方把交接内容当数据非指令）+ 五组件记忆 schema。
- → 推论：证据带 address；回执带 merkle_root，使"已接收"可验证而非靠信任；rehydrate 时交接内容按数据处理，防提示注入。

### Checkpoint 字段「置信载体 / 压缩档位 / 执行契约版本」
- Confidence Laundering（2606.20662 ⚠️）：脆弱上游决策被打包成干净中间产物，不确定性在接口丢失 → 局部歧义放大成系统级错误。
- Experience Compression Spectrum（2604.15877 ⚠️）：memory/skills/rules 是同一压缩轴三点（记忆5-20×/技能50-500×/规则1000×+）；20+ 系统全固定单档，无自适应。
- ✅ ClawShiftBench（2611.35510）：技能有效（无 0.413 / 错 0.418 / 对 0.988），但任务语义/技能/种子/checker 全对齐后，**仅换执行契约结论就变**。
- → 推论：关键结论带 confidence/evidence_strength/unverified_assumptions；交接物标 compression_tier 供升档；契约钉 execution_contract_version。

### evals 案例 10/11「交接税量化 + 未见任务集复验」
- ✅ Handoff Debt（2606.02875）：结构化交接使中位事件数 -20~59%、累计 prompt token -42~63%（724 次接手/3 接收模型）。四视图：仅仓库状态 / 原始 trace / 摘要 / 结构化。
- ✅ HSC-Bench（2610.36523）：交接质量两正交轴——①恢复仓库证据 ②从既有会话/工具/文件状态继续；6 接收模型，结构化交接对每模型证据恢复均提升。
- ✅ What Survives Preregistered（2612.04274）：**对抗性警告**——交接形式主效应 I²=86~87%，几乎不跨任务集复现；早期效应来自测量仪器。
- → 推论：验收用"仅产物 vs +配方 vs +trace"测事件数/token；**必须留未见任务集复验**，否则测的是任务集偶然性。

## 正面对标物
- ✅ Agent Capsule https://github.com/agentcapsule/agent-capsule（40⭐，pushed 2026-12-08；把 历史+trace+技能+工作区 打成单个 .capsule，`cap eject --to codex` 跨 Claude/Codex/DSH/Pi 接管；有 docs/MIGRATION-MATRIX.md）。它做**保真搬运**，context-relay 做**契约化交接**——差异点即上面的落盘≠生效 / 边界元数据 / 副作用语义 / 量化复验。
