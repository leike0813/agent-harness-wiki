---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-skills-v1
harness_id: mimo-code
topic: skills
title: "MiMo Code CLI 的 Skills：根目录、发现、格式、加载与诊断"
sections:
  - section_id: skills-roots
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-roots-order, ref-mimo-code-skills-scan-external, ref-mimo-code-skills-scan-config, ref-mimo-code-skills-builtin, ref-mimo-code-skills-config, ref-mimo-code-skills-builtin-flags, ref-mimo-code-readme-skills-env]
  - section_id: skills-discovery
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-roots-order, ref-mimo-code-skills-scan-external, ref-mimo-code-skills-parsecache, ref-mimo-code-skills-refresh, ref-mimo-code-readme-skills-env]
  - section_id: skills-collision
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-override, ref-mimo-code-skills-command, ref-mimo-code-readme-skills-intro]
  - section_id: skills-format
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-info, ref-mimo-code-skills-markdown, ref-mimo-code-skills-tool-content]
  - section_id: skills-extensions
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-info, ref-mimo-code-skills-config, ref-mimo-code-skills-scan-config, ref-mimo-code-skills-builtin, ref-mimo-code-skills-builtin-flags, ref-mimo-code-readme-skills-env]
  - section_id: skills-loading-invocation
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-announce, ref-mimo-code-skills-available, ref-mimo-code-skills-mention, ref-mimo-code-skills-tool, ref-mimo-code-skills-search, ref-mimo-code-skills-tool-content, ref-mimo-code-skills-command, ref-mimo-code-skills-flags]
  - section_id: skills-conditions
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-builtin-flags, ref-mimo-code-skills-flags, ref-mimo-code-skills-builtin, ref-mimo-code-skills-available, ref-mimo-code-skills-info, ref-mimo-code-skills-override]
  - section_id: skills-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-skills-refresh, ref-mimo-code-skills-parsecache, ref-mimo-code-skills-command, ref-mimo-code-skills-tool, ref-mimo-code-config-debug]
questions:
  - question_id: skills.roots
    answers:
      - surface_ids: [cli]
        section_id: skills-roots
        status: answered
        source_refs: [ref-mimo-code-skills-roots-order, ref-mimo-code-skills-scan-external, ref-mimo-code-skills-scan-config, ref-mimo-code-skills-builtin, ref-mimo-code-skills-config, ref-mimo-code-skills-builtin-flags, ref-mimo-code-readme-skills-env]
  - question_id: skills.discovery
    answers:
      - surface_ids: [cli]
        section_id: skills-discovery
        status: answered
        source_refs: [ref-mimo-code-skills-roots-order, ref-mimo-code-skills-scan-external, ref-mimo-code-skills-parsecache, ref-mimo-code-skills-refresh, ref-mimo-code-readme-skills-env]
  - question_id: skills.collision
    answers:
      - surface_ids: [cli]
        section_id: skills-collision
        status: answered
        source_refs: [ref-mimo-code-skills-override, ref-mimo-code-skills-command]
  - question_id: skills.format
    answers:
      - surface_ids: [cli]
        section_id: skills-format
        status: answered
        source_refs: [ref-mimo-code-skills-info, ref-mimo-code-skills-markdown, ref-mimo-code-skills-tool-content]
  - question_id: skills.extensions
    answers:
      - surface_ids: [cli]
        section_id: skills-extensions
        status: answered
        source_refs: [ref-mimo-code-skills-info, ref-mimo-code-skills-config, ref-mimo-code-skills-scan-config, ref-mimo-code-skills-builtin, ref-mimo-code-skills-builtin-flags]
  - question_id: skills.loading
    answers:
      - surface_ids: [cli]
        section_id: skills-loading-invocation
        status: answered
        source_refs: [ref-mimo-code-skills-announce, ref-mimo-code-skills-available, ref-mimo-code-skills-mention, ref-mimo-code-skills-tool, ref-mimo-code-skills-tool-content, ref-mimo-code-skills-command]
  - question_id: skills.invocation
    answers:
      - surface_ids: [cli]
        section_id: skills-loading-invocation
        status: answered
        source_refs: [ref-mimo-code-skills-mention, ref-mimo-code-skills-tool, ref-mimo-code-skills-search, ref-mimo-code-skills-command, ref-mimo-code-skills-flags]
  - question_id: skills.conditions
    answers:
      - surface_ids: [cli]
        section_id: skills-conditions
        status: answered
        source_refs: [ref-mimo-code-skills-builtin-flags, ref-mimo-code-skills-flags, ref-mimo-code-skills-builtin, ref-mimo-code-skills-available, ref-mimo-code-skills-info, ref-mimo-code-skills-override]
  - question_id: skills.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: skills-diagnostics
        status: answered
        source_refs: [ref-mimo-code-skills-refresh, ref-mimo-code-skills-parsecache, ref-mimo-code-skills-tool, ref-mimo-code-config-debug]
---

本章固定来源是 XiaomiMiMo/MiMo-Code 仓库 commit `0435afc6` 的 `packages/cli/src/skill`、`packages/cli/src/tool/skill*.ts`、`packages/cli/src/session/prompt.ts`、`packages/cli/src/config/skills.ts`、`packages/cli/src/flag/flag.ts` 与仓库 README。官方站点 `https://mimo.xiaomi.com/coder` 未作为本章引用，因为其页面不是可归档的 Markdown 文档；所有结论均来自该提交的源码，不映射到某个 npm 版本。

## 技能根目录与作用域 {#skills-roots}

技能根按固定顺序扫描，后来扫描到的同名技能在非内置类型中胜出 [@ref-mimo-code-skills-roots-order]。完整顺序如下：

| 顺序 | 根 | 启用条件 |
| --- | --- | --- |
| 1 | 内置技能包：数据目录下 `builtin_skills/安装版本/skills/*/SKILL.md` | 默认关闭；环境变量 `MIMOCODE_DISABLE_BUILTIN_SKILLS=false` 才启用 |
| 2 | `~/.claude/skills`、`~/.codex/skills`、`~/.opencode/skills`、`~/.agents/skills` | `.agents` 默认开，其余品牌目录分别由 `MIMOCODE_ENABLE_*_SKILLS` 开启 |
| 3 | 从当前目录向工作区根逐级向上的同名品牌目录 | 与用户级相同的开关 |
| 4 | 配置目录中的 `skill/` 与 `skills/`（`{skill,skills}/**/SKILL.md`） | 全局配置目录、项目 `.mimocode` 目录、`MIMOCODE_CONFIG_DIR` |
| 5 | `skills.paths` 列出的额外目录 | 绝对路径、`~/` 展开或相对当前目录 |
| 6 | `skills.urls` 拉取的远程技能缓存 | 见扩展一节 |

用户级扫描把品牌目录拼到 `Global.Path.home` 下；项目级扫描用 `up` 从当前目录上溯到 `worktree`，遇到可访问的目录就扫描 `skills/**/SKILL.md` [@ref-mimo-code-skills-scan-external]。内置根只在启用时被当作候选根，官方文档/媒体技能与代理 CLI 技能还会按开关从提取集合中剔除 [@ref-mimo-code-skills-builtin] [@ref-mimo-code-skills-builtin-flags]。配置目录按 `ConfigPaths.directories` 的顺序出现，因此 `~/.mimocode/skills`、项目 `.mimocode/skills` 与 `MIMOCODE_CONFIG_DIR` 都能生效 [@ref-mimo-code-skills-scan-config]。`skills.paths` 的 `~/` 会展开为用户 home，相对路径相对当前工作目录，目录不存在只记一条 `skill path not found` 警告并跳过 [@ref-mimo-code-skills-scan-config] [@ref-mimo-code-skills-config]。`MIMOCODE_HOME` 改变数据/config 根后，内置根会落到该根目录的 `data/builtin_skills` 下；默认 XDG 数据目录为 `~/.local/share/mimocode`。

```jsonc
// 依据 config/skills.ts 与 skill/index.ts 的扫描器；项目 .mimocode/mimocode.jsonc
{
  "skills": {
    "paths": ["~/my-skills", "./team-skills"],
    "urls": ["https://example.com/.well-known/skills/"]
  }
}
```

`skills.paths` 只增加扫描根，不改变扫描深度；`skills.urls` 会先取索引并下载到缓存，再把每个下载目录加入扫描。默认安装不启用任何内置技能，因此空的用户目录通常得到“没有技能”的合法结果，而不是故障 [@ref-mimo-code-readme-skills-env]。

## 发现：扫描时机、深度与忽略规则 {#skills-discovery}

- 首次需要技能时按目录构建快照；之后每次 `refresh()` 都重扫全部根。单目录同一时刻只允许一次扫描（single-flight），并发的刷新按 ticket 等待至少与自己同时或更晚开始的扫描 [@ref-mimo-code-skills-refresh]。
- 深度由 glob 决定：品牌目录是 `skills/**/SKILL.md`，MiMoCode 配置目录是 `{skill,skills}/**/SKILL.md`，内置是 `skills/*/SKILL.md`，自定义 `skills.paths` 是 `**/SKILL.md` [@ref-mimo-code-skills-roots-order]。因此项目 `.mimocode/skills/技能名/SKILL.md` 可命中，嵌套在技能目录里的 `references/SKILL.md` 也会被发现并成为另一个候选（是否成为有效技能还取决于同名冲突规则）。
- glob 开启 `symlink: true`、`include: "file"`，但默认不开启 `dot`；品牌根注释明确“外部扫描不会匹配 `skills/` 下的点分路径段”，README 也这样写明 [@ref-mimo-code-skills-scan-external] [@ref-mimo-code-readme-skills-env]。内置与配置目录扫描同样不传 `dot`，所以隐藏目录默认不进入。
- 解析结果按文件 `mtime` 与 `size` 缓存；同一路径内容未变就不重读。解析失败也被缓存，错误只按该文件版本报告一次 [@ref-mimo-code-skills-parsecache]。
- 内置技能包首次提取后按版本标记缓存；`reload()` 会清空内置缓存、远程拉取缓存和解析缓存，再触发刷新 [@ref-mimo-code-skills-refresh]。

## 同名冲突与覆盖 {#skills-collision}

构建结果时同名技能只保留一个记录，规则是“用户覆盖内置优先”，其余重复只记警告 [@ref-mimo-code-skills-override]：

1. 若新候选是内置技能、而已有记录是非内置，则保留已有非内置记录；
2. 若新候选是非内置、而已有记录是内置，则用非内置覆盖内置，并记 `user skill overrides bundled`；
3. 两者同为内置或同为非内置时，后扫描到的候选覆盖先前的，并记 `duplicate skill name`，不保留命名空间。

由于扫描顺序是“内置 → 用户品牌目录 → 项目品牌目录 → 配置目录 → 额外路径 → 远程缓存”，后出现者通常意味着项目或用户更近的作用域胜出。斜杠命令的命名空间另有一套规则：内置命令与配置命令先合并，MCP prompt 覆盖同名命令，而技能永远不会覆盖已有命令；同名技能在被 `Command.list` 转成命令时会被跳过 [@ref-mimo-code-skills-command]。因此一个与 `/review` 命令同名的技能不能通过 `/review` 触发，但模型仍可通过技能工具加载它。README 对“用户技能覆盖内置”的说明与源码规则一致 [@ref-mimo-code-readme-skills-intro]。

## SKILL.md 的格式与资源 {#skills-format}

`SKILL.md` 使用 YAML frontmatter 加 Markdown 正文。解析器先尝试严格的 YAML 解析，失败时用兼容回退：把含冒号的未加引号值转成块标量，再解析一次；两次都失败会抛 `FrontmatterError` 并发布会话错误 [@ref-mimo-code-skills-markdown]。字段集合由 zod 对象定义 [@ref-mimo-code-skills-info]：

| 字段 | 必须 | 类型/限制 | 用途 |
| --- | --- | --- | --- |
| `name` | 是 | 字符串，作为技能唯一键 | 目录、斜杠命令与技能工具查找名 |
| `description` | 是 | 字符串 | 技能目录条目与 BM25 检索文本 |
| `aliases` | 否 | 字符串数组 | 检索与本地化别名匹配 |
| `disable-model-invocation` | 否 | 布尔 | 模型不可见/不可加载，仅用户可 `/name` 启动 |

`location`、`content`、`bundled` 由宿主填充，不是 frontmatter 字段。正文按原样保存，加载时由宿主包裹成 skill_content 标签，并附上技能目录与文件列表；文件列表来自 ripgrep，最多取 `MIMOCODE_SKILL_SEARCH_FILE_SAMPLE_LIMIT`（默认 10）个非 `SKILL.md` 文件，并明确标注“file list is sampled” [@ref-mimo-code-skills-tool-content]。资源目录（`scripts/`、`references/` 等）不参与解析，只是加载后可按 base directory 相对读取的文件。名称不匹配目录名不是错误：源码不做 `NameMismatchError` 的检查，`name` 直接来自 frontmatter；只有 frontmatter 缺字段或类型错误会静默跳过该候选。

## 扩展字段、远程拉取与内置技能 {#skills-extensions}

- `aliases` 是宿主识别的专有 frontmatter 字段，参与技能检索；`disable-model-invocation` 是另一专有字段，影响模型可达性而不影响权限授权 [@ref-mimo-code-skills-info]。
- `skills.paths` 与 `skills.urls` 是配置扩展点，前者只增扫描根，后者按索引协议拉取 [@ref-mimo-code-skills-config]。远程拉取请求索引 URL 下的 `index.json`，索引形如 `{ "skills": [ { "name": "...", "files": ["SKILL.md", ...] } ] }`；宿主要求 `files` 含 `SKILL.md`，随后按文件相对该技能目录下载到缓存目录，单技能失败只丢弃该目录 [@ref-mimo-code-skills-scan-config]。缓存中的空结果 5 分钟后重试，非空结果在进程生命周期内复用。
- 内置技能由打包 bundle 提取到数据目录下的 `builtin_skills/安装版本/skills`。提取前计算启用集合：`MIMOCODE_DISABLE_OFFICIAL_SKILLS` 排除 `docx-official`、`pdf-official`、`pptx-official`、`xlsx-official`、`html-to-video-pipeline`；`MIMOCODE_ENABLE_AGENT_CLI_SKILLS` 未开时排除 `claude-code`、`codex`、`grok-build` [@ref-mimo-code-skills-builtin]。版本标记文件 `.extracted` 保存版本与启用集合，内容一致就不重复提取；不一致时删除未启用的旧目录再写入 [@ref-mimo-code-skills-builtin-flags]。
- 启用内置技能的开关语义是反直觉的：`MIMOCODE_DISABLE_BUILTIN_SKILLS` 默认视为 true；只有显式设为 `false` 或 `0` 时才启用 [@ref-mimo-code-skills-builtin-flags]。README 用 `MIMOCODE_DISABLE_BUILTIN_SKILLS=false` 描述这一点 [@ref-mimo-code-readme-skills-env]。

## 加载与调用 {#skills-loading-invocation}

技能进入模型上下文分三层：

1. **目录层**：每个用户回合开始时重扫技能根，把 `modelInvocable` 技能的 `name`、`description`、`location` 渲染成用户侧 synthetic reminder；首次是完整目录，之后只注入新增、变更、删除的增量 [@ref-mimo-code-skills-announce]。若当前 agent 的权限把 `skill` 整体禁用，目录直接为空 [@ref-mimo-code-skills-available]。
2. **正文层**：用户消息里的 `/name` 提及（代码块内除外）会触发自动加载，最多 3 个，其余提示模型再用技能工具逐个加载；两个及以上技能还会注入编排提示 [@ref-mimo-code-skills-mention]。斜杠命令 `/技能名` 走同一注入点，正文以 synthetic part 追加到该用户消息 [@ref-mimo-code-skills-command]。
3. **工具层**：模型调用 `skill({ skill, args? })`，宿主按名字取快照（缺失时先刷新一次），检查 `disable-model-invocation`，再走 `permission.skill` 审批，最后渲染正文与文件列表返回 [@ref-mimo-code-skills-tool]。`skill_search` 在 `MIMOCODE_ENABLE_SKILL_SEARCH` 开启时注册，用精确名/别名与 BM25 打分；最高分不低于 `0.85` 时直接加载，否则只返回候选供模型判断 [@ref-mimo-code-skills-search]。正文渲染包含 `Arguments: ...`，并声明相对路径以技能目录为基准 [@ref-mimo-code-skills-tool-content]。

用户侧还有 `/skills` 选择器；`MIMOCODE_DISABLE_SLASH_SKILLS=1` 只把技能从斜杠补全中隐藏，技能仍可被模型加载或用 `/name` 直接输入 [@ref-mimo-code-skills-flags]。技能不覆盖配置命令或 MCP prompt；反向也不覆盖技能工具入口。

## 条件：开关、权限与信任 {#skills-conditions}

| 条件 | 作用范围 | 结果 |
| --- | --- | --- |
| `MIMOCODE_DISABLE_BUILTIN_SKILLS` 非 `false`/`0`（默认） | 内置根 | 内置技能完全不提取、不进入目录、不可调用 |
| `MIMOCODE_DISABLE_OFFICIAL_SKILLS=true` | 官方文档/媒体五件套 | 提取集合与运行时目录都排除它们 |
| `MIMOCODE_ENABLE_AGENT_CLI_SKILLS` 未开 | `claude-code`、`codex`、`grok-build` | 不提取，也不可能被调用 |
| `MIMOCODE_DISABLE_AGENTS_SKILLS=true` | `~/.agents` 与项目 `.agents` | 关闭开放标准扫描 |
| `MIMOCODE_ENABLE_CLAUDE_CODE_SKILLS` / `_CODEX_SKILLS` / `_OPENCODE_SKILLS` 未开 | 对应品牌目录 | 默认不扫描 |
| `permission.skill: deny` 或 agent 规则拒绝 | 技能整体或某个名字 | `available` 排除，目录为空或单条不可用 |
| `disable-model-invocation: true` | 单技能 | 目录、搜索与工具都不可见；用户 `/name` 仍可加载 |

内置开关的默认值来自 flag 定义，提取集合与扫描集合使用同一组判断 [@ref-mimo-code-skills-builtin-flags] [@ref-mimo-code-skills-builtin]。权限过滤只发生在 `available` 与 `modelInvocable` 两处，`all()` 始终返回全部可见文件，因此 `mimo debug skill` 会列出因权限不可用的条目 [@ref-mimo-code-skills-available]。`disable-model-invocation` 的注释明确它区别于授权：授权由 `permission.skill` 决定，`deny` 表示任何人都不可用 [@ref-mimo-code-skills-info]。斜杠补全的隐藏开关与模型可达性无关，见 `MIMOCODE_DISABLE_SLASH_SKILLS` 的定义 [@ref-mimo-code-skills-flags]；同名覆盖规则见冲突节 [@ref-mimo-code-skills-override]。项目信任没有独立开关；项目配置、技能目录与命令会随项目 `.mimocode` 一起加载，若需要禁用项目级来源，只能使用 `MIMOCODE_DISABLE_PROJECT_CONFIG`（同时影响配置目录与项目指令）。

## 诊断与重载 {#skills-diagnostics}

- `mimo debug skill` 在启动引导后输出 `skill.all()` 的 JSON，包含 `name`、`description`、`location`、`content`、`bundled` 等；它不做权限过滤，适合确认“文件是否被解析” [@ref-mimo-code-skills-tool]。
- `mimo debug config` 输出解析合并后的完整配置，可确认 `skills.paths`/`skills.urls` 是否真的进入合并结果 [@ref-mimo-code-config-debug]。
- 普通刷新：技能工具在未命中时会先 `refresh()` 再报缺失，所以新建目录后无需重启即可被工具发现 [@ref-mimo-code-skills-tool]。命令列表每次查询也重扫技能，使新增技能立即可见于 `/` 补全 [@ref-mimo-code-skills-command]。
- 完整重载：`Skill.reload()` 清空内置提取、远程拉取与解析缓存并重扫；工具注册表在写入/编辑 `.mimocode/tools` 或 `.mimocode/skills` 下的文件后调用 `registry.reload()`，间接触发它 [@ref-mimo-code-skills-refresh]。
- 常见故障定位：路径不存在会有一条 warn 日志；frontmatter 解析失败会发布 `Session.Event.Error` 并记录 `failed to load skill`，但错误按文件版本缓存，修复后需变更 mtime/size 或重启才能重新解析 [@ref-mimo-code-skills-parsecache]。目录列表为空且没有任何内置技能时，先确认 `MIMOCODE_DISABLE_BUILTIN_SKILLS` 是否被显式设为 `false`。

固定来源没有提供技能专用的 `list`/`validate` CLI 子命令或遥测面板；上述三条路径是源码中仅有的可观察入口。
