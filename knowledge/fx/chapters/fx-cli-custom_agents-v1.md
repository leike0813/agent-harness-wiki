---
schema_version: 3
record_kind: production
edition_id: fx-cli-custom_agents-v1
harness_id: fx
topic: custom_agents
title: "fx 自定义 agent：agent profile 与子代理机制"
sections:
  - section_id: agent-entry
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-paths, ref-fx-docs-acp]
  - section_id: agent-format
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-fields, ref-fx-docs-agents-paths]
  - section_id: agent-roles
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-builtin, ref-fx-docs-agents-subagents]
  - section_id: agent-invocation
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-subagents, ref-fx-docs-subagents-limits, ref-fx-docs-subagents-model]
  - section_id: agent-overrides
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-fields, ref-fx-docs-agents-mode, ref-fx-docs-agents-subagents]
  - section_id: agent-limits
    surface_ids: [cli]
    source_refs: [ref-fx-docs-subagents-limits, ref-fx-docs-agents-subagents]
  - section_id: agent-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-agents-paths, ref-fx-docs-sessions-live, ref-fx-docs-cli-diagnostics]
questions:
  - question_id: agents.entry
    answers:
      - surface_ids: [cli]
        section_id: agent-entry
        status: answered
        source_refs: [ref-fx-docs-agents-paths, ref-fx-docs-acp]
  - question_id: agents.format
    answers:
      - surface_ids: [cli]
        section_id: agent-format
        status: answered
        source_refs: [ref-fx-docs-agents-fields, ref-fx-docs-agents-paths]
  - question_id: agents.roles
    answers:
      - surface_ids: [cli]
        section_id: agent-roles
        status: answered
        source_refs: [ref-fx-docs-agents-builtin, ref-fx-docs-agents-subagents]
  - question_id: agents.invocation
    answers:
      - surface_ids: [cli]
        section_id: agent-invocation
        status: answered
        source_refs: [ref-fx-docs-agents-subagents, ref-fx-docs-subagents-model]
  - question_id: agents.overrides
    answers:
      - surface_ids: [cli]
        section_id: agent-overrides
        status: answered
        source_refs: [ref-fx-docs-agents-fields, ref-fx-docs-agents-mode]
  - question_id: agents.limits
    answers:
      - surface_ids: [cli]
        section_id: agent-limits
        status: answered
        source_refs: [ref-fx-docs-subagents-limits, ref-fx-docs-agents-subagents]
  - question_id: agents.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: agent-diagnostics
        status: answered
        source_refs: [ref-fx-docs-agents-paths, ref-fx-docs-sessions-live, ref-fx-docs-cli-diagnostics]
---
本章依据 fx.sh 的 Agent profiles、Subagents、ACP 页面与 Sessions 页面。fx 没有“插件提供的 agent”这一层，因此文中“原生实现”指 fx 自身的 profile/子代理机制。

## 定义位置与发现顺序 {#agent-entry}

每个 agent profile 是一个同名文件夹，里面有必有 `profile.json`，可选 `prompt.md`。两个来源：

| 目录 | 可用范围 | 优先级 |
| --- | --- | --- |
| `~/.fx/agents/〈name〉/` | 所有工作区 | 先查，覆盖仓库同名 profile |
| `.fx/agents/〈name〉/`（启动目录；ACP 中为会话 `cwd`） | 该目录 | 次查 |
| fx 内置 profile | 总是 | 最后 |

名称只允许小写字母、数字、`-`、`_`，最长 64 字符。仓库 profile 中的 `profile.json` 与 `prompt.md` 必须是工作区内的普通文件，链接到外部或非普通文件会被拒绝并说明原因；用户自己的 profile 可以链接到 dotfiles 等任意位置。[@ref-fx-docs-agents-paths]

ACP 允许 `session/new|load|resume` 传入绝对 `cwd`，项目侧的 profile、skills、MCP 与指令都跟随该目录，用户侧 profile 仍来自 home。[@ref-fx-docs-acp] 没有发现“组织级”或插件级 agent 来源的文档或源码路径。

## profile.json 字段 {#agent-format}

| 键 | 取值 | 省略时 |
| --- | --- | --- |
| `description` | 该 profile 的用途，主 agent 据此选择 | profile 不加载 |
| `tools` | 工具列表；`"*"` 表示全部，`"!name"` 排除，`[]` 表示无 | 继承启动它的 agent |
| `mcp_servers` | MCP 服务器列表，语法同上；`mcp_` 工具名不受理，MCP 工具随服务器 | 继承父级 |
| `permission_mode` | `ask`、`auto`、`full-access` | 继承父级 |
| `model` | 模型 ID | fx 原本会用的模型 |
| `effort` | 推理强度 | fx 原本会用的强度 |
| `prompt` | `append` 或 `replace`，配合 `prompt.md` | `append` |

`tools` 与 `mcp_servers` 可写 `["*", "!shell"]` 这类组合；列 `toolbox` 才能搜索/打开/运行按需工具，列 `skill` 而没有 `toolbox` 时只能打开 Skill；列了按需工具也会自动获得 `toolbox`。`!toolbox` 无论其它项如何都移除 toolbox。fx 会忽略未知键，但无法使用的值（例如未知 effort）会让整个 profile 不加载；未知工具名、`read_*` 通配、`!*`、`mcp_` 名称会产生警告。[@ref-fx-docs-agents-fields]

最小完整示例（依据字段文档，写入 `~/.fx/agents/reviewer/profile.json`）：

```json
{
  "description": "Reviews changes without editing files",
  "tools": ["read_file", "glob_files", "grep_files"],
  "mcp_servers": [],
  "effort": "high"
}
```

配合同目录 `prompt.md` 写审查指令；`"prompt": "replace"` 会用它替换 fx 的系统提示词，连内置名称 `agent` 也如此，因此在克隆的仓库里启动子代理前应检查 `.fx/agents`。[@ref-fx-docs-agents-paths]

## 角色：主 agent、子代理与内置 profile {#agent-roles}

fx 只有两种 agent 角色：主 agent（每个会话/实例一个）和子代理（有名字、自己的对话、同一工作区、向启动它的 agent 汇报）。ACP 会话也是主 agent。实例（`--instances`、`/launch`）各自拥有独立会话与 profile，但不是新的角色类型。

内置 profile 只有两个：`main` 表示 fx 自身、拥有全部工具，也是未指定 profile 时的默认；`agent` 是“启动它的 agent 的副本”。两者都不设置任何字段，所以运行在内置 profile 的 agent 与其父级相同。`main` 永远指 fx 自己的 profile，会忽略 `~/.fx/agents` 或仓库中的 `main` 文件夹；用户自建的 `agent` profile 会替换同名内置项，而未指定 profile 的子代理运行在 `main`，不受用户 `agent` 影响。[@ref-fx-docs-agents-builtin]

子代理可以通过 profile 获得父级没有的工具与 MCP 服务器；profile 未列出的部分仍跟随父级。fx 把 profile 的名称、描述以及来源（用户、仓库、内置）告知主 agent，主 agent 按任务选择。[@ref-fx-docs-agents-subagents]

## 调用：用户点名、主 agent 委派、实例启动 {#agent-invocation}

| 方式 | 写法 | 行为 |
| --- | --- | --- |
| 整会话运行在某 profile | `fx --profile reviewer` | 仅交互式会话；不存在时列出已找到的 profile 并退出 |
| 另开实例 | `/launch reviewer` | 在当前 fx 中再开一个实例并切换过去 |
| 用户点名子代理 profile | “Have a subagent in the reviewer profile review …” | 主 agent 按名称启动子代理 |
| 主 agent 自选 | 无需用户指定 | 主 agent 看到每个 profile 的名称与描述，按需选择；未指定时用 `main` |
| 子代理换模型/强度 | “Have a subagent use Kimi K3 to implement …” | 覆盖 profile 的模型/强度；主 agent 可用 `fx models ls --json` 查准确 ID |[@ref-fx-docs-subagents-model]

发送消息不等待子代理完成：主 agent 可以继续工作或结束本轮，子代理完成后的报告作为主 agent 的下一条消息（工作中则并入下一 step，空闲则开启新一轮）。在终端里报告显示为 `reviewer finished` 等一行，`ctrl+o` 可看全文；在 ACP 中报告总是开启主 agent 的下一轮。[@ref-fx-docs-agents-subagents][@ref-fx-docs-subagents-limits]

用户也可以直接切换到一个子代理的屏幕（`down` 或 `ctrl+x` 打开 agent 列表），在其屏幕上输入即发给它；该屏幕上的模型、强度、fast、权限模式改动只影响这个子代理。子代理自己的子代理再汇报给它，形成两级树。

## 覆盖与继承规则 {#agent-overrides}

- 模型与强度：profile 的 `model`/`effort` 可被子代理启动时指定的模型/强度覆盖；`--model`、`FX_MODEL`、`--effort` 覆盖 `fx --profile` 的 profile 设置；`--provider` 会让 fx 使用该 provider 的模型而不是 profile 的模型。[@ref-fx-docs-agents-fields]
- 权限模式：主 agent 用 `fx --profile` 启动时采用 profile 的 `permission_mode`，即使比 settings 更宽松；启动时显式 `--ask`/`--permission-mode` 优先。子代理只能在父级模式基础上更严格，不能更宽松：实际是 profile 模式与父级当前模式中更严格者，并随父级模式变化；子代理自己屏幕上选的模式优先于两者。[@ref-fx-docs-agents-mode]
- 仓库 profile 不能设置 `permission_mode`（该键被忽略），避免克隆仓库改变批准策略。
- 工具/MCP/提示词：profile 列出的项就是该 agent 得到的项，即使父级没有；未列出的继承父级。子代理启动时把 `tools`、`mcp_servers`、用户 profile 的 `permission_mode` 以及 profile 来源保存下来，因此重启、恢复或换仓库打开后仍保持；对 profile 的编辑只影响之后启动的子代理，不影响已存在的子代理，但 `prompt.md` 与 `prompt` 设置在子代理于新会话中运行时按 profile 名称重新读取。[@ref-fx-docs-agents-subagents]
- 保存失败或只保存了名称时，fx 会按名称重新读取 profile（用户目录、仓库目录、内置顺序），编辑会生效；若仍无法加载，该子代理不能使用任何工具，错误会指出 profile 名称与恢复建议。[@ref-fx-docs-agents-subagents]
- 子代理继承父级的权限规则、已连接 MCP 服务器与当前模式；子代理的“don't ask again”批准属于会话，同一实例的主 agent 与其他子代理共享。[@ref-fx-docs-agents-mode]

## 并发、嵌套与上下文边界 {#agent-limits}

| 边界 | 值/行为 | 来源 |
| --- | --- | --- |
| 每会话打开的子代理 | 最多 256 个 | 文档 |
| 嵌套深度 | 最多两级；子代理的子代理不再获得 `subagent` 工具 | 文档 |
| 每个子代理等待的消息 | 最多 64 条，超出时通知主 agent | 文档 |
| 自动关闭 | 不自动关闭；由主 agent 或用户删除 | 文档 |
| profile 文件大小 | `profile.json` 64 KiB，`prompt.md` 256 KiB | 文档 |
| 名称长度 | 最多 64 字符 | 文档 |

子代理持续工作直到被关闭；关闭会停止其轮次、丢弃等待消息并从 agent 列表移除，之后的同名消息会启动新子代理。停止一个子代理会丢弃其未读与排队消息并告知主 agent 数量，停止本身不发报告。[@ref-fx-docs-subagents-limits] 子代理看不到用户附加的图片：主 agent 消息里引用 `[Image #1]` 时，fx 把该图片的保存文件路径放进去，让子代理自行打开。[@ref-fx-docs-agents-subagents]

## 诊断：定义可见、可调用与委派失败 {#agent-diagnostics}

| 问题 | 入口 |
| --- | --- |
| 名称拼错/未发现 | `fx --profile 名称` 失败时列出已找到的 profile（`fx: no profile named 'reviwer'. Profiles: agent, main, reviewer`） |
| 字段被忽略/值非法 | 启动 profile 或实例时显示警告；`fx doctor config` 汇总未知键、旧键与 profile 警告 |
| 子代理是否在运行 | `fx sessions --live` 在每个会话下列出子代理树与状态；`--json` 供脚本读取 |
| 读取某个子代理 | `fx session 会话ID/子代理名`（嵌套为 `会话ID/lead/helper`），`--tail` 只看最近完成的轮次 |
| 权限/委派失败 | 子代理屏幕的批准提示、主 agent 转述的问题；错误文本会指出 profile、工具或模式 |

`fx doctor` 的 `config` 区域检查 settings、`.fx.json`、环境值与 hooks，并报告 profile 的警告，不启动 MCP 服务器也不联网；`fx sessions --live` 只列当前 fx 进程实际打开的会话与子代理，不依赖保存文件。[@ref-fx-docs-cli-diagnostics][@ref-fx-docs-sessions-live]

文档没有独立的“agent 调试日志”命令；委派链的观察点是对话中的报告行、`/agents` 列表与 `fx sessions --live`。profile 相关的错误信息是主要定位手段，因此修改 profile 后应先用 `fx --profile 名称` 或启动一次交互会话确认加载结果。[@ref-fx-docs-agents-paths]
