---
schema_version: 3
record_kind: production
edition_id: fx-cli-configuration-v1
harness_id: fx
topic: configuration
title: "fx 配置机制：文件、优先级、运行时覆盖与信任"
sections:
  - section_id: config-sources
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config, ref-fx-docs-config-env, ref-fx-docs-privacy]
  - section_id: config-overrides
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config, ref-fx-docs-config-workspaces, ref-fx-docs-config-project]
  - section_id: config-runtime
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config-env, ref-fx-docs-cli-launch, ref-fx-docs-ask-config]
  - section_id: config-trust
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config, ref-fx-docs-mcp-project, ref-fx-repo-hook-trust]
  - section_id: config-defaults
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config-userprofile, ref-fx-docs-config-project, ref-fx-docs-models-catalog]
  - section_id: config-migration
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config-compat, ref-fx-docs-sessions-convert]
  - section_id: config-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-config-inspect, ref-fx-docs-cli-diagnostics, ref-fx-docs-config]
questions:
  - question_id: config.sources
    answers:
      - surface_ids: [cli]
        section_id: config-sources
        status: answered
        source_refs: [ref-fx-docs-config, ref-fx-docs-config-env, ref-fx-docs-privacy]
  - question_id: config.overrides
    answers:
      - surface_ids: [cli]
        section_id: config-overrides
        status: partial
        source_refs: [ref-fx-docs-config, ref-fx-docs-config-workspaces, ref-fx-docs-config-project]
  - question_id: config.runtime
    answers:
      - surface_ids: [cli]
        section_id: config-runtime
        status: answered
        source_refs: [ref-fx-docs-config-env, ref-fx-docs-cli-launch, ref-fx-docs-ask-config]
  - question_id: config.trust
    answers:
      - surface_ids: [cli]
        section_id: config-trust
        status: partial
        source_refs: [ref-fx-docs-config, ref-fx-docs-mcp-project, ref-fx-repo-hook-trust]
  - question_id: config.defaults
    answers:
      - surface_ids: [cli]
        section_id: config-defaults
        status: answered
        source_refs: [ref-fx-docs-config-userprofile, ref-fx-docs-config-project]
  - question_id: config.migration
    answers:
      - surface_ids: [cli]
        section_id: config-migration
        status: answered
        source_refs: [ref-fx-docs-config-compat, ref-fx-docs-sessions-convert]
  - question_id: config.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: config-diagnostics
        status: answered
        source_refs: [ref-fx-docs-config-inspect, ref-fx-docs-cli-diagnostics, ref-fx-docs-config]
---
本章依据 fx.sh 的 Configuration、Environment variables、Data and privacy 页面与固定提交中的 hooks 信任文件源码。settings 文件路径按 profile 与工作区确定。

## 配置来源与路径 {#config-sources}

| 文件/机制 | 作用范围 | 说明 |
| --- | --- | --- |
| `~/.fx/settings.json` | 该用户/该 profile 的所有工作区 | 个人设置；含全局键与 `workspaces` 覆盖 |
| `〈工作区〉/.fx.json` | 该工作区 | 共享项目默认值，只接受少数固定字段 |
| `~/.fx/mcp.json`、`〈工作区〉/.mcp.json` | MCP | 独立文件，见 MCP 章 |
| `~/.fx/agents/`、`.fx/agents/` | agent profile | 见自定义 agent 章 |
| `~/.fx/skills/`、仓库 `.fx/skills` 等 | Skill | 见 Skills 章 |
| `~/.fx/hooks.json`、`.fx/hooks.json` | Hooks | 见 Hooks 章 |
| `AGENTS.md`、`~/.fx/AGENTS.md` | 指令 | `context: false` 可关闭自动加载 |

`FX_HOME` 为绝对路径时整体替换 `~/.fx`：settings、sessions 和其它本地状态都改到该目录（例如 `FX_HOME=/tmp/fx-test` 读 `/tmp/fx-test/settings.json`）；它必须是目录、不能是 `/` 或 home 本身，`fx status` 会显示实际使用的目录。`FX_HOME` 不改变 macOS Keychain 的凭据作用域。[@ref-fx-docs-config][@ref-fx-docs-privacy]

环境变量如 `FX_MAX_AGENT_STEPS`、`FX_PROVIDER`、`FX_PERMISSION_MODE` 只影响当前进程，不会写回文件。[@ref-fx-docs-config-env]

## 优先级与合并 {#config-overrides}

对每个设置项，可用来源从高到低是：命令行标志（支持处）、环境变量、`fx ask --config key=value`（单次请求）、`~/.fx/settings.json` 的 workspace 条目、全局条目、`〈工作区〉/.fx.json`、内置默认。settings 文件上限 64 KiB；未知键被忽略；值无法使用时，fx 可能跳过该文件或该 workspace 条目的其余设置，只保留 provider/model 选择，并在启动时报告。[@ref-fx-docs-config]

`.fx.json` 只接受 `max_agent_steps`、`max_tool_result_bytes`、`context`、`provider_order`、`provider_strict`；其它键被忽略并警告，个人设置、模型、权限应放 `~/.fx/settings.json`。[@ref-fx-docs-config-project] workspace 条目以绝对路径为键，可覆盖该项目的设置，并保存 `additional_directories`、项目 MCP 批准等只在条目内读取的键；自定义连接定义与 `$schema` 必须在顶层。[@ref-fx-docs-config-workspaces]

合并粒度是“叶子键”：`fx config list --show-origin` 按点号显示 `status_line.context` 之类键，出现多次时最后一行生效。文档未定义对象深度合并、数组拼接或删除标记的具体规则；可观察到的例外是 `effort: null` 表示重置为 auto，`fx config unset` 删除键，`provider_order` 这样的数组按来源整值替换（没有拼接说明）。因此 `config.overrides` 记为 partial：逐键覆盖明确，对象/数组/空值的完整合并语义缺少来源。

最小示例（写入 `~/.fx/settings.json`，依据文档的 workspace 条目示例）：

```json
{
  "max_agent_steps": 40,
  "workspaces": {
    "/path/to/project": {
      "max_agent_steps": 80
    }
  }
}
```

## 运行时介入：标志、环境与 profile {#config-runtime}

- 启动标志：`--provider`、`--model`、`--effort`、`--fast`/`--no-fast`、`--permission-mode`、`--add-dir`、`--context-limit`、`--tool-placement` 等；放在命令之后（`ask`/`pr`/`issue`/`acp`）或交互式会话可用的位置。重复或冲突时最后一个生效，例如 `--fast --no-fast` 关闭 Fast。[@ref-fx-docs-cli-launch]
- 环境变量：覆盖保存设置，例如 `FX_MAX_AGENT_STEPS=20 fx`；空白值视为未设置，非法值直接启动失败（例如非法权限模式不会悄悄回退到保存值）。[@ref-fx-docs-config-env]
- `fx ask --config key=value`：只改一次请求，可重复，后者胜；它替换文件中的值，但专用标志与环境变量仍优先；拒绝 `permission_mode`、模型等键，要求改用对应标志。交互式会话没有 `--config`，用 `/settings`。[@ref-fx-docs-ask-config]
- profile：`fx --profile 名称` 影响该实例的工具、MCP、权限模式、模型与提示词；启动标志中的 `--model`/`--effort`/`--provider` 覆盖 profile；恢复会话会带回原 profile，除非再传 `--profile`。
- 生效时机：手工编辑 settings 后需要重启 fx；`/settings` 和 `fx config set` 在会话内生效；MCP 配置在发送下一条提示词或运行 `/mcp` 时重载，而不是每条命令都重读。

## 信任、所有权与策略 {#config-trust}

配置读取本身不要求“文件夹信任”：`~/.fx/settings.json` 与 `.fx.json` 会直接加载，但 `.fx.json` 只允许上述少量键，不能携带模型、权限或 provider 定义，因此仓库无法用它改变批准策略。项目 `.mcp.json` 则必须逐服务器批准或 `/trust` 全部批准，未批准服务器保持断开。[@ref-fx-docs-mcp-project]

hooks 是另一条信任链：仓库的 `.fx/hooks.json` 只有在用户信任该文件夹后才运行，个人 hooks 文件需按内容哈希批准；信任文件是 `~/.fx/hooks-trust.json`，记录已信任文件夹、已批准文件哈希以及每工作区被禁用的 hooks，拒绝该文件时任何 hook 都不运行。该机制在源码中完整实现，但公开文档未描述。[@ref-fx-repo-hook-trust]

fx 还会收紧本地 profile 权限：若其他用户可写 `~/.fx` 或 `settings.json`，启动时移除其写权限，并提示检查 settings；无法修改权限（例如目录不属于你）时跳过这些设置。`FX_HOME` 必须是私有目录（不能是 `/` 或 home 本身）。[@ref-fx-docs-config] 文档没有组织级策略或沙箱策略文件；可用的限制是权限模式、profile、MCP 批准与 hooks 信任。因此 `config.trust` 记为 partial：文件级与项目级信任有来源，组织策略与沙箱配置没有来源。
## 默认值与平台差异 {#config-defaults}

常用内置默认值（来自文档的字段表，省略号部分为完整表中的其它界面项）：

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `max_agent_steps` | `0` | 每轮不限步数 |
| `max_tool_result_bytes` | `65536` | 进入模型上下文的工具输出预算 |
| `context` | `true` | 自动加载 `AGENTS.md` |
| `provider_order` / `provider_strict` | 无 / `false` | AI Gateway 路由偏好与严格限制 |
| `permission_mode` | `auto` | 旧值 `yolo` 仍可读 |
| `auto_compact_percent` | `80` | 自动压缩阈值，范围 10 到 80 |
| `fast_mode`、`ultrafast_mode` | `false` | 互斥的加速/高价层请求 |
| `effort` | `auto` | `null` 重置为 auto |
| `theme` | `fx` | 跟随终端明暗；可选 `light`、`dark`、`off`、内置主题名或文件 |
| `auto_upgrade` / `update_channel` | `true` / `stable` | 后台下载并自动重启 |
| `session_titles` | `true` | 用首个提示词生成标题；关闭可省一次模型请求 |
| `prompt_history.enabled` | `true` | 保存输入历史 |
| `cache_warming` | `true` | Claude 会话等待时通过 Gateway 保温缓存，最长 30 分钟 |
| `tool_placement` | `install_skill`、`monitor` 按需，其余总是 | 每个内置工具是否每轮发送 |
| `sound.turn_end`、`sound.attention_required` | macOS `true`，其它平台 `false` | 仅交互式会话；`fx ask` 从不发声或响铃 |
| `status_line.context|session|workspace` | `false` | 底部状态行字段 |

模型默认：Gateway 为 `google/gemini-4-neon`（Token Pass 团队为 `deepseek/deepseek-v4.1-flash`），Google 为 `gemini-4-hydrogen`，Codex/Grok 无默认但记住上次模型。[@ref-fx-docs-models-catalog]

平台与功能开关：声音默认按 macOS 区分；macOS 凭据在 Keychain，Linux 在 `0600` 文件；`NO_COLOR`/`TERM=dumb` 影响颜色，`TERM=dumb` 下交互式会话直接退出并建议 `fx ask`。实验性开关以 `experimental.` 开头的键表达，例如 `experimental.respond_style_short`（默认 false）会在请求中给每条消息附加 `simple`，但不改保存的原文。[@ref-fx-docs-config-userprofile] 项目 `.fx.json` 不能设置 `tool_placement`、`ultrafast_mode`、`context_limits` 或个人模型/权限；这些只在用户 profile 或 workspace 条目生效。[@ref-fx-docs-config-project]

## 迁移、弃用与兼容 {#config-migration}

| 旧形式 | 现值/行为 |
| --- | --- |
| `model`、`codex_model`、`grok_model` | 保存时移入 `models`，仍可读 |
| `permission_mode: "yolo"` | 读作 `full-access`，保存时写新值 |
| `statusLine`、`notifications` | 读作 `status_line`、`sound`；下一次保存时改写，同文件两者并存时新名优先 |
| `skill_match_fuzzy` | 不再支持；仍设置时 fx 忽略并提示删除 |
| `input_appearance`、`maxxing_mode`、`sandbox`、`web_fetch_worker_model` | 静默忽略，编辑器 schema 标记弃用 |
| profile 的 `capability_search`、`mcp_select_tool` | 读作 `toolbox` 并警告 |
| `tool_placement` 的 `direct`、`toolbox` | 读作 `always`、`on_demand`（CLI 上到 0.0.24 前仍可用并警告） |
| `.mcp.json` 旧 `mcp` 键 | 仍加载，但不能与 `mcpServers` 同时出现 |
| 旧版 session 文件 | 首次打开时自动转换；`fx sessions convert` 批量转换，转换副本保存后才删除旧文件，旧版 fx 默认看不到转换后的会话 |

设置兼容规则来自文档的 Compatibility 小节，会话格式迁移来自 Sessions 页面。[@ref-fx-docs-config-compat][@ref-fx-docs-sessions-convert] fx 是 0.0.x 实验版本，任何发行都可能改命令、标志、设置与保存格式；迁移只保证上面列出的键被读取，不保证所有旧键永久有效。

## 诊断：“文件已写但没生效” {#config-diagnostics}

按顺序检查：

1. 读取实际生效值：`fx status` 或 `fx status --json`；`fx config list --show-origin` 按从低到高优先级列出每行来源与 `key=value`，环境变量覆盖显示为 `env:FX_MAX_AGENT_STEPS`；同一键最后一行才是生效值。`fx config get 键名 --show-origin` 显示单个值及其来源（`default` 表示没有文件设置）。
2. 缩小范围：`--global` 只读 `~/.fx/settings.json` 全局部分，`--workspace` 只读当前 workspace 条目；`fx permissions --json` 查看解析后的权限规则，`fx workspace --json` 查看额外目录。
3. 检查被拒绝的键与旧键：`fx doctor config` 列出未知键（含最接近的已知名）、仍被读取的旧名、以及代理/环境变量警告；它检查 hooks 配置但不执行 hooks，也不联网。
4. 验证语法：在文件顶加 `"$schema": "https://fx.sh/schemas/settings.json"`（项目用 `fx.json`），或用 `fx config schema`、`fx config schema --project` 打印当前版本的 schema；fx 读取时忽略 `$schema`。
5. 常见原因：把个人键写进了 `.fx.json`（被忽略并警告）；workspace 键不是绝对路径或不完全匹配；值非法导致该文件/条目其余设置被跳过；手工编辑后没有重启；同名环境变量或命令行标志覆盖；`FX_HOME` 指向了别的目录。

`fx config set`/`unset` 还会清理 workspace 条目中的旧副本，保证改动在所有工作区生效；`/settings` 是交互式入口，`fx config` 拒绝的键会说明应改用哪个命令。[@ref-fx-docs-config-inspect][@ref-fx-docs-cli-diagnostics][@ref-fx-docs-config]
