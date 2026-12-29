---
schema_version: 3
record_kind: production
edition_id: jcode-cli-custom_agents-v1
harness_id: jcode
topic: custom_agents
title: "jcode CLI 的自定义 Agent：角色、Swarm 调用、模型覆盖与边界"
sections:
  - section_id: agents-entry
    surface_ids: [cli]
    source_refs: [ref-jcode-config-agent-defaults, ref-jcode-runtime-commands]
  - section_id: agents-format
    surface_ids: [cli]
    source_refs: [ref-jcode-swarm-doc, ref-jcode-config-agents, ref-jcode-swarm-tool]
  - section_id: agents-roles
    surface_ids: [cli]
    source_refs: [ref-jcode-swarm-doc, ref-jcode-runtime-commands, ref-jcode-llms]
  - section_id: agents-invocation
    surface_ids: [cli]
    source_refs: [ref-jcode-swarm-doc, ref-jcode-swarm-tool, ref-jcode-runtime-commands]
  - section_id: agents-overrides
    surface_ids: [cli]
    source_refs: [ref-jcode-config-agents, ref-jcode-config-agent-defaults, ref-jcode-agent-models]
  - section_id: agents-limits
    surface_ids: [cli]
    source_refs: [ref-jcode-swarm-doc, ref-jcode-config-agent-defaults]
  - section_id: agents-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-swarm-doc, ref-jcode-runtime-commands, ref-jcode-swarm-tool]
questions:
  - question_id: agents.entry
    answers:
      - surface_ids: [cli]
        section_id: agents-entry
        status: partial
        source_refs: [ref-jcode-config-agent-defaults, ref-jcode-runtime-commands]
  - question_id: agents.format
    answers:
      - surface_ids: [cli]
        section_id: agents-format
        status: unknown
        source_refs: [ref-jcode-swarm-doc, ref-jcode-swarm-tool]
  - question_id: agents.roles
    answers:
      - surface_ids: [cli]
        section_id: agents-roles
        status: answered
        source_refs: [ref-jcode-swarm-doc, ref-jcode-runtime-commands]
  - question_id: agents.invocation
    answers:
      - surface_ids: [cli]
        section_id: agents-invocation
        status: answered
        source_refs: [ref-jcode-swarm-tool, ref-jcode-runtime-commands]
  - question_id: agents.overrides
    answers:
      - surface_ids: [cli]
        section_id: agents-overrides
        status: answered
        source_refs: [ref-jcode-config-agents, ref-jcode-agent-models]
  - question_id: agents.limits
    answers:
      - surface_ids: [cli]
        section_id: agents-limits
        status: answered
        source_refs: [ref-jcode-swarm-doc, ref-jcode-config-agent-defaults]
  - question_id: agents.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: agents-diagnostics
        status: partial
        source_refs: [ref-jcode-swarm-doc, ref-jcode-runtime-commands]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `docs/SWARM_ARCHITECTURE.md`、`crates/jcode-app-core/src/tool/communicate.rs`（注册名为 `swarm` 的工具）、`crates/jcode-config-types/src/lib.rs`、`crates/jcode-base/src/config/default_file.rs`、`crates/jcode-base/src/session/agent_models.rs` 与 `docs/RUNTIME_COMMANDS.md`。官网 `https://jcode.sh/docs` 与 `llms.txt` 只把 Swarm 作为产品能力介绍，没有定义文件格式。结论是源码级，不对应具体发布版本。

## 在哪里定义 Agent {#agents-entry}

本提交**没有用户可写的 Agent 定义文件**：没有 `.jcode/agents/` 目录扫描，没有 agent manifest，也没有按名字加载的指令文件。用户能定义的是“辅助 Agent 的默认策略”，位置在 `~/.jcode/config.toml` 的 `[agents]` 表；可用键包括 `swarm_model`、`swarm_model_selection`、`swarm_model_allowlist`、`swarm_effort`、`swarm_root_effort`、`swarm_spawn_mode`、`swarm_max_concurrent_agents` 等 [@ref-jcode-config-agent-defaults]。

运行期还有两个作用域入口：会话级 `/agents` 命令与结构化 `runtime_command agents` 可以读取“全局默认 + 会话覆盖”，并把策略持久化到相应作用域；`subagent_model` 单独控制被生成 worker 的模型策略 [@ref-jcode-runtime-commands]。会话覆盖保存在会话元数据，不写回 `config.toml`。

因此“自定义 Agent”在 jcode 中的实际含义是：选择固定角色（coordinator/worker 或 review/judge/memory/ambient）的模型与生成方式，而不是写一份新的角色提示。源码没有插件或项目目录提供 Agent 定义的入口。

## 定义格式与字段 {#agents-format}

没有找到 Agent 定义文件的格式。检查过的直接入口包括：

- `~/.jcode/config.toml` 的 `[agents]` 表：只有模型、努力度、生成模式、并发上限、watchdog 等策略键，没有 `name`、`description`、`instructions`、`tools` 这类角色定义字段 [@ref-jcode-config-agents]；
- 项目 `.jcode/`：固定源码只识别 `mcp.json`、`skills/`、`prompt-overlay.md`、`preferred-tools.md`、`system-prompt.md`、`swarm-prompt.md` 等，没有 `agents/`；
- `swarm` 工具 schema：生成 worker 时接收 `label`、`prompt`、`tasks`、`working_dir`、`spawn_mode`、可选 `model`，这些是**一次生成参数**，不是可复用的 Agent 定义 [@ref-jcode-swarm-tool]。

`prompt` 在生成时是“额外上下文”，任务的权威来源是 `label` 对应的 todo lane；`tasks` 会作为有序待办写入该 lane [@ref-jcode-swarm-doc]。所以即使把同一段 prompt 重复使用，也不会形成命名角色或继承链。

结论：`agents.format` 记为 unknown，而不是“格式为空”。源码能证明没有定义文件机制，但没有官方声明说“永不支持自定义 Agent 定义”；一旦后续提交加入该机制，本节需重查。

## 主代理、子代理与特殊角色 {#agents-roles}

官网索引把 Swarm 描述为“单仓库内的多代理协调” [@ref-jcode-llms]。Swarm 是**一层扇出**：只有 root 会话可以生成 agent，worker 不能再生一代；root 首次在仓库中生成时深度为 0。生成关系由 `report_back_to_session_id` 表示，子会话向父会话汇报，沿该链可重建祖先与深度 [@ref-jcode-swarm-doc]。

角色分工：

- **Coordinator**：root 会话担任，拥有每个 swarm 唯一的共享 plan，负责提议审批与任务分配；它不做合并 [@ref-jcode-swarm-doc]。
- **Worker/agent**：执行分配的任务，可发 DM、子树广播、提议 plan 更新，但不能生成新 agent [@ref-jcode-swarm-doc]。
- **Worktree manager**：按 worktree 范围负责集成；这是协调角色，不是独立的定义文件 [@ref-jcode-swarm-doc]。

另外四个“特殊角色”由运行期命令列出：`review`、`judge`、`memory`、`ambient`，各自可设模型策略；`agents [global] [swarm|review|judge|memory|ambient] [model|inherit]` 读写这些策略。`review`/`judge`/`subagent` 命令会真实启动独立的 swarm worker 会话并返回结构化的 spawned-session 元数据 [@ref-jcode-runtime-commands]。旧的“直接 subagent 工具”不再注册，只保留运行期命令入口 [@ref-jcode-runtime-commands]。

原生实现与扩展实现的区分：以上全部由宿主二进制原生实现；固定来源没有第三方扩展提供 Agent 角色的 API。

## 显式调用与自动委派 {#agents-invocation}

用户显式入口：

- `/review` 或 `/test` 打开一次性 review 会话；`/subagent`、`runtime_command subagent` 启动一个独立 worker [@ref-jcode-runtime-commands]；
- `/agents` 查看或设置角色策略，不启动 agent [@ref-jcode-runtime-commands]；
- `swarm` 工具的 `spawn` 动作在会话内生成 worker，`label` 必填且非空 [@ref-jcode-swarm-tool]。

模型自动委派的条件：root 在拥有 `swarm` 工具、且一轮工作超过五分钟后仍少于两个活跃 worker 时，会在下一个可用工具边界收到一次性提醒，询问是否用并行 worker；它只提醒，不自行启动，也不打断工具 [@ref-jcode-swarm-doc]。除此之外，是否生成由模型决定，源码没有“任务复杂度阈值”或自动选择角色的规则。

选择规则体现在 plan：coordinator 决定 scope 与 worktree，worker 的 lane 在生成前已铺好，spawn prompt 只是补充 [@ref-jcode-swarm-doc]。worker 完成后，其输出尾部会自动转交 owner；空闲的“无 prompt 生成”和没有 report-back owner 的用户会话不产生完成投递 [@ref-jcode-swarm-doc]。

## 模型、工具、权限与沙箱覆盖 {#agents-overrides}

模型策略有两层：

1. 全局 `[agents]`：`swarm_model` 留空或 `inherit`/`coordinator` 表示继承生成者模型；设具体模型则改 worker 默认。`swarm_model_selection` 默认 false，只有显式开启且 `swarm_model_allowlist` 列出精确 route 时，`swarm` 工具 schema 才出现 `model` 字段，枚举值就是 allowlist [@ref-jcode-config-agents]。
2. 会话覆盖：每个会话的 `review`/`judge`/`memory`/`ambient`/`swarm` 覆盖保存在独立的会话 sidecar 文件，文件名为会话 ID 加 `.agent-models.meta`，解析顺序是“会话值优先，否则全局默认”；`inherit` 是显式值，不会退化成“用全局” [@ref-jcode-agent-models]。

努力度：`swarm_effort` 控制 worker，缺省 `low`；`swarm_root_effort` 控制 swarm 模式下的 root，缺省或非法值也是 `low`，两者互不影响 [@ref-jcode-config-agent-defaults]。worker 不能通过工具自行选择努力度。

工具与权限：固定来源没有 per-agent 工具 allowlist 或沙箱字段。生成参数里只有 `working_dir` 与 `spawn_mode`；`spawn_mode` 可取 `inline`、`visible`、`headless`、`auto`，按次覆盖全局 `agents.swarm_spawn_mode` [@ref-jcode-config-agent-defaults]。继承关系因此是“全局默认 → 会话覆盖 → 单次生成参数”，没有独立的 agent 级权限继承链。

## 并发、递归、持续时间与上下文边界 {#agents-limits}

- **递归**：一层扇出，worker 不能再生成，构造上限制了深度 [@ref-jcode-swarm-doc]。
- **并发**：`swarm_max_concurrent_agents` 默认 32，是 RAM 安全预算；完成/停止的 worker 释放槽位；`0` 关闭该软限制，只剩每个 swarm 绝对硬上限 1000。环境变量 `JCODE_SWARM_MAX_CONCURRENT_AGENTS` 可覆盖 [@ref-jcode-config-agent-defaults]。
- **停滞**：`swarm_stall_after_secs` 默认 600；运行中的 worker 若在这么久内没有流式 token、工具事件或任务心跳，且当前没有工具在执行，会被标记为 stalled 并通知 coordinator 一次；`0` 关闭 watchdog，`swarm_stall_nudge=true` 还会给 worker 发提醒 [@ref-jcode-config-agent-defaults]。
- **持续时间**：固定来源没有总的运行时长上限或单 worker 超时；只有上面的停滞检测与 plan 的 task 控制。
- **上下文**：worker 有独立会话与 todo lane；协调者读取 worker 有“状态快照 / 摘要 / 全上下文”三档，全上下文读取被明确建议少用以免膨胀 [@ref-jcode-swarm-doc]。
- **停止权限**：agent 可停止自己子树内的成员；停止子树外的用户会话需要 `force=true` [@ref-jcode-swarm-doc]。

## 诊断与委派失败定位 {#agents-diagnostics}

可观察入口：

- `swarm` 工具的 `status`、`list`、`summary`、`plan_status`、`await_members` 动作，分别读成员状态、目录、活动摘要、plan 和等待完成；`await_members` 返回的 ID 可写入 `todo.waiting_on` [@ref-jcode-swarm-tool]。
- TUI 的 swarm info 与 plan info 组件从事件流实时更新，节点显示 idle/running/blocked 与当前任务，plan 节点显示 owner、scope、状态与 checkpoint [@ref-jcode-swarm-doc]。
- `runtime_command swarm` 做 status/on/off/toggle；`runtime_command agents` 显示全局与会话策略，`subagent_model` 显示或设置 worker 模型策略 [@ref-jcode-runtime-commands]。

委派失败常见根因：模型试图从 worker 再生成（被一层扇出规则拒绝）；`spawn` 缺 `label`；请求的 `model` 不在 allowlist 因而不在 schema 中；并发槽位已满；worker 长时间无事件被标 stalled。源码没有“为什么这个 agent 没被选中”的 trace 或 dry-run，故本问题只记为部分回答。

权限失败的另一条线索是停止操作：对非自己子树的会话不带 `force` 会被拒绝，错误来自成员关系而非工具 schema [@ref-jcode-swarm-doc]。
