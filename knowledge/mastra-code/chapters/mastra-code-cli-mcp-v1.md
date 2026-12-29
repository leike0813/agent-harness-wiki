---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-mcp-v1
harness_id: mastra-code
topic: mcp
title: "Mastra Code 的 MCP：配置优先级、stdio/HTTP 传输、OAuth、生命周期与诊断"
sections:
  - section_id: mcp-entry
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-config-priority, ref-mastra-code-mcp-load, ref-mastra-code-doc-mcp, ref-mastra-code-doc-workspace-trust, ref-mastra-code-config-dir]
  - section_id: mcp-definition
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-types, ref-mastra-code-mcp-validate, ref-mastra-code-mcp-env-expand, ref-mastra-code-mcp-classify, ref-mastra-code-doc-mcp]
  - section_id: mcp-transport
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-classify, ref-mastra-code-mcp-connect, ref-mastra-code-mcp-types, ref-mastra-code-doc-mcp, ref-mastra-code-mcp-tasks, ref-mastra-code-doc-mcp-startup]
  - section_id: mcp-auth
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-env-expand, ref-mastra-code-mcp-oauth, ref-mastra-code-doc-mcp-oauth, ref-mastra-code-mcp-types]
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-timeout, ref-mastra-code-mcp-disable, ref-mastra-code-mcp-stderr, ref-mastra-code-mcp-oauth, ref-mastra-code-doc-mcp-startup]
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-types, ref-mastra-code-mcp-namespace, ref-mastra-code-doc-mcp-startup, ref-mastra-code-doc-mcp]
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-namespace, ref-mastra-code-mcp-disable, ref-mastra-code-mcp-load, ref-mastra-code-doc-mcp-startup]
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-classify, ref-mastra-code-mcp-merge, ref-mastra-code-mcp-stderr, ref-mastra-code-doc-mcp-startup, ref-mastra-code-mcp-load]
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry
        status: answered
        source_refs: [ref-mastra-code-mcp-config-priority, ref-mastra-code-mcp-load, ref-mastra-code-doc-mcp, ref-mastra-code-doc-workspace-trust]
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-definition
        status: answered
        source_refs: [ref-mastra-code-mcp-types, ref-mastra-code-mcp-validate, ref-mastra-code-mcp-env-expand, ref-mastra-code-mcp-classify, ref-mastra-code-doc-mcp]
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport
        status: answered
        source_refs: [ref-mastra-code-mcp-classify, ref-mastra-code-mcp-connect, ref-mastra-code-mcp-types, ref-mastra-code-doc-mcp]
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-auth
        status: answered
        source_refs: [ref-mastra-code-mcp-env-expand, ref-mastra-code-mcp-oauth, ref-mastra-code-doc-mcp-oauth]
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: answered
        source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-timeout, ref-mastra-code-mcp-disable, ref-mastra-code-mcp-stderr, ref-mastra-code-doc-mcp-startup]
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: partial
        source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-types, ref-mastra-code-mcp-namespace, ref-mastra-code-doc-mcp-startup]
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: answered
        source_refs: [ref-mastra-code-mcp-namespace, ref-mastra-code-mcp-disable, ref-mastra-code-mcp-load, ref-mastra-code-doc-mcp-startup]
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: partial
        source_refs: [ref-mastra-code-mcp-connect, ref-mastra-code-mcp-classify, ref-mastra-code-mcp-merge, ref-mastra-code-mcp-stderr, ref-mastra-code-doc-mcp-startup]
---

固定来源为 mastra-ai/mastra 提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/mcp/` 与 code.mastra.ai 的 llms-full.txt。文档与提交无 npm 版本映射，结论停留在源码与文档层。

## 配置入口、作用域与信任 {#mcp-entry}

MCP server 定义写在 JSON 文件的 `mcpServers` 对象里，按 server 名合并。源码注释给出的优先级从低到高是：`~/.claude.json`（Claude Code 全局，选择启用）、`$CODEX_HOME/config.toml`（Codex 全局，选择启用）、`.claude/settings.local.json`、`~/.mastracode/mcp.json`、项目根 `.mcp.json`、`.mastracode/mcp.json`。[@ref-mastra-code-mcp-config-priority]

加载时的实际门控：[@ref-mastra-code-mcp-load]

- 全局 Mastra Code 文件始终读取。
- 项目根 `.mcp.json`、项目 `.mastracode/mcp.json`、`.claude/settings.local.json` 只有在 `trustWorkspace` 为 true 时读取；未信任的工作区不会加载它们。
- Claude Code 全局与 Codex 全局是两个独立的 opt-in 开关（`settings.json` 的 `mcp.claudeCodeGlobal` / `mcp.codexGlobal`）。
- `configDir` 改变的是项目与全局的 Mastra Code 路径（例如 `.mastracode` 变为 `.acme-code`）。

工作区信任的边界由 `workspaceSources()` 计算：项目存在 hooks、MCP 文件或插件登记时会询问；用户级配置不受影响，`--trust-workspace` 或 SDK `trustWorkspace: true` 可跳过询问。[@ref-mastra-code-doc-workspace-trust] [@ref-mastra-code-config-dir]

官方文档的六行优先级表与源码一致，并说明项目配置按 server 名覆盖全局。[@ref-mastra-code-doc-mcp]

## Server 定义字段与环境变量展开 {#mcp-definition}

stdio 条目以 `command` 存在为标志，字段为 `command`、`args`、`env`；HTTP 条目以 `url` 存在为标志，字段为 `url`、`headers`、`oauth`。两者都可选 `tasks`。类型定义里 stdio 还声明了 `cwd`，但配置校验函数构造条目时只复制 `command`、`args`、`env`，**不会保留 `cwd`**；文档也没有给出 cwd 字段。这是当前源码的缺口，不要依赖它设置服务器工作目录。[@ref-mastra-code-mcp-types] [@ref-mastra-code-mcp-validate]

`url`、`headers` 的每个字符串值、`env` 的每个字符串值都会做变量展开，支持 `${VAR}`、`${VAR:-默认}` 与 `$VAR`；变量未设置或为空时使用默认值，无默认则为空字符串。URL 也会在分类阶段先展开再校验合法性。[@ref-mastra-code-mcp-env-expand] [@ref-mastra-code-mcp-classify]

| 字段 | 必填 | 用途 | 生效条件 |
| --- | --- | --- | --- |
| `command` | stdio 必填 | 启动本地进程 | 与 `url` 互斥 |
| `args` | 否 | 命令参数数组 | 仅字符串数组会被采用 |
| `env` | 否 | 传给子进程的环境变量 | 值做变量展开 |
| `cwd` | 声明但未落地 | 服务器工作目录 | 当前加载器忽略 |
| `url` | HTTP 必填 | Streamable HTTP 或 SSE 端点 | 必须能构造 URL |
| `headers` | 否 | 静态请求头 | 值做变量展开 |
| `oauth` | 否 | MCP 授权流程配置 | 仅 HTTP |
| `tasks` | 否 | 接受 MCP Tasks 扩展 | `true` 或含毫秒字段的对象 |

最小 stdio 配置（`.mastracode/mcp.json`，字段与示例语法来自文档，凭据为占位）：[@ref-mastra-code-doc-mcp]

```json
{
  "mcpServers": {
    "local-tools": {
      "command": "npx",
      "args": ["-y", "@acme/mcp-server"],
      "env": { "ACME_TOKEN": "${ACME_TOKEN}" }
    }
  }
}
```

## stdio 与 HTTP 传输 {#mcp-transport}

分类函数只认两种形态：有字符串 `command` 即 stdio；有字符串 `url` 即 HTTP；两者同时出现、URL 非法、两者都缺失都记为 skipped 并附原因。[@ref-mastra-code-mcp-classify]

连接阶段把所有未禁用的 server 定义交给 `@mastra/mcp` 的 `MCPClient`，一次发现各自工具集。因此 stdio 与 HTTP 走同一套连接与工具收集路径，传输差异由 `@mastra/mcp` 处理（HTTP 支持 Streamable HTTP 与 SSE）。[@ref-mastra-code-mcp-connect] [@ref-mastra-code-mcp-types]

HTTP 配置示例（文档来源；端点与 token 为占位）：[@ref-mastra-code-doc-mcp]

```json
{
  "mcpServers": {
    "remote-api": {
      "url": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer ${REMOTE_MCP_TOKEN}" }
    }
  }
}
```

MCP Tasks 是两者都可选的实验性扩展：`tasks: true` 或 `{ "pollIntervalMs": 5000, "maxWaitMs": 1800000 }`，轮询间隔与最长等待都必须是正整数字节级毫秒值（上限为平台定时器最大值）。开启后服务器可以把长时间工具调用回转为任务，Mastra Code 轮询到结束再返回结果；任务若要求用户输入则调用失败。[@ref-mastra-code-mcp-tasks] [@ref-mastra-code-doc-mcp]

官方文档对启动行为的描述是“连接所有配置服务器并报告状态”，没有说明底层协议实现细节。[@ref-mastra-code-doc-mcp-startup]

## 认证：Header、环境变量与 OAuth {#mcp-auth}

静态凭据有两种写法：直接在 `headers` 写值，或用 `${VAR}` 引用环境变量（推荐，避免把 token 写进仓库）。`env` 中的值同样支持展开，且展开发生在传给 stdio 子进程之前。[@ref-mastra-code-mcp-env-expand]

HTTP OAuth 的 `oauth` 对象字段为 `redirectUrl`、`callbackPort`、`clientName`、`scopes`、`clientId`、`clientSecret`。`redirectUrl` 与 `callbackPort` 互斥；`callbackPort` 合成 `http://localhost:端口/callback`；重定向 URL 必须是 HTTPS，除非是 loopback HTTP。OAuth 客户端数据与 token 存在应用数据目录（`mcp-oauth/` 下按指纹命名的文件）。[@ref-mastra-code-mcp-oauth] [@ref-mastra-code-mcp-types]

示例（文档来源，客户端凭据为占位）：[@ref-mastra-code-doc-mcp-oauth]

```json
{
  "mcpServers": {
    "remote-api": {
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "callbackPort": 3118,
        "clientId": "your-client-id"
      }
    }
  }
}
```

没有发现从任意环境变量自动注入 OAuth client secret 的规则；`clientSecret` 直接写在文件里，文档提醒不要提交真实值。Header 中的 `Authorization` 与 OAuth 的交互未见专门说明，属于未覆盖的边界。

## 生命周期：启动、超时、禁用与重连 {#mcp-lifecycle}

启动时一次连接所有启用 server。每个 server 先置为 `connecting` 状态，再并行发现工具；某个 server 超时不会阻塞其他 server 的状态与工具。单 server 发现超时默认 60 秒；超时的 server 连接仍可能继续，之后会再发现一次以便冷启动的 `npx` 最终就绪。客户端整体超时设为 7 天常量。OAuth 需要授权的 HTTP server 会被标记，并可由 `/mcp` 触发授权流程。[@ref-mastra-code-mcp-connect] [@ref-mastra-code-mcp-timeout] [@ref-mastra-code-mcp-oauth]

禁用状态分成三层：全局总开关（`allDisabled`）、按 server 的全局禁用集合、按项目覆盖。判断顺序是总开关优先，其次项目覆盖（enabled/disabled），最后全局默认。禁用的 server 仍出现在状态中，但工具不会注册给 agent；`/mcp disable` 与 `--global` 的持久化就落在这两层状态里。调整后连接会重建。[@ref-mastra-code-mcp-disable]

stdio server 的 stderr 会被缓存（最多 200 行），供 `/mcp` 排查启动失败；同一流只捕获一次，避免重复行。[@ref-mastra-code-mcp-stderr]

启动报告形如 `MCP: 2 server(s) connected, 15 tool(s)`；无效条目会带原因跳过。[@ref-mastra-code-doc-mcp-startup]

## 能力发现：Tools、Resources、Prompts {#mcp-capabilities}

已实现的是 **tools**：`listToolsetsWithErrors()` 按 server 收集工具集，`applyServerResult` 把工具注册为 `serverName_toolName`。这份源码中没有 `listResources`、`readResource`、`listPrompts` 或 `getPrompt` 的调用点，agent 的工具列表也只来自工具集。[@ref-mastra-code-mcp-connect] [@ref-mastra-code-mcp-namespace]

因此：MCP resources 与 prompts 在当前 CLI 源码中没有面向 agent 的暴露路径；把它们当作可用能力会落空。这个结论是“源码未见实现”，不是官方声明的不支持，故状态记为 partial。类型定义只描述 tools 用途（“Servers provide external tools”）。[@ref-mastra-code-mcp-types]

文档也只承诺“make their tools available”，并以工具计数报告启动结果。[@ref-mastra-code-doc-mcp-startup] [@ref-mastra-code-doc-mcp]

## 工具命名、过滤与可见性 {#mcp-exposure}

连接成功的 server 的每个工具都以 `serverName_toolName` 注册；server 名中的下划线不会与工具名混淆。禁用的 server 不产出工具，因此其工具从 agent 列表中消失。信任未通过时，项目级 MCP 文件整份不读，服务器根本不会出现。显式传入的 `mcpServers`（SDK `extraServers`）在合并时优先级最高，会覆盖文件中的同名定义。[@ref-mastra-code-mcp-namespace] [@ref-mastra-code-mcp-disable] [@ref-mastra-code-mcp-load]

工具名过滤（例如只允许某几个 MCP 工具）在源码中未见专门机制；权限审批属于工具调用层（`permissionRules.tools`），可以按工具名允许/询问/拒绝，但它不改变“哪些工具在列表中”。这一点与文档只描述命名空间一致。[@ref-mastra-code-doc-mcp-startup]

## 诊断路径 {#mcp-diagnostics}

按顺序排查：

1. **配置是否被读**：确认文件路径与优先级；项目文件需要工作区信任。高优先级文件的同名 server 会覆盖低优先级，因此“改了不生效”常是被更高优先级条目覆盖。[@ref-mastra-code-mcp-load]
2. **条目是否合法**：启动日志与 `/mcp` 会显示 skipped 原因（同时有 command 与 url、URL 非法、oauth 配置冲突等）；合并时被更高优先级有效条目解决的 skip 会被移除，否则按 server 名去重保留最后一个原因。[@ref-mastra-code-mcp-classify] [@ref-mastra-code-mcp-merge]
3. **是否连上**：`/mcp` 列出每个 server 的连接状态、传输类型与工具数；启动行给出总数。连接失败或超时可看 stderr 缓存。[@ref-mastra-code-mcp-connect] [@ref-mastra-code-mcp-stderr]
4. **工具是否可见**：确认 server 未被 `/mcp disable` 或全局开关禁用；工具名以 server 名前缀出现。
5. **调用是否成功**：日志中没有专门的“调用成功”事件，只能依赖工具结果与 stderr。

缺口：没有看到把 server 状态导出为 JSON 或单 server 重试计数的入口；`/mcp` 的具体渲染未在本次来源中逐项核对，属于文档描述层。[@ref-mastra-code-doc-mcp-startup]
