---
schema_version: 3
record_kind: production
edition_id: jcode-cli-hooks-v1
harness_id: jcode
topic: hooks
title: "jcode CLI 的 Hook：事件、配置、输入输出、顺序与诊断"
sections:
  - section_id: hooks-events
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-io, ref-jcode-spawn-hook-doc, ref-jcode-spawn-hook-env]
  - section_id: hooks-entry
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-config-fields, ref-jcode-spawn-hook-doc]
  - section_id: hooks-input
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-io, ref-jcode-hooks-code-env, ref-jcode-hooks-code-spawn]
  - section_id: hooks-output
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-io, ref-jcode-hooks-doc]
  - section_id: hooks-order
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-doc]
  - section_id: hooks-conditions
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-code-env, ref-jcode-spawn-hook-doc, ref-jcode-hooks-design]
  - section_id: hooks-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-hooks-design, ref-jcode-hooks-doc, ref-jcode-config-change-report, ref-jcode-hooks-io]
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hooks-events
        status: answered
        source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-io, ref-jcode-spawn-hook-doc]
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hooks-entry
        status: answered
        source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-config-fields, ref-jcode-spawn-hook-doc]
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hooks-input
        status: answered
        source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-io, ref-jcode-hooks-code-env]
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hooks-output
        status: answered
        source_refs: [ref-jcode-hooks-io, ref-jcode-hooks-doc]
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hooks-order
        status: answered
        source_refs: [ref-jcode-hooks-doc]
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hooks-conditions
        status: partial
        source_refs: [ref-jcode-hooks-doc, ref-jcode-hooks-code-env, ref-jcode-hooks-design]
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hooks-diagnostics
        status: answered
        source_refs: [ref-jcode-hooks-design, ref-jcode-config-change-report]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `docs/HOOKS.md`（284 行）、`docs/SPAWN_HOOK.md`、`crates/jcode-base/src/hooks.rs` 与 `crates/jcode-config-types/src/lib.rs` 的 `HooksConfig`。生命周期 Hook 与 spawn hook 是两套独立机制，别把后者当成前者的事件。所有结论为源码/文档快照级。

## 第一方事件与触发时点 {#hooks-events}

生命周期 Hook 共八个事件：

| 事件 | 时点 | 类型 |
|---|---|---|
| `turn_start` | 一轮开始时，用户消息已加入、模型开始生成前 | 观察者 |
| `turn_end` | 一轮完成（流式 turn 路径与一次性 `run`） | 观察者 |
| `session_start` | 会话变为活跃：新建、附加或按 ID 恢复 | 观察者 |
| `session_end` | 会话正常关闭 | 观察者 |
| `pre_tool` | 每次工具调用执行前 | 闸门，可阻断 |
| `post_tool` | 每次工具调用完成后 | 观察者 |
| `post_tool_feedback` | 每次成功工具调用后 | 同步反馈，可追加文本 |
| `pre_tool_transform` | 工具输入校验与执行前 | 同步变换器，可改写输入 |

依据是配置段的八个命令键与共同的输入输出契约 [@ref-jcode-hooks-doc]。`turn_start` 在 `chat` 与 `run` 两种入口触发，来源字段为 `chat` 或 `run`；文档明确说旧注释里的 `resume`/`ambient` 取值不是运行时保证 [@ref-jcode-hooks-doc]。`turn_end` 的 `JCODE_HOOK_STATUS` 为 `ok`/`error`，并附时长、模型、最后助手文本前 4000 字符与 token 计数 [@ref-jcode-hooks-io]。`session_start` 的来源是 `create`、`attach`、`resume`；`session_end` 只有 `close` [@ref-jcode-hooks-doc]。

同名“插件事件”在 jcode 中没有独立来源：固定来源没有插件清单或插件事件总线，Hook 只由 `config.toml`/环境变量注册。另有一套 **spawn hook**：它只在需要打开带界面会话时运行，触发原因由 `JCODE_SPAWN_KIND` 表示，取值为 `swarm-agent`、`resume`、`selfdev`、`restart`、`jade-relay`，与生命周期事件不重叠 [@ref-jcode-spawn-hook-doc] [@ref-jcode-spawn-hook-env]。

## 配置位置、字段与作用域 {#hooks-entry}

生命周期 Hook 写在 `~/.jcode/config.toml` 的 `[hooks]` 表；没有项目级 Hook 文件。配置示例（依据 `docs/HOOKS.md`，注释为原意）：

```toml
[hooks]
turn_start    = "~/bin/jcode-turn-busy"
turn_end      = "~/bin/jcode-turn-notify"
session_start = ""
session_end   = ""
pre_tool      = "~/bin/jcode-tool-policy"
post_tool     = ""
post_tool_feedback = "~/bin/jcode-vale"
pre_tool_timeout_ms = 5000
post_tool_feedback_timeout_ms = 10000
```

八个命令键都接受单个命令字符串或字符串数组；数组表示同一事件挂多个独立脚本，不需要 dispatcher [@ref-jcode-hooks-doc]。空字符串或纯空白命令被跳过。

超时键有三个：`pre_tool_timeout_ms` 默认 5000、`post_tool_feedback_timeout_ms` 默认 10000、`pre_tool_transform_timeout_ms` 默认 500 [@ref-jcode-hooks-config-fields]。

环境变量覆盖始终优先于文件；变量值为空表示关闭该文件的 Hook。可用变量包括 `JCODE_HOOK_TURN_START`、`JCODE_HOOK_TURN_END`、`JCODE_HOOK_SESSION_START`、`JCODE_HOOK_SESSION_END`、`JCODE_HOOK_PRE_TOOL`、`JCODE_HOOK_POST_TOOL`、`JCODE_HOOK_PRE_TOOL_TRANSFORM`、`JCODE_HOOK_POST_TOOL_FEEDBACK` 以及对应的超时变量；覆盖值也可以是 TOML 数组字符串 [@ref-jcode-hooks-doc]。

spawn hook 是另一张表：`[terminal] spawn_hook = "tmux new-window"`，或环境变量 `JCODE_SPAWN_HOOK`，后者为空时禁用配置文件里的值 [@ref-jcode-spawn-hook-doc]。它没有 matcher，也不接收工具输入。

## 回调输入、环境与工作目录 {#hooks-input}

每个 Hook 子进程至少收到：

- `JCODE_HOOK_EVENT`：事件名；
- `JCODE_HOOK_SESSION_ID`、`JCODE_HOOK_CWD`（有值时）；
- `JCODE_HOOK_PAYLOAD`：镜像全部字段的 JSON，截断到 16 KB；
- `JCODE_HOOKS_DISABLED=1`：递归保护，嵌套调用的 jcode 不会再触发 Hook。

依据 [@ref-jcode-hooks-code-env]。`pre_tool`、`post_tool_feedback`、`pre_tool_transform` 还从 **stdin** 收到完整工具输入 JSON；`pre_tool` 另把同一输入截断到 16 KB 放进 `JCODE_HOOK_TOOL_INPUT` [@ref-jcode-hooks-doc] [@ref-jcode-hooks-io]。`post_tool` 的额外变量包括工具名、调用 ID、被触及的绝对路径（来自输入里的 `file_path`、`path`、`paths`、apply_patch 头等）、状态、时长、输出字节与错误；它只反映“被要求读写的路径”，不会追踪 bash 命令实际改动的文件 [@ref-jcode-hooks-io]。

工作目录：命令在会话工作目录中运行（若该目录存在且已知），否则继承调用进程目录 [@ref-jcode-hooks-code-spawn]。命令按 shell 风格解析引号与反斜杠，但**直接执行，不经过 shell**；程序路径开头的 `~/` 会展开 [@ref-jcode-hooks-doc]。

环境隔离：源码只额外设置上述 `JCODE_HOOK_*` 与 `JCODE_HOOKS_DISABLED`，没有清空或白名单化继承环境；因此 Hook 能看到守护进程的普通环境变量，provider 密钥等敏感变量不会被自动剥离。这是“环境不隔离”而非“已脱敏”。固定来源没有承诺对载荷做凭据脱敏：`prompt`、`tool_input`、`tool_result` 原样转发。

spawn hook 的环境不同：它收到 `JCODE_SPAWN_KIND`、`JCODE_SPAWN_SESSION_ID`、`JCODE_SPAWN_TITLE`、`JCODE_SPAWN_CWD`、`JCODE_SPAWN_PROGRAM`、`JCODE_SPAWN_COMMAND` 等，并在多终端场景下收到请求客户端的终端变量 [@ref-jcode-spawn-hook-doc]。

## 输出、退出码与阻断语义 {#hooks-output}

**观察者**（`turn_start`、`turn_end`、`session_start`、`session_end`、`post_tool`）以脱离进程方式启动，agent 不等待，失败只记日志；它们的输出不改变会话 [@ref-jcode-hooks-doc]。

**反馈 Hook**（`post_tool_feedback`）：裁剪后的 stdout 追加到工具结果，标记为 `[post_tool_feedback]`，每个 Hook 上限 8 KB；空 stdout 不加内容；退出码被忽略（linter 有发现时常非零）；stderr 丢弃；超时或启动失败不加内容并记日志；多个 Hook 的输出按声明顺序拼接 [@ref-jcode-hooks-io]。

**闸门**（`pre_tool`）：

- 退出 0：放行；
- 退出 2：阻断，stderr 裁剪到 2000 字符作为工具错误回给模型；
- 其他退出码、超时（默认 5 秒）、找不到程序、启动失败：**失败开放**，记录警告后放行。

依据 [@ref-jcode-hooks-doc]。退出 0 时还可输出一个 JSON 对象：`hookSpecificOutput.permissionDecision` 为 `deny` 时阻断，`ask` 也阻断并提示需要用户批准（当前没有交互批准弹窗），`updatedInput` 替换工具输入（多个闸门时后者看到前者改写后的输入，阻断则丢弃改写），`additionalContext` 与 `systemMessage` 追加到结果或阻断错误；旧式顶层 `decision: block` + `reason` 也接受 [@ref-jcode-hooks-doc]。非 JSON stdout 被忽略。

**变换器**（`pre_tool_transform`）：stdin 收当前完整工具输入，stdout 打印替换 JSON；空 stdout、非法 JSON、非零退出、启动错误或超时都保持输入不变（失败开放）。变换器按配置顺序组合，并**先于** `pre_tool` 运行，所以策略闸门看到的是变换后的输入 [@ref-jcode-hooks-doc]。

## 多 Hook 的顺序、并发与失败 {#hooks-order}

- 观察者：按声明顺序**依次启动**，但各自独立运行，完成顺序不确定；agent 不等它们 [@ref-jcode-hooks-doc]。
- 闸门：按声明顺序**串行**，即使已经出现阻断也继续运行剩余闸门，最终返回第一个阻断结果 [@ref-jcode-hooks-doc]。
- 变换器与反馈：按声明顺序**串行**执行，输出依次拼接/依次传递 [@ref-jcode-hooks-doc]。
- 超时：每个闸门/反馈/变换器各自使用自己的超时键；没有事件级总预算，也没有并发上限配置。
- 失败：生命周期 Hook 统一失败开放，目的是“坏掉的政策脚本退化为无政策”，而不是让会话不可用；文档明确把信任边界交给脚本本身，需要失败关闭时由脚本自己保证 [@ref-jcode-hooks-doc]。

重复触发：同一轮内 `turn_start` 只触发一次；`post_tool` 每次工具调用一次，包括读操作，因此反馈 Hook 被建议尽早过滤 [@ref-jcode-hooks-io]。固定来源没有去重或幂等键，脚本需自行处理重复执行。

## 生效条件与信任边界 {#hooks-conditions}

启用条件只有“配置中有非空命令”与“环境变量未覆盖为空”；没有 `enabled` 开关、没有信任提示、没有项目批准步骤 [@ref-jcode-hooks-doc]。覆盖优先级是环境变量高于配置文件；环境变量为空会禁用该文件的 Hook [@ref-jcode-hooks-doc]。

递归保护：Hook 子进程带 `JCODE_HOOKS_DISABLED=1`，它再调用 jcode CLI 时不会二次触发 Hook，避免无限递归 [@ref-jcode-hooks-code-env]。

安全边界：Hook 作为守护进程的子进程运行，固定来源没有描述对它的沙箱、权限降级或环境白名单；因此它继承的环境与文件访问权限就是守护进程的权限。`pre_tool` 的失败开放意味着一个崩溃或超时的策略脚本不会阻断工具，这一点必须在部署时按“信任脚本”来设计 [@ref-jcode-hooks-doc]。

spawn hook 的生效条件不同：只在带界面生成时调用；程序启动失败会回退到内置终端探测；它不改变工具执行，也不参与生命周期闸门 [@ref-jcode-spawn-hook-doc]。

热生效：配置重载会重新读取 Hook 配置，不需要重启 jcode [@ref-jcode-hooks-design]。

## 诊断与修改生效 {#hooks-diagnostics}

- 失败信息写日志：观察者失败、闸门超时/启动失败、反馈超时/启动失败都会记录；没有“Hook 列表”或“上次执行结果”的 CLI 子命令 [@ref-jcode-hooks-doc]。
- 闸门的 stderr 会回给模型（阻断时）或只进日志（失败开放时），因此调试策略脚本可直接看模型收到的工具错误 [@ref-jcode-hooks-doc]。
- 反馈内容出现在工具结果里，标记 `[post_tool_feedback]`，可用来确认它确实运行 [@ref-jcode-hooks-io]。
- 配置修改后无需重启 [@ref-jcode-hooks-design]；配置缓存会在短节流内检测文件元数据与环境变化并触发重载，变更报告会标注哪些键“live now”、哪些“needs restart” [@ref-jcode-config-change-report]。Hook 属于 live 类；配置里 `gateway`、`acp`、`launch_hotkeys` 才需要重启。
- 手工验证：先配置一个只写 `JCODE_HOOK_EVENT` 到文件的观察者，触发一轮对话确认 `turn_start`/`turn_end` 各一行；再配置 `pre_tool` 退出 2 的脚本，确认工具调用被阻断且模型看到 stderr；最后清空环境变量确认文件配置被禁用 [@ref-jcode-hooks-doc]。

固定来源没有提供 Hook 执行 trace、耗时面板或 payload 查看器；排查依赖日志与脚本自身输出。spawn hook 的失败也只记警告并回退，不进入生命周期日志 [@ref-jcode-spawn-hook-doc]。
