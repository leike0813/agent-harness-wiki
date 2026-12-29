---
schema_version: 3
record_kind: production
edition_id: jcode-cli-mcp-v1
harness_id: jcode
topic: mcp
title: "jcode CLI 的 MCP：配置来源、传输、认证、生命周期与诊断"
sections:
  - section_id: mcp-entry
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-load-order, ref-jcode-mcp-load, ref-jcode-mcp-session-dir, ref-jcode-mcp-doc, ref-jcode-docs-files]
  - section_id: mcp-definition
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-server-fields, ref-jcode-mcp-stdio-spawn, ref-jcode-mcp-doc]
  - section_id: mcp-transport
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-server-fields, ref-jcode-mcp-doc, ref-jcode-docs-mcp]
  - section_id: mcp-auth
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-doc, ref-jcode-mcp-oauth-store]
  - section_id: mcp-lifecycle
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-lifecycle-doc, ref-jcode-mcp-connect-timeout, ref-jcode-mcp-cache, ref-jcode-mcp-server-fields]
  - section_id: mcp-capabilities
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-capabilities, ref-jcode-mcp-doc]
  - section_id: mcp-exposure
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-naming, ref-jcode-mcp-doc, ref-jcode-mcp-lifecycle-doc]
  - section_id: mcp-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-mcp-doc, ref-jcode-mcp-lifecycle-doc, ref-jcode-mcp-cache, ref-jcode-mcp-tool-actions, ref-jcode-runtime-commands]
questions:
  - question_id: mcp.entry
    answers:
      - surface_ids: [cli]
        section_id: mcp-entry
        status: answered
        source_refs: [ref-jcode-mcp-load-order, ref-jcode-mcp-load, ref-jcode-mcp-doc]
  - question_id: mcp.definition
    answers:
      - surface_ids: [cli]
        section_id: mcp-definition
        status: answered
        source_refs: [ref-jcode-mcp-server-fields, ref-jcode-mcp-doc]
  - question_id: mcp.transport
    answers:
      - surface_ids: [cli]
        section_id: mcp-transport
        status: conflict
        source_refs: [ref-jcode-mcp-doc, ref-jcode-docs-mcp, ref-jcode-mcp-server-fields]
  - question_id: mcp.auth
    answers:
      - surface_ids: [cli]
        section_id: mcp-auth
        status: answered
        source_refs: [ref-jcode-mcp-doc, ref-jcode-mcp-oauth-store]
  - question_id: mcp.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: mcp-lifecycle
        status: answered
        source_refs: [ref-jcode-mcp-lifecycle-doc, ref-jcode-mcp-connect-timeout, ref-jcode-mcp-cache]
  - question_id: mcp.capabilities
    answers:
      - surface_ids: [cli]
        section_id: mcp-capabilities
        status: partial
        source_refs: [ref-jcode-mcp-capabilities, ref-jcode-mcp-doc]
  - question_id: mcp.exposure
    answers:
      - surface_ids: [cli]
        section_id: mcp-exposure
        status: partial
        source_refs: [ref-jcode-mcp-naming, ref-jcode-mcp-doc]
  - question_id: mcp.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: mcp-diagnostics
        status: answered
        source_refs: [ref-jcode-mcp-doc, ref-jcode-mcp-lifecycle-doc, ref-jcode-mcp-cache]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `crates/jcode-base/src/mcp/`（`protocol.rs`、`tool.rs`、`manager.rs`、`schema_cache.rs`、`oauth.rs`）、`docs/MCP_REMOTE.md`、`docs/HARNESS.md`，以及官网 `https://jcode.sh/docs` 的同日快照。官网与源码在“是否支持远程传输”上相互矛盾，正文保留两种说法及边界。所有结论为源码/文档快照级，没有映射到具体发布版本号。

## 配置位置与作用域 {#mcp-entry}

MCP 配置独立于 `~/.jcode/config.toml`。合并顺序如下：

1. 首次运行时执行一次 Codex CLI 的 `mcp_servers` 导入，之后不再从 Codex 配置读取；这是单向迁移 [@ref-jcode-mcp-load-order]。
2. 全局 `~/.jcode/mcp.json`（受 `JCODE_HOME` 影响），其 `servers` 或 `mcpServers` 键都接受 [@ref-jcode-mcp-load-order] [@ref-jcode-mcp-server-fields]。
3. Claude Code 的 `~/.claude.json`：顶层 `mcpServers` 加 `projects` 下对应绝对路径的 `mcpServers` 中与当前项目匹配的项；`JCODE_DISABLE_CLAUDE_MCP` 可关闭这一来源 [@ref-jcode-mcp-load-order]。
4. 旧版 `~/.claude/mcp.json`，仍作为实时来源读取 [@ref-jcode-mcp-load-order]。
5. 项目本地 `.jcode/mcp.json`、`.mcp.json`、`.claude/mcp.json`，按此次序后者覆盖前者同名项 [@ref-jcode-mcp-load]。
6. 环境变量扩展在所有来源合并之后、连接之前统一执行 [@ref-jcode-mcp-load-order]。

项目文件的解析基准是**会话工作目录**，不是守护进程的当前目录；远端或客户端会话必须把工作目录显式传下去，否则项目配置会被解析错 [@ref-jcode-mcp-session-dir]。官网另列 `~/.jcode/mcp.json`、`.jcode/mcp.json` 两个入口，与源码一致；它没有提到 `.mcp.json`/`.claude` 兼容来源 [@ref-jcode-docs-files]。

同名合并的规则是“优先保留可运行的定义”：当同一名字同时有本地 stdio 与远端定义时，已有本地定义被保留，远端定义被丢弃；要同时使用需改用不同名字 [@ref-jcode-mcp-doc]。无法运行的条目（未知 transport 或无 URL 的 remote）会在加载末尾被剔除并记日志 [@ref-jcode-mcp-load-order]。

最小全局配置（依据 `docs/MCP_REMOTE.md` 与字段定义；凭据用占位符）：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "/path/to/mcp-server",
      "args": ["--root", "/workspace"],
      "env": {}
    }
  }
}
```

该块放入 `~/.jcode/mcp.json` 后，用 `jcode mcp list` 可看到条目；`list` 只列出配置与本地认证状态，不连接 [@ref-jcode-mcp-doc]。

## Server 定义与字段 {#mcp-definition}

`McpServerConfig` 的完整第一方字段：

| 字段 | 类型 | 默认 | 作用与条件 |
|---|---|---|---|
| `command` | 字符串 | 空 | stdio server 的可执行文件；remote 条目留空 [@ref-jcode-mcp-server-fields] |
| `args` | 字符串数组 | 空 | 传给 command 的参数 |
| `env` | 字符串映射 | 空 | 子进程环境变量；支持 `${VAR}` / `${VAR:-default}` 展开 [@ref-jcode-mcp-doc] |
| `shared` | 布尔 | `true` | 守护进程内跨会话共享服务器进程；有状态服务器（如浏览器）应设 false [@ref-jcode-mcp-server-fields] |
| `type` | 字符串 | 无 | `stdio`、`http`/`streamable-http`、`sse`；省略时按 command/url 推断 [@ref-jcode-mcp-server-fields] |
| `url` | 字符串 | 无 | 远端端点 |
| `headers` | 字符串映射 | 空 | 每个远端请求附带的 HTTP 头；静态 Authorization 优先于 OAuth [@ref-jcode-mcp-doc] |
| `enabled` | 布尔 | 无（视为 true） | opencode 风格开关；false 时不自动连接，可按需连接 [@ref-jcode-mcp-server-fields] |
| `disabled` | 布尔 | 无 | Claude Code 风格别名；与 `enabled` 同时出现时 `disabled` 优先 [@ref-jcode-mcp-server-fields] |
| `timeout_secs` | 整数 | 30 | 该 server 的 `initialize`、`tools/list`、`tools/call` 单请求超时；不延长远端总握手期限 [@ref-jcode-mcp-doc] |

`${VARIABLE}` 只识别合法环境变量名；找不到变量且没有 `:-default` 时保留字面量，并把未解析变量汇总进日志。表达式非法时原样保留 [@ref-jcode-mcp-load-order]。

stdio 条目没有用户可写的 `cwd` 字段：启动实现接收连接方传入的工作目录并设为子进程 cwd，未提供时沿用调用进程目录；`env` 在继承环境之上覆盖声明的键，并额外设置 `MCP_CHILD_MARKER_ENV` 标记 [@ref-jcode-mcp-stdio-spawn]。因此“工作目录”由会话/连接路径决定，不是配置键。

## 传输类型与冲突 {#mcp-transport}

按固定源码与仓库文档：

- **stdio**：有 `command` 且 `type` 为空或 `stdio`；本地子进程，JSON-RPC 经 stdin/stdout [@ref-jcode-mcp-server-fields]。
- **Streamable HTTP**：`type` 为 `http`、`streamable-http`（也接受下划线写法），或条目只有 `url` 而没有 `command`；初始化被 400/404/405 拒绝时可回退到旧 SSE [@ref-jcode-mcp-doc]。
- **legacy HTTP+SSE**：`type` 为 `sse`；必须保持在配置 server 的源，不跟随跨源重定向 [@ref-jcode-mcp-doc]。

仓库文档明确说本地 stdio、Streamable HTTP 与旧 SSE 都支持 [@ref-jcode-mcp-doc]，`docs/MCP_REMOTE.md` 通篇还记录了真实 HTTP/SSE/OAuth 验收。官网却写“今天只支持 stdio，HTTP 与 SSE 条目会被识别并跳过” [@ref-jcode-docs-mcp]。两者冲突且无法用版本号对齐：仓库文档给出了具体实现字段、回退逻辑与验收记录，而官网该页未注明日期。读者应以固定提交的源码为准，同时把官网当成可能过时的页面；若在某个安装上发现 remote 条目被跳过，应先用 `jcode mcp list` 看 transport 列，再判断二进制是否为旧版。

一个 remote 最小条目：

```json
{
  "mcpServers": {
    "remote": {
      "type": "http",
      "url": "https://mcp.example.com/mcp"
    }
  }
}
```

`http` 与 `streamable-http` 等价；没有 `type` 但有 `url` 且无 `command` 时也按 Streamable HTTP 处理 [@ref-jcode-mcp-server-fields]。

## 认证：Header、令牌与 OAuth {#mcp-auth}

静态凭据写在 `headers` 里，常见的 `Authorization: Bearer ${MCP_TOKEN}` 依赖环境变量展开；配置文件里不要放真实密钥 [@ref-jcode-mcp-doc]。只要配置了 `Authorization` 头，它就优先于已存的 OAuth 凭据 [@ref-jcode-mcp-doc]。

OAuth 是显式流程：`jcode mcp login {server}` 发现授权服务器元数据、在支持时动态注册公共客户端，然后用 PKCE 加 loopback 回调完成授权码流程；`--no-browser` 只打印 URL。令牌存于 jcode home 的 `mcp-oauth.json`，权限受限，按资源绑定并在后台刷新；授权服务器不支持动态注册时只能改用静态 Authorization 头 [@ref-jcode-mcp-doc]。代码中该文件名为 `mcp-oauth.json`，还定义了 300 秒登录总超时、15 秒发现超时与 60 秒过期偏移 [@ref-jcode-mcp-oauth-store]。

`jcode mcp logout` 只清除本地令牌，不撤销服务端令牌，也不删除静态头 [@ref-jcode-mcp-doc]。后台启动与普通连接尝试从不发起交互式登录：缺凭据会直接报“请运行 login”，不会阻塞等待人工操作 [@ref-jcode-mcp-doc]。

stdio server 没有 OAuth 概念；`jcode mcp login` 对 stdio 条目会直接报错 [@ref-jcode-mcp-doc]。

## 启动、连接与缓存 {#mcp-lifecycle}

会话注册 MCP 时不等待网络：管理工具、搜索工具与分发工具立即注册；磁盘上有效的 schema 缓存先把工具定义“广告”出去，后台再逐个连接；每个连接完成就独立发布自己的工具，慢 server 不拖住快 server [@ref-jcode-mcp-lifecycle-doc]。缓存文件是 `~/.jcode/mcp-schema-cache.json`，条目按 server 配置指纹校验，配置一变旧缓存即失效，避免为已改配置的 server 展示旧工具 [@ref-jcode-mcp-cache]。

单次工具调用等待未连接 server 的上限是 30 秒；远端总握手（含凭据刷新、initialize、SSE 回退、tools/list）另有 30 秒期限，`timeout_secs` 只延长单请求，不延长总握手 [@ref-jcode-mcp-lifecycle-doc] [@ref-jcode-mcp-connect-timeout]。`jcode run` 在首轮前最多等 5 秒让无有效缓存的启用 server 就绪，`JCODE_RUN_MCP_WAIT_MS=0` 可关闭；disabled server 不占预算 [@ref-jcode-mcp-lifecycle-doc]。

禁用只影响“是否自动连接”：`enabled:false` 或 `disabled:true` 的条目仍保留在配置与列表中，可用管理工具的 `connect` 按名字按需连接 [@ref-jcode-mcp-server-fields]。源码没有自动重连的退避配置；连接失败在本次会话内可手动 `connect`/`reload` 重试。

## 能力：tools、resources、prompts {#mcp-capabilities}

初始化结果会解析 `tools`、`resources`、`prompts` 三类 capability 标志 [@ref-jcode-mcp-capabilities]，但客户端代码只实现了 `initialize`、`tools/list`、`tools/call` 与 `notifications/initialized` 这几个 JSON-RPC 方法。没有找到 `resources/list`、`resources/read`、`prompts/list` 或 `prompts/get` 的调用路径，也没有 `notifications/tools/list_changed` 的订阅处理。

因此可确认的能力只有 **tools**：发现、注册、调用。工具返回内容里的 `resource` 块可以被挂载或转成文本/资源摘要，这是工具结果渲染，不是 MCP resources 协议能力 [@ref-jcode-mcp-doc]。server 声明的 resources/prompts 能力会被解析但不会被主动枚举，故不能从 `tools` 可用推断另外两类可用。

## 工具命名、过滤与可见性 {#mcp-exposure}

注册名固定为 `mcp__{server}__{tool}`，非字母数字下划线字符被替换为 `_`；超过 64 字符时截断并追加 8 位稳定哈希后缀，避免两个不同 pair 互相覆盖 [@ref-jcode-mcp-naming]。管理面另有固定工具 `mcp` 与 `mcp_search`，在 MCP 连接完成前就存在 [@ref-jcode-mcp-lifecycle-doc]。

暴露模式由 `[tools] mcp_tools` 或 `--mcp-tools` 决定：

- `auto`（默认）：支持原生 deferred 定义的 provider 拿延迟定义，其他 provider 用固定的 `mcp` search/call 面；连接、断开与发现都不改变 eager 前缀，避免缓存抖动 [@ref-jcode-mcp-lifecycle-doc]。
- `eager`：每个 server 工具都作为顶层工具定义；会话中途加 server 会让提示缓存失效 [@ref-jcode-mcp-lifecycle-doc]。
- `deferred`：与 auto 同义的历史值。
- `on-demand`：所有 provider 都只用固定 `mcp` 面的 `search`/`call`，模型先搜索再调用 [@ref-jcode-mcp-doc]。

`mcp_search` 一次最多返回 32 条工具引用，结果受 6000 token 预算约束，描述按需裁剪 [@ref-jcode-mcp-lifecycle-doc]。源码没有找到 MCP 工具级的人工批准弹窗；能否调用取决于会话的工具 allowlist 与 disabled 列表，`mcp` 这一名字同时覆盖动态 `mcp__*` 工具。该策略细节在固定来源中没有完整的面向用户说明，故本问题记为部分回答。

## 诊断路径 {#mcp-diagnostics}

按“配置是否被读取 → server 是否连上 → 工具是否可见 → 调用是否成功”逐层检查：

1. `jcode mcp list`（可加 `--json`）：只读配置，输出每个 server 的 transport、enabled 与认证状态；不连接，因此可用来确认合并结果与禁用状态 [@ref-jcode-mcp-doc]。
2. `jcode mcp test {server}`：真实连接、initialize、列出工具并关闭；连接或握手失败时非零退出，不调用 LLM，也不执行工具 [@ref-jcode-mcp-doc]。
3. `jcode mcp login {server}` / `logout`：显式处理 OAuth；`status` 与管理工具的 `status` 动作可看本地凭据状态 [@ref-jcode-mcp-doc]。
4. 会话内管理工具 `mcp` 的动作集合是 `search`、`call`、`list`、`connect`、`disconnect`、`reload`、`status`、`logout`，用于运行期操作；`reload` 会重读配置 [@ref-jcode-mcp-tool-actions]。
5. harness API 客户端在 `attached` 后监听同一会话的 `mcp_ready` 事件，再查 `list_tools`；`failed_servers` 列出启用但发现失败的 server，“就绪”只代表启动尝试结束，不代表全部连接成功 [@ref-jcode-mcp-lifecycle-doc]。
6. 工具是否可见：看注册名 `mcp__server__tool` 或 `mcp_search` 返回结果；若缓存里只有旧 schema，删除或等待 `mcp-schema-cache.json` 按配置指纹刷新 [@ref-jcode-mcp-cache]。

日志中会记录被跳过的 server 与原因（缺 command/url、未知 transport）、未解析的环境变量，以及连接失败。源码没有面向用户的 MCP 健康面板，`runtime_commands` 也不含 MCP 专属命令 [@ref-jcode-runtime-commands]。
