---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-local_transcripts-v1
harness_id: mimo-code
topic: local_transcripts
title: "MiMo Code CLI 的本地 Transcript：范围、位置、格式、生命周期与清理"
sections:
  - section_id: transcript-scope
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-message-schema, ref-mimo-code-transcript-part-schema, ref-mimo-code-transcript-blob, ref-mimo-code-transcript-memory]
  - section_id: transcript-location-naming
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-db-path, ref-mimo-code-transcript-ids, ref-mimo-code-transcript-session-table, ref-mimo-code-transcript-blob]
  - section_id: transcript-format-schema
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-message-schema, ref-mimo-code-transcript-part-schema, ref-mimo-code-transcript-message-part, ref-mimo-code-transcript-projector]
  - section_id: transcript-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-projector, ref-mimo-code-transcript-fork, ref-mimo-code-transcript-remove]
  - section_id: transcript-database
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-db-open, ref-mimo-code-transcript-fts, ref-mimo-code-transcript-db-cli]
  - section_id: transcript-archive
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-export, ref-mimo-code-transcript-fork, ref-mimo-code-transcript-archive, ref-mimo-code-transcript-blob]
  - section_id: transcript-cleanup
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-remove, ref-mimo-code-transcript-delete, ref-mimo-code-transcript-session-table, ref-mimo-code-transcript-db-path]
  - section_id: transcript-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-transcript-db-cli, ref-mimo-code-transcript-db-path, ref-mimo-code-transcript-export, ref-mimo-code-transcript-remove]
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids: [cli]
        section_id: transcript-scope
        status: answered
        source_refs: [ref-mimo-code-transcript-message-schema, ref-mimo-code-transcript-part-schema, ref-mimo-code-transcript-blob]
  - question_id: transcripts.location
    answers:
      - surface_ids: [cli]
        section_id: transcript-location-naming
        status: answered
        source_refs: [ref-mimo-code-transcript-db-path, ref-mimo-code-transcript-blob]
  - question_id: transcripts.naming
    answers:
      - surface_ids: [cli]
        section_id: transcript-location-naming
        status: answered
        source_refs: [ref-mimo-code-transcript-ids, ref-mimo-code-transcript-session-table]
  - question_id: transcripts.format
    answers:
      - surface_ids: [cli]
        section_id: transcript-format-schema
        status: answered
        source_refs: [ref-mimo-code-transcript-message-part, ref-mimo-code-transcript-projector]
  - question_id: transcripts.schema
    answers:
      - surface_ids: [cli]
        section_id: transcript-format-schema
        status: partial
        source_refs: [ref-mimo-code-transcript-message-schema, ref-mimo-code-transcript-part-schema]
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: transcript-lifecycle
        status: answered
        source_refs: [ref-mimo-code-transcript-projector, ref-mimo-code-transcript-fork, ref-mimo-code-transcript-remove]
  - question_id: transcripts.database
    answers:
      - surface_ids: [cli]
        section_id: transcript-database
        status: answered
        source_refs: [ref-mimo-code-transcript-db-open, ref-mimo-code-transcript-fts, ref-mimo-code-transcript-db-cli]
  - question_id: transcripts.archive
    answers:
      - surface_ids: [cli]
        section_id: transcript-archive
        status: partial
        source_refs: [ref-mimo-code-transcript-export, ref-mimo-code-transcript-archive, ref-mimo-code-transcript-blob]
  - question_id: transcripts.cleanup
    answers:
      - surface_ids: [cli]
        section_id: transcript-cleanup
        status: partial
        source_refs: [ref-mimo-code-transcript-remove, ref-mimo-code-transcript-delete, ref-mimo-code-transcript-db-path]
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: transcript-diagnostics
        status: answered
        source_refs: [ref-mimo-code-transcript-db-cli, ref-mimo-code-transcript-db-path, ref-mimo-code-transcript-export]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/session/`、`packages/cli/src/storage/`、`packages/cli/src/history/`、`packages/cli/src/cli/cmd/{session,export,db}.ts` 与 attachment-blob。默认平台是 Linux x64 的 CLI；其他平台路径随 XDG 规则变化，不把 Linux 结论外推。所有示例均为脱敏、最小结构，不含真实会话或用户路径。

## 记录范围 {#transcript-scope}

会话记录以“消息 + part”为主干，持久化到 SQLite：

- **用户/助手消息**：`users` 与 `assistant` 记录，含角色、agent、模型、时间、token/成本、错误、路径快照等；assistant 还含 `parentID`、`finish`、`structured`、`actorResult` [@ref-mimo-code-transcript-message-schema]。
- **Part**：文本、推理、文件、工具调用、subtask、step-start/step-finish、snapshot、patch、checkpoint、compaction、retry、elicitation 等，每条 part 有自己的 `id`、`sessionID`、`messageID` 和 JSON `data` [@ref-mimo-code-transcript-part-schema]。
- **工具事件**：工具调用的输入、输出、错误、标题、元数据、附件都记录在 tool part 的 `state` 里；大型输出与内联媒体被外置为 `mimo-blob://sha256` 引用，part 中保留预览/引用，不存多 MB base64 [@ref-mimo-code-transcript-blob]。
- **会话元数据**：标题、slug、目录、父会话、权限、prompt 配置、时间（创建/更新/压缩/归档）在 `session` 表。
- **记忆文件**：启用 `MIMOCODE_ENABLE_MEMORY=1` 后另有 `MEMORY.md`、`checkpoint.md`、`notes.md`、`tasks/进度`；它们是记忆/恢复数据，不是逐轮 transcript，且默认不生成 [@ref-mimo-code-transcript-memory]。
- **不记录**：模型原始 SSE 帧、完整 provider 请求体、UI 渲染状态、日志与遥测文件。日志在 `data/log`，不属于会话正文；`mimo-blob` 只保存被外置的媒体/大输出。

记录行为由运行路径控制，没有“关闭 transcript”的开关；只要使用会话就会写库。记忆写入另由 `MIMOCODE_ENABLE_MEMORY` 与 `disable_write` 控制。

## 位置与命名 {#transcript-location-naming}

- **数据库**：默认 `~/.local/share/mimocode/mimocode.db`（XDG data）。`MIMOCODE_HOME` 会把它改到该根的 `data` 下；`MIMOCODE_DB` 可指定文件名或绝对路径，`MIMOCODE_DISABLE_CHANNEL_DB` 关闭渠道分库。非 latest/beta/prod 渠道使用 `mimocode-渠道.db` [@ref-mimo-code-transcript-db-path]。
- **SQLite 伴随文件**：WAL 模式，因此同目录会有 `mimocode.db-wal` 与 `mimocode.db-shm`；备份/移动时必须一起处理。
- **附件 Blob**：`data/attachments/blobs/` 下按 sha256 前两位、次两位分目录存放，内容寻址，与数据库分离 [@ref-mimo-code-transcript-blob]。
- **记忆**：`data/memory/global`、`data/memory/projects/项目ID`、`data/memory/sessions/会话ID` 下的 Markdown；Claude 记忆可另行索引。
- **命名**：会话 ID 形如 `ses_` + 26 字符（8 字节十六进制时间 + base62 随机），消息 `msg_`、part `prt_`；ID 是 ULID 风格但非标准 ULID。父/子关系用 `session.parent_id` 表达，fork 在标题追加 `(fork #N)`；`context_from` 与 `context_watermark` 记录上下文重建来源与水位 [@ref-mimo-code-transcript-ids] [@ref-mimo-code-transcript-session-table]。
- **项目编码**：项目用 `project_id` 列关联 `project` 表，不用目录路径字符串做文件名；同一数据库可容纳多个项目的会话，`directory` 列保留会话创建时的路径。

CLI 没有按“每个会话一个文件”的布局；所有会话共享一个数据库，靠列区分项目/父会话/agent。

## 格式与 schema {#transcript-format-schema}

存储格式是 SQLite 行 + JSON 文本列，不是 JSONL：

- `session` 表：大部分字段是独立列；`permission`、`prompt`、`summary_diffs`、`revert` 是 JSON 列。
- `message` 表：`id`、`session_id`、`agent_id`、时间列，`data` 是完整消息 JSON。
- `part` 表：`id`、`message_id`、`session_id`、时间列，`data` 是完整 part JSON；同一 part 的更新通过 projector 的 upsert 覆盖该行 [@ref-mimo-code-transcript-message-part] [@ref-mimo-code-transcript-projector]。
- 写入是事务化的：`message.updated`、`message.part.updated` 等 SyncEvent 进入 projector，在一个事务里 insert/update；删除事件对应 delete。数据库启用 WAL、`synchronous=NORMAL`、外键与 5 秒 busy timeout。

**最小脱敏记录示例**（结构示意，不是真实导出）：

```json
{
  "session": {
    "id": "ses_0123456789abcdef",
    "project_id": "prj_example",
    "slug": "example",
    "directory": "/work/example",
    "title": "Untitled",
    "version": "0.0.0",
    "time_created": 1700000000000,
    "time_updated": 1700000000000
  },
  "message": {
    "id": "msg_0123456789abcdef",
    "role": "user",
    "sessionID": "ses_0123456789abcdef",
    "agent": "build",
    "model": { "providerID": "example", "modelID": "example-model" },
    "time": { "created": 1700000000000 }
  },
  "part": {
    "id": "prt_0123456789abcdef",
    "messageID": "msg_0123456789abcdef",
    "sessionID": "ses_0123456789abcdef",
    "type": "text",
    "text": "[redacted]"
  }
}
```

字段完整性：`Message` 是 `User | Assistant` 判别联合；`Part` 是 14 种判别联合（text/reasoning/file/tool/subtask/step-start/step-finish/snapshot/patch/agent/retry/checkpoint/compaction/elicitation）。`User` 必填 `role`、`time.created`、`agent`、`model`；`Assistant` 必填 `role`、`time.created`、`parentID`、`modelID`、`providerID`、`agent`、`path`、`cost`、`tokens`。本节只逐项给出主干字段；每种 part 的专属字段未全部展开，且 `data` 列的版本迁移规则在源码中由 projector 逐事件版本处理，没有统一的 schema 版本号，因此该问题标为 partial [@ref-mimo-code-transcript-message-schema] [@ref-mimo-code-transcript-part-schema]。

## 生命周期 {#transcript-lifecycle}

1. **创建**：TUI 发送首条消息时创建 `session` 行与主 actor 注册；`title` 先为 “Untitled”，随后由 title agent 生成或用户设置。
2. **追加**：每个用户/助手消息与 part 通过 SyncEvent 写库；流式文本以 part 更新覆盖同一行（不是追加到文件）。工具开始时 part 状态为 running，完成/失败后写 completed/error 与输出 [@ref-mimo-code-transcript-projector]。
3. **刷盘**：SQLite WAL + 事务提交即持久；进程退出前 `Log.flush()` 只影响日志，不改变 DB。
4. **恢复**：启动时按 `session_id` 读取 message/part，`MessageV2.stream` 按 `time_created, id` 排序并 hydrate blob；会话可继续。
5. **分支**：`Session.fork` 新建会话，复制截至指定 messageID 的消息与 part，重新分配 ID，保留原 `parentID` 映射；标题加 `(fork #N)`。fork 会等待源会话对应 agent 空闲，失败则回滚删除新会话 [@ref-mimo-code-transcript-fork]。
6. **子代理**：普通 subagent 共享父 sessionID，以 `agent_id` 区分消息切片；子会话/系统 actor 用 `parent_id` 关联。`context_from` 记录上下文来源，`context_watermark` 记录已纳入上下文的最后消息。
7. **压缩后**：compaction 写入 boundary/checkpoint part，消息历史保留；后续上下文从 checkpoint 重建，不会删除原 transcript。删除消息/part 有独立 projector，但压缩本身不删除记录。
8. **删除**：`Session.remove` 递归删除子会话，再发布 `Deleted`、清理 diff 缓存与父权限快照；DB 行由 projector 的 cascade 删除 [@ref-mimo-code-transcript-remove]。

## 数据库与索引 {#transcript-database}

- 主库是 SQLite（Bun 用 `bun:sqlite`，Node 构建用 `node:sqlite`），通过 drizzle 访问；启动时执行 `migration/*.sql`，按 replay-safe 规则处理重复迁移，WAL + busy timeout 保证并发进程写入 [@ref-mimo-code-transcript-db-open]。
- 正文（消息/part JSON）在主库；`history_fts` 是全文索引表，按 part 的预览文本、工具名、时间建立，支持 CJK；它不保存完整正文，只保存检索表示与预览，可从主表重建 [@ref-mimo-code-transcript-fts]。
- `memory_fts` 是记忆文件的独立索引，需 `MIMOCODE_ENABLE_MEMORY`；与主 transcript 分库/分表。
- 附件与大型工具输出在 `data/attachments`，主库只存 `mimo-blob://sha256` 引用；恢复会话需要主库与该目录同时存在。
- 旧版 `data/storage` 的 JSON 文件可通过 `mimo db migrate` 导入主库；迁移只处理旧格式，不替代日常写入 [@ref-mimo-code-transcript-db-cli]。
- 恢复必需：`mimocode.db` + WAL/SHM（若进程未正常关闭）+ `attachments`（若会话含媒体/大输出）；`history_fts` 可重建，不是恢复正文的必要条件。

## 归档、导出与可移植性 {#transcript-archive}

- **归档标记**：`session.time_archived` 只是时间戳；设置后会话从默认列表查询中排除，但不会移动文件、不会压缩、不会删除正文。没有 `mimo session archive` 子命令，归档由 TUI/内部 API 使用该字段 [@ref-mimo-code-transcript-archive]。
- **导出**：`mimo export [sessionID] [--sanitize]` 把会话（含 queue、消息、part、附件 hydrate）输出为 JSON 到 stdout，不写文件；`--sanitize` 把文本、路径、工具输出、URL 等替换为 `[redacted:kind:id]` 占位 [@ref-mimo-code-transcript-export]。导出会先 hydrate 附件，因此 `mimo-blob` 引用在导出中内联；这是“导出”，不是“原生归档”：没有归档包、校验和或版本清单 [@ref-mimo-code-transcript-blob]。
- **复制/移动**：官方没有 `session copy`/`move` 命令；可复制数据库与 attachments 目录，但目标机器路径、凭据、项目 ID 与会话中的绝对路径不会自动重写。导出 JSON 可跨机器阅读，但附件只有在 hydrate 后才内联；未 hydrate 的 `mimo-blob` 引用在目标机没有对应 blob 时会显示缺失。
- **可移植性损失**：移动 DB 会保留 sessionID 与 parent 关系，但 `project_id` 指向的项目行、auth、MCP 授权、技能/agent 文件不在导出内；跨机器恢复后可能出现项目不存在、MCP 需重新认证、路径失效。
- **fork** 是会话内分支，不是归档；它复制消息并生成新 ID，源会话仍保留 [@ref-mimo-code-transcript-fork]。

因此 `transcripts.archive` 标为 partial：归档字段与导出命令存在，但没有完整的原生归档/恢复格式。

## 清理与保留 {#transcript-cleanup}

- **官方删除**：`mimo session delete 会话ID` 调用 `Session.remove`，递归删除子会话，projector 依据外键 cascade 删除 message/part；同时清理 diff 缓存与父权限快照 [@ref-mimo-code-transcript-delete] [@ref-mimo-code-transcript-remove]。
- **保留策略**：固定来源中没有会话保留天数/自动清理配置；`task_archive_days` 只与任务进度相关，不是 transcript 保留。没有 TTL 清理器。
- **手动删除文件**：直接删除 `mimocode.db` 会丢失所有会话、项目、权限与部分索引；`-wal`/`-shm` 必须一起删，否则 SQLite 可能恢复未检查点数据或报错 [@ref-mimo-code-transcript-db-path]。删除 `attachments` 会使引用该 blob 的 part 显示缺失，但不会自动清理 DB 引用。
- **删除前停止写入者**：应关闭 TUI/`serve`/`attach` 等所有使用同一数据库的进程；否则 WAL 写入与锁可能造成损坏或丢失。源码没有 `session prune` 或“安全删除”检查命令。
- **孤儿与重建**：`history_fts` 可重建；孤儿 blob 不会自动回收，需手动比对；删除会话不会删除其 blob（内容寻址可能被其他会话共享）。DB 本身不能从 transcript 之外重建，必须依赖备份。
- **级联**：外键 `ON DELETE CASCADE` 覆盖 message→part、session→message/part；但 blob、日志、记忆文件、`mcp-auth.json` 不在级联内 [@ref-mimo-code-transcript-session-table]。

固定来源没有“清空所有会话”或“按项目删除”的 CLI；`transcripts.cleanup` 标为 partial，手动删除的完整影响只能按上述存储关系推断。

## 诊断 {#transcript-diagnostics}

- `mimo db path`：打印当前数据库绝对路径；先确认是否被 `MIMOCODE_HOME`/`MIMOCODE_DB`/渠道改到别处 [@ref-mimo-code-transcript-db-path]。
- `mimo db "SELECT ..."` 或直接 `mimo db` 进入 sqlite3 shell：只读查询用 `--format json`，可检查 `session`、`message`、`part` 行数与时间范围 [@ref-mimo-code-transcript-db-cli]。写入前务必确认没有其他进程。
- `mimo export 会话ID --sanitize`：验证会话可完整读取、part 类型与引用是否正常；输出到 stdout，可重定向保存 [@ref-mimo-code-transcript-export]。
- `mimo session list [--format json]`：按更新时间列出会话，确认归档/父会话是否按预期隐藏。
- `mimo stats`：按天/项目聚合会话数、消息数、token、成本与工具使用，可交叉验证 DB 读取正常。
- 完整性：检查 `PRAGMA integrity_check`；检查 `attachments/blobs` 中引用的文件是否存在；`history_fts` 异常时按迁移/重建流程处理。
- 备份：停机后复制 `mimocode.db`、`-wal`、`-shm` 与 `attachments`；恢复时保持同一 `data` 根或设置 `MIMOCODE_HOME`，否则 `mimo-blob` 会解析到错误位置。删除/恢复前先备份，源码没有自动恢复命令 [@ref-mimo-code-transcript-remove]。

固定来源没有 `transcript verify` 或内置备份命令；上述组合是唯一可观察的排错路径。
