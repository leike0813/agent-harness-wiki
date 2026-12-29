---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-mcp-v1
harness_id: letta-code
topic: mcp
title: Letta Code CLI 的 MCP 接入：按智能体配置、三种传输、OAuth 自动流程与工具命名
sections:
  - section_id: mcp-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mcp-configure
      - ref-letta-code-mcp-agent-settings
  - section_id: mcp-entry
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-mcp-add-handler
      - ref-letta-code-mcp-agent-settings
      - ref-letta-code-mcp-cli-usage
  - section_id: mcp-definition
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-mcp-add-handler
      - ref-letta-code-mcp-config-types
      - ref-letta-code-mcp-header-env
      - ref-letta-code-mcp-transport
  - section_id: mcp-transport
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mcp-configure
      - ref-letta-code-mcp-runtime-replace
      - ref-letta-code-mcp-transport
  - section_id: mcp-auth
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mcp-auth
      - ref-letta-code-mcp-add-handler
      - ref-letta-code-mcp-header-env
      - ref-letta-code-mcp-oauth-auto
  - section_id: mcp-lifecycle
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-mcp-runtime-replace
  - section_id: mcp-capabilities
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-mcp-cli-usage
      - ref-letta-code-mcp-config-types
  - section_id: mcp-exposure
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mcp-configure
      - ref-letta-code-mcp-cli-usage
      - ref-letta-code-mcp-server-names
      - ref-letta-code-mcp-tool-name
  - section_id: mcp-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-mcp-add-handler
      - ref-letta-code-mcp-cli-usage
      - ref-letta-code-mcp-runtime-replace
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids:
          - cli
        section_id: mcp-entry
        status: answered
        source_refs:
          - ref-letta-code-mcp-agent-settings
          - ref-letta-code-mcp-add-handler
          - ref-letta-code-mcp-cli-usage
  - question_id: mcp.definition
    answers:
      - surface_ids:
          - cli
        section_id: mcp-definition
        status: answered
        source_refs:
          - ref-letta-code-mcp-config-types
          - ref-letta-code-mcp-add-handler
          - ref-letta-code-mcp-header-env
  - question_id: mcp.transport
    answers:
      - surface_ids:
          - cli
        section_id: mcp-transport
        status: answered
        source_refs:
          - ref-letta-code-mcp-transport
          - ref-letta-code-docs-mcp-configure
  - question_id: mcp.auth
    answers:
      - surface_ids:
          - cli
        section_id: mcp-auth
        status: answered
        source_refs:
          - ref-letta-code-mcp-oauth-auto
          - ref-letta-code-mcp-header-env
          - ref-letta-code-docs-mcp-auth
          - ref-letta-code-mcp-add-handler
  - question_id: mcp.lifecycle
    answers:
      - surface_ids:
          - cli
        section_id: mcp-lifecycle
        status: partial
        source_refs:
          - ref-letta-code-mcp-runtime-replace
  - question_id: mcp.capabilities
    answers:
      - surface_ids:
          - cli
        section_id: mcp-capabilities
        status: partial
        source_refs:
          - ref-letta-code-mcp-config-types
          - ref-letta-code-mcp-cli-usage
  - question_id: mcp.exposure
    answers:
      - surface_ids:
          - cli
        section_id: mcp-exposure
        status: partial
        source_refs:
          - ref-letta-code-mcp-tool-name
          - ref-letta-code-mcp-server-names
          - ref-letta-code-docs-mcp-configure
  - question_id: mcp.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: mcp-diagnostics
        status: answered
        source_refs:
          - ref-letta-code-mcp-cli-usage
          - ref-letta-code-mcp-runtime-replace
---

## 固定来源与本章范围 {#mcp-scope}

MCP 一章的证据来自三处：仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 中的 `src/mcp-client.ts`、`src/mcp-runtime.ts`、`src/cli/commands/mcp.ts` 与 `src/cli/subcommands/mcp.ts`；官方 Agent SDK 文档页 `https://docs.letta.com/agent-sdk/mcp/index.md`；以及 CLI 参数页中 `letta mcp` 与 `/mcp` 的描述。需要强调：官方 MCP 文档页标注适用界面为 `sdk`，它描述的是 SDK 会话宿主如何代理 MCP 服务，本章只把它当作传输、命名与鉴权形态的旁证，不把 SDK 结论直接当作 CLI 行为 [@ref-letta-code-docs-mcp-configure]。

CLI 侧存在两类 MCP 服务端：

- 客户端本地服务端：在运行 Letta Code 的电脑上启动或连接，配置按智能体保存在本地设置中 [@ref-letta-code-mcp-agent-settings]。
- 服务端受管服务端：注册在 Letta 服务器上，通过 ADE 或 API 配置；`/mcp` 管理器可以为其启用或禁用工具。

源码与文档都确认两类会合并进同一视图，但执行位置不同：本地服务端的进程与凭据属于本机，服务端受管工具在 Letta 服务器上执行。

## 在哪里配置 MCP 服务端 {#mcp-entry}

按智能体的配置位于设置文件 `agents[]` 条目的 `mcpServers` 字段，值是一个服务端配置数组 [@ref-letta-code-mcp-agent-settings]。它跟随全局设置文件 `~/.letta/settings.json`（可用 `LETTA_CONFIG_DIR` 改目录），因此同一台电脑上的不同智能体可以拥有完全不同的 MCP 集合。

交互式添加的官方入口是 `/mcp add`，它解析参数、构造配置、实际连接成功后才写回设置并落盘：

1. 读当前智能体的现有数组；
2. 若同名服务端已存在则报错；
3. 按传输构造配置（stdio 记录命令、参数、cwd、env；http/sse 记录 url 与 headers）；
4. 通过运行时替换连接全部服务端，失败时回滚到旧数组；
5. 成功后 `setMcpServers` 并 `flush` 设置文件 [@ref-letta-code-mcp-add-handler]。

`/mcp`（不带子命令）打开管理器，可查看、启用、禁用与删除本地及服务端受管条目；`/mcp help` 输出选项说明。命令行侧 `letta mcp list/get/tools/...` 提供同一目录的只读与调用入口，`--agent` 缺省取 `LETTA_AGENT_ID` 或 `AGENT_ID` [@ref-letta-code-mcp-cli-usage]。

固定来源没有提供“项目级 `.mcp.json`”一类的配置文件；作用域只有“智能体 × 电脑”和 Letta 服务器。

## 服务端定义的字段、命令、环境与变量展开 {#mcp-definition}

源码把 MCP 服务端定义分为三个互斥形态，共同字段是 `name` [@ref-letta-code-mcp-config-types]：

| 字段 | stdio | http | sse | 说明 |
|---|---|---|---|---|
| `name` | 必需 | 必需 | 必需 | 作为工具命名空间与设置中的唯一键 |
| `command` | 必需 | — | — | 可执行文件 |
| `args` | 可选 | — | — | 参数数组 |
| `env` | 可选 | — | — | 合并进默认环境变量 |
| `cwd` | 可选 | — | — | 子进程工作目录 |
| `url` | — | 必需 | 必需 | 远程端点 |
| `headers` | — | 可选 | 可选 | 请求头；值支持环境变量占位 |
| `transport` | 默认 `stdio` | 必填 `http` | 必填 `sse` | 传输判别字段 |

`/mcp add` 对字段做了额外限制：`--header` 只能用于 http/sse，`--cwd` 与 `--env` 只能用于 stdio；stdio 必须给出命令，远程必须给出 URL [@ref-letta-code-mcp-add-handler]。可写成的最小完整块（基于源码构造的配置形态，凭据用占位值）如下：

```json
{
  "agents": [
    {
      "agentId": "agent-example",
      "mcpServers": [
        {
          "name": "filesystem",
          "transport": "stdio",
          "command": "npx",
          "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
          "cwd": "/home/user/project",
          "env": { "LOG_LEVEL": "info" }
        },
        {
          "name": "internal",
          "transport": "http",
          "url": "https://mcp.example.com/mcp",
          "headers": { "Authorization": "Bearer ${MCP_ACCESS_TOKEN}" }
        }
      ]
    }
  ]
}
```

头部的 `${VAR}` 展开只识别大写加数字与下划线组成的变量名；引用缺失变量时会抛出“MCP header 引用了不存在的环境变量”的明确错误，而不会静默留空 [@ref-letta-code-mcp-header-env]。stdio 的 `env` 与头部不同，不做占位符展开，而是与默认环境合并后交给子进程 [@ref-letta-code-mcp-transport]。

## 支持的本地与远程传输 {#mcp-transport}

三种传输由同一 `connectMcpServer` 分派：

- `stdio`：用标准输入管道传 JSON-RPC，`stderr` 默认 `inherit` 直通终端；`cwd` 与 `env` 仅此形态可用 [@ref-letta-code-mcp-transport]。
- `http`：使用 Streamable HTTP 客户端传输，请求头经环境变量解析后并入 `requestInit`，并挂载 OAuth 提供者与可中止的 fetch [@ref-letta-code-mcp-transport]。
- `sse`：使用旧版 SSE 客户端传输，请求头与 fetch 的处理与 http 类似但单独构造 [@ref-letta-code-mcp-transport]。

官方 SDK 文档把它描述为“local stdio processes, Streamable HTTP, and legacy SSE”，并说明连接在会话初始化时并发启动，单个服务端不可用不会阻断其他服务端 [@ref-letta-code-docs-mcp-configure]。CLI 的运行时替换同样用 `Promise.all` 并发连接所有条目，单条失败只把该条目标记为 `failed` 并记录错误，不影响其他条目 [@ref-letta-code-mcp-runtime-replace]。

## Header、token、OAuth 与凭据来源 {#mcp-auth}

鉴权分三条路径：

1. 显式请求头：配置里的 `headers` 直接写入 HTTP/SSE 请求；值可用 `${ENV_VAR}` 从进程环境取真实凭据，避免把密钥写进设置文件 [@ref-letta-code-mcp-header-env]。
2. Bearer 便捷入口：`/mcp add --auth-env TOKEN_ENV_VAR` 会校验变量名格式，然后自动生成 `Authorization: Bearer ${TOKEN_ENV_VAR}` 头部 [@ref-letta-code-mcp-add-handler]。
3. 自动 OAuth：对 http/sse 服务端，若 `headers` 中不存在任何大小写形式的 `authorization` 头，运行时就会创建一个 OAuth 会话；`/mcp add` 以 `interactiveOAuth: true` 调用，因此可打开浏览器完成授权，状态通过回调显示为“服务名: 状态” [@ref-letta-code-mcp-oauth-auto]。

OAuth 会话由 `createMcpOAuthSession(agentId, name, url, ...)` 创建，运行时的 pending 集合负责在替换或关闭时清理。显式 Authorization 头存在时不启动 OAuth，这条规则避免了“既有静态令牌又被浏览器流程覆盖”的冲突 [@ref-letta-code-mcp-oauth-auto]。

凭据实际存放在哪里，本章只确认了“环境变量 + OAuth 会话”两条来源；OAuth 令牌的落盘格式属于 MCP OAuth 存储模块（`src/mcp-oauth-storage.ts`），本章未展开核对，记为缺口。

官方 SDK 文档页明确说 SDK 宿主不打开交互式 OAuth 浏览器流程，需要宿主自行完成授权后传 access token [@ref-letta-code-docs-mcp-auth]。这与 CLI 的自动 OAuth 行为形成对照：同一产品不同界面的鉴权路径不同，读者不应把 SDK 的限制套到 CLI。

## 连接、替换、失败与关闭的生命周期 {#mcp-lifecycle}

运行时的核心是“整组替换”而非增量连接：

- 每次调用 `replaceClientMcpServers(agentId, configs, options)` 会先递增代次并关闭所有活跃连接，再并发连接新列表 [@ref-letta-code-mcp-runtime-replace]。
- 连接过程中若代次已变化（例如用户又改了一次配置），旧连接会立即关闭并返回 `Superseded` 失败状态，避免新旧两组同时存活 [@ref-letta-code-mcp-runtime-replace]。
- 单个服务端连接异常被捕获为 `status: "failed"` 并带 `error` 字符串，其余服务端继续连接 [@ref-letta-code-mcp-runtime-replace]。
- 切换智能体时 `useMcpCleanup` 关闭客户端 MCP 服务端，避免上一个智能体的子进程残留（该 hook 直接调用 `closeClientMcpServers`）。

固定来源没有提供重连、指数退避、连接超时或服务端健康缓存的明确值；MCP 客户端 `connectMcpServer` 只接收可选 `signal` 用于中止。因此“超时与重试策略”记为缺口：源码未设置显式超时，失败即失败，需要用户重新执行 `/mcp` 操作触发新一轮连接。

## Tools、resources、prompts 的可用范围 {#mcp-capabilities}

客户端连接后暴露的能力集合由 `ConnectedMcpServer` 定义：`name`、`tools` 数组，以及 `callTool(name, args)`；工具记录包含 `name`、`title`、`description`、`inputSchema`、`outputSchema`、`annotations`、`execution`、`_meta`、`icons` [@ref-letta-code-mcp-config-types]。源码没有为 resources 或 prompts 定义读取接口，也没有把它们纳入连接结果。

因此本章只对 tools 给出“可用”结论：工具可被列出、可按名称调用，返回 `content`、`isError`、`structuredContent`、`_meta`。resources 与 prompts 是否在服务端受管路径可用，固定来源没有说明，记为缺口 [@ref-letta-code-mcp-config-types]。

CLI 侧还提供事件相关子命令（`letta mcp events`、`letta mcp watch`），说明某些服务端在 tools 之外还实现了事件类型与订阅协议；它们不是 MCP 标准的 resources/prompts [@ref-letta-code-mcp-cli-usage]。

## 工具命名、过滤与实际可调用性 {#mcp-exposure}

工具名统一格式为 `mcp__` 加服务器名加 `__` 加工具名；服务器名与工具名中的非字母数字下划线字符会被替换为 `_`，空值退化为 `tool` [@ref-letta-code-mcp-tool-name]。

服务端受管工具的命名多做一层别名归一：先按“服务端条目在前、客户端条目在后”的稳定顺序分配唯一别名，重复别名追加 `_2`、`_3`；若服务端返回的工具名本身已带原服务器前缀，会先剥掉前缀再按别名重组 [@ref-letta-code-mcp-server-names]。这解决了同名服务器与重复工具名造成的冲突。

官方 SDK 文档给出了同样的命名空间形态，并说明 `allowedTools` 是可用性过滤器，若提供则必须显式包含每个客户端、MCP 与内置工具，MCP 条目支持 `mcp__exa__*` 这类服务器级通配 [@ref-letta-code-docs-mcp-configure]。

CLI 交互路径的可调用性需要谨慎区分：客户端本地服务端由 CLI 进程连接并可由 `/mcp` 管理；本章在交互式 CLI 的工具执行路径中未找到把它们注册为模型可直接调用外部工具的证据，模型侧的公开路径是统一目录命令 `letta mcp tools` / `schema` / `call`，配套内置 Skill `using-mcp-tools` 指导模型按名称调用 [@ref-letta-code-mcp-cli-usage]。headless 模式另有 `register_external_tools` 控制协议，可把宿主工具注册为外部工具。由于固定来源没有把“客户端 MCP 工具自动进入模型工具列表”说成官方行为，`mcp.exposure` 记为 `partial`。

## 诊断：配置、连接、工具与调用 {#mcp-diagnostics}

按层次检查：

- 配置是否被读取：看 `letta mcp list` 输出的服务端集合与 `letta mcp get server` 的脱敏配置；两者都接受 `--agent` 覆盖 [@ref-letta-code-mcp-cli-usage]。
- 服务端是否连接：`/mcp add` 与 `/mcp` 管理器会在连接失败时显示错误字符串；运行时状态对象区分 `connected` 与 `failed` 并携带 `tools` 数量 [@ref-letta-code-mcp-runtime-replace]。
- 工具是否可见：`letta mcp tools [server]` 仅列名称与描述，`--full` 才输出完整 schema；`letta mcp schema tool-name` 打印单工具完整 schema [@ref-letta-code-mcp-cli-usage]。
- 调用是否成功：`letta mcp call tool-name --args 'json'` 输出 MCP CallToolResult；大参数可用 `--args-file path|-` 从文件或标准输入读取 [@ref-letta-code-mcp-cli-usage]。

配置落盘的可见证据是 `agents[].mcpServers` 数组本身；如果 `/mcp add` 在连接阶段失败，源码会回滚数组而不写入设置，因此“设置里没有新增条目”是连接失败而非写入丢失 [@ref-letta-code-mcp-add-handler]。固定来源未提供独立的 `mcp doctor` 命令，诊断以 `letta mcp` 子命令与 `/mcp` 管理器为主。
