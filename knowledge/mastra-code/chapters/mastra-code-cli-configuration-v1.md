---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-configuration-v1
harness_id: mastra-code
topic: configuration
title: "Mastra Code 的配置机制：文件来源、优先级、环境变量、信任、默认值与迁移"
sections:
  - section_id: config-sources
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-dir, ref-mastra-code-config-appdata, ref-mastra-code-config-settings-path, ref-mastra-code-doc-config, ref-mastra-code-doc-mcp, ref-mastra-code-doc-hook-locations, ref-mastra-code-doc-slash-commands, ref-mastra-code-doc-agent-instructions]
  - section_id: config-overrides
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-load, ref-mastra-code-mcp-merge, ref-mastra-code-hooks-merge, ref-mastra-code-config-storage, ref-mastra-code-doc-mcp, ref-mastra-code-doc-slash-commands]
  - section_id: config-runtime
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-flags, ref-mastra-code-config-tui-flags, ref-mastra-code-doc-headless-flags, ref-mastra-code-doc-env, ref-mastra-code-config-storage, ref-mastra-code-config-om-scope, ref-mastra-code-config-resource]
  - section_id: config-trust
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-trust, ref-mastra-code-doc-workspace-trust, ref-mastra-code-hooks-config, ref-mastra-code-mcp-load, ref-mastra-code-plugins-loader]
  - section_id: config-defaults
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-load, ref-mastra-code-config-feature-flags, ref-mastra-code-config-appdata, ref-mastra-code-providers-packs, ref-mastra-code-doc-om-thresholds, ref-mastra-code-doc-config]
  - section_id: config-migration
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-migration, ref-mastra-code-config-load]
  - section_id: config-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-config-trust, ref-mastra-code-config-settings-path, ref-mastra-code-config-load, ref-mastra-code-doc-config, ref-mastra-code-doc-env]
  - section_id: config-examples
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-load, ref-mastra-code-hooks-def, ref-mastra-code-doc-workspace-trust, ref-mastra-code-hooks-command]
questions:
  - question_id: config.sources
    answers:
      - surface_ids: [cli]
        section_id: config-sources
        status: answered
        source_refs: [ref-mastra-code-config-dir, ref-mastra-code-config-appdata, ref-mastra-code-config-settings-path, ref-mastra-code-doc-config]
  - question_id: config.overrides
    answers:
      - surface_ids: [cli]
        section_id: config-overrides
        status: answered
        source_refs: [ref-mastra-code-config-load, ref-mastra-code-mcp-merge, ref-mastra-code-hooks-merge, ref-mastra-code-config-storage]
  - question_id: config.runtime
    answers:
      - surface_ids: [cli]
        section_id: config-runtime
        status: answered
        source_refs: [ref-mastra-code-config-flags, ref-mastra-code-config-tui-flags, ref-mastra-code-doc-env, ref-mastra-code-config-storage]
  - question_id: config.trust
    answers:
      - surface_ids: [cli]
        section_id: config-trust
        status: answered
        source_refs: [ref-mastra-code-config-trust, ref-mastra-code-doc-workspace-trust, ref-mastra-code-hooks-config, ref-mastra-code-mcp-load]
  - question_id: config.defaults
    answers:
      - surface_ids: [cli]
        section_id: config-defaults
        status: answered
        source_refs: [ref-mastra-code-config-load, ref-mastra-code-config-feature-flags, ref-mastra-code-config-appdata, ref-mastra-code-providers-packs]
  - question_id: config.migration
    answers:
      - surface_ids: [cli]
        section_id: config-migration
        status: answered
        source_refs: [ref-mastra-code-config-migration, ref-mastra-code-config-load]
  - question_id: config.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: config-diagnostics
        status: partial
        source_refs: [ref-mastra-code-config-trust, ref-mastra-code-config-settings-path, ref-mastra-code-config-load, ref-mastra-code-doc-config]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/` 配置相关模块与 code.mastra.ai 文档。未映射到 npm 版本；环境变量与默认值以该提交的常量为准。

## 配置来源总览 {#config-sources}

Mastra Code 有三类配置位置：

1. **应用数据目录（全局设置与凭据）**：`settings.json`、`auth.json`、数据库与向量库、MCP OAuth 数据、工作区信任决定、插件运行时数据。目录按平台解析：macOS `~/Library/Application Support/mastracode`，Linux `$XDG_DATA_HOME/mastracode`（缺省 `~/.local/share/mastracode`），Windows `%APPDATA%\mastracode`；`MASTRA_APP_DATA_DIR` 可整体覆盖。[@ref-mastra-code-config-appdata] [@ref-mastra-code-config-settings-path]
2. **项目级 `.mastracode/`**（目录名可由 `configDir` 替换）：`mcp.json`、`hooks.json`、`commands/`、`skills/`、`database.json`、`plugins/plugins.json`，以及可选的 `AGENTS.md`/`CLAUDE.md`。项目 `mcp.json` 只在信任后读取，hooks/plugins 同理。[@ref-mastra-code-config-dir] [@ref-mastra-code-doc-config]
3. **用户级 `~/.mastracode/`**：与项目同名的 `mcp.json`、`hooks.json`、`commands/`、`skills/`、`database.json`。

兼容来源也参与读取：项目根 `.mcp.json` 与 `.claude/settings.local.json`、全局 `~/.claude.json`、Codex `config.toml`（MCP，两者 opt-in）、`.claude/commands/`、`.claude/skills/`、`.agents/skills/`、`.opencode/command/`、全局 `.claude`/`.agents`/`.opencode` 对应目录，以及 `AGENTS.md`/`CLAUDE.md` 的固定查找顺序。[@ref-mastra-code-doc-mcp] [@ref-mastra-code-doc-hook-locations] [@ref-mastra-code-doc-slash-commands] [@ref-mastra-code-doc-agent-instructions]

`configDir` 必须是单一目录名；绝对路径、`.`、`..`、含分隔符会被拒绝。它同时替换项目与全局的 Mastra Code 路径（MCP、hooks、commands、数据库、技能、agent 指令、插件），是嵌入方隔离配置的唯一入口。[@ref-mastra-code-config-dir]

## 作用域优先级与合并语义 {#config-overrides}

不同机制各有自己的合并规则，不能笼统说“项目覆盖全局”：

| 机制 | 合并方式 |
| --- | --- |
| `settings.json` | 单一文件；不存在则整份默认值，存在则按字段解析，未知顶层键被保留，数组整体替换 |
| MCP | 六层按 server 名覆盖；`extraServers`（SDK）最后覆盖一切 |
| Hooks | 全局数组在前、项目数组追加；不覆盖 |
| 存储后端 | 环境变量 > `settings.storage` > 项目/全局 `database.json` > 本地默认文件 |
| 权限规则 | 会话状态/设置中的 categories 与 tools 表，按工具名覆盖类别 |

`settings.json` 的读取用“默认值 + 文件值”的嵌套展开，因此缺省键回落到默认；没有发现 `null` 删除标记或数组按元素合并的语法。MCP 与 hooks 的合并分别由 `mergeConfigs` 实现（前者按名称覆盖，后者拼接）。[@ref-mastra-code-config-load] [@ref-mastra-code-mcp-merge] [@ref-mastra-code-hooks-merge]

存储的优先级链在源码注释中完全列出：显式后端环境变量、`settings.storage`、legacy `database.json`（先项目后全局）、默认本地 LibSQL 文件。[@ref-mastra-code-config-storage]

命令与技能的优先级由文档表格给出：项目 `configDir/commands` 最高，其次 `.claude/commands`、`.opencode/command`、全局对应目录；技能则是项目三个根先于全局三个根，冲突再按来源类型裁决。[@ref-mastra-code-doc-slash-commands] [@ref-mastra-code-doc-mcp]

## 环境变量与 CLI 参数何时介入 {#config-runtime}

环境变量分两类：

- **覆盖持久配置**：`MASTRA_DB_URL`/`MASTRA_DB_AUTH_TOKEN`、`MASTRA_STORAGE_BACKEND` 与 PG 变量、`MASTRA_DB_PATH`、`MASTRA_APP_DATA_DIR`、`MASTRA_OM_SCOPE`、`MASTRA_RESOURCE_ID`、`MASTRA_USER_ID`、`MASTRACODE_SHELL`/`MASTRACODE_SHELL_MODE`、主题、OM 模型与 profile 相关变量。
- **功能开关**：`MASTRACODE_DISABLE_MCP`、`MASTRACODE_DISABLE_OBSERVATIONAL_MEMORY`、`MASTRACODE_DISABLE_TITLE_GENERATION`、`MASTRACODE_DISABLE_CAFFEINATE`、`MASTRA_TELEMETRY_DISABLED`。

环境变量在进程启动时读取，没有热更新；`prune` 也会先加载项目 `.env` 以保持路径一致。[@ref-mastra-code-doc-env] [@ref-mastra-code-config-storage] [@ref-mastra-code-config-om-scope] [@ref-mastra-code-config-resource]

CLI 参数（headless 与 `runMC`）包含 `--trust-workspace`、`--continue`/`--thread`、`--resource-id`、`--title`、`--clone-thread`、`--model`（优先于 `--pack`）、`--pack`、`--mode`（build/plan/fast）、`--thinking-level`、`--permission-mode`、`--output`、`--timeout`、`--max-turns`、`--settings`（指定 settings.json 路径）等；TUI 另有 `--new`、`--pack`、`--tui-prompt`、`--tui-initial-prompt`、`--acp`。[@ref-mastra-code-config-flags] [@ref-mastra-code-config-tui-flags] [@ref-mastra-code-doc-headless-flags]

优先关系：命令行值只作用于本次运行，写入会话状态或运行时设置，不回写文件（`--pack` 例外：文档说它同时成为全局默认包）；环境变量优先于存储的 API key；显式 `--settings` 使 headless 读取另一份全局设置。没有发现 profile 概念。[@ref-mastra-code-doc-env]

## 项目信任与策略限制 {#config-trust}

信任决定覆盖三类项目来源：项目 hooks、项目 MCP 文件、项目插件登记。`workspaceSources()` 只在对应文件存在时列出项目来源；`resolveWorkspaceTrust()` 的判定是：

1. `trustWorkspace === true` → 直接信任。
2. 没有任何项目来源 → 返回 false（不影响全局）。
3. 传入函数 → 询问宿主。
4. 否则打印 “Skipped workspace ...” 并返回 false。

TUI 首次询问并把选择按文件夹持久化到应用数据目录的 `workspace-trust/哈希.json`；`/trust` 可查看/移除；移除立即停止项目 MCP、卸载项目 hooks 与插件。[@ref-mastra-code-config-trust] [@ref-mastra-code-doc-workspace-trust]

各机制读取时的门控一致：未信任时项目 hooks/MCP/plugins 整份跳过，全局照常；headless 与 SDK 不读取 TUI 已保存的选择，必须显式传 `trustWorkspace` 或 `--trust-workspace`。[@ref-mastra-code-hooks-config] [@ref-mastra-code-mcp-load] [@ref-mastra-code-plugins-loader]

会话状态另有 `untrustedCheckout` 与 `baseRef` 两个字段，用于“检出内容不可信时不要读取项目指令文件”的宿主场景；这是类型层能力，文档未给出用户操作入口。[@ref-mastra-code-config-trust]

## 默认值与功能开关 {#config-defaults}

默认值来自三处：

- `settings.ts` 内的 `DEFAULTS` 常量，按字段与文件值合并；文件缺失即整份默认。[@ref-mastra-code-config-load]
- 内置模型包常量（各 provider 的 Build/Plan/Explore/OM 默认模型）。[@ref-mastra-code-providers-packs]
- 平台相关：应用数据目录、LM 默认 OM 阈值（观察 30000 token、反思 40000 token，可被设置或环境变量覆盖）、macOS 电源保持等。[@ref-mastra-code-config-appdata] [@ref-mastra-code-doc-om-thresholds]

功能开关可在启动时通过环境变量关闭：`MASTRACODE_DISABLE_OBSERVATIONAL_MEMORY=1` 关闭观察记忆，`MASTRACODE_DISABLE_TITLE_GENERATION=1` 关闭标题生成，两者都在构造 `Memory` 时读取；`MASTRACODE_DISABLE_MCP` 在 TUI 入口转为 `disableMcp`。[@ref-mastra-code-config-feature-flags]

平台差异：shell 直通在 Windows 使用 `cmd`，默认 `shell: true`；macOS 的 caffeinate 只在运行中启用。文档也说明 Mastra Code 不会自动使用 `$SHELL` 或切换到 PowerShell。[@ref-mastra-code-doc-config]

## 迁移、弃用与旧格式 {#config-migration}

已见的三类迁移：

1. **auth.json → settings.json**：`loadSettings` 每次启动先调用 `migrateFromAuth`，把 `_modelRanks`、`_modeModelId_*`、`_subagentModelId*` 等下划线键合并进设置（不覆盖已有值），随后从 auth.json 删除并按原子替换写回。迁移失败不阻断加载。[@ref-mastra-code-config-migration]
2. **旧字段 `models.omModelId` → `models.omModelOverride`**：加载时若新字段为空则复制并立即保存。[@ref-mastra-code-config-load]
3. **旧“varied”模型包**：`migrateLegacyVariedPack` 在检测到旧形态时转换并保存。

兼容策略：未知顶层键被保留（便于旧版本回读），已知字段按类型解析，无效值回落默认；没有正式弃用列表或版本化迁移器，也没有“配置项重命名”的用户提示。[@ref-mastra-code-config-load]

## 诊断与“文件写了但没生效” {#config-diagnostics}

按来源分层排查：

1. **确认文件位置**：`settings.json` 在应用数据目录（不是项目）；项目配置在项目根下的 `.mastracode/`；`/settings` 面板修改的是全局设置。`getSettingsPath()` 是唯一权威路径推导。[@ref-mastra-code-config-settings-path] [@ref-mastra-code-doc-config]
2. **确认是否被信任拦截**：项目 hooks/MCP/plugins 在未信任时被整份跳过；终端会打印 `Skipped workspace ...`，TUI 有 `/trust`。这是最常见的“文件存在但没加载”。[@ref-mastra-code-config-trust]
3. **确认是否被更高优先级覆盖**：MCP 同名 server 由项目或 `extraServers` 覆盖；存储设置被环境变量覆盖。逐层核对比反复改文件更有效。[@ref-mastra-code-config-load]
4. **确认 JSON 是否可解析**：多个加载器（MCP/hooks/plugins registry）在解析失败时静默返回空配置，不产生错误提示；文件语法错误会表现为“完全没生效”。
5. **确认运行时开关**：`MASTRACODE_DISABLE_MCP`、`MASTRACODE_DISABLE_OBSERVATIONAL_MEMORY` 等会直接改变行为；`--settings` 会让进程读另一份文件。[@ref-mastra-code-doc-env]

可观察入口：`/settings`、`/trust`、`/mcp`、`/hooks`、`/plugins`、`/skills`、`/models`。**缺口**：没有 `config show` 或“实际生效来源”导出命令，也没有配置校验命令；部分解析失败是静默的，因此需要按文件位置与信任顺序人工核对。此题为 partial。[@ref-mastra-code-config-trust]

## 配置样例与生效观察 {#config-examples}

一个项目内同时使用信任后才生效的 MCP 与 hooks（字段来自各自来源；token 为占位）：[@ref-mastra-code-mcp-load] [@ref-mastra-code-hooks-def]

```json
// .mastracode/mcp.json
{
  "mcpServers": {
    "docs": { "url": "https://mcp.example.com/mcp", "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" } }
  }
}
```

```json
// .mastracode/hooks.json
{
  "PostToolUse": [{ "type": "command", "command": "node scripts/log-tool.js", "timeout": 5000 }]
}
```

生效条件与观察方式：首次启动出现信任询问并选择 Trust 后，启动行应报告 MCP 连接数；`/hooks` 应列出刚写的 PostToolUse 条目；修改 hooks 后执行 `/hooks reload`。若终端打印 `Skipped workspace MCP servers, hooks`，说明选择是未信任。这个判断链来自源码与文档描述的组合。[@ref-mastra-code-doc-workspace-trust] [@ref-mastra-code-hooks-command]
