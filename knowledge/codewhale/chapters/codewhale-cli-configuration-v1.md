---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-configuration-v1
harness_id: codewhale
topic: configuration
title: "Codewhale CLI 的配置机制：来源、覆盖、运行时、信任、默认值、迁移与诊断"
sections:
  - section_id: config-sources
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-where, ref-codewhale-config-overlay, ref-codewhale-config-settings, ref-codewhale-config-managed]
  - section_id: config-overrides
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-overlay, ref-codewhale-config-profiles, ref-codewhale-config-managed]
  - section_id: config-runtime
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-where, ref-codewhale-config-env, ref-codewhale-config-profiles]
  - section_id: config-trust
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-trust, ref-codewhale-config-managed, ref-codewhale-config-overlay]
  - section_id: config-defaults
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-features, ref-codewhale-config-settings]
  - section_id: config-migration
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-migration, ref-codewhale-config-where, ref-codewhale-config-managed]
  - section_id: config-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-config-diagnostics, ref-codewhale-config-where, ref-codewhale-config-managed]
questions:
  - question_id: config.sources
    answers:
      - surface_ids: [cli]
        section_id: config-sources
        status: answered
        source_refs: [ref-codewhale-config-where, ref-codewhale-config-overlay, ref-codewhale-config-settings]
  - question_id: config.overrides
    answers:
      - surface_ids: [cli]
        section_id: config-overrides
        status: partial
        source_refs: [ref-codewhale-config-overlay, ref-codewhale-config-profiles, ref-codewhale-config-managed]
  - question_id: config.runtime
    answers:
      - surface_ids: [cli]
        section_id: config-runtime
        status: answered
        source_refs: [ref-codewhale-config-where, ref-codewhale-config-env, ref-codewhale-config-profiles]
  - question_id: config.trust
    answers:
      - surface_ids: [cli]
        section_id: config-trust
        status: answered
        source_refs: [ref-codewhale-config-trust, ref-codewhale-config-managed, ref-codewhale-config-overlay]
  - question_id: config.defaults
    answers:
      - surface_ids: [cli]
        section_id: config-defaults
        status: answered
        source_refs: [ref-codewhale-config-features, ref-codewhale-config-settings]
  - question_id: config.migration
    answers:
      - surface_ids: [cli]
        section_id: config-migration
        status: answered
        source_refs: [ref-codewhale-config-migration, ref-codewhale-config-where, ref-codewhale-config-managed]
  - question_id: config.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: config-diagnostics
        status: answered
        source_refs: [ref-codewhale-config-diagnostics, ref-codewhale-config-where, ref-codewhale-config-managed]
---

本章固定来源是 commit `431c4c6` 上的 `docs/CONFIGURATION.md` 与 `docs/ARCHITECTURE.md`。来源描述源码时点，不映射到某个 npm 发行版本。

Codewhale 的配置是 TOML 加环境变量，另有单独的 `settings.toml` 保存终端偏好、单独的 `mcp.json` 与插件状态。配置加载刻意区分“用户可写的普通设置”“仓库可建议但不可放宽的安全覆盖”“管理员策略”与“运行时单次覆盖”，避免一个仓库通过配置文件自行提权。

## 配置来源与路径 {#config-sources}

主配置默认在 `~/.codewhale/config.toml`；`$CODEWHALE_HOME` 会替换 `~/.codewhale`。一次性启动迁移会把旧 `~/.deepseek/config.toml` 搬到规范路径，并顺带迁移旧 MCP server 设置与 execpolicy。`--config` 或 `CODEWHALE_CONFIG_PATH` 可指定另一份文件，两者同时设置时 CLI 优先；旧的 `DEEPSEEK_CONFIG_PATH` 仍作为别名 [@ref-codewhale-config-where]。

终端偏好另存 `~/.codewhale/settings.toml`（或在所选 `config.toml` 同目录的伴生 settings 文件），包含主题、`auto_compact`、`auto_compact_threshold_percent` 等 UI/运行偏好；旧 `~/.deepseek/settings.toml` 由启动迁移搬走，正常读取不再直接读旧根 [@ref-codewhale-config-settings]。

工作区可以放 `.codewhale/config.toml` 作为 overlay，但只有顶层白名单键被合并：`model`、`reasoning_effort`、`approval_policy`、`sandbox_mode`、`max_subagents`、`allow_shell`。凭据、端点、`providers`、`provider`、`mcp_config_path`、`hotbar`、`instructions`、hooks、skills 与 retry 等仍只从用户全局读取；仓库写 `allow_shell = true` 会被忽略，写 `false` 才能收紧。符号链接的项目配置文件被拒绝；`--no-project-config` 跳过整个 overlay [@ref-codewhale-config-overlay]。

托管配置在 Unix 默认是 `/etc/codewhale/managed_config.toml`，要求文件是 `/etc/codewhale/requirements.toml`；Windows 用 `%ProgramData%\Codewhale`。旧 `/etc/deepseek/` 不读取。`managed_config_path` 与 `requirements_path` 可改路径，`CODEWHALE_MANAGED_CONFIG_PATH` 优先于配置键；指定的托管文件缺失或不可读是加载错误 [@ref-codewhale-config-managed]。

## 作用域优先级与合并 {#config-overrides}

配置策略分层是：用户配置 + profile + 环境覆盖；然后托管配置；最后 requirements 校验。项目 overlay 是在前一层之上、但只对白名单键生效的额外层，且只能收紧安全姿态。`settings.toml` 与 `config.toml` 是两份文档，设置键写进 `config.toml` 会被 doctor 标为 misplaced [@ref-codewhale-config-managed]。

profile 在同一文件里定义，由 `--profile` 或 `DEEPSEEK_PROFILE` 选择。应用时先以根配置为 base，再按 profile 的字段覆盖；布尔、标量、Provider 表与模型选择按字段合并，空数组在特定列表键上表示清除继承，而不是保留旧列表。`default_text_model` 与 `provider` 的来源会单独记录，供 `model resolve` 报告为 `profile` 来源。若选了不存在的 profile，进程直接失败并列出可用名称 [@ref-codewhale-config-profiles]。

项目 overlay 不是通用深合并：只有白名单顶层字段进入，并且 `approval_policy`、`sandbox_mode` 只能取比用户当前姿态更严格的枚举；`max_subagents` 被夹在 1–128；`allow_shell = true` 被忽略。托管配置里的 `[auto_review]` 表会替换用户的整个表，而不是按键合并；`[skills.bundled]` 的 profile 字段逐项合并，`[]` 清除继承列表。来源没有给出所有表的统一“删除标记”语义，因此本章只声明这些已写明的情形，其余按 partial 处理 [@ref-codewhale-config-overlay]。

## 运行时覆盖：CLI、环境变量与 profile {#config-runtime}

覆盖介入的时点分三种。启动时 `--config` / `CODEWHALE_CONFIG_PATH` 决定读哪份文件；`--profile` / `DEEPSEEK_PROFILE` 决定应用哪个 profile；文件加载后环境变量再覆盖运行时值。Provider、模型、base URL 的三组 `CODEWHALE_*` 变量优先于 `DEEPSEEK_*` 旧别名，`--api-key` 又优先于所有保存的凭据槽 [@ref-codewhale-config-where]。

环境变量不全是同一优先级。API key 变量是保存配置与秘密存储之后的 fallback；`CODEWHALE_BASE_URL` 只作用于活动路由，请求被 pin 到另一 Provider 时不会继承；`CODEWHALE_MODEL` 参与统一模型选择链，排在 `--model` 之后、Provider 表 `model` 之前。`DEEPSEEK_STREAM_IDLE_TIMEOUT_SECS` 与 `DEEPSEEK_STREAM_OPEN_TIMEOUT_SECS` 是少数直接控制传输预算的变量 [@ref-codewhale-config-env]。

`--model auto` 与 `--profile` 可以组合：profile 提供 Provider 与默认模型，auto 路由再在允许的模型对之间选择。CLI 的 `--enable` / `--disable` 是单次功能开关覆盖，不写回文件；`--config` 指定另一文件时，终端偏好会用同名伴生 settings 文件，而不是总是主目录 settings [@ref-codewhale-config-profiles]。

## 信任、项目覆盖与组织策略 {#config-trust}

工作区默认不是配置权威。项目 `.env` 与 Fleet 选择只有在文件夹受信任后才读取；未受信任时启动会点名被忽略的内容。信任用 `/trust on --save` 记录到用户配置，也覆盖该文件夹的子目录；`--no-project-config` 连 `.env` 与 Fleet 选择一起跳过（包括子代理）。信任还允许该会话的文件工具访问文件夹外路径，但这不等于允许仓库执行任意 Hook 或 MCP 命令 [@ref-codewhale-config-trust]。

项目 overlay 的收紧规则是第二道边界：仓库可以建议模型与更高推理档，可以收紧审批/沙箱/子代理并发与 shell，但不能写入凭据、端点、Provider 选择或 `allow_shell = true`。Hook、MCP server 与 worktree 设置命令属于可执行配置，除了工作区信任还要精确文件批准；项目文件不能自行授予信任或重定向全局 `mcp_config_path` [@ref-codewhale-config-overlay]。

组织策略由托管配置与 requirements 承担。`allowed_approval_policies` 与 `allowed_sandbox_modes` 列出允许值，配置值违反 requirements 时启动带描述失败；托管 `[auto_review] disabled = true` 会关闭 Auto-Review 并让 `--permission-mode auto-review`、`/auto` 与 `approval_policy = "auto"` 被拒绝。托管配置可以替换用户表，但不会把项目文件变成策略源 [@ref-codewhale-config-managed]。

## 默认值、功能开关与平台差异 {#config-defaults}

默认值来自编译进二进制的 Feature Registry 与 Provider/模型目录，而不是散落在用户文件。`[features]` 默认对内置工具开启，常见的 `shell_tool`、`subagents`、`web_search`、`apply_patch`、`mcp`、`exec_policy`、`code_mode` 与 `plugin_creator` 为 true；`vision_model` 与实验性的 `extension_host` 默认 false。每个 flag 在 `docs/features.toml` 有注册行，测试会检查 flag 与行一致；`codewhale features list` 查看有效状态，`/config` 的 Experimental 区是审计面，不是稳定性承诺 [@ref-codewhale-config-features]。

功能开关可在 `[features]` 中改，也可用 `--enable`/`--disable` 单次覆盖；profile 之间会合并 features。`code_mode` 开启时 `execute_tools` 从首个请求就广告，关闭后把它退到 `tool_search` 之后；`extension_host` 改变插件激活策略，切换后所有插件都要重新审阅。`plugin_creator` 独立于 `extension_host`，控制内置 `plugin_manager` 工具与 Creator 模式宿主模块。

平台差异主要落在路径与沙箱：托管配置与 requirements 在 Unix 是 `/etc/codewhale`，Windows 是 `%ProgramData%\Codewhale`；macOS 默认用 Seatbelt（可用时），Linux 默认用 bubblewrap（安装且探测通过时），Windows 没有广告的 OS 命令沙箱。设置文件、状态目录与会话目录都随 `$CODEWHALE_HOME` 或平台 home 解析，而不是由仓库决定 [@ref-codewhale-config-settings]。

## 迁移、弃用与兼容 {#config-migration}

旧顶层 `base_url` 与 `api_key` 不再新增，但旧文件仍按一条规则读取：`provider = "custom"` 且没有 `[providers.custom]` 时归入 custom 表；端点在别家官方 host 时归入那家表；其余归入 `[providers.deepseek]`。加载从不改写文件；下一次保存才移动键、保留注释、写 `config.toml.pre-migrate.bak` 并打印一行说明。顶层值与表值冲突时，`base_url` 用表值、`api_key` 用顶层值，doctor 报告冲突来源但不打印值 [@ref-codewhale-config-migration]。

`codewhale config migrate --dry-run` 预览，`config migrate` 执行并先备份，`--prefer top-level` 或 `--prefer table` 解决冲突。`config get|set|unset base_url` 与 `api_key` 操作活动 Provider 的表。其他旧路径由启动迁移搬一次：`~/.deepseek/` 树、旧 MCP server 文件、旧 execpolicy、旧 settings；正常读取之后只用 `~/.codewhale/` [@ref-codewhale-config-where]。

弃用分“仍接受但告警”与“解析后拒绝”两类。`insecure_skip_tls_verify` 仍被解析以便 doctor 报告陈旧，但 Provider 客户端拒绝它；`WHALE.md` 不再作为项目或全局上下文读取，存在时 setup/context 诊断报告为 ignored；`tui.stream_open_timeout_secs` 作为旧回退，正的 `stream.open_timeout_secs` 优先。托管配置的旧 `/etc/deepseek/` 不读取，必须人工搬到规范目录 [@ref-codewhale-config-managed]。

## 诊断：实际生效来源与“写了没生效” {#config-diagnostics}

`codewhale config get KEY` 读标量、整表或嵌套键，显示时应用与 `config dump` 相同的递归凭据脱敏；`config get --json` 显示配置值与有效值，包括环境覆盖。`config set` 只接受真实键，拼错会建议最近键；设置文件键写 `settings.toml`，`config get` 从该文件读回，`config unset` 删除。`config schema` 生成编辑器 schema，即使配置文件有语法错误也能生成 [@ref-codewhale-config-diagnostics]。

`codewhale config doctor` 检查凭据存在与端点形状，并警告每个没人读取的 config.toml 根键：settings 键留在 config.toml 会标 misplaced，其他未读键给 did-you-mean。警告不使检查失败，干净结果也不证明每个运行时值有效。`codewhale doctor --full` 走同一配置解析，打印路径、会话、API key 来源、MCP、skills、tools、plugins、sandbox 与 platform；默认离线，live 检查需显式 probe。`/config audit` 列出当前会话可改、可持久化、仅文件或需重启的键 [@ref-codewhale-config-where]。

排“文件已写但不生效”的顺序：确认实际读取的是哪份 `config.toml`（`--config`、`CODEWHALE_CONFIG_PATH`、profile 与伴生 settings）；确认改动键是否属于项目 overlay 白名单，仓库写的凭据/端点会被忽略；确认是否有环境变量或 CLI 覆盖；确认该键是否需要在 TUI 中 reload 或重启模型客户端；最后用 `config doctor` 看未读键与类型错误。托管配置若替换整表，用户表里的其它键不会按预期合并，这也是常见“写了一半没生效”的原因 [@ref-codewhale-config-managed]。
