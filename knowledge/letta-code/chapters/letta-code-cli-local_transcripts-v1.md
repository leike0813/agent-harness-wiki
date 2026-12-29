---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-local_transcripts-v1
harness_id: letta-code
topic: local_transcripts
title: Letta Code 本地会话记录：存储目录、base64url 命名、JSONL 会话条目与压缩/清理
sections:
  - section_id: lt-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-headless-ephemeral
      - ref-letta-code-lt-entries
      - ref-letta-code-lt-history
      - ref-letta-code-lt-message
  - section_id: lt-location
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-paths
      - ref-letta-code-lt-delete
      - ref-letta-code-lt-paths
      - ref-letta-code-lt-record
      - ref-letta-code-lt-store-encode
      - ref-letta-code-providers-storage-dir
  - section_id: lt-naming
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-lt-delete
      - ref-letta-code-lt-key
      - ref-letta-code-lt-record
      - ref-letta-code-lt-store-encode
  - section_id: lt-format
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-lt-constants
      - ref-letta-code-lt-paths
      - ref-letta-code-lt-persist
  - section_id: lt-schema
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-lt-entries
      - ref-letta-code-lt-message
  - section_id: lt-lifecycle
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-conversations
      - ref-letta-code-lt-append
      - ref-letta-code-lt-history
      - ref-letta-code-lt-persist
  - section_id: lt-database
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-messages
      - ref-letta-code-lt-constants
      - ref-letta-code-lt-paths
  - section_id: lt-archive
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-messages
      - ref-letta-code-lt-record
  - section_id: lt-cleanup
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-lt-delete
      - ref-letta-code-lt-migrate
      - ref-letta-code-lt-paths
  - section_id: lt-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-conversations
      - ref-letta-code-docs-cli-messages
      - ref-letta-code-lt-delete
      - ref-letta-code-lt-history
      - ref-letta-code-lt-migrate
      - ref-letta-code-lt-paths
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids:
          - cli
        section_id: lt-scope
        status: answered
        source_refs:
          - ref-letta-code-lt-entries
          - ref-letta-code-lt-message
  - question_id: transcripts.location
    answers:
      - surface_ids:
          - cli
        section_id: lt-location
        status: answered
        source_refs:
          - ref-letta-code-lt-store-encode
          - ref-letta-code-lt-delete
          - ref-letta-code-lt-paths
          - ref-letta-code-providers-storage-dir
  - question_id: transcripts.naming
    answers:
      - surface_ids:
          - cli
        section_id: lt-naming
        status: partial
        source_refs:
          - ref-letta-code-lt-key
          - ref-letta-code-lt-store-encode
          - ref-letta-code-lt-record
  - question_id: transcripts.format
    answers:
      - surface_ids:
          - cli
        section_id: lt-format
        status: answered
        source_refs:
          - ref-letta-code-lt-constants
          - ref-letta-code-lt-persist
  - question_id: transcripts.schema
    answers:
      - surface_ids:
          - cli
        section_id: lt-schema
        status: partial
        source_refs:
          - ref-letta-code-lt-entries
          - ref-letta-code-lt-message
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids:
          - cli
        section_id: lt-lifecycle
        status: partial
        source_refs:
          - ref-letta-code-lt-persist
          - ref-letta-code-lt-append
          - ref-letta-code-lt-history
          - ref-letta-code-docs-cli-conversations
  - question_id: transcripts.database
    answers:
      - surface_ids:
          - cli
        section_id: lt-database
        status: answered
        source_refs:
          - ref-letta-code-lt-paths
          - ref-letta-code-lt-constants
          - ref-letta-code-docs-cli-messages
  - question_id: transcripts.archive
    answers:
      - surface_ids:
          - cli
        section_id: lt-archive
        status: partial
        source_refs:
          - ref-letta-code-lt-record
          - ref-letta-code-docs-cli-messages
  - question_id: transcripts.cleanup
    answers:
      - surface_ids:
          - cli
        section_id: lt-cleanup
        status: partial
        source_refs:
          - ref-letta-code-lt-delete
          - ref-letta-code-lt-migrate
          - ref-letta-code-lt-paths
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: lt-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-lt-migrate
          - ref-letta-code-lt-paths
          - ref-letta-code-lt-history
          - ref-letta-code-lt-delete
          - ref-letta-code-docs-cli-conversations
---

## 记录范围：哪些内容进入本地转录 {#lt-scope}

本章的“本地转录”只指本地后端（`--backend local` 或默认本地运行时）为对话持久化的会话内容，以及维持这些记录所需的文件；不审计缓存、日志与遥测。云端后端把消息存在 Letta 服务器，不属于本章。

本地转录记录的是会话消息流与压缩事件：

- 每条 `message` 条目保存一个 `LocalMessage`，角色集合为 `user`、`assistant`、`toolResult` [@ref-letta-code-lt-message]。
- 每条 `compaction` 条目保存压缩摘要消息、摘要文本、被保留的首个条目 id、压缩前 token 数与统计 [@ref-letta-code-lt-entries]。
- 另有一个 `session` 头行，记录会话 id、创建时间与 cwd [@ref-letta-code-lt-entries]。

不进入转录的内容：token 级流式分片（仅用于界面渲染）、工具执行中间缓存、调试日志、搜索索引（搜索是对 JSONL 的即时扫描，不落独立索引）。图片附件在超出上下文后会被替换为占位文本而非删除原条目 [@ref-letta-code-lt-history]。

`--ephemeral` 运行使用临时 scratch store，不写入已保存的本地智能体；文档明确说明这一点，因此临时任务的消息不进入持久转录 [@ref-letta-code-docs-headless-ephemeral]。

## 文件与目录布局 {#lt-location}

存储根由 `getLocalBackendStorageDir()` 决定：

- 默认 `$HOME/.letta/lc-local-backend`；
- 可用 `LETTA_LOCAL_BACKEND_DIR` 直接指定；
- 若设置了 `LETTA_CONFIG_DIR`，则变为 `LETTA_CONFIG_DIR/lc-local-backend` [@ref-letta-code-providers-storage-dir]。

根下与本主题相关的布局：

| 路径 | 内容 | 来源 |
|---|---|---|
| `conversations/base64url(key)/conversation.json` | 会话元数据（id、agent、模型设置、时间、archived 等） | [@ref-letta-code-lt-record] |
| `conversations/base64url(key)/messages.jsonl` | 会话条目流（session 头 + message/compaction） | [@ref-letta-code-lt-paths] |
| `conversations/base64url(key)/manifest.json` | 转录格式清单（schema 版本、消息格式、provider 栈） | [@ref-letta-code-lt-paths] |
| `conversations/base64url(key)/system-prompt.json` | 编译后的系统提示缓存 | [@ref-letta-code-lt-delete] |
| `agents/base64url(agentId).json` | 智能体记录（模型、标签、设置） | [@ref-letta-code-lt-delete] |
| `providers/auth.json` | 本地 provider 凭据 | [@ref-letta-code-providers-storage-dir] |
| `memfs/agentId/memory` | MemFS 记忆库（独立于会话转录） | [@ref-letta-code-config-paths] |

目录名不是会话 id 的明文，而是 `Buffer.from(key).toString("base64url")` [@ref-letta-code-lt-store-encode]。会话目录中 `conversation.json` 是恢复身份与模型的必需文件，`messages.jsonl` 是消息正文，两者缺一都不能完整恢复会话 [@ref-letta-code-lt-delete]。

## 会话 ID、目录键与父子关联 {#lt-naming}

- 本地会话 id 前缀为 `local-conv-`，后接随机 UUID（由 `LocalBackend` 的 `conversationIdPrefix` 选项设置） [@ref-letta-code-lt-store-encode]。
- 目录键有两种：默认会话为 `default:agentId`，其他会话为 `conversation:id` [@ref-letta-code-lt-key]。
- 明文键经 base64url 编码成为目录名；智能体文件同理，文件名为 `base64url(agentId) + ".json"` [@ref-letta-code-lt-store-encode][@ref-letta-code-lt-delete]。
- 消息 id 前缀为 `letta-msg-`（存储侧）与 `ui-msg-`（界面侧），两者通过投影映射关联 [@ref-letta-code-lt-store-encode]。
- 父子关联：会话记录类型预留了 `parent_agent_id`、`is_subagent`、`hidden`、`tags` 等字段，用于表达子会话与 fork 关系；本章未核对 fork 写盘时这些字段的实际取值。

时间戳：`conversation.json` 有 `created_at`、`updated_at`、`last_message_at`，消息条目与消息对象各自带时间；源码还包含针对“合成时间戳”的修复逻辑（2026-01-01 生成的占位时间会被插值修复） [@ref-letta-code-lt-record]。

缺口：fork 是否复制 `messages.jsonl` 还是新建会话目录、以及子智能体转录是否写入同一 `conversations` 树，本章未逐一核对 `fork-conversation` 与子智能体写入路径；`transcripts.naming` 记为 `partial`。

## 记录格式：JSONL、追加与重写 {#lt-format}

格式是 **JSON Lines**，每行一个完整 JSON 对象，UTF-8 编码；清单是普通 JSON [@ref-letta-code-lt-paths]。

清单字段（`manifest.json`） [@ref-letta-code-lt-constants]：

| 字段 | 值 | 说明 |
|---|---|---|
| `schema_version` | `2`（旧 `1`） | 当前格式版本 |
| `message_format` | `pi-session-entry-jsonl`（旧 `pi-ai-message-jsonl`） | 消息行格式 |
| `provider_stack` | `pi-ai` | 生成栈 |
| `created_at` | ISO 时间 | 清单创建时间 |
| `migrated_from` / `migrated_at` / `backup_path` | 可选 | 迁移来源与备份路径 |

写入策略有三种 [@ref-letta-code-lt-persist]：

- `append`：新消息追加一行，追加前确保 session 头存在；
- `append-compaction`：压缩摘要追加一行；
- `rewrite`：整文件重写为 session 头加全部消息；
- `skip`：不写。

尾部读取使用“读文件末尾字节 + 只解析完整行”的方式，单次上限 16 MiB，并且只把 `in_context_message_ids` 中的消息视为活跃消息 [@ref-letta-code-lt-constants]。因此旧消息即使留在文件中，也不一定进入上下文。

## 记录类型与字段、最小示例与 schema 缺口 {#lt-schema}

条目类型与字段 [@ref-letta-code-lt-entries]：

| 类型 | 字段 |
|---|---|
| `session` | `type`、`version`（固定 3）、`id`、`timestamp`、`cwd` |
| `message` | `type`、`id`、`parentId`（上一条条目 id 或 null）、`timestamp`、`message` |
| `compaction` | 上述公共字段加 `summary`、`firstKeptEntryId`、`tokensBefore`、`message`、可选 `details.stats` |

`message` 对象的角色与公共字段来自 `LocalMessageBase`：`id`、可选 `date`、`timestamp`、`metadata`，角色为 `user`、`assistant` 或 `toolResult` [@ref-letta-code-lt-message]。工具调用与工具结果的具体内容结构由投影层与内容层定义，本章未逐字段枚举，属于明确缺口。

脱敏后的最小示例（路径、id、内容均为占位）：

```jsonl
{"type":"session","version":3,"id":"local-conv-0000","timestamp":"2026-01-01T00:00:00.000Z","cwd":"/home/user/project"}
{"type":"message","id":"a1b2c3d4","parentId":null,"timestamp":"2026-01-01T00:00:01.000Z","message":{"id":"ui-msg-1","role":"user","content":"hello"}}
{"type":"message","id":"e5f6a7b8","parentId":"a1b2c3d4","timestamp":"2026-01-01T00:00:02.000Z","message":{"id":"ui-msg-2","role":"assistant","content":"hi"}}
{"type":"compaction","id":"c9d0e1f2","parentId":"e5f6a7b8","timestamp":"2026-01-01T00:10:00.000Z","summary":"earlier turns summarized","firstKeptEntryId":null,"tokensBefore":12000,"message":{"id":"ui-msg-3","role":"assistant","content":"summary"}}
```

注意示例中的 `content` 字段：本章只确认角色与公共字段，未确认内容块的全部形态。

## 创建、追加、压缩、恢复与上下文延续 {#lt-lifecycle}

- 创建：新建会话时写 `conversation.json`，首次持久化消息时补写 session 头 [@ref-letta-code-lt-persist]。
- 追加：每条新消息按 `append` 写入；若同一消息已持久化且快照相同则跳过重复写入 [@ref-letta-code-lt-append]。
- 压缩：压缩事件以 `append-compaction` 追加，摘要消息也作为一条 message 存在，`firstKeptEntryId` 指向压缩后仍保留的首个条目 [@ref-letta-code-lt-persist]。
- 恢复：`letta` 默认恢复上次智能体的默认会话，`--resume` 打开选择器，`--conversation id` 直接恢复指定会话 [@ref-letta-code-docs-cli-conversations]。
- 上下文延续：内存中保留固定数量的常驻消息尾部，其余消息可被逐出上下文但不从文件删除；历史搜索读取完整 JSONL，并按 `in_context_message_ids` 对外部消息做图片占位 [@ref-letta-code-lt-history]。
- 分支/fork：源码有 fork 会话逻辑，但 fork 后写盘路径未在本章核对。

上下文压缩后仍可从文件重建：尾部窗口按上下文窗口估算字节预算，读取最近条目；活跃消息 id 列表决定哪些条目进入上下文。因此“压缩”改变的是上下文与 `in_context_message_ids`，不是删除历史。

## 是否使用数据库，文件与索引如何分工 {#lt-database}

本地后端不使用 SQLite 或任何嵌入式数据库：会话元数据、消息、清单都是文件，目录树即“数据库” [@ref-letta-code-lt-paths]。

- 正文在 `messages.jsonl`；元数据在 `conversation.json`；格式声明在 `manifest.json`。
- 搜索没有持久索引：`letta messages search` 在本地后端走 `searchLocalTranscriptMessages`，按需遍历各会话目录的 JSONL 并计算评分；与云端后端的搜索缓存不同，本地实现每次扫描 [@ref-letta-code-docs-cli-messages]。
- 恢复所需的最小集合：`conversation.json` 与 `messages.jsonl`；`manifest.json` 决定解析格式，丢失会导致“无版本旧转录”错误并拒绝启动 [@ref-letta-code-lt-constants]。
- `system-prompt.json` 是编译缓存，可由记忆与配置重新编译；它不是恢复会话身份的必要文件。

`transcripts.database` 记为 `answered`：问题本身问“是否使用数据库”，固定来源能明确回答“否”，并给出文件分工。

## 归档、导出与可移植性 {#lt-archive}

原生归档：`conversation.json` 含 `archived` 与 `archived_at` 字段，创建时分别为 `false` 与 `null`；会话更新接口可写入 `archived` 布尔并自动填充时间 [@ref-letta-code-lt-record]。但固定来源没有给出对应的 CLI 归档命令，也没有“归档后文件移到别处”的证据；归档看起来是元数据标记而非目录搬迁。

导出与备份：

- `letta messages list` 与 `letta messages search` 可读取消息，但输出是 JSON 视图而非可恢复的转录原件 [@ref-letta-code-docs-cli-messages]。
- `letta memory backup/export` 只覆盖 MemFS 记忆，不覆盖 `conversations` 转录。
- 官方没有“导出会话转录”的专门命令；复制整个存储根是最直接的备份方式，但固定来源未把它写成受支持流程。

可移植性：目录名是 base64url 编码的会话键，路径本身与机器无关；但 `conversation.json` 中的 cwd 与模型设置、provider 凭据（`providers/auth.json`）是机器相关的。跨机器恢复至少需要同 id 的智能体记录与可用的 provider，否则会话能列出但无法继续推理。

`transcripts.archive` 记为 `partial`：归档字段可确认，官方导出/恢复流程与可移植性保证缺失。

## 删除、保留与手动操作的影响 {#lt-cleanup}

可确认的删除机制只有“删除智能体”：

- `deleteAgent(agentId)` 删除该智能体的全部会话目录（递归删除 `conversations/key`）、智能体记录文件 `agents/base64url(id).json`，并清理内存缓存 [@ref-letta-code-lt-delete]。
- 删除是级联的：没有“保留会话但删除智能体”的分支；会话随智能体一起消失。
- 单独删除某个会话：本地存储没有暴露按会话删除的方法；`Backend` 接口有 `deleteConversation`，但本地实现是否接线未在本章核对，记为缺口。

手动删除的后果：

- 删 `agents/id.json` 会让该智能体不可恢复，其会话目录成为孤儿；严格模式下访问会返回 404 [@ref-letta-code-lt-delete]。
- 删 `messages.jsonl` 而保留 `conversation.json`：会话仍可列出，但没有消息；清单存在时不会触发迁移错误。
- 删 `manifest.json` 但保留非空 `messages.jsonl`：启动时抛出“发现无版本旧转录，必须迁移”的错误，并给出 `letta local-backend migrate-transcripts` 命令 [@ref-letta-code-lt-paths]。
- 迁移命令支持 `--dry-run` 与 `--storage-dir`，并对每个旧 `messages.jsonl` 先备份再替换 [@ref-letta-code-lt-migrate]。

删除前必须停止的写入者：正在运行的 CLI 或 `letta server` 进程。固定来源没有会话文件锁（只有 provider 凭据写入有锁）；在进程运行时删除可能造成后续追加写入已删除的文件或状态不一致。这是基于写入路径的推断，不是官方承诺。

保留策略：固定来源没有按时间或大小的自动清理；转录不会自动归档或删除。

## 诊断：定位、读取、完整性与恢复排错 {#lt-diagnostics}

- 定位根目录：默认 `~/.letta/lc-local-backend`，先确认 `LETTA_LOCAL_BACKEND_DIR` / `LETTA_CONFIG_DIR` 是否改变了它 [@ref-letta-code-lt-paths]。
- 列出会话：`letta --resume` 的选择器读取 `conversations` 目录与 `conversation.json`；`--conversation id` 直接按 id 恢复 [@ref-letta-code-docs-cli-conversations]。
- 读取消息：`letta messages list` 输出 JSON；跨智能体检索用 `letta messages search --query` [@ref-letta-code-docs-cli-messages]。
- 完整性：`manifest.json` 的 `schema_version` 与 `message_format` 必须匹配当前格式，否则抛出带目录与修复命令的错误；`provider_stack` 不是 `pi-ai` 也会拒绝 [@ref-letta-code-lt-paths]。
- 修复旧格式：`letta local-backend migrate-transcripts --dry-run` 先观察将迁移哪些目录，再去掉 `--dry-run` 执行；每个旧文件会备份 [@ref-letta-code-lt-migrate]。
- 损坏记录：智能体记录 JSON 无法解析时会被改名为 `.corrupt` 并跳过，进程继续；这说明“智能体消失”可能只是记录被隔离 [@ref-letta-code-lt-delete]。
- 搜索与上下文差异：历史搜索读取完整文件，而模型上下文只含活跃尾部；看到旧消息但模型不记得属于正常行为 [@ref-letta-code-lt-history]。

缺口：没有 `letta transcripts verify` 一类校验命令；固定来源未定义转录一致性检查工具。`transcripts.diagnostics` 记为 `partial`。
