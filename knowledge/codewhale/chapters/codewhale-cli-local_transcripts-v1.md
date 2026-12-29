---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-local_transcripts-v1
harness_id: codewhale
topic: local_transcripts
title: "Codewhale CLI 的本地 Transcript：范围、路径、命名、格式、生命周期、存储、归档与清理"
sections:
  - section_id: transcripts-scope
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-guide, ref-codewhale-transcripts-doctor, ref-codewhale-transcripts-compaction]
  - section_id: transcripts-location
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-location, ref-codewhale-transcripts-metadata, ref-codewhale-transcripts-records]
  - section_id: transcripts-naming
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-naming, ref-codewhale-transcripts-metadata, ref-codewhale-transcripts-saved-session]
  - section_id: transcripts-format
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-saved-session, ref-codewhale-transcripts-journal, ref-codewhale-transcripts-metadata]
  - section_id: transcripts-lifecycle
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-crash, ref-codewhale-transcripts-compaction, ref-codewhale-transcripts-saved-session]
  - section_id: transcripts-database
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-runtime-store, ref-codewhale-transcripts-records, ref-codewhale-transcripts-saved-session]
  - section_id: transcripts-archive
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-export, ref-codewhale-transcripts-metadata, ref-codewhale-transcripts-retention]
  - section_id: transcripts-cleanup
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-retention, ref-codewhale-transcripts-commands, ref-codewhale-transcripts-naming]
  - section_id: transcripts-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-transcripts-doctor, ref-codewhale-transcripts-guide, ref-codewhale-transcripts-location]
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids: [cli]
        section_id: transcripts-scope
        status: answered
        source_refs: [ref-codewhale-transcripts-guide, ref-codewhale-transcripts-doctor]
  - question_id: transcripts.location
    answers:
      - surface_ids: [cli]
        section_id: transcripts-location
        status: answered
        source_refs: [ref-codewhale-transcripts-location, ref-codewhale-transcripts-metadata]
  - question_id: transcripts.naming
    answers:
      - surface_ids: [cli]
        section_id: transcripts-naming
        status: partial
        source_refs: [ref-codewhale-transcripts-naming, ref-codewhale-transcripts-metadata]
  - question_id: transcripts.format
    answers:
      - surface_ids: [cli]
        section_id: transcripts-format
        status: answered
        source_refs: [ref-codewhale-transcripts-saved-session]
  - question_id: transcripts.schema
    answers:
      - surface_ids: [cli]
        section_id: transcripts-format
        status: partial
        source_refs: [ref-codewhale-transcripts-saved-session, ref-codewhale-transcripts-journal, ref-codewhale-transcripts-metadata]
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: transcripts-lifecycle
        status: answered
        source_refs: [ref-codewhale-transcripts-crash, ref-codewhale-transcripts-saved-session]
  - question_id: transcripts.database
    answers:
      - surface_ids: [cli]
        section_id: transcripts-database
        status: partial
        source_refs: [ref-codewhale-transcripts-runtime-store, ref-codewhale-transcripts-records]
  - question_id: transcripts.archive
    answers:
      - surface_ids: [cli]
        section_id: transcripts-archive
        status: answered
        source_refs: [ref-codewhale-transcripts-export, ref-codewhale-transcripts-retention]
  - question_id: transcripts.cleanup
    answers:
      - surface_ids: [cli]
        section_id: transcripts-cleanup
        status: answered
        source_refs: [ref-codewhale-transcripts-retention, ref-codewhale-transcripts-commands]
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: transcripts-diagnostics
        status: answered
        source_refs: [ref-codewhale-transcripts-doctor, ref-codewhale-transcripts-location]
---

本章固定来源是 commit `431c4c6` 上的 `docs/GUIDE.md`、`docs/ARCHITECTURE.md`、`docs/CONFIGURATION.md`，以及 `crates/engine/src/session_manager.rs`、`crates/engine/src/runtime_threads.rs` 与 `crates/runtime/src/session_tree.rs`。所有结论只适用于源码所描述的 Linux CLI/终端形态；桌面、web、Runtime API 的线程记录另有存储，本章不把终端结论外推到那些界面。

Codewhale 的终端会话记录以“一个会话一个 JSON 文档”为主，另配会话目录的审批 JSONL、大输出 artifact、崩溃 checkpoint，以及可选的 Runtime 线程存储。会话文档保存对话与工具结果，不是缓存或调试日志；`audit.log` 只记安全事件，不是会话动作记录。

## 记录范围：什么落盘、什么不落盘 {#transcripts-scope}

终端会话的 `sessions/ID.json` 保存完整对话，包括每次工具调用及其结果文本。审批另存 `sessions/ID/approval_receipts.jsonl`，记录每次审批请求、决定与决定者；没有询问就运行的调用（Full Access、允许规则、记住的授权）不会产生审批记录，但该轮运行的姿态会写进 turn 元数据。`audit.log` 记录凭据变更、Hook 环境键名、压缩过程、审批路由与 Auto-Review 判定，不记录命令或文件改动 [@ref-codewhale-transcripts-guide]。

会进入 artifact 存储的大输出是例外：超大工具输出由会话记录为 `ArtifactRecord`，内容放在会话目录的 `artifacts/`，会话文档只留元数据、预览、大小、工具名与路径。压缩前还会把原始消息保存为 `artifacts/context-transfer-ID.json`，有模型摘要时再写同名 `.md`；写入失败会中止压缩，不以丢失上下文换压缩 [@ref-codewhale-transcripts-compaction]。

并非所有内容都脱敏。工具输出在进入 transcript 时做一次凭据形状掩码，因此会话文件与 checkpoint 不保存工具输出里的凭据形状值；但 `~/.codewhale/tool_outputs` 的大 spill、shell 完成证据 artifact 与工具调用**输入**（例如命令行里的 `Authorization: Bearer ...`）尚未掩码。旧版本保存的会话可能仍含凭据，不能自动改写；需要 `codewhale sessions scrub-secrets` 显式处理 [@ref-codewhale-transcripts-doctor]。

## 路径与目录布局 {#transcripts-location}

终端记录的根是 `$CODEWHALE_HOME/sessions`，未设置 `CODEWHALE_HOME` 时是 `~/.codewhale/sessions`。会话文档是根下的 `id.json`；会话目录是根下的 `id/`，其中 `approval_receipts.jsonl` 是审批证据，`artifacts/` 是超大输出与压缩存档，`runtime/` 是绑定到该会话的 Runtime 线程存储（存在时）。崩溃 checkpoint 在 `sessions/checkpoints/`，包含 `latest.json` 与 `offline_queue.json` [@ref-codewhale-transcripts-location]。

路径不受项目作用域影响：所有会话共享一个用户级 sessions 根；项目身份只作为 `metadata.workspace` 存在，用于选择器过滤与迁移。`$CODEWHALE_HOME` 是唯一的 home 级切换点；官方来源没有给出 sessions 目录的独立环境变量覆盖，因此不要假设存在 `CODEWHALE_SESSIONS_DIR`。迁移旧 `~/.deepseek/sessions` 由启动迁移或 `codewhale sessions migrate` 处理，正常读取之后只读新根 [@ref-codewhale-transcripts-metadata]。

跨操作系统路径差异来自 home 解析与文件名规则，而不是会话格式：Windows 用平台 home，文件名仍是 `id.json`，`id` 只允许 ASCII 字母数字、`-`、`_`，因此不会因路径分隔符产生歧义。会话目录内的 artifact 路径相对会话目录，Runtime API 读取时会拒绝绝对路径或逃逸目录的记录 [@ref-codewhale-transcripts-records]。

## 命名、会话 ID 与父子关系 {#transcripts-naming}

会话文件名就是 `id.json`，`id` 在读取前由 `validated_session_id` 校验：不能为空，只允许 ASCII 字母数字、`-`、`_`，并拒绝保留名。运行时在新建会话时生成 UUID 形状的随机 id；标题默认从第一条消息派生，`/rename` 后 `title_is_custom` 为 true。文件名不含时间戳，也不编码项目路径；时间在 `metadata.created_at` 与 `updated_at` 里，项目在 `metadata.workspace` 里 [@ref-codewhale-transcripts-naming]。

父子关系用元数据而不是目录嵌套：fork 出的会话写 `parent_session_id` 与 `forked_from_message_count`，并携带 `spawn_depth`；子代理的 journal 也有 `spawn_depth`。分支关系在 journal 内用 `parent_id` 与 `leaf_id` 表达，branch 只移动 leaf，不重写历史。Runtime 线程用独立的 thread id 与 turn/item id，不把会话 id 当作线程 id；会话文档的 `runtime_store` 绑定指向它自己的 Runtime 存储 [@ref-codewhale-transcripts-metadata]。

因此，“父会话、子会话、分支”是三个不同层次：会话级 fork 用 `parent_session_id`，journal 级分支用 entry 的 `parent_id` 与 `leaf_id`，运行时线程用 `RuntimeStoreBinding`。文件名、目录名与时间戳都不表达这些关系，不能靠重命名文件来重建 [@ref-codewhale-transcripts-saved-session]。

## 格式与第一方记录结构 {#transcripts-format}

终端会话文档是一个 JSON 对象，`SavedSession` 的顶层字段包括 `schema_version`、`metadata`、`messages`、`journal`、`leaf_id`、`system_prompt`、`context_references`、`artifacts`、`approval_receipts`、`work_state`、`window_title`、`turn_outcomes`、`delegated_writes`、`agent_preset` 与 `session_role`。`messages` 是从 journal 活动分支派生的兼容投影；`journal` 是带 entry id、`parent_id`、`kind`、`created_at` 与 `spawn_depth` 的树。写入是整文档覆盖而不是逐事件追加；审批与 Runtime 事件才是 JSONL 追加 [@ref-codewhale-transcripts-saved-session]。

journal 的 `SessionEntryKind` 是一个带 `kind` 标签的枚举：`message` 带完整 `Message`；`user` 与 `assistant` 只带文本；`compaction` 带 summary、before/after token 与 model；`branch_summary` 带 branch id、summary 与可选 parent branch；`system` 带 content。journal 自身有 `entries`、`leaf_id`、`schema_version` 与 `spawn_depth`，当前 journal schema 是 1。活动分支由 `leaf_id` 沿 `parent_id` 回溯到根，`active_messages` 按该路径投影 [@ref-codewhale-transcripts-journal]。

下面是一个**结构示意**的最小脱敏记录，字段名与类型依据上述结构，但省略了大多数可选字段，不能当作可直接加载的规范样例：

```json
{
  "schema_version": 1,
  "metadata": {
    "id": "session-example",
    "title": "Example task",
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:01:00Z",
    "message_count": 2,
    "total_tokens": 0,
    "model": "example-model",
    "model_provider": "example-provider",
    "workspace": "/workspace/demo",
    "spawn_depth": 0
  },
  "messages": [],
  "journal": {
    "entries": [
      {
        "id": "entry-1",
        "parent_id": null,
        "kind": "user",
        "text": "example prompt",
        "created_at": "2026-01-01T00:00:00Z",
        "spawn_depth": 0
      }
    ],
    "leaf_id": "entry-1",
    "schema_version": 1,
    "spawn_depth": 0
  },
  "system_prompt": null
}
```

**schema 缺口**：`SavedSession.metadata` 的必填项与可选默认值、`turn_outcomes` 的具体结构、`work_state` 结构、Runtime turn/item 的完整字段，来源只给出结构定义或部分注释，没有发布可直接照抄的完整样例；上面的示例是解释性最小记录，不是官方样本。跨版本迁移规则只声明 `schema_version` 用于兼容，未给出逐版本字段映射 [@ref-codewhale-transcripts-metadata]。

## 生命周期：创建、追加、刷盘、恢复、分支与压缩 {#transcripts-lifecycle}

新建会话在第一次实际保存时落盘；之后每次 autosave 由持有该会话的 TUI 进程重写整个文档。发送用户输入前，TUI 先写 checkpoint 到 `sessions/checkpoints/latest.json`；离线时新提示镜像到 `offline_queue.json`；成功完成一轮后清除活动 checkpoint 并写 durable 会话快照 [@ref-codewhale-transcripts-crash]。

恢复是显式的：启动默认新会话，`--resume`/`--continue` 或 TUI `Ctrl+R` 才加载旧会话；`/load PATH` 可导入导出的会话文档。fork 会话复制源 journal 的全部 entries（包括非活动分支）与 leaf 位置，再以 `parent_session_id` 与 `forked_from_message_count` 记录来源；子代理 journal 的 `spawn_depth` 递增。Runtime 线程与会话文档通过 `runtime_store` 绑定，切换宿主时绑定随会话移动 [@ref-codewhale-transcripts-saved-session]。

压缩不删除原始消息，而是先写 `artifacts/context-transfer-ID.json` 与可选 `.md`，再替换活动上下文；模型可通过 `context_archive_search` 与 `context_archive_get` 按 archive id 取回被压缩的消息。压缩写失败会中止压缩，保留旧上下文。`/compact` 与自动压缩都走这条路径；fold 策略下，早期 summary 块保持字节稳定，只追加新块 [@ref-codewhale-transcripts-compaction]。

子代理的 transcript 通过 `agent` 回执里的 `transcript_handle` 与 `handle_read` 查看，持久化 worker 记录在项目根的 `.codewhale/state/subagents.v1.json`；它不是父会话 journal 的子 entry，而是独立 worker 记录。父会话可以 fork 出子代理上下文，但子代理自己的记录与父会话的 `messages`/`journal` 分开 [@ref-codewhale-transcripts-saved-session]。

## 数据库、Runtime 存储与恢复依赖 {#transcripts-database}

终端会话不使用数据库。主存储就是 JSON 会话文档与会话目录里的 JSONL/artifact；没有为终端 transcript 单独建立 SQLite 或索引库，也没有把正文拆进表。索引式查询由会话选择器扫描 metadata 完成，artifact 通过会话记录里的 `ArtifactRecord` 元数据定位 [@ref-codewhale-transcripts-saved-session]。

当会话绑定 Runtime 线程时，会话目录下会出现 `runtime/` 存储，内部按 `threads/`、`turns/`、`items/`、`events/`、`goals/`、`agent-mail/`、`turn-operations/` 与 `job-operations/` 分目录。thread、turn、item 与 goal 是 `id.json`，事件是 `id.jsonl`；RuntimeStoreBinding 的 `data_dir` 必须位于 `sessions/SESSION-ID/runtime` 或 `runtime-recovered-*` 同级，且路径上不能有符号链接 [@ref-codewhale-transcripts-runtime-store] [@ref-codewhale-transcripts-records]。

恢复所需的最小文件集因此是：会话文档 `id.json`（含 journal 与 leaf）、会话目录的 `approval_receipts.jsonl`（若要审批证据）、被会话指向的 `artifacts/` 文件、以及绑定线程时的 `runtime/` 存储。`runtime_store` 缺失或损坏时，会话仍可加载自己的 journal，但绑定线程的 turn/item 记录不可用；来源没有给出“从 journal 重建整个 Runtime 存储”的完整流程，只描述了绑定、修复与 set-aside 的存在，因此数据库问题按 partial 处理 [@ref-codewhale-transcripts-runtime-store]。

## 原生归档与导出、复制、备份的区别 {#transcripts-archive}

三种“归档”要分开。第一是会话元数据的 `archived` 布尔：归档会话仍留在磁盘、仍可加载，只是从默认浏览面消失，`--continue` 与自动恢复不会选它；`/sessions archive ID` 与 `unarchive` 改这个位。第二是保留策略：超过 50 条活动 transcript 的旧会话被**标记为 archived**，不是 unlink；archived 记录不再占活动窗口 [@ref-codewhale-transcripts-retention]。

第三是显式导出：`codewhale sessions export ID --output session.tar.xz` 生成包含 `session.json`、`container.json`、manifest 与 `artifacts/` 的归档。可 `--skip-artifacts` 只导记录，`--compression 0..9` 选 xz 预设，`--force` 覆盖。导出保留未脱敏的完整内容，包括 system prompt、thinking、工具调用与结果、journal 分支与审批回执；链接、硬链接、非便携文件名、过深或过多条目会失败且不替换目标 [@ref-codewhale-transcripts-export]。

归档的可移植性有损：`/load` 只导入 conversation，不把导出归档里的 artifacts 安装回 artifact store；`/resume` 同样只导入对话。`session.json` 超过 256 MiB 时不能直接 `/load`。因此把归档解到另一台机器后，对话可恢复，但大输出文件需要另行保存并放回会话目录，审批回执也不会自动重建。归档目录应放在会话存储之外，避免保留策略或 set-aside 清理动到它 [@ref-codewhale-transcripts-metadata]。

## 清理、保留与手动删除风险 {#transcripts-cleanup}

官方清理分两类。保留策略在每次保存后检查 catalog：活动 transcript 按 exec 与交互两个独立窗口各保留最多 50 条，超出的**归档**而不是删除；自动创建的空 stub 另有上限，超出的空 stub 会被移除。它不会因为“目录里没有顶层 session 快照”就推断其他 Runtime 或自动化目录是孤儿并删除，因为那些存储可能属于别的进程或尚未首次快照 [@ref-codewhale-transcripts-retention]。

显式清理是 `/sessions prune DAYS`，它按 `metadata.updated_at`（不是文件 mtime）删除超过天数的顶层 `id.json`；参数必须是正整数。`/sessions` 还支持 `archive`、`unarchive`、`show` 与 `open`，但没有暴露任意 `delete` 子命令；删除一个会话的底层动作是 `delete_session`，会清理其 recovery checkpoint 与来源租约 [@ref-codewhale-transcripts-commands]。

手动删文件的后果要按依赖判断：只删 `id.json` 会让会话目录、artifact 与 runtime 存储变成无主数据，保留策略不会因为缺少顶层快照就删它们；只删 `runtime/` 会让会话仍在但绑定线程的 turn/item 记录丢失；只删 checkpoint 会让崩溃恢复失去 latest 状态，但不影响已保存会话。删除前必须先关闭所有使用该会话的 TUI/`serve` 进程，因为打开中的进程持有内存权威副本与跨进程 live lease，外部写入会以 409 失败，而它在下次 autosave 可能覆盖你的改动。来源没有给出完整的级联删除表或“安全重建”流程，本章只声明已见的依赖关系，不把“缺证据”当成“可安全删除” [@ref-codewhale-transcripts-naming]。

## 诊断：定位、读取、完整性、备份与清理排错 {#transcripts-diagnostics}

定位从 `sessions` 根开始：`codewhale sessions` 列出保存的会话与最后更新时间；TUI `/sessions` 默认按当前工作区过滤，`a` 显示所有工作区；`/resume` 按 id 打开。`codewhale doctor --full` 的 Stored Sessions 段检查最新 50 个会话，报告仍含凭据形状内容的文件；`codewhale sessions scrub-secrets` 先报告，`--apply` 在同一 per-session 锁下重写受影响文件 [@ref-codewhale-transcripts-doctor]。

完整性与状态要分别看：`metadata.message_count`/`total_tokens`/`updated_at` 是摘要，不等于 journal 的实际 entries；`journal.validate` 能发现缺失 parent 或 leaf 不在 entries 中，但来源没有暴露给用户的独立 `sessions validate` 命令，doctor 主要检查凭据与存储，不逐条校验 journal 树。备份时应复制整个 `sessions` 根（含 `id/` 与 `checkpoints/`），或在会话关闭后用 `codewhale sessions export` 生成可移植归档 [@ref-codewhale-transcripts-guide]。

排错顺序：先确认 `$CODEWHALE_HOME` 与 `sessions` 根；再检查 `id.json` 是否存在且 metadata id 与文件名一致；再检查会话目录的 approval/artifacts/runtime 是否齐全；恢复失败时确认是否用了 `--resume` 而不是新会话，以及 `runtime_store` 是否指向仍存在的 `sessions/ID/runtime`；清理前关闭写入者，避免 live lease 与 autosave 竞争。`doctor --full` 报告存储路径与 Stored Sessions，`sessions scrub-secrets` 处理旧凭据，`sessions export` 是完整备份的首选 [@ref-codewhale-transcripts-location]。
