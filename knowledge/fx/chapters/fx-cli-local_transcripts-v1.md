---
schema_version: 3
record_kind: production
edition_id: fx-cli-local_transcripts-v1
harness_id: fx
topic: local_transcripts
title: "fx 本地会话记录：范围、路径、JSONL 格式与恢复"
sections:
  - section_id: transcript-scope
    surface_ids: [cli]
    source_refs: [ref-fx-docs-sessions, ref-fx-docs-privacy, ref-fx-docs-ask]
  - section_id: transcript-location
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-paths, ref-fx-docs-privacy]
  - section_id: transcript-naming
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-envelope, ref-fx-repo-child-env, ref-fx-docs-sessions-live, ref-fx-docs-sessions]
  - section_id: transcript-format
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-log, ref-fx-repo-session-envelope, ref-fx-repo-session-storage]
  - section_id: transcript-schema
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-envelope, ref-fx-repo-session-piece]
  - section_id: transcript-lifecycle
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-lifecycle, ref-fx-repo-session-log, ref-fx-docs-sessions, ref-fx-docs-sessions-recover]
  - section_id: transcript-database
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-catalog, ref-fx-repo-session-storage, ref-fx-docs-cli-diagnostics]
  - section_id: transcript-archive
    surface_ids: [cli]
    source_refs: [ref-fx-docs-sessions-convert, ref-fx-docs-sessions]
  - section_id: transcript-cleanup
    surface_ids: [cli]
    source_refs: [ref-fx-repo-session-delete, ref-fx-repo-session-catalog, ref-fx-docs-cli-diagnostics]
  - section_id: transcript-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-cli-sessions, ref-fx-docs-sessions-live, ref-fx-docs-sessions-recover]
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids: [cli]
        section_id: transcript-scope
        status: answered
        source_refs: [ref-fx-docs-sessions, ref-fx-docs-privacy]
  - question_id: transcripts.location
    answers:
      - surface_ids: [cli]
        section_id: transcript-location
        status: answered
        source_refs: [ref-fx-repo-session-paths, ref-fx-docs-privacy]
  - question_id: transcripts.naming
    answers:
      - surface_ids: [cli]
        section_id: transcript-naming
        status: answered
        source_refs: [ref-fx-repo-session-envelope, ref-fx-repo-child-env, ref-fx-docs-sessions]
  - question_id: transcripts.format
    answers:
      - surface_ids: [cli]
        section_id: transcript-format
        status: answered
        source_refs: [ref-fx-repo-session-log, ref-fx-repo-session-envelope]
  - question_id: transcripts.schema
    answers:
      - surface_ids: [cli]
        section_id: transcript-schema
        status: partial
        source_refs: [ref-fx-repo-session-envelope, ref-fx-repo-session-piece]
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: transcript-lifecycle
        status: answered
        source_refs: [ref-fx-repo-session-lifecycle, ref-fx-repo-session-log, ref-fx-docs-sessions]
  - question_id: transcripts.database
    answers:
      - surface_ids: [cli]
        section_id: transcript-database
        status: answered
        source_refs: [ref-fx-repo-session-catalog, ref-fx-repo-session-storage]
  - question_id: transcripts.archive
    answers:
      - surface_ids: [cli]
        section_id: transcript-archive
        status: partial
        source_refs: [ref-fx-docs-sessions-convert, ref-fx-docs-sessions]
  - question_id: transcripts.cleanup
    answers:
      - surface_ids: [cli]
        section_id: transcript-cleanup
        status: partial
        source_refs: [ref-fx-repo-session-delete, ref-fx-docs-cli-diagnostics]
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: transcript-diagnostics
        status: answered
        source_refs: [ref-fx-docs-cli-sessions, ref-fx-docs-sessions-live, ref-fx-docs-sessions-recover]
---
本章描述 fx 的本地会话记录与维持它们所需存储。路径按 profile（`~/.fx` 或 `FX_HOME`）而不是按操作系统变化。结论来自文档与固定提交的会话管理器源码；源码比公开文档新，格式细节以源码为准。

## 记录范围 {#transcript-scope}

默认保存的是完整会话内容，而不仅是输入历史：

- 用户消息、助手回复、推理与工具调用/结果、steering 消息、轮次结束与中断标记；
- 上下文压缩的检查点，以及被压缩轮次的逐字原文（保留在磁盘上，agent 可用 `read_tool_result` 搜索/读取）；
- 每个模型回复的 token 用量；子代理用量记在各自会话；
- 输入框里尚未发送的文本（停止输入片刻后保存），用于崩溃/重启后恢复；
- 单独的输入历史（`prompt_history.enabled`，默认开）与可选的 trace/终端录制（默认关，属于调试而非会话记录）。

`fx ask` 默认也创建会话；`--no-save` 让一次性请求不落会话（JSON 输出里 `session_id` 为空字符串），且不能与 `--resume` 同用。[@ref-fx-docs-ask][@ref-fx-docs-sessions]

不落盘/不保证的内容：fx 不等待磁盘确认每次保存就发送请求，因此断电或整机崩溃可能丢失进行中的轮次与期间发送的提示词；terminal 关闭算干净关闭，由 fx 在下次启动时重放未完成请求。fx 不上传工作区、会话文件、trace 或录制；模型请求会带上组装后的上下文，这是另一回事。[@ref-fx-docs-privacy]

## 位置 {#transcript-location}

| 路径 | 内容 |
| --- | --- |
| `~/.fx/sessions/v2/` | 新格式会话根 |
| `~/.fx/sessions/v2/〈会话ID〉/index.jsonl` | 该会话的追加日志（消息、工具、轮次、快照） |
| `~/.fx/sessions/v2/〈会话ID〉/blobs/` | 内容寻址的大对象（工具结果、图片等），文件名为 SHA-256 |
| `~/.fx/sessions/v2/〈会话ID〉/lock` | 单写者 flock |
| `~/.fx/sessions/v2/index.jsonl` | 派生目录：每个会话的摘要、打开记录、删除墓碑 |
| `~/.fx/terminal/〈会话ID〉/` | v2 会话的终端渲染状态（侧文件夹） |
| `~/.fx/session-files/` | 旧 v2 会话遗留的 v1 侧文件夹，首次打开时迁移 |
| `~/.fx/drafts/` | 按工作区保存的输入框草稿 |
| `~/.fx/history.jsonl` | 提示词/斜杠命令输入历史（可关闭） |

以上路径来自 profile 路径常量与文档的本地状态说明；`FX_HOME` 设置后整套替换 `~/.fx`。会话与工作区的关联记录在会话头与目录摘要中，因此同一 profile 可跨仓库列出全部会话，但会话文件本身不按项目分目录。[@ref-fx-repo-session-paths][@ref-fx-docs-privacy]

权限：目录 `0700`、文件 `0600`、blob `0400`；存储层不跟随符号链接，新建文件使用独占创建，读写循环直到完成，避免半截 I/O。[@ref-fx-repo-session-storage]

## 命名与关联 {#transcript-naming}

- 会话 id：9 个随机字节的 base64url，12 个字符，永不以 `-` 开头（避免被命令行当成标志），允许字母、数字、`.`、`_`、`-`，最长 255 字节；`v2` 保留，不能作为 id。目录名就是 id。
- 终端会话 id：前缀 `shell-` 加 16 个随机字节的 base64url，用于终端状态侧文件夹。
- 创建记录含 `id`、`workspace`、`role`（`root`/`child`）、`host`（`app`、`ask`、`acp`、`sdk`、`child`）、可选 `parent`、可选 `forked_from {id, seq}`。
- 子代理是独立会话（`role=child`），`parent` 指父会话；父会话日志用 `child_spawned`/`child_finished` 记录子代理的工作项。子代理的名字路径用 `/` 连接，`fx session 会话ID/子代理名` 读取，`FX_AGENT` 环境变量对子代理程序暴露同样的名字路径。
- fork 创建新 id，并在新会话记录 `forked_from` 的源 id 与 seq；源会话不变。

[@ref-fx-repo-session-envelope][@ref-fx-repo-child-env] `fx sessions --live` 与 `fx session 会话ID/子代理名` 的读取语义见文档。[@ref-fx-docs-sessions-live][@ref-fx-docs-sessions]

## 格式：JSONL + CRC + 快照 + blob {#transcript-format}

每个会话是一个追加式 JSONL 文件。每行是一个 JSON 对象，头部字段固定顺序：`{"v":1,"seq":7,"ts":〈毫秒〉,"kind":"..."`，随后是该 kind 的字段，行尾是 `,"crc":"〈8 位十六进制〉"}` 与换行。[@ref-fx-repo-session-envelope] CRC 是 CRC32C（Castagnoli），读写时校验；`v` 是格式版本，读到更高版本会将会话置为只读。行是原子的，fx 批量追加并在写入含“持久类”事件后 fsync；打开时若尾部被截断会切掉残行再继续。[@ref-fx-repo-session-log]

- 每 64 KiB 追加量会写一条 `snapshot` 行，压缩后也必写快照；恢复时从最新快照折叠，而不是重放全部历史。
- 超大内容（工具结果、图片等）移入 `blobs/〈sha256〉`，行内只留哈希；blob 写入后不可变，最大 512 MiB，行最大 4 MiB。
- 会话目录 `0700`、文件 `0600`、blob `0400`；不跟随链接，临时目录 `.tmp` 与 `.trash` 只用于发布/清扫。

[@ref-fx-repo-session-log][@ref-fx-repo-session-storage]

## 记录类型与字段 {#transcript-schema}

会话管理器定义的 kind 共 14 个：`session_created`、`turn_started`、`item`、`compacted`、`turn_committed`、`turn_interrupted`、`set`、`child_spawned`、`child_finished`、`snapshot`、`closed`、`input_accepted`、`input_delivered`、`input_withdrawn`、`turn_cancelling`。`set` 的键包括 `prefs`（provider/model/effort/fast）、`title`、`permissions`、`usage`、`workspace`、`language`、`client_prompt`、`tool_identities`、`moved_files`、`compaction_records`、`v1_source`。

`item` 的负载是 `{turn, type, data, blobs}`：`type` 由 fx 自己命名（管理器只校验 1 到 32 个 `a-z`/`0-9`/`_` 字符，不解释含义），`data` 是原样 JSON，`blobs` 是该行引用的 blob 哈希。[@ref-fx-repo-session-envelope] fx 写出的 item 类型包括 `user`、`assistant`、`tool_call`、`tool_result`、`steering`、`turn_end`、`interruption`、`context_note`、`runtime_context`、`toolbox_menu`、`toolbox_noted`、`turn_effort`、`sent_rules`、`model_call`。[@ref-fx-repo-session-piece]

按 schema 拼出的最小（脱敏）示例，仅说明字段形状，不是实际抓取文件：

```jsonl
{"v":1,"seq":1,"ts":0,"kind":"session_created","id":"〈脱敏ID〉","workspace":"〈脱敏路径〉","role":"root","host":"app","crc":"00000000"}
{"v":1,"seq":2,"ts":1,"kind":"turn_started","turn":1,"crc":"00000000"}
{"v":1,"seq":3,"ts":2,"kind":"item","turn":1,"type":"user","data":"{\"text\":\"<脱敏>\"}","crc":"00000000"}
```

schema 缺口：公开文档没有逐 kind 的 `data` JSON schema，源码把 `data` 当作不透明内容存储；每种 item 的具体字段由 host adapter 写出，本章未逐项枚举，因此该问题记为 partial。`crc` 值在示例中用占位，真实值必须按行计算。

## 生命周期 {#transcript-lifecycle}

- 新会话的 `openNew` 不立即落盘；前几条 `set` 行暂存内存，直到第一个 `turn_started` 才发布目录与日志（所以“新会话尚未保存”是真实状态，`/status` 会显示）。
- 追加时在互斥锁下分配 `seq` 与时间戳，校验批次后一次写入；含持久类事件的批次在解锁后 fsync。
- 关闭时中断打开的轮次、追加 `closed`、fsync、释放 flock。锁顺序固定为会话 flock、会话互斥、fsync 互斥，宿主不加锁。
- 恢复时获取 flock、切掉撕裂尾部、从最新快照折叠、修复崩溃留下的未闭合轮次；flock 被占用会在 2 秒内重试然后报 Busy。
- fork 复制（优先硬链接）源会话的 blob 并写入 `forked_from`；上下文压缩写 `compacted` 行并强制快照，正文仍保留；子代理在父会话写 `child_spawned`/`child_finished`，自身内容写自己的会话目录。
- 恢复中断的工作：fx 在终端/`fx ask` 中断后会重放未完成请求；压缩成功才切换上下文，失败保留旧上下文。

[@ref-fx-repo-session-lifecycle][@ref-fx-repo-session-log] 终端侧行为与恢复提示见 Sessions 与 Recover interrupted work。[@ref-fx-docs-sessions][@ref-fx-docs-sessions-recover]

## 数据库与索引 {#transcript-database}

fx 不使用数据库。正文在会话的追加日志与 blob 文件里，元数据在日志头、`set` 行与目录摘要里；根目录 `index.jsonl` 是派生索引，每条变更一行（`put` 摘要、`opened` 打开、`del` 墓碑），不 fsync，可从各会话文件夹重建。索引只保存摘要与时间，不保存正文；恢复会话只需该会话的 `index.jsonl` 与 `blobs/`，锁文件与临时目录不是数据。[@ref-fx-repo-session-catalog]

索引与文件夹不一致时，`list`/`resolve` 会重读日志并修复；`rebuild` 从已发布文件夹重新生成并清扫过期的 `.tmp`/`.trash`。因此误删 `sessions/v2/index.jsonl` 可由文件夹重建（会丢失“删除墓碑”，可能让被删会话重新出现于列表）；误删某会话的 `blobs/` 则该会话不可完整恢复。`fx doctor sessions` 只读检查，`--deep` 会读取每个会话的每个文件，适合排查损坏。[@ref-fx-repo-session-storage][@ref-fx-docs-cli-diagnostics]

## 归档、导出与可移植性 {#transcript-archive}

fx 没有第一方“归档/导出”命令。接近归档的操作是：

- `fx session fork last-or-id`：把某个会话复制成新会话，源不变；
- `fx session recover 会话ID`：把可读部分复制成新会话，源不变，用于损坏恢复；
- `fx sessions convert`：把旧格式会话转换为 v2，保留原文件直到转换副本保存成功；
- 手工复制 `~/.fx/sessions/v2/〈会话ID〉` 与 `blobs/` 可做外部备份，但没有官方格式承诺。

[@ref-fx-docs-sessions-convert][@ref-fx-docs-sessions]

可移植性损失：`session_created` 记录绝对 `workspace`；复制到另一台机器或另一路径后，工作区关联可能不匹配。blob 与日志必须在同一会话目录内一起复制，索引可重建。旧版 fx 默认只读旧格式，不认 v2；反方向（新 fx 读旧格式）会自动转换。文档没有规定备份的压缩、加密或跨机器导入，因此 `transcripts.archive` 记为 partial：复制/恢复/迁移有来源，正式归档格式与损失清单没有官方定义。

## 删除与保留 {#transcript-cleanup}

公开 CLI 没有删除会话的命令；ACP 协议类型里有 `session/delete`，但手册的 ACP 方法表未列出它，因此不能把它当作已证实可用的用户入口。源码的管理器提供 `delete`（带 Busy、NotFound 等错误），说明删除需要独占会话。[@ref-fx-repo-session-delete]

可确认的清理机制：

- `fx doctor --fix` 在 sessions 区域移除“会话已不存在”的旧 terminal 与侧文件夹；`--deep` 读取每个文件但不删除会话；
- 删除 `sessions/v2/index.jsonl` 是安全的（派生），但会丢墓碑；
- 删除会话文件夹必须连同 `blobs/` 一起删，且应先退出 fx：会话以 flock 保证单写者，运行中删除会让写入者失去目标或损坏正在读取的内容；
- 删除根索引后 `rebuild` 不会为已删除文件夹恢复条目；墓碑是“被删 id 不再出现”的保证，删除索引再重建会让已删 id 重新出现。

[@ref-fx-repo-session-catalog][@ref-fx-docs-cli-diagnostics]

因为“没有官方删除命令”与“手工删除的具体安全边界”缺乏文档，`transcripts.cleanup` 记为 partial。不要在没有备份时删除 `blobs/` 或整个 `sessions/`；没有来源证明“缺少会话文件等于可以安全删除”。

## 诊断与读取 {#transcript-diagnostics}

| 目标 | 命令 |
| --- | --- |
| 列出本工作区会话 | `fx sessions`；`--all` 全部工作区；`--limit`/`--cursor` 分页 |
| 列出当前进程打开的会话与子代理 | `fx sessions --live`（`--all`、`--json`；不取 limit/cursor） |
| 读取一个会话 | `fx session last-or-id`；`--id` 强制精确 id；`--tail 1-1000` 只看最近轮次；`--json` |
| 读取子代理 | `fx session 会话ID/子代理名`（嵌套为 `会话ID/lead/helper`） |
| 检查完整性 | `fx doctor sessions`（最近 64 个会话）；`--deep` 读每个文件；`--fix` 清孤儿侧文件夹 |
| 恢复损坏会话 | `fx session recover 会话ID`（复制可读部分，源不变） |
| 批量迁移旧格式 | `fx sessions convert [--json]`；跳过项会报告，退出 1 |

不带 `--json` 时，`fx session` 把控制字符显示为可见转义（如 `\x1b`），避免会话文本改写终端；`--json` 返回原样文本。`fx sessions --live` 显示每个会话是 `working` 还是 `idle`、模型、子代理树；无法读取日志的会话显示 `unknown`。[@ref-fx-docs-cli-sessions][@ref-fx-docs-sessions-live]

`fx session recover` 与交互式 `fx -c` 的恢复语义不同：前者只复制，不重放未完成请求；后者会重放并提示 `Resuming the interrupted request`。排查备份问题时，先确认目标会话目录同时含 `index.jsonl` 与 `blobs/`，再用 `fx session 会话ID --json` 验证可读。[@ref-fx-docs-sessions-recover]
