---
schema_version: 3
record_kind: production
edition_id: antigravity-cli-mcp-v4
harness_id: antigravity
topic: mcp
title: Antigravity CLI 的 MCP 配置、传输、认证、能力与诊断
sections:
  - section_id: mcp-entry
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-entry-locations
      - ref-agy-mcp-interactive-20261212
      - ref-agy-mcp-cli-subcommands-20261212
      - ref-agy-mcp-cli-flags-20261212
      - ref-agy-mcp-sdk-20261212
      - ref-agy-mcp-structure
      - ref-agy-mcp-interactive
      - ref-agy-mcp-changelog-subcommands
      - ref-agy-mcp-plugin-components
      - ref-agy-mcp-plugin-dir
      - ref-agy-mcp-plugin-locations
      - ref-agy-mcp-changelog-namespacing
      - ref-agy-mcp-settings-custom
      - ref-agy-mcp-subagent-field
      - ref-agy-mcp-changelog-subagent-mcp
      - ref-agy-mcp-changelog-plugin-config
      - ref-agy-mcp-locations-20261124
  - section_id: mcp-definition
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-properties
      - ref-agy-mcp-properties-20261124
      - ref-agy-mcp-tool-fields-20261124
      - ref-agy-mcp-timeouts-20261124
      - ref-agy-mcp-remote-transport-20261124
      - ref-agy-mcp-structure
      - ref-agy-mcp-changelog-parsing
      - ref-agy-mcp-changelog-bom
      - ref-agy-mcp-changelog-malformed
      - ref-agy-mcp-changelog-schema
      - ref-agy-mcp-changelog-schema-alt
      - ref-agy-mcp-changelog-panel-fields
      - ref-agy-mcp-changelog-url
      - ref-agy-mcp-entry-remote-note
  - section_id: mcp-transport
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-entry-locations
      - ref-agy-mcp-remote-transport-20261212
      - ref-agy-mcp-entry-remote-note
      - ref-agy-mcp-properties
      - ref-agy-mcp-remote-transport-20261124
      - ref-agy-mcp-changelog-subcommands
      - ref-agy-mcp-cli-flags-20261212
  - section_id: mcp-auth
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-google
      - ref-agy-mcp-google-adc-scope-20261212
      - ref-agy-mcp-oauth
      - ref-agy-mcp-oauth-20261124
      - ref-agy-mcp-oauth-order-20261124
      - ref-agy-mcp-cimd-20261124
      - ref-agy-mcp-oauth-tokens
      - ref-agy-mcp-headers
      - ref-agy-mcp-properties
      - ref-agy-mcp-changelog-oauth-code
      - ref-agy-mcp-changelog-oauth-spec
      - ref-agy-mcp-changelog-oauth-200
      - ref-agy-mcp-cli-authenticate-20261212
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-interactive
      - ref-agy-mcp-interactive-20261212
      - ref-agy-mcp-dynamic-tools-20261212
      - ref-agy-mcp-properties
      - ref-agy-mcp-changelog-background-load
      - ref-agy-mcp-changelog-timeout-connect
      - ref-agy-mcp-changelog-timeout-launch
      - ref-agy-mcp-changelog-timeout-bounded
      - ref-agy-mcp-changelog-reconnect
      - ref-agy-mcp-changelog-plugin-startup
      - ref-agy-mcp-changelog-plugin-cwd
      - ref-agy-mcp-changelog-process-leak
      - ref-agy-mcp-changelog-disable-path
      - ref-agy-mcp-timeouts-20261124
      - ref-agy-mcp-lazy-eager-20261124
      - ref-agy-mcp-schema-cache-20261124
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-concept
      - ref-agy-mcp-custom-tools
      - ref-agy-mcp-lazy-eager-20261124
      - ref-agy-mcp-schema-cache-20261124
      - ref-agy-mcp-apps-20261124
      - ref-agy-mcp-changelog-progress
      - ref-agy-mcp-changelog-background-tool
      - ref-agy-mcp-changelog-read-resource
      - ref-agy-mcp-changelog-resource-embedded
      - ref-agy-mcp-changelog-schema
      - ref-agy-mcp-eager-tool-names-20261212
      - ref-agy-mcp-tool-fields-20261124
      - ref-agy-mcp-properties-20261124
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-permissions
      - ref-agy-mcp-perms-file
      - ref-agy-mcp-perms-actions
      - ref-agy-mcp-perms-wildcard
      - ref-agy-mcp-properties
      - ref-agy-mcp-properties-20261124
      - ref-agy-mcp-tool-fields-20261124
      - ref-agy-mcp-changelog-namespacing
      - ref-agy-mcp-changelog-admin
      - ref-agy-mcp-changelog-tool-summary
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs:
      - ref-agy-mcp-interactive
      - ref-agy-mcp-slash-command
      - ref-agy-mcp-changelog-subcommands
      - ref-agy-mcp-changelog-malformed
      - ref-agy-mcp-changelog-disable-path
      - ref-agy-mcp-settings-custom
      - ref-agy-mcp-troubleshooting-quickref
      - ref-agy-mcp-timeouts-20261124
      - ref-agy-mcp-schema-cache-20261124
      - ref-agy-mcp-interactive-20261212
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry
        status: answered
        source_refs:
          - ref-agy-mcp-entry-locations
          - ref-agy-mcp-interactive-20261212
          - ref-agy-mcp-cli-subcommands-20261212
          - ref-agy-mcp-cli-flags-20261212
          - ref-agy-mcp-sdk-20261212
          - ref-agy-mcp-structure
          - ref-agy-mcp-changelog-subcommands
          - ref-agy-mcp-plugin-components
          - ref-agy-mcp-plugin-dir
          - ref-agy-mcp-plugin-locations
          - ref-agy-mcp-changelog-namespacing
          - ref-agy-mcp-settings-custom
          - ref-agy-mcp-subagent-field
          - ref-agy-mcp-changelog-subagent-mcp
          - ref-agy-mcp-changelog-plugin-config
          - ref-agy-mcp-locations-20261124
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-definition
        status: partial
        source_refs:
          - ref-agy-mcp-properties
          - ref-agy-mcp-properties-20261124
          - ref-agy-mcp-tool-fields-20261124
          - ref-agy-mcp-timeouts-20261124
          - ref-agy-mcp-remote-transport-20261124
          - ref-agy-mcp-structure
          - ref-agy-mcp-changelog-parsing
          - ref-agy-mcp-changelog-bom
          - ref-agy-mcp-changelog-malformed
          - ref-agy-mcp-changelog-schema
          - ref-agy-mcp-changelog-schema-alt
          - ref-agy-mcp-changelog-panel-fields
          - ref-agy-mcp-changelog-url
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport
        status: answered
        source_refs:
          - ref-agy-mcp-entry-locations
          - ref-agy-mcp-remote-transport-20261212
          - ref-agy-mcp-properties
          - ref-agy-mcp-remote-transport-20261124
          - ref-agy-mcp-changelog-subcommands
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-auth
        status: answered
        source_refs:
          - ref-agy-mcp-google
          - ref-agy-mcp-google-adc-scope-20261212
          - ref-agy-mcp-oauth
          - ref-agy-mcp-oauth-20261124
          - ref-agy-mcp-oauth-order-20261124
          - ref-agy-mcp-cimd-20261124
          - ref-agy-mcp-oauth-tokens
          - ref-agy-mcp-headers
          - ref-agy-mcp-properties
          - ref-agy-mcp-changelog-oauth-code
          - ref-agy-mcp-changelog-oauth-spec
          - ref-agy-mcp-changelog-oauth-200
          - ref-agy-mcp-cli-authenticate-20261212
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: answered
        source_refs:
          - ref-agy-mcp-dynamic-tools-20261212
          - ref-agy-mcp-properties
          - ref-agy-mcp-changelog-background-load
          - ref-agy-mcp-changelog-timeout-connect
          - ref-agy-mcp-changelog-timeout-launch
          - ref-agy-mcp-changelog-timeout-bounded
          - ref-agy-mcp-changelog-reconnect
          - ref-agy-mcp-changelog-plugin-startup
          - ref-agy-mcp-changelog-plugin-cwd
          - ref-agy-mcp-changelog-process-leak
          - ref-agy-mcp-changelog-disable-path
          - ref-agy-mcp-timeouts-20261124
          - ref-agy-mcp-lazy-eager-20261124
          - ref-agy-mcp-schema-cache-20261124
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: partial
        source_refs:
          - ref-agy-mcp-concept
          - ref-agy-mcp-custom-tools
          - ref-agy-mcp-lazy-eager-20261124
          - ref-agy-mcp-schema-cache-20261124
          - ref-agy-mcp-apps-20261124
          - ref-agy-mcp-changelog-progress
          - ref-agy-mcp-changelog-background-tool
          - ref-agy-mcp-changelog-read-resource
          - ref-agy-mcp-changelog-resource-embedded
          - ref-agy-mcp-eager-tool-names-20261212
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: answered
        source_refs:
          - ref-agy-mcp-permissions
          - ref-agy-mcp-perms-file
          - ref-agy-mcp-perms-actions
          - ref-agy-mcp-perms-wildcard
          - ref-agy-mcp-properties
          - ref-agy-mcp-properties-20261124
          - ref-agy-mcp-tool-fields-20261124
          - ref-agy-mcp-changelog-namespacing
          - ref-agy-mcp-changelog-admin
          - ref-agy-mcp-changelog-tool-summary
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: answered
        source_refs:
          - ref-agy-mcp-interactive-20261212
          - ref-agy-mcp-slash-command
          - ref-agy-mcp-changelog-subcommands
          - ref-agy-mcp-changelog-malformed
          - ref-agy-mcp-changelog-disable-path
          - ref-agy-mcp-settings-custom
          - ref-agy-mcp-troubleshooting-quickref
          - ref-agy-mcp-timeouts-20261124
          - ref-agy-mcp-schema-cache-20261124
---

本章的固定来源是官方文档快照与官方仓库快照：旧文档取于 2026-09-30，`mcp.md` 另有 2026-11-24 的新快照；两者都不含适用软件版本号。仓库固定在提交 77b1aad，只含登记文档、CHANGELOG 与示例，没有产品源码。Antigravity CLI 没有官方 npm 包，因此本章不含版本映射，按 source_only 阅读。官方 MCP 页是多形态共享页，同一页里 Antigravity 2.0、Antigravity CLI、Antigravity IDE 各有一块 tab 内容；本章只把 CLI tab 描述的机制写成 CLI 的机制，2.0 的设置界面与 IDE 的 MCP Store 只作为对照说明，不作为 CLI 能力。

本版新增的 CHANGELOG 条目（1.2.15）固定在提交 `65a3c69`；2026-11-24 的 `mcp.md` 快照用于补充字段表、超时、工具加载、OAuth 与 MCP Apps，其余小节沿用上一版的固定来源范围（文档快照 2026-09-30、提交 `77b1aad`）。本版再引入 2026-12-12 的 `mcp.md` 快照，补齐四件事：`/mcp` 面板的分组、状态徽标与键位操作；`agy mcp` 子命令族与 `add` 的标志的官方写法；远程传输把 `sseUrl` 也列入不再支持的字段；以及工具清单随 `notifications/tools/list_changed` 热更新、Google ADC 只在可信域名下附带这两条机制。同一页的 SDK 小节改成 `mcp_servers=[...]` 配置，并声明 SDK 不再自动加载 `mcp_config.json`——该小节属 SDK 界面，本章只在边界说明里引用。

## 配置入口与作用域 {#mcp-entry}

Antigravity CLI 支持本地 stdio 进程与远程主机两类 MCP server。最直接的入口是在提示面板输入 `/mcp` 回车，打开交互式 MCP Manager 面板：它会重新加载配置，并把 server 按 **Configured**（`~/.gemini/config/mcp_config.json`）与 **Plugins**（`~/.gemini/config/plugins`）分组列出，逐项显示连接状态（`✓` 已连接、`initializing...` 初始化中、`✗` 出错、`-` 已禁用）、认证徽标（`[Authed]` 或 `[Auth Needed]`）以及启用的工具数量 [@ref-agy-mcp-interactive-20261212]。面板内的键位也有明确约定：上下键选择 server，回车打开或确认行内操作菜单，左右键在操作之间循环——**Restart**（重连并重载，或启用并启动已禁用的 server）、**Disable**/**Enable**（切换 `mcp_config.json` 里的 `disabled` 而不删除配置）、**Authenticate**（走 OAuth 登录流程，远程终端里可直接粘贴授权码）与 **Sign Out**（清除已保存的 OAuth token），Esc 关闭菜单或退出面板 [@ref-agy-mcp-interactive-20261212]。配置本身分成「sparse」的全局与工作区文件：全局在 `~/.gemini/config/mcp_config.json`，工作区在项目下的 `.agents/mcp_config.json`，两者都只放一个 `mcpServers` 对象 [@ref-agy-mcp-entry-locations] [@ref-agy-mcp-structure]。

除手工编辑外，`agy mcp` 子命令族现在被官方 MCP 页直接写明（此前只有 CHANGELOG 记录）：`agy mcp add [flags] {name} {commandOrUrl} [args...]` 新增或更新 `~/.gemini/config/mcp_config.json` 里的 server，`agy mcp remove {name}` 移除，`agy mcp list` 列出全部 server 及其传输类型、状态与命令或 URL，`agy mcp enable {name}` 启用，`agy mcp disable {name}` 禁用（插件提供的 server 也可禁用，条目不删除）[@ref-agy-mcp-cli-subcommands-20261212]。`agy mcp add` 的标志有四个：`-t`/`--type {stdio|http}` 指定传输类型（默认 `stdio`，目标以 `http://` 或 `https://` 开头时自动识别为 `http`）、`-e`/`--env {KEY=value}` 给本地 stdio server 设置环境变量（可重复）、`-H`/`--header {Key: Value}` 给远程 http server 附加请求头（可重复，接受 `Key: Value` 或 `Key=Value`），以及 `--` 用来停止解析标志，让以 `-` 开头的参数原样传给 stdio server 的可执行文件 [@ref-agy-mcp-cli-flags-20261212]。CHANGELOG 里的旧记录与这套官方说明一致 [@ref-agy-mcp-changelog-subcommands]。设置面板里确实有一个管理入口，但它属于 Antigravity 2.0：那里的全局设置把 MCP server、自定义 Skill 与插件归在「Customizations」分类下；CLI 没有这套图形面板，CLI 侧用的是 `agy mcp` 子命令与 `/mcp` 面板。[@ref-agy-mcp-settings-custom]

| 来源 | 位置 / 入口 | 生效范围 |
| --- | --- | --- |
| 全局文件 | `~/.gemini/config/mcp_config.json` | 该工作站所有工作区 |
| 工作区文件 | 当前项目 `.agents/mcp_config.json` | 仅该项目 |
| `/mcp` 管理器 | 交互 TUI 面板 | 当前会话 |
| `agy mcp` 子命令 | 命令行 | 用户级 `mcp_config.json` |
| 插件携带 | 插件目录内可选 `mcp_config.json` | 插件启用范围 |
| 子代理 | 定义文件 frontmatter `mcpServers` | 该子代理 |

插件是第三个来源：一个插件目录可含可选的 `mcp_config.json` 来声明外部工具 server [@ref-agy-mcp-plugin-components]，目录结构与 `plugin.json`、`hooks.json`、`skills/`、`agents/`、`rules/` 同级出现 [@ref-agy-mcp-plugin-dir]；2026-11-24 的 MCP 页也明确「启用的插件可以添加 MCP server，定义在插件的 `{plugin-root}/mcp_config.json`」 [@ref-agy-mcp-locations-20261124]。手工安装时插件放工作区 `.agents/plugins/`（仅该项目生效）或全局 `~/.gemini/config/plugins/`（所有工作区生效）[@ref-agy-mcp-plugin-locations]。插件自带的 server 与用户或其它插件的 server 同名时会冲突，宿主已用 `{PLUGIN}_{SERVER}` 形式给插件 server 加命名空间 [@ref-agy-mcp-changelog-namespacing]；插件 server 还会先保持禁用，直到你显式启用——这一点在仓库 CHANGELOG 中针对放在 `~/.gemini/config/plugins` 且需要配置变量的插件记录过 [@ref-agy-mcp-changelog-plugin-config]。子代理也能带自己的 server：Markdown 定义文件的 frontmatter 有 `mcpServers`（`object[]`，默认空）字段 [@ref-agy-mcp-subagent-field]；用 `enable_mcp_tools: true` 创建的子代理会继承父代理已配置的 MCP server [@ref-agy-mcp-changelog-subagent-mcp]。

缺口：固定来源没有给出全局文件与工作区文件同名 server 的优先级、合并或覆盖规则，也没有说明同一 server 在多个作用域同时出现时如何取舍；这需要运行观察。本节只列可见入口，不推断优先级。

**顺带说明 SDK 那一栏的边界。** 同一页面的 Antigravity SDK 小节（Python 界面，不是 CLI）现在写的是：在 Python 应用里用 `mcp_servers=[...]` 在 `LocalAgentConfig`（或其它 `AgentConfig` 子类）上配置 server，本地 stdio 用 `McpStdioServer`、远程 Streamable HTTP 用 `McpStreamableHttpServer`，并且**不会**自动加载用户级 `~/.gemini/config/mcp_config.json` 或工作区的 `.agents/mcp_config.json` [@ref-agy-mcp-sdk-20261212]。这一栏属于 SDK 界面，因此不计入本章的 CLI 答案；此处列出是因为旧版页面曾写「SDK 会自动发现工作区的 `.agents/mcp_config.json`」，该说法已被上游改掉，避免把 SDK 行为误当成 CLI 行为。

## Server 定义、字段与变量展开 {#mcp-definition}

一个 server 条目写在 `mcpServers` 对象下，键是 server 名，值是该 server 的字段集合 [@ref-agy-mcp-structure]。官方 MCP 页给出完整字段表 [@ref-agy-mcp-properties]：

| 字段 | 类型 | 必需 | 用途与生效条件 |
| --- | --- | --- | --- |
| `command` | string | stdio 必填 | 本地 `stdio` server 的可执行文件路径或命令名 |
| `serverUrl` | string | 远程必填 | 远程 Streamable HTTP server 的端点 URL；也可写 `url` |
| `args` | string[] | 否 | stdio 传输的命令行参数，默认 `[]` |
| `env` | object | 否 | stdio server 进程的环境变量，默认 `{}` |
| `cwd` | string | 否 | stdio server 的工作目录 |
| `headers` | object | 否 | 远程 server 的自定义 HTTP 头，默认 `{}` |
| `authProviderType` | string | 否 | 认证提供方，支持 `google_credentials`（Google ADC） |
| `oauth` | object | 否 | 手动 OAuth 凭据 `clientId`、可选 `clientSecret` |
| `disabled` | boolean | 否 | 临时禁用该 server 而不删配置，默认 `false` |
| `enabledTools` | string[] | 否 | 只向 agent 暴露列出的工具；设置后该 server 的其余工具隐藏 |
| `disabledTools` | string[] | 否 | 对模型隐藏的工具名，默认 `[]` |
| `tools` | object | 否 | 按工具名设置 `eager`（是否预注册）与 `background`（`"off"` / `"always"`） |
| `timeoutSeconds` | integer | 否 | 连接、列工具与每次工具调用的超时；默认每次工具调用 180 秒、连接 300 秒，负值关闭两者 |

上表来自 2026-11-24 的 MCP 页；旧快照只列到 `disabledTools`，新快照补上 `enabledTools`、`tools` 与 `timeoutSeconds`，并把 `serverUrl` 明确为 Streamable HTTP（同时接受 `url` 别名）[@ref-agy-mcp-properties-20261124] [@ref-agy-mcp-tool-fields-20261124] [@ref-agy-mcp-timeouts-20261124]。

同一文件里 stdio 与远程 server 可以并存，下面这段官方示例同时放了一个 stdio 的 `sqlite-explorer`（用 `command`/`args`/`env`）与一个远程的 `my-remote-server`（用 `serverUrl`/`headers`）[@ref-agy-mcp-structure]：

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      }
    },
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

这段示例里的凭据一律是占位值；实际使用请换成你自己的 token，且不要把真实凭据写进共享文件。

解析行为由多处来源共同描述。配置文件允许单行 `//` 注释、多行 `/* */` 注释与尾随逗号，CHANGELOG 记录过解析失败随后修复 [@ref-agy-mcp-changelog-parsing]；Windows 上以 UTF-8 BOM 保存的 MCP JSON 也能解析 [@ref-agy-mcp-changelog-bom]；一条畸形条目不会拖垮其余 server，而是记日志并跳过 [@ref-agy-mcp-changelog-malformed]。工具入参 schema 的校验会保留开放对象 schema，不因为 schema 允许额外字段就拒绝未声明参数 [@ref-agy-mcp-changelog-schema]，第三方 server 的 schema 省略 `additionalProperties` 时也会通过 [@ref-agy-mcp-changelog-schema-alt]。`/mcp` 面板在切换 server 开关时会原样保留它不认识的字段（例如 `enabledTools`、`timeoutSeconds`、`url`、`tools.eager`），因此较新客户端写入的配置不会被旧面板改写掉 [@ref-agy-mcp-changelog-panel-fields]。这也说明 `mcp_config.json` 的实际字段集比官方页的表格更宽，存在第一方未在 MCP 页登记但被面板保留的键。

旧快照里的 `url` 冲突已由 2026-11-24 的 MCP 页解决：远程定义仍推荐 `serverUrl`，但 `url` 也可用；`httpUrl` 与旧的 HTTP+SSE 传输不再受支持，远程 server 必须走 Streamable HTTP [@ref-agy-mcp-remote-transport-20261124]。仓库 CHANGELOG 里「新增 `url` 支持」与面板保留 `url` 的记录与此一致，说明 `url` 是别名而不是旧传输的复活 [@ref-agy-mcp-changelog-url] [@ref-agy-mcp-changelog-panel-fields]。

变量展开：官方 MCP 页没有说明 CLI 是否支持在 `command`、`args`、`env`、`cwd`、`serverUrl` 等字段里写环境变量占位符或做变量展开，也没有给语法；固定来源内没有该机制的可靠语法，因此不给出示例，保留为缺口。

## 传输 {#mcp-transport}

CLI 同时支持本地 `stdio` 进程与远程主机 MCP 配置 [@ref-agy-mcp-entry-locations]。本地传输用 `command` 指定可执行文件、`args` 传参、`env` 注入环境变量、`cwd` 指定工作目录；远程传输用 `serverUrl` 指向远端 server，并用 `headers` 附加 HTTP 头 [@ref-agy-mcp-properties]。MCP 页把远程传输收紧为 **Streamable HTTP**：`serverUrl` 是推荐字段，`url` 也可作为别名；旧的 HTTP+SSE 传输不再受支持，`httpUrl` 与 `sseUrl` 两个字段都已被移除 [@ref-agy-mcp-remote-transport-20261212] [@ref-agy-mcp-remote-transport-20261124]。命令行侧，`agy mcp` 子命令通过 `--type` 同时覆盖 stdio 与 HTTP 两类 server [@ref-agy-mcp-changelog-subcommands] [@ref-agy-mcp-cli-flags-20261212]。

## 认证 {#mcp-auth}

远程 server 的认证有三条路径：内置 Google 凭据、自动 OAuth、自定义 HTTP 头 [@ref-agy-mcp-headers]。Google 凭据通过把 `authProviderType` 设为 `"google_credentials"` 启用，使用 Google Application Default Credentials（ADC）[@ref-agy-mcp-google]；前提是本机已配置 ADC，需要先执行 `gcloud auth application-default login`，已登录过的还要用 `gcloud auth application-default set-quota-project QUOTA_PROJECT` 设置配额项目 [@ref-agy-mcp-google]。**但 ADC 不会无条件附带**：只有当 `serverUrl` 指向可信的 Google 域名（例如 `*.googleapis.com` 或 `*.google.com`）、`localhost` 或本地 `unix://` socket 时，Antigravity 才会把 Google Application Default Credentials 附到请求上 [@ref-agy-mcp-google-adc-scope-20261212]。也就是说把 ADC 配给任意第三方远程 MCP server 不会生效，这是 2026-12-12 快照新增的凭据保护边界。`headers` 用于需要 API key 或 bearer token 的远程 server，把 `Authorization` 之类的头写进 `headers` 对象 [@ref-agy-mcp-headers] [@ref-agy-mcp-properties]。

OAuth 现在分成三条凭据解析路径，但都建立在 **OAuth 2.0 + PKCE** 之上。连接 OAuth 保护的 server 时，Antigravity 先发现 Protected Resource Metadata（`/.well-known/oauth-protected-resource`，其 `resource` 必须与 MCP server URL 匹配）与 `authorization_servers` 的第一项，然后按以下顺序取客户端凭据：手填的 `oauth.clientId`/`clientSecret` → Client ID Metadata Document（CIMD）→ Dynamic Client Registration（DCR）[@ref-agy-mcp-oauth-20261124] [@ref-agy-mcp-oauth-order-20261124]。CIMD 使用 Antigravity 公布的 `https://antigravity.google/oauth/client-metadata.json` 作为 `client_id`，并要求授权服务器声明 `client_id_metadata_document_supported`、`S256` PKCE 与 `issuer` [@ref-agy-mcp-cimd-20261124]；如果服务器既不支持 CIMD 也不支持 DCR，才需要手填 `clientId`/`clientSecret`，并把 `https://antigravity.google/oauth-callback` 注册为 redirect URI [@ref-agy-mcp-oauth]。固定来源给出的授权交互在桌面端是图形流程：打开 Agent Settings 的 Customizations 标签，点 server 旁的 Authenticate 按钮，在浏览器完成认证后把授权码粘回面板提交，认证成功后 server 会自动重连 [@ref-agy-mcp-oauth]。CLI 走同一条 OAuth 流程的终端入口：运行 `/mcp`，选中标着 `[Auth Needed]` 的 server，回车后选 **Authenticate**，在浏览器完成认证后把授权码直接粘进终端 [@ref-agy-mcp-cli-authenticate-20261212]。同一小节说访问令牌存放在 `~/.gemini/antigravity/mcp_oauth_tokens.json`，过期自动刷新、失效则移除；路径里的 `~/.gemini/antigravity` 按 hooks 页的映射属于 Antigravity 2.0（CLI 的 app data 是 `~/.gemini/antigravity-cli`），CLI 是否使用同一文件需要运行观察 [@ref-agy-mcp-oauth-tokens]。

仓库 CHANGELOG 补了 OAuth 的三处兼容细节：授权服务器返回超过 1024 字符的授权码时曾认证失败，后已修复 [@ref-agy-mcp-changelog-oauth-code]；对不严格遵循规范的提供方（如 Salesforce、Atlassian），宿主放宽了 issuer 校验并纳入 `refresh_token` grant [@ref-agy-mcp-changelog-oauth-spec]；动态客户端注册端点返回 HTTP `200`（而非规范要求的 `201`）时曾直接报 `registration failed with status 200`，现在这类 server 也能完成注册 [@ref-agy-mcp-changelog-oauth-200]。凭据一律只写占位值，别把真实 client secret 或 token 写进仓库内文件。

## 生命周期：启动、禁用、超时与重连 {#mcp-lifecycle}

启动时机随运行模式而变：交互式会话在后台加载 MCP server，慢或卡住的 server 不再阻塞第一个 Agent 回合；无头（headless）与一次性运行仍保持阻塞加载，好让它们那一次脚本化回合能看到完整工具集 [@ref-agy-mcp-changelog-background-load]。server 可以通过 `disabled` 布尔字段临时禁用而不删除配置 [@ref-agy-mcp-properties]。启用、禁用与重载可在 `/mcp` 面板里手动完成（面板按 Configured 与 Plugins 分组，逐项显示连接状态、认证徽标与启用工具数，并提供 Restart / Disable / Enable / Authenticate / Sign Out 五个操作）[@ref-agy-mcp-interactive-20261212]。工具本身的加载也分两阶段：默认 lazy（连接时把 schema 写到 `~/.gemini/antigravity-cli/mcp/{serverName}/`，调用时再读盘），配置 `tools.{toolName}.eager: true` 才在启动时预注册 [@ref-agy-mcp-lazy-eager-20261124] [@ref-agy-mcp-schema-cache-20261124]。

**工具清单现在可以热更新。** Antigravity 会监听已连接 server 发出的 `notifications/tools/list_changed` 事件：当 server 在运行时新增、删除或更新工具并发出该通知时，Antigravity 会自动重新拉取 `tools/list`、校验更新后的 schema，并刷新 agent 可用的工具，**不需要重启 server** [@ref-agy-mcp-dynamic-tools-20261212]。这条补上了上一版「不知道工具清单是否缓存、何时失效」的缺口。

超时现在由 server 条目的 `timeoutSeconds` 统一控制：默认连接与列工具最多 5 分钟、每次工具调用最多 3 分钟；正数会同时替换这两个上限，负数（如 `-1`）关闭两者，`0` 或省略则保留默认值 [@ref-agy-mcp-timeouts-20261124]。因此给小值可能让启动慢的 server 连不上；超时的工具调用会报出 server 名与限制（例如 `MCP tool call to server "sqlite-explorer" timed out after 3m0s`）[@ref-agy-mcp-timeouts-20261124]。旧快照记录的 60 秒连接超时与「启动超时设 `-1` 关闭」是同一机制的历史取值，现已被上述统一字段取代 [@ref-agy-mcp-changelog-timeout-connect] [@ref-agy-mcp-changelog-timeout-launch] [@ref-agy-mcp-changelog-timeout-bounded]。重连方面，连接意外断开后强制完整重新认证的问题已修复 [@ref-agy-mcp-changelog-reconnect]，连接掉线导致 MCP 进程泄漏的问题也已修复 [@ref-agy-mcp-changelog-process-leak]。

插件携带的 server 有额外的生命周期细节：全局安装插件里的 server 曾在 CLI 启动时初始化失败、或在插件启用/禁用时状态不更新，后已修复 [@ref-agy-mcp-changelog-plugin-startup]；插件 server 的相对或未设置工作目录曾对错位置解析，现改为相对插件自身目录解析，使插件内置脚本能正确运行 [@ref-agy-mcp-changelog-plugin-cwd]。此外，从 TUI 禁用自定义 server 曾把写操作落到旧 `mcp_config.json` 路径而不是迁移后的 `config/mcp_config.json` 路径，导致禁用不生效，后已修复 [@ref-agy-mcp-changelog-disable-path]。

缺口：固定来源没有给出重试次数与退避规则，这些需要运行观察；工具清单的缓存与失效已由上面的 `notifications/tools/list_changed` 热更新与 schema 写盘机制说明。

## 能力：Tools、Resources、Prompts {#mcp-capabilities}

MCP 让 Agent 直接取用结构化上下文或代为执行安全动作，而不必把数据库 schema、日志、API 规格手动粘进对话 [@ref-agy-mcp-concept]；其中的自定义工具是连接 server 声明的具体安全动作 [@ref-agy-mcp-custom-tools]。四类能力在固定来源里的覆盖并不一致，下面分别说明。

**工具加载策略**：默认所有启用的 MCP 工具都是 **lazy** 加载——server 连接时，Antigravity 把每个工具的 JSON schema（`name`、`description`、`parameters`）写到 `{app-data-dir}/mcp/{serverName}/{toolName}.json`，CLI 的目录是 `~/.gemini/antigravity-cli/mcp/{serverName}/`；agent 需要某个工具时先读 schema 文件，再通过内置的 `call_mcp_tool`（传 `ServerName`、`ToolName`、`Arguments`）调用 [@ref-agy-mcp-lazy-eager-20261124] [@ref-agy-mcp-schema-cache-20261124]。把工具的 `tools.{toolName}.eager` 设为 `true` 会改为 **eager** 加载：完整 schema 预先进入模型的原生工具声明，工具名以 `mcp_{serverName}_{toolName}` 的形式登记（server 名与工具名之间、工具名之前各用一个下划线连接），agent 直接按这个名字调用，不再读盘，但每回合都占上下文 [@ref-agy-mcp-eager-tool-names-20261212] [@ref-agy-mcp-lazy-eager-20261124] [@ref-agy-mcp-tool-fields-20261124]。如果 schema 文件写盘失败，该 server 会自动回退为 eager 加载全部启用工具 [@ref-agy-mcp-lazy-eager-20261124]。

**MCP Apps**：MCP 工具可以指向同一 server 上的 `ui://` HTML 资源，Antigravity App 会在对话、侧栏、整页或自定义文件查看器中渲染交互视图；CLI 这类非 UI 界面运行同一工具时只使用其纯文本 `content` 结果 [@ref-agy-mcp-apps-20261124]。

Tools 是文档最完整的一类：server 声明的工具可被发现与调用，长任务会回传进度回调（曾因回调被丢弃而修复，现在长时间工具调用能再次上报进度）[@ref-agy-mcp-changelog-progress]；被 server 标记为总在后台运行的工具曾作为阻塞调用执行并卡住回合，后已修复 [@ref-agy-mcp-changelog-background-tool]。2026-11-24 的字段表把工具集合的筛选写成 `enabledTools`（只暴露列出的工具）与 `disabledTools`（隐藏列出的工具），两者在 eager/lazy 判定之前生效 [@ref-agy-mcp-properties-20261124] [@ref-agy-mcp-tool-fields-20261124]。工具的入参 schema 校验会保留开放对象 schema（见「Server 定义」节）[@ref-agy-mcp-changelog-schema]。

Resources 也有实际支持，但只体现在 CHANGELOG：存在 `read_resource` 读取路径，且过去会丢弃非图片的二进制资源，后来改为把所有 blob 卸到磁盘、只内联小文本与小图片，使大 PDF、音频等二进制资源可用 [@ref-agy-mcp-changelog-read-resource]；工具结果里嵌入的资源过去被静默丢弃，现已浮现到对话中 [@ref-agy-mcp-changelog-resource-embedded]。也就是说 resources 可被读取，但官方 MCP 页没有为它写配置或调用语法。

Prompts 在固定来源中没有任何记载：登记过的官方 MCP 页、CLI reference、plugins、subagents、settings、permissions 页面以及 CHANGELOG 都没有提到 MCP prompts 的发现或调用入口。因此不能断言 CLI 支持或不支持 prompts，这里保留为 unknown，读者若需要该能力应自行运行验证。结论：不能以 Tools 的支持情况代表 Resources 或 Prompts——前者有完整文档，中者有 CHANGELOG 佐证，后者无据。

## 可见性、过滤与权限 {#mcp-exposure}

默认情况下，未配置的 MCP 工具运行在 Ask 模式，需要你批准后才执行；可在策略里放行具体工具或整个 server [@ref-agy-mcp-permissions]。目标格式是 `mcp(server/tool)`（某 server 上的具体工具）、`mcp(server/*)`（某 server 的全部工具）、`mcp(*)`（所有已连 server 的任意工具），且对本地与远程 server 一视同仁 [@ref-agy-mcp-permissions]。

CLI 的细粒度权限写在全局 `~/.gemini/antigravity-cli/settings.json` 的三份清单里：`deny` 立即阻断、`ask` 暂停等你批准、`allow` 直接放行，冲突时按 Deny 大于 Ask 大于 Allow 的优先级判定 [@ref-agy-mcp-perms-file]。`mcp` action 的目标格式与匹配行为同上，默认回退为 Ask [@ref-agy-mcp-perms-actions]；通配符 `*` 在该命名空间内匹配全部目标 [@ref-agy-mcp-perms-wildcard]。旧字段表只有 `disabledTools` 一个过滤项 [@ref-agy-mcp-properties]；2026-11-24 的字段表把 `disabledTools` 与 `enabledTools` 并列，二者在配置层直接收窄模型可见的工具集合，`tools.{toolName}.background` 还能把单个工具设为 `"always"` 后台执行或 `"off"` 前台执行 [@ref-agy-mcp-properties-20261124] [@ref-agy-mcp-tool-fields-20261124]。

影响 Agent 实际可见与可调用能力的还有几处命名与管控细节：插件 server 用 `{PLUGIN}_{SERVER}` 命名空间，避免与用户或其它插件的同名 server 冲突，因此模型看到的工具名会带上插件前缀 [@ref-agy-mcp-changelog-namespacing]；管理员管控（admin controls）会在启动时对 MCP server 生效，过去因在认证前抓取而缓存了「admin controls not applicable」并放行全部 server 五分钟，后已修复，且内置的 Chrome DevTools MCP server 曾被误拦也已修复 [@ref-agy-mcp-changelog-admin]；每次原生与 MCP 工具调用都会带一段人类可读的短描述，同一描述也用于后台任务、子代理与权限提示中的措辞 [@ref-agy-mcp-changelog-tool-summary]。

## 诊断 {#mcp-diagnostics}

分四层检查。其一，配置是否被读取：`agy mcp list` 会列出当前 MCP server [@ref-agy-mcp-changelog-subcommands]；Antigravity 2.0 的 Customizations 面板也能看到已配置的 server，但那不是 CLI 的入口 [@ref-agy-mcp-settings-custom]。其二，server 是否连接：在提示面板输入 `/mcp`（slash 命令，Open the Model Context Protocol (MCP) server manager）打开 MCP Manager 面板 [@ref-agy-mcp-slash-command]，面板按 Configured 与 Plugins 分组列出 server，逐项显示连接状态（`✓` 已连接、`initializing...` 初始化中、`✗` 出错、`-` 已禁用）、认证徽标与启用的工具数量，并可用 Restart 重连、用 Disable/Enable 切换状态、用 Authenticate/Sign Out 处理 OAuth 凭据 [@ref-agy-mcp-interactive-20261212]。其三，单条配置是否被接受：一条畸形条目会被记日志并跳过，其余 server 照常加载，所以「某个 server 不见了」的处理方式是查日志里被跳过的那条 [@ref-agy-mcp-changelog-malformed]。其四，启用/禁用是否真的落盘：过去 TUI 禁用会写到旧路径 `mcp_config.json` 而非迁移后的 `config/mcp_config.json`，导致操作不生效，排查禁用无效时要确认写入的是迁移后的路径 [@ref-agy-mcp-changelog-disable-path]。

工具层的可观察入口是 schema 缓存：lazy 工具在 `~/.gemini/antigravity-cli/mcp/{serverName}/{toolName}.json` 下应有对应文件，agent 调用 lazy 工具时会先读它；若该目录写不进去，server 会回退为 eager 加载 [@ref-agy-mcp-schema-cache-20261124]。超时问题会直接在工具调用错误里给出 server 名与限制，例如 `MCP tool call to server "sqlite-explorer" timed out after 3m0s`；要放宽就调大该 server 的 `timeoutSeconds`，而不是去改全局默认 [@ref-agy-mcp-timeouts-20261124]。

调用成功的直接证据是面板的连接日志与工具调用进度反馈（见「能力」节的长任务进度回调）。固定来源没有提供独立的状态查询子命令（如逐 server 的 `status`），也没有给出日志文件路径；官方 troubleshooting 页登记的异常条目只覆盖 PATH、keyring、剪贴板转发与自更新锁，没有 MCP 专用症状 [@ref-agy-mcp-troubleshooting-quickref]，因此 MCP 排障以 `/mcp` 面板与 CHANGELOG 的已知修复项为准。
