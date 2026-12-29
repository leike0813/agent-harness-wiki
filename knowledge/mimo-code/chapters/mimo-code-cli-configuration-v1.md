---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-configuration-v1
harness_id: mimo-code
topic: configuration
title: "MiMo Code CLI 的配置机制：来源、优先级、运行时覆盖与诊断"
sections:
  - section_id: config-sources
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-paths, ref-mimo-code-config-global, ref-mimo-code-config-load-dirs, ref-mimo-code-config-managed-dir]
  - section_id: config-overrides
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-merge, ref-mimo-code-config-load, ref-mimo-code-config-load-dirs]
  - section_id: config-runtime
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-flags, ref-mimo-code-config-content, ref-mimo-code-config-paths]
  - section_id: config-trust
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-load, ref-mimo-code-config-managed-dir, ref-mimo-code-config-managed-plist]
  - section_id: config-defaults
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-global, ref-mimo-code-agents-builtin]
  - section_id: config-migration
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-migration, ref-mimo-code-config-global]
  - section_id: config-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-debug, ref-mimo-code-config-flags, ref-mimo-code-config-paths]
questions:
  - question_id: config.sources
    answers:
      - surface_ids: [cli]
        section_id: config-sources
        status: answered
        source_refs: [ref-mimo-code-config-paths, ref-mimo-code-config-global, ref-mimo-code-config-load-dirs, ref-mimo-code-config-managed-dir]
  - question_id: config.overrides
    answers:
      - surface_ids: [cli]
        section_id: config-overrides
        status: answered
        source_refs: [ref-mimo-code-config-merge, ref-mimo-code-config-load, ref-mimo-code-config-load-dirs]
  - question_id: config.runtime
    answers:
      - surface_ids: [cli]
        section_id: config-runtime
        status: answered
        source_refs: [ref-mimo-code-config-flags, ref-mimo-code-config-content, ref-mimo-code-config-paths]
  - question_id: config.trust
    answers:
      - surface_ids: [cli]
        section_id: config-trust
        status: answered
        source_refs: [ref-mimo-code-config-load, ref-mimo-code-config-managed-dir, ref-mimo-code-config-managed-plist]
  - question_id: config.defaults
    answers:
      - surface_ids: [cli]
        section_id: config-defaults
        status: partial
        source_refs: [ref-mimo-code-config-global, ref-mimo-code-agents-builtin]
  - question_id: config.migration
    answers:
      - surface_ids: [cli]
        section_id: config-migration
        status: partial
        source_refs: [ref-mimo-code-config-migration, ref-mimo-code-config-global]
  - question_id: config.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: config-diagnostics
        status: answered
        source_refs: [ref-mimo-code-config-debug, ref-mimo-code-config-flags]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/config/`、`packages/cli/src/flag/flag.ts`、`packages/cli/src/cli/cmd/debug/config.ts` 与 README 的 Configuration 章节。配置模型是 OpenCode 的多层 JSONC 合并加上 MiMoCode 自己的 XDG 路径与 `MIMOCODE_*` 环境变量；结论均为源码级，不声明与某个 npm 版本一一对应。

## 配置来源与路径 {#config-sources}

MiMoCode 把配置分成四类路径，均由 `resolveMimocodeHome` 决定：若 `MIMOCODE_HOME` 是绝对路径，则取其下的 `config`、`data`、`state`、`cache` 四个子目录；否则走 XDG：config `~/.config/mimocode`、data `~/.local/share/mimocode`、state `~/.local/state/mimocode`、cache `~/.cache/mimocode`。Windows 下 XDG 回落到 `%LOCALAPPDATA%` 一类目录 [@ref-mimo-code-config-global]。

| 来源 | 路径 | 加载方式 |
| --- | --- | --- |
| 全局配置 | `~/.config/mimocode/mimocode.jsonc`、`mimocode.json`、`config.json` | 三个文件依次 `mergeDeep`；`config.json` 最早、`mimocode.jsonc` 最晚 |
| 项目配置 | 当前目录向上到 worktree 的 `.mimocode/mimocode.jsonc`、`.json` | `ConfigPaths.files` 的结果反转后加载，靠近项目的文件后加载 |
| 配置目录 | 每个 `.mimocode` 目录 | 除主文件外还加载 `agent/`、`command/`、`plugin/`、`skills/` 等子目录 |
| 额外目录 | `MIMOCODE_CONFIG_DIR` | 作为 `.mimocode` 风格目录追加到目录集合 |
| 自定义文件 | `MIMOCODE_CONFIG` | 指定单个文件，加载在全局之后、项目之前 |
| 远程/组织 | models.dev 之外无固定远程配置 | 账号激活组织时从账号服务拉取 `/api/config` 并作为 global 合并 |
| 托管配置 | Linux `/etc/opencode`、macOS `/Library/Application Support/opencode`、Windows `%ProgramData%\opencode` | 目录内 `mimocode.json`/`.jsonc` 作为 global 合并 [@ref-mimo-code-config-managed-dir] |
| macOS MDM | `ai.opencode.managed` plist | 最后应用，覆盖前面所有来源 |

`MIMOCODE_CONFIG_DIR` 指向的目录也会被当作 `.mimocode` 目录，因此其中的 `mimocode.json(c)`、agent、command、plugin、skills 都能被发现 [@ref-mimo-code-config-paths]。`MIMOCODE_DISABLE_PROJECT_CONFIG=true` 会同时关闭项目主配置、项目 `.mimocode` 目录、项目指令文件与项目命令 [@ref-mimo-code-config-load-dirs]。

## 合并与优先级 {#config-overrides}

- 基础规则是 `mergeDeep`：对象递归合并，标量后值覆盖，数组整体替换；唯一例外是 `instructions`，它会去重后拼接而不是替换 [@ref-mimo-code-config-merge]。
- 顺序：全局（`config.json` → `mimocode.json` → `mimocode.jsonc`）→ `MIMOCODE_CONFIG` → 项目文件（由远到近）→ 配置目录（每个目录内 `mimocode.json` 再 `mimocode.jsonc`）→ `MIMOCODE_CONFIG_CONTENT` → 账号/组织配置 → 托管目录 → macOS MDM。后加载者胜出 [@ref-mimo-code-config-load]。
- 目录型来源的优先级还包含子目录合并：Claude 命令先加载，`.mimocode` 命令后加载从而覆盖同名；agent 的 Markdown 先合并，JSON 中的 `agent` 对象再逐字段覆盖；`disable: true` 可删除已有 agent [@ref-mimo-code-config-load-dirs]。
- 合并后的 `plugin_origins` 与 `mcp_origins` 保留声明文件与作用域，用于后续“按来源决定行为”，不写回用户文件。
- `permission` 对象按规则合并，`"*"` 等通配规则按匹配顺序求值；`--dangerously-skip-permissions` 的 allow-all 被放在用户规则之下，因此显式 `deny` 仍然生效。

没有“删除键”的特殊标记：把字段设为 `null` 会被当作普通值覆盖，通常不等于删除；要清除某个对象字段，需在更高优先级文件里重写整个对象或使用相应 `disable` 字段。

## 运行时覆盖：环境变量与命令行 {#config-runtime}

环境变量主要影响“路径、开关与注入内容”，而不是单个配置字段 [@ref-mimo-code-config-flags]：

| 变量 | 作用 |
| --- | --- |
| `MIMOCODE_HOME` | 改四个 XDG 根；必须是绝对路径 |
| `MIMOCODE_CONFIG_DIR` | 追加一个 `.mimocode` 风格配置目录 |
| `MIMOCODE_CONFIG` | 指定单个配置文件，插在全局与项目之间 |
| `MIMOCODE_CONFIG_CONTENT` | 直接把一段 JSON/JSONC 作为 local 配置合并，优先级高于项目文件 |
| `MIMOCODE_DISABLE_PROJECT_CONFIG` | 关闭全部项目级来源 |
| `MIMOCODE_TUI_CONFIG` | 单独指定 TUI 配置路径 |
| `MIMOCODE_PERMISSION` | JSON 权限规则，合并到最终权限 |
| `MIMOCODE_DANGEROUSLY_SKIP_PERMISSIONS` | 注入 allow-all 基底（仍低于显式 deny） |

`MIMOCODE_CONFIG_CONTENT` 在项目目录加载后作为 local 合入，源码把它当作与当前目录同源，因此相对路径与 `{file:...}` 以当前目录为基准 [@ref-mimo-code-config-content] [@ref-mimo-code-config-paths]。命令行参数（如 `mimo run --model`、`--agent`、`--dangerously-skip-permissions`）通常在单个会话/进程内覆盖配置，不写回文件；`mimo debug config` 展示的是文件与环境合并后的结果，不包含某次 CLI 调用的临时覆盖。Profile 机制在固定来源中未发现：只有全局/项目/环境变量/托管层，没有命名 profile 文件。

## 信任、托管与权限边界 {#config-trust}

- **项目信任**：MiMoCode 没有“信任此项目”的交互式状态机；项目配置默认加载，唯一总开关是 `MIMOCODE_DISABLE_PROJECT_CONFIG` [@ref-mimo-code-config-load]。因此打开一个不受信任仓库时，应使用该变量或 `MIMOCODE_DISABLE_PROJECT_CONFIG` 的等价运行方式，而不是依赖首次运行提示。
- **组织/托管**：Linux `/etc/opencode`、macOS `/Library/Application Support/opencode`、Windows `%ProgramData%\opencode` 下的 `mimocode.json(c)` 以 global 身份合并；macOS MDM 的 `ai.opencode.managed` plist 最后应用，且会剥离 `Payload*` 元数据 [@ref-mimo-code-config-managed-dir] [@ref-mimo-code-config-managed-plist]。
- **权限**：配置本身不能扩权到文件系统之外；`permission` 规则、agent 的 `hardPermission` 与工具内 `ctx.ask` 共同决定实际动作。项目配置可以写 `permission`，但 plan 的硬规则、显式 deny 与 `external_directory` 默认 ask 仍会拦截。
- **凭据**：`auth.json` 与 `mcp-auth.json` 在数据目录，权限依赖文件系统；配置中的明文 `apiKey` 没有加密。

托管层优先级最高意味着组织可以强制覆盖用户设置；固定来源没有提供“托管配置是否已生效”的专用命令，只能通过 `debug config` 的输出与文件路径判断。

## 默认值与开关 {#config-defaults}

- 首次运行且不存在任何全局配置时，会在 `~/.config/mimocode/mimocode.jsonc` 写入只含 `$schema` 的起始文件 [@ref-mimo-code-config-global]。
- `$schema` 缺省或等于旧 `https://opencode.ai/config.json` 时，加载器会把它改成 `https://mimo.xiaomi.com/mimocode/config.json` 并写回文件（仅磁盘上的可写配置）[@ref-mimo-code-config-global]。
- 默认权限：`"*": "allow"`、`doom_loop: ask`、`external_directory: "*": ask`（技能目录与截断目录白名单）、`read` 对 `.env` 类文件 ask；build/plan 再各自追加规则 [@ref-mimo-code-agents-builtin]。
- 默认模型/上下文：模型目录来自 models.dev；未知模型的 `limit.context` 回落到硬编码默认并告警，`limit.output` 回落到 `DEFAULT_OUTPUT_TOKEN_LIMIT`。
- 平台差异：路径解析按 XDG/Windows/macOS 分支；macOS 额外读 MDM，Windows 无托管 plist。

固定来源没有一份“所有默认值”的集中表；本节只覆盖能从源码直接读到的启动默认与权限默认，其他字段（压缩、记忆、工作流）的默认值分散在各模块，未逐一审计，因此标为 partial。

## 迁移与弃用 {#config-migration}

- 旧 TOML `~/.config/mimocode/config`：存在时导入，`provider` + `model` 合成为顶层 `model`，其余字段并入结果，写回 `config.json` 后删除旧文件 [@ref-mimo-code-config-migration]。
- `$schema` 迁移：旧 OpenCode schema URL 会被就地替换为 MiMoCode schema URL [@ref-mimo-code-config-global]。
- 弃用字段：`mode` 顶层字段被 `agent` 替代；`compaction.prune` 被移除并告警忽略；agent 的 `tools` 与 `maxSteps` 会被归一化为 `permission` 与 `steps`；`task_archive_days` 的旧别名标注“v9 移除”。这些转换在加载时发生，不会重写用户文件（除上述 schema 与 TOML 两种情况）。
- 存储层另有 JSON → SQLite 迁移（`mimo db migrate`），不属于配置合并；它会把旧 `data/storage` 下的 JSON 导入 `mimocode.db`。

固定来源没有通用的“配置版本号”或回滚机制；迁移是加载时的一次性 best-effort，失败时可能保留旧文件或忽略错误，因此升级前应备份配置目录。该问题标为 partial。

## 诊断与实际生效来源 {#config-diagnostics}

- `mimo debug config`：输出 `Config.get()` 的最终 JSON，包含合并后的全部字段与派生的 `plugin_origins`/`mcp_origins`，是判断“文件已写但没生效”的第一入口 [@ref-mimo-code-config-debug]。
- 路径确认：`mimo debug paths` 打印 data/config/cache/state 四个根，可直接核对 `MIMOCODE_HOME` 或 XDG 是否按预期生效（`debug paths` 与 `debug config` 同属 debug 命令组）。
- 重载：TUI worker 的 `reload()` 调用 `Config.invalidate(true)`；写/编辑 `.mimocode/tools`、`.mimocode/skills` 等扩展路径会触发工具注册表 reload。普通配置修改通常需要新进程或 TUI 重载；模型缓存刷新另有 `mimo models --refresh`。
- 环境覆盖排查：`MIMOCODE_CONFIG_CONTENT` 与 `MIMOCODE_PERMISSION` 不会出现在文件里，但会体现在 `debug config` 的结果；若输出与文件不符，先检查这些变量与 `MIMOCODE_CONFIG` [@ref-mimo-code-config-flags]。
- 来源顺序排查：若项目值被覆盖，按“全局 → 自定义文件 → 项目 → 配置目录 → 环境内容 → 账号 → 托管 → MDM”的顺序回溯；`plugin_origins`/`mcp_origins` 能指出具体文件 [@ref-mimo-code-config-paths]。

固定来源没有 `config validate` 子命令；语法错误由加载器抛出或记录日志，`debug config` 在错误时可能只显示部分结果。建议先用编辑器 JSON Schema 校验，再以 `debug config` 确认合并。
