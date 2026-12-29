---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-configuration-v1
harness_id: letta-code
topic: configuration
title: Letta Code 的配置机制：全局与项目设置、权限规则合并、信任门与环境变量
sections:
  - section_id: config-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-paths
      - ref-letta-code-config-persist
      - ref-letta-code-docs-cli-env
  - section_id: config-sources
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-local-project
      - ref-letta-code-config-paths
      - ref-letta-code-config-permission-sources
      - ref-letta-code-config-persist
      - ref-letta-code-config-policy-command
      - ref-letta-code-config-policy-file
      - ref-letta-code-config-project-load
      - ref-letta-code-config-project-paths
  - section_id: config-overrides
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-defaults
      - ref-letta-code-config-local-project
      - ref-letta-code-config-permission-merge
      - ref-letta-code-config-persist
      - ref-letta-code-config-project-load
      - ref-letta-code-docs-permissions-rules
  - section_id: config-runtime
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-local-project
      - ref-letta-code-docs-cli-backend
      - ref-letta-code-docs-cli-env
  - section_id: config-trust
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-permission-sources
      - ref-letta-code-config-policy-command
      - ref-letta-code-config-policy-file
      - ref-letta-code-config-trust
      - ref-letta-code-docs-permissions-modes
  - section_id: config-defaults
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-defaults
      - ref-letta-code-docs-permissions-modes
  - section_id: config-migration
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-defaults
      - ref-letta-code-config-paths
      - ref-letta-code-docs-cli-backend
  - section_id: config-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-permission-merge
      - ref-letta-code-config-persist
      - ref-letta-code-config-project-load
      - ref-letta-code-docs-cli-backend
questions:
  - question_id: config.sources
    answers:
      - surface_ids:
          - cli
        section_id: config-sources
        status: answered
        source_refs:
          - ref-letta-code-config-paths
          - ref-letta-code-config-project-paths
          - ref-letta-code-config-permission-sources
          - ref-letta-code-config-policy-file
          - ref-letta-code-config-policy-command
  - question_id: config.overrides
    answers:
      - surface_ids:
          - cli
        section_id: config-overrides
        status: answered
        source_refs:
          - ref-letta-code-config-project-load
          - ref-letta-code-config-local-project
          - ref-letta-code-config-permission-merge
          - ref-letta-code-config-persist
  - question_id: config.runtime
    answers:
      - surface_ids:
          - cli
        section_id: config-runtime
        status: partial
        source_refs:
          - ref-letta-code-docs-cli-env
          - ref-letta-code-docs-cli-backend
  - question_id: config.trust
    answers:
      - surface_ids:
          - cli
        section_id: config-trust
        status: answered
        source_refs:
          - ref-letta-code-config-trust
          - ref-letta-code-config-policy-file
          - ref-letta-code-config-permission-sources
  - question_id: config.defaults
    answers:
      - surface_ids:
          - cli
        section_id: config-defaults
        status: answered
        source_refs:
          - ref-letta-code-config-defaults
  - question_id: config.migration
    answers:
      - surface_ids:
          - cli
        section_id: config-migration
        status: partial
        source_refs:
          - ref-letta-code-config-paths
          - ref-letta-code-config-defaults
          - ref-letta-code-docs-cli-backend
  - question_id: config.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: config-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-config-project-load
          - ref-letta-code-config-permission-merge
          - ref-letta-code-config-persist
          - ref-letta-code-docs-cli-backend
---

## 固定来源与配置分层总览 {#config-scope}

本章依据仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 的设置与权限模块，以及官方 CLI 参数页中的环境变量表 [@ref-letta-code-docs-cli-env]。Letta Code 的配置不是一个单一文件，而是“用户设置 + 项目设置 + 项目本地设置 + 组织策略 + 环境变量”的组合，不同消费者读取不同键 [@ref-letta-code-config-paths]。

配置文件是 JSON，不是 TOML/YAML；设置写入使用 2 空格缩进、目录权限 0700、文件权限 0600 [@ref-letta-code-config-persist]。

## 全局、用户、项目、组织与策略入口 {#config-sources}

| 入口 | 路径 | 说明 |
|---|---|---|
| 全局状态目录 | `$LETTA_CONFIG_DIR`（绝对路径）否则 `$HOME/.letta` | 所有全局文件的根 [@ref-letta-code-config-paths] |
| 全局设置 | `全局状态目录/settings.json` | agent、权限、hooks、env、实验开关等 |
| 全局状态旧变量 | `$LETTA_HOME` | 仅当未设置 `LETTA_CONFIG_DIR` 时生效 [@ref-letta-code-config-paths] |
| 旧版用户设置 | `$XDG_CONFIG_HOME/letta/settings.json` 或 `$HOME/.config/letta/settings.json` | 仅在未设置 `LETTA_CONFIG_DIR` 时作为权限规则的旧来源 [@ref-letta-code-config-permission-sources] |
| 项目设置 | `项目根/.letta/settings.json` | 类型化字段只有 hooks 与 windowTitle，但权限加载器会直接读原始 JSON 的 permissions [@ref-letta-code-config-project-load] |
| 项目本地设置 | `项目根/.letta/settings.local.json` | 保存 lastAgent、lastSession、permissions、hooks、windowTitle 等本机偏好 [@ref-letta-code-config-local-project] |
| 本地后端存储 | `$LETTA_LOCAL_BACKEND_DIR` 否则 `全局状态目录/lc-local-backend` | 会话、provider、MemFS [@ref-letta-code-config-paths] |
| 组织文件策略 | `全局状态目录/policy/file-policy.json` | 禁止访问的路径 [@ref-letta-code-config-policy-file] |
| 组织命令策略 | `全局状态目录/policy/command-policy.json` | 禁止执行的命令；旧位置为 `全局状态目录/command-policy.json` [@ref-letta-code-config-policy-command] |

“工作目录就是 home”是特殊情况：此时项目设置路径与全局设置路径相同，`projectSettingsPath` 会返回空，避免把项目设置写到全局文件；`LETTA_CONFIG_DIR` 与 home 同时存在时，home 作为工作目录会隔离项目配置 [@ref-letta-code-config-project-paths]。

配置写入方按字段管理自己的键：`persistSettings` 只把“脏键”写回，未变更的键保持磁盘原值，并从磁盘删除过期键 [@ref-letta-code-config-persist]。

## 作用域选择与合并规则 {#config-overrides}

不同键的合并规则不同，不能用同一套“深合并”假设：

- **hooks**：三个作用域的 matcher 数组按“项目本地 → 项目 → 全局”拼接，不做同 matcher 覆盖；`disabled` 的优先级另算（全局 false 直接放行，全局 true 禁用，否则项目 true 禁用，否则本地 true 禁用） [@ref-letta-code-config-project-load]。
- **permissions**：读取顺序为“旧用户设置 → 规范用户设置 → 项目 → 本地”；每个文件的 `permissions.allow/deny/ask/alwaysAsk/additionalDirectories` 逐条并集，`mode` 后读者覆盖先读者（本地最后，故本地模式生效） [@ref-letta-code-config-permission-merge]。
- **项目设置类型化字段**：`loadProjectSettings` 只取 `hooks` 与 `windowTitle`，其他键被忽略（权限例外，由权限加载器独立读取） [@ref-letta-code-config-project-load]。
- **项目本地设置**：字段集合更大，包含 permissions、profiles、reflection 系列与 lastAgent/lastSession；读取同样要求工作区信任 [@ref-letta-code-config-local-project]。
- **globals vs local 的“类型化 Settings”**：全局 settings 的字段在 `Settings` 接口中定义，`agents[]` 条目承载每个智能体的 MCP 与 toolset 偏好；数组按 agentId 匹配，不做跨条目合并。

删除语义：设置对象中不存在的已管理键会在写盘时从磁盘删除；`OBSOLETE_SETTINGS_KEYS` 中的五个键每次写盘都会无条件删除 [@ref-letta-code-config-defaults][@ref-letta-code-config-persist]。

一个易错点：文档给出的项目权限示例写在 `.letta/settings.json`，它之所以生效，是因为权限加载器读取原始 JSON 而不是 `ProjectSettings` 类型；不要把“类型化项目设置只有两个字段”误解为项目权限无效 [@ref-letta-code-docs-permissions-rules]。

## 环境变量、CLI 参数与 profile 的介入时机 {#config-runtime}

- 环境变量在建进程时读取，决定目录与凭据：`LETTA_CONFIG_DIR`（绝对路径）、`LETTA_HOME`（旧）、`LETTA_LOCAL_BACKEND_DIR`、`LETTA_API_KEY`、`LETTA_BASE_URL`、`LETTA_DEBUG`、`LETTA_PACKAGE_MANAGER`、`DISABLE_AUTOUPDATER` [@ref-letta-code-docs-cli-env]。
- CLI 参数覆盖单次调用：`--backend cloud|local` 只覆盖本次调用的后端选择，持久默认值由 `letta backend` 读写；旧名 `api` 仍被接受 [@ref-letta-code-docs-cli-backend]。
- `settings.env` 不是通用环境注入：它主要承载 `LETTA_API_KEY` 与 `LETTA_BASE_URL`，代码在需要这两个值时优先用进程环境，缺省再读设置 [@ref-letta-code-docs-cli-env]。
- profile 在本产品不是“配置档案”，而是命名智能体别名：`profiles` 映射名字到 agentId，属于项目本地设置的字段 [@ref-letta-code-config-local-project]。因此用 profile 切换的是智能体，不是设置层。

`config.runtime` 记为 `partial`：环境变量与 CLI 参数的优先级有文档，但“参数 → 设置 → 默认值”对每个键的完整优先级表没有第一方文档；不同键由不同模块各自实现。

## 项目信任、组织策略与权限限制 {#config-trust}

信任模型：

1. 用户设置里的 `trustedWorkspaces` 保存绝对路径列表；
2. 判定从当前工作目录向上找到含 `.git` 的目录；
3. 该目录在列表中才算信任；未信任时项目与项目本地的 hooks、permissions 被剥离 [@ref-letta-code-config-trust]。

`projectView` 会无条件删除 `trustedWorkspaces` 字段，未信任时再删除 `hooks` 与 `permissions`，保证项目文件不能自我授权 [@ref-letta-code-config-trust]。

权限加载器对未信任工作区直接不读项目/本地文件；对已信任工作区还会检查 `allowedProjectSettingsPath`，若路径被组织策略阻止则跳过 [@ref-letta-code-config-permission-sources]。

组织策略高于信任：`policy/file-policy.json` 列出禁止访问的路径，`policy/command-policy.json` 列出禁止执行的命令（命令会被小写化、空白归一后校验字符集）。它们位于全局状态目录，项目无法覆盖 [@ref-letta-code-config-policy-file][@ref-letta-code-config-policy-command]。

工具级权限另有四种模式（`unrestricted`、`standard`、`acceptEdits`、`strict`）；`--tools` 是“从上下文移除工具”而非权限门 [@ref-letta-code-docs-permissions-modes]。

## 默认值与功能开关 {#config-defaults}

`DEFAULT_SETTINGS` 给出了可观察的默认行为 [@ref-letta-code-config-defaults]：

| 键 | 默认值 |
|---|---|
| `lastAgent` | `null` |
| `tokenStreaming` | `false` |
| `sessionContextEnabled` | `true` |
| `autoConversationTitles` | `false` |
| `autoSwapOnQuotaLimit` | `true` |
| `includeWorktreeTool` | `true` |
| `recentModels` | 空数组 |
| `memoryReminderInterval` | `25` |
| `reflectionTrigger` | `step-count` |
| `reflectionStepCount` | `25` |
| `reflectionMerge` | `auto` |
| `reflectionMergeInstructions` | 空串 |

权限模式默认由 CLI 决定：默认交互模式为 `unrestricted`，`standard` 需要显式切换；文档还记录 `strict` 不在 Shift+Tab 循环内，旧值 `default`/`bypassPermissions` 分别映射到 `standard`/`unrestricted` [@ref-letta-code-docs-permissions-modes]。

功能开关：`experiments` 映射实验名到布尔；`LETTA_MOD_CAPABILITY_PROFILE=providers-only` 是另一个进程级收窄开关（见插件章）。平台差异未在固定来源中系统列出。

## 迁移、弃用与旧格式兼容 {#config-migration}

已确认的迁移规则：

- 旧设置键删除：`reflectionBehavior`、`enableSleeptime`、`pinnedAgents`、`pinnedAgentsByServer`、`pinnedConversationsByServer` 每次写盘被清除 [@ref-letta-code-config-defaults]。
- 后端旧名：`api` 仍被接受，等同于按云后端运行 [@ref-letta-code-docs-cli-backend]。
- 目录旧名：`LETTA_HOME` 作为全局状态目录的旧变量保留；`LETTA_EXTENSIONS_DIR` 与 `~/.letta/extensions` 作为 Mods 旧位置保留（见插件章）。
- 旧 XDG 用户设置：`$XDG_CONFIG_HOME/letta/settings.json` 只在没有 `LETTA_CONFIG_DIR` 时作为权限来源，与规范路径合并 [@ref-letta-code-config-paths]。
- 会话转录迁移：本地后端发现无版本 `messages.jsonl` 时会拒绝启动并要求运行 `letta local-backend migrate-transcripts`（见本地 Transcript 章）。

未知项：设置文件没有顶层版本号或迁移表；配置键的弃用只靠“删除旧键 + 旧名别名”实现，没有通用迁移框架。`config.migration` 记为 `partial`。

## 诊断：查看生效来源与排除“写了不生效” {#config-diagnostics}

- 权限规则：`loadPermissions` 对无法解析的文件抛出带路径的错误（`Failed to parse permissions in path`），并对每个来源计算 sha256、安装文件 watcher；改文件后无需重启，下一次读取即生效 [@ref-letta-code-config-permission-merge]。
- 项目设置：`loadProjectSettings` 解析失败会打印 `Error loading project settings, using defaults` 并回退空对象，属于“文件存在但被忽略”的典型症状 [@ref-letta-code-config-project-load]。
- 写盘：`persistSettings` 只写脏键，并且会把磁盘上已存在的旧键合并保留；若发现某键写了又消失，先检查是否在 `OBSOLETE_SETTINGS_KEYS` 中 [@ref-letta-code-config-persist]。
- 后端选择：`letta backend` 显示保存的默认值，`--backend` 只影响本次调用 [@ref-letta-code-docs-cli-backend]。

缺口：没有 `letta config show` 一类“打印合并后配置与来源”的命令；固定来源未定义设置文件的 schema 校验子命令。`config.diagnostics` 记为 `partial`。
