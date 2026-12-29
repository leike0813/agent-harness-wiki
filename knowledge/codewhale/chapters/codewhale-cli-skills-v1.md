---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-skills-v1
harness_id: codewhale
topic: skills
title: "Codewhale CLI 的 Skills：根目录、发现、格式、目录索引、调用与诊断"
sections:
  - section_id: skills-roots-scope
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-roots, ref-codewhale-skills-collision, ref-codewhale-skills-depth]
  - section_id: skills-discovery-format
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-discovery, ref-codewhale-skills-hidden, ref-codewhale-skills-depth, ref-codewhale-skills-frontmatter, ref-codewhale-skills-frontmatter-keys]
  - section_id: skills-catalogue-loading
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-invocation, ref-codewhale-skills-config, ref-codewhale-skills-bundled]
  - section_id: skills-collision-trust
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-audit, ref-codewhale-skills-collision, ref-codewhale-skills-roots]
  - section_id: skills-config-surfaces
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-config, ref-codewhale-skills-bundled, ref-codewhale-skills-invocation]
  - section_id: skills-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-skills-diagnostics, ref-codewhale-skills-manager, ref-codewhale-skills-audit]
questions:
  - question_id: skills.roots
    answers:
      - surface_ids: [cli]
        section_id: skills-roots-scope
        status: answered
        source_refs: [ref-codewhale-skills-roots, ref-codewhale-skills-collision]
  - question_id: skills.discovery
    answers:
      - surface_ids: [cli]
        section_id: skills-discovery-format
        status: answered
        source_refs: [ref-codewhale-skills-discovery, ref-codewhale-skills-hidden, ref-codewhale-skills-depth]
  - question_id: skills.collision
    answers:
      - surface_ids: [cli]
        section_id: skills-collision-trust
        status: answered
        source_refs: [ref-codewhale-skills-audit, ref-codewhale-skills-collision]
  - question_id: skills.format
    answers:
      - surface_ids: [cli]
        section_id: skills-discovery-format
        status: answered
        source_refs: [ref-codewhale-skills-frontmatter, ref-codewhale-skills-frontmatter-keys]
  - question_id: skills.extensions
    answers:
      - surface_ids: [cli]
        section_id: skills-catalogue-loading
        status: answered
        source_refs: [ref-codewhale-skills-invocation]
  - question_id: skills.loading
    answers:
      - surface_ids: [cli]
        section_id: skills-catalogue-loading
        status: answered
        source_refs: [ref-codewhale-skills-config, ref-codewhale-skills-invocation]
  - question_id: skills.invocation
    answers:
      - surface_ids: [cli]
        section_id: skills-catalogue-loading
        status: answered
        source_refs: [ref-codewhale-skills-invocation, ref-codewhale-skills-bundled]
  - question_id: skills.conditions
    answers:
      - surface_ids: [cli]
        section_id: skills-collision-trust
        status: answered
        source_refs: [ref-codewhale-skills-roots, ref-codewhale-skills-audit]
  - question_id: skills.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: skills-diagnostics
        status: answered
        source_refs: [ref-codewhale-skills-diagnostics, ref-codewhale-skills-manager]
---

本章的固定来源是 commit `431c4c6` 上的 `docs/SKILLS.md`、`crates/skills/src/lib.rs`、`crates/skill-install/src/frontmatter.rs` 与 `docs/CONFIGURATION.md`。这些来源说明的是源码级行为，官方文档未把文档快照映射到某个 npm 发行版本，因此下文不把结论外推为特定版本承诺。

Codewhale 把 Skill 当作一种可安装的插件类型，同时保留独立目录与 `SKILL.md` 解析器。“插件”是产品归类，“Skill”是该归类的组件，配置和 `/skills` 命令仍按 Skill 名称工作。运行时发现会把多个根目录合并成模型可用的注册表，审计则故意不合并，以便把副本、遮蔽与冲突显示出来。

## 可写根与只读兼容根 {#skills-roots-scope}

Skill 根分三类。**可写**的 Codewhale 自有根只有项目根 `.codewhale/skills/` 与全局根 `~/.codewhale/skills/`，安装、更新、删除和信任写操作只落到这两处。**只读兼容**根用于发现或导入，例如项目根的 `.agents/skills`、`skills`、`.claude/skills`、`.cursor/skills`、`.opencode/skills` 以及用户主目录下同名的 `.agents/skills`、`.claude/skills` 等；它们不会被原地改写。**仅审计**根包括未开启 `flat_workspace_root` 时的扁平 `skills`，以及只在兼容审计中出现的 `.codex/skills`；后者不会进入运行时发现集合。显式 `skills_dir` 若不是自有根，也只读，管理器可以列出但不能修改 [@ref-codewhale-skills-roots]。

路径随 `$CODEWHALE_HOME` 改变：未设置时规范 home 是 `~/.codewhale`，设置后全局根是其下的 `skills/`。项目根按启动工作区解析，因此同一用户在不同仓库里看到不同的项目 Skill 集。工作区内的根要等工作区被信任后才加载；未受信任时会报告被跳过的目录，并把该会话的 Skill 目录退回全局根 [@ref-codewhale-skills-collision]。

发现使用深度上限 8，防止把 `skills_dir` 指向用户主目录时无限下钻；它允许实际存在的 vendored 布局，例如 `org/repo/skill/SKILL.md` [@ref-codewhale-skills-depth]。这里的深度是按目录层数计，不是按 `SKILL.md` 数量计。

## 发现、目录结构与 SKILL.md 解析 {#skills-discovery-format}

发现是递归目录扫描：任何包含 `SKILL.md` 的目录被当作**一个** Skill，扫描不再进入该目录，因为同级与子目录里的伴生文件属于这个 Skill，由伴生文件收集器另行列出。深度上限是 8 层目录 [@ref-codewhale-skills-depth]。隐藏子目录在每一层都被跳过，避免进入 `.git`、`.cache` 或 `.Trash`；用户显式指定的根即使隐藏也照常扫描 [@ref-codewhale-skills-discovery] [@ref-codewhale-skills-hidden]。符号链接在用户自有根可以跟随，在工作区根则只允许指向工作区内部的目标；逃逸链接被拒绝并产生警告。目录访问用规范化路径去重，循环布局由深度上限截断。

`SKILL.md` 的正文是 Markdown，前面可带 `---` 包围的 YAML frontmatter。解析器对缺失 frontmatter 的行为分两种模式：运行时宽松，允许仅 Markdown 标题、无 description 的文件并产生警告；安装严格，要求 frontmatter 块、非空 description 与路径安全的 name [@ref-codewhale-skills-frontmatter]。名称与目录名不一致只警告，不自动改名。名称必须是不含空白、斜杠或反斜杠的单个路径段。

第一方字段可归纳为下表。`metadata` 允许保留嵌套结构；`description_TAG` 提供本地化路由描述；`x-*` 扩展键被静默接受；未知键只警告一次。`allowed-tools` / `disallowed-tools`、`model`、`context`、`agent` 会被警告，因为 Skill 不授予工具、审批、Provider 选择或独立执行上下文 [@ref-codewhale-skills-frontmatter-keys]。

| 字段 | 作用 | 解析与限制 |
| --- | --- | --- |
| `name` | 规范名称与查找键 | 严格安装要求路径安全；缺失则运行时可用标题作为名称 |
| `description` | 模型目录摘要 | 严格安装要求非空；目录预览受 `listing_max_description_chars` 限制 |
| `invocation` | `model+user` 或 `explicit-only` | 缺失或未知值时保留历史默认行为 |
| `aliases-for` | 同一规范 Skill 的别名 | 别名不单独占目录条目，也不复制正文 |
| `disable-model-invocation` | 设为 true 等价 explicit-only | 布尔值仅接受 true/false、yes/no、on/off、1/0 |
| `user-invocable` | 设为 false 隐藏用户菜单并拒绝显式激活 | 仍允许模型选择 |
| `when_to_use` | 拼接为路由描述里的 `Use when:` | 只影响目录文字，不授予权限 |
| `argument-hint` | 用户界面参数提示 | 不参与执行准入 |
| `license`,`compatibility` | 元数据 | 接受，不影响运行 |
| `description_TAG` | 本地化描述 | 精确标签、主语言子标签、英文回退 |
| `x-*` | 扩展键 | 静默接受 |

## 目录索引、加载与调用 {#skills-catalogue-loading}

每个父会话会把已安装 Skill 的**目录索引**作为一条有界的会话历史事件注入，而不是塞进静态系统提示；这样静态前缀保持字节稳定，`/compact` 之后还能自动重新注入。索引分三层，先保留描述，再缩短，最后只列名称。子代理不继承这份索引，按需调用 `load_skill` [@ref-codewhale-skills-config]。因此，名称与描述何时进入上下文取决于会话启动或压缩后的重建；正文只有被显式加载或 `always_load` 预载时才进入。

`[skills] always_load` 在会话开始时预加载指定 Skill 的完整正文，单个上限 64 KiB、总计 128 KiB，超出会截断并警告；无法预载的条目会给出原因，而不是静默丢弃。`listing_max_description_chars` 控制目录每条描述上限，默认 120；`listing_budget_fraction` 控制目录占路由窗口的比例。若设置 fraction，它被精确应用；未设置时目录可增长到 40,000 字符，以尽量保留每条描述 [@ref-codewhale-skills-config]。

调用分三条路径。用户可以在消息里写 `$review` 触发本轮加载，也可以用 `/skill review` 激活下一轮；模型通过目录选择并调用 `load_skill`。`invocation: explicit-only` 或 `disable-model-invocation: true` 的 Skill 不出现在模型目录，但仍可通过显式名称加载；`user-invocable: false` 则相反，隐藏用户菜单并拒绝显式激活而保留模型选择。两者都设置时两条路径都关闭 [@ref-codewhale-skills-invocation]。

系统 starter pack 是另一层：新安装会在 `$CODEWHALE_HOME/skills/.system/` 写入六个 starter Skill，`[skills.bundled]` 的 `install`、`selected`、`disabled`、`explicit_only` 只作用于识别出的随包副本，不删除用户手写文件；`auto` 下删除已安装副本即退出该副本，`all` 修复缺失的启用项，`none` 跳过安装但发现继续 [@ref-codewhale-skills-bundled]。

最小配置示例如下，字段依据 `docs/SKILLS.md` 的配置段：

```toml
[skills]
scan_codewhale_only = false
listing_max_description_chars = 120
always_load = ["review"]

[skills.bundled]
install = "auto"
disabled = ["forget"]
explicit_only = ["review"]
```

## 同名冲突、遮蔽与信任条件 {#skills-collision-trust}

运行时合并按作用域与根顺序解析。同一作用域内，自有 `.codewhale/skills` 根赢得同名冲突；项目根顺序为 `.codewhale`、`.agents`、`.claude`、`.opencode`、`.cursor`，再是显式启用的扁平 `skills`；全局顺序为 `.codewhale`、`.agents`、`.claude`，再是遗留 `.deepseek`。项目根整体优先于全局根。被遮蔽的副本会产生警告，安装与更新选择该作用域的自有副本 [@ref-codewhale-skills-collision]。

审计把每个磁盘副本都保留为独立行，状态为 Active、Shadowed、Duplicate 或 Conflict：Active 是扫描中的最高优先级副本；Shadowed 表示更高优先级根已有同名；Duplicate 是同名且包摘要相同；Conflict 是同名但包摘要不同。无自有对应项且摘要有效的外部 Skill 是导入候选；重复项提示“已存在”，冲突项要求确认后替换 [@ref-codewhale-skills-audit]。

条件会改变上述结果。工作区信任是加载项目根、兼容根和工作区内 `skills_dir` 的前置条件；未信任时发现会点名跳过目录。已审阅插件包还有字节/哈希与安装来源门，插件 Skill 以带命名空间的名称暴露。信任标记 `.trusted` 是摘要绑定的审阅记录，不是沙箱，也不自动批准工具。内容更新会清除旧信任，避免标记越过字节继续有效 [@ref-codewhale-skills-roots]。

## 配置面与生效条件 {#skills-config-surfaces}

`skills_dir` 是发现偏好，不是新的可写根，除非它正好解析到自有项目/全局根。`[skills] scan_codewhale_only` 为 true 时跳过跨工具根，自有根与显式 `skills_dir` 仍生效。`flat_workspace_root` 只有在项目被信任后才把扁平 `skills` 加入运行时发现；审计可以先看到它。`registry_url`、`max_install_size_bytes` 只用于 `--remote`、`sync` 和安装，不改变本地目录解析 [@ref-codewhale-skills-config]。

随包策略与用户目录是两条独立的准入链。`[skills.bundled]` 只识别安装器写入的随包副本；`disabled` 优先于 `selected`，`explicit_only` 把副本从模型目录移除但保留用户调用。改名、手写或通过管理器安装的同名 Skill 不受随包策略影响。若同时把自定义 Skill 放进 `always_load` 与 `disabled`，注册表实际带有的条目仍会预载，因为 `always_load` 读取的是策略执行后的结果 [@ref-codewhale-skills-bundled]。

调用策略还可以来自 Skill 目录内的 `agents/openai.yaml`：`policy.allow_implicit_invocation: false` 会收窄该 Skill 的隐式调用；`dependencies.tools` 列出 MCP 服务器或工具作为引导，不直接授予工具或启动服务器。声明的 MCP 依赖要等对应服务器已配置并经正常流程批准后才能被懒启动，且仍受当轮工具限制 [@ref-codewhale-skills-invocation]。

## 诊断与重载 {#skills-diagnostics}

`/skills inspect` 显示发现模式、搜索过的目录与每个 Skill 的来源路径；`/skills` 只做自有根扫描且不联网；`/skills manage` 打开可变更的管理器；`/skills --remote`、`/skills sync`、`/skills suggest TASK` 是显式联网路径，建议不会自动安装或信任 [@ref-codewhale-skills-manager]。

`/context` 把可用 Skill 作为零静态 token 的预览列出，并单独报告会话历史里的 Skill 索引贡献；`codewhale doctor --context-json` 用同一发现设置预览文件与配置层面的结果，但它没有活动会话历史，因此不会声称看到运行中会话注入的索引 [@ref-codewhale-skills-diagnostics]。目录大小、每条描述上限、预载截断和无法解析的文件都会在这里显形。

改动文件后的重载取决于位置：自有目录由运行时发现缓存按文件元数据与目录边界检查；编辑器写完 Skill 后，下一次发现或新会话即可看到，管理器的安装/更新会重建库存。插件 Skill 需要插件状态变化或 `/plugin reload`，并重新通过信任门。若“文件已写但模型没看到”，先看 `/skills inspect` 是否列出该路径、工作区是否已信任，再看 `/context` 是否把索引计为历史贡献，而不是只检查静态提示。

审计状态与 `.trusted` 的用途要分开读：前者解释“为什么这个副本生效或被遮蔽”，后者只记录人工审阅意图，不充当安全边界 [@ref-codewhale-skills-audit]。
