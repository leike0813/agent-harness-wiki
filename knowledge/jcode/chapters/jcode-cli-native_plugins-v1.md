---
schema_version: 3
record_kind: production
edition_id: jcode-cli-native_plugins-v1
harness_id: jcode
topic: native_plugins
title: "jcode CLI 的插件边界：无原生插件包，扩展点如何替代"
sections:
  - section_id: plugins-model
    surface_ids: [cli]
    source_refs: [ref-jcode-readme-selfdev, ref-jcode-hooks-doc, ref-jcode-mcp-doc, ref-jcode-skill-tool]
  - section_id: plugins-package-install
    surface_ids: [cli]
    source_refs: [ref-jcode-plugin-skill-scan, ref-jcode-hooks-doc]
  - section_id: plugins-discovery
    surface_ids: [cli]
    source_refs: [ref-jcode-plugin-skill-scan, ref-jcode-skill-global, ref-jcode-skill-collision]
  - section_id: plugins-api
    surface_ids: [cli]
    source_refs: [ref-jcode-readme-selfdev, ref-jcode-hooks-doc, ref-jcode-mcp-doc]
  - section_id: plugins-lifecycle
    surface_ids: [cli]
    source_refs: [ref-jcode-plugin-skill-scan, ref-jcode-skill-tool]
  - section_id: plugins-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-tool, ref-jcode-plugin-skill-scan, ref-jcode-skill-collision]
questions:
  - question_id: plugins.model
    answers:
      - surface_ids: [cli]
        section_id: plugins-model
        status: not_applicable
        source_refs: [ref-jcode-readme-selfdev, ref-jcode-hooks-doc]
  - question_id: plugins.package
    answers:
      - surface_ids: [cli]
        section_id: plugins-package-install
        status: not_applicable
        source_refs: [ref-jcode-plugin-skill-scan]
  - question_id: plugins.install
    answers:
      - surface_ids: [cli]
        section_id: plugins-package-install
        status: not_applicable
        source_refs: [ref-jcode-plugin-skill-scan]
  - question_id: plugins.discovery
    answers:
      - surface_ids: [cli]
        section_id: plugins-discovery
        status: partial
        source_refs: [ref-jcode-plugin-skill-scan, ref-jcode-skill-global]
  - question_id: plugins.api
    answers:
      - surface_ids: [cli]
        section_id: plugins-api
        status: not_applicable
        source_refs: [ref-jcode-readme-selfdev, ref-jcode-hooks-doc]
  - question_id: plugins.lifecycle
    answers:
      - surface_ids: [cli]
        section_id: plugins-lifecycle
        status: not_applicable
        source_refs: [ref-jcode-plugin-skill-scan, ref-jcode-skill-tool]
  - question_id: plugins.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: plugins-diagnostics
        status: partial
        source_refs: [ref-jcode-skill-tool, ref-jcode-plugin-skill-scan]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `README.md`、`crates/jcode-base/src/skill.rs`、`docs/HOOKS.md`、`docs/MCP_REMOTE.md` 与 `crates/jcode-app-core/src/tool/skill.rs`。结论是：jcode 没有第一方的原生插件包或插件运行时；“可扩展性”由 Hook、MCP、Skill 与 self-dev 源码修改分担。官网 `https://jcode.sh/docs` 同样没有插件章节。版本适用性为源码快照级。

## 什么算原生插件 {#plugins-model}

固定来源中没有 jcode 自己的插件概念：没有插件清单、插件目录、插件注册 API、插件生命周期或插件市场。README 把可定制性明确说成“不受插件或扩展能做什么的限制”，办法是让 agent 进入 self-dev 模式修改 jcode 自身源码，再构建、测试并重载二进制 [@ref-jcode-readme-selfdev]。这是与“插件系统”并列的另一种路线，而不是插件系统的实现。

因此 `plugins.model` 记为 not_applicable：不存在可被称为“jcode 原生插件”的包类型。与它相邻的机制各有归属：

- **Hook**：外部命令在生命周期点运行，由 `[hooks]` 配置，不是包，也没有注册 API [@ref-jcode-hooks-doc]；
- **MCP server**：外部进程/服务通过 JSON-RPC 提供工具，配置在 `mcp.json`，独立于 jcode 包 [@ref-jcode-mcp-doc]；
- **Skill**：一个目录一个 `SKILL.md` 的指令包，不是可执行插件 [@ref-jcode-skill-tool]；
- **self-dev**：修改 jcode 源码，属于源码级定制。

普通 npm/crate 包也不构成插件：没有发现从依赖清单加载扩展代码的入口。

## 包格式、安装与版本固定 {#plugins-package-install}

没有插件包格式、入口文件、清单字段或兼容声明可写。`[plugins]` 配置表不存在；源码中唯一出现 `~/.jcode/plugins/` 的地方是 `pre_tool_transform` 示例里的脚本路径，它是普通可执行文件，不是插件包 [@ref-jcode-hooks-doc]。

能安装的“外来插件”只有 **Claude Code 插件提供的技能**：jcode 会读 `~/.claude/plugins` 下已安装插件的 `skills/` 目录，但安装、版本固定、更新与卸载都由 Claude Code 自己完成，jcode 只消费其磁盘结果 [@ref-jcode-plugin-skill-scan]。因此 `plugins.package` 与 `plugins.install` 对 jcode 原生插件记为 not_applicable；对 Claude 插件技能，jcode 没有安装命令，只有读取。

用户级与项目级安装的区分在 jcode 中不存在；Skill 有全局与项目目录之分，但那是技能内容，不是插件元数据。若需要“插件式”行为，源码级答案是用 Hook 脚本或 MCP server，并自行负责版本管理。

## 发现、解析与加载 {#plugins-discovery}

jcode 不加载插件代码，只发现 Claude Code 插件里的技能目录。发现顺序：先读 `installed_plugins.json` 的 `installPath`；清单缺失或不可解析时退回 `cache/`；再补旧布局 `repos/`。扫描深度上限 5，跳过 `.git` 与 `node_modules`，跳过符号链接目录，只收名字为 `skills` 且直接子目录含 `SKILL.md` 的目录；`marketplaces/` 故意不扫描，因为它包含未安装插件 [@ref-jcode-plugin-skill-scan]。

加载时每个技能走普通 Skill 解析：目录直接子项必须含 `SKILL.md`，frontmatter 需要 `name` 与 `description`；解析失败只记录 `load_errors`，不阻断其他技能 [@ref-jcode-skill-global]。同名技能按加载顺序覆盖，插件技能最先加载，因此最弱，会被 `~/.agents/skills` 与 `~/.jcode/skills` 以及项目技能覆盖；覆盖时记录 shadows 警告 [@ref-jcode-skill-collision]。

依赖、加载顺序与命名冲突：没有插件依赖图，也没有插件级加载顺序；只有技能注册表的插入顺序。插件目录内部若含多个 `skills` 目录，按路径集合的稳定排序逐个加载，不保证跨插件语义。

## 插件能注册的能力与 API 边界 {#plugins-api}

没有插件 API。可注册能力按替代机制划分：

- Hook 能“注册”的是配置里的外部命令：观察、闸门、改写输入、追加反馈；它不能新增工具、不能改系统提示、不能注册 UI [@ref-jcode-hooks-doc]；
- MCP server 能提供工具（以及声明但未被 jcode 消费的 resources/prompts 能力），工具以 `mcp__server__tool` 注册 [@ref-jcode-mcp-doc]；
- Skill 只能提供指令正文与描述，不能执行代码；
- self-dev 能改源码，因而能触及任意内部 API，但这要求重建并重载二进制，不是运行期插件注册 [@ref-jcode-readme-selfdev]。

权限边界：Hook 继承守护进程环境与文件权限，失败开放；MCP server 是独立进程/远端服务，工具调用受会话工具 allowlist 约束；两者都没有“插件权限声明”这一层。固定来源没有插件沙箱或能力声明格式。

## 安装、启用、加载与健康状态 {#plugins-lifecycle}

由于没有插件运行时，不存在“已安装/已启用/已发现/已加载/已激活/健康”的状态机。可观察的近似状态只有技能的注册表状态：

- 发现：目录被扫描到；
- 加载：`SKILL.md` 解析成功并进入注册表；
- 加载失败：进入 `load_errors`；
- 同名遮蔽：后插入者覆盖先插入者并记警告；
- 运行期刷新：`skill_manage reload_all` 重载全局来源，项目覆盖层每次访问重读 [@ref-jcode-skill-tool]。

Claude 插件本身的安装状态由 `installed_plugins.json` 表达，jcode 不校验插件版本或健康；清单不可解析时回退扫描 `cache/` [@ref-jcode-plugin-skill-scan]。因此 `plugins.lifecycle` 记为 not_applicable：没有 jcode 侧生命周期可区分。技能状态可借用 Skill 的诊断入口，但那不是插件生命周期。

## 诊断：版本、兼容与加载错误 {#plugins-diagnostics}

没有插件版本查询或插件健康命令。可做的检查：

1. `skill_manage action=list` 会列出从插件目录加载到的技能路径，并单列所有被拒绝的 `SKILL.md` 与 YAML 错误；这是定位“插件技能为什么没出现”的主要入口 [@ref-jcode-skill-tool]。
2. 同名遮蔽会写日志警告，`list` 只显示胜出者的路径；据此判断是否被 `~/.jcode/skills` 或项目技能覆盖 [@ref-jcode-skill-collision]。
3. 若插件技能完全缺失，检查 `~/.claude/plugins/installed_plugins.json` 的 `installPath` 是否存在、是否在 5 层深度内、`skills` 目录下是否有直接子目录含 `SKILL.md`；清单坏掉时会退回 `cache/` 扫描 [@ref-jcode-plugin-skill-scan]。
4. `reload_all` 可强制重读全局来源；项目技能不需要它 [@ref-jcode-skill-tool]。

兼容性错误：jcode 不读 Claude 插件清单的版本或依赖声明，所以“版本不兼容”不会以插件错误出现，只会表现为技能解析失败或目录未被扫描。固定来源没有插件级错误码；`plugins.diagnostics` 只能部分回答。
