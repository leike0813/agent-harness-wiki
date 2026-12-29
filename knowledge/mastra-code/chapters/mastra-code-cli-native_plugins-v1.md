---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-native_plugins-v1
harness_id: mastra-code
topic: native_plugins
title: "Mastra Code 的原生插件：清单、安装、贡献面、生命周期与诊断"
sections:
  - section_id: plugins-model
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-api, ref-mastra-code-plugins-types, ref-mastra-code-doc-workspace-trust, ref-mastra-code-plugins-loader]
  - section_id: plugins-package
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-manifest, ref-mastra-code-plugins-api, ref-mastra-code-plugins-loader, ref-mastra-code-plugins-install-local]
  - section_id: plugins-install
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-install-local, ref-mastra-code-plugins-install-github, ref-mastra-code-plugins-registry, ref-mastra-code-plugins-paths]
  - section_id: plugins-discovery
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-registry, ref-mastra-code-plugins-loader, ref-mastra-code-plugins-conflict, ref-mastra-code-plugins-types, ref-mastra-code-plugins-install-github]
  - section_id: plugins-api
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-api, ref-mastra-code-plugins-runtime, ref-mastra-code-plugins-loader-record]
  - section_id: plugins-lifecycle
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-status, ref-mastra-code-plugins-loader, ref-mastra-code-plugins-manager]
  - section_id: plugins-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-plugins-manager, ref-mastra-code-plugins-errors, ref-mastra-code-plugins-tui, ref-mastra-code-plugins-status, ref-mastra-code-plugins-loader]
  - section_id: plugins-trust-notes
    surface_ids: [cli]
    source_refs: [ref-mastra-code-doc-workspace-trust, ref-mastra-code-plugins-loader]
questions:
  - question_id: plugins.model
    answers:
      - surface_ids: [cli]
        section_id: plugins-model
        status: partial
        source_refs: [ref-mastra-code-plugins-api, ref-mastra-code-plugins-types, ref-mastra-code-plugins-loader]
  - question_id: plugins.package
    answers:
      - surface_ids: [cli]
        section_id: plugins-package
        status: answered
        source_refs: [ref-mastra-code-plugins-manifest, ref-mastra-code-plugins-api, ref-mastra-code-plugins-loader]
  - question_id: plugins.install
    answers:
      - surface_ids: [cli]
        section_id: plugins-install
        status: answered
        source_refs: [ref-mastra-code-plugins-install-local, ref-mastra-code-plugins-install-github, ref-mastra-code-plugins-registry, ref-mastra-code-plugins-paths]
  - question_id: plugins.discovery
    answers:
      - surface_ids: [cli]
        section_id: plugins-discovery
        status: answered
        source_refs: [ref-mastra-code-plugins-registry, ref-mastra-code-plugins-loader, ref-mastra-code-plugins-conflict, ref-mastra-code-plugins-types]
  - question_id: plugins.api
    answers:
      - surface_ids: [cli]
        section_id: plugins-api
        status: partial
        source_refs: [ref-mastra-code-plugins-api, ref-mastra-code-plugins-runtime, ref-mastra-code-plugins-loader-record]
  - question_id: plugins.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: plugins-lifecycle
        status: answered
        source_refs: [ref-mastra-code-plugins-status, ref-mastra-code-plugins-loader, ref-mastra-code-plugins-manager]
  - question_id: plugins.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: plugins-diagnostics
        status: partial
        source_refs: [ref-mastra-code-plugins-manager, ref-mastra-code-plugins-errors, ref-mastra-code-plugins-status]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/plugins/`、`sdk/src/plugin.ts`、TUI `/plugins` 命令实现，以及 code.mastra.ai 中涉及 `.mastracode/plugins/plugins.json` 的信任说明。文档没有独立的插件章节，因此本主题的结论基本来自源码，并在缺口处明确标注。

## 什么算原生插件 {#plugins-model}

Mastra Code 的原生插件是一个**进程内 TypeScript/JavaScript 模块**：由 registry 记录指向入口文件，`import()` 后得到一个实现 `MastraCodePlugin` 的对象。它能贡献：工具、输入/输出处理器、信号提供者、指令文本、配置 schema，以及随插件包分发的 `skills/`、`commands/` 目录。[@ref-mastra-code-plugins-api] [@ref-mastra-code-plugins-loader]

与相邻概念的区别：

- **Skill** 是 Markdown 指令，由工作区扫描；插件只是可以随包带一个 `skills/` 目录。
- **MCP server** 是外部进程或远程服务，通过 JSON 配置接入；插件是宿主内代码。
- **Hook** 是用户配置的 shell 命令，按事件执行；插件没有 hook 注册字段，二者不互通。
- **普通 package** 只有在 registry 中被登记为插件、并有入口文件时才会被加载；仅放进 `node_modules` 不会自动成为插件。

它不是“沙箱化的扩展”：插件在当前进程运行，拥有与宿主同等的文件与网络权限，因此信任提示覆盖 `.mastracode/plugins/plugins.json`。[@ref-mastra-code-doc-workspace-trust] [@ref-mastra-code-plugins-types]

## 插件包与清单 {#plugins-package}

插件根目录可以带 `.mastracode-plugin.json` 清单，结构为 `{ "plugins": [ { "id": "...", "name"?: "...", "entry": "..." } ] }`。清单只用于**安装/脚手架**：安装时若只有一个条目，`getSingleManifestPlugin()` 取它；多个条目会要求显式指定入口；`id` 与 `entry` 必填，`name` 可选。[@ref-mastra-code-plugins-manifest]

加载时真正校验的是模块导出：`plugin.id` 必须与 registry 记录的 id 完全一致，否则抛 “Plugin id mismatch”。插件对象的第一方字段：`id`、`name`、`version`、`description`、`config`（配置 schema）、`instructions`（字符串或返回字符串的函数）、`tools`（对象或返回对象的函数）、`processors`、`signalProviders`。没有 `engines`、peer 依赖或兼容声明字段。[@ref-mastra-code-plugins-api] [@ref-mastra-code-plugins-loader]

入口候选是 `src/index.ts`、`index.ts`（相对插件目录）；安装时 `detectEntry` 会按此顺序选择或使用显式 `entry`。运行 `.ts` 入口依赖宿主自己的加载能力，这与构建方式相关，源码未给出跨版本保证。[@ref-mastra-code-plugins-install-local]

## 安装、版本固定、启用与卸载 {#plugins-install}

安装有两种来源：

- **本地**：路径必须是存在的目录；登记为 `source: local`、`specifier` 为原路径、`path` 为绝对路径、`entry` 为检测到的入口。随后建立到宿主 `mastracode` 包的链接，使插件能 import 宿主 API。[@ref-mastra-code-plugins-install-local]
- **GitHub**：需要 `gh` CLI 且已认证；克隆到 `.mastracode/plugins/sources/github/owner-repo`，无 `ref` 时浅克隆默认分支，有 `ref` 时克隆后检出该 ref；安装依赖并链接 `mastracode`；登记 `source: github`、`specifier` 为原 URL、`path` 为相对插件根的路径。[@ref-mastra-code-plugins-install-github]

作用域决定登记文件：全局 `~/.mastracode/plugins/plugins.json`，项目 `.mastracode/plugins/plugins.json`；源码目录在各自的 `sources/` 下。项目级登记只在工作区受信任时被读取。[@ref-mastra-code-plugins-paths] [@ref-mastra-code-plugins-registry]

registry 记录字段：`enabled`、`source`（local/github）、`specifier`、`path`、`entry`，可选 `ref`、`version`、`config` 值。`enabled` 是启用/禁用的唯一开关；`disabledPlugins` 数组可额外整体屏蔽某 id。卸载删除记录，但源码中没有删除已克隆源码目录的逻辑（`uninstall` 只操作 registry），这是需要读者自行清理的残留。[@ref-mastra-code-plugins-registry]

版本固定能力有限：`ref` 只在安装时作为 git checkout 目标；没有 semver 约束或锁文件。GitHub 来源有更新轮询（见生命周期），但“固定版本”在源码中只等于固定 ref。

## 发现、合并与依赖/冲突 {#plugins-discovery}

发现是 registry 驱动，不是目录扫描：先读全局 registry，再读项目 registry（仅信任时），按 id 合并；项目记录覆盖全局同 id 记录，排序为项目优先、再按 id。被 `disabledPlugins` 或记录 `enabled: false` 的插件仍会被列出，但状态不同、贡献不加载。[@ref-mastra-code-plugins-registry] [@ref-mastra-code-plugins-loader]

依赖：GitHub 安装会运行该入口所在包的安装命令（`installPluginDependenciesForEntry`），本地安装不安装依赖；插件可用 `mastracode` 包链接获得宿主 API，源码注释提醒不得用插件自带原生库打开宿主的 SQLite 文件。[@ref-mastra-code-plugins-install-github] [@ref-mastra-code-plugins-loader]

命名冲突：工具名冲突是**确定性检测**——按加载顺序记录已见工具名，后加载插件若重复使用同一工具名，状态变为 `conflicted` 并列出冲突名；冲突插件不算 active，其贡献不进入工具集。插件 id 冲突由 registry 合并解决（后者覆盖），模块 id 与记录不一致则加载失败。[@ref-mastra-code-plugins-conflict] [@ref-mastra-code-plugins-types]

加载顺序固定为合并顺序（项目优先、id 字典序），因此冲突结果可复现；没有优先级配置。

## 插件 API 与权限边界 {#plugins-api}

贡献面与约束：

| 贡献 | 形式 | 生效方式 |
| --- | --- | --- |
| 工具 | `tools` 对象或返回对象的函数 | 合并进 agent 工具集；工具名冲突会被标记 |
| 处理器 | 输入/输出处理器数组或分 lane 对象 | 运行在 Mastra Code 自身处理器之后、通道与记忆层之前（固定槽位） |
| 信号提供者 | `SignalProvider` 数组或函数 | 宿主注册、连接、启动轮询，禁用/更新/移除时停止；从中注入的工具会被忽略，需经处理器注入 |
| 指令 | 字符串或函数 | 进入会话状态，作为附加指令 |
| 配置 | `config` schema（`model`/`boolean`/`string` 选项） | 按 registry 保存的 config 值解析，提供默认值 |
| 技能/命令目录 | 插件包内 `skills/`、`commands/` | 作为额外根加入技能/命令发现，只在 active 时 |

运行上下文 `MastraCodePluginContext` 提供 `cwd`、`scope`、`pluginDir`、已解析 `config`，以及惰性访问器 `getController`、`getActiveSession`、`getStorage`。运行时 API 标注为 experimental。[@ref-mastra-code-plugins-runtime]

权限边界：没有能力声明、权限清单或沙箱；插件代码与宿主同权限。源码只有两点保护：配置 schema 校验、工具名冲突检测。因此安装插件等于信任其任意代码，文档把项目插件目录纳入工作区信任范围。[@ref-mastra-code-plugins-api] [@ref-mastra-code-plugins-loader-record]

## 生命周期与状态 {#plugins-lifecycle}

状态值：`active`、`inactive`、`blocked`、`load failed`、`conflicted`。[@ref-mastra-code-plugins-status]

- `blocked`：id 在 `disabledPlugins` 中。
- `inactive`：记录 `enabled: false`。
- `load failed`：入口导入或字段解析失败；若同一 id/作用域此前是 active，则保留旧加载并标记 `reloadError`，即“更新失败仍跑旧版本”。
- `conflicted`：工具名与更早加载的插件重复。
- `active`：加载成功且贡献已装配。

`reload()` 是唯一的重载入口：重建合并 registry、加载记录、更新本地入口 watcher 与 GitHub 更新轮询、装配渲染配置与工具、报告失败。并发 reload 被合并为一次；reload 期间被替换的旧结果不会覆盖新状态。[@ref-mastra-code-plugins-manager] [@ref-mastra-code-plugins-loader]

可观察状态：`listPlugins()` 返回已加载记录（含状态、工具名、版本、错误、配置值）；本地插件入口文件变化会触发重载，GitHub 插件由轮询发现上游变化后刷新 checkout。没有健康检查或“已安装但从未加载”的独立状态。[@ref-mastra-code-plugins-status]

## 诊断 {#plugins-diagnostics}

- `/plugins` 是 TUI 的插件管理入口（文件位于 `mastracode/tui/src/tui/commands/plugins.ts`，包含安装进度显示、启用/禁用与配置菜单）。本次来源未逐行核对它的所有菜单项，因此渲染细节不在结论内。[@ref-mastra-code-plugins-tui]
- 版本与状态：`listPlugins()` 记录带 `version`（来自插件对象或 registry）、`status`、`error`、`reloadError`、`toolNames`、`conflicts`；这是判断“是否加载、加载了哪一版”的主要数据源。[@ref-mastra-code-plugins-status] [@ref-mastra-code-plugins-manager]
- 错误上报：`onPluginError` 监听器接收 `{pluginId, message}`；没有监听器时写 `console.warn`，并保留有限数量的未播报错误，供第一个订阅者读取（因为插件信号提供者在 UI 出现前就已启动）。重载失败对每个不同错误只报一次。[@ref-mastra-code-plugins-errors]
- 常见失败定位：id 与 registry 不一致、入口文件不存在、配置 schema 不合法、工具名冲突、项目插件目录未受信任（整份 registry 不读）、依赖未安装（本地来源不装依赖）。[@ref-mastra-code-plugins-loader]
- 缺口：没有插件 JSON Schema、没有 `plugins validate` 命令，也没有把每个插件加载耗时或依赖图暴露出来的入口；`/plugins` 的实际输出字段需以运行版本为准。

## 作用域与信任的交叉 {#plugins-trust-notes}

项目插件登记会被工作区信任拦截，全局插件始终加载；信任选择按文件夹持久化，`/trust` 可查看并移除。移除信任会立即卸载项目插件。Headless 与 SDK 忽略 TUI 的已保存选择，需要 `--trust-workspace` 或 `trustWorkspace: true` 才加载项目配置。[@ref-mastra-code-doc-workspace-trust]

插件带来的技能与命令只在插件 `active` 时进入根列表；插件被禁用后，这些技能/命令随即消失，但技能文件仍在磁盘上。这一行为来自 `pluginSkillRootsOf` 与 `resolveExistingAssetDirs` 的组合，未在文档中声明。[@ref-mastra-code-plugins-loader]
