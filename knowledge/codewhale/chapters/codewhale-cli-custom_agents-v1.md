---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-custom_agents-v1
harness_id: codewhale
topic: custom_agents
title: "Codewhale CLI 的自定义 Agent：成员层、角色、委派、覆盖与诊断"
sections:
  - section_id: agent-definitions
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-roster, ref-codewhale-agents-profile-dirs, ref-codewhale-agents-profile-keys, ref-codewhale-agents-diagnostics]
  - section_id: agent-roles-identity
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-roster, ref-codewhale-agents-roles]
  - section_id: agent-invocation
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-dispatch, ref-codewhale-agents-roles]
  - section_id: agent-overrides
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-profile-keys, ref-codewhale-agents-role-models, ref-codewhale-agents-roster]
  - section_id: agent-limits
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-concurrency, ref-codewhale-agents-limits]
  - section_id: agent-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-agents-diagnostics, ref-codewhale-agents-roster, ref-codewhale-agents-concurrency]
questions:
  - question_id: agents.entry
    answers:
      - surface_ids: [cli]
        section_id: agent-definitions
        status: answered
        source_refs: [ref-codewhale-agents-roster, ref-codewhale-agents-profile-dirs]
  - question_id: agents.format
    answers:
      - surface_ids: [cli]
        section_id: agent-definitions
        status: answered
        source_refs: [ref-codewhale-agents-profile-keys, ref-codewhale-agents-diagnostics]
  - question_id: agents.roles
    answers:
      - surface_ids: [cli]
        section_id: agent-roles-identity
        status: answered
        source_refs: [ref-codewhale-agents-roles, ref-codewhale-agents-roster]
  - question_id: agents.invocation
    answers:
      - surface_ids: [cli]
        section_id: agent-invocation
        status: answered
        source_refs: [ref-codewhale-agents-dispatch, ref-codewhale-agents-roles]
  - question_id: agents.overrides
    answers:
      - surface_ids: [cli]
        section_id: agent-overrides
        status: answered
        source_refs: [ref-codewhale-agents-profile-keys, ref-codewhale-agents-role-models]
  - question_id: agents.limits
    answers:
      - surface_ids: [cli]
        section_id: agent-limits
        status: answered
        source_refs: [ref-codewhale-agents-concurrency, ref-codewhale-agents-limits]
  - question_id: agents.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: agent-diagnostics
        status: answered
        source_refs: [ref-codewhale-agents-diagnostics, ref-codewhale-agents-roster]
---

本章固定来源是 commit `431c4c6` 上的 `docs/SUBAGENTS.md`、`crates/engine/src/fleet/roster.rs` 与 `crates/engine/src/fleet/profile.rs`。这些来源描述源码级行为，未映射到某个 npm 发行版本。

Codewhale 把“主代理之外的委派工作”统一到 Fleet 角色与子代理运行时：主会话自身仍是普通 Engine 会话，子代理使用同一套 `Engine::run_turn`、工具注册表、审批收件箱与会话记录，但拿到的 `ChildGrant` 会在最终执行边界收窄文件、shell、网络、桌面与后代深度权限。所谓“自定义 Agent”主要是 Fleet roster 里的成员定义与保存的 profile；角色的内置提示与权限预设由运行时提供 。

## 定义入口与文件格式 {#agent-definitions}

自定义 Agent 来自一个按 id 合并的多层 roster。层序从高到低是：工作区 profile、个人 profile、`config.toml` 的 `[fleet.profiles]`、插件贡献 profile、内置成员、Claude Code agent 文件。工作区与个人 profile 目录分别是项目根的 `.codewhale/agents/` 和 `$CODEWHALE_HOME/agents/`；Claude 文件来自项目根的 `.claude/agents/` 与用户主目录的 `~/.claude/agents/`，只填补其他层没有定义的 id [@ref-codewhale-agents-roster] [@ref-codewhale-agents-profile-dirs]。

项目级 profile 只有在文件夹受信任后才加入 roster；`--no-project-config` 让整个项目层退出。读取工作区目录会拒绝符号链接逃逸；同目录中 TOML 与 Markdown 文件必须名称唯一，重复 id 作为一个组失败，而不是让文件名排序先到者胜出。无法读取的工作区目录会退化为内置加配置层，并留下日志。被更高层取代的定义会保留 ShadowedProfile 记录，在 roster 视图和 doctor 中可见，避免“改了却不生效”无声发生 [@ref-codewhale-agents-roster]。

TOML profile 的一级字段包括 `id`、`name`、`display_name`、`description`、`role_hint`、`base_role`、`persona`、`loadout`、`model`、`provider`、`reasoning_effort`、`whale`、`instructions`、`tools`、`permissions`。`model` 兼容 `model_hint` 与 `model_id` 别名；`reasoning_effort` 兼容 `thinking` 与 `reasoning`；`instructions` 目前只有 `text`；`tools` 目前只有 `posture`；`permissions` 只有 `allow_shell`、`trust`、`approval_required`。未知字段被拒绝 [@ref-codewhale-agents-profile-keys]。

最小完整示例，依据个人 profile 段：

```toml
# ~/.codewhale/agents/reasoner.toml
id = "reasoner"
description = "Read-only design reviewer"
base_role = "explore"
provider = "openrouter"
model = "qwen/qwen3.7-plus"
reasoning_effort = "high"

[instructions]
text = "Inspect the design and list concrete risks."

[tools]
posture = "read-only"

[permissions]
allow_shell = false
trust = false
```

Markdown profile 使用 `SKILL.md` 同款 YAML frontmatter：`name` 映射 id，`description` 映射描述，正文映射角色指令，`tools` 映射最接近的角色姿态，`model` 是模型提示；`color` 是装饰性字段并被忽略。其他键会改变 Codewhale 无法复现的行为，因此该文件成为加载问题而不是被静默采用。Markdown agent 不能授予 shell 或 trust，只有 `.codewhale/agents/*.toml` 能做到这两类权限声明 [@ref-codewhale-agents-diagnostics]。

## 角色体系：主代理、子代理与内置姿态 {#agent-roles-identity}

角色是子代理的“工作姿态”，不是一个独立进程类型。`agent` 工具的 `type` 字段选择 `general`、`explore`、`planner`、`reviewer`、`implement`、`test`、`advisor` 或 `custom`；`agent_type` 是兼容别名。`general` 是默认，可读写、联网、跑 shell；`explore`、`planner`、`reviewer`、`test`、`advisor` 默认不带工作区写权限；`custom` 继承父级姿态并由显式工具列表收窄 [@ref-codewhale-agents-roles]。

每个角色都有别名，大小写不敏感，例如 `worker`/`default`/`general-purpose` 映射 `general`，`scout`/`explorer` 映射 `explore`，`builder`/`implementer` 映射 `implement`，`verifier`/`verify` 映射 `test`。未知值产生列出可接受集合的错误，模型下一轮可自行纠正。旧拼写只作为持久化/反序列化兼容适配器，新提示与新配置应使用 Fleet 名称 [@ref-codewhale-agents-roles]。

主代理不是 roster 里的一个可委派成员；它运行当前会话自己的模型、Provider 与角色提示。保存的 profile 既可用于 `agent` 启动，也可由 `/fleet` 协调器选择为成员。ACP 外部 agent（例如某编辑器的 agent harness）由 `/agents edit` 单独管理并运行该 harness 自己的认证与适配器，不属于这套内置角色预设；它的 profile 来源与 Fleet 成员是两件事 [@ref-codewhale-agents-roster]。

权限上，角色只是 `ChildGrant` 的预设。实际授权是角色预设与父级派生的运行时 profile 取交集：`files`、`shell`、`network`、`desktop`、工具 `surface`、调用方显式 `scope` 与剩余 `spawn` 深度。拒绝列表取并集，`inherit_disallowed_tools: false` 不能丢掉操作员或祖先的拒绝。子代理永远不继承桌面或计算机控制工具；恢复保存的 worker 时，还会把其保存姿态与当前调用者姿态再交一次 [@ref-codewhale-agents-roles]。

## 显式调用与自动委派 {#agent-invocation}

用户面向的入口有三类：`/fleet` 把当前对话交给协调器决定谁调查、实现与验证；`codewhale fleet run tasks.json` 从 shell 启动持久化任务；`/agents` 或 `codewhale agents` 用于浏览和保存 profile，而不是直接开一个子代理。单个子代理由模型调用 `agent` 工具启动，用户通常用自然语言要求并行调查或实现即可 [@ref-codewhale-agents-dispatch]。

`agent` 的启动字段分为四组：启动与路由 `action`、`prompt`、`type`、`profile`、`name`、`model`、`model_strength`、`thinking`；范围与产出 `worktree`、`cwd`、`write_authority`、`write_roots`、`exact_files`、`coordination_contracts`、`deliverables`、`expected_artifact`；协调与恢复 `agent_id`、`agent_ids`、`all_parked`、`message`、`until`、`detached`、`resume_from`；查看 `detail`、`offset`、`limit`。`start` 必须带 `prompt`；`message` 必须有目标与消息；`followup` 必须且只能选一种目标形式 [@ref-codewhale-agents-dispatch]。

自动委派由主代理决定。父级给子代理一个聚焦任务，得到 `agent_id`、交付物与有效限制；子代理在后台运行，完成后通过 Engine 收件箱回到父级，并可唤醒父级再跑一轮普通回合。父级的普通回复不会杀掉健康子代理；显式中断或取消才是权威。`detached: true` 让子树不随父级回合取消，但不移除子预算或 headless 宿主的截止时间 [@ref-codewhale-agents-dispatch]。

选择角色的规则是“任务语义 + 父级姿态上限”。只读父级可以委派 `implement`，但子代理的实际写、网络、shell 与工具权限仍被父级实时姿态夹住；角色名与 `read_only` 标记不能授予调用者本来没有的 shell。`/fleet` 的成员选择按精确 id、唯一用户名、唯一语义角色、精确模型 id 或 `route:provider/model` 解析，多个匹配时报歧义并给出候选，不会默默选第一个 [@ref-codewhale-agents-roles]。

## 覆盖：模型、Provider、工具、权限与沙箱 {#agent-overrides}

模型覆盖有明确优先级：显式保存 profile 胜出；其次是 `config.toml` 里的手工角色 pin；再次是唯一保存的成员 pin；最后才是任务里的 `model`/`model_strength` 与继承默认。结构化 `[subagents.roles.ROLE]` 胜 `[subagents.models]`，后者胜便利键。键大小写不敏感，规范角色键胜旧别名 [@ref-codewhale-agents-role-models]。

```toml
[subagents]
default_model = "deepseek-v4-flash"
reviewer_model = "deepseek-v4-pro"

[subagents.roles.reviewer]
model = "deepseek/deepseek-v4-pro"
replacements = ["xai/grok-4.6"]
```

`provider/model` 形式保留 Provider 的精确身份与完整模型后缀；裸模型继承会话 Provider，不知名的 Provider 在 spawn 前失败，而不是悄悄退回父级 Provider。`replacements` 仅在角色首次请求被配额、凭据/授权或模型不可用拒绝时，按同一请求、同一角色/权限/工具/范围/预算重试；每次列出一个 Provider/模型，最多三条，各试一次。工具执行后、内容政策、上下文长度、无效请求、Codewhale 自己的权限拒绝与精确 Fleet 成员不替换 [@ref-codewhale-agents-role-models]。

profile 的 `provider` 与 `model` 字段直接冻结该成员的 Provider 路由，省略 `provider` 才保持继承。`reasoning_effort` 是保存的思考档；任务里显式 `thinking` 覆盖它，最终按所选模型支持档位归一。profile 的 `tools.posture = "read-only"` 去掉文件写与超过只读检查的 shell；`permissions.allow_shell = false` 无论 `base_role` 是什么都不给 shell。`trust = true` 或关闭审批这类字段不能从 profile 获得，父会话的 live policy 是权限天花板 [@ref-codewhale-agents-profile-keys]。

沙箱不由 profile 定义。子代理的调用使用父级的当前权限姿态与 OS/外部沙箱边界；只读角色可以在有原生强制时使用显式只读分析模式，`custom` 只按显式工具表收窄，不会拓宽沙箱。Fleet 成员的 `security_policy`、`trust_level`、`capabilities` 等旧字段仅为账本回放保留，新运行创建会拒绝把它们当作授权 [@ref-codewhale-agents-roster]。

## 并发、深度与时长边界 {#agent-limits}

默认最多 **64** 个子代理同时运行（`DEFAULT_MAX_SUBAGENTS`），配置可到硬上限 **128**（`MAX_SUBAGENTS`）。会话默认允许 **1024** 个运行中加排队中的子代理（`MAX_SUBAGENT_ADMISSION`），让一轮可以请求宽扇出而由管理器排空。`[subagents].max_admitted` 控制这个总上限，`launch_concurrency` 控制一次启动多少个直接子代理，超过的排队而不是爆发 [@ref-codewhale-agents-concurrency]。

委派深度有绝对上限：根是深度 0，其子代理是 1，位于 `max_spawn_depth` 的子代理不能再 spawn。默认最大深度是 3（`[subagents] max_depth`）；显式操作员、角色与保存 profile 的限制可以升或降后代权限，`0` 关闭子代委派。模型请求不能自己选择上限；恢复与 transcript fork 保留源位置与边界，不额外获得一代 [@ref-codewhale-agents-limits]。

子代理默认没有模型轮数或墙钟上限，持续到完成、需要用户输入、取消或显式 owner 限制。模型面 `agent` 工具不广告 `max_steps`、`wall_time_secs`、`max_output_tokens`；旧输入仍解析但不约束模型启动的子代理，启动回执用 `ignored_limit_fields` 与 `effective_limits` 说明实际生效项。操作员可以设 `[subagents] default_max_steps` 或 `default_wall_time_secs`；省略或 0 表示无默认步数/时间限制 [@ref-codewhale-agents-limits]。

还有三个运行时边界。每一步 Provider 流调用默认 600 秒超时，可用 `[subagents] api_timeout_secs` 调到 1–3600；心跳默认 5 分钟，并保持在 API 超时之上至少 30 秒，子代理停止进展会被自动取消、释放槽位并保留可检查记录。并发上限通过排队而不是猜测完成预算来处理；没有 owner 截止时间时，排队的子代理一直等到槽位或取消。Token 用量被记账，但不作为整次运行的击杀预算 [@ref-codewhale-agents-concurrency]。

## 诊断：定义被发现、可调用、失败在哪 {#agent-diagnostics}

`/agents`（或 `/whales`）浏览保存的 profile，`/agents show ID` 查看单个定义，`/agents edit ID` 管理个人 ACP agent；终端等价命令是 `codewhale agents list|show|route`。`/subagents` 或 `/fleet workers` 查看当前会话的子代理；持久化 Fleet 任务用 `/fleet status` 或 `codewhale fleet status`，两者读同一个 `.codewhale/fleet.jsonl` 账本，并明确区分“会话子代理”和“持久账本 worker” [@ref-codewhale-agents-diagnostics]。

模型面 `agent(action: "roster")` 用与执行相同的解析器返回每个内置角色最终解析到的 Provider、模型、思考档、已知路由限制与能力来源；`profiles` 行列出保存成员及其来源。`profile_load_issues` 报告损坏或重复的 profile 身份与路径，不暴露解析器原文；其他有效 profile 仍可用，有效项目覆盖仍胜出损坏的个人定义 [@ref-codewhale-agents-roster]。

定位委派失败时依次看：启动回执里的 `ignored_limit_fields`、`effective_limits` 与解析后的 profile 来源；`/config subagents status` 的全局与当前 Provider 扇出/深度/超时；`/fleet workers` 或 `/v1/agent-runs` 的排队原因与 rate-limit governor 状态；最后看 `.codewhale/state/subagents.v1.json` 的生命周期记录。卡在权限而非调度时，回执会指出是角色姿态、父级夹取、typed 规则、审批还是 Auto-Review 拒绝，而不是笼统“失败” [@ref-codewhale-agents-diagnostics]。

保存状态默认在项目根的 `.codewhale/state/subagents.v1.json`，schema 版本 1，新增可选字段用默认值保持前向兼容；完成记录默认保留一小时，常规保留目标 256 条。当前会话与上一会话的记录按 `session_boot_id` 区分，避免把陈旧工作误当活动工作 [@ref-codewhale-agents-concurrency]。
