---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-hooks-v1
harness_id: codewhale
topic: hooks
title: "Codewhale CLI 的 Hooks：事件、配置、输入输出、顺序、条件与诊断"
sections:
  - section_id: hook-entry-scope
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-scope, ref-codewhale-hooks-config, ref-codewhale-hooks-project]
  - section_id: hook-events
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-events, ref-codewhale-hooks-scope, ref-codewhale-hooks-config-doc]
  - section_id: hook-input
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-env, ref-codewhale-hooks-steering, ref-codewhale-hooks-config]
  - section_id: hook-output
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-steering, ref-codewhale-hooks-failure]
  - section_id: hook-order
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-conditions, ref-codewhale-hooks-project, ref-codewhale-hooks-failure, ref-codewhale-hooks-config]
  - section_id: hook-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-hooks-diagnostics, ref-codewhale-hooks-config]
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hook-events
        status: answered
        source_refs: [ref-codewhale-hooks-events, ref-codewhale-hooks-config-doc]
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hook-entry-scope
        status: answered
        source_refs: [ref-codewhale-hooks-config, ref-codewhale-hooks-project]
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hook-input
        status: answered
        source_refs: [ref-codewhale-hooks-env, ref-codewhale-hooks-steering]
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hook-output
        status: answered
        source_refs: [ref-codewhale-hooks-steering, ref-codewhale-hooks-failure]
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hook-order
        status: answered
        source_refs: [ref-codewhale-hooks-conditions, ref-codewhale-hooks-project, ref-codewhale-hooks-failure]
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hook-order
        status: answered
        source_refs: [ref-codewhale-hooks-conditions, ref-codewhale-hooks-project]
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hook-diagnostics
        status: answered
        source_refs: [ref-codewhale-hooks-diagnostics, ref-codewhale-hooks-config]
---

本章固定来源是 commit `431c4c6` 上的 `docs/HOOKS.md` 与 `docs/CONFIGURATION.md`。`docs/HOOKS.md` 自称当前实现的权威事件契约；`CONFIGURATION.md` 的 Hooks 段较旧，两者冲突处按本章“事件”一节并列说明。来源描述源码时点，不映射到某个 npm 发行版本。

Hook 是普通 shell 进程：Codewhale 在生命周期点启动它，通过环境变量与部分事件的 stdin JSON 传入上下文；三个事件可以改变后续行为，其余是观察者。Hook 不是 MCP server、不是 Skill、也不是插件包本身，但一个插件 bundle 可以携带 Hook 组件。

## 配置入口、作用域与信任 {#hook-entry-scope}

全局 Hook 写在 `~/.codewhale/config.toml` 的 `[hooks]` 表和 `[[hooks.hooks]]` 条目。`[hooks]` 控制全局开关、默认超时与工作目录；每个条目有 `event`、`command`、可选 `name`、`timeout_secs`、`background`、`continue_on_error` 与 `condition`。`command` 在 Unix 用 `sh -c`，Windows 用 `cmd /C`。`[hooks].default_timeout_secs` 一旦设置会**覆盖**每个 Hook 自己的 `timeout_secs`，不是只给缺省项补值；设为 0 会在加载时被拒绝，因为那会让每个匹配的闸门立刻超时并拒绝调用 [@ref-codewhale-hooks-config]。

项目可以携带 `.codewhale/hooks.toml`，形状相同，但只合并 `[[hooks]]`；项目文件不能改 `enabled`、`default_timeout_secs` 或 `working_dir`。因为 Hook 是可执行配置，项目 Hook 必须同时满足工作区信任与“精确文件批准”：`/hooks review` 查看命令与摘要，`/hooks approve DIGEST` 启用该字节。文件改动需要重新批准；`/hooks revoke` 阻断未来与排队中的启动，但不会停止已在运行的命令。批准的项目 Hook 追加在全局 Hook 之后 [@ref-codewhale-hooks-project]。

插件贡献的 Hook 也是同一合并路径：插件 Hook 在全局 Hook 之后、受信任项目 Hook 之前。前台 Hook 在启动进程前重查 Authority，后台 Hook 在入队前与出队时各查一次，因此排队中被撤销的 Hook 不会后来启动 [@ref-codewhale-hooks-scope]。

## 事件与时点 {#hook-events}

`docs/HOOKS.md` 列出 **16** 个事件：`session_start`、`session_end`、`turn_end`、`message_submit`、`tool_call_before`、`tool_call_after`、`mode_change`、`on_error`、`subagent_spawn`、`subagent_complete`、`shell_env`、`session_idle`、`session_error`、`waiting_for_user`、`session_busy`、`pre_compact`。观察者事件忽略结果；只有 `message_submit`、`tool_call_before`、`shell_env` 三个可以 steer [@ref-codewhale-hooks-events]。

| 事件 | 时点 | 能否 steer |
| --- | --- | --- |
| `session_start` / `session_end` | 引擎启动后第一次绘制前 / 优雅关闭时 | observer |
| `turn_end` | 一轮完成且 post-turn 状态更新后 | observer |
| `message_submit` | 提交文本进入历史或模型前 | 替换或阻断文本 |
| `tool_call_before` | 根代理每次工具调用执行前 | allow/deny/ask、改写输入、追加上下文 |
| `tool_call_after` | 每次工具结果结算后 | observer |
| `on_error` | 传输、容量、鉴权错误与工具失败 | observer |
| `subagent_spawn` / `subagent_complete` | 子代理开始 / 完成、失败或取消 | observer |
| `shell_env` | 每次 `exec_shell` 前 | 贡献环境变量 |
| `session_idle` / `session_busy` / `session_error` / `waiting_for_user` | 会话状态转换 | observer |
| `mode_change` | 每次 Plan/Work 转换 | observer |
| `pre_compact` | 压缩汇总与裁剪前 | observer |

这里存在一处来源冲突。`docs/CONFIGURATION.md` 的 Hooks 段仍写“十一个事件”，并说 `codewhale exec` 不触发 Hook；`docs/HOOKS.md` 的事件契约则列出 16 个，并明确 `codewhale exec --hooks` 可选择触发 `tool_call_before`（根代理调用）与 `shell_env`。本章按 `HOOKS.md` 自称的权威契约描述完整行为，同时保留旧文档的适用范围：没有 `--hooks` 的 headless exec、普通 CLI 子命令、app-server、ACP（仅前台 `tool_call_before`）与 workflow 工具内部不会触发全套 TUI 事件 [@ref-codewhale-hooks-config-doc] [@ref-codewhale-hooks-scope]。

`tool_call_before` 只覆盖根代理的调用；操作员 Hook 不跑子代理调用，插件 Hook 是否到达子代理调用源码未确定。跨子代理要阻断工具，应使用 `permissions.toml` 的 `deny` 规则。Fleet worker 子进程也从不触发操作员 Hook [@ref-codewhale-hooks-scope]。

## 输入：环境变量、stdin 与工作目录 {#hook-input}

Hook 继承启动 Codewhale 的进程环境，再加上该事件的 `DEEPSEEK_*` 变量。不是所有事件都收到同一组变量：`DEEPSEEK_SESSION_ID`、`DEEPSEEK_WORKSPACE`、`DEEPSEEK_MODEL`、`DEEPSEEK_MODE` 对除 `shell_env` 外的每个事件可用；`DEEPSEEK_MESSAGE` 给 `message_submit` 与 `subagent_*`，截断到 5000 字节；`DEEPSEEK_TOOL_NAME`、`DEEPSEEK_TOOL_CALL_ID`、`DEEPSEEK_TOOL_ARGS`、`DEEPSEEK_TOOL_RESULT`、`DEEPSEEK_TOOL_SUCCESS`、`DEEPSEEK_TOOL_EXIT_CODE`、`DEEPSEEK_TOOL_STATUS` 与 `DEEPSEEK_TOOL_EXECUTION_RECEIPT` 按工具相关事件提供。`DEEPSEEK_SESSION_ID` 形如 `sess_xxxxxxxx`，在同一 TUI 会话内稳定，跨工作区切换与信任决定仍保持 [@ref-codewhale-hooks-env]。

`shell_env` 是最窄的输入：只收到 `DEEPSEEK_TOOL_NAME` 与 `DEEPSEEK_TOOL_ARGS`，没有 session id、workspace、model 或 mode；因此 `mode` 条件在 `shell_env` 上会在加载时被拒绝。`message_submit`、`tool_call_before`、`turn_end`、`subagent_*`、会话状态事件与 `pre_compact` 还会收到 stdin JSON。`turn_end` 含 usage、totals、provider/model、turn id、status、duration 与 queued 数；`subagent_*` 只带 prompt/result 的有界预览，不寄完整提示或结果；`pre_compact` 带 trigger、message/token 数与 session/workspace [@ref-codewhale-hooks-steering]。

敏感内容处理偏保守：预览、工具参数/结果、错误消息、捕获的 stdout/stderr、替换文本与 steering 对象都有上限；拒绝回执不回显 stdin、Hook 环境、原始输出、命令行或解析后的路径。`/hooks list` 只显示截断到 60 字符的单行命令预览。`shell_env` 解析出的键名会写入 `~/.codewhale/audit.log`，值不写；但若配置了外部 sandbox backend，值本身会传给 backend [@ref-codewhale-hooks-config]。

工作目录默认是会话工作区，或 `[hooks].working_dir` 指定的目录。Hook 进程以该目录为 cwd；它继承的环境没有被过滤，所以应把 Hook 当成“在启动 Codewhale 的同一个 shell 里输入的命令”来信任。

## 输出、退出码与阻断 {#hook-output}

`message_submit` 在 exit 0 且 stdout 打印 `{"text":"..."}` 时替换文本；空 stdout 或没有 `text` 字段保持原文；`{"text":""}` 或超过 32,000 字符的替换是无效输出；exit 2 在进入历史或派发前阻断，结构化 `reason` 提供有界、脱敏的消息；其他非零退出按 `continue_on_error`，true 警告后继续，false 阻断。`background = true` 让该 Hook 只观察，仍收到 stdin，但不能改写或阻断 [@ref-codewhale-hooks-steering]。

`tool_call_before` 在 exit 0 时读 stdout JSON：`deny` 阻断并给模型权限拒绝结果；`ask` 在 Ask 与 Auto-Review 强制审批，Full Access 不会因 `ask` 降级；`updatedInput` 必须是序列化不超过 32 KiB 的对象并替换工具输入，最后一个匹配 Hook 胜；`additionalContext` 追加到工具结果。exit 2 是遗留硬拒绝，优先于 stdout。空 stdout、非 JSON 或没有 `decision` 都表示 allow。跨匹配 Hook 的优先级是“无判定且 strict” > deny > ask > allow [@ref-codewhale-hooks-steering]。

`shell_env` 的 stdout 是契约：逐行 `KEY=VALUE`，去掉前导 `export `，跳过注释与空行，去掉成对的首尾引号；后面的 Hook 覆盖前面的。空名、含空白/等号/控制字符/NUL 的名字、含 NUL 的值、超过 32 KiB 的值与单 Hook 累计超过 256 KiB 的输出会被丢弃并按键名记录，绝不让“Hook 打印了怪东西”变成 `exec_shell` 中止。`shell_env` 忽略 `background`，因为它的 stdout 必须在调用前可用 [@ref-codewhale-hooks-steering]。

前台 `tool_call_before` 若没有产生判定（超时、启动失败、strict 进程以非零退出但没有显式 JSON），且**该 Hook** 设了 `continue_on_error = false`，调用被拒绝。strict 是从实际运行的 Hook 读取，不是从事件读取；另一个宽松 Hook 的超时不会因为配置里还有 strict Hook 就拒绝。观察者事件的 stdout 一律丢弃，非零退出只记警告，不改变轮次、工具结果、子代理或错误 [@ref-codewhale-hooks-failure]。

## 顺序、并发、超时与条件 {#hook-order}

同一事件内按配置顺序运行；项目 Hook 追加在全局之后，因此在 `updatedInput` 平局时胜出；插件 Hook 位于全局之后、项目之前。`message_submit` 的多个 Hook 串行，每个看到前一个的输出。观察者事件通过一个有界 32 项队列和两个持久 worker 提交，终端事件循环不等待进程；队列满或派发器丢失会丢弃该观察者事件并给出事件特定错误提示。steering 事件保留闸门/变换语义：前台 `tool_call_before` 在引擎或工具 worker 上执行，`message_submit` 的同轮 steering 在阻塞 worker 上应用变换 [@ref-codewhale-hooks-project]。

超时同时适用于前台与后台：到期会杀掉整个进程组（Unix）或 Job Object（Windows），然后回收；前台结果变成 `success = false`、`exit_code = None`、空 stdout/stderr，并带超时错误；后台超时只记 warn。终止是尽力而为，保证的是 Codewhale 不再等待，而不是操作系统一定成功杀死。`shell_env` 总是前台，`background` 被忽略并记配置警告 [@ref-codewhale-hooks-config]。

条件决定一个 Hook 是否参与。`always` 匹配每次；`tool_name` 匹配精确工具名并支持 `*` glob，`bash`/`Bash`/`exec_shell` 视为同一 shell 工具的三个拼写；`tool_category` 匹配类别；`mode` 大小写不敏感，除 `shell_env` 外都可用；`exit_code` 只在事件实际观察到进程退出码时匹配，值是有符号 64 位整数；`all`/`any` 组合嵌套条件。引用事件不携带的上下文的条件、`timeout_secs = 0`、空 `command` 都在加载时被**逐条拒绝**，并在 `/hooks list` 的 configuration problems 中显示，避免一个永不匹配的 deny 闸门被误认为已武装 [@ref-codewhale-hooks-conditions]。

失败处理按事件类型不同。execute 路径的 `continue_on_error = false` 会停止该事件后续 Hook，但除 `tool_call_before` 外不回滚已触发的动作；结构化观察者事件总是继续下一个匹配 Hook。非零退出以 warn 记录 Hook 名、事件、退出码、耗时与通用失败类别，不持久化原始 stdout/stderr [@ref-codewhale-hooks-failure]。

## 诊断与生效时机 {#hook-diagnostics}

`/hooks` 或 `/hooks list` 列出按事件分组的全部配置 Hook：名称、脱敏命令预览、实际生效超时与条件；顶部显示 `[hooks].enabled`，被拒绝的条目列在 configuration problems 下并给原因。若 `[hooks].default_timeout_secs` 生效，列表显示覆盖后的值并说明覆盖来源；`default_timeout_secs = 0` 被拒绝后仍显示每个 Hook 自己的超时 [@ref-codewhale-hooks-diagnostics]。

`/hooks events` 列出事件名。改动全局 Hook 后，新会话或重新加载配置即可生效；项目 Hook 还需要 `/hooks review` 与 `/hooks approve DIGEST`，改文件要重新批准。`/hooks revoke` 阻止未来与排队中的启动，但不杀已在运行者。插件 Hook 由插件状态或 `/plugin reload` 重建，并在启动前重查 Authority [@ref-codewhale-hooks-config]。

“Hook 没跑”按层排查：`[hooks].enabled` 是否关闭；事件名是否拼对；条件是否被加载期拒绝；项目文件是否未批准；插件是否已信任且启用；命令在该工作目录下能否手动执行。若 Hook 跑了但结果不对，先确认它是 observer 还是 steering，再看它是否设了 `background`（后台没有判定），最后检查超时与 `continue_on_error` 的实际值 [@ref-codewhale-hooks-diagnostics]。
