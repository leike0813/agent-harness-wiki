---
schema_version: 3
record_kind: production
edition_id: fx-cli-hooks-v1
harness_id: fx
topic: hooks
title: "fx Hooks：事件、注册文件、输入输出与信任条件"
sections:
  - section_id: hook-events
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-events, ref-fx-repo-hook-capabilities, ref-fx-docs-acp-compact, ref-fx-docs-lib-observe]
  - section_id: hook-entry
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-paths, ref-fx-repo-hook-layers, ref-fx-repo-hook-handler, ref-fx-repo-hook-cli]
  - section_id: hook-input
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-input, ref-fx-repo-child-env]
  - section_id: hook-output
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-answer, ref-fx-repo-hook-input]
  - section_id: hook-order
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-limits, ref-fx-repo-hook-layers, ref-fx-repo-hook-answer]
  - section_id: hook-conditions
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-trust, ref-fx-docs-cli-diagnostics]
  - section_id: hook-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-repo-hook-cli, ref-fx-repo-hook-trust, ref-fx-docs-cli-diagnostics]
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hook-events
        status: answered
        source_refs: [ref-fx-repo-hook-events, ref-fx-repo-hook-capabilities, ref-fx-docs-acp-compact]
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hook-entry
        status: answered
        source_refs: [ref-fx-repo-hook-paths, ref-fx-repo-hook-layers, ref-fx-repo-hook-handler]
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hook-input
        status: partial
        source_refs: [ref-fx-repo-hook-input, ref-fx-repo-child-env]
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hook-output
        status: answered
        source_refs: [ref-fx-repo-hook-answer, ref-fx-repo-hook-input]
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hook-order
        status: answered
        source_refs: [ref-fx-repo-hook-limits, ref-fx-repo-hook-layers, ref-fx-repo-hook-answer]
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hook-conditions
        status: answered
        source_refs: [ref-fx-repo-hook-trust]
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hook-diagnostics
        status: answered
        source_refs: [ref-fx-repo-hook-cli, ref-fx-repo-hook-trust, ref-fx-docs-cli-diagnostics]
---
本章主要依据固定提交中的 hooks 实现源码（`src/hooks`、`src/core/hooks_host`、`src/builtins/commands.zig`）。fx.sh 的公开手册只在 ACP 页面提到 `PreCompact`/`PostCompact`，没有 hooks 章节；因此除该处外，结论都是源码级结论，且无法用发行版本号校准。fx 没有“插件 hook 事件”这一层。

## 第一方事件 {#hook-events}

hook 文件可注册 23 个用户事件，大小写敏感的英文名如下；表内“可改变”概括该事件能把结果改成什么（完整能力位由源码定义）：

| 事件 | 时机 | 可改变 |
| --- | --- | --- |
| `SessionStart` | 会话开始 | 添加上下文；按来源匹配 |
| `SessionEnd` | 会话结束 | 按结束原因匹配，仅观察 |
| `UserPromptSubmit` | 用户提示词提交、进入模型前 | 拒绝、改写提示词、添加上下文、结束本轮 |
| `InstructionsLoaded` | 指令文件加载 | 拒绝；按加载原因匹配 |
| `PreModelRequest` | 模型请求前 | 仅观察 |
| `PostModelRequest` | 模型请求后 | 仅观察 |
| `PreToolUse` | 本地工具校验、权限检查与执行之前 | allow/ask/deny、改写参数、添加上下文、结束本轮；按工具名匹配 |
| `PermissionRequest` | 权限请求出现 | allow/deny；按工具名匹配 |
| `PermissionDenied` | 权限被拒 | 请求一次重试；按工具名匹配 |
| `PostToolUse` | 工具成功后 | 添加上下文、替换工具输出、结束本轮；按工具名匹配 |
| `PostToolUseFailure` | 工具失败后 | 添加上下文、结束本轮；按工具名匹配 |
| `PostToolBatch` | 一批工具结束后 | 添加上下文、结束本轮 |
| `Stop` | 终态候选回复、轮次定稿前 | 允许结束，或请求一次合成续写 |
| `StopFailure` | 停止失败 | 仅观察 |
| `Interrupt` | 中断 | 仅观察 |
| `SubagentStart` | 子代理启动 | 添加上下文 |
| `SubagentStop` | 子代理停止 | 请求继续 |
| `PreCompact` | 压缩前 | 拒绝、添加上下文；按触发方式匹配 |
| `PostCompact` | 压缩后 | 按触发方式匹配，仅观察 |
| `Notification` | 通知 | 按通知类型匹配，仅观察 |
| `ConfigChange` | 配置变更 | 拒绝；按来源匹配 |
| `PreModelSwitch` | 切换模型前 | 拒绝 |
| `PostModelSwitch` | 切换模型后 | 添加上下文 |
枚举中另有 `TurnEnd` 事件，但它不在 `user_events`（长度固定为 23）的可注册列表里，因此 hook 文件不能注册它，属于内部事件。

源码还定义四个“内部 hook 面”供进程内宿主注册处理器：`PreToolUse`、`Stop`、`PostTurnEnd`、`AttentionRequired`，用于 fx 自己的 Herdr 生命周期与通知等内建功能；它们不是用户在 hook 文件里写的事件，也不是插件事件。[@ref-fx-repo-hook-events][@ref-fx-repo-hook-capabilities]

公开文档只在 ACP 的 `/compact` 说明里出现 hooks：`PreCompact`/`PostCompact` 会收到 `trigger: "manual"`，`PreCompact` 可以阻止压缩（ACP 返回 -32600）。这与源码事件表一致，是 hooks 唯一出现在手册中的地方。[@ref-fx-docs-acp-compact]

另一个同名但不同机制是 libfx 的 `observe`：它是 JavaScript 宿主侧的事件观察流（`FxHookEvent`，带 version、timestamp、sessionId 等封套，按投递顺序回调、不等待 Promise、失败只上报），用于导出与追踪，不做 allow/deny 决策，也读不到 hook 文件。`FxHooks` 只是其旧别名。[@ref-fx-docs-lib-observe]

## 注册文件、层与 handler 字段 {#hook-entry}

| 层 | 文件 | 归属 | 运行顺序 |
| --- | --- | --- | --- |
| profile | `~/.fx/hooks.json` 顶层 `hooks` | 用户 | 1 |
| workspace | 同一 profile 文件的 `workspaces[绝对工作区路径].hooks` | 用户 | 2 |
| project | 仓库根 `.fx/hooks.json` | 仓库 | 3 |

后加载层排在前一层之后。handler 可写字段：`type`（目前只接受 `command` 语义）、`command`（非空字符串交给 `/bin/sh -c`，或字符串数组直接 argv）、`args`（只能配合命令字符串，与 command 合并为 argv）、`timeout`（秒，可为小数，默认 60，最大 600，超过上限会诊断并按 600 处理）、`on_failure`/`onFailure`（`block` 或 `continue`/`proceed`，两者冲突则跳过该 hook）、`async`（目前不支持，写 true 会诊断且仍同步等待）、`id`（1 到 128 个字母/数字/点/横线/下划线；不写则用内容哈希前 6 字节的十六进制）。[@ref-fx-repo-hook-layers][@ref-fx-repo-hook-handler]

组级别只有 `matcher` 与 `hooks` 两个键。`matcher` 为空或 `*` 匹配全部；只含字母、数字、`_`、`|` 时按 `A|B` 名称列表精确匹配；含其它字符（例如 `-`）则按正则匹配。工具事件还会同时匹配 fx 工具名与对应的 Claude Code 名称。未知 handler 键被忽略，未知组键会诊断；一个文件最多 256 个 hook。[@ref-fx-repo-hook-handler]

信任文件是 `~/.fx/hooks-trust.json`，保存已信任的文件夹、每个 hook 文件内容哈希的批准记录、以及每工作区被禁用的 hook。仓库 hook 文件只有在该文件夹被信任后才运行；个人文件按哈希批准，文件改动后回到“待批准”。[@ref-fx-repo-hook-paths]

最小完整示例（依据源码解析结构，写入仓库 `.fx/hooks.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "shell|edit_file",
        "hooks": [
          {
            "type": "command",
            "command": ["./scripts/guard.sh"],
            "timeout": 10,
            "on_failure": "block"
          }
        ]
      }
    ]
  }
}
```

终端管理入口是 `fx hook`：`list`、`show ID`、`trust`、`untrust`、`enable ID`、`disable ID`、`test EVENT`（在样例输入上真正运行匹配的 hook，无论是否已信任，并显示答案）、`log`（最近运行记录，默认 20 条，`--limit` 可调，支持 `--json`）。[@ref-fx-repo-hook-cli]

## 输入：stdin 上的 JSON 与进程环境 {#hook-input}

每次启动 hook，fx 把 JSON 写到 stdin，固定字段包括 `session_id`、`transcript_path`、`cwd`、`permission_mode`、`hook_event_name`、`fx_surface`（interactive、ask、acp、subagent 之一）；轮次存在时加 `fx_turn_id`，子代理存在时加 `agent_id`。事件自己的字段（例如工具名、参数、提示词、触发方式、通知类型）作为同一对象的其余键追加，值可以是字符串、原始 JSON、布尔、整数或 null。[@ref-fx-repo-hook-input]

进程环境继承 fx 的环境，并额外得到 `FX_SESSION_ID`、`FX_AGENT`、`FX_BIN`（以及外层 fx 的 `FX_PARENT_SESSION_ID`），因此 hook 可以可靠地定位当前会话与 fx 可执行文件；工作目录是事件 scope 的 `cwd`。handler 还可以通过 `env` 设置额外变量，值覆盖继承值。[@ref-fx-repo-child-env]

源码没有实现针对 hook 输入的脱敏或长度裁剪：工具参数、提示词等以原始值传入，由 hook 自己负责不落盘、不外传。[@ref-fx-repo-hook-input]

## 输出：决策 JSON、退出码与阻断 {#hook-output}

退出码语义：

| 退出码 | 行为 |
| --- | --- |
| `0` | stdout 若是 JSON 对象则按决策解析；若是纯文本且事件接受纯文本（`UserPromptSubmit`、`SessionStart`、`PostModelSwitch`、`PreCompact`），作为 additional context |
| `2` | 阻断类事件（`PreToolUse`、`PermissionRequest`、`UserPromptSubmit`、`InstructionsLoaded`、`PreCompact`、`ConfigChange`、`PreModelSwitch`）按 deny；`Stop`/`SubagentStop` 表示“再继续一次”；工具后置事件把 stderr 作为上下文；其它事件把 stderr 作为 system message |
| 其它 | 按 `on_failure` 处理：`block` 视为失败并阻断；`continue`（默认）继续，若 stdout 是合法 JSON 仍按决策解析 |

JSON 决策字段：`continue`（布尔；false 时对非 Stop 事件用 `stopReason` 结束本轮）、`decision`（旧式字符串 `block`/`approve`）、`reason`、`systemMessage`（显示给用户而非模型）、`suppressOutput`（接受但忽略），以及 `hookSpecificOutput`：

| 事件 | hookSpecificOutput 键 | 效果 |
| --- | --- | --- |
| `PreToolUse`、`PreModelSwitch` | `permissionDecision`（allow/deny/ask/defer）、`permissionDecisionReason` | 放行/拒绝/询问/无意见 |
| `PreToolUse` | `updatedInput`（JSON object）、`additionalContext` | 改写工具参数、添加上下文 |
| `PermissionRequest` | `decision.behavior`（allow/deny）、`decision.message` | 批准或拒绝权限请求 |
| `PermissionDenied` | `retry`（布尔） | 请求一次重试 |
| `PostToolUse` | `additionalContext`、`updatedToolOutput` 或 `updatedMCPToolOutput` | 添加上下文、替换工具输出 |
| `UserPromptSubmit` | `additionalContext`、`updatedPrompt` | 添加上下文、改写提示词 |
| `Stop`、`SubagentStop` | `additionalContext` | 在 `continue` 之后附加继续理由 |

`hookEventName` 若写，必须与当前事件名完全一致；否则该 hook 的输出判为非法。所有文本字段有 10000 字符上限，超长截断并给用户提示；stdout 最多读 1 MiB、stderr 64 KiB。[@ref-fx-repo-hook-answer][@ref-fx-repo-hook-input]

## 顺序、并发、超时与合并 {#hook-order}

层顺序固定为 profile、workspace、project；同一层内按文件中的出现顺序执行。fx 目前串行启动并等待每个 command hook，`async` 不受支持；单个 hook 默认 60 秒、最长 600 秒，超时判失败（是否阻断取决于 `on_failure`）。`Stop` 每轮最多续写 3 次，`SubagentStop` 每子代理最多 3 次。[@ref-fx-repo-hook-limits]

多个 hook 都回答时按“严格度”合并：`deny`（3）高于 `ask`（2）高于 `allow`（1）高于 `proceed`（0）；同一严格度下保留最先给出的决策与理由。事件不接受的能力位（例如给 `SessionEnd` 一个 deny）会被合并层丢弃并给用户通知，而不是悄悄改变结果。[@ref-fx-repo-hook-answer]

文件变更会让该文件的所有 hook 在下次运行前被跳过：源码在执行前重新读取文件并比较 stamps，已批准文件内容变了就回到“待批准”，输出里标记 `changed` 而不是执行旧内容。这个检查发生在每个 hook 启动前，因此运行中改文件不会让旧批准继续生效。[@ref-fx-repo-hook-layers]

## 生效条件：文件夹信任与逐工作区禁用 {#hook-conditions}

- 仓库的 `.fx/hooks.json` 只有在文件夹被信任后运行（交互式 `/trust` 或 `fx hook trust`）；未信任时 fx 会提示存在多少 hook、文件位置，以及如何信任。
- 用户自己的 hook 文件（`~/.fx/hooks.json` 与其 workspace hooks）按“文件内容哈希”批准；首次或改动后等待批准，不改动的文件保持运行。
- 信任文件被拒绝（权限过宽、不可读、解析失败等）时任何 hook 都不运行，无论信任规则或禁用列表如何。
- 个人 hook 文件若组或其他用户可写，会被直接忽略，因为别人可以改写要执行的命令。
- `fx hook disable ID` 可按工作区禁用一个 hook；被禁用的 hook 永不运行，重新 `enable` 后恢复。
- hook 可在 interactive、`fx ask`、ACP、subagent 四种 surface 触发；`fx_surface` 字段让脚本区分入口，但源码没有按 surface 过滤的配置项。

以上均来自信任与加载源码。[@ref-fx-repo-hook-trust] 公开文档没有 hooks 信任/禁用章节，因此这是源码级行为；`fx doctor config` 会把 hooks 作为配置检查的一部分，但不执行 hook，方便先确认语法与信任状态。[@ref-fx-docs-cli-diagnostics]

## 诊断：列出、单测、日志与重载 {#hook-diagnostics}

| 目标 | 入口 |
| --- | --- |
| 发现与生效状态 | `fx hook list`（列出本工作区 hooks 及是否运行，`--json` 供脚本）；`fx hook show ID` 显示事件、matcher、命令、文件与信任状态 |
| 语法错误 | 加载时逐条诊断（不是 JSON、命令为空、timeout 非法、on_failure 冲突、id 重复、matcher 非法、未知组键）；坏条目被跳过，其余仍加载 |
| 真实运行 | `fx hook test EVENT --match 值 --input JSON` 会真正执行匹配 hook（无论是否信任），显示答案与退出信息；`--json` 输出结构化结果 |
| 最近运行 | `fx hook log --limit N`（默认 20）显示事件、运行数量与决策；`--json` 供脚本 |
| 信任管理 | `/trust`（交互式）、`fx hook trust`、`fx hook untrust`；`enable`/`disable` 控制单 hook |
| 改动何时生效 | 每次运行前重新读文件并比较；被批准的 hook 文件改动后需重新 trust，否则不运行 |

[@ref-fx-repo-hook-cli][@ref-fx-repo-hook-trust] `fx doctor config` 只读检查，不会执行 hook；要验证命令本身是否可运行，用 `fx hook test`。[@ref-fx-docs-cli-diagnostics] 文档没有提供 hook 专用的环境变量调试开关；trace 属于通用诊断通道。
