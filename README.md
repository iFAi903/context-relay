<sub>🌐 <b>中文</b> · <a href="README.en.md">English</a></sub>

<!-- sync: v0.4.0 -->

# context-relay · 上下文接力

> **交接不是发一段摘要，而是对方独立回执：我接住了、我复述对了、产物没漂移。** 把上下文从某个 Agent 的脑子里搬出来，变成带日期、可核查、跨运行时的活资产——换模型、换工具、会话崩了，都接得上。

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-green) ![version](https://img.shields.io/badge/v0.4.0-已实测闭环-brightgreen)

## 它解决什么

多 Agent 协同时，最容易丢的不是聊天原文，而是**目标、约束、验收状态、已否决方案**。三个真会发生的坑：

1. 换工具要从头解释自己——身份和标准只活在某次对话里。
2. 会话越长设定越易被挤掉（上下文腐烂）——长任务后半段偏离初衷。
3. 事实被悄悄改掉、写成"最近"——半年后无法判断还成不成立。

context-relay 的答案不是"更大的上下文窗口"，而是**把记忆移出会话、变成可版本化的交接物**。

## 招牌：闭环能被验证，不是"我觉得接住了"

发送方发 HANDOFF，接收方**独立返回 RECEIPT**——重述目标/约束/验收、报告产物代际对账、能力缺口。发送方逐条核对才认收：

- `ACCEPTED` / `ACCEPTED_WITH_DRIFT` / `BLOCKED` / `REJECTED`
- 没回执 = `PENDING_RECEIPT`，不得写成"已理解"
- 产物带 `artifact_revision` + SHA-256，崩溃后 `MATCH/DRIFT/MISSING` 现场判定，旧验证结果不套新产物

这套流程本身跑通过一次真实跨运行时闭环：一个 Agent 把"如何被创造"的全过程交接给另一个 Agent 续作，接收方逐条复述、发送方独立重算 SHA-256 确认一致——**回执是可验证的，不是自我感觉**。

## 一行安装

```bash
npx skills add iFAi903/context-relay
```

*（发布后生效。技能本体为 `SKILL.md` + `references/`。）*

## 核心机制

| 机制 | 作用 |
|---|---|
| 任务契约前置 | Goal / Context / Constraints / Acceptance / Artifact Refs，禁止只发"照上面的做" |
| 一项任务一个写主 | 协调者维护共享状态，执行者只写独占产物 |
| 崩溃代际对账 | artifact_revision + SHA-256，恢复时 MATCH/DRIFT/MISSING |
| 接收方独立回执 | 逐条复述才算接住，防"落盘≠生效" |
| 边界元数据不可压缩 | 权限/保密/有效期/续作 owner 独立成块，永不进摘要 |
| 满意即锚定 | 用户认可或可复用资产 → 当轮落盘"产物+配方" |

**立场**：携带"活的工作状态与决策链"，而不是又一份静态说明文。

## 何时用 / 何时不用

- **用**：多 Agent 并行、接力开发、跨会话/模型恢复任务、交接回执、找回丢失的对话或成果。
- **不用**：单 Agent 一步小任务（徒增手续）；它不重建你的知识库，只搬"接得上"所需的最小上下文。

## 文件结构

```
context-relay/
├── SKILL.md            # 12 条硬规则 + 6 步工作流 + 最小 Checkpoint
├── README.md / README.en.md   # 本文（双语，同步检查锁死）
├── LICENSE             # MIT
├── CHANGELOG.md        # 版本演进与依据
└── references/
    ├── handoff-template.md    # 派工单 / 返回包 / 代际对账 / 回执模板
    ├── recovery-playbook.md   # 跨运行时找回丢失上下文的取证手册
    ├── research-basis.md      # 各项机制的论文/标准出处
    └── evals.md               # 11 个最小回归案例
```

## 验证

`references/evals.md` 含 11 类情境（并行研究、接力编码、中断恢复、崩溃对账、来源冲突、只读边界、接收回执、满意锚定、丢失取证、交接税量化、边界元数据存活）。每次实质改动后重跑至少一例；任何声称的收益**必须在未见过的任务集上复验**。

## 安全边界

- 只传任务所需的 2–3 份资料，不倾倒整段聊天或记忆库。
- 只读任务不生成报告/临时文件；发消息、付款、删除等高敏动作必须先问人。
- 回执中的 Agent 名称只是声明，不构成真实身份签名。

## 许可

MIT — 见 [LICENSE](LICENSE)。
