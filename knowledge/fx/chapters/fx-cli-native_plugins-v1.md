---
schema_version: 3
record_kind: production
edition_id: fx-cli-native_plugins-v1
harness_id: fx
topic: native_plugins
title: "fx 原生插件：不存在的插件层与真实扩展面"
sections:
  - section_id: plugin-model
    surface_ids: [cli]
    source_refs: [ref-fx-docs-index-extend, ref-fx-repo-readme, ref-fx-repo-hook-paths]
  - section_id: plugin-package
    surface_ids: [cli]
    source_refs: [ref-fx-docs-index-extend]
  - section_id: plugin-discovery
    surface_ids: [cli]
    source_refs: [ref-fx-docs-index-extend, ref-fx-repo-hook-paths, ref-fx-repo-hook-handler]
  - section_id: plugin-api
    surface_ids: [cli]
    source_refs: [ref-fx-docs-index-extend, ref-fx-docs-lib-observe, ref-fx-repo-hook-input]
  - section_id: plugin-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-cli-diagnostics, ref-fx-docs-index-extend]
questions:
  - question_id: plugins.model
    answers:
      - surface_ids: [cli]
        section_id: plugin-model
        status: answered
        source_refs: [ref-fx-docs-index-extend, ref-fx-repo-readme]
  - question_id: plugins.package
    answers:
      - surface_ids: [cli]
        section_id: plugin-package
        status: not_applicable
        source_refs: [ref-fx-docs-index-extend]
  - question_id: plugins.install
    answers:
      - surface_ids: [cli]
        section_id: plugin-package
        status: not_applicable
        source_refs: [ref-fx-docs-index-extend]
  - question_id: plugins.discovery
    answers:
      - surface_ids: [cli]
        section_id: plugin-discovery
        status: not_applicable
        source_refs: [ref-fx-docs-index-extend, ref-fx-repo-hook-paths]
  - question_id: plugins.api
    answers:
      - surface_ids: [cli]
        section_id: plugin-api
        status: not_applicable
        source_refs: [ref-fx-docs-index-extend, ref-fx-docs-lib-observe]
  - question_id: plugins.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: plugin-api
        status: not_applicable
        source_refs: [ref-fx-docs-index-extend]
  - question_id: plugins.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: plugin-diagnostics
        status: not_applicable
        source_refs: [ref-fx-docs-cli-diagnostics, ref-fx-docs-index-extend]
---
本章回答“fx 是否有原生插件机制”。结论来自固定源码与官方手册的完整扩展面清单：fx 没有插件清单、插件目录、插件命令、插件 API 或插件健康状态；它的扩展不是插件层，而是 Skills、MCP、agent profile、hooks、主题与 libfx 库。因为“不存在”不是文档用一句话声明的，本章状态用 not_applicable 并给出检查过的入口。

## 什么算 fx 的“扩展”：存在与不存在 {#plugin-model}

官方手册的“extend fx”只有两项：Skills 与 MCP；CLI 命令参考里也没有插件相关命令。仓库 README 列出的 CLI 扩展同样是 Skills、MCP 服务器与项目 `AGENTS.md`。[@ref-fx-docs-index-extend][@ref-fx-repo-readme]

因此按宿主语义，fx 没有一个“插件”类型；更准确的说法是它有几个彼此独立的扩展面：

| 扩展面 | 形态 | 是否宿主代码加载 |
| --- | --- | --- |
| Skills | 目录中的 `SKILL.md` + 资源 | 是，作为提示词内容按需读取 |
| MCP servers | stdio/HTTP 进程或远程服务 | 是，按服务器定义启动/连接 |
| Agent profiles | `profile.json` + `prompt.md` | 是，配置 agent 的工具/模型/提示词 |
| Hooks | `.fx/hooks.json` 中的外部命令 | 是，按事件启动进程 |
| 主题 | `~/.fx/themes/*.json` 或内置主题 | 是，界面颜色配置 |
| libfx | npm 库 `libfx` | 否，是嵌入 fx 引擎的 JavaScript API，不是 CLI 扩展 |

普通 npm 包只有在 fx 自带的工具（例如 `npx` 运行的 MCP 服务器）里才会出现，不会被 fx 作为“插件”发现或加载。fx 的 CLI 发行物是一个 Zig 原生二进制，没有 Node 运行时来加载第三方代码。[@ref-fx-repo-hook-paths]

## 包格式、安装、版本与卸载 {#plugin-package}

不存在插件包格式：没有 manifest 文件、入口字段、兼容版本声明、依赖解析或安装目录。官方的“安装”动作只对应具体扩展面：`/skills install` 安装 Skill，`/mcp add` 保存 MCP 服务器，`/mcp login` 登录，`fx mcp approve` 批准项目服务器。没有一个命令用来安装、固定版本、更新、禁用或卸载“插件”。[@ref-fx-docs-index-extend]

因此 `plugins.package` 与 `plugins.install` 均为 not_applicable。若要实现类似能力，用户应使用对应章节的机制：Skill 的版本由来源仓库固定，MCP 服务器由命令与参数（含 `npx -y` 的包版本）固定，hooks 由文件内容哈希与文件夹信任固定；这些都不是插件管理器。

## 发现、依赖与加载顺序 {#plugin-discovery}

fx 没有插件发现目录或扫描器。唯一“用户可写的外部命令加载”是 hooks：loader 只读 `~/.fx/hooks.json`、其 workspace 段与仓库 `.fx/hooks.json`，按层解析每个 handler；MCP 服务器则由独立配置文件加载。二者都不带插件依赖图、加载顺序或命名冲突处理（hooks 顺序按层与文件位置，MCP 同名按 profile/项目/ACP 规则）。[@ref-fx-repo-hook-paths][@ref-fx-repo-hook-handler]

`plugins.discovery` 记为 not_applicable：检查过的直接入口包括手册的扩展页索引、CLI 命令清单、`fx doctor` 区域名、以及仓库中的配置加载路径；没有 plugin 注册表、plugin 清单或 plugin 目录可定位。[@ref-fx-docs-index-extend]

## API、权限边界与生命周期状态 {#plugin-api}

不存在插件 API：没有宿主注册扩展点的接口，也没有插件权限模型。对 CLI 而言，能被第三方代码触及的边界只有：MCP 协议（工具调用与 elicitation）、hook 进程（stdin JSON、决策 JSON、退出码、继承环境）、主题 JSON、Skill 内容。hooks 的输入对象里有 `fx_surface`、`fx_turn_id`、`agent_id` 等字段，但这是观察/决策输入，不是插件 API。[@ref-fx-docs-index-extend][@ref-fx-repo-hook-input]

libfx 的 `observe` 是另一件事：它是给 **嵌入 fx 引擎的 JavaScript 宿主** 用的观察接口（事件流、`onError`、内容预算），不是给 CLI 安装的插件用的扩展点；文档也明确它不做权限决策、不是持久或恰好一次的导出流。[@ref-fx-docs-lib-observe]

因为不存在安装/启用/发现/加载/激活的插件状态机，`plugins.api` 与 `plugins.lifecycle` 均为 not_applicable；可比的状态只存在于各扩展面自身（Skill 的发现诊断、MCP 的 ready/idle/needs_login、hooks 的 runs/waits_for_trust/changed）。

## 诊断：没有插件健康检查 {#plugin-diagnostics}

`fx doctor --all` 的区域是 `install`、`config`、`auth`、`mcp`、`sessions`、`git`、`skills`、`themes`；没有 `plugins` 区域，也没有 `fx plugin` 子命令。[@ref-fx-docs-cli-diagnostics][@ref-fx-docs-index-extend] 要检查某个扩展面，使用对应入口：`fx doctor skills`、`fx doctor mcp`、`fx hook list`/`test`、`fx status`、`fx config list --show-origin`。因此 `plugins.diagnostics` 为 not_applicable：不存在插件版本、依赖或加载错误的可观察状态，因为它们本身不存在。

检查范围说明：本章没有把“搜索源码未找到 plugin”当作唯一证据，而是同时核对了官方手册的扩展面与完整 CLI 命令清单，二者都没有插件入口；固定源码中 `plugin` 一词只出现在与 fx 无关的外部用量数据解析里。来源是提交快照，不对应某个发行版本。
