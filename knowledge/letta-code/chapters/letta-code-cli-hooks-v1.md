---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-hooks-v1
harness_id: letta-code
topic: hooks
title: Letta Code 的 Hooks：11 类事件、设置文件注册、JSON 输入与退出码语义
sections:
  - section_id: hooks-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-config-types
      - ref-letta-code-hooks-events
  - section_id: hooks-events
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-config-types
      - ref-letta-code-hooks-events
      - ref-letta-code-hooks-pretool
      - ref-letta-code-hooks-sessionstart
  - section_id: hooks-entry
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-load
      - ref-letta-code-hooks-matcher
  - section_id: hooks-input
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-env
      - ref-letta-code-hooks-input
      - ref-letta-code-hooks-timeout
  - section_id: hooks-output
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-execute
      - ref-letta-code-hooks-exit
      - ref-letta-code-hooks-parallel
      - ref-letta-code-hooks-prompt
      - ref-letta-code-hooks-timeout
      - ref-letta-code-hooks-timeout-kill
  - section_id: hooks-order
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-execute
      - ref-letta-code-hooks-load
      - ref-letta-code-hooks-merge
      - ref-letta-code-hooks-parallel
  - section_id: hooks-conditions
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-config-trust
      - ref-letta-code-hooks-config-types
      - ref-letta-code-hooks-disabled
      - ref-letta-code-hooks-load
  - section_id: hooks-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-hooks-execute
      - ref-letta-code-hooks-load
      - ref-letta-code-hooks-timeout
questions:
  - question_id: hooks.events
    answers:
      - surface_ids:
          - cli
        section_id: hooks-events
        status: answered
        source_refs:
          - ref-letta-code-hooks-events
          - ref-letta-code-hooks-pretool
          - ref-letta-code-hooks-sessionstart
  - question_id: hooks.entry
    answers:
      - surface_ids:
          - cli
        section_id: hooks-entry
        status: answered
        source_refs:
          - ref-letta-code-hooks-load
  - question_id: hooks.input
    answers:
      - surface_ids:
          - cli
        section_id: hooks-input
        status: answered
        source_refs:
          - ref-letta-code-hooks-input
          - ref-letta-code-hooks-env
  - question_id: hooks.output
    answers:
      - surface_ids:
          - cli
        section_id: hooks-output
        status: answered
        source_refs:
          - ref-letta-code-hooks-exit
          - ref-letta-code-hooks-execute
          - ref-letta-code-hooks-prompt
          - ref-letta-code-hooks-timeout
  - question_id: hooks.order
    answers:
      - surface_ids:
          - cli
        section_id: hooks-order
        status: answered
        source_refs:
          - ref-letta-code-hooks-merge
          - ref-letta-code-hooks-execute
          - ref-letta-code-hooks-parallel
  - question_id: hooks.conditions
    answers:
      - surface_ids:
          - cli
        section_id: hooks-conditions
        status: answered
        source_refs:
          - ref-letta-code-hooks-disabled
          - ref-letta-code-hooks-config-types
  - question_id: hooks.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: hooks-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-hooks-execute
          - ref-letta-code-hooks-load
          - ref-letta-code-hooks-timeout
---

## 固定来源与无文档声明 {#hooks-scope}

Hooks 一章只有源码证据：仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 的 `src/hooks/*`。官方文档站没有对应的 hooks 页面（`https://docs.letta.com/configuration/hooks/index.md` 返回 404），因此所有结论均为该提交的源码级结论，无版本映射 [@ref-letta-code-hooks-events][@ref-letta-code-hooks-config-types]。

术语上，这里的 Hook 是“设置文件里注册的外部命令或提示词”，不是 mods 的事件订阅。mods 的 `tool_start`、`turn_start` 等事件是进程内插件回调，与之并存但机制不同（见“原生插件”章）。

## 事件清单与触发时点 {#hooks-events}

源码定义 11 个事件，分两组 [@ref-letta-code-hooks-events]：

| 组 | 事件 | 触发时点 |
|---|---|---|
| 工具组 | `PreToolUse` | 工具执行前，拿到工具名与参数；返回值可改写参数或阻断 |
| 工具组 | `PostToolUse` | 工具成功返回后，拿到结果与状态 |
| 工具组 | `PostToolUseFailure` | 工具抛错后，拿到错误字符串与类型；该事件的 `blocked` 被强制为 false |
| 工具组 | `PermissionRequest` | 权限判定产生 allow/deny/ask 时，附带会话级规则快照 |
| 简单组 | `UserPromptSubmit` | 用户提交非命令提示词时 |
| 简单组 | `Notification` | 需要向用户展示通知时 |
| 简单组 | `Stop` | 主智能体停止时 |
| 简单组 | `SubagentStop` | 子智能体结束时，带成功标志与错误 |
| 简单组 | `PreCompact` | 上下文压缩前，带当前上下文长度与上限 |
| 简单组 | `SessionStart` | 会话开始时，带是否新会话 |
| 简单组 | `SessionEnd` | 会话结束时，带时长与消息/工具计数 |

工具组事件带 `matcher` 字段，用于按工具名过滤；简单组只有 `hooks` 数组 [@ref-letta-code-hooks-config-types]。`runPreToolUseHooks` 的输入对象包含 `tool_name`、`tool_input`、`tool_call_id` 与可选 `agent_id`，是工具组事件的典型形态 [@ref-letta-code-hooks-pretool]；`SessionStart` 则传 `is_new_session` 与智能体/会话标识 [@ref-letta-code-hooks-sessionstart]。

`UserPromptSubmit` 对斜杠命令不触发：`runUserPromptSubmitHooks` 在 `isCommand` 为真时直接返回空结果。

## 注册位置、字段与 matcher {#hooks-entry}

Hook 配置写在设置的 `hooks` 键下，三个作用域合并：

- 全局：`~/.letta/settings.json` 的 `hooks` [@ref-letta-code-hooks-load]。
- 项目：`项目根/.letta/settings.json` 的 `hooks`，读取前先检查工作区信任 [@ref-letta-code-hooks-load]。
- 项目本地：`项目根/.letta/settings.local.json` 的 `hooks`，同样要求信任 [@ref-letta-code-hooks-load]。

字段结构：

| 字段 | 位置 | 说明 |
|---|---|---|
| `disabled` | `hooks` 顶层 | 布尔；为真则整组禁用 |
| `事件名` | `hooks` 顶层 | 值为 matcher 数组 |
| `matcher` | 工具组条目 | 正则字符串；`*` 或空匹配全部 |
| `hooks` | 条目内 | 命令或提示词数组 |
| `type` | hook 条目 | `command` 或 `prompt` |
| `command` | command hook | shell 命令字符串，经 shell 启动器执行 |
| `prompt` | prompt hook | 交给模型判定；支持 `$ARGUMENTS` 占位替换 |
| `model` | prompt hook | 可选模型覆盖 |
| `timeout` | 两种 hook | 毫秒；命令默认 60000，提示词默认 30000 |
| `quiet` | 两种 hook | 为真则不打印执行日志 |

`matcher` 按 `^(?:pattern)$` 完整匹配工具名，同时尝试子智能体工具别名；正则非法时退回字符串精确匹配 [@ref-letta-code-hooks-matcher]。

最小完整示例（依据上述字段，凭据不涉及）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "node ./scripts/guard-bash.mjs", "timeout": 60000 }
        ]
      }
    ],
    "UserPromptSubmit": [
      { "hooks": [ { "type": "prompt", "prompt": "Reject requests that ask to exfiltrate secrets. $ARGUMENTS" } ] }
    ]
  }
}
```

项目本地设置的 `disabled: true` 可以只在本机禁用项目 Hook；全局 `disabled: false` 不会否决项目的 `true`（见条件小节）。

## 回调收到的输入与环境 {#hooks-input}

command hook 的输入以 JSON 序列化后写入子进程标准输入，同时设置环境变量；prompt hook 收到的是同一 JSON 加提示词。

输入公共字段：`event_type`、`working_directory`、可选 `session_id`。各事件的附加字段见事件清单，例如 `PostToolUse` 的 `tool_result: { status, output }` 与 `preceding_reasoning`、`preceding_assistant_message` [@ref-letta-code-hooks-input]。

环境变量在父进程环境基础上做减法与加法：先剔除以 `LETTA_AGENT_ID`、`AGENT_ID`、`LETTA_CONVERSATION_ID`、`CONVERSATION_ID`、`LETTA_MEMORY_DIR`、`MEMORY_DIR`、`USER_CWD`、`LETTA_WORKING_DIR` 命名的旧值，再按当前事件写入新值 [@ref-letta-code-hooks-env]：

- `LETTA_HOOK_EVENT`：事件名；
- `LETTA_WORKING_DIR` 与 `USER_CWD`：工作目录；
- 有 agent 上下文时写 `LETTA_AGENT_ID` 与 `AGENT_ID`。

敏感内容处理：命令输出在进入反馈前会做密钥擦除与按字符数截断；`truncateHookFeedback` 使用 `scrubAmbientSecrets` 与 `LIMITS.HOOK_OUTPUT_CHARS` [@ref-letta-code-hooks-timeout]。输入侧没有脱敏逻辑，Hook 收到的工具参数可能包含敏感值，这是 Hook 作为可信本地代码的前提。

子进程启动方式与普通 shell 工具一致，走平台 shell 启动器列表；Windows 退出码有专门测试，说明实现做了平台差异处理。

## 输出、退出码与阻断/改写语义 {#hooks-output}

command hook 的退出码被映射为三态 [@ref-letta-code-hooks-exit]：

| 退出码 | 枚举 | 效果 |
|---|---|---|
| `0` | `ALLOW` | 继续；stdout 在特定事件下被解释 |
| `2` | `BLOCK` | 阻断当前操作，stderr 作为反馈 |
| 其他非零、超时、被信号杀死 | `ERROR` | 记录错误，不阻断（除非事件自身不允许阻断） |

stdout 的语义按事件不同：

- `PreToolUse` 且 stdio JSON 含 `hookSpecificOutput.updatedInput` 时，工具参数被替换为提供对象；只有第一个成功的改写生效 [@ref-letta-code-hooks-execute]。
- `UserPromptSubmit` 的 stdout 被当作反馈追加到对话。
- 并行执行版本（`PostToolUse`、`PostToolUseFailure`）解析 `hookSpecificOutput.additionalContext` 或顶层 `additionalContext`，作为附加上下文注入 [@ref-letta-code-hooks-parallel]。

阻断与错误都写进 `feedback`：BLOCK 的反馈形如 `[命令或提示词摘要]: stderr`，ERROR 的反馈形如 `Hook error: stderr` 或 `Hook error: 错误消息` [@ref-letta-code-hooks-execute]。`SessionStart` 的反馈不做截断，其他事件统一截断 [@ref-letta-code-hooks-execute]。

prompt hook 不做进程退出码，而是要求模型返回纯 JSON：`{"ok": true}` 允许，`{"ok": false, "reason": "..."}` 阻断；`ok !== true` 一律视为阻断 [@ref-letta-code-hooks-prompt]。解析器容错地剥离 Markdown 代码围栏。

超时：命令默认 60 秒，先发 `SIGTERM`，1 秒后仍未退出则 `SIGKILL`，最终按 ERROR 处理 [@ref-letta-code-hooks-timeout][@ref-letta-code-hooks-timeout-kill]。

## 顺序、并发、重复触发与失败处理 {#hooks-order}

同一事件的多个 hook 顺序由合并规则与执行模式共同决定：

- 合并：`projectLocal` 在前，`project` 其次，`global` 最后；同一事件同作用域内保持数组顺序 [@ref-letta-code-hooks-merge]。
- 执行：`PreToolUse`、`PermissionRequest`、`UserPromptSubmit` 等使用串行 `executeHooks`；遇到 BLOCK 立即 `break`，后续 Hook 不再运行，ERROR 继续执行下一个 [@ref-letta-code-hooks-execute]。
- 并行：`PostToolUse` 与 `PostToolUseFailure` 使用 `executeHooksParallel`，所有 hook 同时启动并汇总结果；并行版本中 BLOCK 也记录反馈，但事件层是否阻断由调用方决定（`PostToolUseFailure` 明确强制 `blocked: false`） [@ref-letta-code-hooks-parallel]。
- 重复触发：Hook 不缓存结果，每个事件每次发生都重新读取配置并执行；`loadHooks` 每次调用都会读三份设置的当前内存值 [@ref-letta-code-hooks-load]。

失败隔离：单个命令失败不会中止其它 Hook（串行时 ERROR 继续，并行时 `Promise.all` 里每个 hook 自行返回结果对象，不 reject）。

## 启用状态、信任与事件限制 {#hooks-conditions}

`areHooksDisabled` 的优先级明确 [@ref-letta-code-hooks-disabled]：

1. 全局 `hooks.disabled === false`：直接返回“未禁用”，忽略项目/本地的 true；
2. 全局 `true`：直接禁用；
3. 否则项目 `hooks.disabled === true` 禁用；
4. 否则项目本地 `hooks.disabled === true` 禁用；
5. 都没有则启用。

信任是第二道门：项目与项目本地 Hook 只有在工作区被信任时才读取，未信任时 `loadProjectHooks` 返回空对象 [@ref-letta-code-hooks-load]。信任判定从当前目录向上找到含 `.git` 的目录，并要求该目录在 `trustedWorkspaces` 绝对路径列表中 [@ref-letta-code-config-trust]。

事件限制：prompt hook 仅支持 `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`UserPromptSubmit`、`Stop`、`SubagentStop`；其他事件的 prompt hook 会被过滤并打印警告 [@ref-letta-code-hooks-config-types]。command hook 所有事件都支持。

## 诊断：发现、匹配、执行与改动生效 {#hooks-diagnostics}

- 是否被发现：`loadHooks` 在设置未初始化或读取失败时返回空对象且只写 debug 日志，因此“Hook 没跑”首先要确认进程已初始化设置、且工作目录被信任 [@ref-letta-code-hooks-load]。
- 是否匹配：matcher 是完整匹配正则，`Bash` 不会匹配 `BashOutput`；非法正则退回精确匹配，可在 debug 日志中看到 `Invalid regex pattern` [@ref-letta-code-hooks-load]。
- 是否执行：默认每个 hook 打印 `[hook:事件] 命令`、退出状态与耗时，以及 stdout/stderr；`quiet: true` 关闭这些行 [@ref-letta-code-hooks-execute]。
- 超时：日志会显示 `timeout` 而非退出码，错误信息为“Hook timed out after N ms” [@ref-letta-code-hooks-timeout]。
- 改动生效：每次事件都重新读取配置，因此保存设置后下一次事件即生效，无需重启；Hook 进程本身不会被重载。

缺口：没有官方 Hooks 文档，也没有专门的 `letta hooks` 诊断命令；`hooks.diagnostics` 记为 `partial`。上文命令输出行为来自源码，而非官方承诺。
