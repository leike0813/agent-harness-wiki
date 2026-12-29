---
schema_version: 3
record_kind: production
edition_id: antigravity-cli-hooks-v2
harness_id: antigravity
topic: hooks
title: Antigravity CLI 的 Hooks：配置入口、事件契约、匹配与诊断
sections:
  - section_id: hooks-entry
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-locations
      - ref-agy-hooks-locations-20261212
      - ref-agy-hooks-fields-20261212
      - ref-agy-skills-plugin-staging-20261124
      - ref-agy-hooks-tools-20261212
      - ref-agy-hooks-matcher-20261212
      - ref-agy-hooks-cli-locations-20261212
      - ref-agy-hooks-schema
      - ref-agy-hooks-fields
      - ref-agy-hooks-matcher
      - ref-agy-hooks-tools
      - ref-agy-hooks-handler
      - ref-agy-hooks-plugin-component
      - ref-agy-hooks-plugin-location
      - ref-agy-hooks-cmd-ref
      - ref-agy-hooks-tools-exec-20261212
      - ref-agy-hooks-tools-agents-20261212
  - section_id: hooks-events
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-events
      - ref-agy-hooks-events-20261212
      - ref-agy-hooks-fields
      - ref-agy-hooks-fields-20261212
      - ref-agy-hooks-plugin-component
      - ref-agy-hooks-cl-plugin-list
  - section_id: hooks-contract
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-common-input
      - ref-agy-hooks-common-input-20261212
      - ref-agy-hooks-pretooluse-in-20261212
      - ref-agy-hooks-changelog-pretooluse-default-20261212
      - ref-agy-hooks-pretooluse-in
      - ref-agy-hooks-pretooluse-out
      - ref-agy-hooks-posttooluse
      - ref-agy-hooks-preinvocation
      - ref-agy-hooks-postinvocation
      - ref-agy-hooks-stop-in
      - ref-agy-hooks-stop-out
      - ref-agy-hooks-cl-approval
      - ref-agy-hooks-handler
      - ref-agy-hooks-sessionstart-20261212
      - ref-agy-hooks-events
  - section_id: hooks-order
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-cl-order
      - ref-agy-hooks-cl-stop-cap
      - ref-agy-hooks-cl-posttooluse-matcher
      - ref-agy-hooks-cl-panic
      - ref-agy-hooks-cl-single-path
      - ref-agy-hooks-handler
      - ref-agy-hooks-posttooluse
  - section_id: hooks-conditions
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-fields
      - ref-agy-hooks-changelog-pretooluse-ask-20261212
      - ref-agy-hooks-cl-plugin-disable
      - ref-agy-hooks-cl-trust-reload
      - ref-agy-hooks-cl-truncation
  - section_id: hooks-diagnostics
    surface_ids: [cli]
    source_refs:
      - ref-agy-hooks-cmd-ref
      - ref-agy-hooks-locations
      - ref-agy-hooks-cl-plugin-list
      - ref-agy-hooks-cl-list-noconfig
      - ref-agy-hooks-cl-print-mode
      - ref-agy-hooks-cl-write-path
      - ref-agy-hooks-cl-empty-decision
      - ref-agy-hooks-cl-trust-reload
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hooks-events
        status: answered
        source_refs:
          - ref-agy-hooks-events
          - ref-agy-hooks-events-20261212
          - ref-agy-hooks-fields
          - ref-agy-hooks-fields-20261212
          - ref-agy-hooks-plugin-component
          - ref-agy-hooks-cl-plugin-list
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hooks-entry
        status: answered
        source_refs:
          - ref-agy-hooks-locations
          - ref-agy-hooks-locations-20261212
          - ref-agy-hooks-fields-20261212
          - ref-agy-skills-plugin-staging-20261124
          - ref-agy-hooks-tools-20261212
          - ref-agy-hooks-matcher-20261212
          - ref-agy-hooks-cli-locations-20261212
          - ref-agy-hooks-schema
          - ref-agy-hooks-fields
          - ref-agy-hooks-matcher
          - ref-agy-hooks-handler
          - ref-agy-hooks-plugin-component
          - ref-agy-hooks-plugin-location
          - ref-agy-hooks-cmd-ref
          - ref-agy-hooks-tools-exec-20261212
          - ref-agy-hooks-tools-agents-20261212
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hooks-contract
        status: partial
        source_refs:
          - ref-agy-hooks-common-input
          - ref-agy-hooks-pretooluse-in
          - ref-agy-hooks-posttooluse
          - ref-agy-hooks-common-input-20261212
          - ref-agy-hooks-pretooluse-in-20261212
          - ref-agy-hooks-changelog-pretooluse-default-20261212
          - ref-agy-hooks-sessionstart-20261212
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hooks-contract
        status: partial
        source_refs:
          - ref-agy-hooks-pretooluse-out
          - ref-agy-hooks-posttooluse
          - ref-agy-hooks-preinvocation
          - ref-agy-hooks-postinvocation
          - ref-agy-hooks-stop-in
          - ref-agy-hooks-stop-out
          - ref-agy-hooks-cl-approval
          - ref-agy-hooks-sessionstart-20261212
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hooks-order
        status: partial
        source_refs:
          - ref-agy-hooks-cl-order
          - ref-agy-hooks-cl-stop-cap
          - ref-agy-hooks-cl-posttooluse-matcher
          - ref-agy-hooks-cl-panic
          - ref-agy-hooks-cl-single-path
          - ref-agy-hooks-handler
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hooks-conditions
        status: partial
        source_refs:
          - ref-agy-hooks-fields
          - ref-agy-hooks-changelog-pretooluse-ask-20261212
          - ref-agy-hooks-cl-plugin-disable
          - ref-agy-hooks-cl-trust-reload
          - ref-agy-hooks-cl-truncation
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hooks-diagnostics
        status: partial
        source_refs:
          - ref-agy-hooks-cmd-ref
          - ref-agy-hooks-locations
          - ref-agy-hooks-cl-plugin-list
          - ref-agy-hooks-cl-list-noconfig
          - ref-agy-hooks-cl-print-mode
          - ref-agy-hooks-cl-write-path
          - ref-agy-hooks-cl-empty-decision
---

本章讲的是 Antigravity CLI（可执行文件 `agy`）的 Hooks 机制。固定来源范围：官方文档快照（取于 2026-09-30 与 2026-12-12，未注明适用软件版本），以及官方仓库提交 77b1aad 中登记的 `CHANGELOG.md`、文档，以及提交 `c41a9ac` 的 CHANGELOG（1.5.27 与 1.5.30 两条与 Hook 决策相关的条目）；产品没有官方 npm 包，也没有版本映射，整章按 source_only 阅读。

本版的实质变化是**工具名换代**：2026-12-12 的官方 Hook 页把可被 matcher 匹配的工具整体换成了 `read_file`/`write_file`/`edit_file` 一代，并说明旧名（`view_file`、`write_to_file`、`replace_file_content`）不会被改写；同时公共输入字段补上 `hookEventName` 与 `cwd`，`PreToolUse` 的输入补上 `toolCall.id`、输出补上 `auto_approve` 决策与 `overwrite` 字段，官方页与 CHANGELOG 还给出两条与 Hook 决策相关的默认行为修复。上一版正文里的工具清单与 matcher 示例因此已经过时，本版按新快照重写。

同步点：Hooks 的官方页面是多形态共享页，同一页面内并列 Antigravity 2.0、Antigravity CLI、Antigravity IDE 三个 tab。本章只把 CLI tab 描述的机制写成 CLI 的机制；其余形态的内容（例如 IDE 的 Customizations 菜单、2.0 的 Settings 面板）仅在与 CLI 路径形成冲突对照时提及，并明确它不属于 CLI。页面中形如 `app_data_dir` 的占位符对三个形态分别解析到不同目录，CLI 取 `~/.gemini/antigravity-cli` [@ref-agy-hooks-locations]。

## Hook 配置入口与作用域 {#hooks-entry}

CLI 把 Hook 定义为「拦截 agent 动作」的机制：在动作执行前或执行后立即介入，用于跑 pre-flight 检查或 post-generation 格式化器（例如写文件后跑 `prettier`）[@ref-agy-hooks-locations]。

Hook 的配置文件是 `hooks.json`，可以从三个作用域加载 [@ref-agy-hooks-locations-20261212]：

| 作用域 | 位置 | 生效范围 |
| :-- | :-- | :-- |
| 工作区级 | 项目根目录下的 `.agents/hooks.json` | 仅在该项目内生效 |
| 全局级 | `~/.gemini/config/hooks.json` | 本机所有工作区 |
| 插件级 | 插件包内的 `hooks.json` | 随插件启用而生效 |

全局入口在 2026-12-12 的快照里被收紧：只有 `~/.gemini/config/hooks.json` 会被加载，写在 `~/.gemini/antigravity-cli/settings.json` 里的 hooks 不会被加载 [@ref-agy-hooks-locations-20261212]。本章此前引用的 2026-09-30 旧快照仍把 `settings.json` 列为可选位置 [@ref-agy-hooks-locations]，按新快照配置时不要再写进 `settings.json`。

插件级 Hook 的来源是插件包：插件目录把 `hooks.json` 列为可选组件，语义是「在工具调用前后执行 shell 命令的事件处理器」[@ref-agy-hooks-plugin-component]；安装后 CLI 把插件资产落到全局配置目录的 `~/.gemini/config/plugins/{plugin_name}/` [@ref-agy-skills-plugin-staging-20261124]。旧快照记录的 `~/.gemini/antigravity-cli/plugins/PLUGIN_NAME/` [@ref-agy-hooks-plugin-location] 已被这一路径取代。

文件格式是一个 JSON 对象，键是 Hook 名，值是「事件名到处理器数组」的映射 [@ref-agy-hooks-schema]。一个 Hook 名下的字段如下 [@ref-agy-hooks-fields-20261212]：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `enabled` | boolean | 可选。设为 `false` 可禁用该 Hook 而不删除定义，默认 `true` |
| `SessionStart` | array | 新会话开始、首次模型调用之前运行一次的处理器 |
| `PreToolUse` | array | 工具执行前运行的处理器 |
| `PostToolUse` | array | 工具完成后运行的处理器 |
| `PreInvocation` | array | 调用模型前运行的处理器 |
| `PostInvocation` | array | 每次模型调用完成后立即运行 |
| `Stop` | array | 执行循环终止时运行 |

2026-09-30 的旧快照字段表没有 `SessionStart` [@ref-agy-hooks-fields]；按旧表写 `hooks.json` 不会报错，但这个事件是新快照才有的第一方字段。

每个处理器（`hooks` 数组的元素）只有三个字段 [@ref-agy-hooks-handler]：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `type` | string | 可选，目前只支持 `"command"`，默认即 `"command"` |
| `command` | string | 必填，要执行的 shell 命令 |
| `timeout` | integer | 可选，超时秒数，默认 `30` |

matcher 只在 `PreToolUse` 与 `PostToolUse` 上有效 [@ref-agy-hooks-matcher-20261212]：

- 空串或 `*`：匹配所有工具；
- `run_command`：精确匹配该工具名；
- `run_command|read_file`：匹配两者之一；
- `call_mcp_tool|mcp_.*`：同时匹配默认懒加载的 MCP 工具调用（`call_mcp_tool`）与预加载的 MCP 工具（`mcp_{server}_{tool}`）；
- `browser_.*`：匹配任何以 `browser_` 开头的工具。

**旧工具名不会被自动改写。** 官方明确说明：matcher 按当前生效的工具名逐字比较（`read_file`、`write_file`、`edit_file`），并且**不会**把已退役的旧名（`view_file`、`write_to_file`、`replace_file_content`）改写成新名 [@ref-agy-hooks-matcher-20261212]。因此写在 matcher 里的 `view_file` 在当前版本上匹配不到任何调用——旧手册里的工具名已经整体换代，详见下一段的工具清单。`PreInvocation`、`PostInvocation`、`Stop` 的结构更简单——事件键下直接是处理器列表，matcher 被忽略 [@ref-agy-hooks-matcher] [@ref-agy-hooks-matcher-20261212]。

可被 matcher 匹配的工具名，官方按分类列全如下。**这份清单在 2026-12-12 的快照里整体换过一代**：文件类工具从 `view_file`/`write_to_file`/`replace_file_content`/`multi_replace_file_content`/`list_dir`/`find_by_name` 变成 `read_file`/`write_file`/`edit_file`，搜索类只剩 `search_web`，并新增了三个 MCP 相关工具（`call_mcp_tool`、`list_resources`、`read_resource`）[@ref-agy-hooks-tools-20261212] [@ref-agy-hooks-tools-exec-20261212]。旧版手册里的 `grep_search`、`read_url_content`、`list_permissions`、`ask_permission` 在新清单中已不存在 [@ref-agy-hooks-tools-20261212]。当前清单如下 [@ref-agy-hooks-tools-20261212] [@ref-agy-hooks-tools-exec-20261212] [@ref-agy-hooks-tools-agents-20261212]：

| 分类 | 工具名 | 出参（参数）|
| :-- | :-- | :-- |
| 文件与目录 | `read_file` | `Path`、`StartLine`（可选）、`EndLine`（可选）、`ByteOffset`（可选）|
| 文件与目录 | `write_file` | `Path`、`Content`、`Overwrite`（可选）、`Append`（可选）、`ArtifactMetadata`（可选）|
| 文件与目录 | `edit_file` | `Path`、`Target`、`Replacement`、`ArtifactMetadata`（可选）|
| 搜索与研究 | `search_web` | `query`、`domain`（可选）|
| 系统与执行 | `run_command` | `CommandLine`、`WaitMsBeforeAsync`、`IsDaemon`（可选）、`BypassSandbox`（可选）、`NotificationTimeoutSeconds`（可选）、`toolSummary`|
| 系统与执行 | `manage_task` | `Action`（`list`、`kill`、`status`、`send_input`）、`TaskId`（可选）、`Input`（可选）|
| 系统与执行 | `schedule` | `DurationSeconds`（可选）、`CronExpression`（可选）、`MaxIterations`（可选）、`TimerCondition`（可选）、`Prompt`、`IsDaemon`（可选）、`ExactTiming`（可选）|
| 系统与执行 | `call_mcp_tool` | `ServerName`、`ToolName`、`Arguments`（预加载的 MCP 工具以 `mcp_{server}_{tool}` 直接调用）|
| 系统与执行 | `list_resources` | `ServerName` |
| 系统与执行 | `read_resource` | `ServerName`、`Uri` |
| Agent 协作 | `invoke_subagent` | `Subagents`（含 `Prompt`、`Role`、`TypeName`、`Workspace`（可选）的规格数组）|
| Agent 协作 | `define_subagent` | `name`、`description`、`system_prompt`、`enable_mcp_tools`（可选）、`enable_write_tools`（可选）、`enable_subagent_tools`（可选）|
| Agent 协作 | `send_message` | `Recipient`、`Message` |
| Agent 协作 | `manage_subagents` | `Action`（`list`、`kill`、`kill_all`）、`ConversationIds`（可选）|
| 交互与媒体 | `ask_question` | `questions`（含 `question`、`options`、`is_multi_select` 的数组）|
| 交互与媒体 | `generate_image` | `Prompt`、`ImageName`、`ImagePaths`（可选）|

CLI 之外还有 `agy plugin` 子命令与 `/plugin` 斜杠命令用于管理插件（安装、启用、禁用、卸载），这些命令决定插件级 `hooks.json` 是否参与加载，但 Hook 的启用状态本身仍由上面的 `enabled` 字段与插件启用状态共同决定。

交互式检查入口是 TUI 内的 `/hooks` 命令，官方描述为「浏览已加载并激活的 pre-flight/post-format 脚本 Hook」[@ref-agy-hooks-cmd-ref]，文档把它列为 CLI 的检查方式 [@ref-agy-hooks-locations]。另外，CLI 的应用数据目录占位符在 Hook 载荷里解析为 `~/.gemini/antigravity-cli`，而 ACP 形态的 IDE 集成（JetBrains 系列、Android Studio、Zed 以及自定义 `agy acp` 客户端）使用同一套 Hook 位置与执行模型 [@ref-agy-hooks-cli-locations-20261212]。

## 第一方事件与触发时点 {#hooks-events}

第一方事件共六个，触发时点与 matcher 目标如下 [@ref-agy-hooks-events-20261212]：

| 事件 | 触发时点 | matcher 目标 |
| :-- | :-- | :-- |
| `SessionStart` | 新会话开始、首次模型调用之前触发一次 | 不适用（忽略 matcher）|
| `PreToolUse` | 工具执行之前 | 工具名（如 `run_command`）|
| `PostToolUse` | 工具完成之后 | 工具名 |
| `PreInvocation` | 调用模型之前 | 不适用（忽略 matcher）|
| `PostInvocation` | 每次模型调用完成之后立即 | 不适用（忽略 matcher）|
| `Stop` | 执行循环终止时 | 不适用（忽略 matcher）|

字段表对六个事件的描述与此一致：`SessionStart` 的处理器在新会话开始、首次模型调用之前运行一次，`PreInvocation` 在 Antigravity 调用模型前运行，`PostInvocation` 在每次模型调用完成后立即运行，`Stop` 在执行循环终止时运行 [@ref-agy-hooks-fields-20261212]。2026-09-30 的旧快照只列五个事件、没有 `SessionStart` [@ref-agy-hooks-events] [@ref-agy-hooks-fields]。

「同名的插件事件是否另有来源」：插件自带 `hooks.json`，官方把它定义为「在工具调用前后执行 shell 命令的事件处理器」[@ref-agy-hooks-plugin-component]，即插件级文件与工作区/全局用的是同一份格式与同类事件处理器，而不是另立一套文件格式；但固定来源没有单独定义「插件专属事件名或触发时点」，也没有逐项声明插件级支持哪些事件，因此插件级的事件集合只能按同一格式理解（属推断，未在来源中逐项声明）。差别在于加载作用域随插件启用与否。`/hooks` 命令的列举范围包含插件内置的 `hooks.json`：仓库 CHANGELOG 记录过它曾经漏列插件内的 Hook，后已修复为把启用插件捆绑的 Hook 一并列出 [@ref-agy-hooks-cl-plugin-list]。文档本身没有单独为「插件事件」定义名称或额外触发时点，因此除作用域外，固定来源没有给出插件 Hook 与其它两个作用域在事件语义上的差异。

边界提醒：`SessionStart`、`PreInvocation`、`PostInvocation`、`Stop` 的 matcher 被忽略 [@ref-agy-hooks-events-20261212]，不要指望用 matcher 过滤这类事件。

## 输入、输出与阻断契约 {#hooks-contract}

Hook 通过 stdin 收 JSON、通过 stdout 回 JSON，字段名用 camelCase [@ref-agy-hooks-common-input]。

所有 Hook 都会在 stdin 收到以下公共系统元数据字段 [@ref-agy-hooks-common-input]：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `conversationId` | string | 当前 agent 会话的唯一 UUID |
| `workspacePaths` | 字符串数组 | 用户挂载工作区的绝对目录路径 |
| `transcriptPath` | string | 持久化 `transcript.jsonl` 会话日志的绝对路径 |
| `artifactDirectoryPath` | string | 存放会话产物与截图的目录绝对路径 |
| `modelName` | string | 处理本次调用的模型标识（如 `gemini-3.6-flash-medium`）|
| `lastUserInput` | string | 会话中最近一次用户提示 |
| `hookEventName` | string | 正在运行的事件名，按 `hooks.json` 里的写法给出（例如 `"PreToolUse"`）|
| `cwd` | string | agent 执行命令时的默认工作目录（**不是** Hook 进程自己的工作目录）；会话没有工作区时为空字符串 |

关于工作目录与敏感内容：2026-12-12 的快照补上了 `cwd` 字段，但它的含义被限定为「agent 执行命令时的默认工作目录，而不是 Hook 进程自己的工作目录」，会话没有工作区时为空 [@ref-agy-hooks-common-input-20261212]。因此 Hook 进程自身在哪个目录启动、拿到哪些环境变量，官方页面仍然没有写明；`command` 只是「要执行的 shell 命令」[@ref-agy-hooks-handler]。换言之，输入通道（stdin JSON）里的工作目录是明确的，进程环境与进程 cwd 仍不是。`transcriptPath` 指向完整会话日志、`workspacePaths` 暴露工作区绝对路径，这属于会传给 Hook 的敏感面；文档没有说明对这些内容做脱敏、白名单或访问控制，需要运行观察才能判定实际边界。因此 `hooks.input` 记为 partial。

各事件的具体输入与输出如下。

**SessionStart（新会话开始）** [@ref-agy-hooks-sessionstart-20261212]。输入只有公共字段；输出可选 `injectSteps`，把步骤注入会话轨迹开头，schema 与 `PreInvocation` 的注入步相同 [@ref-agy-hooks-sessionstart-20261212]。旧快照没有这个事件 [@ref-agy-hooks-events]。

**PreToolUse（工具执行前）** [@ref-agy-hooks-pretooluse-in]。输入：
- `toolCall`：被提案的工具调用详情，含 `toolCall.id`（本次工具调用 ID，与 `PostToolUse` 里同一次调用的 `id` 对应）、`toolCall.name`（工具名）与 `toolCall.args`（传给工具的实参对象）[@ref-agy-hooks-pretooluse-in-20261212]；
- `stepIdx`：当前步骤在轨迹中的 0 基索引；
- 以及全部公共字段（含 `hookEventName` 与 `cwd`）[@ref-agy-hooks-pretooluse-in-20261212]。

输出（stdout）[@ref-agy-hooks-pretooluse-out] [@ref-agy-hooks-pretooluse-in-20261212]：
- `decision`（必填）：`allow` 直接放行并交给下一个 Hook 或默认策略；`auto_approve` 在默认策略本会提问时自动批准、但仍尊重用户显式配置的规则；`deny` 立即硬阻断；`ask` 弹确认但尊重「Always Allow」设置；`force_ask` 总是弹确认、忽略已缓存权限；`deny_unless_prior_grant` 除非该资源曾获用户授权否则拒绝；
- `reason`（可选）：展示给 agent 或用户的决策解释；
- `overwrite`（可选）：要合并进 `toolCall.args` 的替换参数（顶层浅合并）；参数被改动时，工具结果前会加一条说明哪些键被改的通知；
- `permissionOverrides`（可选）：资源字符串数组（例如 `read_file(/path)`、`command(args)`），用于覆盖默认工具权限。这是文档明说的「可修改」通道之一。

**缺字段时的默认行为在 2026-12-12 前后不同。** CHANGELOG 记录过一次修复：`hooks.json` 里的 `PreToolUse` Hook 若以退出码 `0` 结束、但输出的 JSON 没有 `decision`（例如 `{}`，或只带 `overwrite`、`reason` 的载荷），此前会被当作**拒绝**工具调用，修复后改为默认按 `"allow"` 走正常权限检查；显式的旧式拒绝字段与组织强制要求的 Hook 仍然保持 fail-closed [@ref-agy-hooks-changelog-pretooluse-default-20261212]。也就是说「Hook 没写 decision」现在等于放行而不是阻断。

**PostToolUse（工具完成后）** [@ref-agy-hooks-posttooluse]。输入：`toolCall`（含 `name` 与 `args`）、`stepIdx`、可选 `error`（失败时的运行时错误信息，成功为空），以及公共字段。输出固定为空的 JSON 对象 `{}`——该事件没有可写回决策的字段，属于「观察」而非「介入」。

**PreInvocation（调用模型前）** [@ref-agy-hooks-preinvocation]。输入：`invocationNum`（模型调用序号，从 0 开始）、`initialNumSteps`（当前轨迹中的步骤数），以及公共字段。输出：可选 `injectSteps`，在调用模型前注入轨迹；注入步的形态三选一——`toolCall`（要执行的工具调用）、`userMessage`（用户消息）、`ephemeralMessage`（临时系统消息）。

**PostInvocation（每次模型调用完成后）** [@ref-agy-hooks-postinvocation]。输入与 `PreInvocation` 相同。输出：可选 `injectSteps`（注入时机改为调用完成后，schema 同前）；可选 `terminationBehavior`——`force_continue` 强制循环继续，`terminate` 强制循环终止，空串或省略走默认行为。

**Stop（执行循环终止时）** [@ref-agy-hooks-stop-in]。输入：`executionNum`、`terminationReason`（如 `model_stop`、`max_steps_exceeded`、`error`）、可选 `error`、必填 `fullyIdle`（true 表示 agent 完全结束且所有后台/异步任务已完成，false 表示仍有后台任务在跑）。输出 [@ref-agy-hooks-stop-out]：必填 `decision`——设为 `continue` 可阻止 agent 停止并重新进入执行循环，任何其它值都允许停止；可选 `reason`——当 `decision` 为 `continue` 时，该文本作为系统消息注入会话。

退出码与异常：官方契约通篇只用 stdin/stdout 的 JSON 表达「继续、修改、阻断」，`PreToolUse` 与 `Stop` 的阻断语义分别由 `decision` 的 `deny` 与 `continue` 承载 [@ref-agy-hooks-pretooluse-out] [@ref-agy-hooks-stop-out]，`PostInvocation` 由 `terminationBehavior` 承载 [@ref-agy-hooks-postinvocation]。`decision` 为 `ask` 或 `force_ask` 时，`reason` 会进入工具审批提示：CHANGELOG 记录审批提示会加一行 `Reason:`，其中一个典型来源正是「某个 Hook 标记了该动作」[@ref-agy-hooks-cl-approval]。文档没有写明非零退出码、stdout 非 JSON、stderr 内容的处理规则，这也是 `hooks.output` 记为 partial 的原因；已知的异常处置只有 CHANGELOG 记录的一处——Hook 引发 panic 时被捕获而不再让 CLI 崩溃（见下一节）。

## 顺序、并发、超时与失败 {#hooks-order}

顺序：CHANGELOG 记录过一次顺序修正——`hooks.json` 里定义的 Hook 现在先于内建的终止检查运行，这样 `PostInvocation` Hook 能观察到一轮对话的最后一次调用，`Stop` Hook 也才真正可达，而不是被内建检查挡在后面 [@ref-agy-hooks-cl-order]。这条说明了两点：Hook 与内建终止逻辑之间有先后关系，且该关系曾是有歧义的实现细节，需要以运行观察为准。

同一事件下多个处理器的排列顺序、是否并发执行、是否对同一操作重复触发，文档没有说明。可观察的相关记录有两处：其一，`PostToolUse` 曾被修成不再在非工具步骤（用户输入、模型回复）上触发，修好之前它会忽略配置的 matcher [@ref-agy-hooks-cl-posttooluse-matcher]，说明「只是配置了 matcher」不等于实现一定按 matcher 过滤；其二，CHANGELOG 提到把 agent 执行收敛到单一执行路径后工具、Hook、prompt 行为更一致 [@ref-agy-hooks-cl-single-path]，暗示顺序与触发点会随版本变化。

超时：处理器可配 `timeout`（秒，默认 30）[@ref-agy-hooks-handler]。超时后 Hook 是被杀死、被忽略还是让操作失败，文档没有写明。

失败处理：`PostToolUse` 会把工具失败信息以 `error` 字段传给 Hook [@ref-agy-hooks-posttooluse]；对 Hook 自身失败，已知记录是 Hook 的 panic 被捕获、不再导致 CLI 崩溃 [@ref-agy-hooks-cl-panic]，以及 `Stop` Hook 反复返回继续会被限制——连续继续达到一个可配置次数后 Hook 不能再阻断，该轮正常结束 [@ref-agy-hooks-cl-stop-cap]。后者说明「一直返回 continue 的 Stop Hook」有内置上限，但上限的具体值与配置位置未在文档中给出。

因此 `hooks.order` 记为 partial：顺序（相对内建检查）与超时默认值、Stop 阻断上限、panic 捕获有出处；同一事件内多处理器的排序与并发、重复触发去重规则没有出处。

## 生效条件：启用、信任与预算 {#hooks-conditions}

逐 Hook 的开关是 `enabled` 字段：设为 `false` 即禁用该 Hook 而不必删除定义，默认 `true` [@ref-agy-hooks-fields]。

插件级 Hook 还受插件启用状态影响。CHANGELOG 记录过「已禁用插件仍在运行其 Hook」的问题，修复后禁用插件不再贡献 Hook 等定制内容——出问题的 Hook 会随插件关闭而停止，否则它甚至会拖坏文件编辑工具 [@ref-agy-hooks-cl-plugin-disable]。

工作区信任影响工作区级 Hook 的加载：`.agents/hooks.json`（工作区根目录）在信任该目录之后才加载；修复做法是每当工作区集合变化就重新加载 Hook [@ref-agy-hooks-cl-trust-reload]。也就是说「信任」既是 Hook 生效的前置条件，也是触发一次重载的时机。

定制内容的 token 预算截断也会影响 Hook：CHANGELOG 记录过在截断激活时 `hooks.json` 配置被静默丢弃的修复 [@ref-agy-hooks-cl-truncation]，说明存在一个会裁掉定制内容的预算机制，Hook 定义属于被裁对象。

**Hook 的决策还要受工具本身有没有静态权限资源影响。** CHANGELOG 记录过一条修复：`PreToolUse` Hook 返回 `ask`、`force_ask`、`deny_unless_prior_grant` 或 `deny` 时，如果被调用的工具没有对应的静态权限资源，这些决策此前会被**静默放行**；修复后，交互式会话会弹出一次性审批，而 headless（`-p`）或自主运行则直接拒绝 [@ref-agy-hooks-changelog-pretooluse-ask-20261212]。反过来，只带 `overwrite` 而没有 `decision` 的载荷现在按放行处理（见「输入、输出与阻断契约」节）。两条规则合起来给出排查口径：**Hook 想拦住某个工具，必须确保该工具有对应的权限资源，并且明确写出 `decision`**。

文档层面没有把权限（permissions）或沙箱（sandbox）写成 Hook 的生效条件：登记的 permissions 页与 sandbox 页均未出现 Hook 相关条目，Hooks 页也没有提到权限/沙箱对 Hook 的限制。因此 `hooks.conditions` 记为 partial——启用字段、插件启用、工作区信任、token 预算截断均有出处；Hook 是否受工具权限体系或沙箱约束、以及 Hook 命令本身是否在沙箱内执行，文档未说明，需运行观察。

## 诊断与生效时机 {#hooks-diagnostics}

检查入口：
- TUI 内 `/hooks` 命令，官方描述为浏览已加载并激活的 pre-flight/post-format 脚本 Hook [@ref-agy-hooks-cmd-ref]；文档把它列为 CLI 的检查方式 [@ref-agy-hooks-locations]。
- `/hooks` 的列举范围覆盖插件内置 Hook：曾漏列，已修为把启用插件捆绑的 `hooks.json` 一并列出 [@ref-agy-hooks-cl-plugin-list]。
- 未显式指定 agent 配置时，`/hooks` 与 `/skills`、`/plugins`、`/agents` 曾误报「找不到定制内容」，修复方式是在列举视图挂载内建定制内容 [@ref-agy-hooks-cl-list-noconfig]。
- 非交互场景（print 模式）中 `/hooks` 可被直接回答：`-p "/hooks"` 会每行输出一条 tab 分隔记录，`--output-format json` 或 `stream-json` 下输出结构化载荷，且不启动 agent 回合、不消耗配额、不留会话 [@ref-agy-hooks-cl-print-mode]。

执行与失败的可见性：
- `PostToolUse` 的输入带 `error` 字段，是判断「工具为何失败」的入口。
- `PreToolUse` 返回空 decision 会导致权限管理器报「unknown pre-tool hook decision」类错误，CHANGELOG 记录已改为安全处理空 decision 字符串 [@ref-agy-hooks-cl-empty-decision]——排查 Hook 输出的第一步应是确认它返回了合法 JSON 与合法 `decision`。

配置修改何时生效：
- 工作区级 Hook 在信任目录、且工作区集合变化时重载 [@ref-agy-hooks-cl-trust-reload]，所以「信任后仍不生效」应优先怀疑未触发重载。
- `/hooks` 写配置的落点曾被修正：不再写到 `~/.gemini/antigravity-cli/hooks.json`，而是共享的 `~/.gemini/config/hooks.json`，以保证 TUI 与后端同步 [@ref-agy-hooks-cl-write-path]；排查「命令改了配置但后端没读到」时要核对这个路径。
- 逐文件热更新的语义未在文档中写明：`hooks.json` 被编辑后是否需要重开会话或触发工作区变化才生效，没有出处。因此 `hooks.diagnostics` 记为 partial——发现/列表/print 模式/重载时机有出处，单文件编辑的热加载边界需运行观察。
