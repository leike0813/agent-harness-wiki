---
schema_version: 3
record_kind: production
edition_id: jcode-cli-configuration-v1
harness_id: jcode
topic: configuration
title: "jcode CLI 的配置机制：单文件来源、优先级、运行期覆盖、迁移与诊断"
sections:
  - section_id: config-sources
    surface_ids: [cli]
    source_refs: [ref-jcode-config-file, ref-jcode-storage-home, ref-jcode-memory-storage, ref-jcode-docs-config]
  - section_id: config-overrides
    surface_ids: [cli]
    source_refs: [ref-jcode-config-file, ref-jcode-docs-config]
  - section_id: config-runtime
    surface_ids: [cli]
    source_refs: [ref-jcode-cli-flags, ref-jcode-config-file, ref-jcode-config-reload]
  - section_id: config-trust
    surface_ids: [cli]
    source_refs: [ref-jcode-config-file, ref-jcode-mcp-load-order]
  - section_id: config-defaults
    surface_ids: [cli]
    source_refs: [ref-jcode-config-agent-defaults, ref-jcode-docs-config, ref-jcode-config-file]
  - section_id: config-migration
    surface_ids: [cli]
    source_refs: [ref-jcode-config-migrations, ref-jcode-config-change-report]
  - section_id: config-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-config-help, ref-jcode-config-change-report, ref-jcode-config-reload, ref-jcode-docs-config]
questions:
  - question_id: config.sources
    answers:
      - surface_ids: [cli]
        section_id: config-sources
        status: answered
        source_refs: [ref-jcode-config-file, ref-jcode-storage-home, ref-jcode-memory-storage, ref-jcode-docs-config]
  - question_id: config.overrides
    answers:
      - surface_ids: [cli]
        section_id: config-overrides
        status: answered
        source_refs: [ref-jcode-config-file, ref-jcode-docs-config]
  - question_id: config.runtime
    answers:
      - surface_ids: [cli]
        section_id: config-runtime
        status: answered
        source_refs: [ref-jcode-cli-flags, ref-jcode-config-file, ref-jcode-config-reload]
  - question_id: config.trust
    answers:
      - surface_ids: [cli]
        section_id: config-trust
        status: partial
        source_refs: [ref-jcode-config-file, ref-jcode-mcp-load-order]
  - question_id: config.defaults
    answers:
      - surface_ids: [cli]
        section_id: config-defaults
        status: answered
        source_refs: [ref-jcode-config-agent-defaults, ref-jcode-docs-config]
  - question_id: config.migration
    answers:
      - surface_ids: [cli]
        section_id: config-migration
        status: answered
        source_refs: [ref-jcode-config-migrations, ref-jcode-config-change-report]
  - question_id: config.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: config-diagnostics
        status: answered
        source_refs: [ref-jcode-config-help, ref-jcode-config-change-report, ref-jcode-config-reload]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `crates/jcode-base/src/config.rs`、`config/config_file.rs`、`config/env_overrides.rs`、`config/default_file.rs`、`config/change_report.rs`、`crates/jcode-config-types/src/lib.rs`、`src/cli/args.rs`、`docs/SESSION_HIBERNATION.md`、`docs/HOOKS.md` 与官网 `https://jcode.sh/docs` 的 Configure 段。结论为源码/文档快照级。

## 配置来源与路径 {#config-sources}

主配置文件只有一处：`~/.jcode/config.toml`，或 `JCODE_HOME` 指向目录下的 `config.toml` [@ref-jcode-config-file]。`JCODE_HOME` 直接替换 `~/.jcode`；未设置时用 home 目录拼接 `.jcode` [@ref-jcode-storage-home]。不存在项目级 `config.toml`，也没有组织级配置下载：固定源码的 `Config::path()` 只返回这一个位置。

除主文件外，若干子系统各有独立文件，不属于 `config.toml` 的“来源”：

- `~/.jcode/mcp.json`、项目 `.jcode/mcp.json`、`.mcp.json`、`.claude/mcp.json`：MCP server；
- `~/.jcode/skills/` 与项目 `.jcode/skills/`：Skill；
- `AGENTS.md`、`~/AGENTS.md`、`.jcode/prompt-overlay.md`、`.jcode/system-prompt.md`、`.jcode/preferred-tools.md`、`.jcode/swarm-prompt.md`：提示层；
- `~/.jcode/memory/global.json` 与 `~/.jcode/memory/projects/` 下按工作目录哈希命名的 JSON：记忆 [@ref-jcode-memory-storage]；
- `~/.config/jcode/*.env`：provider 私有环境文件（官网列出）。

官网确认主配置就是 `~/.jcode/config.toml` 或 `$JCODE_HOME/config.toml`，并列出 `[provider]`、`[providers.my-gateway]`、`[display]`、`[features]`、`[keybindings]`、`[agents]`、`[hooks]`、`[notifications]`、`[ambient]` 等表 [@ref-jcode-docs-config]。它同时给出“其他 jcode 读取的文件”表，与上面的分文件结构一致。

最小可用主配置可以只有一段（依据 `docs/SESSION_HIBERNATION.md`）：

```toml
[session]
hibernation_idle_secs = 1800
```

默认 30 分钟，`0` 关闭；`JCODE_HIBERNATION_IDLE_SECS` 可覆盖。该示例只声明一个键，其余表全部走默认。

## 作用域优先级与合并 {#config-overrides}

官网把它描述为“一切都带默认值，配置文件可以从空开始按需覆盖”的单文件模型 [@ref-jcode-docs-config]。因为只有一个主文件，作用域合并不是“多个 config.toml 叠加”，而是：

1. 文件里出现的键覆盖内置默认；
2. 文件里缺失的键由字段的 serde 默认值补齐；
3. 环境变量在文件解析之后覆盖对应键 [@ref-jcode-config-file]；
4. CLI 全局参数再覆盖本次会话的部分行为（见下节）。

对象合并：没有跨文件深合并，也没有“项目配置覆盖用户配置”的对象递归合并。数组：整体替换，没有按元素追加的语法；例如 `pre_tool` 的数组是本次声明的完整集合。空值：TOML 没有 null，清除一个可选值的方式是从文件删除该键；环境变量设为空字符串有时表示“禁用”（Hook 覆盖即如此），但这不是通用的删除标记。删除标记（如 JSON Merge Patch 的 null）在固定来源中没有实现。

一个容易踩的坑：程序化保存会序列化**整个结构体**并重写 `config.toml`，因此早先版本的内置默认可能被“烘焙”进文件（迁移注释明确说任何全量 `Config::save()` 都会这样做），而且手写注释不会在保存后保留 [@ref-jcode-config-file]。环境变量不会在保存时写回文件，保存路径会跳过环境覆盖，避免把临时进程设置固化 [@ref-jcode-config-file]。

`desktop` 表是一个例外：CLI 不解释它，但会原样往返保存，避免 CLI 设置保存时抹掉 Desktop 偏好 [@ref-jcode-config-file]。

## 环境变量、CLI 参数与 profile {#config-runtime}

环境变量在每次配置加载时应用，覆盖文件值；`Config::load()` 的顺序是“解析文件 → 应用环境覆盖” [@ref-jcode-config-file]。配置缓存会同时把相关环境变量的指纹纳入判断，环境变化会触发重载 [@ref-jcode-config-reload]。

CLI 全局参数在进程启动时解析，用于本次调用/会话，包括：

- `--model`、`--provider-profile`：选择模型与命名 provider；后者隐含 `--provider openai-compatible` [@ref-jcode-cli-flags]；
- `--tool-profile`、`--tools`、`--disabled-tools`、`--disable-base-tools`：工具面；
- `--mcp-tools`、`--mcp-tools-token-threshold`：MCP 暴露模式 [@ref-jcode-cli-flags]。

这些参数不写回 `config.toml`；会话级选择（如 `/model`）是否持久化取决于具体命令，固定来源没有统一的“所有 CLI 参数都持久化”规则。

profile：这里容易混淆。`[providers.my-gateway]` 这样的表是 **provider profile**，由 `--provider-profile` 选择；固定源码没有“配置 profile”这一层（没有 `[profiles]` 表、没有按环境切换整套配置的开关）。因此“profile 在何时介入”只适用于 provider 选择，不适用于通用配置分档。

## 信任、项目策略与读取限制 {#config-trust}

主配置只有用户级，读取它不需要项目信任。项目侧文件（AGENTS.md、`.jcode/*.md`、项目技能、项目 MCP 配置）在会话打开时按工作目录直接读取，固定来源没有“是否信任此项目”的提示或 allowlist。

唯一的显式信任列表是外部认证来源：`[auth] trusted_external_sources` 与路径绑定批准，用于允许 jcode 读取其他工具管理的凭据；未批准的外部来源不会被自动使用 [@ref-jcode-config-file]。这属于凭据信任，不是项目执行信任。

风险边界：项目 `.mcp.json`/`.jcode/mcp.json` 可声明 stdio `command`，jcode 在会话启动时会按配置连接并启动该进程，而固定来源没有项目级批准步骤 [@ref-jcode-mcp-load-order]。因此“打开一个不受信任的仓库”可能触发项目声明的 MCP 命令。配置章节只能如实记录这一点：没有找到组织策略、项目信任或只读配置模式；`config.trust` 记为部分回答。

## 默认值、功能开关与平台差异 {#config-defaults}

默认值来自 Rust 结构体的 `Default` 实现与手写默认函数，而不是一份外部默认文件。`/config init` 写出的带注释模板只是“可读示例”，它的值不覆盖结构体默认；文件缺键时仍以代码默认为准 [@ref-jcode-config-file]。

`[agents]` 是最集中可见的一组默认，例如 `swarm_spawn_mode = "inline"`、`swarm_max_concurrent_agents = 32`、`swarm_stall_after_secs = 600`、`swarm_root_effort = "low"`；注释还给出每个键的环境变量覆盖名 [@ref-jcode-config-agent-defaults]。`[hooks]` 的三个超时默认分别是 5000、10000、500 毫秒。

功能开关分布在 `[features]`（记忆、swarm、Mermaid、更新通道等）、`[tools]`、`[provider]`、`[session]`、`[gateway]` 等表；官网的 Configure 段列出了这些表及一个示例配置（`default_provider`、`centered`、`side_panel_toggle`、`memory`、`swarm`）[@ref-jcode-docs-config]。

平台差异：键位默认按平台提供不同值（macOS 与 Linux/Windows 对 Option/Alt、Cmd/Ctrl 的处理不同），模板里用占位符在生成时替换；固定源码没有把平台差异暴露成单独配置文件。

## 迁移、弃用与旧格式 {#config-migration}

迁移是“一次性、逐行、带标记”的：例如把历史默认写入文件的 `swarm_spawn_mode = "visible"` 改回 `"inline"`，或把 `idle_animation = true` 改为 false；每次只重写匹配的那一行，保留文件其余字节，并在 `~/.jcode/migrations/` 下按迁移名放标记，之后不再执行。用户迁移后再次显式设回旧值也不会被反复翻转 [@ref-jcode-config-migrations]。

其他兼容规则：

- 字段别名：`diff_mode` 接受 `full_inline`、`full-inline`、`inline-full` 等拼法；provider profile 的 `extra-body`、`reasoning_effort`、`context_limit` 等都有别名；
- 旧键保留：若干 `memory_rerank_*`、`memory_embedding_*` 字段被保留但不再影响 Jev 召回；
- 旧文件：没有“导入旧版 config.toml”的单独命令；文件本身按 TOML 反序列化，未知键在固定来源中没有明确报错策略；
- 迁移失败：写文件失败只记警告，不阻断启动；标记可能仍未写入，下次再试 [@ref-jcode-config-migrations]。

`change_report` 会把改动键标为 `live now` 或 `needs restart`；需要重启的只有 `gateway`、`acp`、`launch_hotkeys` 三类在启动时快照的配置 [@ref-jcode-config-change-report]。

## 诊断：实际生效来源、重载与“写了没生效” {#config-diagnostics}

- `/config`：显示当前生效配置；`/config init` 创建默认文件；`/config edit` 打开 `$EDITOR` [@ref-jcode-config-help]。
- 重载：配置缓存每 500 毫秒最多检查一次；路径、mtime、长度或相关环境变量变化时重新解析，并记录 `CONFIG_RELOAD` 原因 [@ref-jcode-config-reload]。运行中的引用保持有效，下一次取配置才看到新值。
- 变更报告：手工编辑、`/config` 或 agent 写文件后，工具输出会附“哪些键从什么变成什么、是否 live now / needs restart”，由 `summarize_toml_change` 生成 [@ref-jcode-config-change-report]。
- “文件已写但没生效”排查顺序：先确认写的是 `~/.jcode/config.toml` 或 `JCODE_HOME` 下的文件，而不是项目目录；再看环境变量是否覆盖了同名键；再看变更报告是否标 `needs restart`；最后检查 TOML 是否解析失败——解析错误会回退到默认并只记日志，表面上“配置被忽略” [@ref-jcode-config-file]。
- 官网把配置表与示例放在同一页，可作为键名索引，但它不提供“当前生效值”的查询；以 `/config` 与实际文件为准 [@ref-jcode-docs-config]。

固定来源没有 `jcode config get/set` 这类逐键命令行工具，也没有 `--config` 指定另一份文件的参数；诊断以 TUI 命令、日志与变更报告为主。
