---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-custom_agents-v1
harness_id: mimo-code
topic: custom_agents
title: "MiMo Code CLI 的自定义 Agent：定义、角色、调用、覆盖与限制"
sections:
  - section_id: agents-entry
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-md, ref-mimo-code-config-load-dirs]
  - section_id: agents-format
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-md]
  - section_id: agents-roles
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-builtin, ref-mimo-code-agents-plan, ref-mimo-code-agents-memory-gate, ref-mimo-code-agents-spawnable]
  - section_id: agents-invocation
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-spawnable, ref-mimo-code-agents-actor-params, ref-mimo-code-agents-actor-desc]
  - section_id: agents-overrides
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-runtime, ref-mimo-code-agents-merge]
  - section_id: agents-limits
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-actor-desc]
  - section_id: agents-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-agents-debug, ref-mimo-code-config-debug]
questions:
  - question_id: agents.entry
    answers:
      - surface_ids: [cli]
        section_id: agents-entry
        status: answered
        source_refs: [ref-mimo-code-agents-md, ref-mimo-code-config-load-dirs]
  - question_id: agents.format
    answers:
      - surface_ids: [cli]
        section_id: agents-format
        status: answered
        source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-md]
  - question_id: agents.roles
    answers:
      - surface_ids: [cli]
        section_id: agents-roles
        status: answered
        source_refs: [ref-mimo-code-agents-builtin, ref-mimo-code-agents-memory-gate]
  - question_id: agents.invocation
    answers:
      - surface_ids: [cli]
        section_id: agents-invocation
        status: answered
        source_refs: [ref-mimo-code-agents-spawnable, ref-mimo-code-agents-actor-params, ref-mimo-code-agents-actor-desc]
  - question_id: agents.overrides
    answers:
      - surface_ids: [cli]
        section_id: agents-overrides
        status: answered
        source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-runtime, ref-mimo-code-agents-merge]
  - question_id: agents.limits
    answers:
      - surface_ids: [cli]
        section_id: agents-limits
        status: partial
        source_refs: [ref-mimo-code-agents-schema, ref-mimo-code-agents-actor-desc]
  - question_id: agents.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: agents-diagnostics
        status: answered
        source_refs: [ref-mimo-code-agents-debug]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/agent/agent.ts`、`packages/cli/src/config/agent.ts`、`packages/cli/src/tool/actor.ts` 与 `packages/cli/src/plugin/`。MiMoCode 在 OpenCode 的 agent 模型上增加了 `general`、`explore`、`max`、`checkpoint-writer` 等原生角色和 actor 子代理系统。源码级结论不声明与某个 npm 发布版本一一对应。

## 定义入口与来源 {#agents-entry}

自定义 agent 有两个入口，都落在配置目录作用域内：

1. **Markdown 文件**：配置目录下的 `agent/` 或 `agents/` 中的任意 `.md` 文件，支持嵌套目录与点文件。名字由路径相对 `agent/`、`agents/` 的剩余部分生成；例如 `agent/reviewer.md` 得到 `reviewer`，`agents/team/reviewer.md` 得到 `team/reviewer` [@ref-mimo-code-agents-md]。
2. **配置对象**：`mimocode.json(c)` 的 `agent` 映射，键即名字；同名对象会覆盖或补足 Markdown 定义的字段。`mode`/`modes` 目录下的旧式文件也会加载并强制为 primary [@ref-mimo-code-config-load-dirs]。

配置目录的集合由全局 config、项目 `.mimocode`、用户 `~/.mimocode`、`MIMOCODE_CONFIG_DIR` 共同决定；项目层可被 `MIMOCODE_DISABLE_PROJECT_CONFIG` 关闭。插件没有注册 agent 的入口：插件 API 的 `Hooks` 只有 tools、auth、provider 和生命周期回调，因此“插件来源”在本固定提交中不存在 [@ref-mimo-code-config-load-dirs]。

```markdown
依据 config/agent.ts 的 {agent,agents}/**/*.md 扫描与字段解析；.mimocode/agents/reviewer.md
---
description: Review diffs and report blocking issues
model: deepseek/deepseek-chat
mode: subagent
tool_allowlist: [read, grep, glob, bash]
permission:
  edit: deny
---
You are a strict code reviewer. Read the diff, run targeted checks, and report only blocking issues.
```

## 定义格式与字段 {#agents-format}

Markdown 正文经 `trim()` 后成为 `prompt`，frontmatter 其余键进入字段解析；文件名（相对路径去扩展名）成为 `name`，可被 frontmatter 的 `name` 覆盖。字段集合 [@ref-mimo-code-agents-schema]：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `model` | 字符串 | `provider/model` 字面值，或 `ultra`/`standard`/`lite` 等模型组名；不含 `/` 时按组在 spawn 时解析 |
| `variant` | 字符串 | 仅在该 agent 使用自己配置的模型时生效的变体 |
| `temperature` / `top_p` | 数字 | 请求参数 |
| `prompt` | 字符串 | 系统提示词；Markdown 文件由正文填充 |
| `description` | 字符串 | 何时使用该 agent；供主代理选择与 UI 展示 |
| `mode` | `subagent` / `primary` / `all` | 角色；默认新建对象为 `all`，旧式 mode 文件强制 `primary` |
| `hidden` | 布尔 | 仅对 subagent 生效，隐藏后不能从 @ 补全或 actor 列表选择 |
| `color` | 十六进制或主题色 | UI 标识 |
| `steps` / `maxSteps` | 正整数 | 单次运行的 agentic 迭代上限；`maxSteps` 是弃用别名 |
| `tool_allowlist` | 字符串数组 | 若设置，只允许这些工具 ID |
| `permission` | 权限规则对象 | 工具/路径审批；新字段，替代弃用的 `tools` |
| `disable` | 布尔 | 为 true 时从注册表删除同名 agent |
| `options` | 任意对象 | 请求级附加选项；未知键在归一化时被收进 `options` |

归一化会做三件事：把未知但存在的键收进 `options`；把弃用的 `tools: {name: boolean}` 映射为 `permission`（`write`/`edit`/`patch`/`multiedit` 合并到 `permission.edit`，`task` 映射到 `permission.actor`）；把 `steps ?? maxSteps` 合并为 `steps`。字段解析失败会抛 `InvalidError`，整个文件不生效；frontmatter 语法错误则记录会话错误并跳过该文件 [@ref-mimo-code-agents-md]。

## 主代理、子代理与系统角色 {#agents-roles}

内置 agent 与用户 agent 共享同一注册表：

| Agent | 模式 | 原生 | 说明 |
| --- | --- | --- | --- |
| `build` | primary | 是 | 默认；全工具权限，用户配置可覆盖 |
| `plan` | primary | 是 | 禁写；只有 `.mimocode/plans/*.md` 与数据目录 plans 可写，且这条硬规则不可被用户权限放宽 |
| `max` | primary | 是 | 仅在 `experimental.maxMode` 配置时注册；并行候选推理 |
| `general` | subagent | 是 | 全能力通用子代理，继承父级工具面 |
| `explore` | subagent | 是 | 只读探索；grep/glob/list/bash/read 等白名单 |
| `title` / `summary` / `compaction` | subagent | 是 | 隐藏的系统代理，负责标题、摘要与压缩 |
| `checkpoint-writer` / `dream` / `distill` | subagent | 是 | 仅在 `MIMOCODE_ENABLE_MEMORY=1` 时注册，隐藏且由运行时生成 |

`build` 的默认权限是 `"*": "allow"`，但 `doom_loop` 与外部目录默认 `ask`，`plan_exit` 在 build 中为 allow，在 plan 中为 deny；用户 `permission` 随后合并 [@ref-mimo-code-agents-builtin]。plan 的 `hardPermission` 在运行期被重新追加，任何用户 allow 都不能放开非计划文件的写入 [@ref-mimo-code-agents-plan]。三个记忆相关 agent 在未启用 memory 时被直接删除，用户不能通过配置重新创建同名但不同实现的系统角色（同名配置会补足已存在的原生对象） [@ref-mimo-code-agents-memory-gate]。

用户配置的 `mode: "all"` 表示既可当主代理也可作为 subagent；`subagent` 且未 `hidden` 的才进入 actor 的可启动列表 [@ref-mimo-code-agents-spawnable]。原生与扩展的区别只体现在 `native` 标志和是否带系统提示词，调用机制没有分叉。

## 调用：显式切换与自动委派 {#agents-invocation}

- **主代理切换**：TUI 用 Tab 在 primary agent 间切换；`build` 与 `plan` 可随时切换，其他自定义/special 模式在发送首条消息后锁定（README 的 Core Features 描述）。
- **模型自动委派**：主代理通过 `actor` 工具的 `spawn` / `run` 操作启动 subagent。`spawn` 立即返回 actor_id 并在后台运行，`run` 阻塞等待结果（适合下一步决策所需的小查询）；两者都要求 `subagent_type` 属于当前可启动列表 [@ref-mimo-code-agents-actor-params]。可启动列表 = `mode === "subagent" && !hidden`；`@` 提及的 agent 可绕过 `experimental.enable_actor_tool === false` 的限制 [@ref-mimo-code-agents-spawnable]。
- **用户显式调用**：在消息中 @ 一个 agent 会让 actor 工具在参数枚举中暴露它；TUI 的 agent 选择器只列非隐藏代理。斜杠命令也可带 `agent` 字段，把该命令变成对应 agent 的子任务。
- **工具描述**：actor 工具的系统提示词要求主代理给子代理自包含的目标、发现与约束，默认用 `spawn` 并行，只有需要立即结果时才 `run`；子代理默认看不到父对话，必须由父代理写清任务 [@ref-mimo-code-agents-actor-desc]。

委派权限：调用前 `ctx.ask({ permission: "actor", patterns: [subagent_type] })`，除非该 agent 被显式提及且调用方带 bypass；子代理自身不能再启动普通 subagent（`actor` 的 send 只能发给 main 或同会话其他子代理）。

## 模型、工具、权限与继承 {#agents-overrides}

每个 agent 可独立指定（字段定义见配置 schema）[@ref-mimo-code-agents-schema]：

- `model`：字面 `provider/model` 直接解析；无 `/` 的名字按模型组解析，spawn 时以父模型 provider 为上下文。`variant` 只在该 agent 使用自己的模型时保留；否则继承父回合的 variant，且只在新模型也提供同级变体时沿用。
- `tool_allowlist`：设置后工具注册表只保留名单内工具（另有 `invalid`、`mcp_tool_search` 等必要入口例外）。
- `permission`：与全局用户权限、会话级权限合并，最后重新追加 `hardPermission`；因此 agent 自带的不可放宽规则永远胜出 [@ref-mimo-code-agents-runtime]。
- `options`：原样进入请求选项；未知字段被归一化收进这里，不会丢失。

用户配置合并规则是“逐字段覆盖 + 权限合并”：若同名 agent 已存在（如 `build`），只覆盖显式提供的字段；若不存在则新建 `mode: "all"`、`native: false` 的对象，权限默认 `defaults + user`。`disable: true` 删除同名 agent，包括内置的 plan/build（`build` 删除后默认代理会回落到排序后的第一个可用主代理；若 `default_agent` 指向不存在或 subagent 会直接报错） [@ref-mimo-code-agents-merge]。模型继承：未配置 `model` 的 agent 在运行时使用父回合模型；配置了 `modelRef` 的组名在 spawn 时解析。工具继承：未设置 `tool_allowlist` 时继承父级可用工具面（`general` 即此模式），设置后只保留白名单。

## 限制：并发、嵌套、时长与上下文 {#agents-limits}

- **迭代**：`steps` 限制单个 agent 运行的 agentic 迭代数；超过后强制文本回复。它不限制子代理数量。
- **并发**：`spawn` 可在同一会话内并行启动多个 actor；`run` 阻塞当前步骤等待结果。源码没有全局并发上限，实际受模型/进程资源与主代理调度约束。
- **嵌套**：普通 subagent 只能 `send` 给 main 或同会话其他子代理，不能自行 `spawn` 新的普通 subagent；系统代理（checkpoint-writer/dream/distill）不可交互，也不能接收外部消息。peer 模式是另一种长生命周期 actor，不在普通委派链内 [@ref-mimo-code-agents-actor-desc]。
- **时长**：自动等待最多 10 分钟；`run` 的 `timeout_ms` 可自定义。用户输入会中断等待但不取消执行，被中断的 `run` 结果通过通知返回。没有“运行时长上限”配置；actor 可一直后台运行直到完成或被取消。
- **上下文**：subagent 默认不继承父对话（`context: "none"`），只收到 spawn 时给出的任务文本；部分系统/后台 actor 使用 fork 前缀以复用父级 prompt cache。`hidden` 只影响可发现性，不改变上下文。
- 源码未暴露“递归深度”或“每会话 actor 总数”的显式上限，因此本节将 `agents.limits` 标为 partial：迭代、等待、嵌套与上下文有源码证据，并发/总时长的硬边界没有 [@ref-mimo-code-agents-schema]。

## 诊断 {#agents-diagnostics}

- `mimo debug agent 名称`：输出该 agent 的完整 `Info`（含 model、mode、native、permission、prompt、steps、toolAllowlist）以及解析后的工具可用表；`--tool 工具ID --params 'JSON 字面量'` 还能在隔离会话中直接执行该工具并打印结果，用于定位“工具被权限禁用”与参数错误 [@ref-mimo-code-agents-debug]。
- `mimo debug config`：查看合并后的 `agent` 映射，确认 Markdown 文件是否被发现、字段覆盖顺序是否符合预期 [@ref-mimo-code-config-debug]。
- 运行时错误：未知 agent 名会在 actor 工具报 `Unknown agent type` 并列出可启动类型；权限拒绝走标准 `Permission.DeniedError`；frontmatter/字段解析错误在启动时发布 `Session.Event.Error` 并记录 `failed to load agent`。

固定来源没有独立的 `agent list --json` 健康检查或遥测面板；`debug agent` 与 `debug config` 是仅有的结构化入口。
