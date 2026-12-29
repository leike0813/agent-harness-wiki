---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-native_plugins-v1
harness_id: mimo-code
topic: native_plugins
title: "MiMo Code CLI 的原生插件：模型、包格式、安装、发现、API 与诊断"
sections:
  - section_id: plugins-model
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-plugins-config]
  - section_id: plugins-package
    surface_ids: [cli]
    source_refs: [ref-mimo-code-plugins-spec, ref-mimo-code-plugins-install-resolve]
  - section_id: plugins-install
    surface_ids: [cli]
    source_refs: [ref-mimo-code-plugins-install-cli, ref-mimo-code-plugins-config, ref-mimo-code-plugins-install-resolve]
  - section_id: plugins-discovery
    surface_ids: [cli]
    source_refs: [ref-mimo-code-plugins-load, ref-mimo-code-plugins-config, ref-mimo-code-plugins-errors]
  - section_id: plugins-api
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-interface-c, ref-mimo-code-plugins-tool-api]
  - section_id: plugins-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mimo-code-plugins-load, ref-mimo-code-plugins-errors, ref-mimo-code-hooks-pure]
  - section_id: plugins-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-plugins-errors, ref-mimo-code-config-debug, ref-mimo-code-plugins-install-cli]
questions:
  - question_id: plugins.model
    answers:
      - surface_ids: [cli]
        section_id: plugins-model
        status: answered
        source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-plugins-config]
  - question_id: plugins.package
    answers:
      - surface_ids: [cli]
        section_id: plugins-package
        status: answered
        source_refs: [ref-mimo-code-plugins-spec, ref-mimo-code-plugins-install-resolve]
  - question_id: plugins.install
    answers:
      - surface_ids: [cli]
        section_id: plugins-install
        status: answered
        source_refs: [ref-mimo-code-plugins-install-cli, ref-mimo-code-plugins-config, ref-mimo-code-plugins-install-resolve]
  - question_id: plugins.discovery
    answers:
      - surface_ids: [cli]
        section_id: plugins-discovery
        status: answered
        source_refs: [ref-mimo-code-plugins-load, ref-mimo-code-plugins-config, ref-mimo-code-plugins-errors]
  - question_id: plugins.api
    answers:
      - surface_ids: [cli]
        section_id: plugins-api
        status: answered
        source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-interface-c, ref-mimo-code-plugins-tool-api]
  - question_id: plugins.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: plugins-lifecycle
        status: partial
        source_refs: [ref-mimo-code-plugins-load, ref-mimo-code-plugins-errors, ref-mimo-code-hooks-pure]
  - question_id: plugins.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: plugins-diagnostics
        status: answered
        source_refs: [ref-mimo-code-plugins-errors, ref-mimo-code-config-debug]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/plugin/`、`packages/cli/src/config/plugin.ts`、`packages/plugin/src/index.ts` 与 README 中“插件保留 OpenCode 能力”的说明。MiMoCode 的“原生插件”就是返回 `Hooks` 对象的进程内模块，与 Skill、MCP server、Hook 脚本和普通 npm 包有明确区别。结论为源码级。

## 什么算原生插件 {#plugins-model}

原生插件是一个模块：导出函数或 `{ server }` 对象，被调用后返回 `Hooks` 对象 [@ref-mimo-code-hooks-interface-a]。它与其他扩展的区别：

| 形态 | 是否原生插件 | 关系 |
| --- | --- | --- |
| 配置 `plugin` 数组里的 npm 包/文件 | 是 | 加载后返回 Hooks，可注册工具、认证、provider、事件 |
| `.mimocode/plugin/*.ts` 或 `plugin(s)` 目录 | 是 | 自动发现为 file 插件，等价于配置里的 `file://` 路径 |
| `.mimocode/hook(s)/*.ts` | 是（文件 Hook） | 模块本身即 Hooks 对象，不经过插件工厂 |
| Skill | 否 | 指令包，由技能系统解析，不走插件加载器 |
| MCP server | 否 | 独立进程/远程连接，工具通过 MCP 客户端暴露 |
| 外部 Hook 脚本 | 不是宿主概念 | MiMoCode 没有 shell 脚本 Hook；只能用插件或文件 Hook |

插件可注册 `tool` 定义、`auth` 登录方法、`provider.models`、`event` 观察器与各类生命周期 Hook；它不能注册 agent（`Hooks` 没有 agent 字段），也不能修改核心权限规则。配置插件和文件 Hook 都走同一 `Plugin.trigger`，因此执行顺序、超时与失败语义一致 [@ref-mimo-code-plugins-config]。

## 包格式、入口与兼容声明 {#plugins-package}

- **npm 包**：spec 为包名，可带版本（`pkg@1.2.3`）或 `pkg@latest`。`parsePluginSpecifier` 解析出包名与版本；安装器用 npm 解析并安装到缓存/项目依赖，然后按 `package.json` 的 `exports["./server"]`、`main` 或目录 index 找入口 [@ref-mimo-code-plugins-spec]。
- **本地插件**：spec 以 `file://`、`.` 或绝对路径开头；目录需有 `package.json` 或 `index.ts/js/mjs/cjs`，否则报 `Plugin directory ... is missing package.json or index file` [@ref-mimo-code-plugins-install-resolve]。
- **入口导出**：模块可以是函数，也可以是带 `server` 函数的对象；返回值必须是 Hooks 对象，否则记 `plugin did not return a hook object, skipping`。
- **兼容声明**：`package.json` 的 `engines.opencode` 被当作兼容范围；当前版本满足 range 才加载。版本为 `0.x` 或无效 semver 时跳过检查 [@ref-mimo-code-plugins-install-resolve]。
- **清单**：插件可提供 `exports["./server"]` 与 `exports["./tui"]`，CLI 安装器会读这两个目标；`main` 仅作为 server 的回退。插件 ID 可取模块导出的 `id`、包名或 spec。

没有专门的“插件清单文件”（如 plugin.json）：元数据全部来自 `package.json` 与模块导出。

## 安装、版本固定与卸载 {#plugins-install}

`mimo plugin 模块名`（别名 `mimo plug`）安装 npm 包并更新配置：

- `--global`（`-g`）写入全局配置，否则写当前项目配置；
- `--force`（`-f`）替换已有版本；
- 安装器解析包、读取清单，选择 `server`/`tui` 目标，再修改 `mimocode.json(c)` 的 `plugin` 数组；安装失败会回滚配置 [@ref-mimo-code-plugins-install-cli]。

版本固定：spec 里写 `pkg@1.2.3` 即固定；写 `pkg` 会被规范化为 `pkg@latest`，因此默认跟随最新。更新即重新执行 `mimo plugin pkg@新版本 --force`。禁用：从 `plugin` 数组删除该 spec，或用 `MIMOCODE_PURE` 跳过所有外部插件；没有单独的 `disable` 布尔。卸载：没有 `mimo plugin remove` 子命令，需手动从配置删除并清理 `node_modules`/缓存；`mimo uninstall` 卸载的是 MiMoCode 本体，不是插件 [@ref-mimo-code-plugins-install-resolve]。

```jsonc
// 依据 config/plugin.ts 的 Spec 联合类型；项目 .mimocode/mimocode.jsonc
{
  "plugin": [
    "some-plugin@1.4.0",
    ["another-plugin", { "optionA": true }]
  ]
}
```

本地文件插件也可以直接放在 `.mimocode/plugin/` 或 `.mimocode/plugins/`，无需写配置；自动发现的 file spec 会带上 `local` scope [@ref-mimo-code-plugins-config]。安装作用域与配置作用域一致：全局插件对所有项目生效，项目插件只在该项目配置目录加载。

## 发现、校验与加载顺序 {#plugins-discovery}

1. 配置合并后得到 `plugin_origins`：每项含 spec、来源文件、scope；同一包按“包名或 file URL”去重，后出现的配置胜出 [@ref-mimo-code-plugins-config]。
2. `PluginLoader.loadExternal` 对每个 item 解析：本地路径先转 `file://`，npm 包按版本安装/解析；失败按阶段（install、compatibility、entry、load）报告。
3. 加载顺序：内部插件（MimoAuth、AnthropicProxy、CodexAuth、XaiAuth、CopilotAuth、Gitlab、Poe、Cloudflare 等，memory 开启时再加 CheckpointSplitover、SubagentProgressChecker）→ 配置插件按顺序 `applyPlugin` → 文件 Hook。源码注释要求顺序执行以保证注册与执行顺序确定 [@ref-mimo-code-plugins-load]。
4. 文件插件/文件 Hook 的扫描模式是 `{plugin,plugins}/*.{ts,js}` 与 `{hook,hooks}/*.{ts,js}`，`dot` 与 `symlink` 开启；只扫描配置目录的直接子文件，不递归。
5. 依赖：npm 插件由 npm 解析其依赖；本地插件可用宿主提供的 SDK specifier（`@mimo-ai/plugin`、`@mimo-ai/sdk`）作为 external，避免重复打包。命名冲突：同名插件按去重后的配置胜者加载；工具 ID 与内置冲突时内置优先，MCP 工具与本地工具冲突时 MCP 被忽略。

配置插件加载失败会发布 `Session.Event.Error`（安装/兼容/入口/加载四类消息），但循环中的异常被吞掉并只记日志 [@ref-mimo-code-plugins-errors]。文件 Hook 加载失败只记 `failed to load file hook`，不阻断启动。

## 插件 API 与权限边界 {#plugins-api}

可注册的能力：

- `tool`：返回 `ToolDefinition` 映射，加入工具注册表；同名时内置工具优先。
- `auth`：提供 OAuth/API 登录方法与 loader，可扩展 provider 凭据。
- `provider.models`：向 provider 目录追加/覆盖模型。
- `event`：订阅所有 Bus 事件。
- `config`：插件加载后收到一次当前配置，可修改配置对象（在 provider/config 读取前）。
- 生命周期 Hook：`chat.*`、`tool.*`、`permission.ask`、`command.execute.before`、`shell.env`、`session.*`、`actor.preStop/postStop` 等，见 Hooks 章节 [@ref-mimo-code-hooks-interface-a] [@ref-mimo-code-hooks-interface-b] [@ref-mimo-code-hooks-interface-c]。
- 宿主 SDK：`PluginInput` 提供 `client`（内部 HTTP API 客户端）、`project`、`worktree`、`directory`、`serverUrl`、`$`（Bun shell），以及 `experimental_workspace.register` [@ref-mimo-code-plugins-tool-api]。

权限边界：插件是进程内代码，拥有与宿主相同的文件/网络能力，没有独立沙箱或权限声明；它能改工具输出、请求参数、权限审批结果，也能通过 SDK 调用内部 API。`permission.ask` Hook 可以把结果改成 `deny`/`allow`，因此安装插件等同于授予较高信任。源码没有插件级 capability 清单或签名校验。

## 生命周期状态 {#plugins-lifecycle}

固定来源没有持久化的“已安装/已启用”状态机，可观察阶段是：

| 阶段 | 证据 |
| --- | --- |
| 配置声明 | `plugin` 数组 / `plugin_origins` |
| 解析/安装 | 日志 `loading plugin`、安装失败消息 |
| 兼容性 | `engines.opencode` 检查，失败则 `Plugin ... skipped` |
| 入口 | `exports["./server"]` / `main` / index；`plugin has no server entrypoint` |
| 实例化 | 插件函数返回 Hooks；非对象则 `plugin did not return a hook object` |
| 注册 | Hooks 进入 `hooksWithMeta`，可用于触发 |
| 健康 | 无健康检查；文件 Hook 有 3 次失败熔断，插件失败只报错 |

“已安装但未启用”只能通过配置是否包含该 spec、以及 `MIMOCODE_PURE` 是否跳过外部插件来判断；没有 `mimo plugin list` 命令。文件 Hook 的变更由 mtime 检查自动重建，插件变更需要 reload/新进程 [@ref-mimo-code-plugins-load]。加载失败按安装/兼容/入口/加载分阶段报告，但无持久健康状态 [@ref-mimo-code-plugins-errors] [@ref-mimo-code-hooks-pure]。由于缺少持久状态与健康检查，本节标为 partial。

## 诊断 {#plugins-diagnostics}

- 日志按 `service: "plugin"` 过滤：安装/兼容/入口/加载失败有不同消息；文件 Hook 有 `loaded file hook`、`failed to load file hook`、`output rolled back`、`circuit-breaker open` [@ref-mimo-code-plugins-errors]。
- `Session.Event.Error`：配置插件失败会发布到会话错误流，TUI 可见；文件 Hook 失败只记日志。
- `mimo debug config`：查看 `plugin` 与 `plugin_origins`，确认 spec、来源文件、scope 是否符合预期 [@ref-mimo-code-config-debug]。
- 重新安装/覆盖：`mimo plugin pkg@version --force`；本地插件改文件后，文件 Hook 会自动重载，普通插件需重载配置或重启。
- 版本确认：`package.json` 与 spec 的 `@version` 是唯一版本来源；源码没有运行时 `plugin info` 命令 [@ref-mimo-code-plugins-install-cli]。

固定来源未提供插件健康面板、依赖树或兼容性预检命令；兼容性错误只在加载时出现。
