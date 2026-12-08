# Context Relay 模板

## 派工单

```yaml
task_id: "<实际任务 ID；没有则省略>"
goal: "<结果与目的>"
context:
  required_reads:
    - "<路径/URI/消息 ID + 读它的原因>"
  source_status: "原文 | 转述 | 推断"
constraints:
  - "<范围、权限、禁止动作>"
acceptance_criteria:
  - "<可观察、可测量的通过条件>"
artifact_refs:
  - "<实际存在的输入或输出路径>"
avoid:
  - "<已否决方案与历史失败>"
ownership:
  may_write:
    - "<独占产物>"
  must_not_write:
    - "<共享状态或他人产物>"
dependencies: []
stop_conditions:
  - "<何时停止并交回>"
```

## 返回包

```yaml
status: DONE # DONE | PARTIAL | BLOCKED
delivered:
  - "<实际交付及位置>"
evidence:
  - check: "<对应哪条验收标准>"
    result: PASS # PASS | FAIL | NOT_RUN
    observed: "<实际输出/测量，不写预期>"
decisions:
  - date: YYYY-MM-DD
    decision: "<结论>"
    reason: "<原因>"
    source: "<来源>"
open:
  - "<未完成、未知或冲突>"
handoff:
  read_first:
    - "<下一位最少要读的内容>"
  next_action: "<唯一下一步>"
```

## Checkpoint 代际对账

```yaml
checkpoint_revision: 3
status: PARTIAL
artifacts:
  - path: "<产物路径>"
    artifact_revision: 4
    sha256: "<实际 SHA-256；无法计算则 UNAVAILABLE>"
evidence:
  - artifact_revision: 3
    result: PASS
recovery:
  observed_artifact_revision: 4
  observed_sha256: "<恢复时重新计算>"
  status: DRIFT # MATCH | DRIFT | MISSING | UNREADABLE | NOT_RUN
  action: "保留新产物；新变更相关验收标 NOT_RUN；不得沿用 revision 3 的 PASS"
```

## 接收回执（由接收方独立返回）

```yaml
relay_id: "<原交接 ID>"
handoff_revision: <接收的交接版本>
receipt_status: ACCEPTED # ACCEPTED | ACCEPTED_WITH_DRIFT | BLOCKED | REJECTED
restated:
  goal: "<接收方自己的重述>"
  constraints:
    - "<不可违反约束>"
  acceptance:
    - "<理解的验收标准>"
  next_action: "<唯一下一步>"
artifact_checks:
  - path: "<实际检查的产物>"
    status: MATCH # MATCH | DRIFT | MISSING | UNREADABLE | NOT_RUN
    observed_revision: <整数或 UNKNOWN>
    digest_check: PASS # PASS | FAIL | NOT_RUN | N/A
capabilities:
  required:
    - "<完成任务所需能力>"
  missing_capabilities: []
checks_not_run:
  - "<无权限、无工具或未授权执行的检查>"
semantic_check: PASS # PASS | FAIL；与原契约逐字段比较
open_questions: []
```

发送方验收：`ACCEPTED` 且 `semantic_check=PASS` 才完成接收；其余状态保留漂移或阻塞，禁止改写为已接住。只有粘贴通道时原样内联此回执，不额外创建文件。

## 冲突与失效

```markdown
- 原结论：<旧句>（来源：<...>，确认于：YYYY-MM-DD）
- 状态：自 YYYY-MM-DD 起失效 / 与新证据冲突
- 新结论：<新句>（来源：<...>，确认于：YYYY-MM-DD）
- 待确认：<若无法裁决，明确需要谁回答什么>
```

## 五分钟续接检查

1. 原 Goal 是否改变；改变是否得到用户确认。
2. `Verified` 中每项是否能由证据复现。
3. `Open` 是否包含所有阻塞和未知。
4. 当前最佳产物是否已落盘且路径有效。
5. 下一步是否只有一个明确负责者。
