# 取证手册：跨运行时找回丢失上下文

用户报「找不到了 / 之前的对话 / 那个成果没了」时使用。目标：穷举式定位，把"找得到"和"确实没了"分清楚，且给得出证据。

## 铁律

- **先搜本机，零命中再谈云端**——不要把"我没搜到"说成"不存在"，也不要把"本机没有"说成"彻底没了"（可能是账号侧/容器销毁）。
- **不只看标题、不只信当前库**。命名漂移（"交互介绍"≠"生态"、"纵剖"≠"讲解"）是漏找的头号原因。
- **真实会话库常不在可见目录**；失败请求的快照反而最完整。
- 全程只读。任何清理/修复需用户另行授权。

## 各运行时数据地图（实测位置，2026-12）

| 运行时 | 真实会话库 | 易踩的坑 |
|---|---|---|
| Hermes | `~/.hermes/state.db`（`sessions`/`messages` 表） | UI 空壳会话 `end_reason=compression` 时 messages 表可能 0 行；**`sessions/request_dump_*.json` 是失败请求快照，反而含完整历史** |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` + `~/.codex/archived_sessions/*.jsonl.zst` | **多数老会话是 .zst 压缩，明文 grep 漏掉**；必须解压扫 |
| DSH 桌面 | `~/Library/Application Support/dsh-desktop/harness/storages/session_projcache/`（投影）、`harness/sessions/`（正文 `.jsonl.zstd`）、`IndexedDB/*.leveldb`、`memory-vault/memory-eternal.db` | projcache 只是投影缓存；真实正文在 zstd；升级会清旧正文，**备份 `DSH Backups/` 与 `backups/pre-dsh-*` 才有更早** |
| DSH 旧版 | `~/.dsh/`（同结构 + memory-vault） | 与桌面版双份，都要扫 |
| Claude Code | `~/.claude/projects/<转写路径>/*.jsonl` | 路径里中文/空格被转写成 `-`/`~XXXX`；JSONL 内中文可能存成 `\uXXXX`，明文搜不到 |
| Alma（本机） | `alma thread search` / `alma memory grep` + `~/.config/alma/` | 跨线程，注意 project 边界 |
| WorkBuddy/其他 | `~/.workbuddy/`、各 app 的 `Library/Application Support/` | sidebar 快照里可能有残留标题 |

## 标准取证顺序

1. **锚定时间窗**：先问"大概几月、哪个工具、标题里有几个字"，或从已知关联事件反推（如某次"帮我找"的会话本身给出上界）。
2. **磁盘产物优先**：`mdfind "<内容词>"`（Spotlight，含隐藏卷）+ 按 mtime 窗口 `find … -newermt A ! -newermt B` 找 HTML/图片/文档，内容级 `grep`。产物常在，只是没人记得路径。
3. **会话库逐个扫**：上表每个运行时——明文目录直接 `grep -rla`；`.zst/.zstd` 用 `unzstd -qc <f> | grep -c`；SQLite 用只读连接逐表 `LIKE`。
4. **备份与回收站兜底**：`*Backups/`、`*recovered/`、`pre-*-recovery-*`、`~/.Trash`、`~/Downloads`。升级前快照是最后的时光机。
5. **复现"历史查找"**：若用户早先让某 agent 找过，把那次会话读出来——它的搜索清单和结论，既印证你的判断，也常常就是"确实没了"的铁证。

## 中文/转义搜索技巧

```bash
# 明文 + 二进制（含 leveldb）
grep -rla "<关键词>" <dir>
# 压缩会话：解压再数命中（把 <关键词> 换成目标主题词）
for f in <dir>/**/*.zst; do n=$(unzstd -qc "$f" 2>/dev/null | grep -c "<关键词>"); [ "${n:-0}" -gt 0 ] && echo "$n $f"; done
# 同义词矩阵，防命名漂移：如目标叫「报表」，也试 report / budget / 财务 / 看板 / dashboard …
# 转义形式（部分 JSONL 用 \uXXXX 存中文）
python3 -c 'print("".join(f"\\u{ord(c):04x}" for c in "目标关键词"))'
```

## 覆盖边界判定（必须如实写进结论）

报告时明确三态之一，并给证据：

- **FOUND**：路径 + sha256/大小 + 时间；当轮即补锚定（见 SKILL.md §6）。
- **NOT_ON_THIS_MACHINE**：本机穷举零命中（列出搜过的运行时/备份/时间窗），提示云端/账号侧或容器销毁，给重建蓝本。
- **NEVER_EXISTED**：连产物都没生成过（如画布轮只出提示词）——引用原始会话证明，避免用户空找。

## 恢复后必做

找回的东西**当轮就锚定到持久路径 + 配方**，否则会有第二次"找不到了"——把恢复出的会话/产物连同来源指针、验证证据，一起落进一个跨运行时可读的 handoff 目录。
