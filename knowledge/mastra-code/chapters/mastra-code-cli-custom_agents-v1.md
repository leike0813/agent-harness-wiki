---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-custom_agents-v1
harness_id: mastra-code
topic: custom_agents
title: "Mastra Code 的自定义 Agent：subagents 定义、内置角色、委派与限制"
sections:
  - section_id: agents-entry
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-subagents-index, ref-mastra-code-agents-tui, ref-mastra-code-doc-custom-subagents, ref-mastra-code-doc-custom-modes, ref-mastra-code-agents-mode-build]
  - section_id: agents-format
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-explore, ref-mastra-code-agents-execute, ref-mastra-code-agents-tool, ref-mastra-code-doc-custom-subagents]
  - section_id: agents-roles
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-subagents-index, ref-mastra-code-agents-tool, ref-mastra-code-agents-mode-build, ref-mastra-code-agents-mode-plan, ref-mastra-code-agents-mode-explore, ref-mastra-code-doc-custom-modes, ref-mastra-code-doc-modes-subagents]
  - section_id: agents-invocation
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-tool, ref-mastra-code-agents-fork, ref-mastra-code-agents-tui, ref-mastra-code-doc-custom-subagents]
  - section_id: agents-overrides
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-state-subagent, ref-mastra-code-agents-tui-set, ref-mastra-code-agents-mode-plan]
  - section_id: agents-limits
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-nesting, ref-mastra-code-agents-fork, ref-mastra-code-agents-tool, ref-mastra-code-agents-execute]
  - section_id: agents-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-tui, ref-mastra-code-agents-tui-set, ref-mastra-code-agents-tool, ref-mastra-code-agents-fork]
  - section_id: agents-modes-fields
    surface_ids: [cli]
    source_refs: [ref-mastra-code-agents-mode-build, ref-mastra-code-agents-mode-plan, ref-mastra-code-doc-custom-modes]
questions:
  - question_id: agents.entry
    answers:
      - surface_ids: [cli]
        section_id: agents-entry
        status: answered
        source_refs: [ref-mastra-code-agents-subagents-index, ref-mastra-code-agents-tui, ref-mastra-code-doc-custom-subagents]
  - question_id: agents.format
    answers:
      - surface_ids: [cli]
        section_id: agents-format
        status: answered
        source_refs: [ref-mastra-code-agents-explore, ref-mastra-code-agents-execute, ref-mastra-code-agents-tool, ref-mastra-code-doc-custom-subagents]
  - question_id: agents.roles
    answers:
      - surface_ids: [cli]
        section_id: agents-roles
        status: partial
        source_refs: [ref-mastra-code-agents-subagents-index, ref-mastra-code-agents-mode-build, ref-mastra-code-doc-custom-modes, ref-mastra-code-doc-modes-subagents]
  - question_id: agents.invocation
    answers:
      - surface_ids: [cli]
        section_id: agents-invocation
        status: answered
        source_refs: [ref-mastra-code-agents-tool, ref-mastra-code-agents-fork, ref-mastra-code-doc-custom-subagents]
  - question_id: agents.overrides
    answers:
      - surface_ids: [cli]
        section_id: agents-overrides
        status: partial
        source_refs: [ref-mastra-code-agents-state-subagent, ref-mastra-code-agents-tui-set, ref-mastra-code-agents-mode-plan]
  - question_id: agents.limits
    answers:
      - surface_ids: [cli]
        section_id: agents-limits
        status: partial
        source_refs: [ref-mastra-code-agents-nesting, ref-mastra-code-agents-fork, ref-mastra-code-agents-tool]
  - question_id: agents.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: agents-diagnostics
        status: partial
        source_refs: [ref-mastra-code-agents-tui, ref-mastra-code-agents-tui-set, ref-mastra-code-agents-tool, ref-mastra-code-agents-fork]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/agents/` 与 `packages/core/src/agent-controller/`，以及 code.mastra.ai 文档。未映射到 npm 版本。

## 自定义 Agent 定义在哪里 {#agents-entry}

Mastra Code **没有**文件形式的 agent 定义目录。自定义 subagent 只能通过 SDK 的 `subagents` 数组注册；默认不注册任何 subagent，要保留内置的 Explore/Plan/Execute 必须显式展开 `builtinSubagents`。TUI 的 `/subagents` 命令只管理已注册类型的模型，不创建新类型。[@ref-mastra-code-agents-subagents-index] [@ref-mastra-code-agents-tui] [@ref-mastra-code-doc-custom-subagents]

这带来两个读者后果：仓库里放一个 agent 的 Markdown/YAML 文件不会被发现；插件也不能新增 subagent 类型（插件贡献面只有工具、处理器、信号提供者、指令与技能/命令目录）。原生实现与扩展实现的区分因此是：主 agent 与内置三种 subagent 由 SDK 原生注册，插件侧没有 agent 注册入口。[@ref-mastra-code-doc-custom-modes]

模式（Build/Plan/Explore）也不是“另一个 agent”：它们是同一后端 agent 的模式配置，源码注释明确“All modes share the backing agent”。[@ref-mastra-code-agents-mode-build]

## 定义字段与解析 {#agents-format}

内置定义的形状是 `AgentControllerSubagent` 对象。从三个内置实现可见第一方字段：`id`、`name`、`description`、`instructions`、`allowedWorkspaceTools`；`Execute` 还声明了读写与执行工具的完整白名单。[@ref-mastra-code-agents-explore] [@ref-mastra-code-agents-execute]

| 字段 | 作用 | 依据 |
| --- | --- | --- |
| `id` | `subagent` 工具的 `agentType` 枚举值 | 内置定义与工具 schema |
| `name` | 界面显示名 | 内置定义与文档示例 |
| `description` | 工具描述中列出的适用场景，模型据此选择 | 内置定义与工具描述拼装 |
| `instructions` | 子代理的系统指令（非 fork 路径生效） | 内置定义 |
| `allowedWorkspaceTools` | 约束子代理可用工具集 | Explore/Execute 定义 |
| `forked` | 默认是否克隆父线程运行 | 工具实现读取 `definition.forked` |
| `defaultModelId` | 未指定模型时的默认模型 | 文档示例 |
| `stopWhen` / `prepareStep` | 流式运行控制 | 工具实现的类型引用 |

名称、描述与指令没有文件解析步骤：对象直接进入注册表，`subagent` 工具用 `id` 生成枚举并在描述中拼接每个类型的 `id`、`name`、`description`。非法对象（缺失 `id` 或重复 `id`）没有专门的校验代码，错误会在工具构造或调用时暴露。[@ref-mastra-code-agents-tool]

文档示例的最小定义（TypeScript，来源文档，示例未运行）：[@ref-mastra-code-doc-custom-subagents]

```ts
const { controller } = await createMastraCode({
  subagents: [
    ...builtinSubagents,
    {
      id: 'test-writer',
      name: 'Test Writer',
      description: 'Write tests for the specified module',
      instructions: 'You are a test-writing specialist. Generate comprehensive tests for the given module.',
    },
  ],
});
```

## 主代理、子代理与特殊角色 {#agents-roles}

角色关系：

- **主代理**：Build/Plan/Explore 三个模式共享同一个 agent 与工具环境；模式差异体现在 `instructions`、`availableTools`、`defaultModelId` 与 `transitionsTo`。Build 默认模式，Plan 只读并只能写计划文件，Explore 只读探索。[@ref-mastra-code-agents-mode-build] [@ref-mastra-code-agents-mode-plan] [@ref-mastra-code-agents-mode-explore]
- **子代理**：只在通过 `subagent` 工具委派时存在，拥有独立上下文；非 fork 路径看不到父对话，使用自己的 instructions 与受限工具集。[@ref-mastra-code-agents-tool]
- **目标评审（goal judge）**：另一个独立角色，只使用只读工具子集；本次来源未展开其定义，属于跨主题边界。

内置三种子代理分别是只读探索、只读计划、可写执行；它们不是默认注册，需显式传入。文档同样说明“Mastra Code registers no subagents by default”。[@ref-mastra-code-agents-subagents-index] [@ref-mastra-code-doc-modes-subagents]

原生与扩展的界限：模式可由宿主以 `modes` 数组替换，子代理可由宿主以 `subagents` 数组替换；二者都是代码级入口。插件没有对应的注册字段，所以“插件提供的 agent 实现”在当前源码中不存在。[@ref-mastra-code-doc-custom-modes]

## 调用与委派规则 {#agents-invocation}

用户不能直接对某个 subagent 发消息；入口是主代理的 `subagent` 工具。工具 schema 要求 `agentType` 属于已注册 id 枚举、`task` 为自包含描述，可选 `modelId` 与 `forked`。`modelId` 在 fork 时被忽略（fork 使用父代理模型）。[@ref-mastra-code-agents-tool]

自动委派的时机由模型决定：工具描述建议“需要并行调查”或“任务自包含、可委派”时使用；没有基于关键词或模式的强制委派规则。`/subagents` 只列出内置三种类型并设置模型，不触发运行。[@ref-mastra-code-agents-tui]

fork 语义：`forked: true` 复用父代理的指令与工具，并克隆父线程作为运行上下文，以保持提示缓存；默认非 fork。fork 需要配置 memory 与父线程，否则工具返回明确错误。文档示例只展示普通（非 fork）子代理。[@ref-mastra-code-agents-fork] [@ref-mastra-code-doc-custom-subagents]

## 模型、工具与继承 {#agents-overrides}

可指定/覆盖的项：

| 项 | 机制 | 作用域 |
| --- | --- | --- |
| 子代理模型 | `session.subagents.model.set({ modelId, agentType })`；TUI 可选 Thread default 或 Global default，全局写入 `settings.json` 的 `subagentModels[agentType]` | 线程 / 全局 |
| 子代理默认模型 | 定义对象上的 `defaultModelId` | 定义级 |
| 模式默认模型 | 模式对象的 `defaultModelId`；模型包（pack）覆盖按模式解析 | 线程 / 全局 pack |
| 工具集 | `allowedWorkspaceTools` 限定非 fork 子代理可用工作区工具 | 定义级 |
| fork 继承 | fork 路径忽略定义中的 instructions/tools/model，改用父代理 | 调用级 |

`/subagents` 的选择结果既写线程状态也写全局设置，因此同名类型可以有线程默认与全局默认两层。[@ref-mastra-code-agents-state-subagent] [@ref-mastra-code-agents-tui-set]

未发现的能力：为单个 subagent 指定 provider、独立权限策略、沙箱或 `yolo` 覆盖；这些仍由会话级权限与父级设置决定。Plan 模式通过 `availableTools` 而不是权限规则限制写操作。[@ref-mastra-code-agents-mode-plan]

## 并发、嵌套与上下文边界 {#agents-limits}

- **嵌套**：fork 子代理在提示中被明确告知不得再调用 `subagent`，工具实现也给 fork 保留一个“禁用但保留 schema”的占位，进一步调用会返回错误。非 fork 子代理的工具集来自定义，通常不含 `subagent`。因此实际是单层委派。[@ref-mastra-code-agents-nesting] [@ref-mastra-code-agents-execute]
- **并发**：工具描述鼓励“并行调查”，但源码未给出并发上限或信号量；多个 `subagent` 调用是否并行取决于模型发出的工具调用批次与运行时调度，来源中没有专门的并发控制点。
- **上下文**：非 fork 子代理拥有独立上下文，只看 `task` 文本；fork 克隆父线程，继承完整历史。fork 运行的最长步数被放宽到 1000，以容许一次恢复步骤。[@ref-mastra-code-agents-fork]
- **持续时间**：未发现超时字段；运行随父 run 的中止信号一起停止（工具接收 `abortSignal`）。[@ref-mastra-code-agents-tool]

这些结论均为源码可见部分；没有官方的并发/嵌套规格说明。

## 诊断 {#agents-diagnostics}

- `/subagents` 列出已注册类型、当前模型，并允许为线程或全局选择模型；如果没有可用模型会提示先配置模型。[@ref-mastra-code-agents-tui]
- 委派失败的可观察错误：`Unknown agent type` 会列出有效 id；fork 缺少父代理、缺少活动线程、缺少 memory 时分别给出明确文案；克隆失败会包装为 `Failed to clone parent thread for forked subagent`。[@ref-mastra-code-agents-tool] [@ref-mastra-code-agents-fork]
- 设置是否落盘：全局模型写入 `settings.json` 的 `subagentModels`；线程默认保存在线程状态，换线程后行为可能不同，这是排查“模型没变”的第一处。[@ref-mastra-code-agents-tui-set]
- 缺口：没有子代理注册表的独立查看命令，也没有“为什么没被委派”的解释性日志；只能从主代理的工具调用记录判断。

## 附：模式字段速查 {#agents-modes-fields}

模式对象的第一方字段（依据三个内置模式与文档）：[@ref-mastra-code-agents-mode-build] [@ref-mastra-code-agents-mode-plan] [@ref-mastra-code-doc-custom-modes]

| 字段 | 用途 |
| --- | --- |
| `id` | 模式标识，必填 |
| `name` | 标签 |
| `description` | 模式选择器说明 |
| `instructions` | 该模式的系统指令 |
| `defaultModelId` | 起始模型 |
| `metadata.default` | 是否为默认模式 |
| `metadata.color` | TUI 显示色 |
| `availableTools` | 该模式可见工具集 |
| `transitionsTo` | 计划批准后切换到的模式 |

把 `modes` 设为 `false` 会以单一 Build agent 运行，不提供模式切换；宿主传入的 `modes` 数组整体替换默认模式。示例与 `createMastraCode({ modes: [...] })` 的用法见文档。[@ref-mastra-code-doc-custom-modes]
