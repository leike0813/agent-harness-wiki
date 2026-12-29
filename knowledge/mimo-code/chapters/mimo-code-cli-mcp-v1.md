---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-mcp-v1
harness_id: mimo-code
topic: mcp
title: "MiMo Code CLI 的 MCP：配置、传输、认证、能力与诊断"
sections:
  - section_id: mcp-entry
    surface_ids: [cli]
    source_refs: [ref-mimo-code-config-paths, ref-mimo-code-config-load, ref-mimo-code-mcp-remote, ref-mimo-code-readme-mcp]
  - section_id: mcp-definition
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-local, ref-mimo-code-mcp-remote, ref-mimo-code-mcp-variable, ref-mimo-code-mcp-claude]
  - section_id: mcp-transport
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-connect-remote, ref-mimo-code-mcp-connect-local, ref-mimo-code-mcp-claude]
  - section_id: mcp-auth
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-oauth-fields, ref-mimo-code-mcp-oauth-store, ref-mimo-code-mcp-cli, ref-mimo-code-mcp-debug, ref-mimo-code-readme-mcp]
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-startup, ref-mimo-code-mcp-local, ref-mimo-code-mcp-watch]
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-convert, ref-mimo-code-mcp-prompts-resources, ref-mimo-code-mcp-resource-read, ref-mimo-code-mcp-tool-search]
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-exposure, ref-mimo-code-mcp-ask, ref-mimo-code-mcp-local]
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-mcp-cli, ref-mimo-code-mcp-debug, ref-mimo-code-config-debug, ref-mimo-code-mcp-startup]
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry
        status: answered
        source_refs: [ref-mimo-code-config-paths, ref-mimo-code-config-load, ref-mimo-code-readme-mcp]
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-definition
        status: answered
        source_refs: [ref-mimo-code-mcp-local, ref-mimo-code-mcp-remote, ref-mimo-code-mcp-variable, ref-mimo-code-mcp-claude]
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport
        status: answered
        source_refs: [ref-mimo-code-mcp-connect-remote, ref-mimo-code-mcp-connect-local, ref-mimo-code-mcp-claude]
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-auth
        status: answered
        source_refs: [ref-mimo-code-mcp-oauth-fields, ref-mimo-code-mcp-oauth-store, ref-mimo-code-mcp-cli, ref-mimo-code-mcp-debug, ref-mimo-code-readme-mcp]
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: partial
        source_refs: [ref-mimo-code-mcp-startup, ref-mimo-code-mcp-local, ref-mimo-code-mcp-watch]
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: answered
        source_refs: [ref-mimo-code-mcp-convert, ref-mimo-code-mcp-prompts-resources, ref-mimo-code-mcp-resource-read, ref-mimo-code-mcp-tool-search]
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: answered
        source_refs: [ref-mimo-code-mcp-exposure, ref-mimo-code-mcp-ask, ref-mimo-code-mcp-local]
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: answered
        source_refs: [ref-mimo-code-mcp-cli, ref-mimo-code-mcp-debug, ref-mimo-code-config-debug]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/config/mcp.ts`、`packages/cli/src/mcp/`、`packages/cli/src/session/prompt.ts`、`packages/cli/src/tool/mcp-tool-search.ts`、`packages/cli/src/cli/cmd/mcp.ts`，以及 README 的 MCP 示例。MiMoCode 是 OpenCode 的 fork，因此 MCP 机制沿用其客户端模型并增加了 MiMoCode 自己的状态、审批与工具搜索层。以下结论均为源码级行为，不声明与某个发布版本的一一对应。

## 配置入口与作用域 {#mcp-entry}

MCP server 写在主配置的 `mcp` 对象里，配置文件的合并规则决定作用域：

- 全局：`~/.config/mimocode/mimocode.json` 或 `mimocode.jsonc`（XDG config，`MIMOCODE_HOME` 可改根）。
- 项目：从当前目录向仓库根逐级向上的 `.mimocode/mimocode.json` / `.jsonc`，后加载者覆盖先加载者；`MIMOCODE_DISABLE_PROJECT_CONFIG=true` 会跳过项目层 [@ref-mimo-code-config-load]。
- 额外目录：`MIMOCODE_CONFIG_DIR` 指向的目录也会作为 `.mimocode` 风格目录加载；`MIMOCODE_CONFIG` 可指定单个配置文件 [@ref-mimo-code-config-paths]。
- Claude Code 的 `.claude.json` 会自动导入为 MCP 条目，除非 `MIMOCODE_DISABLE_CLAUDE_CODE_MCP` 生效；导入项来源标为 `claude`，同名时以 MiMoCode 配置的合并结果为准 [@ref-mimo-code-config-load]。

```jsonc
// 依据 config/mcp.ts 与 README 的搜索示例；项目 .mimocode/mimocode.jsonc
{
  "mcp": {
    "tavily": {
      "type": "remote",
      "url": "https://mcp.tavily.com/mcp/",
      "headers": { "Authorization": "Bearer {env:TAVILY_API_KEY}" }
    }
  }
}
```

`mimo mcp add` 交互式写入当前项目或全局配置；README 用同一 `mcp` 键演示 remote 与 local 两种条目，并说明可用 `{env:VAR}` 注入密钥 [@ref-mimo-code-mcp-remote] [@ref-mimo-code-readme-mcp]。对象合并采用深层合并：同一 server 名在多个作用域出现时，后加载的字段覆盖前者，数组整体替换；`enabled: false` 保留条目但禁用它。

## Server 定义字段 {#mcp-definition}

判别字段是 `type`，只接受 `local` 与 `remote`；缺少 `type` 的条目会被忽略并记录 `Ignoring MCP config entry without type` [@ref-mimo-code-mcp-local]。第一方字段如下：

| 字段 | local | remote | 说明 |
| --- | --- | --- | --- |
| `type` | 必填 `"local"` | 必填 `"remote"` | 传输判别 |
| `command` | 必填字符串数组 | — | 可执行文件与参数，第一项是命令 |
| `environment` | 可选字符串映射 | — | 追加到子进程环境 |
| `url` | — | 必填字符串 | 远程 MCP 端点 |
| `headers` | — | 可选字符串映射 | 每次请求附带的 HTTP 头 |
| `oauth` | — | 可选对象或 `false` | 关闭自动 OAuth 检测或提供 client 配置 |
| `enabled` | 可选布尔 | 可选布尔 | `false` 启动时不连接 |
| `timeout` | 可选数字（毫秒） | 可选数字（毫秒） | 请求/连接超时，默认 5000 |
| `sampling` | `deny`/`ask`/`allow` | 同左 | 对 server 发起的 `sampling/createMessage` 的策略 |
| `alwaysDirectTools` | 可选字符串数组 | 同左 | 这些工具跳过延迟搜索，直接成为顶层工具 |

本地命令的工作目录是当前实例目录（项目目录），环境由宿主环境加 `environment` 覆盖；源码注释特别说明 MCP 子进程作为用户运行的第三方二进制，因此不会继承宿主凭据或配置内容，`opencode` 作为嵌套 server 时会回落到磁盘上的 `auth.json` 与配置文件 [@ref-mimo-code-mcp-connect-local]。远程条目使用 `headers` 原样附加到 StreamableHTTP 与 SSE 请求 [@ref-mimo-code-mcp-remote]。

配置文本在读取前会做两种替换：`{env:VAR}` 取进程环境，缺失时替换为空字符串；`{file:path}` 读取文件内容，相对路径相对声明它的配置文件，`~/` 展开为 home。`{file:...}` 出现在 `//` 注释行内时保持原样 [@ref-mimo-code-mcp-variable]。这套替换对整个配置文件生效，不只是 MCP 字段。

Claude Code 导入只接受 `stdio`/`local` 与 `http`/`streamable-http`/`remote`；`sse` 类型被明确拒绝并给出 `unsupported transport "sse"` 警告，`args` 必须是字符串数组，`disabled: true` 或 `enabled: false` 都映射为 `enabled: false` [@ref-mimo-code-mcp-claude]。

## 传输 {#mcp-transport}

- **本地 stdio**：`type: "local"` 用 `command[0]` 与其余参数启动子进程，通过 `ObservingStdioTransport` 连接。宿主记录子进程退出码与 stderr 快照；连接失败时优先报告自然退出，`hostShutdown` 被视为宿主清理而非启动失败 [@ref-mimo-code-mcp-connect-local]。
- **远程 Streamable HTTP**：`type: "remote"` 先试 `StreamableHTTPClientTransport`，同一 URL 再用 `SSEClientTransport` 回退；两者都使用配置的 `headers` 和 OAuth 包装后的 fetch [@ref-mimo-code-mcp-connect-remote]。因此 `url` 应指向 MCP 端点本身，不需要在配置里指定 `http` 或 `sse` 子类型。
- Claude 导入的 `sse` 条目被拒绝，因为导入映射只接受 `http`/`streamable-http`/`remote` 三者 [@ref-mimo-code-mcp-claude]。README 的 remote 示例也只写 `type: "remote"` 与 `url`，没有 transport 子字段 [@ref-mimo-code-readme-mcp]。

连接超时统一取 `timeout ?? 5000` 毫秒；远程连接失败会记录最后一个传输尝试的状态，本地连接失败则带上 stderr 尾部与退出码快照。源码没有提供自定义 HTTP 方法、代理或双向 TLS 的配置字段；若需要这些，只能放在进程环境或反向代理层。

## 认证与凭据 {#mcp-auth}

远程 MCP 的认证有三条路径：

1. **静态 Header**：`headers` 直接写入 token（示例用 `{env:VAR}` 避免明文）。只要存在 `Authorization` 头，OAuth 自动检测就被关闭；显式 `oauth: false` 也会关闭 [@ref-mimo-code-mcp-remote]。
2. **OAuth 自动检测**：未提供 `Authorization` 且 `oauth` 不为 `false` 时，客户端按 MCP OAuth 规范探测授权服务器，支持动态客户端注册（默认）、预注册 `clientId`/`clientSecret`、`scope` 与自定义 `redirectUri`；默认回调为 `http://127.0.0.1:19876/mcp/oauth/callback` [@ref-mimo-code-mcp-oauth-fields]。
3. **已存授权**：OAuth grant 存于数据目录的 `mcp-auth.json`，写入采用同目录临时文件加 rename，POSIX 下 chmod 0600；删除授权即删除该文件或对应条目 [@ref-mimo-code-mcp-oauth-store]。

`mimo mcp auth [name]` 启动登录；`--no-browser` 打印授权 URL，`--registration auto|cimd|dcr` 选择注册策略。登录成功显示 `connected`，需要预注册客户端时提示在配置中补 `clientId`/`clientSecret`，远程 server 本身的 `needs_client_registration` 会在 `mimo mcp list` 中显示为失败并附错误 [@ref-mimo-code-mcp-cli]。`mimo mcp debug 名称` 会显示 URL（已脱敏）、认证状态、issuer、client ID、过期时间、refresh token 是否存在，并做一次 initialize 探测，是排查 OAuth 的首选入口 [@ref-mimo-code-mcp-debug]。README 的 remote 示例同样用 `headers` 加 `{env:VAR}` 注入密钥 [@ref-mimo-code-readme-mcp]。

凭据来源：配置中的明文只建议用环境变量占位；运行期 `{env:...}` 在加载配置时展开。源码没有 keychain 集成，OAuth token 与 `clientId` 都可能以 JSON 明文落在 `mcp-auth.json` 中，因此该文件权限与备份策略需要按敏感文件对待。

## 生命周期：启动、禁用、重连与超时 {#mcp-lifecycle}

- 启用且 `enabled !== false` 的条目在 MCP 状态初始化时先记为 `pending`，随后以无界并发在后台连接；首轮 prompt 不会等待最慢的 server，`tools()` 只做有界等待，未完成的 server 留给后续步骤 [@ref-mimo-code-mcp-startup]。
- `enabled: false` 直接写 `disabled`，不创建 client，也不列入工具 [@ref-mimo-code-mcp-local]。
- 请求超时默认 5000 毫秒，可被条目级 `timeout` 覆盖；`tools()` 列工具、`callTool`、`readResource` 等使用同一超时 [@ref-mimo-code-mcp-local]。
- server 发出 `notifications/tools/list_changed` 时，宿主重新拉取该 server 的工具列表并更新缓存，然后发布 `ToolsChanged` 事件；若该 client 已被替换或状态不再是 `connected`，通知被忽略 [@ref-mimo-code-mcp-watch]。
- 配置热更新会重新解析 `mcp` 并同步新增/删除条目；已被替换的 client 会优雅退休，等待在途调用结束后关闭。源码未对所有失败 server 提供自动重连循环：只有 host-owned server 在失败后安排 5 秒重试，普通配置条目失败后保持失败状态，等待下一次配置刷新或进程重启。因此“失败后自动重连”只部分成立，本章将该问题标为 partial [@ref-mimo-code-mcp-startup]。

## 能力：tools、prompts、resources 与反向请求 {#mcp-capabilities}

- **Tools**：连接成功后列出全部工具，工具名扁平化为 `server_tool`（非字母数字替换为 `_`）；schema 强制为 object，`additionalProperties: false`，调用参数先经 JSON Schema 校验再发送 [@ref-mimo-code-mcp-convert]。工具列表变化由 `list_changed` 通知刷新。
- **Prompts**：`listPrompts` 汇总后注册为斜杠命令，MCP prompt 优先于同名内置或配置命令；调用时取 `getPrompt` 并展开参数占位符 [@ref-mimo-code-mcp-prompts-resources]。
- **Resources**：`listResources` 汇总可用资源；当用户消息的附件来源为 `resource` 时，宿主用 `readResource(clientName, uri)` 读取并把文本内容作为 synthetic part 注入上下文，失败时也注入失败说明 [@ref-mimo-code-mcp-resource-read]。
- **反向请求**：server 可发起 `sampling/createMessage` 与 elicitation。`sampling` 策略按 server 配置为 `deny`/`ask`/`allow`，默认 `ask`；elicitation 有独立的请求记录与表单处理。源码明确把这两类能力与普通 tools 分开，不能用 tools 的可用性推断它们。

`mcp_tool_search` 是宿主侧的延迟加载层，不是 MCP 能力本身：当工具数量超过预算或模型是 Codex 模式时，只把工具名与描述放进目录，模型先用搜索工具取 schema，再通过 `mcp_tool_use` 调用；`alwaysDirectTools` 中的工具不进入延迟目录 [@ref-mimo-code-mcp-tool-search]。

## 暴露、过滤与批准 {#mcp-exposure}

工具进入模型前经过多层过滤：

1. **名称冲突**：MCP 扁平名与本地工具同名时，MCP 工具被忽略并记录 `MCP tool conflicts with a local tool and was ignored` [@ref-mimo-code-mcp-exposure]。
2. **权限**：以扁平工具名为 permission key 调用 `Permission.disabled`；agent 的 `tool_allowlist` 若存在，只允许名单内工具；请求级 `tools[key] === false` 也可关闭 [@ref-mimo-code-mcp-exposure]。
3. **延迟目录**：可用且未被过滤的工具才进入搜索目录；`alwaysDirectTools` 与模型支持 toolcall 时直接加入顶层工具 [@ref-mimo-code-mcp-local]。
4. **调用审批**：真正执行前 `ctx.ask({ permission: key, patterns: ["*"], always: ["*"] })`，因此每次调用都按该工具名评估权限；默认规则 `"*": "allow"` 让它自动通过，显式 `deny` 或 `ask` 才拦截 [@ref-mimo-code-mcp-ask]。

远程条目的 `headers` 与 OAuth 只影响连接，不影响工具暴露；server 级 `enabled` 关闭后其工具既不进目录也不可调用。源码没有“按 server 前缀一次性 deny”的专用字段，需要逐工具名写规则，或使用 agent 的 `permission`/`tool_allowlist` 组合。

## 诊断 {#mcp-diagnostics}

- `mimo mcp list`：读取解析后的配置与运行状态，逐 server 显示 `connected`、`disabled`、`pending`、`needs_auth`、`needs_client_registration`、`failed`，并显示 OAuth 是否已存 token；失败时附错误，URL/命令已脱敏 [@ref-mimo-code-mcp-cli]。
- `mimo mcp debug 名称`：仅 remote；打印认证状态与 grant 摘要，并用一次 initialize POST 探测端点连通性 [@ref-mimo-code-mcp-debug]。
- `mimo debug config`：输出合并后的完整配置，可确认 `mcp` 条目是否真的进入最终结果、来源文件与字段覆盖是否符合预期 [@ref-mimo-code-config-debug]。
- 运行日志：启动阶段有 `pending`、`connected`、`disabled` 状态写入；本地失败记录 `local mcp startup failed` 与 stderr 尾部；远程失败记录最后状态。工具列表变化有 `tools list changed notification received` [@ref-mimo-code-mcp-startup]。

要区分“配置可读”“server 已连接”“工具可见”“调用成功”，依次检查 `mimo debug config`、`mimo mcp list`、TUI 的工具目录或模型可见工具列表、以及一次带审批的单工具调用。固定来源未提供 trace 级别的一次性“全链路自检”命令。
