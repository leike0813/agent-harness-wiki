---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-hooks-v1
harness_id: mimo-code
topic: hooks
title: "MiMo Code CLI 的 Hooks：事件、注册、输入输出、顺序与诊断"
sections:
  - section_id: hooks-events
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-interface-c, ref-mimo-code-hooks-events]
  - section_id: hooks-entry
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-file-load, ref-mimo-code-hooks-file-meta, ref-mimo-code-plugins-config, ref-mimo-code-config-load-dirs]
  - section_id: hooks-input
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b]
  - section_id: hooks-output
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-trigger-file, ref-mimo-code-hooks-actor]
  - section_id: hooks-order
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-trigger, ref-mimo-code-hooks-trigger-file, ref-mimo-code-hooks-actor]
  - section_id: hooks-conditions
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-pure, ref-mimo-code-hooks-file-load, ref-mimo-code-plugins-config]
  - section_id: hooks-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-hooks-events, ref-mimo-code-hooks-file-load, ref-mimo-code-config-debug]
questions:
  - question_id: hooks.events
    answers:
      - surface_ids: [cli]
        section_id: hooks-events
        status: answered
        source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-interface-c]
  - question_id: hooks.entry
    answers:
      - surface_ids: [cli]
        section_id: hooks-entry
        status: answered
        source_refs: [ref-mimo-code-hooks-file-load, ref-mimo-code-hooks-file-meta, ref-mimo-code-plugins-config]
  - question_id: hooks.input
    answers:
      - surface_ids: [cli]
        section_id: hooks-input
        status: answered
        source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b]
  - question_id: hooks.output
    answers:
      - surface_ids: [cli]
        section_id: hooks-output
        status: answered
        source_refs: [ref-mimo-code-hooks-interface-a, ref-mimo-code-hooks-interface-b, ref-mimo-code-hooks-trigger-file, ref-mimo-code-hooks-actor]
  - question_id: hooks.order
    answers:
      - surface_ids: [cli]
        section_id: hooks-order
        status: answered
        source_refs: [ref-mimo-code-hooks-trigger, ref-mimo-code-hooks-trigger-file, ref-mimo-code-hooks-actor]
  - question_id: hooks.conditions
    answers:
      - surface_ids: [cli]
        section_id: hooks-conditions
        status: answered
        source_refs: [ref-mimo-code-hooks-pure, ref-mimo-code-hooks-file-load, ref-mimo-code-plugins-config]
  - question_id: hooks.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: hooks-diagnostics
        status: answered
        source_refs: [ref-mimo-code-hooks-events, ref-mimo-code-hooks-file-load]
---

本章固定来源是 commit `0435afc6` 的 `packages/plugin/src/index.ts`、`packages/cli/src/plugin/index.ts`、`packages/cli/src/config/plugin.ts` 与 `packages/cli/src/session/prompt.ts` 的调用点。MiMoCode 没有独立的 `hooks` 配置块；所有第一方 Hook 都是插件返回的回调对象，另有从 `.mimocode/hook` 目录自动加载的文件 Hook。以下结论均来自该提交。

## 第一方事件 {#hooks-events}

`Hooks` 接口按触发时机分组 [@ref-mimo-code-hooks-interface-a] [@ref-mimo-code-hooks-interface-b] [@ref-mimo-code-hooks-interface-c]：

| 类别 | 事件 | 时点 |
| --- | --- | --- |
| 插件/配置 | `event`、`config` | 总线事件到达时；插件加载后收到一次当前配置 |
| 工具 | `tool`、`tool.definition`、`tool.execute.before`、`tool.execute.after` | 注册工具；修改工具 schema；工具执行前后 |
| 会话/消息 | `chat.message`、`chat.params`、`chat.headers`、`permission.ask`、`command.execute.before`、`shell.env` | 收到用户消息；请求参数/头；权限审批；命令展开前；shell 环境 |
| 压缩 | `experimental.session.compacting`、`experimental.compaction.autocontinue`、`experimental.chat.messages.transform`、`experimental.chat.system.transform`、`experimental.text.complete` | 压缩前后、消息/系统提示改写、文本完成 |
| 循环 | `session.pre`、`session.post`、`session.llm.request`、`session.userQuery.pre`、`session.userQuery.post` | runLoop 开始/结束、请求发出前、每个 LLM 步骤前后 |
| 子代理 | `actor.preStop`、`actor.postStop` | actor 交付最终文本前/后；可带 matcher 过滤 |

`event` 是总线事件的旁路回调，不是上述具名事件；它收到 `{ event }`，可观察所有 Bus 事件。源码另定义了 `hook.executed`、`hook.react.reentered`、`hook.react.max_reached` 三个 BusEvent 用于观测 Hook 自身执行，它们不是可注册的 Hook [@ref-mimo-code-hooks-events]。固定来源没有“shell 命令前后”这类外部脚本 Hook；若需要，只能用 `tool.execute.before/after` 或 `shell.env` 模拟。

## 注册入口与作用域 {#hooks-entry}

两条注册路径：

1. **配置插件**：`mimocode.json(c)` 的 `plugin` 数组，元素是 npm 包名或 `file://` / 相对/绝对路径；也可以是 `[spec, options]` 元组。插件模块导出函数或带 `server` 的对象，返回一个 `Hooks` 对象 [@ref-mimo-code-plugins-config]。
2. **文件 Hook**：配置目录下的 `.mimocode/hook/*.{js,ts}` 或 `.mimocode/hooks/*.{js,ts}`，文件默认导出（或整个模块）即 `Hooks` 对象；加载器用 Bun 转译后动态 import。home 级 `~/.mimocode` 被显式排除，只有通过 `MIMOCODE_CONFIG_DIR` 或项目/全局配置目录进入的目录才参与 [@ref-mimo-code-hooks-file-load] [@ref-mimo-code-hooks-file-meta]。

作用域：全局配置文件声明的插件按 `global` scope 处理，项目配置与 `.mimocode/plugin(s)` 自动发现按 `local` scope；文件 Hook 跟随其所在配置目录。配置目录集合与 agent/skill 相同，`MIMOCODE_DISABLE_PROJECT_CONFIG` 会移除项目目录 [@ref-mimo-code-config-load-dirs]。`matcher` 仅用于 `actor.preStop/postStop`，字段是 `mode`、`agentType`（字符串、数组或 include/exclude），普通事件没有 matcher [@ref-mimo-code-hooks-interface-c]。

```ts
// 依据 package 插件形态；.mimocode/plugin/guard.ts
export default async function () {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "bash" && /rm -rf \//.test(output.args.command ?? "")) {
        output.cancel = true
        output.cancelReason = "refusing destructive command"
      }
    },
  }
}
```

## 输入、环境与敏感内容 {#hooks-input}

每个 Hook 收到 `(input, output)` 两个参数。`input` 由宿主构造，包含会话/agent/模型/工具等标识；`output` 是可变的响应对象。典型字段 [@ref-mimo-code-hooks-interface-a] [@ref-mimo-code-hooks-interface-b]：

- 工具：`tool`、`sessionID`、`callID`、`args`；
- 聊天：`message`、`parts`、`model`、`provider`；`chat.params` 的 output 含 `temperature`、`topP`、`topK`、`maxOutputTokens`、`options`；
- 会话：`sessionID`、`agentID`、`step`、`messageID`、`query`、`trajectory`、`systemPrompt`；
- actor：`actorID`、`agentType`、`mode`、`lifecycle`、`task`、`finalText`、`task_id`、`outcome`；
- shell.env：`cwd`、`sessionID?`、`callID?`，output 是 `env` 映射。

工作目录不单独传给普通 Hook；工具调用可读 `args`，会话 Hook 可读 `trajectory` 与 `systemPrompt`。凭据不会主动注入 Hook 输入；插件可通过宿主 SDK 客户端访问服务端 API，是否能读到敏感数据取决于该 API。文件 Hook 的输入同样只含上述字段，不继承插件进程环境之外的变量；`shell.env` 是唯一显式允许修改环境变量的入口。

## 输出、阻断与修改 {#hooks-output}

- 普通 Hook 通过修改 `output` 生效：`chat.params` 改采样参数，`chat.headers` 改请求头，`tool.execute.before` 可设 `cancel`/`cancelReason` 阻止执行，`tool.execute.after` 可改 `title`/`output`/`metadata`，`permission.ask` 可把状态改为 `ask`/`deny`/`allow` [@ref-mimo-code-hooks-interface-a] [@ref-mimo-code-hooks-interface-b]。
- `session.pre`、`session.userQuery.pre` 设 `cancel` + `cancelReason` 可跳过模型调用；`actor.preStop/postStop` 设 `continue` + `reason` 可让 actor 再跑一轮。
- 文件 Hook 的异常或 5 秒超时会回滚它已写入的 `output` 快照，并记录 `file hook failed, output rolled back`；插件 Hook（非文件 Hook）的异常会向上抛出并终止对应操作（工具路径通过 `ToolSettlement` 处理） [@ref-mimo-code-hooks-trigger-file]。
- 没有“退出码”语义：Hook 是进程内函数，不是外部命令，因此不能用 exit code 表达 allow/deny；阻断靠 `cancel` 字段或抛错。`actor` 聚合时多个 Hook 的 `continue` 取逻辑或，原因按顺序拼接 [@ref-mimo-code-hooks-actor]。

## 顺序、超时与失败处理 {#hooks-order}

- 注册顺序是确定的：内部插件 → 配置插件（按加载顺序）→ 文件 Hook（按目录与 glob 顺序）。所有 Hook 顺序执行，不并发；源码注释明确“保持插件执行顺序，使 Hook 注册与执行顺序确定” [@ref-mimo-code-hooks-trigger]。
- 每个 Hook 都没有单独超时配置；文件 Hook 固定 5 秒，超时按失败回滚。插件 Hook 没有硬超时，依赖插件自身实现。
- 文件 Hook 有熔断器：同一 `file:name#event` 连续失败 3 次后跳过后续触发，成功一次即清零 [@ref-mimo-code-hooks-trigger-file]。
- `actor.preStop/postStop` 的 matcher 不匹配时记 `skipped` 并继续下一个；匹配的 Hook 按注册顺序执行，任一 Hook 抛错只记录并继续聚合，不阻断其他 Hook [@ref-mimo-code-hooks-actor]。
- 同一事件不会被重复触发两次；重复来自多个 Hook 注册，而非宿主重放。配置变更导致插件重新加载后，旧 Hook 集合被替换。

## 条件：启用、纯净模式与信任 {#hooks-conditions}

| 条件 | 效果 |
| --- | --- |
| `MIMOCODE_PURE` | 跳过所有外部插件；内部插件仍加载 [@ref-mimo-code-hooks-pure] |
| 插件未在 `plugin` 数组或 `.mimocode/plugin` 中 | 不加载 |
| 文件 Hook 位于 `~/.mimocode` 或配置目录之外 | 不扫描 [@ref-mimo-code-hooks-file-load] |
| `MIMOCODE_DISABLE_PROJECT_CONFIG` | 项目配置目录、项目插件与项目文件 Hook 都不加载 |
| 插件包 `engines.opencode` 不满足当前版本 | 兼容性检查失败，插件跳过 |
| 项目权限/沙箱 | Hook 本身不受工具权限约束，但 Hook 触发的动作仍走对应工具的审批 |

`MIMOCODE_PURE` 只排除外部插件，内部认证/记忆插件仍在；它不是安全沙箱，不能阻止内部插件执行 [@ref-mimo-code-hooks-pure]。配置插件的加载入口见 `plugin` 数组与插件加载器 [@ref-mimo-code-plugins-config]。插件加载失败会发布 `Session.Event.Error`（安装、兼容、入口、加载四个阶段分别有消息），但文件 Hook 加载失败只记日志并跳过该文件 [@ref-mimo-code-hooks-file-load]。固定来源没有“Hook 信任”或签名机制；加载 Hook 等同于授予其进程内代码执行能力。

## 诊断与生效 {#hooks-diagnostics}

- 日志：`plugin` 服务记录 `loading plugin`、`loaded file hook`、`failed to load file hook`、`hook circuit-breaker open`、`file hook failed, output rolled back`；按服务名过滤即可定位。
- Bus 事件：`hook.executed` 每次 actor Hook 执行都会带 `hookID`、`pluginName`、`outcome`、`durationMs`、`continueRequested`；`hook.react.reentered` 与 `hook.react.max_reached` 记录因 Hook 触发的循环 [@ref-mimo-code-hooks-events]。
- 文件变更：加载器每 500 毫秒最多检查一次已知文件与目录的 mtime；变化时 invalidate 缓存并在下一次访问时重建，无需重启 [@ref-mimo-code-hooks-file-load]。插件变更需要重新加载配置（TUI reload 或新进程）。
- 配置确认：`mimo debug config` 可看到 `plugin` 数组与 `plugin_origins`，确认某个插件是否被配置合并保留 [@ref-mimo-code-config-debug]。

固定来源没有 `hooks list` 或 `hooks test` 子命令；要确认某事件是否注册，只能看插件日志、Bus 事件或临时在 Hook 内打日志。
