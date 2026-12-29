---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-native_plugins-v1
harness_id: codewhale
topic: native_plugins
title: "Codewhale CLI 的原生插件：包格式、发现、安装、信任、API 与生命周期"
sections:
  - section_id: plugin-model-package
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-model, ref-codewhale-plugins-manifest, ref-codewhale-plugins-legacy-manifest]
  - section_id: plugin-discovery-validation
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-discovery, ref-codewhale-plugins-validation, ref-codewhale-plugins-surfaces]
  - section_id: plugin-install-update
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-install, ref-codewhale-plugins-update]
  - section_id: plugin-trust-lifecycle
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-trust, ref-codewhale-plugins-runtime, ref-codewhale-plugins-lifecycle]
  - section_id: plugin-api
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-native-api, ref-codewhale-plugins-api-tools, ref-codewhale-plugins-surfaces]
  - section_id: plugin-diagnostics-limits
    surface_ids: [cli]
    source_refs: [ref-codewhale-plugins-diagnostics, ref-codewhale-plugins-lifecycle, ref-codewhale-plugins-trust]
questions:
  - question_id: plugins.model
    answers:
      - surface_ids: [cli]
        section_id: plugin-model-package
        status: answered
        source_refs: [ref-codewhale-plugins-model, ref-codewhale-plugins-manifest]
  - question_id: plugins.package
    answers:
      - surface_ids: [cli]
        section_id: plugin-model-package
        status: answered
        source_refs: [ref-codewhale-plugins-manifest, ref-codewhale-plugins-legacy-manifest]
  - question_id: plugins.install
    answers:
      - surface_ids: [cli]
        section_id: plugin-install-update
        status: answered
        source_refs: [ref-codewhale-plugins-install, ref-codewhale-plugins-update]
  - question_id: plugins.discovery
    answers:
      - surface_ids: [cli]
        section_id: plugin-discovery-validation
        status: answered
        source_refs: [ref-codewhale-plugins-discovery, ref-codewhale-plugins-validation]
  - question_id: plugins.api
    answers:
      - surface_ids: [cli]
        section_id: plugin-api
        status: answered
        source_refs: [ref-codewhale-plugins-native-api, ref-codewhale-plugins-api-tools]
  - question_id: plugins.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: plugin-trust-lifecycle
        status: answered
        source_refs: [ref-codewhale-plugins-trust, ref-codewhale-plugins-runtime, ref-codewhale-plugins-lifecycle]
  - question_id: plugins.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: plugin-diagnostics-limits
        status: answered
        source_refs: [ref-codewhale-plugins-diagnostics, ref-codewhale-plugins-lifecycle]
---

本章固定来源是 commit `431c4c6` 上的 `docs/PLUGINS.md`、`docs/PLUGIN_BUNDLES.md` 与 `docs/EXTENSIONS.md`。来源描述源码时点，`extension_host` 仍标记为实验性，不能把本章当作发行版稳定性承诺。

Codewhale 在两种意义上使用“插件”。产品面上，任何加进来的东西都是插件，并有一个 kind：Skill、Connector、Hook、Command；一个手写 Skill 是 Skill 类插件，一个 MCP server 是 Connector 类插件，一个 Hook 是 Hook 类插件。包面上，插件 bundle 是一个带清单的目录，可以同时携带 Skills、MCP 声明、命令、Fleet agent profile 与 Hooks，并由同一套发现、校验、信任、启用与运行时快照机制管理 。

## 插件包模型与清单 {#plugin-model-package}

产品面把插件分为 Skill、Connector、Hook、Command 等 kind，包面则是一个可携带多组件的 bundle [@ref-codewhale-plugins-model]。原生 bundle 根目录必须有且只有一个可识别清单：`plugin.json`（Agent Plugins v1.0.0）、兼容的 `kimi.plugin.json`、旧版 `plugin.toml`，或 Claude 的 `.claude-plugin/plugin.json`。同一 bundle 发布多种格式时按这个顺序读取。`plugin.json` 的根是封闭的：只允许 `$schema`、`name` 与已知元数据字段（`version`、`description`、`author`、`homepage`、`repository`、`license`、`keywords`、`extensions`）；未知根键是解析错误。Codewhale 专属组件放在 `extensions["net.codewhale"]`，其他厂商的 extensions 命名空间按标准忽略 [@ref-codewhale-plugins-manifest]。

`plugin.json` 的 `name` 规则是 1–64 个 ASCII 小写字母、数字或内部单个 `-`/`.`，首尾必须是字母数字，不能出现 `--` 或 `..`。根目录的 `skills/` 会被自动拾取；其他组件位置、`capabilities`、`when` 与 `display_name` 放在 Codewhale 命名空间。MCP server 不能写进 `plugin.json`，要放在同级 `mcp.json` 的 `mcpServers` 下，用 `stdio`、`streamable-http` 或 `sse` 传输；Codewhale 专属的 timeout、工具过滤、环境凭据与启停放在每个 server 的 `extensions["net.codewhale"]` [@ref-codewhale-plugins-manifest]。

旧版 `plugin.toml` 仍有完整可读性，最小形状如下，依据 Bundle Manifest 段：

```toml
schema_version = 1

[plugin]
name = "example"
version = "0.1.0"
description = "Example instruction and MCP bundle"
author = "Example Author"

[skills]
path = "skills"

[commands]
path = "commands"

[agents]
path = "agents"

[hooks]
path = "hooks"

[mcp_servers.local]
command = "node"
args = ["server.js"]
cwd = "mcp"

[mcp_servers.remote]
url = "https://example.invalid/mcp"

[capabilities]
network_hosts = ["example.invalid"]

[when]
os = ["macos", "linux", "windows"]
binaries = ["node"]
```

旧 TOML 名称是 1–64 个小写 ASCII 字母、数字或内部连字符；缺少 `schema_version` 的旧文件仍能解析，但 `/plugin validate` 会给出迁移警告。未知顶层表或字段是解析错误，按字节偏移报告，不回显清单值 [@ref-codewhale-plugins-legacy-manifest]。

## 发现、校验与组件面 {#plugin-discovery-validation}

Codewhale 只扫描自己的根：用户根 `~/.codewhale/plugins/` 与工作区根 `.codewhale/plugins/`。每个子目录按清单优先级读取。用户插件优先于工作区插件；符号链接的根、清单、组件路径与嵌套组件文件全部失败关闭。新装的用户或工作区 bundle 总是 untrusted 且 disabled，发现本身不执行、启用、信任、下载、更新或安装任何东西 [@ref-codewhale-plugins-discovery]。

校验要求组件路径相对、被包含、存在、无符号链接或 Windows reparse point；v1 schema 拒绝未知 MCP 字段、歧义的本地/远程传输组合、无界列表/超时与重叠的工具过滤。远程 MCP URL 必须 HTTPS，显式 loopback HTTP 例外；不得含 userinfo、query 或 fragment；不得有字面 header，认证必须通过 `env_headers` 或 `bearer_token_env_var` 引用环境变量；远程 bundle 还必须在 `capabilities.network_hosts` 精确声明端点 host 集。本地 stdio 环境项必须写成精确的 `${SOURCE_ENV}` 引用 [@ref-codewhale-plugins-validation]。

可激活的声明式组件是 Skills、MCP servers、Commands、Agents 与 Hooks，它们从内容寻址的运行时快照激活；普通用户/工作区命令与 Agent profile 优先于插件贡献，受信任项目 Hook 在插件 Hook 之后。LSP、native、非空 `filesystem_roots` 与 `lifecycle_mutation` 目前只进入库存、哈希与审阅，不激活，也不会让整个混合 bundle 失效；全是不支持组件的 bundle 可以审阅和信任，但 `/plugin enable` 会失败并点名不可激活面 [@ref-codewhale-plugins-surfaces]。

## 安装、固定版本、更新与卸载 {#plugin-install-update}

`codewhale install SPEC`、`codewhale plugins install SPEC` 与 `/plugin install SPEC` 使用同一个安装器。GitHub 简写只支持归档，ref 必须是单个安全段；npm 要求精确版本且 tarball 内有原生插件清单；本地目录会被复制。安装器不运行 git hook、npm 生命周期脚本、依赖安装或 Pi 可执行扩展。抓取到的树必须恰好有一个 bundle 根，落到用户插件根 `~/.codewhale/plugins/NAME/` [@ref-codewhale-plugins-install]。

```sh
codewhale install git:github.com/example/plugin@v1.0.0
codewhale install npm:@example/plugin@1.0.0
codewhale install ./local-plugin
```

ref 只表示请求的修订，不是完整性签名；tags 可以移动，要不可变选择就 pin commit。更新会保留记录的修订/版本/归档 URL 与 bundle selector，不会因为刷新目录而改源。`/plugin update NAME` 重下载并逐字节比较，字节相同是 no-op，变化则原子替换并让旧信任回执失效，强制重新审阅；`/plugin uninstall` 要求先 disable，再删目录并清理状态条目 [@ref-codewhale-plugins-update]。

安装预检会检查名称与内置/工作区 bundle，防止高层 bundle 静默遮蔽；tarball 先解到私有 staging，拒绝路径穿越、绝对路径、符号链接/硬链接，所有检查通过后才原子改名到目标。每笔安装写 `.installed-from` 来源标记；安装器拒绝覆盖或删除没有该标记的手放 bundle [@ref-codewhale-plugins-install]。

## 信任、启用与运行时生命周期 {#plugin-trust-lifecycle}

信任与启用是分开的两步。`/plugin enable` 第一次会打开两页审阅：第一页用普通语言说明它做什么、增加什么、访问什么；第二页给源、组件库存、请求权限、脱敏 MCP 端点、完整内容与能力哈希、不可激活声明。确认任页都产生同一条精确命令 `/plugin trust NAME CONTENT-SHA256.CAPABILITY-SHA256`。信任先把完整审阅树复制到 Codewhale 拥有的内容寻址快照并记录回执，但不激活；之后再次 `/plugin enable` 才激活 [@ref-codewhale-plugins-trust]。

状态转换彼此独立：`disable` 停止贡献但保留信任；`revoke` 去掉信任但保留启用位，bundle 在重新审阅前保持 inactive；`reload` 在文件变化后重建当前工作区注册表；`restage` 只在源仍匹配已启用审阅与当前策略时恢复缺失快照，保留回执与代际。内容或能力变化、源或 staged 树漂移、运行时根被替换，都会让回执失效；已启用 bundle 变成 inactive，直到重新审阅 [@ref-codewhale-plugins-trust]。

运行时按组件分面生效。Skills 只以带插件命名空间的名称暴露，模型目录与 `load_skill` 使用绑定到审阅快照的内存副本；MCP server 用碰撞安全身份，禁用/未信任在连接前、懒启动前、传输构造后与每次操作前都重查；命令在普通命令与保存 workflow 之后加载；Agent profile 加入 roster，位于显式 config、个人、工作区之后、内置之前；Hooks 在全局之后、受信任项目之前。Constitution、仓库指令、权限规则、沙箱策略与 MCP 工具审批继续高于插件指令 [@ref-codewhale-plugins-runtime]。

生命周期状态可观察为：已安装（磁盘有 bundle 与 `.installed-from`）、已信任（回执匹配当前内容与能力哈希）、已启用（工作区状态位）、已发现/已加载（每次启动或 reload 构建注册表）、已激活（组件按 v3/v4 策略生效）、健康（原生宿主在心跳与崩溃预算内）。任一步失败都保留原因并 fail closed，不会用“环境检查通过”代替信任 [@ref-codewhale-plugins-lifecycle]。

## 插件 API 与扩展点 {#plugin-api}

声明式 bundle 的第一方扩展点是 Skills、MCP、Commands、Agents 与 Hooks [@ref-codewhale-plugins-surfaces]。原生代码是实验路径：只有 `[features] extension_host = true` 且清单声明 `extensions["net.codewhale"].native.path` 为单个 `.mjs`、`.js` 或 `.mts` 文件时才运行；`native.paths` 最多 64 个入口，按声明顺序作为同一插件的 fibers 激活，共享一个 owner，禁用、审阅变化或崩溃会一起拆除。一个入口失败只撤回该入口，已激活的保留，全部失败才算插件失败 [@ref-codewhale-plugins-native-api]。

原生入口导出 Cordis 插件函数或带 `apply` 的对象。可用服务名包括 `tools`、`commands`、`prompt`、`storage`、`skills`、`shellHooks`、`avatars`、`mcp`、`logger`、`events`、`reflect` 与 `registry`。工具用 `ctx.tools.register` 注册唯一名称、描述、JSON Schema 与 `execute(input, exec)`；名称以字母开头，只含字母、数字、`_`、`-`，最长 64 字符，核心名、核心审批名族与 `mcp_`/`ext_` 前缀保留。每个插件工具都是 `Required`，从不因为插件自称只读而免审；Full Access、Bypass 或该审阅回执的精确会话授权可以免提示。工具默认延迟加载，`[tools].always_load` 可 pin，注册本身不授予执行权限 [@ref-codewhale-plugins-api-tools]。

命令用 `ctx.commands.register` 注册：名称小写、以字母开头、只含 `a-z`、`0-9`、`_`、`-`，不能占用内置命令或别名，也不能与另一插件命令重名。handler 只在用户键入时运行，不需要审批，只能返回 success/error 文本，或 `submit` 把提示送入普通回合；它不能调用模型、工具或审批。输出去掉终端转义并截到 64 KiB，命令有 30 秒预算。MCP 定义用 `ctx.mcp.registerServer` 提议给现有 Rust 目录，Rust 保留传输、准入、权限与认证；Skill 根用 `ctx.skills.registerRoot` 提供审阅过的指令，Rust 只解析被 bundle 库存覆盖的文件。插件代码不能提供审批服务、跑第二个 agent loop 或替换内置工具/命令 [@ref-codewhale-plugins-native-api]。

权限与宿主 API 边界由审阅与沙箱共同决定。`capabilities.host_services` 可请求 `workspace`、`llm`、`network`、`settings`、`catalog`、`terminal` 与 `remote`，但“请求”不等于“授予”；只有显示该列表的审阅才授予，旧 `/plugin trust` 不授予任何服务。同一宿主进程里的插件无法在进程内互相隔离；人工审阅的插件共享一个宿主，agent 批准的插件按项目独立宿主与数据目录。原生宿主在 macOS Seatbelt 与 Linux bubblewrap 下使用正向文件读策略，直接网络被拒，写只限 Native data 与私有临时目录 [@ref-codewhale-plugins-native-api]。

## 诊断、健康与限制 {#plugin-diagnostics-limits}

`/plugin show NAME details` 给出该插件的 owner 状态、失败原因、实时工具名与最多 20 条保留诊断消息；`/plugin show NAME` 只给状态与工具名，并把失败/故障插件计为问题。宿主保留有界 64 条共享诊断环，不是持久 per-plugin 日志。`/plugin list` 包含整体宿主健康和有界诊断。原生宿主每 3 秒心跳，3 秒无响应标记 Unresponsive，10 秒后杀掉；意外退出短退避重启，5 分钟内第三次崩溃停止自动恢复；显式插件变更或 reload 才重置重试 [@ref-codewhale-plugins-lifecycle]。

宿主限制是硬的：进程 1 GiB 内存上限（Linux 为 `RLIMIT_DATA`，Windows 为 Job Object；macOS Bun 用 jetsam，Node 靠心跳检查并杀掉；Node JS heap 另限 256 MiB）；32 MiB 帧、256 个在飞请求、每 owner 128 工具/每宿主 1024 工具、每 owner 64 命令/每宿主 256 命令；单次工具调用最多 50 次核心工具调用；一分钟内 8 个无效票据会结束整个宿主进程；工具描述 4 KiB、schema 64 KiB；工具调用 120 秒、命令 30 秒。`extension_host` 仍是 Experimental 且默认关闭，本地 fixture 测试不等于沙箱、Provider 行为或发布就绪 [@ref-codewhale-plugins-diagnostics]。

排错顺序：`/plugin status` 看安装/信任/启用/健康；`/plugin validate` 看清单与组件校验；`/plugin show details` 看绑定到插件的失败与诊断；`codewhale doctor --full` 看运行时、路径与整体；原生代码不运行时确认 `extension_host` 是否开启、Node/Bun 是否满足版本与路径、清单 native 入口是否单文件、审阅后能力策略是否变化。内容改动后信任失效是预期行为，不是绕过路径；重新审阅并信任即可 [@ref-codewhale-plugins-trust]。
