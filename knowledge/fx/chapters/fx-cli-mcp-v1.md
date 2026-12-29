---
schema_version: 3
record_kind: production
edition_id: fx-cli-mcp-v1
harness_id: fx
topic: mcp
title: "fx MCP：作用域、字段、传输、认证与生命周期"
sections:
  - section_id: mcp-entry
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-profile, ref-fx-docs-mcp-project, ref-fx-docs-acp]
  - section_id: mcp-definition
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-profile, ref-fx-docs-mcp-stdio, ref-fx-docs-mcp-project]
  - section_id: mcp-transport
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-protocol, ref-fx-docs-mcp-stdio]
  - section_id: mcp-auth
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-auth, ref-fx-docs-mcp-oauth]
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-lifecycle, ref-fx-docs-mcp-protocol]
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-capabilities, ref-fx-docs-mcp-protocol]
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-exposure, ref-fx-docs-mcp-profile, ref-fx-docs-tools]
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-mcp-diagnostics, ref-fx-docs-cli-diagnostics]
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry
        status: answered
        source_refs: [ref-fx-docs-mcp-profile, ref-fx-docs-mcp-project, ref-fx-docs-acp]
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-definition
        status: answered
        source_refs: [ref-fx-docs-mcp-profile, ref-fx-docs-mcp-stdio]
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport
        status: answered
        source_refs: [ref-fx-docs-mcp-protocol, ref-fx-docs-mcp-stdio]
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-auth
        status: answered
        source_refs: [ref-fx-docs-mcp-auth, ref-fx-docs-mcp-oauth]
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: answered
        source_refs: [ref-fx-docs-mcp-lifecycle, ref-fx-docs-mcp-protocol]
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: answered
        source_refs: [ref-fx-docs-mcp-capabilities, ref-fx-docs-mcp-protocol]
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: answered
        source_refs: [ref-fx-docs-mcp-exposure, ref-fx-docs-mcp-profile, ref-fx-docs-tools]
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: answered
        source_refs: [ref-fx-docs-mcp-diagnostics, ref-fx-docs-cli-diagnostics]
---
本章以 fx.sh 的 MCP 文档与 MCP 协议参考为主，二者都是同一文档快照的页面；结论是来源级结论，不宣称某个 fx 发行版本的行为。

## 配置入口与作用域 {#mcp-entry}

fx 的 MCP 配置分三个来源：

| 来源 | 文件/通道 | 作用域 | 生效条件 |
| --- | --- | --- | --- |
| 个人 profile | `~/.fx/mcp.json`（兼容旧键 `mcp`，不可与 `mcpServers` 同用） | 该 profile 的所有工作区 | 直接加载；同名时优先于项目 |
| 项目 | 仓库根的 `.mcp.json`，顶层 `mcpServers` | 该工作区 | 每个服务器需批准；`/trust` 可批准全部并覆盖后续新增 |
| ACP 客户端 | `session/new` 等请求里的 `mcpServers` | 该 ACP 会话 | 客户端提供；stdout 型需绝对 command 路径 |

`/mcp add` 默认写入 profile，`--project` 写入 `.mcp.json`；ACP 会把客户端服务器与已批准的项目服务器合并，客户端同名条目胜出，profile 服务器只有客户端显式设置 `_meta.fx.profileMcpServers: true` 才继承。[@ref-fx-docs-mcp-profile][@ref-fx-docs-mcp-project][@ref-fx-docs-acp]

项目服务器在批准前保持断开。批准按工作区保存：`enabledMcpjsonServers`、`disabledMcpjsonServers` 与 `enableAllProjectMcpServers` 写在 `~/.fx/settings.json` 的 workspace 条目；`fx ask` 不能交互批准，需要先运行 `fx mcp approve 名称`。[@ref-fx-docs-mcp-project]

## 服务器定义字段 {#mcp-definition}

Server 名称只允许字母、数字、`_`、`-`。[@ref-fx-docs-mcp-profile] 条目按 `type` 区分 `stdio` 与 `http`（也接受 `streamable-http`）。stdio 的 `command` 推荐数组形式，也接受“命令字符串 + 独立 `args` 数组”；`env` 与 `environment` 都可写，同时存在时以 `env` 为准，值必须是字符串。[@ref-fx-docs-mcp-stdio]

| 字段 | 含义 | 默认 |
| --- | --- | --- |
| `enabled` | `false` 保留条目不启动 | `true` |
| `shared` | `false` 为每个 fx 会话保留独立本地进程 | `true` |
| `startup_timeout_ms` | 启动等待上限 | `30000` |
| `operation_timeout_ms` | 单次请求无响应/无进度等待上限 | `300000` |
| `cwd` | 本地服务器工作目录 | 共享服务器用固定目录（见传输节） |
| `headers`/`header_env`/`bearer_token_env`/`oauth` | HTTP 认证，见认证节 | 无 |

最小完整示例（依据 profile 字段文档，凭据用环境变量占位）：

```json
{
  "mcpServers": {
    "local-tools": {
      "type": "stdio",
      "command": ["npx", "-y", "@modelcontextprotocol/server-everything"],
      "env": { "LOG_LEVEL": "warn" }
    },
    "remote-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "bearer_token_env": "MCP_TOKEN"
    }
  }
}
```

项目文件额外支持 `${VAR}` 与 `${VAR:-default}` 展开（命令、参数、环境值、HTTP 头值）；缺失且无默认值的变量会让该服务器被跳过，`/mcp list` 说明原因。profile 在交互式 fx 与 `fx ask` 中同样展开这些变量，ACP 会话则按字面读取。[@ref-fx-docs-mcp-project] 项目文件必须是普通文件、不能是链接，且不超过 1 MiB。

## 传输与协议范围 {#mcp-transport}

fx 支持两种传输：stdio（换行分隔 JSON-RPC，走 stdin/stdout）与 Streamable HTTP。两者都支持 MCP 版本 `2026-07-28`、`2025-11-25`、`2025-06-18`、`2025-03-26`；fx 先用 `server/discover` 探测新版本，再回退 `initialize`，版本无需配置。旧的 HTTP+SSE（`"type": "sse"`）不受支持，只支持 `2024-11-05` 的服务器无法连接。[@ref-fx-docs-mcp-protocol]

stdio 服务器只从 fx 进程继承 `HOME`、`LOGNAME`、`PATH`、`SHELL`、`TERM`、`USER`，其余变量必须写在 `env` 中，避免把 AI Gateway 密钥等泄露给服务器。未设置 `cwd` 时：非共享服务器在 fx 的工作目录启动；共享服务器用自身 `cwd`，否则 profile 服务器在 home、项目服务器在仓库根、ACP 服务器在编辑器工作区启动。每个服务器有独立进程组，退出时先发 `SIGTERM`，2 秒后仍在则 `SIGKILL`。[@ref-fx-docs-mcp-stdio]

HTTP 服务器在 fx 与服务器之间按 Streamable HTTP 交换 JSON/SSE；同一 MCP 配置解析结果（名称、命令、参数、环境、cwd、超时）相同才会跨会话共享，`TERM` 不同也会导致不同副本。[@ref-fx-docs-mcp-lifecycle]

## 认证与凭据 {#mcp-auth}

HTTP 服务器支持四类认证字段：

| 字段 | 作用 | 约束 |
| --- | --- | --- |
| `headers` | 静态头名与值 | profile 拒绝字面 `Authorization`；最多 16 个 |
| `header_env` | 头名到环境变量名 | 不能设置 `Authorization` |
| `bearer_token_env` | 环境变量中的 bearer token | 缺变量或值含控制字符时 `fx mcp list` 报错且不发送 |
| `oauth` | 浏览器登录配置：`client_id`、`client_secret_env`、`client_metadata_url`、`callback_port`、`resource`、`scopes` | 全部可选 |

OAuth 由 fx 发现服务器端点、用 `fx mcp login` 登录并自动刷新；身份顺序是显式 `client_id`、Client ID Metadata Document、Dynamic Client Registration。服务器拒绝刷新时状态为 `needs login · renewal refused`，原因会跨重启保留。Slack 使用 fx 自己的应用并回调 `http://localhost:3118/callback`，除非配置了自己的 `client_id`。[@ref-fx-docs-mcp-auth][@ref-fx-docs-mcp-oauth]

凭据存 macOS Keychain，回退文件为 `~/.fx/mcp-credentials/credentials-v3.json`；其他平台直接使用该文件，`FX_DISABLE_KEYCHAIN=1` 强制文件。ACP 会话不发起登录，客户端可自带 `Authorization` 头。[@ref-fx-docs-mcp-oauth]
## 生命周期：后台启动、空闲停止与重启 {#mcp-lifecycle}

交互式 fx 打开时就在后台启动已加载的服务器，让工具在需要时可用；本地服务器连续 10 分钟没有调用就停止，下一次调用会重新启动并等待启动完成。停止期间 fx 仍保留工具清单，所以“搜索技能与工具”不会启动服务器；远程 HTTP 服务器不会因空闲停止，`/mcp` 把它显示为 idle。[@ref-fx-docs-mcp-lifecycle]

同一 profile 的多个会话在配置解析结果一致时共享一个本地服务器；一个后台 fx 进程负责这些共享服务器，会话首次需要时启动，没有任何会话连接时退出。共享服务器异常退出时，进行中的调用以“服务器已消失，工具可能已经运行”结束，会话立即把服务器状态置为不可用，并按 1、2、4、8、8 秒的间隔自行重启；全部失败则下一次调用再试。[@ref-fx-docs-mcp-lifecycle]

不健康服务器会被重新拉起，连续 8 次失败后放弃，状态行显示 `failed`；稳定运行 1 分钟后计数清零。启动超时默认 30 秒，单次请求默认 300 秒无进展即判超时，但即使服务器持续报告进度，请求也在 10 分钟或更长的 `operation_timeout_ms` 后结束。[@ref-fx-docs-mcp-protocol]

配置重载：`/mcp add|remove|approve|reject` 立即生效且只触碰被改动的服务器；外部编辑（手工改 `~/.fx/mcp.json`、另一终端的 `fx mcp add`、另一窗口的批准）在发送下一条提示词或运行 `/mcp` 命令时被检测并只重载变化项。正在运行的轮次保持当前服务器集合，下一轮提示词才切换。移除服务器会停止进程，正在跑的调用以“配置已变”报错结束。[@ref-fx-docs-mcp-protocol]

## 能力覆盖：只做工具客户端 {#mcp-capabilities}

文档明确 fx 的 MCP 客户端范围是“tools”：工具发现、分页、调用、进度与取消；工具列表变更通知；`2026-07-28` 服务器的 `subscriptions/listen`；以及表单/URL 形式的 elicitation（请求用户输入）。resources、prompts、completion、sampling、roots 均不支持，fx 也不暴露自身为 MCP 服务器，不安装注册表服务器，不支持 Tasks、MCP Apps、Skills over MCP、Client Credentials、Enterprise-Managed Authorization 等扩展。[@ref-fx-docs-mcp-capabilities]

请求用户输入的嵌套最多 32 层；工具输入 schema 必须是 `"type": "object"`，接受 JSON Schema 2020-12 与 Draft 7，最多 64 层、4096 个节点、256 KiB，超出即从服务器工具列表剔除；参数最多 1 MiB，结果最多 8 MiB（`fx mcp call` 的结构化结果最多 16 MiB）。工具列表与结果的其它元数据最多 128 层，超出则丢弃工具或让调用失败。[@ref-fx-docs-mcp-protocol]

这一范围意味着：需要 resources/prompts 的服务器仍可连接并暴露工具，但依赖这些能力的工作流无法在 fx 里完成；这是产品级限制，不是配置问题。[@ref-fx-docs-mcp-capabilities]

## 工具如何暴露给模型 {#mcp-exposure}

MCP 工具统一命名为 `mcp_服务器名_工具名`（下划线连接），例如 `mcp_linear_list_issues`；除字母、数字、`_`、`-` 之外的字符变成 `_`，名称截到 64 字符，冲突时追加 `_2` 之类后缀。这个全名用于权限规则与 `fx mcp call`。[@ref-fx-docs-mcp-exposure]

模型不会在每轮请求里收到全部 MCP 工具 schema：`toolbox` 菜单只列每个服务器名；`open` 一个服务器时，工具不超过 10 个且 schema 合计不超过 8 KiB 就全部返回，否则只返回名称与用途，再由 `search` 定位具体工具；`run` 按精确名称执行。搜索、打开服务器或工具不需要权限规则，执行则遵循该 agent 的权限模式、规则与会话批准。ACP 客户端提供的服务器默认每轮直接提供工具，客户端可用 `_meta.fx.alwaysLoaded: false` 改回按需，schema 合计受 `mcp_selected_schema_bytes` 限制。[@ref-fx-docs-tools]

同名条目按会话类型决定：交互式 fx 与 `fx ask` 中 profile 胜项目；ACP 中客户端胜 profile、profile 胜项目；子代理默认继承父级可用服务器（每次调用重新检查），或在 agent profile 的 `mcp_servers` 中另行声明。未批准与被拒绝的项目服务器始终不连接。[@ref-fx-docs-mcp-profile]

上下文预算：每个服务器的 instructions 默认 2 KiB，单工具描述 1 KiB，搜索结果合计 16 KiB，单工具 schema 64 KiB；超出时截断或从菜单移除，但搜索仍可发现。`/mcp list` 显示每个条目的来源文件，便于判断到底加载了 profile 还是项目配置。[@ref-fx-docs-mcp-profile]

## 诊断：分四层确认 {#mcp-diagnostics}

按“配置被读到、服务器已连接、工具可见、调用成功”四层排查：

| 目标 | 命令/入口 | 说明 |
| --- | --- | --- |
| 配置被读到 | `fx mcp list`、`fx mcp list --json`、`/mcp list` | 不启动任何服务器；列出每个条目的定义文件与状态；`--json` 的 `status` 为 `ready`、`idle`、`needs_login` 等，`login` 为 `saved` 表示已有登录 |
| 服务器能连接 | `fx mcp show 名称`、`/mcp show 名称` | 实际连接并显示状态、版本与工具；`show` 在未就绪时退出 1 |
| 工具可见 | `fx mcp call list 服务器名`、`search 查询词`、`help 工具名` | 只在 fx 的 shell 工具所运行的命令里可用，列出/搜索/查看工具；无权限规则要求 |
| 调用成功 | `fx mcp call 工具名 JSON对象` | 从命令内调用，输出数据；退出码 0/1/2/3/4/5/6/7 分别表示成功、调用或连接失败、用法错误、无可用会话、等待并发额度超时、权限未授予、工具报错、结果超过 16 MiB |

`fx doctor mcp` 会连接每个已批准服务器（各用独立 `fx mcp show` 进程，不启动未批准项目服务器），按配置顺序、并发度在 4 到 16 之间，每个检查有 5 秒上限；`fx doctor` 未点名 `mcp` 时不启动任何服务器。[@ref-fx-docs-mcp-diagnostics]

`fx status` 只读配置、不连接；状态行会提示需要用户的服务器（如 `linear needs login · /mcp`）并一直保留到修复。`fx ask --json` 在调用失败时给出错误名，便于脚本判断是配置、认证还是工具错误。[@ref-fx-docs-cli-diagnostics] 文档没有提供逐服务器的原始协议日志开关；trace 属于通用诊断，不是 MCP 专用通道。
