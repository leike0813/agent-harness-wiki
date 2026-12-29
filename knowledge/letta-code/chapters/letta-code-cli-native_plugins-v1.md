---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-native_plugins-v1
harness_id: letta-code
topic: native_plugins
title: Letta Code 的原生插件（Mods）：目录加载、清单格式、npm 包安装与管理命令
sections:
  - section_id: plugins-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-setup
  - section_id: plugins-model
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-api
      - ref-letta-code-mods-capabilities
  - section_id: plugins-package
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-packaged
      - ref-letta-code-mods-manifest
      - ref-letta-code-mods-registry
      - ref-letta-code-mods-sources
  - section_id: plugins-install
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-packaged
      - ref-letta-code-docs-mods-setup
      - ref-letta-code-mods-registry
  - section_id: plugins-discovery
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-setup
      - ref-letta-code-mods-paths
      - ref-letta-code-mods-sources
  - section_id: plugins-api
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-api
      - ref-letta-code-mods-capabilities
  - section_id: plugins-lifecycle
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-debug
      - ref-letta-code-mods-capabilities
      - ref-letta-code-mods-disable
      - ref-letta-code-mods-registry
      - ref-letta-code-mods-sources
  - section_id: plugins-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-mods-debug
      - ref-letta-code-docs-mods-diagnostics
      - ref-letta-code-docs-mods-packaged
      - ref-letta-code-mods-diagnostics-file
      - ref-letta-code-mods-sources
questions:
  - question_id: plugins.model
    answers:
      - surface_ids:
          - cli
        section_id: plugins-model
        status: answered
        source_refs:
          - ref-letta-code-docs-mods-api
          - ref-letta-code-mods-capabilities
  - question_id: plugins.package
    answers:
      - surface_ids:
          - cli
        section_id: plugins-package
        status: partial
        source_refs:
          - ref-letta-code-mods-manifest
          - ref-letta-code-mods-registry
          - ref-letta-code-docs-mods-packaged
  - question_id: plugins.install
    answers:
      - surface_ids:
          - cli
        section_id: plugins-install
        status: answered
        source_refs:
          - ref-letta-code-docs-mods-packaged
          - ref-letta-code-mods-registry
  - question_id: plugins.discovery
    answers:
      - surface_ids:
          - cli
        section_id: plugins-discovery
        status: answered
        source_refs:
          - ref-letta-code-mods-sources
          - ref-letta-code-mods-paths
          - ref-letta-code-docs-mods-setup
  - question_id: plugins.api
    answers:
      - surface_ids:
          - cli
        section_id: plugins-api
        status: answered
        source_refs:
          - ref-letta-code-mods-capabilities
          - ref-letta-code-docs-mods-api
  - question_id: plugins.lifecycle
    answers:
      - surface_ids:
          - cli
        section_id: plugins-lifecycle
        status: partial
        source_refs:
          - ref-letta-code-mods-disable
          - ref-letta-code-mods-registry
          - ref-letta-code-docs-mods-debug
  - question_id: plugins.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: plugins-diagnostics
        status: answered
        source_refs:
          - ref-letta-code-mods-diagnostics-file
          - ref-letta-code-docs-mods-diagnostics
          - ref-letta-code-docs-mods-debug
          - ref-letta-code-mods-sources
---

## 固定来源与命名 {#plugins-scope}

Letta Code 把“原生插件”称为 **Mod**。官方文档页 `https://docs.letta.com/configuration/mods/index.md` 明确：Mods 是运行在 Letta Code 进程内的完全可信代码，可以添加工具、命令、事件钩子、权限策略与 provider 适配器，并在重载后立即生效 [@ref-letta-code-docs-mods-setup]。

本章依据该文档页与仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 的 `src/mods/*`。所有结论为快照级，不映射到某个 npm 版本。

## 什么算原生插件，与 Skill、MCP、Hook 的关系 {#plugins-model}

区分标准是“是否改变 harness 本身”：

| 机制 | 形态 | 能力边界 | 生效位置 |
|---|---|---|---|
| Mod | 可执行 JS/TS 文件或 npm 包，导出激活函数 | 注册工具、命令、事件、权限、provider、UI 面板 | Letta Code 进程内 |
| Skill | Markdown + frontmatter + 资源目录 | 给模型看的指令与脚本 | 模型上下文 |
| MCP server | 外部进程或远程端点 | 通过协议提供工具 | 独立进程或远端 |
| Hook | 设置里的外部命令/提示词 | 在固定事件点观察/阻断/改写 | 子进程或模型判定 |

官方文档把这条界线写得很直接：教模型做任务应写 Skill，改变 harness 的限制应写 Mod [@ref-letta-code-docs-mods-api]。Mod 不是 Skill 的替代，也不是 MCP 的替代；它注册的是宿主 API 提供的扩展点 [@ref-letta-code-mods-capabilities]。

实现者身份：Mod 由使用者或智能体编写，源码中没有“官方签名”或来源校验；安全模型是“运行即完全可信”。

## 插件包格式、入口与清单 {#plugins-package}

两类分发形态：

1. **单文件 Mod**：`.js`、`.mjs`、`.ts`、`.tsx` 四种扩展名；文件直接放在 mods 目录，宿主按文件名排序加载 [@ref-letta-code-mods-sources]。
2. **打包 Mod（npm 包）**：由托管注册表 `packages.json` 与 `packages/` 目录管理。注册表条目字段包括 `source`、`version`、`enabled`、`root`、`entries` [@ref-letta-code-mods-registry]。

包清单字段（`LettaPackageManifest`） [@ref-letta-code-mods-manifest]：

| 字段 | 类型 | 必需 | 说明 |
|---|---|---|---|
| `manifestVersion` | 固定 `1` | 是 | 清单版本，当前只接受 1 |
| `mods` | 字符串数组 | 是 | 包内 Mod 入口相对路径，必须是 `.js/.mjs/.ts/.tsx`，禁止绝对路径与 `..` |
| `capabilities` | 能力 ID 数组 | 否 | 声明使用的能力，取值来自宿主能力表 |
| `engines` | 对象 | 否 | `lettaCodeCli` / `lettaCodeDesktop` 的 semver 范围 |

托管包的实际文件位于全局 mods 目录下的 `packages/` 子目录，`packages.json` 保存元数据与启用状态 [@ref-letta-code-mods-registry]。

官方文档说明打包 Mod 自带依赖，并安装在托管注册表中以便独立启用、禁用与更新 [@ref-letta-code-docs-mods-packaged]。未确认项：包内是否必须提供 `package.json`、依赖如何安装（npm 还是内置解析器）、以及 `letta mods package` 生成的确切文件树；因此 `plugins.package` 记为 `partial`。

## 安装、固定版本、更新与卸载 {#plugins-install}

命令入口 [@ref-letta-code-docs-mods-packaged]：

```text
letta install npm:@scope/package-name
letta mods list
letta mods list --agent agent-id
letta mods enable package-spec
letta mods disable package-spec
letta mods update npm:@scope/package
letta mods remove package-spec
letta mods package mod-file --name package-name
```

- 安装来源以 npm 规范为主；源码另有 GitHub 源解析函数，本章未核对具体校验规则。
- 版本固定：注册表条目保存 `version`；`letta mods update` 更新到最新版本并原地替换。源码的包根路径按来源与版本推导，避免同包多版本互相覆盖 [@ref-letta-code-mods-registry]。
- 启用/禁用：不影响文件存在，只切换注册表条目的 `enabled` 布尔；禁用后该包的入口文件不再加载 [@ref-letta-code-mods-registry]。
- 卸载：删除注册表条目与包根目录，并有安全根校验，防止删除越界路径 [@ref-letta-code-mods-registry]。

用户级与项目级的区分：Mod 没有项目级安装位置；全局目录是 `~/.letta/mods`，智能体级目录是 `$MEMORY_DIR/mods`（见下节）。因此“项目级安装”不可用，这是与 Hooks/Skills 的显著差异 [@ref-letta-code-docs-mods-setup]。

## 发现、加载顺序与命名冲突 {#plugins-discovery}

解析顺序与来源 [@ref-letta-code-mods-sources][@ref-letta-code-mods-paths]：

1. `LETTA_MODS_DIR`（或旧 `LETTA_EXTENSIONS_DIR`）显式指定的目录；若设置则优先于默认目录。
2. 全局 `~/.letta/mods`；若不存在但旧 `~/.letta/extensions` 存在，则使用旧目录。
3. 智能体 `$MEMORY_DIR/mods`（仅当传入智能体目录且内存文件系统启用）。

单文件筛选规则：只取目录第一层的普通文件，跳过以 `.` 开头的隐藏文件，只接受四种 Mod 扩展名，并按文件名 `localeCompare` 排序 [@ref-letta-code-mods-sources]。托管包的入口文件来自注册表条目，启用状态记录在同一注册表中。

加载顺序即“旧全局目录 → 全局目录（含托管包）→ 智能体目录”，后加载者同名冲突的处理由注册表实现：同名工具/命令的注册在 mod-engine 中按最后注册覆盖，源码为此打印 `mod tool ... shadows external tool with same name` 的调试日志。

文档补充：Mod 在启动时加载非隐藏文件，智能体 Mod 在内存文件系统启用且该智能体激活时加载，项目本地 Mod 不支持 [@ref-letta-code-docs-mods-setup]。

## 插件能力与宿主 API 边界 {#plugins-api}

能力 ID 是宿主公开的扩展点集合 [@ref-letta-code-mods-capabilities]：

| 能力 ID | 作用 |
|---|---|
| `tools` | 注册模型可调用的工具 |
| `commands` | 注册斜杠命令 |
| `providers` | 注册自定义模型 provider（仅本地后端） |
| `permissions` | 注册动态 allow/ask/deny 策略 |
| `events.lifecycle` | 会话打开/关闭事件 |
| `events.turns` | 轮次开始/结束事件 |
| `events.tools` | 工具开始/结束事件 |
| `events.compact` | 压缩开始/结束事件 |
| `events.llm` | 模型请求/响应事件 |
| `ui.panels` | 终端面板与状态栏 |

文档给出的事件语义：`tool_start` 可改参数或返回合成结果绕过工具；`tool_end` 可改写/脱敏结果；`turn_start` 可注入上下文、改写消息或取消用户轮次；`turn_end` 可链式追加一轮；`llm_start`/`llm_end` 仅观测，且需要支持该事件的宿主与本地后端 [@ref-letta-code-docs-mods-api]。

权限边界：Mod 代码拥有与 Letta Code 进程相同的文件系统与网络访问权，没有额外沙箱；官方文档明确“完全可信代码”。因此 Mod 不能用来执行不可信第三方代码。能力声明（`capabilities` 清单与运行时 `letta.capabilities` 检查）只是可移植性守卫，不是安全边界 [@ref-letta-code-mods-capabilities]。

## 安装、启用、发现、加载、激活与健康状态 {#plugins-lifecycle}

可观察的状态层次：

- **已安装**：包根存在且 `packages.json` 有条目；`letta mods list` 可见 [@ref-letta-code-mods-registry]。
- **已启用**：条目 `enabled` 为真；禁用后仍“已安装”但不加载 [@ref-letta-code-mods-registry]。
- **已发现**：文件名/扩展名通过筛选；隐藏文件与非四种扩展名被跳过 [@ref-letta-code-mods-sources]。
- **已激活**：默认导出函数被调用并完成注册；文档建议返回清理函数，但源码中的执行时机本章未核对。
- **健康**：单个 Mod 抛错会被捕获、跳过并写入诊断，进程继续启动 [@ref-letta-code-docs-mods-debug]。

全局关闭：CLI 参数 `--no-mods` 或环境变量 `LETTA_DISABLE_MODS=1` 可完全禁用；旧变量 `LETTA_DISABLE_EXTENSIONS` 也接受，真值集合为 `1/true/yes/on` [@ref-letta-code-mods-disable]。另有 `LETTA_MOD_CAPABILITY_PROFILE=providers-only` 的运行档，把能力收窄到只注册 provider [@ref-letta-code-mods-capabilities]。

“健康”没有独立状态机或心跳：诊断文件在每次报告后覆盖写，不保留历史。

## 诊断：版本、状态与加载错误 {#plugins-diagnostics}

- 列表与版本：`letta mods list` 展示 Mod 文件与已安装包；`--agent` 还会纳入该智能体的 MemFS Mod [@ref-letta-code-docs-mods-packaged]。
- 加载错误：解析失败或激活抛错的 Mod 被跳过，错误写入诊断报告；`latest.json` 包含 `generatedAt` 与结构化 `report` [@ref-letta-code-mods-diagnostics-file]。
- 诊断文件位置：`~/.letta/mods/diagnostics/latest.json`；官方文档把它作为智能体可直接读取的排障入口 [@ref-letta-code-docs-mods-diagnostics]。
- 干净基线：`letta --no-mods` 或 `LETTA_DISABLE_MODS=1` 启动，用于判断问题是否由 Mod 引起 [@ref-letta-code-docs-mods-debug]。
- 注册表损坏：`packages.json` 的非法条目会生成 diagnostic 并被跳过，而不是让整组加载失败；校验细节本章未逐项核对 [@ref-letta-code-mods-sources]。

改动生效：编辑 Mod 文件后按文档执行 `/reload`；安装/启用/禁用/更新后，管理命令会写注册表，下一次启动或重载时生效 [@ref-letta-code-docs-mods-packaged]。固定来源没有暴露“加载了几次、当前激活列表”的运行时查询命令，`plugins.lifecycle` 因此记为 `partial`。
