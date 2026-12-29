---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-skills-v1
harness_id: mastra-code
topic: skills
title: "Mastra Code 的 Skills：六个根目录、发现、冲突、SKILL.md 格式与调用"
sections:
  - section_id: skills-roots
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-roots-order, ref-mastra-code-skills-roots-comment, ref-mastra-code-skills-symlink, ref-mastra-code-skills-plugin-location, ref-mastra-code-doc-skills]
  - section_id: skills-discovery
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-discovery, ref-mastra-code-skills-depth, ref-mastra-code-skills-symlink, ref-mastra-code-doc-skills]
  - section_id: skills-collision
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-collision, ref-mastra-code-skills-dedupe, ref-mastra-code-skills-discovery]
  - section_id: skills-format
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-frontmatter, ref-mastra-code-skills-validation, ref-mastra-code-skills-subdirs, ref-mastra-code-doc-skills]
  - section_id: skills-extensions
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-frontmatter, ref-mastra-code-skills-user-invocable, ref-mastra-code-skills-goal, ref-mastra-code-skills-plugin-location]
  - section_id: skills-loading
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-catalog, ref-mastra-code-skills-tools, ref-mastra-code-skills-refresh]
  - section_id: skills-invocation
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-command, ref-mastra-code-skills-user-invocable, ref-mastra-code-skills-goal, ref-mastra-code-skills-tools, ref-mastra-code-doc-skills]
  - section_id: skills-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-skills-command, ref-mastra-code-skills-catalog, ref-mastra-code-skills-refresh, ref-mastra-code-skills-discovery]
questions:
  - question_id: skills.roots
    answers:
      - surface_ids: [cli]
        section_id: skills-roots
        status: answered
        source_refs: [ref-mastra-code-skills-roots-order, ref-mastra-code-skills-roots-comment, ref-mastra-code-skills-symlink, ref-mastra-code-skills-plugin-location, ref-mastra-code-doc-skills]
  - question_id: skills.discovery
    answers:
      - surface_ids: [cli]
        section_id: skills-discovery
        status: answered
        source_refs: [ref-mastra-code-skills-discovery, ref-mastra-code-skills-depth, ref-mastra-code-skills-symlink]
  - question_id: skills.collision
    answers:
      - surface_ids: [cli]
        section_id: skills-collision
        status: answered
        source_refs: [ref-mastra-code-skills-collision, ref-mastra-code-skills-dedupe]
  - question_id: skills.format
    answers:
      - surface_ids: [cli]
        section_id: skills-format
        status: answered
        source_refs: [ref-mastra-code-skills-frontmatter, ref-mastra-code-skills-validation, ref-mastra-code-skills-subdirs]
  - question_id: skills.extensions
    answers:
      - surface_ids: [cli]
        section_id: skills-extensions
        status: answered
        source_refs: [ref-mastra-code-skills-frontmatter, ref-mastra-code-skills-user-invocable, ref-mastra-code-skills-goal, ref-mastra-code-skills-plugin-location]
  - question_id: skills.loading
    answers:
      - surface_ids: [cli]
        section_id: skills-loading
        status: answered
        source_refs: [ref-mastra-code-skills-catalog, ref-mastra-code-skills-tools, ref-mastra-code-skills-refresh]
  - question_id: skills.invocation
    answers:
      - surface_ids: [cli]
        section_id: skills-invocation
        status: answered
        source_refs: [ref-mastra-code-skills-command, ref-mastra-code-skills-user-invocable, ref-mastra-code-skills-tools]
  - question_id: skills.conditions
    answers:
      - surface_ids: [cli]
        section_id: skills-invocation
        status: partial
        source_refs: [ref-mastra-code-skills-user-invocable, ref-mastra-code-skills-command, ref-mastra-code-doc-skills]
  - question_id: skills.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: skills-diagnostics
        status: partial
        source_refs: [ref-mastra-code-skills-command, ref-mastra-code-skills-catalog, ref-mastra-code-skills-refresh]
---

固定来源为 mastra-ai/mastra 提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 中的 `mastracode/` 源码与 code.mastra.ai 的 llms-full.txt 文档快照。两者均未映射到具体 npm 版本，下文结论是源码与文档层面的机制，不保证某个 `mastracode` 发行版的运行时行为。

## 六个 Skill 根目录 {#skills-roots}

Mastra Code 的 Skill 发现完全由 `buildSkillPaths()` 计算，默认配置目录名是 `.mastracode`（`configDir` 可在嵌入时替换）。项目级与全局各三个根，顺序即写在源码注释和函数体中的顺序：项目根下的 `.mastracode/skills`、`.claude/skills`、`.agents/skills`，然后全局 `~/.mastracode/skills`、`~/.claude/skills`、`~/.agents/skills`；插件贡献的根目录追加在最后。[@ref-mastra-code-skills-roots-comment] [@ref-mastra-code-skills-roots-order]

`homeDir` 来自宿主状态（TUI 默认 `os.homedir()`），项目根是会话的 `projectPath`；`configDir` 只允许单个目录名，绝对路径、`.`、`..`、含 `/` 或 `\` 的名称会被拒绝，因此它同时改变项目与全局的 Mastra Code 根目录。`MASTRA_APP_DATA_DIR` 等环境变量不改变这些 Skill 根；它们只影响认证、数据库与设置所在的应用数据目录。[@ref-mastra-code-skills-roots-order]

符号链接需要额外处理：`npx skills add` 一类工具把技能安装成符号链接，而底层 `LocalSkillSource.readdir` 的 `isDirectory()` 对符号链接返回 false，因此 `buildSkillPaths` 会把每个符号链接目标的真实父目录追加为额外扫描根。[@ref-mastra-code-skills-symlink]

插件激活后，其安装包内 `skills/` 目录作为额外根加入；这些技能在目录清单中以 `plugin:插件id/相对路径/SKILL.md` 的位置显示，而不是真实安装路径，使插件升级不会改变提示前缀。[@ref-mastra-code-skills-plugin-location]

官方文档给出的六行优先级表与源码一致，并明确 `configDir` 会替换项目与全局的 `.mastracode` 路径。[@ref-mastra-code-doc-skills]

## 扫描时机、深度与条目形态 {#skills-discovery}

每次需要当前目录清单时，`WorkspaceSkills` 会对每个根调用 `readdir`，只取**直接子目录**，并要求该子目录下存在 `SKILL.md`；不存在就跳过。子目录之间并行解析，失败的条目记录错误而不使整次扫描失败。[@ref-mastra-code-skills-discovery]

根路径本身可以是普通目录、glob 模式或直接指向某个 `SKILL.md`/技能目录；glob 解析使用 `maxDepth: 4`，并且 `dot: true`（包含以点开头的条目）。[@ref-mastra-code-skills-depth] 技能的 `references/`、`scripts/`、`assets/` 三个资源目录则递归遍历，深度上限 20，且不跟随符号链接子目录。单层技能目录加资源目录的结构因此是被支持的，而技能根下再嵌套两级技能目录不会被直接子目录扫描发现。[@ref-mastra-code-skills-discovery]

扫描时机不是启动一次即固定：目录 mtime（可选 `SKILL.md` mtime）与上次发现时间比较，判定过期后重建目录；默认处理器不会在当轮等待重建（见下文加载一节），因此新增技能通常在下一轮对话生效。[@ref-mastra-code-skills-symlink]

文档层面只描述了每个技能是一个含 `SKILL.md` 的目录、以及符号链接会被解析，没有给出扫描深度或 glob 规则。[@ref-mastra-code-doc-skills]

## 同名 Skill 的去重、优先级与失败 {#skills-collision}

同一名称可能来自多个根。解析顺序是先去重“真实路径相同”的候选（符号链接与别名指向同一技能），再按来源类型优先级选择：`local > managed > external`。若两个不同路径的同名技能属于同一来源类型，源码**抛错**并要求重命名或移到其他来源类型；不同来源类型时选择高优先级并打印 warning。[@ref-mastra-code-skills-collision] [@ref-mastra-code-skills-dedupe]

这对读者的实际含义是：项目 `.mastracode/skills/foo` 与 `~/.claude/skills/foo` 同名时，前者胜出且只出现一次；项目 `.claude/skills/foo` 与项目 `.agents/skills/foo` 两个不同目录同名时，两者都是 local 来源，`get()` 该名称会报“无法解析”错误，而 `search` 会返回该来源类型下的每个候选并保留各自路径。目录清单不会因单个歧义名称而整体失败。[@ref-mastra-code-skills-collision]

官方文档没有描述同名冲突规则，因此这里以源码为准。[@ref-mastra-code-skills-discovery]

## SKILL.md 的 frontmatter、正文与资源目录 {#skills-format}

`SKILL.md` 由 YAML frontmatter 加 Markdown 正文组成。第一方字段如下（均为源码中的 `SkillMetadataInput`）：[@ref-mastra-code-skills-frontmatter]

| 字段 | 必填 | 规则与用途 |
| --- | --- | --- |
| `name` | 是 | 1–64 字符，仅小写字母、数字、连字符；不得以连字符开头/结尾，不得连续两个连字符；必须与技能目录名一致 |
| `description` | 是 | 1–1024 字符，不能为空或纯空白；文档用它做触发说明 |
| `license` | 否 | 字符串，仅记录用途 |
| `compatibility` | 否 | 接受字符串或任意 JSON 值，不做限制 |
| `user-invocable` | 否 | 布尔，默认 true；false 时对用户隐藏（见扩展一节） |
| `metadata` | 否 | 对象，值可为字符串、数组、对象等；`metadata.goal: true` 有专有含义 |

校验函数在加载时执行：名称/描述/license/兼容性/user-invocable/metadata 逐项检查，并额外检查“名称等于目录名”。正文行数超过 500 或估算 token 超过 5000 只产生 warning，不阻止加载。[@ref-mastra-code-skills-validation]

正文即 `instructions`，是激活时发给模型的全部内容。技能目录下的 `references/`、`scripts/`、`assets/` 会被分别枚举，作为文件列表附加在激活载荷里；`references/` 的内容还会进入可搜索索引，`scripts/` 与 `assets/` 只列名。[@ref-mastra-code-skills-subdirs]

官方文档只给出 `name`、`description`、`user-invocable` 与 `metadata.goal` 的用法，未列全字段与长度限制。[@ref-mastra-code-doc-skills]

最小可用文件（字段依据上表；示例未运行）：

```md
---
name: release-check
description: Check whether a release is ready to ship
---

Run the release checklist in scripts/check.sh and report every failing item.
```

如需把该技能同时暴露成 `/goal/release-check`，在上面的 frontmatter 增加 `metadata.goal: true`（见下一节）。

## 专有扩展字段与插件目录 {#skills-extensions}

宿主的专有识别项有三处：

1. `user-invocable`：控制用户能否通过 `/skill/名称` 调用、是否出现在 `/skills` 列表与补全中。判断条件是 `!== false`，因此缺省为 true，非布尔值会在校验时报错。[@ref-mastra-code-skills-frontmatter] [@ref-mastra-code-skills-user-invocable]
2. `metadata.goal: true`：使技能同时成为 `/goal/技能名` 入口。执行时把技能正文（加可选 `ARGUMENTS`）作为目标文本，交给目标管理器；技能不存在或 `metadata.goal` 不为 true 时输出 unknown goal command。[@ref-mastra-code-skills-goal]
3. 插件技能位置：插件安装包内的 `skills/` 作为根，目录条目显示为 `plugin:插件id/目录/SKILL.md`，`skill`/`skill_read` 能把该位置解析回技能自己的目录；激活载荷末尾会追加一行 `Skill folder: 真实目录`，使脚本可执行。[@ref-mastra-code-skills-plugin-location]

除此之外，没有发现技能级“模型/权限/工具”字段；技能不能声明自己的模型或工具白名单。

## 名称、描述和正文何时进入上下文 {#skills-loading}

技能目录被渲染成系统消息中的 `available_skills` XML 块，每项含 `name`、`description`、`location`、`source`，按名称排序以稳定提示缓存。Mastra Code 覆盖了 location 的渲染，使插件技能显示稳定标识、普通技能显示绝对 `SKILL.md` 路径。[@ref-mastra-code-skills-catalog]

正文**不会**随目录注入。模型按需调用三个工具：`skill` 加载完整指令（正文加上 references/scripts/assets 列表），`skill_search` 在未注入目录或目录过大时搜索技能，`skill_read` 读取技能目录内的资源文件；工具返回即插即用，不做激活状态跟踪，上下文被压缩后模型可再次调用。[@ref-mastra-code-skills-tools]

目录刷新默认是后台进行的：处理器当轮使用缓存清单并在后台校验过期，因此技能文件改动一般在下一轮出现；只有宿主显式开启 `blockingRefresh` 才会在当轮等待。[@ref-mastra-code-skills-refresh]

## 调用、禁用与生效条件 {#skills-invocation}

两条调用路径：

- 用户：`/skill/名称`。TUI 解析技能、拒绝不可用户调用或不存在的名称（错误信息附可用技能列表），把 `formatSkillActivation` 的正文包进带 name 属性的 `skill` XML 块作为消息发送；若当前有运行中的对话，则加入待发送队列；附加参数以 `ARGUMENTS:` 追加。[@ref-mastra-code-skills-command]
- 模型：目录存在时由模型自行决定调用 `skill`，或先 `skill_search` 再 `skill`；源码注释说明目录模式与搜索模式的取舍，`skill_search` 无需额外搜索配置。[@ref-mastra-code-skills-tools]

`user-invocable: false` 只隐藏**用户**入口：自动加载仍可发生（文档明确），TUI 的 `/skills` 与 `/skill` 都过滤它。[@ref-mastra-code-skills-user-invocable] 目标入口仅在 `metadata.goal: true` 时出现。[@ref-mastra-code-skills-goal]

条件与缺口：目前没有发现“按模式禁用技能”的开关，也没有工作区信任对技能的拦截；技能根不经过 `trustWorkspace` 判断（与 hooks/MCP/plugins 不同），这是源码中可见的差异。官方文档未声明技能是否受信任影响。[@ref-mastra-code-doc-skills]

## 诊断与重载 {#skills-diagnostics}

- `/skills` 输出用户可调用的技能数量、名称与截断描述；没有技能时打印六个根路径与“每个技能是含 SKILL.md 的目录”的提示；没有用户可调用技能时单独提示 `user-invocable: false` 的隐藏行为。[@ref-mastra-code-skills-command]
- `/skill/名称` 失败时会列出可用技能名；这比 `/skills` 更适合确认“名称是否被识别”。[@ref-mastra-code-skills-command]
- 目录注入会生成 `skill:inject` span，带 `skillCount` 属性；在启用观测时可从 trace 确认目录是否真的注入，以及技能数为 0 还是解析失败。[@ref-mastra-code-skills-catalog]
- 改动文件后无需重启：过期检查在下一轮刷新目录；没有专门的“重载技能”命令。若改动未生效，先确认根路径、目录名与 `name` 是否一致，再看是否被同名冲突挡住。[@ref-mastra-code-skills-refresh] [@ref-mastra-code-skills-discovery]
