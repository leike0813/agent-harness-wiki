---
schema_version: 3
record_kind: production
edition_id: fx-cli-skills-v1
harness_id: fx
topic: skills
title: "fx Skills：发现根、SKILL.md 解析、加载与调用"
sections:
  - section_id: discovery-roots
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-roots, ref-fx-repo-skills-roots, ref-fx-repo-skills-roots-tests, ref-fx-repo-skills-walk, ref-fx-repo-readme]
  - section_id: discovery-scan
    surface_ids: [cli]
    source_refs: [ref-fx-repo-skills-walk, ref-fx-repo-skill-candidates]
  - section_id: skill-format
    surface_ids: [cli]
    source_refs: [ref-fx-repo-skill-parse, ref-fx-docs-skills-format, ref-fx-docs-skills-limits]
  - section_id: skill-collision
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-invoke, ref-fx-repo-skill-candidates, ref-fx-docs-skills-roots]
  - section_id: skill-loading
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-skills-limits, ref-fx-docs-tools]
  - section_id: skill-invocation
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-tools, ref-fx-docs-config-compat]
  - section_id: skill-extensions
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-skills-limits, ref-fx-repo-skills-roots, ref-fx-repo-skill-parse]
  - section_id: skill-conditions
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-roots, ref-fx-repo-skills-roots-tests, ref-fx-docs-tools]
  - section_id: skill-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-skills-roots, ref-fx-docs-skills-limits, ref-fx-docs-cli-diagnostics, ref-fx-docs-skills-invoke]
questions:
  - question_id: skills.roots
    answers:
      - surface_ids: [cli]
        section_id: discovery-roots
        status: conflict
        source_refs: [ref-fx-docs-skills-roots, ref-fx-repo-skills-roots, ref-fx-repo-skills-roots-tests, ref-fx-repo-readme]
  - question_id: skills.discovery
    answers:
      - surface_ids: [cli]
        section_id: discovery-scan
        status: answered
        source_refs: [ref-fx-repo-skills-walk, ref-fx-repo-skill-candidates]
  - question_id: skills.collision
    answers:
      - surface_ids: [cli]
        section_id: skill-collision
        status: answered
        source_refs: [ref-fx-docs-skills-invoke, ref-fx-repo-skill-candidates]
  - question_id: skills.format
    answers:
      - surface_ids: [cli]
        section_id: skill-format
        status: answered
        source_refs: [ref-fx-repo-skill-parse, ref-fx-docs-skills-format]
  - question_id: skills.extensions
    answers:
      - surface_ids: [cli]
        section_id: skill-extensions
        status: partial
        source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-skills-limits, ref-fx-repo-skill-parse]
  - question_id: skills.loading
    answers:
      - surface_ids: [cli]
        section_id: skill-loading
        status: answered
        source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-skills-limits, ref-fx-docs-tools]
  - question_id: skills.invocation
    answers:
      - surface_ids: [cli]
        section_id: skill-invocation
        status: answered
        source_refs: [ref-fx-docs-skills-invoke, ref-fx-docs-tools, ref-fx-docs-config-compat]
  - question_id: skills.conditions
    answers:
      - surface_ids: [cli]
        section_id: skill-conditions
        status: answered
        source_refs: [ref-fx-docs-skills-roots, ref-fx-repo-skills-roots-tests, ref-fx-docs-tools]
  - question_id: skills.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: skill-diagnostics
        status: answered
        source_refs: [ref-fx-docs-skills-roots, ref-fx-docs-cli-diagnostics, ref-fx-docs-skills-limits]
---
本章依据 fx 仓库固定提交 5bd91b8 的源码与 fx.sh 的 llms.txt、llms-full.txt 文档快照。两者对“兼容目录”的说明不一致，本章按冲突并列呈现；结论都是来源级结论，不映射到某个 npm 发行版本（fx 没有官方 npm CLI 包）。

## 发现根：两套来源说法冲突 {#discovery-roots}

固定源码把 Skill 根目录写成两张表：工作区及祖先目录扫描 `.fx/skills` 与 `.agents/skills`，用户级在托管安装目录之后扫描 `~/.agents/skills`，托管安装目录本身是 `~/.fx/skills`。工作区侧从当前工作区逐级向上，遇到 home 目录先停；如果 home 不在工作区上方（例如仓库位于 /srv），向上只走到最近的仓库根，否则就停在当前工作区，避免沿着根文件系统扫描无关目录。[@ref-fx-repo-skills-roots][@ref-fx-repo-skills-walk]

官方文档的“Discovery roots”则列出更多“兼容目录”：工作区侧的 `.fx/skills/`、`skills/`、`.opencode/skills/`、`.codex/skills/`、`.claude/skills/`、`.agents/skills/`、`.claw/skills/`，用户侧的 `~/.fx/skills/`、`~/.config/opencode/skills/`、`~/.codex/skills/`、`~/.claude/skills/`、`~/.agents/skills/`、`~/.claw/skills/`；并说明额外工作区目录不贡献 Skill。[@ref-fx-docs-skills-roots]

同一固定提交的 README 与源码测试支持文档之外的说法：README 明确“fx does not read other tools' folders, such as `.claude/skills`”，源码测试把 `skills/`、`.claude`、`.codex`、`.opencode`、`.cursor`、`.claw` 以及用户侧同名目录全部标为 `loads = false`。[@ref-fx-repo-readme][@ref-fx-repo-skills-roots-tests] 因此本章把 `skills.roots` 记为 conflict：以固定源码为准，工作区根只有 `.fx/skills`、`.agents/skills`，用户根只有托管 `~/.fx/skills` 与 `~/.agents/skills`；文档页描述的是另一套（可能较旧或面向开发通道）的行为，用户应以已安装版本的 `/skills` 清单和 `fx doctor skills` 实测为准。

符号链接规则只出现在文档中：`~/.fx/skills` 不跟随链接；其他根中的 Skill 文件夹可以是链接，但必须解析到根所在目录（工作区或 home）之内；要把链接指向别处，需在 `~/.fx/settings.json` 的 `skill_symlink_authorities` 中列出最多 32 个绝对路径。这个设置与源码的“读取授权”模型一致，但源码还接受进程级环境变量，文档未写，属于来源缺口。[@ref-fx-docs-skills-roots]

## 发现扫描：每轮提示词前重扫，一层候选目录 {#discovery-scan}

文档说明 fx 在每次发送提示词或运行 `/skills` 时检查新增和改动的 Skill，因此创建后无需重启即可在下一轮使用。[@ref-fx-docs-skills-invoke] 源码从当前工作区向上逐级扫描根目录，并在 home 之前或最近仓库根停止。[@ref-fx-repo-skills-walk] 扫描单元是“根本身的一级子项”：根目录的每个直接子目录或符号链接都算一个候选，候选目录中必须存在名为 `SKILL.md` 的普通文件；没有递归子目录发现。根目录条目按名称排序，符号链接即使不跟随也会被列出并生成诊断，而不是静默跳过。[@ref-fx-repo-skill-candidates]

发现结果以目录的 canonical 路径去重：同一目录被多个根指向（链接或重复根）只保留第一个逻辑根，后续别名不再生成第二个条目。[@ref-fx-repo-skill-candidates] 源码没有实现忽略文件（如 .gitignore）或隐藏目录规则；`SKILL.md` 不可读、不是普通文件、frontmatter 超限或元数据非法，都会成为发现诊断。扫描深度固定为一层，嵌套目录不会被当作独立 Skill；同一目录内的附属文件属于该 Skill 的资源，不参与发现。[@ref-fx-repo-skill-candidates]

## SKILL.md 格式：只识别 name 与 description {#skill-format}

Skill 文件以 `---` 开始的 frontmatter 加正文组成。fx 使用自己的行解析器而不是完整 YAML：只识别顶层的 `name` 和 `description`，其他键被忽略；缩进行会被视作上一个键的续行，如果把 `name` 或 `description` 缩进到 `metadata` 之类的映射键下，会被判为不支持的嵌套并让该 Skill 无效。重复出现的已识别键、非法名称、超长名称、坏引号、未闭合分隔符、超过 64 KiB 的 frontmatter 都会产生具体诊断。[@ref-fx-repo-skill-parse]

文档给出最小可用示例：frontmatter 写 `name` 与 `description`，正文写指令；没有 header 时 fx 用目录名作为名称，header 存在但没有 `name` 则是发现问题，Skill 不会加载。`description` 用于让模型判断何时使用，正文在调用时才读取。[@ref-fx-docs-skills-format] 源码进一步显示：没有 frontmatter 时回退到目录名且描述为空；描述支持普通单行值和 `>`、`>-`、`|` 块写法；名称与描述都要通过 UTF-8 与字符集校验。正文（去掉 header 与起始空行）就是模型读到的指令全文。

文件与内容上限来自文档的 context limits：每个 Skill 文件或引用文件默认 1 MiB（`skill_file_bytes`），单次读取默认整文件（`skill_chunk_bytes`）；超过限制时 fx 拒绝加载而不是截断返回部分指令；Skill 描述在菜单中默认一句、最多 100 字节，在搜索结果中最多 1 KiB（`skill_description_bytes`）。[@ref-fx-docs-skills-limits]

最小示例（依据文档格式，凭据无关）：

```md
---
name: review-tests
description: Review tests for missing cases and brittle assertions.
---

# Review tests

- Read the changed code and its tests.
- Report findings with file paths. Edit files only when asked.
```
## 同名 Skill：不覆盖、不合并，靠来源区分 {#skill-collision}

fx 不为同名 Skill 建立命名空间或覆盖链。多个根、乃至同一根下不同目录，都可以提供相同元数据名称的 Skill，它们作为不同条目同时存在；只有“名称与描述都相同”的重复安装会在菜单与搜索结果里合并为一条。[@ref-fx-docs-skills-roots] 因此“优先级”不表现为后加载覆盖先加载，而表现为发现顺序：去重只针对同一 canonical 目录的多根别名，并保留第一个逻辑根作为显示来源与路径。[@ref-fx-repo-skill-candidates]

用户侧的直接后果是：如果多个 Skill 同名，输入 `$name` 不会加载其中任何一个，必须在 `/skills` 或 `$` 选择器里选中具体来源的条目；该选择器会显示每个 Skill 的来源。模型侧则通过 `toolbox` 的 `open` 打开具体 Skill，名称冲突时 `kind` 字段区分同名条目（例如同名 Skill 与 MCP 服务器）。[@ref-fx-docs-skills-invoke] 文档没有提供重命名、黑名单或按来源隐藏 Skill 的配置；要消除歧义，只能删除或重命名其中一个来源。

## 加载：菜单只带名称与短描述，正文按需读取 {#skill-loading}

每轮请求并不附带 Skill 正文。fx 在对话里维护一个 `toolbox` 菜单，其中每个 Skill 只列名称和描述的第一句（最多 100 字节），搜索结果显示最多 1 KiB；当菜单超出预算时先缩短描述、再减少条目，搜索仍能找到未列出的项。菜单预算是模型上下文的 2%（按每 token 四字节估算），上限 32 KiB，可用 `skill_catalog_bytes` 固定。[@ref-fx-docs-skills-limits]

用户显式选中一个 Skill（`$review-tests`、`/skills`、提示词开头点名）后，fx 在发送该轮提示词时加载完整 `SKILL.md` 正文，并把“该轮实际发送的内容”随对话保存；后续轮次沿用当时发送的版本。模型也可以在工作过程中通过 `toolbox` 的 `open` 打开 Skill，读取其指令与资源。[@ref-fx-docs-skills-invoke][@ref-fx-docs-tools]

正文按整文件加载：默认单文件上限 1 MiB，超过 `skill_file_bytes` 或显式 `skill_chunk_bytes` 时 fx 拒绝加载并给出诊断，而不是返回半截指令。[@ref-fx-docs-skills-limits] 资源文件同样经 Skill 目录读取，路径相对于该 Skill 文件夹；fx 没有为 Skill 资源设计单独的清单文件。

## 调用：用户点名与模型自选两条路径 {#skill-invocation}

用户路径有三种：输入 `$name`（按词和按字母顺序模糊匹配，`fxcommit` 可以找到 `fx-commit`）、在 `/skills` 中选择、或在提示词开头写“Use the review-tests skill …”。fx 不会选择引号或代码块里的名称，也会忽略“don't use $review-tests”这类否定表达。[@ref-fx-docs-skills-invoke]

模型路径通过 `toolbox`：`search` 按用途查找 Skill 与工具，`open` 打开一个 Skill 或其资源，`run` 运行内置或 MCP 工具。`open` 一个 Skill 计为 `skill` 工具调用，因此受 `skill` 权限规则约束；拒绝 `toolbox` 会一并切断 Skill 与 MCP 工具的发现和执行。[@ref-fx-docs-tools]

自动选择不是“启动时预加载”：文档明确 fx 已不再支持 `skill_match_fuzzy`，Skill 只在用户调用或 agent 打开时加载。[@ref-fx-docs-config-compat] 安装入口 `install_skill` 工具默认按需提供（`tool_placement` 中默认 `on_demand`），模型安装 Skill 需要权限批准；`/skills install` 是用户侧等价入口，安装到 `~/.fx/skills`。[@ref-fx-docs-skills-invoke]

## fx 专有扩展项 {#skill-extensions}

Skill 主题下 fx 自己的扩展面包括：

| 项 | 位置或字段 | 作用 | 默认/条件 |
| --- | --- | --- | --- |
| 托管安装根 | `~/.fx/skills/` | `/skills install`、`/skills create`、`install_skill` 的目标 | 总是扫描，不跟随链接 |
| 来源标识 | 选择器与 `/skills` 清单 | 显示 workspace_fx、workspace_agents、global_fx、global_agents 等来源 | 固定，不可配置 |
| 链接授权 | `skill_symlink_authorities`（`~/.fx/settings.json`） | 允许指向根之外的链接目标，最多 32 个绝对路径 | 仅对可跟随链接的根生效 |
| 菜单与读取上限 | `context_limits` 的 `skill_description_bytes`、`skill_catalog_bytes`、`skill_chunk_bytes`、`skill_file_bytes` | 控制菜单、搜索和正文读取的字节预算 | 见上下文限制章 |
| 工具放置 | `tool_placement.install_skill` 等 | 把 `install_skill` 放回每轮工具列表 | 默认按需 |
| 管理命令 | `/skills show|install|create|remove|path` | 浏览、安装、生成模板、删除托管 Skill、显示路径 | `/skills` 交互命令 |

以上来自文档与源码的合并结论。[@ref-fx-docs-skills-invoke][@ref-fx-docs-skills-limits][@ref-fx-repo-skills-roots] 与 Claude Code 风格的 `agents/openai.yaml` 之类“Skill 目录内专有配置”在固定源码中没有对应解析：`SKILL.md` 的 frontmatter 只识别 `name`、`description`，其余键被忽略，因此 `skills.extensions` 对“逐 Skill 的专有字段/附加配置文件”只能给 partial——没有此类机制，但“没有”本身来自源码解析路径，而非文档声明。[@ref-fx-repo-skill-parse]

## 生效条件与边界 {#skill-conditions}

Skill 的可用性由根位置与链接授权决定，而不是文件夹信任：fx 没有为 Skill 目录设置类似 MCP 项目服务器的批准流程；只要目录在允许的根内、文件可读且元数据合法，它就会出现在清单里。[@ref-fx-docs-skills-roots] 托管根 `~/.fx/skills` 与其他根的行为差异在于不跟随符号链接；其他根的候选链接必须解析到根所在目录内，或在授权列表内。[@ref-fx-repo-skills-roots-tests]

项目范围随启动目录或 ACP 会话的 `cwd` 改变：工作区根按当前目录向上发现，`--add-dir` 增加的额外工作区不贡献 Skill；用户级根来自 home（`FX_HOME` 只替换 `~/.fx`，不替换 `~/.agents`）。源码测试同时固定了“不读取其他 agent 工具目录”的行为，这与本仓库 README 一致，但与文档页冲突。[@ref-fx-docs-skills-roots][@ref-fx-repo-skills-roots-tests]

权限对调用而非发现生效：`open` 一个 Skill 走 `skill` 规则，`search`/打开 MCP 服务器不需要规则；agent profile 若只列 `skill` 而没有 `toolbox`，只能打开 Skill，不能搜索或运行其它工具。[@ref-fx-docs-tools]

## 诊断与重载 {#skill-diagnostics}

`/skills` 打开目录，列出每个 Skill 的来源与描述；无法加载的 Skill 会作为“discovery issues”出现在 Full detail（`ctrl+o`）中，包含原因（链接未授权、文件不可读、frontmatter 非法、超限等）。[@ref-fx-docs-skills-roots] `fx doctor skills` 是终端侧检查入口，只检查“无法加载的 Skill 文件”，不需要网络；`fx doctor` 的 `skills` 区域与配置、主题并列。[@ref-fx-docs-cli-diagnostics]

内容修改无需重启：fx 在每次发送提示词或运行 `/skills` 时重新扫描，新文件与改动在下一轮生效；`/skills path` 显示托管安装目录。若菜单因预算丢弃了条目，用搜索而不是反复打开 `/skills` 来确认它是否仍被发现。[@ref-fx-docs-skills-invoke][@ref-fx-docs-skills-limits] 源码级诊断还写入 trace（`discovery_diagnostic` 字段包含 source、scope、cause、path），但需要 `FX_TRACE` 等调试开关，文档未把它作为 Skill 专用诊断命令。
