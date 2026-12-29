---
schema_version: 3
record_kind: production
edition_id: jcode-cli-local_transcripts-v1
harness_id: jcode
topic: local_transcripts
title: "jcode CLI 的本地会话记录：位置、格式、模式、数据库、归档与清理"
sections:
  - section_id: transcripts-scope
    surface_ids: [cli]
    source_refs: [ref-jcode-session-struct, ref-jcode-session-journal, ref-jcode-model-usage-doc, ref-jcode-session-env-lost, ref-jcode-hibernation-doc]
  - section_id: transcripts-location
    surface_ids: [cli]
    source_refs: [ref-jcode-session-paths, ref-jcode-storage-home, ref-jcode-metadata-index, ref-jcode-session-index-v2]
  - section_id: transcripts-naming
    surface_ids: [cli]
    source_refs: [ref-jcode-session-id, ref-jcode-session-paths, ref-jcode-session-struct, ref-jcode-swarm-doc]
  - section_id: transcripts-format
    surface_ids: [cli]
    source_refs: [ref-jcode-session-paths, ref-jcode-session-journal, ref-jcode-storage-json, ref-jcode-session-persist]
  - section_id: transcripts-schema
    surface_ids: [cli]
    source_refs: [ref-jcode-stored-message, ref-jcode-session-journal, ref-jcode-session-struct]
  - section_id: transcripts-lifecycle
    surface_ids: [cli]
    source_refs: [ref-jcode-session-persist, ref-jcode-session-journal, ref-jcode-hibernation-doc, ref-jcode-harness-bridge]
  - section_id: transcripts-database
    surface_ids: [cli]
    source_refs: [ref-jcode-metadata-index, ref-jcode-model-usage-doc, ref-jcode-session-index-v2]
  - section_id: transcripts-archive
    surface_ids: [cli]
    source_refs: [ref-jcode-harness-bridge, ref-jcode-archive-state, ref-jcode-archive-path]
  - section_id: transcripts-cleanup
    surface_ids: [cli]
    source_refs: [ref-jcode-archive-state, ref-jcode-session-paths, ref-jcode-metadata-index]
  - section_id: transcripts-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-resume-doc, ref-jcode-metadata-index, ref-jcode-session-paths, ref-jcode-session-index-v2]
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids: [cli]
        section_id: transcripts-scope
        status: answered
        source_refs: [ref-jcode-session-struct, ref-jcode-session-journal, ref-jcode-session-env-lost]
  - question_id: transcripts.location
    answers:
      - surface_ids: [cli]
        section_id: transcripts-location
        status: answered
        source_refs: [ref-jcode-session-paths, ref-jcode-storage-home, ref-jcode-metadata-index]
  - question_id: transcripts.naming
    answers:
      - surface_ids: [cli]
        section_id: transcripts-naming
        status: answered
        source_refs: [ref-jcode-session-id, ref-jcode-session-paths]
  - question_id: transcripts.format
    answers:
      - surface_ids: [cli]
        section_id: transcripts-format
        status: answered
        source_refs: [ref-jcode-session-paths, ref-jcode-session-journal, ref-jcode-storage-json]
  - question_id: transcripts.schema
    answers:
      - surface_ids: [cli]
        section_id: transcripts-schema
        status: partial
        source_refs: [ref-jcode-stored-message, ref-jcode-session-journal]
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: transcripts-lifecycle
        status: answered
        source_refs: [ref-jcode-session-persist, ref-jcode-session-journal, ref-jcode-harness-bridge]
  - question_id: transcripts.database
    answers:
      - surface_ids: [cli]
        section_id: transcripts-database
        status: answered
        source_refs: [ref-jcode-metadata-index, ref-jcode-model-usage-doc, ref-jcode-session-index-v2]
  - question_id: transcripts.archive
    answers:
      - surface_ids: [cli]
        section_id: transcripts-archive
        status: answered
        source_refs: [ref-jcode-harness-bridge, ref-jcode-archive-state, ref-jcode-archive-path]
  - question_id: transcripts.cleanup
    answers:
      - surface_ids: [cli]
        section_id: transcripts-cleanup
        status: partial
        source_refs: [ref-jcode-archive-state, ref-jcode-session-paths, ref-jcode-metadata-index]
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: transcripts-diagnostics
        status: partial
        source_refs: [ref-jcode-resume-doc, ref-jcode-metadata-index, ref-jcode-session-paths]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `crates/jcode-base/src/session.rs`、`session/persistence.rs`、`session/journal.rs`、`session/storage_paths.rs`、`crates/jcode-core/src/id.rs`、`crates/jcode-storage/src/lib.rs`、`crates/jcode-session-types/src/lib.rs`、`crates/jcode-harness-api-server/src/translate.rs`、`crates/jcode-app-core/src/tool/session_search.rs`、`docs/HARNESS.md`、`docs/RESUME_BEHAVIOR.md`、`docs/SESSION_HIBERNATION.md`、`docs/MODEL_USAGE.md`。只覆盖 Linux/CLI 形式的本地记录；不把该结论外推到 Desktop、手机或远端 runtime。源码级结论，不对应具体发布版本。

## 记录范围：会话正文与派生物 {#transcripts-scope}

会话快照记录：会话 ID、父子链接、标题与自定义标题、创建/更新时间、消息数组、系统提示覆盖、工具 allowlist、压缩状态、provider 会话 ID、模型与路由、推理努力度、上下文上限、子代理模型、各角色模型覆盖、工作目录、状态、PID、保存书签等 [@ref-jcode-session-struct]。消息数组里既有用户/助手文本，也有工具调用与工具结果，`display_role` 还可标记系统通知、后台任务、文件活动等展示类别。

日志（journal）在快照之间追加增量：消息、环境快照、记忆注入、重放事件，以及完整的元数据副本 [@ref-jcode-session-journal]。环境快照最多保留 8 份；它们记录的是模型/环境快照，不是任意 shell 环境。

**不会进入会话记录的内容**：会话级子进程环境覆盖被明确设计为易失，守护进程重启或重载后丢失，既不写 session JSON、journal、重载恢复，也不写历史 [@ref-jcode-session-env-lost]。模型调用用量另存于 `model-usage-v1.sqlite3`，用于路由排序，不是会话正文 [@ref-jcode-model-usage-doc]。

空闲休眠只释放内存中的派生渲染缓存（TUI 帧、语法高亮、provider 消息缓存等），不删除磁盘快照；会话身份、模型设置、草稿、transcript 与滚动状态保留 [@ref-jcode-hibernation-doc]。因此“休眠”不是“清理记录”。

记录行为没有用户级“关闭 transcript”的开关：只要有可见对话消息（或显式标题、父链接、系统提示等明确状态），保存就会发生；仅含隐藏面板上下文的新会话不会落盘 [@ref-jcode-session-persist]。日志文件、缓存、遥测与用量 ledger 不属于本章的“会话记录”范围，只在维持恢复所需时提及。

## 文件位置与路径变化 {#transcripts-location}

默认根目录是 `~/.jcode`；`JCODE_HOME` 存在时直接替换整个根目录 [@ref-jcode-storage-home]。会话记录位于：

- 快照：`$JCODE_HOME/sessions/` 下，文件名是会话 ID 加 `.json`；
- 日志：同目录下，文件名是会话 ID 加 `.journal.jsonl`。

路径由 `session_path_in_dir` 拼接 `sessions` 与文件名，journal 路径只是把快照扩展名换成 `.journal.jsonl` [@ref-jcode-session-paths]。

会话正文之外、维持会话列表/恢复所需的辅助文件：

- `$JCODE_HOME/session-metadata-v1.sqlite3`：最近会话索引，含 session_id、工作目录、标题、自定义标题、更新时间、保存书签等，供 harness API 列表用 [@ref-jcode-metadata-index]；
- `$JCODE_HOME/cache/session_search_jcode_index_v2.bin`：`session_search` 的 Bloom 候选索引，按快照与 journal 的身份增量更新，可重建 [@ref-jcode-session-index-v2]；
- `$JCODE_HOME/model-usage-v1.sqlite3`：模型路由使用 ledger [@ref-jcode-model-usage-doc]。

操作系统差异：固定源码按 pathlib/PathBuf 拼接，不按平台改变目录结构；`JCODE_HOME`、`JCODE_RUNTIME_DIR` 是主要重定向手段。项目作用域不改变 transcript 位置：项目只影响技能、MCP、AGENTS.md 等，会话仍集中在单一 home。远端/服务器会话的正文在远端 runtime 主机上，不在本地 `~/.jcode`。

## 命名、会话 ID 与父子关系 {#transcripts-naming}

会话 ID 形如 `session_` 加一个易记单词、毫秒时间戳与 16 位十六进制随机数，短名是中间的易记单词；并发创建时用进程级游标避开活跃会话已占用的名字，名字池耗尽时才允许复用。移动端执行环境会在 `session_` 后加 `exec-` 前缀 [@ref-jcode-session-id]。目录与文件不使用工作路径编码：所有会话平铺在同一 `sessions/` 目录，项目路径只作为元数据字段 `working_dir` 保存 [@ref-jcode-session-paths] [@ref-jcode-session-struct]。

父子：普通 fork 用 `parent_id` 记录父会话；swarm 的归属不是 transcript 的普通 fork 父链，而是守护进程 swarm 状态里的 `report_back_to_session_id`，沿该链重建深度与汇报关系 [@ref-jcode-swarm-doc]。分支/恢复出的新会话得到新的 `session_...` ID，旧 ID 不重用；会话改名只改 `custom_title`/`title`，不改文件名。

`exec-` 前缀已出现在 ID 解析逻辑中；会话 ID 是恢复与索引的主键，手改文件名会让索引与父链同时失效 [@ref-jcode-session-id]。

## 格式：JSON 快照加 JSONL 日志 {#transcripts-format}

两者都位于 `sessions/` 目录，文件名由会话 ID 决定 [@ref-jcode-session-paths]。快照是一个 JSON 对象，序列化时直接写入临时文件再原子重命名；`write_json_fast` 不做 fsync，牺牲掉电持久性以换取频繁保存的速度，但进程崩溃不会留下半截文件 [@ref-jcode-storage-json]。保存前若主文件已存在，旧版本会成为同目录的 `.bak`（会话 ID 加 `.bak`），因此一次保存后磁盘上通常有快照、备份和可能的日志三个文件 [@ref-jcode-storage-json]。

日志是 JSONL：每次保存追加**一行**完整 `SessionJournalEntry`，包含元数据与自上次以来的增量数组；不是覆盖写 [@ref-jcode-session-journal]。日志达到 512 KiB 上限时触发一次完整快照检查点，写入快照后删除日志；追加失败也回退到完整快照 [@ref-jcode-session-persist]。因此稳态是“快照 + 小日志”，日志过大说明尚未检查点。

编码：UTF-8 JSON；无压缩、无分片。快照是紧凑单行 JSON（serde 直接流式写入），不是 pretty JSON；journal 每行一个对象。图片等大内容在消息内容里可能以 base64 形式存在，provider 拒绝图片时会被替换成文本说明并随下次保存生效 [@ref-jcode-session-persist]。

写入顺序与崩溃安全：保存先追加 journal；journal 超过上限或元数据需要自包含时改为完整快照；检查点写快照成功后才删 journal。若进程在“写快照后、删 journal 前”死亡，重放时用消息 ID 去重，把已进入快照的日志项当作 stale prefix 跳过，避免重复消息 [@ref-jcode-session-persist]。

## 记录类型与字段（含最小示例） {#transcripts-schema}

第一方记录分两层：

**会话快照**：顶层字段见 `Session`，包括 `id`、`parent_id`、`title`、`custom_title`、`created_at`、`updated_at`、`messages`、`system_prompt`、`tool_allowlist`、`compaction`、`provider_session_id`、`model`、`route_api_method`、`working_dir`、`status` 等；`messages` 是 `StoredMessage` 数组 [@ref-jcode-session-struct]。

**消息**：`StoredMessage` 的字段为 `id`、`role`、`content`、可选 `display_role`、`timestamp`、`tool_duration_ms`、`token_usage` [@ref-jcode-stored-message]。`content` 是共享的内容块数组，文本、图片、工具调用/结果都在其中；固定来源没有给出每个内容块变体的完整 JSON 字段表。

**日志项**：`meta` 是 `SessionJournalMeta` 的完整副本（含父 ID、标题、系统提示、allowlist、压缩状态、provider 路由、模型、努力度、上下文上限、各角色模型覆盖、工作目录、状态、PID、书签等），另有四个可选增量数组：`append_messages`、`append_env_snapshots`、`append_memory_injections`、`append_replay_events` [@ref-jcode-session-journal]。

脱敏、最小、可读的记录示例（字段取自源码，内容为占位，不是真实会话）：

```json
{
  "id": "session_example_1700000000000_0123456789abcdef",
  "parent_id": null,
  "title": "Example session",
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:01:00Z",
  "messages": [
    {
      "id": "msg-1",
      "role": "user",
      "content": [{"type": "text", "text": "[redacted prompt]"}]
    }
  ],
  "working_dir": "/home/user/project",
  "status": "active"
}
```

该示例只保证顶层结构与 `StoredMessage` 的必填字段正确；`content` 块的具体 JSON 形态、`status` 的序列化拼写、时间字段的精确格式仍需以实际文件为准。固定来源没有版本号字段或显式 schema 迁移表；兼容靠 serde 默认值与 journal 重放的容错（坏行跳过并随后检查点）[@ref-jcode-session-journal]。

仍缺的来源：`Role` 的完整枚举、`SharedContent` 各块类型及必填项、`StoredTokenUsage` 字段、`display_role` 对上下文/UI 的精确影响；本章不归纳跨产品的通用 schema。

## 创建、追加、检查点、恢复与压缩 {#transcripts-lifecycle}

- **创建**：会话对象在内存中建立；首次 `save` 时若没有任何可见消息且没有显式标题/父链/系统提示/书签/调试标记，则不写盘 [@ref-jcode-session-persist]。准备给另一进程附加的会话可调用 `save_prepared` 强制落盘。
- **追加**：每次保存把自上次以来的增量写成一行 journal；元数据变化很小且快照也小时，优先写完整快照以便文件自包含 [@ref-jcode-session-persist]。
- **检查点**：journal 超过 512 KiB，或消息/环境快照/记忆注入/重放事件数量减少（需要整体重写），或元数据变化且快照小于阈值时，写完整快照并删除 journal [@ref-jcode-session-persist]。
- **恢复**：日志是 JSONL，恢复时先读快照再逐行重放 journal [@ref-jcode-session-journal]；重复消息按 ID 去重，损坏行跳过并标记下次保存做完整检查点，随后可能出现 `.pre-wipe-时间戳.bak` 备份 [@ref-jcode-session-persist]。
- **关闭**：正常关闭写 `session_end` Hook（若配置），随后状态变为 closed；进程退出前有排空保存在途保存的守卫，避免“快照写完但 journal 未删”的窗口 [@ref-jcode-session-persist]。
- **交给子代理/fork**：新会话拥有自己的文件；swarm 子会话通过 `report_back_to_session_id` 汇报，fork 通过 `parent_id` 关联 [@ref-jcode-swarm-doc]。
- **压缩后延续**：压缩摘要与 OpenAI 加密上下文存放在 `compaction` 状态中，随快照/日志持久化，恢复后继续用“摘要 + 最近尾部”，而不是重发完整历史 [@ref-jcode-session-struct]。
- **归档式 EOF 清理**：`api-bridge --stdio --cleanup-on-eof` 在 stdin 关闭时取消待处理工作并归档会话；归档可逆，不是删除 [@ref-jcode-harness-bridge]。

空闲休眠不写记录、不触发恢复 Hook，只丢弃可重建缓存 [@ref-jcode-hibernation-doc]。

## 数据库、索引与正文的分工 {#transcripts-database}

会话正文**不在数据库里**：正文始终是 `sessions/` 下的 JSON 快照与 JSONL journal。SQLite 只承担辅助状态：

1. `session-metadata-v1.sqlite3` 的 `recent_sessions` 表保存最近会话的元数据（ID、工作目录、标题、更新时间、书签），列表 API 优先读它；没有索引时退回扫描 `sessions/` 目录并按 mtime 排序 [@ref-jcode-metadata-index]。
2. `model-usage-v1.sqlite3` 保存每个路由的“有持久化助手响应的 turn 数”、最近使用与选择计数；它按 session/input-turn ID 与路由做主键去重，不保存正文 [@ref-jcode-model-usage-doc]。
3. `cache/session_search_jcode_index_v2.bin` 是 Bloom 候选索引；它只是预筛，最终评分会重新读取文件内容，误报只增加验证成本。索引版本变化或缓存缺失时从头重建 [@ref-jcode-session-index-v2]。

恢复会话所必需的是快照与 journal（以及可选的压缩状态）；SQLite 行和搜索索引都可视为可重建。固定来源没有给出“重建 metadata 表”的用户命令；从代码看列表在索引不足时会回退扫描目录，因此删除该 DB 不会丢正文，但会丢失部分历史元数据（例如已删除文件对应的行）[@ref-jcode-metadata-index]。

搜索索引以快照与 journal 的 mtime/大小为身份，journal 增长会让条目失效并重读；删除或移动文件后旧索引项不会被正文验证，因此可能出现“命中但读不到”的候选，最终评分会排除 [@ref-jcode-session-index-v2]。

## 原生归档与导出/备份的区别 {#transcripts-archive}

jcode 的“归档”是 harness API 的**可逆标记**，不是移动文件：`archive_session` 把会话 ID 与时间戳写进 `$JCODE_HOME/sdk-archive.json`，恢复会话回到默认列表时删除标记 [@ref-jcode-archive-state] [@ref-jcode-archive-path]。归档不改变 `sessions/` 下的快照与 journal，也不改变 `session-metadata-v1.sqlite3` 的正文行。

`api-bridge --stdio --cleanup-on-eof` 的“归档”走同一可逆语义：关闭 stdin 只归档它拥有的临时会话，不删除；普通 `--stdio` 不请求该清理 [@ref-jcode-harness-bridge]。

导出、复制、移动是外部手段，固定来源没有内置的 `export` 命令；备份必须同时包含快照、journal 和（若要保留压缩续接）快照中的 `compaction` 状态。只复制 `.json` 而漏掉 journal 会丢掉尚未检查点的近期消息；只复制 journal 而漏掉快照则缺少基线。

可移植性：会话文件里保存的是绝对 `working_dir`、provider 路由/模型与 provider 会话 ID；换机器后这些路径与 provider 会话可能失效，恢复仍需本机凭据。归档标记本身只在本机 home 有效，不随文件移动。信息完整性方面，归档/恢复不丢消息；手工复制可能丢 journal、`.bak` 或压缩状态。

## 删除、保留与手动清理的影响 {#transcripts-cleanup}

固定来源**没有面向用户的删除会话 CLI 命令**，也没有保留天数到期自动删除的实现。能确认的只有：

- 归档是可逆标记，不是删除 [@ref-jcode-archive-state]；
- 会话正文是 `sessions/` 下的普通文件，文件名由会话 ID 决定 [@ref-jcode-session-paths]；
- 元数据 SQLite 是辅助索引，列表在索引不足时会回退扫描目录 [@ref-jcode-metadata-index]；
- 所有记录都在 `JCODE_HOME` 下，改变该变量即可切换到另一套记录 [@ref-jcode-storage-home]。

因此“删除会话”目前只有手工删除文件这一条可证实路径。删除前必须停止写入者：若守护进程仍持有该会话，删除文件后它可能在下一次保存时重建，或覆盖你保留的副本；应先让会话关闭/归档，并确认没有活跃 turn。手工删除至少涉及：

- `sessions/` 下的快照与 `.journal.jsonl`；
- 可能存在的 `.bak` 与 `.pre-wipe-*.bak`；
- `session-metadata-v1.sqlite3` 中对应行不会自动消失，列表可能残留；源码没有删除该行的 CLI 路径 [@ref-jcode-metadata-index]；
- `cache/session_search_jcode_index_v2.bin` 的旧条目会因文件消失而失效，评分阶段会被排除 [@ref-jcode-session-index-v2]。

级联与孤儿：删除父会话不会删除子会话；子会话的 `parent_id` 仍指向不存在的 ID，恢复后父链断裂。删除被 swarm 引用的会话会留下 swarm 状态里的 report-back 边。固定来源没有级联删除或引用完整性检查，故 `transcripts.cleanup` 只能部分回答：能说明文件与索引的关系，不能承诺“安全删除”的完整顺序。

## 诊断：定位、读取与完整性 {#transcripts-diagnostics}

- `/resume`、`/session`、`/sessions` 打开会话选择器；`Enter` 在当前终端恢复，`Ctrl+Enter` 在新终端打开；恢复时会话由守护进程按 ID 加载快照与 journal [@ref-jcode-resume-doc]。
- 直接读文件：`$JCODE_HOME/sessions/` 下按会话 ID 找 `.json` 与 `.journal.jsonl`。快照是单行 JSON，可用 jq 阅读；journal 每行一个对象 [@ref-jcode-session-paths]。
- 列表异常：先看 `session-metadata-v1.sqlite3` 是否有行；若索引为空或不足，列表会退回扫描目录 [@ref-jcode-metadata-index]。
- 搜索异常：`session_search` 的候选来自 `cache/session_search_jcode_index_v2.bin`，索引按快照与 journal 的 mtime/大小失效并重建；最终评分仍读正文，所以“索引有但搜不到”通常是候选被正文验证排除 [@ref-jcode-session-index-v2]。
- 完整性：源码在恢复时逐行解析 journal，坏行跳过并记录 `journal_replay_corruption`；去重逻辑修复快照中重复消息 ID 并跳过已折叠的前缀。没有独立的 `fsck` 或“验证会话”命令，完整性靠这些容错与 `.bak` 备份 [@ref-jcode-session-persist]。
- 备份排错：确认 `.json` 与 `.journal.jsonl` 同时存在；漏 journal 会缺最近消息，漏快照会缺基线；`.pre-wipe-*.bak` 是“空快照覆盖非空会话”被拒绝前的保护副本，不是常规备份 [@ref-jcode-session-persist]。

固定来源没有会话健康检查、哈希校验或 journal 行数报告；诊断以读取文件、恢复结果与日志为主，故本问题部分回答。
