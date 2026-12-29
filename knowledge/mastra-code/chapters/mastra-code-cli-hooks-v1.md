---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-hooks-v1
harness_id: mastra-code
topic: hooks
title: "Mastra Code 的 Hooks：14 个事件、hooks.json、stdin/stdout 协议、顺序与诊断"
sections:
  - section_id: hooks-events
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-events, ref-mastra-code-hooks-notification, ref-mastra-code-hooks-permission, ref-mastra-code-hooks-stdin-session, ref-mastra-code-doc-hook-events]
  - section_id: hooks-entry
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-def, ref-mastra-code-hooks-config, ref-mastra-code-hooks-matcher, ref-mastra-code-doc-hooks, ref-mastra-code-doc-hook-locations]
  - section_id: hooks-input
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-payload, ref-mastra-code-hooks-exec, ref-mastra-code-hooks-stdin-session, ref-mastra-code-doc-hook-io]
  - section_id: hooks-output
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-run, ref-mastra-code-hooks-exec, ref-mastra-code-doc-hook-io, ref-mastra-code-hooks-wiring]
  - section_id: hooks-order
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-merge, ref-mastra-code-hooks-run, ref-mastra-code-hooks-manager]
  - section_id: hooks-conditions
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-config, ref-mastra-code-hooks-trust, ref-mastra-code-doc-workspace-trust]
  - section_id: hooks-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-hooks-command, ref-mastra-code-hooks-manager, ref-mastra-code-hooks-run, ref-mastra-code-doc-hook-locations]
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hooks-events
        status: answered
        source_refs: [ref-mastra-code-hooks-events, ref-mastra-code-hooks-notification, ref-mastra-code-hooks-permission, ref-mastra-code-doc-hook-events]
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hooks-entry
        status: answered
        source_refs: [ref-mastra-code-hooks-def, ref-mastra-code-hooks-config, ref-mastra-code-hooks-matcher, ref-mastra-code-doc-hook-locations]
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hooks-input
        status: partial
        source_refs: [ref-mastra-code-hooks-payload, ref-mastra-code-hooks-exec, ref-mastra-code-hooks-stdin-session, ref-mastra-code-doc-hook-io]
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hooks-output
        status: conflict
        source_refs: [ref-mastra-code-hooks-run, ref-mastra-code-hooks-exec, ref-mastra-code-doc-hook-io]
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hooks-order
        status: answered
        source_refs: [ref-mastra-code-hooks-merge, ref-mastra-code-hooks-run, ref-mastra-code-hooks-manager]
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hooks-conditions
        status: partial
        source_refs: [ref-mastra-code-hooks-config, ref-mastra-code-hooks-trust, ref-mastra-code-doc-workspace-trust]
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hooks-diagnostics
        status: partial
        source_refs: [ref-mastra-code-hooks-command, ref-mastra-code-hooks-manager, ref-mastra-code-hooks-run]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/hooks/`、`mastracode/tui/src/tui/commands/hooks.ts` 与 code.mastra.ai 文档。未映射到 npm 版本；“同名插件事件”的结论来自同一提交的插件 API。

## 第一方事件与触发时点 {#hooks-events}

Hook 事件共 14 个，分阻塞与非阻塞两类：[@ref-mastra-code-hooks-events]

| 事件 | 触发时点 | 能否阻断 |
| --- | --- | --- |
| `PreToolUse` | agent 工具包装器执行工具前 | 是 |
| `PostToolUse` | 工具完成后（含失败） | 否 |
| `Stop` | 一次回答结束（complete/aborted/error） | 是 |
| `UserPromptSubmit` | 非命令输入发送给 agent 前 | 是 |
| `SessionStart` | 会话开始，以及之后绑定到不同线程时 | 否 |
| `SessionEnd` | 会话结束 | 否 |
| `Notification` | TUI 发出通知时 | 否 |
| `AgentStart` | 一次 agent run 开始 | 否 |
| `AgentEnd` | run 结束（含 suspended） | 否 |
| `PermissionRequest` | 工具审批、沙箱访问、计划批准或 ask_user 问题等待用户时 | 否 |
| `PermissionResult` | 用户批准/拒绝/回答/关闭权限门时 | 否 |
| `Interrupt` | run 被用户、目标评审或进程信号中止 | 否 |
| `SubagentStart` | 子代理开始委派任务 | 否 |
| `SubagentEnd` | 子代理完成委派任务 | 否 |

`SessionStart` 的 `source` 为 `startup` 或 `thread_change`；工作区是 git worktree 时，会话事件额外带 `worktree_path`、`branch`、`main_repo_path`。`Notification` 的 reason 覆盖 `agent_done`、`ask_question`、`tool_approval`、`plan_approval`、`sandbox_access`，且 `agent_done` 只在 complete 或正常结束时发出。[@ref-mastra-code-hooks-notification] [@ref-mastra-code-hooks-permission] [@ref-mastra-code-hooks-stdin-session]

**同名插件事件是否存在？** 插件的公开 API 只有工具、输入/输出处理器、信号提供者、指令、配置 schema，以及技能/命令目录，没有 hook 注册字段。因此插件不能以自己的事件监听器冒充这些 hook 事件；若插件想观察运行，需通过处理器或信号通道实现。这一结论来自插件类型定义，而非官方声明。[@ref-mastra-code-hooks-events]

文档的事件表与源码集合一致，并额外解释哪些事件由工具包装器发出、哪些由 TUI 生命周期分发器发出。[@ref-mastra-code-doc-hook-events]

## 配置位置、字段与 matcher {#hooks-entry}

Hook 配置是两个 JSON 文件：全局 `~/.mastracode/hooks.json` 与项目 `.mastracode/hooks.json`。全局先运行，项目追加；项目文件只在工作区受信任时加载。会话恰好从 home 目录启动时，两个路径指向同一文件，源码会跳过第二次加载以避免重复执行。[@ref-mastra-code-hooks-config]

条目字段：[@ref-mastra-code-hooks-def]

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `type` | 是 | 当前只接受 `command`；其他类型整条被过滤 |
| `command` | 是 | 通过 shell 执行的命令字符串 |
| `matcher` | 否 | 仅 `tool_name`，作为正则匹配 `PreToolUse`/`PostToolUse` 的工具名 |
| `timeout` | 否 | 毫秒，默认 10000；超时后 SIGKILL |
| `description` | 否 | `/hooks` 显示用 |

matcher 用 `new RegExp(...).test(tool_name)`，构造失败视为不匹配；没有 matcher 的 hook 对所有调用生效。没有看到针对 `Stop`/`UserPromptSubmit` 的 matcher 字段，这些事件忽略工具名上下文。[@ref-mastra-code-hooks-matcher]

最小完整配置（来源文档格式，命令为占位脚本）：[@ref-mastra-code-doc-hooks]

```json
{
  "PreToolUse": [
    {
      "type": "command",
      "command": "node scripts/validate-tool.js",
      "matcher": { "tool_name": "execute_command" },
      "timeout": 5000,
      "description": "Validate shell commands before execution"
    }
  ],
  "PostToolUse": [
    { "type": "command", "command": "node scripts/log-tool.js" }
  ]
}
```

文件优先级与全局/项目顺序见文档表。[@ref-mastra-code-doc-hook-locations]

## 回调输入、环境与敏感内容 {#hooks-input}

每个 hook 进程从 stdin 收到一个 JSON 对象。公共字段是 `session_id`、`cwd`、`hook_event_name`，运行中事件再加 `run_id`；工具事件再加 `tool_name`、`tool_input`，`PostToolUse` 还有 `tool_output`/`tool_error`；`UserPromptSubmit` 带 `user_message`；`Stop` 带 `assistant_message` 与 `stop_reason`。[@ref-mastra-code-hooks-payload]

工作目录设为 payload 的 `cwd`；环境变量继承父进程并额外设置 `MASTRA_HOOK_EVENT`。命令通过 `/bin/sh -c` 执行（Windows 为 `cmd /c`）。[@ref-mastra-code-hooks-exec]

`session_id` 在会话尚未绑定线程时是占位值 `session-init`；绑定后是线程 ID，并在换线程时以 `thread_change` 的 `SessionStart` 重新通知。[@ref-mastra-code-hooks-stdin-session]

文档补充了权限事件的具体字段：`permission_kind` 为 `tool_approval`/`sandbox_access`/`plan_approval`/`ask_question`，`PermissionResult` 带 `decision`（approved/declined/dismissed/auto_approved/auto_declined/answered）。这些字段与类型定义一致。[@ref-mastra-code-doc-hook-io]

**敏感内容**：`tool_input` 与 `user_message` 原样传入，源码没有脱敏步骤；只有子进程继承的环境变量与主机相同。因此 hook 必须自己避免把凭据写进日志，文档也没有给出脱敏约定。这一题记为 partial。

## 输出、退出码与阻断语义 {#hooks-output}

源码中的判定只有一种：阻塞事件里，hook 进程 **退出码 2** 即阻断，原因取 stdout 的 `reason`、否则取 stderr、否则用描述/命令兜底；其他非零退出码只产生 warning。stdout 必须是合法 JSON 才会被解析为 `{decision, reason, additionalContext}`，其中 `additionalContext` 会累积并回传给调用方。[@ref-mastra-code-hooks-run] [@ref-mastra-code-hooks-exec]

调用方（工具包装器）在 `beforeToolCall` 看到 `allowed: false` 时返回错误结果并阻止工具执行；工具完成后调用 `PostToolUse`，其失败被吞掉，不影响工具结果。[@ref-mastra-code-hooks-wiring]

**冲突点**：官方文档说“对阻塞事件，hook 可以在 stdout 返回 `{"decision": "block", "reason": "..."}`”，而执行的判定并不读取 `decision`，只看退出码 2。若按文档只返回 JSON 而不设退出码 2，源码路径不会阻断。两者定位分别是文档 Hook I/O protocol 与 `runHooksForEvent`；读者应同时满足两者（退出码 2 + JSON reason）或在同一版本上实测。此题为 conflict。[@ref-mastra-code-doc-hook-io] [@ref-mastra-code-hooks-run]

## 顺序、并发、超时与失败 {#hooks-order}

同一事件的所有适用 hook 按数组顺序**串行**执行：先全局数组，再项目数组（合并时直接拼接）。一旦某个阻塞 hook 退出码 2，立即返回阻断，后续 hook 不再运行；非阻塞事件即使有非零退出码也继续执行余下 hook 并累积 warning。[@ref-mastra-code-hooks-merge] [@ref-mastra-code-hooks-run]

超时默认 10 秒，超时记 warning 并继续后续 hook；子进程被 SIGKILL。hook 读不到 stdin 导致的 EPIPE 被吸收，不影响宿主。重复触发方面：`SessionStart` 串行排队，其他事件等待其完成，保证同一线程的事件不会越过会话开始；换线程会再次触发 `SessionStart` 而不是重复启动事件。[@ref-mastra-code-hooks-manager] [@ref-mastra-code-hooks-run]

没有并发执行或“同一 hook 去重”机制；避免副作用需要 hook 自己幂等。

## 生效条件：信任、禁用与运行环境 {#hooks-conditions}

- **工作区信任**：项目 `.mastracode/hooks.json` 只在 `trustWorkspace` 为 true 时加载；未信任时全局 hook 仍生效。TUI 首次遇到含 hook 的文件夹会询问；`--trust-workspace`（headless）或 SDK `trustWorkspace: true` 可放行。[@ref-mastra-code-hooks-config] [@ref-mastra-code-hooks-trust] [@ref-mastra-code-doc-workspace-trust]
- **禁用**：SDK 的 `disableHooks: true` 使 `HookManager` 根本不被构造；没有找到对应环境变量开关。CLI 的 `MASTRACODE_DISABLE_MCP` 只影响 MCP。[@ref-mastra-code-hooks-trust]
- **home 目录特例**：项目根等于 home 时，项目 hook 文件与全局文件相同，源码跳过以避免重复。[@ref-mastra-code-hooks-config]
- **沙箱**：没有发现 hook 在沙箱内执行的路径；hook 在宿主以当前用户权限运行，因此信任提示的意义是“允许执行任意命令”。权限规则不会阻止 hook 本身。

## 诊断与配置生效 {#hooks-diagnostics}

- `/hooks` 列出两个配置文件路径，以及每个事件已注册的 hook（命令、matcher、描述）；没有配置时打印示例并给出路径。[@ref-mastra-code-hooks-command]
- `/hooks reload` 重新读取磁盘配置（`reload()` 重建 `HooksConfig`），是修改后立即生效的官方入口；不重载时配置在启动时读取，之后不会自动监视文件。[@ref-mastra-code-hooks-manager]
- 失败可见性：超时与非零退出码被收集为 `HookEventResult.warnings`，阻断原因进入工具错误文本；源码没有逐 hook 的 trace/span，也没有把 warnings 写入持久日志的路径，因此“hook 跑了但输出丢失”难以从会话历史回看。[@ref-mastra-code-hooks-run]
- 配置不生效时的排查顺序：文件是否存在、是否因未信任被跳过、事件名是否在 14 个合法值内、条目是否满足 `type: command` 与字符串 `command`（否则静默过滤）、matcher 是否匹配工具名。[@ref-mastra-code-hooks-command] [@ref-mastra-code-doc-hook-locations]

缺口：没有 JSON Schema 或 `hooks validate` 命令；无效 JSON 会被 `loadSingleConfig` 静默吞掉并返回空配置，这也是常见“配置写了但没有任何 hook”的原因（源码行为）。
