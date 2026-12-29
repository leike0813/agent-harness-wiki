---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-custom_agents-v1
harness_id: letta-code
topic: custom_agents
title: Letta Code 的自定义与内置子智能体：.letta/agents 定义、Agent 工具调用、覆盖规则与并发边界
sections:
  - section_id: agents-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-dirs
      - ref-letta-code-docs-subagents-flow
  - section_id: agents-entry
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-dirs
      - ref-letta-code-agents-discover
  - section_id: agents-format
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-config
      - ref-letta-code-agents-parse
      - ref-letta-code-docs-subagents-fields
      - ref-letta-code-docs-subagents-format
  - section_id: agents-roles
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-descriptors
      - ref-letta-code-agents-dirs
      - ref-letta-code-agents-discover
      - ref-letta-code-docs-subagents-builtin
  - section_id: agents-invocation
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agent-tool-schema
      - ref-letta-code-docs-subagents-flow
      - ref-letta-code-docs-subagents-override
  - section_id: agents-overrides
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-discover
      - ref-letta-code-agents-overlay
      - ref-letta-code-agents-parse
      - ref-letta-code-docs-subagents-fields
  - section_id: agents-limits
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-concurrency
      - ref-letta-code-agents-depth
  - section_id: agents-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-agents-descriptors
      - ref-letta-code-agents-discover
      - ref-letta-code-agents-parse
      - ref-letta-code-docs-subagents-override
questions:
  - question_id: agents.entry
    answers:
      - surface_ids:
          - cli
        section_id: agents-entry
        status: answered
        source_refs:
          - ref-letta-code-agents-dirs
          - ref-letta-code-agents-discover
  - question_id: agents.format
    answers:
      - surface_ids:
          - cli
        section_id: agents-format
        status: partial
        source_refs:
          - ref-letta-code-agents-config
          - ref-letta-code-agents-parse
          - ref-letta-code-docs-subagents-fields
          - ref-letta-code-docs-subagents-format
  - question_id: agents.roles
    answers:
      - surface_ids:
          - cli
        section_id: agents-roles
        status: answered
        source_refs:
          - ref-letta-code-agents-dirs
          - ref-letta-code-agents-descriptors
          - ref-letta-code-docs-subagents-builtin
  - question_id: agents.invocation
    answers:
      - surface_ids:
          - cli
        section_id: agents-invocation
        status: answered
        source_refs:
          - ref-letta-code-agent-tool-schema
          - ref-letta-code-docs-subagents-flow
  - question_id: agents.overrides
    answers:
      - surface_ids:
          - cli
        section_id: agents-overrides
        status: partial
        source_refs:
          - ref-letta-code-agents-overlay
          - ref-letta-code-agents-parse
          - ref-letta-code-docs-subagents-fields
  - question_id: agents.limits
    answers:
      - surface_ids:
          - cli
        section_id: agents-limits
        status: answered
        source_refs:
          - ref-letta-code-agents-depth
          - ref-letta-code-agents-concurrency
  - question_id: agents.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: agents-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-agents-discover
          - ref-letta-code-agents-parse
          - ref-letta-code-agents-descriptors
          - ref-letta-code-docs-subagents-override
---

## 固定来源与机制概览 {#agents-scope}

本章依据仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6`（`src/agent/subagents/*`、`src/tools/schemas/Agent.json`）与官方文档页 `https://docs.letta.com/configuration/subagents/index.md`。文档描述“主智能体用 Agent 工具启动子智能体，默认 fork 当前对话，子智能体拥有自己的系统提示、工具与模型，最终消息返回主智能体” [@ref-letta-code-docs-subagents-flow]。

源码把同一机制拆成三层：定义发现（Markdown + frontmatter）、配置解析与覆盖、启动与生命周期。自定义定义落盘为 `.letta/agents/*.md`，全局定义落盘为 `~/.letta/agents/*.md`，内置定义以 Markdown 模块编译进程序 [@ref-letta-code-agents-dirs]。

## 自定义 Agent 的定义位置与发现 {#agents-entry}

- 项目级目录：`join(当前工作目录, ".letta", "agents")`，常量 `AGENTS_DIR` 固定为 `.letta/agents` [@ref-letta-code-agents-dirs]。
- 全局目录：`join(全局配置目录, "agents")`，即默认 `~/.letta/agents`；`LETTA_CONFIG_DIR` 会整体移动该目录 [@ref-letta-code-agents-dirs]。
- 内置定义：`src/agent/subagents/builtin/*.md`，通过 import 直接加载，不经过文件系统 [@ref-letta-code-agents-dirs]。

发现顺序是先全局、后项目：`discoverSubagents` 先扫全局目录，再扫项目目录；两轮都以“当前已继承的配置”为准，项目条目可以替换同名全局条目 [@ref-letta-code-agents-discover]。目录扫描只接受直接位于该目录的 `.md` 文件，不递归子目录，也不处理符号链接目录；读取失败的文件以路径与错误信息进入 `errors` 数组 [@ref-letta-code-agents-discover]。

没有插件或其他来源提供 Agent 定义：源码只遍历这两个目录与内置集合。

## 定义文件的字段与解析 {#agents-format}

文件由 YAML frontmatter 与 Markdown 正文组成：正文成为子智能体的系统提示，frontmatter 提供元数据。源码解析出的字段与文档表格基本一致，但存在一处明显冲突 [@ref-letta-code-agents-config][@ref-letta-code-docs-subagents-fields]：

| 字段 | 源码是否解析 | 文档是否列出 | 说明 |
|---|---|---|---|
| `name` | 是 | 是 | 必填；正则 `^[a-z][a-z0-9-]*$`，必须小写字母开头，只含小写字母、数字、连字符 |
| `description` | 是 | 是 | 非空正文定义时必填；无正文的覆盖条目可省略 |
| `tools` | 是 | 是 | 逗号分隔工具名，`all` 或空表示全部 |
| `model` | 是 | 是 | 写入 `recommendedModel`，缺省为 `inherit` |
| `skills` | 是 | 是 | 逗号分隔，用于启动时自动加载 |
| `fork` | 是 | 否 | 字符串 `true` 时该 preset 默认 fork |
| `launchProfile` | 是 | 否 | 只认 `memory-subagent` |
| `sandbox` | 是 | 否 | `none`、`read-only`、`memory-write`、`cross-agent` |
| `memoryBlocks` | 否 | 是 | 文档示例与字段表都写了，但本提交的解析器不读取该键 |

冲突的处理结论：以固定提交的解析器为准，写 `memoryBlocks` 不会改变子智能体的记忆块访问范围；该键被忽略。文档示例仍把它放进 frontmatter，这属于文档与实现的偏差，读者不能据此推断行为 [@ref-letta-code-agents-parse][@ref-letta-code-docs-subagents-format]。

无正文的“覆盖条目”是源码特有机制：若正文为空，解析器要求存在同名低优先级配置，并以该配置为基底，仅覆盖 frontmatter 中出现的字段；否则报错“bodyless subagent overlay 需要已存在的低优先级配置” [@ref-letta-code-agents-parse]。

最小完整示例（依据源码解析与文档字段）：

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Glob, Grep, Read
model: sonnet
skills: creating-skills
---

You are a security code reviewer.
Report findings with severity, file paths, and suggested fixes.
```

## 主智能体、子智能体与内置角色 {#agents-roles}

三者使用同一套 `SubagentConfig` 结构，但来源不同：

- 内置角色：源码内置 `fork`、`general-purpose`、`init`、`memory`、`recall`、`reflection`，另有 MemFS v2 版本的 `init` 与 `reflection` 系统提示替换逻辑 [@ref-letta-code-agents-dirs]。
- 自定义角色：`.letta/agents` 与 `~/.letta/agents` 的 Markdown 定义。
- 外部编码智能体：`antigravity`、`letta`、`claude-code`、`codex`、`opencode`、`cursor` 这些名字被保留，自定义文件不能占用 [@ref-letta-code-agents-dirs]。

面向模型的“可用 Agent”描述由 `getModelFacingSubagentDescriptors` 生成，只暴露 `name`、`description`、`recommendedModel`，并过滤 `MODEL_HIDDEN_SUBAGENT_NAMES` 中的条目 [@ref-letta-code-agents-descriptors]。

文档把内置角色简化为 `recall`（模型可选）加上由 harness 自行启动的 `init`、`reflection`，并说明 `recall` 只读、后两者可读可写 [@ref-letta-code-docs-subagents-builtin]。源码中的内置集合更大，但哪些在模型可选集合之外由隐藏名单控制，两者并不矛盾，只是粒度不同。

`name` 为 `memory` 的自定义定义也会被跳过，同名内置不可被普通用户定义覆盖（源码显式排除） [@ref-letta-code-agents-discover]。

## 显式调用、自动委派与启动参数 {#agents-invocation}

模型通过 Agent 工具启动子智能体。工具 schema 的关键参数 [@ref-letta-code-agent-tool-schema]：

| 参数 | 类型 | 作用 |
|---|---|---|
| `title` | 字符串，必填 | 任务标题，最长 100 字符 |
| `task` | 字符串 | 具体任务；fork 时不必重述历史 |
| `subagent_type` | 字符串 | 选择预设；缺省为通用 worker |
| `fork_context` | 布尔，默认 `true` | 是否 fork 当前对话；指向已有 agent/conversation 时应省略 |
| `model` | 字符串 | 本地 worker 的模型覆盖 |
| `reasoning_effort` | 字符串 | 本地 worker 的推理等级 |
| `agent_id` | 字符串 | 与已有智能体开启新对话 |
| `conversation_id` | 字符串 | 恢复已有对话 |
| `file_paths` | 字符串数组，最多 10 个 | 随任务发送的本地文件，合计上限 32 MiB |

工具 schema 的描述直接说明：forked worker 已获得整段对话历史与工具调用摘要，任务文本只需写增量信息；`fork_context` 仅在“worker 不应看到本对话”时置 false [@ref-letta-code-agent-tool-schema]。

文档补充了自动委派语义：子智能体在后台运行，Agent 工具立即返回任务 ID 回执，完成后自动向对话注入完成通知；主智能体可用 `SendAgentMessage` 用会话或智能体 ID 继续指挥，用 `TaskStop` 停止 [@ref-letta-code-docs-subagents-flow]。`subagent_type` 选择预设时，预设决定工具、模型与读写范围，其他启动选项被忽略 [@ref-letta-code-docs-subagents-override]。

用户没有“直接命名子智能体运行”的斜杠命令；用户入口是自然语言请求，由模型决定是否委派。源码还支持把已有智能体作为子智能体（传 `agent_id`），以及用 `conversation_id` 恢复对话 [@ref-letta-code-agent-tool-schema]。

## 模型、工具、Skill 与沙箱的继承与覆盖 {#agents-overrides}

覆盖发生在两层：

1. 文件层：项目定义覆盖全局同名定义，全局覆盖内置同名定义。发现阶段的 Map 写入顺序保证了这一点 [@ref-letta-code-agents-discover]。
2. 字段层：无正文覆盖条目只改 frontmatter 中出现的字段，其余继承基底。`tools`、`model`、`skills`、`fork`、`launchProfile`、`sandbox` 都按“出现才覆盖”处理 [@ref-letta-code-agents-overlay]。

`model` 缺省为 `inherit`，即继承主智能体模型；文档说明子智能体的 `model` 与 `tools` 相互独立，改模型不会自动换工具集 [@ref-letta-code-docs-subagents-fields]。`tools` 缺省 `all`；源码在加载配置时会对已不存在的工具名发出警告并从名单中忽略 [@ref-letta-code-agents-parse]。

`sandbox` 有额外约束：若基底沙箱不是 `none`，覆盖条目请求 `none` 会被拒绝并保持基底值；`memory-subagent` 启动档在基底为 `none` 时自动升级为 `memory-write` [@ref-letta-code-agents-overlay]。这防止低优先级的安全边界被覆盖条目意外放宽。

未找到“子智能体可单独指定 provider 或权限模式”的字段；`model` 与 `sandbox` 是仅有的执行环境覆盖项。权限仍由主进程的权限模式和工具策略约束，固定来源没有子智能体级 allow/deny 规则。

## 并发、递归深度与上下文预算 {#agents-limits}

两个硬边界：

- 递归深度：`MAX_SUBAGENT_DEPTH = 2`，`canLaunchSubagentsAtDepth(depth)` 要求 `depth < 2`；达到上限的子智能体只保留 `SendAgentMessage`，不再获得 `Agent` 与 `Handoff` 工具 [@ref-letta-code-agents-depth]。
- 并发数量：由环境变量 `LETTA_MAX_CONCURRENT_SUBAGENTS` 控制。只有能解析为正整数时才启用限制；达到上限时启动返回“并发子智能体已达上限（active/limit），等待运行中的子智能体结束或用 TaskStop 停止一个” [@ref-letta-code-agents-concurrency]。

并发计数的作用域是“父 agent + 父 conversation”：投影源中状态为 `pending` 或 `running` 的子智能体都计入，另外还有一批正在启动但尚未进入投影的条目由本地 Map 计数 [@ref-letta-code-agents-concurrency]。

上下文预算方面，固定来源未给出统一的子智能体 token 上限；子智能体受自身模型上下文与压缩机制约束，`reflection` 另有一套启动上下文截断逻辑，本章未逐项核对阈值，记为缺口。

文档未给出并发默认值；源码显示未设置环境变量时不做并发限制。

## 诊断：定义是否被发现、是否可调用、为何失败 {#agents-diagnostics}

- 发现错误：`discoverSubagents` 收集每个文件的解析错误，`getAllSubagentConfigs` 逐条打印 `[subagent] Warning: 路径: 消息` [@ref-letta-code-agents-discover]。
- 不可调用的常见原因：名称不合法（大写、下划线、数字开头）、非空正文缺少 `description`、无正文覆盖条目找不到基底、占用了保留名（`codex`、`claude-code` 等）、或名字为 `memory`。这些都会在解析阶段被拒绝或跳过 [@ref-letta-code-agents-parse]。
- 是否出现在模型可选集合：用 `getModelFacingSubagentDescriptors` 的输出来判断；被 `MODEL_HIDDEN_SUBAGENT_NAMES` 隐藏的内置角色不会出现在 Agent 工具描述中 [@ref-letta-code-agents-descriptors]。
- 覆盖是否生效：项目条目与全局条目同名时项目优先；文档也说明项目覆盖全局、自定义覆盖内置 [@ref-letta-code-docs-subagents-override]。
- 删除或修改后：配置有进程内缓存，缓存键包含工作目录与 local tags；改变工作目录或重启进程最可靠，源码没有提供热重载命令 [@ref-letta-code-agents-discover]。

委派失败（权限、并发、深度）会以工具错误文本返回给主智能体；固定来源没有独立的 `agents doctor` 命令，也没有 `/subagents` 命令的实现证据（文档提到该入口，但仓库命令注册表中未核对到对应实现）。因此 `agents.diagnostics` 记为 `partial`。
