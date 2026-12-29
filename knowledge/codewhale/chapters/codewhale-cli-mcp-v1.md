---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-mcp-v1
harness_id: codewhale
topic: mcp
title: "Codewhale CLI 的 MCP：配置文件、传输、认证、生命周期、能力与诊断"
sections:
  - section_id: mcp-entry-config
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-config, ref-codewhale-mcp-fields, ref-codewhale-mcp-intro]
  - section_id: mcp-transport-auth
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-intro, ref-codewhale-mcp-fields, ref-codewhale-mcp-auth]
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-lifecycle, ref-codewhale-mcp-fields]
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-capabilities, ref-codewhale-mcp-intro]
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-exposure, ref-codewhale-mcp-fields]
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-mcp-diagnostics, ref-codewhale-mcp-config]
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry-config
        status: answered
        source_refs: [ref-codewhale-mcp-config, ref-codewhale-mcp-intro]
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry-config
        status: answered
        source_refs: [ref-codewhale-mcp-fields, ref-codewhale-mcp-config]
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport-auth
        status: answered
        source_refs: [ref-codewhale-mcp-intro, ref-codewhale-mcp-fields]
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport-auth
        status: answered
        source_refs: [ref-codewhale-mcp-auth, ref-codewhale-mcp-fields]
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: answered
        source_refs: [ref-codewhale-mcp-lifecycle, ref-codewhale-mcp-fields]
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: partial
        source_refs: [ref-codewhale-mcp-capabilities]
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: answered
        source_refs: [ref-codewhale-mcp-exposure, ref-codewhale-mcp-fields]
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: answered
        source_refs: [ref-codewhale-mcp-diagnostics, ref-codewhale-mcp-config]
---

本章固定来源是 commit `431c4c6` 上的 `docs/MCP.md`，覆盖当前 MCP 客户端运行时与作为 MCP server 的边界。该文档描述源码时点，未把行为映射到某个 npm 发行版本。

Codewhale 默认通过官方 MCP SDK 2.4 的宿主实现连接服务器，由 Rust 侧 broker 保留进程、网络、凭据、目录准入、审批与取消的最终权；也可把 `[extension_host] mcp_backend` 设为 `rust` 选回旧客户端，但宿主拒绝时不会自动回退。默认宿主需要受支持的 Node 运行时（`^22.19` 或 `>=24`），Bun 1.4 及以上是显式选择 。

## 配置入口与 server 定义 {#mcp-entry-config}

客户端配置默认在 `~/.codewhale/mcp.json`。可用配置键 `mcp_config_path` 或环境变量 `CODEWHALE_MCP_CONFIG` 改到绝对路径；相对路径会退回用户全局文件，而不是随启动目录变化。工作区还可以有 `.codewhale/mcp.json`，但它只有在工作区于用户配置中受信任、并且该文件字节被单独批准后才加载。批准记录保存为工作区 `projects` 条目里的 `mcp_sha256`，不写进仓库；符号链接的 `.codewhale` 或 `mcp.json` 被拒绝。文件后续任何变化（拉取、切分支）都会让其中所有 server 失效，直到重新审阅并批准 [@ref-codewhale-mcp-config]。

server 定义的公共形状是顶层 `servers` 或 `mcpServers` 映射，二者只能出现一个；同一文件同时写两者会解析失败 [@ref-codewhale-mcp-intro]。每个 server 的第一方字段包括：

| 字段 | 用途 | 条件与默认 |
| --- | --- | --- |
| `command` | 本地 stdio 可执行文件 | 本地 server 必填 |
| `args` | 参数数组 | 可选 |
| `env` | 子进程环境变量 | 可选；项目 stdio 继承工作区环境边界 |
| `url` | 远程 Streamable HTTP 端点 | 远程 server 使用；仅 URL 的条目有效 |
| `transport` | `"sse"` 选择旧 SSE | 可选；默认从 `command` 或 `url` 推断 |
| `disabled`, `enabled` | 启停 | `enabled` 默认 true |
| `required` | 连接失败是否阻断启动校验 | 可选 |
| `lazy` | 启动时不连接，等按需使用 | 默认 false |
| `connect_timeout`,`execute_timeout`,`read_timeout` | 三套独立预算 | 默认 30、1800、120 秒 |
| `enabled_tools`,`disabled_tools` | 服务器内工具允许/拒绝表 | 拒绝表在允许表之后应用 |
| `always_allow_tools` | 跨工作区固定允许的工具名 | 只从全局配置接受 |
| `headers`,`env_headers`,`bearer_token_env_var` | HTTP 头与凭据来源 | 详见认证一节 |
| `allow_private_network` | 允许该配置源的私有 DNS | 默认 false，仅配置源生效 |
| `scopes`,`oauth`,`oauth_resource` | OAuth 参数 | 仅直接 URL server |

上表依据 `docs/MCP.md` 的 Server Fields 段 [@ref-codewhale-mcp-fields]。字段值以 JSON 字面量保存；凭据优先用环境变量引用，而不是把 token 写进文件。最小 stdio 配置如下，依据同段：

```json
{
  "servers": {
    "local-docs": {
      "command": "node",
      "args": ["./mcp-server.js"],
      "env": {},
      "disabled": false
    }
  }
}
```

远程条目用 `url` 取代 `command`。项目 stdio server 的工作目录默认是工作区；全局 stdio 随宿主进程。`env` 是字面映射，`env_headers` 才是“头名到环境变量名”的映射，二者不要混用。

## 本地与远程传输、认证 {#mcp-transport-auth}

支持本地 stdio 子进程、远程 Streamable HTTP，以及服务器仍支持时的旧 SSE。stdio 由 Codewhale 以普通子进程启动，没有额外操作系统沙箱包装；远程 HTTP/SSE 由客户端建立连接并对公网地址做 DNS 校验和地址固定。配置了 `localhost` 或私有 IP 字面量即显式允许该端点；私有 DNS 名需要在 server 配置里设 `allow_private_network: true`，该例外只覆盖配置的 scheme、host、port 源，不覆盖重定向或 OAuth 的其他源 [@ref-codewhale-mcp-intro]。

直接 URL server 的凭据按固定顺序应用：先 `headers` 与 `env_headers`，再在没有 Authorization 头时由 `bearer_token_env_var` 添加 Bearer，最后才使用已存 OAuth 凭据。推荐写成环境变量引用：

```json
{
  "servers": {
    "remote": {
      "url": "https://example.com/mcp",
      "bearer_token_env_var": "EXAMPLE_MCP_TOKEN"
    }
  }
}
```

OAuth 流程是：添加 URL server，运行 `codewhale mcp login remote`，客户端发现授权元数据、打开浏览器、在本地回调监听、交换 code，并把 token 响应存入 Codewhale secrets 后端。存下的凭据按 server 名与 URL 查找，并在请求前尽可能刷新；还记录发现到的 issuer 与 resource，重载时两者不匹配就必须重新登录。回调端口和 URL 可用用户级 `mcp_oauth_callback_port` 与 `mcp_oauth_callback_url` 固定，项目级配置里的这两个字段被忽略 [@ref-codewhale-mcp-auth]。

`headers` 的字面值不会做 `${ENV}` 展开；需要环境变量时用 `env_headers` 或 `bearer_token_env_var`。OAuth 端点、授权 URL 必须是 HTTPS 或显式 loopback HTTP，且不能带用户名、片段或控制字符。插件贡献的远程 MCP 禁用 OAuth，只能用环境变量支持的凭据 [@ref-codewhale-mcp-fields]。

## 连接生命周期 {#mcp-lifecycle}

会话启动时，所有启用且被允许的 server 在后台并发启动，不阻塞第一轮。`lazy = true` 的 server 保持未启动，直到某一轮的允许工具集覆盖其 `mcp_SERVER_*` 名称、模型调用解析到它的工具，或用户执行 `/mcp retry`。`required` 即使同时 lazy 也在启动时连接，让失败在首轮之前暴露。尚未连上的 server 在 `/mcp` 显示 `not connected`，不会假装 `connecting`；只有握手确实在飞时才显示 connecting [@ref-codewhale-mcp-lifecycle]。

`/new`、`/resume`、`/load`、切换会话、改 Provider/Profile/插件时，用户配置的 stdio server 可以继续运行，进程随会话或引擎迁移，前提是配置、工作区与 MCP 后端不变；它内存里的浏览器会话与登录也随之保留。HTTP/SSE server 会重连，以拾取当前凭据与网络策略。运行时新增的 server 与插件贡献的 server 不参与迁移，在这些边界关闭；切换工作区会重启所有 server。`/mcp reload` 重建当前会话的实时池；失败的 reload 保留旧池并说明原因 [@ref-codewhale-mcp-lifecycle]。

目录不是一次抓取后永久缓存。每个连接独立持有自己的 tools、resources、resource templates、prompts 与 skills；每次重连、登录与配置重载都会重新发现。连接内会在五秒监督扫描时重验：列表页带 `ttlMs` 且最早 TTL 到期，或服务器发出 tools/resources/prompts 的 list_changed 通知。没有 `ttlMs` 的列表保持到事件发生。目录变化后，按旧目录解析的调用被拒绝并要求重试，下一轮模型请求拿到新工具列表；重验失败会退役连接并进入普通重连监督，不提供陈旧目录 [@ref-codewhale-mcp-lifecycle]。

超时是独立的：`connect_timeout` 覆盖 spawn、initialize 与首次 tools/list，经 `npx`、`pnpx`、`bunx`、`uvx` 启动且未单独配置时首次下载至少 120 秒；`execute_timeout` 是每次 tools/call 与 prompts/get 的预算；`read_timeout` 约束握手与发现期间的每次回复等待，也是 resources/read 的预算。预算耗尽时连接保留，迟到回复被丢弃；中断轮次会立刻停止等待，但当前实现尚未发送 cancelled 通知 [@ref-codewhale-mcp-fields]。

## 能力面：tools、resources、prompts、skills 与 Apps {#mcp-capabilities}

工具通过 `tools/list` 被发现，模型侧名称是 `mcp_SERVER_TOOL`。资源与提示由 CLI 辅助工具暴露：`list_mcp_resources`、`list_mcp_resource_templates`、`mcp_read_resource`（别名 `read_mcp_resource`）与 `mcp_get_prompt`。它们不能互相代表：没有工具并不等于没有资源，反过来也一样 [@ref-codewhale-mcp-capabilities]。

服务器若声明 MCP Skills 扩展 `capabilities.extensions["io.modelcontextprotocol/skills"]`，客户端会随目录读取 `skills/list`，但有严格保留条件：`SKILL.md` URI 必须在该 server 自己的 resources 列表内；frontmatter 有 name 与 description；每个文件位于 skill 根下且路径段不含 `.`、`..`、`%`、`?`、`#`；每个摘要为 `sha256:` 加 64 位小写十六进制；总计不超过 512 个文件与 16 MiB。`"dynamic"` skills 无法验证，被跳过。保留的 skill 出现在资源列表并带 `skill` 字段，但列出不会加载或激活它；读取时客户端核对 server 返回的正是该 URI、大小与摘要，不匹配即拒绝。**已知缺口**：MCP skills 尚未合并进原生 Skill 目录、`/skills` 或 Skill 激活路径 [@ref-codewhale-mcp-capabilities]。

MCP Apps 使用 `ui://` 资源与 `text/html;profile=mcp-app`，Desktop 与 `codewhale web` 在 `sandbox="allow-scripts"` 的 iframe 内渲染，并施加零网络 CSP。`visibility: ["app"]` 的工具有意从模型目录隐藏，但可由拥有它的 server UI 调用。客户端不实现订阅、list-change 通知以外的持续监控、tasks 或交互审批；作为 outbound server 的 `codewhale serve --mcp` 也不广告 MCP Apps [@ref-codewhale-mcp-intro]。

## 工具暴露、过滤与审批 {#mcp-exposure}

server 名限制为 1–128 个 ASCII 字母、数字、`.`、`_`、`-`，以字母、数字或下划线开头；`plugin-` 前缀保留给经审阅插件。工具名使用同样规则，不安全的条目被跳过。结果里的保留 `_meta` 与 `resultType` 字段会递归剥离后才给模型 [@ref-codewhale-mcp-exposure]。

能力可见性由三层叠加：server 级 `enabled_tools` 白名单与 `disabled_tools` 黑名单；`permissions.toml` 中按精确工具名（无 `path`）的 `deny`、`ask`、`allow` 规则；以及会话审批姿态。只读资源/提示辅助在 Ask 与 Auto-Review 且策略允许时可以免提示，带副作用的 MCP 工具需要审批；Auto-Review 会把未验证 server 的只读声明也送审。Full Access 跳过普通审批，但显式 `deny` 与 `disabled_tools` 仍然阻断 [@ref-codewhale-mcp-exposure]。

`always_allow_tools` 是跨工作区的固定允许，但只从全局 server 配置接受，项目或插件声明不能授予；关闭优先于允许。插件贡献的 server 使用碰撞安全身份 `plugin-插件名长度-插件-服务器`，并沿用相同的审批与工具过滤路径。模型在会话内新增 server 虽然可能出现在配置里，但不能使用 `allow_private_network` 例外，也不能借插件身份获得信任 [@ref-codewhale-mcp-fields]。

## 诊断与排错 {#mcp-diagnostics}

第一步是分清“配置读到了”“进程连上了”“工具可见”“调用成功”。`codewhale mcp validate` 会在自己的进程里启动并连接已启用且被允许的 server，报告连接与发现失败；它不是静态检查，也不会把连接挂到正在运行的 TUI。`/mcp validate` 只报告 TUI 上次记录的 MCP 快照，并重新读取配置文件而不连接，因此能看到配置加载错误、快照未观察到的 server 以及待 reload 状态；`/mcp reload` 才是热重建 [@ref-codewhale-mcp-diagnostics]。

`codewhale mcp tools [server]` 在自己的进程里列出工具，等于一次独立探测；`codewhale mcp connect NAME` 同样不附着到运行中的会话。要在会话内连接一个 server，用 `/mcp retry NAME`；要重读配置并重连全部，用 `/mcp reload`。`codewhale doctor --full` 使用与其他命令相同的配置解析，确认 `mcp_config_path` 指向哪里、是否存在，并报告等待批准的项目文件 [@ref-codewhale-mcp-config]。

常见判断顺序：配置路径由 doctor 确认；`/mcp validate` 看配置错误与未观察到的 server；工具缺失时先 `/mcp reload`，不要期待 validate 重建目录；配置缺失可 `codewhale mcp init --force`；最后从 shell 直接运行 server 命令，确认它支持 `tools/list`。若 server 返回 401，`codewhale mcp connect` 会指出需要 OAuth 并指向 `codewhale mcp login`；资源列表也会以 `authentication_required` 条目显形，而不是静默为空 [@ref-codewhale-mcp-diagnostics]。
