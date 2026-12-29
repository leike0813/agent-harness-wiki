---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-local_transcripts-v1
harness_id: mastra-code
topic: local_transcripts
title: "Mastra Code 的本地会话记录：作用域、路径、SQLite 表结构、恢复、备份与清理"
sections:
  - section_id: tx-scope
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-message-parts, ref-mastra-code-tx-memory, ref-mastra-code-config-feature-flags, ref-mastra-code-tx-om-schema]
  - section_id: tx-location
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-appdata, ref-mastra-code-tx-paths, ref-mastra-code-config-resource, ref-mastra-code-config-storage, ref-mastra-code-doc-transcripts-storage]
  - section_id: tx-naming
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-generate-id, ref-mastra-code-tx-resource-id, ref-mastra-code-tx-branch, ref-mastra-code-tx-fork, ref-mastra-code-tx-titles, ref-mastra-code-doc-resume]
  - section_id: tx-format
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-message-row, ref-mastra-code-tx-memory, ref-mastra-code-agents-fork, ref-mastra-code-tx-om-schema]
  - section_id: tx-schema
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-thread-schema, ref-mastra-code-tx-message-parts, ref-mastra-code-tx-om-schema]
  - section_id: tx-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-thread-store, ref-mastra-code-tx-branch, ref-mastra-code-tx-fork, ref-mastra-code-agents-fork, ref-mastra-code-tx-memory, ref-mastra-code-doc-resume, ref-mastra-code-doc-om]
  - section_id: tx-database
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-storage, ref-mastra-code-tx-tables, ref-mastra-code-tx-paths]
  - section_id: tx-archive
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-paths, ref-mastra-code-tx-resource-id, ref-mastra-code-doc-transcripts-storage, ref-mastra-code-tx-prune]
  - section_id: tx-cleanup
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-retention, ref-mastra-code-tx-prune, ref-mastra-code-tx-maintenance-lock]
  - section_id: tx-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-tx-thread-store, ref-mastra-code-tx-thread-schema, ref-mastra-code-tx-prune, ref-mastra-code-doc-resume]
questions:
  - question_id: transcripts.scope
    answers:
      - surface_ids: [cli]
        section_id: tx-scope
        status: partial
        source_refs: [ref-mastra-code-tx-message-parts, ref-mastra-code-tx-memory, ref-mastra-code-config-feature-flags, ref-mastra-code-tx-om-schema]
  - question_id: transcripts.location
    answers:
      - surface_ids: [cli]
        section_id: tx-location
        status: answered
        source_refs: [ref-mastra-code-config-appdata, ref-mastra-code-tx-paths, ref-mastra-code-config-resource, ref-mastra-code-config-storage]
  - question_id: transcripts.naming
    answers:
      - surface_ids: [cli]
        section_id: tx-naming
        status: answered
        source_refs: [ref-mastra-code-tx-generate-id, ref-mastra-code-tx-resource-id, ref-mastra-code-tx-branch, ref-mastra-code-tx-fork, ref-mastra-code-tx-titles]
  - question_id: transcripts.format
    answers:
      - surface_ids: [cli]
        section_id: tx-format
        status: answered
        source_refs: [ref-mastra-code-tx-message-row, ref-mastra-code-tx-memory, ref-mastra-code-agents-fork]
  - question_id: transcripts.schema
    answers:
      - surface_ids: [cli]
        section_id: tx-schema
        status: partial
        source_refs: [ref-mastra-code-tx-thread-schema, ref-mastra-code-tx-message-parts, ref-mastra-code-tx-om-schema]
  - question_id: transcripts.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: tx-lifecycle
        status: answered
        source_refs: [ref-mastra-code-tx-thread-store, ref-mastra-code-tx-branch, ref-mastra-code-tx-fork, ref-mastra-code-agents-fork, ref-mastra-code-doc-resume]
  - question_id: transcripts.database
    answers:
      - surface_ids: [cli]
        section_id: tx-database
        status: partial
        source_refs: [ref-mastra-code-config-storage, ref-mastra-code-tx-tables, ref-mastra-code-tx-paths]
  - question_id: transcripts.archive
    answers:
      - surface_ids: [cli]
        section_id: tx-archive
        status: partial
        source_refs: [ref-mastra-code-tx-paths, ref-mastra-code-tx-resource-id, ref-mastra-code-doc-transcripts-storage]
  - question_id: transcripts.cleanup
    answers:
      - surface_ids: [cli]
        section_id: tx-cleanup
        status: answered
        source_refs: [ref-mastra-code-tx-retention, ref-mastra-code-tx-prune, ref-mastra-code-tx-maintenance-lock]
  - question_id: transcripts.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: tx-diagnostics
        status: partial
        source_refs: [ref-mastra-code-tx-thread-store, ref-mastra-code-tx-thread-schema, ref-mastra-code-tx-prune, ref-mastra-code-doc-resume]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/agents/memory.ts`、`utils/project.ts`、`utils/prune-cli.ts`，`packages/core/src/storage/` 与 code.mastra.ai 文档。结论适用于 Linux/macOS/Windows 的 TUI 与 headless，平台差异单独标注；未映射到 npm 版本。

## 记录哪些内容、哪些内容不落盘 {#tx-scope}

会话记录的主体是**消息**：每条消息一行，内容是 `MastraMessageContentV2`（`format: 2`），parts 可包含文本、工具调用（含输入、结果、错误、审批状态）、推理、来源文档、附件与自定义数据；因此工具事件不是独立日志文件，而是消息 parts 的一部分。[@ref-mastra-code-tx-message-parts]

除此之外会持久化的会话相关状态：线程行（标题、resourceId、元数据、时间）、观察记忆行（observations、reflections、token 计数、观察过的消息 id）、线程状态（模型、模式、权限、目标等）、标题生成结果。[@ref-mastra-code-tx-om-schema] [@ref-mastra-code-tx-memory]

开关：

- `MASTRACODE_DISABLE_OBSERVATIONAL_MEMORY=1` 关闭观察记忆（不再有观察/反思行，但消息仍记录）。
- `MASTRACODE_DISABLE_TITLE_GENERATION=1` 关闭标题生成。
- `/prune --keep-memory` 只删非聊天数据。
- 遥测是独立通道：只上报事件类型、OS/版本等，不含提示词、消息内容、文件路径或工具输入；它不是会话记录。[@ref-mastra-code-config-feature-flags]

不落盘或不确定的部分：调试日志、缓存与遥测不在会话表中；推理内容是否以 part 存储取决于模型/适配器，源码把 `observeReasoning` 设为 false（观察器不读取推理），但没有“推理一律不写消息”的规则。此题为 partial。

## 文件与数据库的位置 {#tx-location}

所有会话数据默认放在**应用数据目录**，而不是项目目录：

| 文件 | 内容 |
| --- | --- |
| `mastra.db` | 主 LibSQL/SQLite 数据库：线程、消息、观察记忆、线程状态、工作流、评分子等 |
| `mastra-vectors.db` | 向量索引（与主库分开，避免膨胀） |
| `observability.duckdb` | 追踪/评分等分析库（可用 `MASTRA_OBSERVABILITY_DB_PATH` 覆盖） |
| `settings.json`、`auth.json` | 全局设置与凭据 |
| `mcp-oauth/`、`workspace-trust/`、`locks/`、`profiles/` | 辅助状态 |

目录解析：`MASTRA_APP_DATA_DIR` 优先；否则 macOS `~/Library/Application Support/mastracode`，Windows `%APPDATA%\mastracode`，Linux `$XDG_DATA_HOME/mastracode` 或 `~/.local/share/mastracode`。`MASTRA_DB_PATH` 覆盖主库路径；`MASTRA_DB_URL`/`MASTRA_STORAGE_BACKEND` 可指向远程 LibSQL 或 Postgres。[@ref-mastra-code-config-appdata] [@ref-mastra-code-tx-paths] [@ref-mastra-code-config-storage]

项目作用域不是目录隔离：所有项目共用一份数据库，靠 `resourceId` 分组。resourceId 默认由 git remote URL（规范化后）或文件系统路径哈希生成，可用 `MASTRA_RESOURCE_ID` 或 `database.json` 的 `resourceId` 覆盖。[@ref-mastra-code-config-resource]

文档给出的平台目录与上述一致，并说明凭据与全局设置与数据库同目录。[@ref-mastra-code-doc-transcripts-storage]

## 会话 ID、资源 ID 与父子/分支关系 {#tx-naming}

- **线程 ID** 默认是 `crypto.randomUUID()`（宿主可注入 `idGenerator`）。TUI 的会话显示名是模型生成的标题，不是 ID。[@ref-mastra-code-tx-generate-id] [@ref-mastra-code-tx-titles]
- **资源 ID** 形如 `slug-短哈希`：slug 取 git 仓库名或目录名，短哈希是规范化 git URL 或根路径的 SHA-256 前 12 位；同一仓库的不同 checkout（worktree）通常得到同一资源 ID，除非没有 remote 且路径不同。[@ref-mastra-code-tx-resource-id]
- **分支**：线程元数据中的 `branch` 结构为 `{ state: pending|ready, parentThreadId }`；分支行由 memory 的 `branchThread` 创建，并镜像到控制器存储，使列表与所有权检查可见。[@ref-mastra-code-tx-branch]
- **子代理 fork**：克隆父线程得到新线程，元数据标记 `forkedSubagent: true` 与 `parentThreadId`；线程列表默认过滤 `forkedSubagent`，只有显式要求才包含。[@ref-mastra-code-tx-fork]
- **克隆**：`/clone` 生成新线程行（默认标题 “Cloned Thread” 或用户给定），消息被复制到新线程 ID。[@ref-mastra-code-tx-branch]

恢复入口使用同一线程 ID：`mastracode resume 线程ID` 直接续接；否则重启会恢复该目录最近的线程；`mastracode --new` 新建。[@ref-mastra-code-doc-resume]

## 记录格式、写入方式与压缩 {#tx-format}

默认后端是 LibSQL（本地文件即 SQLite）；也可用远程 LibSQL（Turso）或 Postgres（`/settings` 切换或环境变量）。表是普通关系表，消息 `content` 列是 **JSON 字符串**，由 `JSON.stringify(MastraMessageContentV2)` 写入；线程元数据与观察记忆的数组字段用 `jsonb`/文本 JSON。时间列是时间戳类型。[@ref-mastra-code-tx-message-row] [@ref-mastra-code-tx-memory]

写入不是逐 token 落盘：父流通过防抖保存队列批量保存消息；fork 子代理克隆父线程前会先 `flushMessages()` 把尚未落盘的父消息写入存储，否则克隆会缺少最近一轮。会话关闭时会排空后台记忆工作（`settled()`）再关闭存储。[@ref-mastra-code-agents-fork] [@ref-mastra-code-tx-memory]

没有文件内分片或按会话拆文件；所有线程共享库文件。SQLite 的 WAL 与空闲页回收靠 `/prune vacuum`（仅本地 libsql）；远程 Postgres 只删行不压缩。观察记忆的 observations/reflections 以 JSON 文本存放在同一行，异步缓冲列保存待合并内容。[@ref-mastra-code-tx-om-schema]

## 表结构与最小记录示例 {#tx-schema}

与恢复会话直接相关的核心表：

| 表 | 关键列 |
| --- | --- |
| `mastra_threads` | `id`（主键）、`resourceId`、`title`、`metadata`（jsonb）、`createdAt`、`updatedAt` |
| `mastra_messages` | `id`（主键）、`thread_id`、`content`（text，JSON）、`role`、`type`、`createdAt`、`resourceId` |
| `mastra_resources` | `id`（主键）、`workingMemory`、`metadata`、时间 |
| `mastra_observational_memory` | `id`、`lookupKey`（`resource:...` 或 `thread:...`）、`scope`、`resourceId`、`threadId`、`activeObservations`、`config`、token 计数、观察/反思状态、supersededBy 等 |

以上列名来自 core 的 `TABLE_SCHEMAS` 与观察记忆 schema。[@ref-mastra-code-tx-thread-schema] [@ref-mastra-code-tx-om-schema]

脱敏、最小、**推导**的记录示例（按上表列名构造，不是从真实库导出的字节；省略值为空）：

```json
{
  "mastra_threads": { "id": "thread-abc123", "resourceId": "example-repo-9f1c2d3e4a5b", "title": "Fix flaky test", "metadata": null },
  "mastra_messages": {
    "id": "msg-001",
    "thread_id": "thread-abc123",
    "role": "assistant",
    "type": "text",
    "content": "{\"format\":2,\"parts\":[{\"type\":\"text\",\"text\":\"Running the test suite.\"}]}"
  }
}
```

消息 part 类型包含 `text`、工具调用（`tool-invocation`，带 state/result/isError/approval）、`reasoning`、`source-url`/`source-document`、`file`、`custom`、`step-start` 等；完整 part 联合类型见源码。schema 缺口：没有官方文档说明列级约束或升级版本号；`format: 2` 是文件里唯一的格式标识，没有版本迁移函数可引用。[@ref-mastra-code-tx-message-parts]

## 创建、追加、刷盘、恢复、分支与交接 {#tx-lifecycle}

- **创建**：线程行在首条消息创建或 `/new` 时产生；`mastracode --new` 跳过恢复。会话未绑定线程前，hook 的 session_id 是占位 `session-init`，绑定后变为线程 ID。
- **追加**：消息随轮次写入，工具调用与结果作为 parts 更新到对应消息；观察记忆在阈值触发时后台写入。
- **刷盘**：防抖保存队列；关闭/克隆前显式 flush；退出时等待记忆 `settled()`。[@ref-mastra-code-agents-fork]
- **恢复**：`mastracode resume 线程ID`、默认恢复最近线程、headless `--continue`/`--thread`。恢复读取线程行与消息，观察记忆按 `lookupKey` 复用。[@ref-mastra-code-tx-thread-store] [@ref-mastra-code-doc-resume]
- **分支/克隆**：`branchThread` 在指定消息处复制历史并记录 `parentThreadId`；`cloneThread` 复制整个线程。[@ref-mastra-code-tx-branch]
- **交给子代理**：fork 子代理克隆父线程并在新线程 ID 上运行，结束后父线程继续；非 fork 子代理不写父线程，只把结果作为工具输出回到父消息。[@ref-mastra-code-tx-fork]
- **压缩后延续**：Mastra Code 不压缩对话；观察记忆提供跨轮上下文，观察器/反思器按 token 阈值运行，记录在独立表中，消息本身不被摘要替换。[@ref-mastra-code-doc-om] [@ref-mastra-code-tx-memory]

## 数据库与文件的分工、恢复所需文件 {#tx-database}

- 正文（线程、消息、观察记忆）在数据库；向量索引在独立 `mastra-vectors.db`；追踪在 `observability.duckdb`；凭据与设置为 JSON。数据库保存正文，不是只存元数据。
- 恢复会话**必须**的主库行：`mastra_threads` 行与 `mastra_messages` 行；观察记忆行缺失会导致上下文变薄但会话仍可读；向量索引缺失只影响语义检索。[@ref-mastra-code-tx-tables]
- 远程后端（Turso/Postgres）没有本地文件；备份语义转为数据库导出，`prune --vacuum` 不适用。[@ref-mastra-code-config-storage]
- 能否重建：没有发现“从消息重建向量/观察记忆”的官方命令；观察记忆与向量是后台生成的派生数据，理论上可重新生成，但源码未暴露重建入口。此题为 partial。[@ref-mastra-code-tx-paths]

## 归档、导出与可移植性 {#tx-archive}

没有原生归档开关：命令清单里只有 `/prune` 与 `mastracode prune`，没有 export/import。最接近“归档”的做法是关闭所有会话后复制主库文件（以及可选的向量库、`auth.json` 以保留登录）。[@ref-mastra-code-tx-prune] [@ref-mastra-code-doc-transcripts-storage]

限制：

- 复制必须在没有写入者时进行；否则 WAL 中未 checkpoint 的内容可能缺失。源码的 `prune` 用锁保证独占，但没有为“复制备份”提供锁。
- 机器可移植性：数据库文件本身可移动，但线程归属依赖 `resourceId`。把仓库移到新路径且没有 git remote 时，resourceId 变化，旧线程不会再被该目录列出。可用 `MASTRA_RESOURCE_ID` 或 `database.json` 固定。[@ref-mastra-code-tx-resource-id] [@ref-mastra-code-tx-paths]
- 观察记忆、分支与 fork 的父子关系都在库内，随库一起移动；丢失主库即丢失这些关系。
- 信息完整性：消息 part 中的附件/文件引用指向工作区路径，跨机器恢复后这些路径可能不存在；源码没有附件拷贝机制。

## 清理、保留与手动删除风险 {#tx-cleanup}

官方清理机制：

- `/prune`：按保留策略删行；`/prune vacuum` 之后压缩本地文件；`/prune keep-memory` 保留聊天历史。运行完会关闭会话，因为维护需要独占数据库。
- `mastracode prune [--vacuum] [--keep-memory]`：同一套维护的非交互入口，会在启动前加载项目 `.env`，并以 `maintenance.lock` 与 session pid 文件互斥：任何会话打开时拒绝运行，反之会话启动会等锁。[@ref-mastra-code-tx-prune] [@ref-mastra-code-tx-maintenance-lock]

默认保留期：消息与线程 90 天，spans/logs 14 天，评分与工作流快照 30 天；未列出的表永久保留。[@ref-mastra-code-tx-retention]

`--vacuum` 只对本地 libsql 生效，且对带 `libsql_vector_idx` 的库会跳过压缩（避免损坏向量元数据表）；远程 libsql/Postgres 只删行。锁位于应用数据目录，不随数据库位置走；共享 `MASTRA_DB_PATH` 但不同 `MASTRA_APP_DATA_DIR` 的会话互相看不见，必须自行全部关闭。[@ref-mastra-code-tx-maintenance-lock]

手动删除文件的风险：直接删 `mastra.db` 会丢失全部线程、观察记忆与分支；单独删 WAL/SHM 可能损坏库；删 `mastra-vectors.db` 只影响检索；删 `auth.json` 丢登录但不清会话；源码没有“删除单个线程”的命令入口（`deleteThread` 是内部 API，TUI 未暴露删除命令）。缺少证据不等于安全：上述结论仅覆盖本提交可见的写入者（主进程、prune）。[@ref-mastra-code-tx-prune]

## 诊断：读取记录、检查状态与排错 {#tx-diagnostics}

- **列出与定位线程**：`/threads`（别名 `/resume`）列出当前项目线程；`/thread` 显示当前线程信息；`/name` 重命名；`/clone` 复制；`/context` 显示上下文审计。`mastracode resume 线程ID` 直接续接。[@ref-mastra-code-doc-resume]
- **直接读库**：SQLite 可用 `sqlite3` 打开主库（文档示例也安装 sqlite3），查询 `mastra_threads`、`mastra_messages` 的 id/title/时间；消息正文是 JSON 字符串，需要二次解析。远程后端则用对应客户端。[@ref-mastra-code-tx-thread-schema]
- **检查写入者**：`prune` 失败通常意味着仍有会话持有锁或 pid 文件；按锁文件与 session 目录排查。维护锁定位于应用数据目录的 `locks/`。[@ref-mastra-code-tx-prune]
- **完整性**：没有官方的完整性检查命令或 schema 版本校验入口；`VACUUM INTO` 前的磁盘空间检查是唯一相关的保护。此题为 partial。[@ref-mastra-code-tx-thread-schema]
- **备份/恢复排错**：恢复后看不到线程，先核对 resourceId（git URL/路径/环境变量）与库路径是否指向同一文件；再确认后端（本地 libsql/远程/Postgres）是否一致。[@ref-mastra-code-tx-thread-store]
