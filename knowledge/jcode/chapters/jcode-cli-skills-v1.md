---
schema_version: 3
record_kind: production
edition_id: jcode-cli-skills-v1
harness_id: jcode
topic: skills
title: "jcode CLI 的 Skill：目录来源、发现、优先级、格式与调用"
sections:
  - section_id: skills-root
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-global, ref-jcode-skill-project, ref-jcode-skill-tool]
  - section_id: skills-discovery
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-global, ref-jcode-skill-project, ref-jcode-plugin-skill-scan, ref-jcode-skill-format]
  - section_id: skills-format
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-format, ref-jcode-skill-invocation, ref-jcode-skill-prompt]
  - section_id: skills-collision
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-collision, ref-jcode-skill-global, ref-jcode-skill-project]
  - section_id: skills-loading
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-prompt, ref-jcode-skill-announce, ref-jcode-skill-tool, ref-jcode-prompt-layers]
  - section_id: skills-invocation
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-invocation, ref-jcode-lived-session-help, ref-jcode-skill-tool, ref-jcode-runtime-commands]
  - section_id: skills-conditions
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-global, ref-jcode-plugin-skill-scan, ref-jcode-docs-skills-vector, ref-jcode-memory-doc]
  - section_id: skills-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-skill-tool, ref-jcode-runtime-commands, ref-jcode-skill-collision, ref-jcode-skill-format]
questions:
  - question_id: skills.roots
    answers:
      - surface_ids: [cli]
        section_id: skills-root
        status: answered
        source_refs: [ref-jcode-skill-global, ref-jcode-skill-project]
  - question_id: skills.discovery
    answers:
      - surface_ids: [cli]
        section_id: skills-discovery
        status: answered
        source_refs: [ref-jcode-skill-global, ref-jcode-skill-project, ref-jcode-plugin-skill-scan]
  - question_id: skills.collision
    answers:
      - surface_ids: [cli]
        section_id: skills-collision
        status: answered
        source_refs: [ref-jcode-skill-collision]
  - question_id: skills.format
    answers:
      - surface_ids: [cli]
        section_id: skills-format
        status: answered
        source_refs: [ref-jcode-skill-format]
  - question_id: skills.extensions
    answers:
      - surface_ids: [cli]
        section_id: skills-format
        status: partial
        source_refs: [ref-jcode-skill-format, ref-jcode-skill-invocation]
  - question_id: skills.loading
    answers:
      - surface_ids: [cli]
        section_id: skills-loading
        status: answered
        source_refs: [ref-jcode-skill-prompt, ref-jcode-skill-announce]
  - question_id: skills.invocation
    answers:
      - surface_ids: [cli]
        section_id: skills-invocation
        status: answered
        source_refs: [ref-jcode-skill-invocation, ref-jcode-lived-session-help, ref-jcode-skill-tool]
  - question_id: skills.conditions
    answers:
      - surface_ids: [cli]
        section_id: skills-conditions
        status: partial
        source_refs: [ref-jcode-skill-global, ref-jcode-docs-skills-vector, ref-jcode-memory-doc]
  - question_id: skills.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: skills-diagnostics
        status: answered
        source_refs: [ref-jcode-skill-tool, ref-jcode-runtime-commands]
---
本章依据固定源码提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 上的 `crates/jcode-base/src/skill.rs`、`crates/jcode-app-core/src/tool/skill.rs`、`crates/jcode-base/src/prompt.rs` 与 TUI 输入处理代码，以及同一提交的 `docs/SYSTEM_PROMPT_CONFIG.md`。另有官网 `https://jcode.sh/docs` 的快照做对照；该页对技能的自动注入描述与固定源码不一致，正文按争议点分别标注。版本适用性限于源码级：本提交没有给出与某个 npm 或发布版本号的对应关系。

## Skill 的目录来源 {#skills-root}

jcode 把 Skill 当成一个目录，目录里必须有 `SKILL.md`；判断是否存在只检查该文件，不检查缓存或数据库。全局来源先加载 Claude Code 插件安装里的 `skills/` 目录，再加载 `~/.agents/skills/`，最后加载 jcode 自己的 `~/.jcode/skills/`，后来的同名项覆盖先前的项 [@ref-jcode-skill-global]。全局注册表由一个进程级共享对象保存，注释明确它只保存全局来源，项目里的技能不进入这个共享表 [@ref-jcode-skill-global]。

项目来源按作用域解析：`.claude/skills/`、`.agents/skills/`、`.jcode/skills/`，都相对当前会话工作目录而不是守护进程启动目录；会话工作目录未知时才相对进程当前目录。项目内后加载者胜出，即 `.jcode` 覆盖 `.agents`，`.agents` 覆盖 `.claude`；每个项目来源又整体覆盖全局同名技能 [@ref-jcode-skill-project]。因此路径随 `JCODE_HOME`（`~/.jcode` 的位置）、会话工作目录和是否存在 `.claude`/`.agents` 目录变化，不随仓库根目录标记或额外技能路径环境变量变化。

`skill_manage` 工具的说明给出的用户可见来源与代码一致：`~/.jcode/skills/{skill-name}/SKILL.md`、`./.jcode/skills/{skill-name}/SKILL.md`、`./.claude/skills/{skill-name}/SKILL.md` [@ref-jcode-skill-tool]。官网另列的 `~/.jcode/skills/` 一项与此相符；官网配置表还提到 `~/.jcode/swarm-prompt.md` 等文件，但它们不属于 Skill 来源。

## 发现范围与扫描深度 {#skills-discovery}

全局目录的扫描方式是 `read_dir` 后只看**直接子目录**，对每个子目录检查 `SKILL.md` 是否存在，然后解析该文件；它不会递归进入子目录，也不会把顶层散落的 `.md` 当成技能 [@ref-jcode-skill-format]。项目覆盖层同样只扫描三个作用域目录的直接子目录 [@ref-jcode-skill-project]。

唯一的递归扫描在 Claude Code 插件根 `~/.claude/plugins` 上：先按 `installed_plugins.json` 的 `installPath` 找已安装插件，清单缺失或不可解析时才退回扫描 `cache/`，再补上旧布局 `repos/`；扫描最大深度 5，跳过 `.git` 与 `node_modules`，遇到名字为 `skills` 且其直接子目录含 `SKILL.md` 的目录就收下；`marketplaces/` 故意不扫描，因为它包含用户并未安装的插件 [@ref-jcode-plugin-skill-scan]。插件目录里的符号链接目录会被跳过，避免跟随到不可控位置。

首次运行时还有一次性的外部导入：仅当 `~/.jcode/skills/` 不存在时，把 `~/.claude/skills/` 与 `~/.codex/skills/` 下含 `SKILL.md` 的目录复制进来；以点开头的目录跳过，目标已存在则保留先复制的那份 [@ref-jcode-skill-global]。这是复制而不是链接，之后两边不再自动同步。源码没有按仓库根目录（如存在 `.git`）扩大或缩小扫描范围的规则，也没有 `.skillignore` 一类的忽略文件机制。

## SKILL.md 的格式与专有字段 {#skills-format}

解析分两步：先按首个 `---`、其后的结束 `---` 切出 YAML frontmatter 与正文，正文去掉首尾空白后作为技能内容 [@ref-jcode-skill-format]。frontmatter 只有三个可识别字段：

| 字段 | 必填 | 类型 | 解析与用途 |
|---|---|---|---|
| `name` | 是 | 字符串 | 注册键、斜杠命令名和显示名；缺失则整个技能加载失败 |
| `description` | 是 | 字符串 | 进入系统提示的技能列表；列表里压缩空白并截到约 120 字符（第 120 个字符用省略号）[@ref-jcode-skill-prompt] |
| `allowed-tools` | 否 | 逗号分隔字符串或字符串数组 | 仅作为元数据展示；`skill_manage list` 打印 Tools 行，源码未发现据此限制工具调用的执行路径 [@ref-jcode-skill-invocation] |

其他 frontmatter 键被忽略，不会报错。若 YAML 语法失败但仍是可读的顶层键值文本，解析器回退到宽松模式，逐行读取 `name`、`description`、`allowed-tools`，忽略其余键；只有语法错误才触发宽松回退，字段类型错误仍视为加载失败 [@ref-jcode-skill-format]。资源文件没有专门清单：技能正文按 Markdown 原样保存，`Skill::load_file` 只按技能目录下的文件名读取，源码中的工具动作没有暴露通用的“读附件”入口。

官网对格式的说明只到“一个目录一个 `SKILL.md` 的 Markdown 指令包”，没有字段表；不能据此推断前端会解析更多字段。`allowed-tools` 的“仅展示”结论来自源码中缺少消费该字段的执行分支，属于源码级结论。

## 同名 Skill 的去重与优先级 {#skills-collision}

注册表以 `name` 为键存 `HashMap`，插入时若已有同名且路径不同，记录一条警告 `Skill 'name' from 'new path' shadows 'old path'`，然后直接覆盖；没有命名空间，也没有多个版本并存 [@ref-jcode-skill-collision]。因此“胜出者”完全由加载顺序决定：

1. Claude Code 插件提供的技能最先插入；
2. `~/.agents/skills/` 第二；
3. `~/.jcode/skills/` 第三，覆盖前两者 [@ref-jcode-skill-global]；
4. 会话的项目覆盖层最后合并，`.claude`、`.agents`、`.jcode` 依次插入，后者覆盖前者 [@ref-jcode-skill-project]。

同名技能不会合并正文、描述或资源，只保留最后插入的那份；项目技能不会写回共享全局表，所以两个不同仓库的会话可以各自看到不同的同名项目技能 [@ref-jcode-skill-project]。删除或改名一个技能后，旧名字不会作为别名保留。

## 名称、描述与正文何时进入上下文 {#skills-loading}

会话启动时，注册表里所有技能的名字与压缩后的描述会拼成系统提示中名为 Available Skills 的段，正文不进入系统提示 [@ref-jcode-skill-prompt]。这段文字告诉模型这些技能可由用户用 `/skillname` 调用。系统提示的分层文档确认“Memory 与当前激活技能提示”属于动态层，而基础提示、AGENTS.md、prompt overlay 等是另一套层次 [@ref-jcode-prompt-layers]。

“Available Skills”段按会话冻结：源码注释说明重写系统提示会让整段对话的 KV 缓存失效，因此会话建立后新安装的技能不再改写该段，而是在下一条用户消息前追加一次性系统提醒，列出新技能的名字与描述 [@ref-jcode-skill-announce]。被提醒过的技能名会记入会话，恢复会话时从记录里重新播种，避免重复播报。

正文只在显式调用时进入上下文：斜杠命令会把标题为 Active Skill 的提醒加技能正文追加到当前轮；工具 `skill_manage action=load` 返回带“Base directory”的正文 [@ref-jcode-skill-tool]。调用后的资源读取没有专用工具，正文只能按普通文件工具访问技能目录下的文件。

## 显式与自动调用 {#skills-invocation}

用户的显式入口是斜杠命令：`/skill-name` 单独使用时激活技能并结束输入，`/skill-name prompt` 激活技能后把后面的文字作为本轮提示；名字只允许字母、数字、`-`、`_`，解析时拒绝路径分隔符，因此终端拖入的 `/tmp/screenshot.png` 不会被误当成技能 [@ref-jcode-skill-invocation]。TUI 先查当前快照，未命中时按会话工作目录同步刷新一次再报错，所以刚写入项目的技能不必重启守护进程 [@ref-jcode-lived-session-help]。

模型侧入口是 `skill_manage` 工具，动作有 `load`、`list`、`reload`、`reload_all`、`read`；`load` 默认动作，`read` 返回描述、路径、允许工具与正文 [@ref-jcode-skill-tool]。没有单独的“自动按语义选择技能”的工具分支；系统提示只要求模型在用户询问能力时提及技能列表 [@ref-jcode-skill-prompt]。

官网声称“会话被嵌入为向量，对话匹配时注入技能，和记忆召回同一机制”，但固定源码的召回实现明确说已移除嵌入模型、BM25 预筛与侧车重排，技能列表是静态系统提示段 [@ref-jcode-docs-skills-vector] [@ref-jcode-memory-doc]。两者冲突：官网描述更像旧版行为；按本提交，自动语义注入不可确认，只能确认斜杠激活与工具加载。

运行时命令 `skills` 可查看已加载的全局/项目覆盖技能、描述、路径、活动技能与推荐技能，并刷新全局注册表；它由 harness API 的 `runtime_commands` 暴露 [@ref-jcode-runtime-commands]。

## 生效条件与策略边界 {#skills-conditions}

本提交没有找到 Skill 的信任提示、项目批准、功能开关或权限位。全局与项目目录只要存在且可读就会被加载；加载失败的文件被收集为 `load_errors`，不会阻断其他技能 [@ref-jcode-skill-global]。Claude Code 插件技能是否出现取决于 `~/.claude/plugins` 是否存在、清单是否可解析以及目录深度是否在 5 层内 [@ref-jcode-plugin-skill-scan]。

同名覆盖是唯一“策略”效果：项目来源覆盖全局，插件来源最弱 [@ref-jcode-skill-global]。源码没有“禁用某个技能”的配置键；要让它不可用只能移除目录或改名。固定源码的记忆召回已移除嵌入模型、BM25 预筛与侧车重排 [@ref-jcode-memory-doc]，因此无法用“与记忆同一机制”支持官网说法。官网的向量注入说法若成立，会引入“相关性阈值”一类条件，但本提交没有对应配置或调用链，故该条件不成立为已验证事实 [@ref-jcode-docs-skills-vector]。

## 诊断与重载 {#skills-diagnostics}

三个可观察入口：

- `skill_manage action=list`：打印每个技能的名字、描述、路径、可选允许工具，再附 jcode 推荐但未安装的技能，以及所有被拒绝的 `SKILL.md` 路径与解析错误 [@ref-jcode-skill-tool]；
- `skill_manage action=reload` 与 `reload_all`：前者按名字重读单个文件，文件被删则从注册表移除；后者清空并重载全局来源，返回全局数量与会话实际数量 [@ref-jcode-skill-tool]；
- 运行时命令 `skills`：以结构化结果返回加载状态并刷新全局注册表，适合远端或 SDK 客户端 [@ref-jcode-runtime-commands]。

重载后不会重写已存在会话的“Available Skills”系统提示段，新技能只会通过下一轮的一次性提醒出现；这是缓存稳定性的有意设计 [@ref-jcode-skill-announce]。项目覆盖层每次访问都从磁盘重读，所以项目内新增或修改技能不依赖 `reload_all`，但全局技能必须重载 [@ref-jcode-skill-tool]。

排查“文件已写但没出现”时，先看 `list` 是否把它列入 `Skipped ... skill file(s)` 并给出 YAML 错误；再确认文件名必须是目录内的 `SKILL.md`，而不是顶层散文件；最后确认同名技能是否被更晚来源遮蔽，日志里会有 shadows 警告 [@ref-jcode-skill-collision] [@ref-jcode-skill-format]。源码没有专门的 skill 调试子命令或每技能健康检查。
