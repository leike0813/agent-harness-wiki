---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-skills-v1
harness_id: letta-code
topic: skills
title: Letta Code CLI 的 Skill 机制：四类来源、递归扫描、同名覆盖、frontmatter 字段与加载诊断
sections:
  - section_id: skills-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-skills-scopes
      - ref-letta-code-skills-dirs
  - section_id: skills-roots
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-bundled
      - ref-letta-code-skills-dirs
      - ref-letta-code-skills-memory-dirs
      - ref-letta-code-skills-roots
  - section_id: skills-discovery
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-payload
      - ref-letta-code-skills-walk
  - section_id: skills-collision
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-memory-precedence
      - ref-letta-code-skills-order
      - ref-letta-code-skills-parse-fields
      - ref-letta-code-skills-read-order
  - section_id: skills-format
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-interface
      - ref-letta-code-skills-parse-fields
      - ref-letta-code-skills-parse-return
  - section_id: skills-extensions
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-interface
      - ref-letta-code-skills-parse-return
      - ref-letta-code-skills-render
  - section_id: skills-loading
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-skills-payload
      - ref-letta-code-skills-reminder
      - ref-letta-code-skills-render
      - ref-letta-code-skills-tool
      - ref-letta-code-skills-update-reminder
  - section_id: skills-invocation
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-skills-flags
      - ref-letta-code-docs-skills-install
      - ref-letta-code-docs-skills-invoke
      - ref-letta-code-skills-parse-return
      - ref-letta-code-skills-tool
  - section_id: skills-conditions
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-skills-flags
      - ref-letta-code-skills-memory-dirs
      - ref-letta-code-skills-roots
      - ref-letta-code-skills-selection
  - section_id: skills-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-skills-install
      - ref-letta-code-docs-skills-invoke
      - ref-letta-code-skills-payload
      - ref-letta-code-skills-read-order
questions:
  - question_id: skills.roots
    answers:
      - surface_ids:
          - cli
        section_id: skills-roots
        status: answered
        source_refs:
          - ref-letta-code-skills-dirs
          - ref-letta-code-skills-roots
          - ref-letta-code-skills-bundled
          - ref-letta-code-skills-memory-dirs
  - question_id: skills.discovery
    answers:
      - surface_ids:
          - cli
        section_id: skills-discovery
        status: answered
        source_refs:
          - ref-letta-code-skills-walk
          - ref-letta-code-skills-payload
  - question_id: skills.collision
    answers:
      - surface_ids:
          - cli
        section_id: skills-collision
        status: answered
        source_refs:
          - ref-letta-code-skills-order
          - ref-letta-code-skills-memory-precedence
          - ref-letta-code-skills-read-order
  - question_id: skills.format
    answers:
      - surface_ids:
          - cli
        section_id: skills-format
        status: answered
        source_refs:
          - ref-letta-code-skills-parse-fields
          - ref-letta-code-skills-parse-return
          - ref-letta-code-skills-interface
  - question_id: skills.extensions
    answers:
      - surface_ids:
          - cli
        section_id: skills-extensions
        status: partial
        source_refs:
          - ref-letta-code-skills-parse-return
          - ref-letta-code-skills-render
          - ref-letta-code-skills-interface
  - question_id: skills.loading
    answers:
      - surface_ids:
          - cli
        section_id: skills-loading
        status: answered
        source_refs:
          - ref-letta-code-skills-payload
          - ref-letta-code-skills-reminder
          - ref-letta-code-skills-update-reminder
          - ref-letta-code-skills-tool
          - ref-letta-code-skills-render
  - question_id: skills.invocation
    answers:
      - surface_ids:
          - cli
        section_id: skills-invocation
        status: answered
        source_refs:
          - ref-letta-code-skills-tool
          - ref-letta-code-skills-parse-return
          - ref-letta-code-docs-skills-invoke
          - ref-letta-code-docs-cli-skills-flags
  - question_id: skills.conditions
    answers:
      - surface_ids:
          - cli
        section_id: skills-conditions
        status: answered
        source_refs:
          - ref-letta-code-skills-selection
          - ref-letta-code-skills-roots
          - ref-letta-code-docs-cli-skills-flags
          - ref-letta-code-skills-memory-dirs
  - question_id: skills.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: skills-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-skills-payload
          - ref-letta-code-skills-read-order
          - ref-letta-code-docs-skills-install
          - ref-letta-code-docs-skills-invoke
---

## 固定来源与适用范围 {#skills-scope}

本章依据两类固定来源：官方仓库 `letta-ai/letta-code` 在提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 上的源码，以及同一时期抓取的官方文档页 `https://docs.letta.com/configuration/skills/index.md`。源代码快照没有软件版本映射，文档页也未标注适用版本，因此本章结论只对这两个快照成立，不能外推到任一 npm 发行版 [@ref-letta-code-skills-dirs][@ref-letta-code-docs-skills-scopes]。

Letta Code 明确声明自己实现开放 Agent Skills 标准，并把 Skill 划分为四类来源：项目（`.agents/skills`）、电脑（`~/.letta/skills`）、智能体自身记忆（`${MEMORY_DIR}/skills`）以及随 harness 打包的内置 Skill [@ref-letta-code-docs-skills-scopes]。源码中的来源枚举与之一致，取值为 `bundled`、`global`、`agent`、`project` 四项，可作为 `--skill-sources` 的取值 [@ref-letta-code-skills-dirs]。

本章只调查 `cli` 界面。文档同时声明 Skill 在 web、desktop、sdk 界面可用，但本轮没有对应界面的证据，按固定问题的界面规则不写成结论。

## Skill 的查找位置与路径推导 {#skills-roots}

路径不由单一常量决定，而是由 home、当前工作目录和若干环境变量分别推导：

| 来源 | 位置 | 路径如何确定 |
|---|---|---|
| `project` | `.agents/skills` | `join(当前工作目录, ".agents", "skills")` |
| `project`（旧布局） | `.skills` | `join(当前工作目录, ".skills")` |
| `project`（`--skills`） | 用户指定的目录 | `--skills path` 覆盖 `getSkillsDirectory()` 的返回值 |
| `global` | `~/.letta/skills` | `resolveGlobalStateDir() + "skills"` |
| `agent` | `状态目录/agents/agentId/memory/skills` | 需要当前 `agentId` |
| `agent`（MemFS 备用） | `$LETTA_MEMORY_DIR/skills` 或 `$MEMORY_DIR/skills` | 当 scoped memory 目录不存在时使用 |
| `bundled` | 包内 `skills/builtin/letta` 与 `skills/builtin/shared` | 由模块自身所在目录推导 |

表内前三项是 `project` 的候选根，会同时参与扫描：配置目录、旧 `.skills` 目录和主 `.agents/skills` 目录 [@ref-letta-code-skills-roots]。全局目录与智能体目录只在对应来源开启时才加入，且智能体目录要求存在 `agentId` [@ref-letta-code-skills-dirs]。

`~` 的实际展开取决于 `resolveGlobalStateDir`：优先 `LETTA_CONFIG_DIR`（必须是绝对路径，否则抛错），其次旧变量 `LETTA_HOME`，最后 `$HOME/.letta`。`~/.letta/skills` 因此不是硬编码字符串，而是“全局状态目录 + skills” [@ref-letta-code-skills-dirs][@ref-letta-code-skills-memory-dirs]。

MemFS 路径优先使用 `resolveScopedMemoryDir({ agentId })` 返回的目录；该目录不存在时退回 `LETTA_MEMORY_DIR` 或 `MEMORY_DIR`，再拼上 `skills` 子目录。因此同一个 agent 在 MemFS 正常挂载时读取 `agents/id/memory/skills`，在未挂载时可能读取环境变量指向的目录 [@ref-letta-code-skills-memory-dirs]。

内置 Skill 不从用户文件系统读取，而是从代码包内的 `src/skills/builtin` 读取；源码布局下会解析到与之同级的 `skills/builtin` 目录，打包后则从模块旁加载。`shared` 子目录与 `letta` 子目录都会被扫描 [@ref-letta-code-skills-bundled]。

## 扫描时机、目录深度与符号链接 {#skills-discovery}

发现过程是在每次构建 Skill 载荷时对每个根做递归遍历，而不是只读一层目录。实现要点：

- 以根目录为起点深度递归，任意深度的子目录都会被进入；命中条件是文件名大小写不敏感地等于 `SKILL.MD`（实现里用 `entry.name.toUpperCase() === "SKILL.MD"`），所以 `SKILL.md`、`Skill.md` 都算 [@ref-letta-code-skills-walk]。
- 每进入一个目录先 `realpath`，并用 `visitedRealPaths` 集合去重；指向同一真实目录的符号链接不会导致无限递归。符号链接文件或目录会先 `stat` 再判断是目录还是文件，因此链接后的目录同样会被扫描 [@ref-letta-code-skills-walk]。
- 单个文件解析失败（例如缺少必需字段、YAML 损坏）不会中断整次发现，而是以 `{ path, message }` 记录进 `errors` 数组并继续扫描其他条目 [@ref-letta-code-skills-walk]。
- 结果由 `buildClientSkillsPayload` 缓存，缓存键包含 cwd、各根目录、来源选择、内存目录集合；目录内容变化由 watcher 监听根目录并失效缓存，构建时也会检查 checkout 代次 [@ref-letta-code-skills-payload]。

固定来源没有给出忽略规则（例如是否跳过隐藏目录、`node_modules`、`.git`）。实现代码里没有这类跳过逻辑，因此“隐藏目录也会被扫描”是源码级结论，而不是官方文档承诺。

## 同名 Skill 的去重、覆盖与读取顺序 {#skills-collision}

发现阶段以 `id` 为键建立 Map，同名 Skill 后写覆盖先写。顺序固定为：先 `bundled`，再 `global`，再 `agent`（需要 agentId），最后 `project` [@ref-letta-code-skills-order]。因此：

- 项目目录可以覆盖全局目录与内置 Skill；
- 智能体 MemFS 目录可以覆盖全局与内置；
- 内置 Skill 是兜底，只有同 id 无人提供时才可见。

内存目录（MemFS 与共享记忆）的处理更保守：只有当同一个 id 的现有条目不是 `project` 或 `agent` 来源时才写入，避免内存目录反向覆盖项目/智能体目录 [@ref-letta-code-skills-memory-precedence]。

读取正文时的查找顺序与发现阶段不完全相同：先项目候选（cwd 的 `.agents/skills`、`--skills` 目录、云端仓库目录），再 `agent` 目录，再内存目录，再共享记忆，再全局目录，最后才是内置 Skill [@ref-letta-code-skills-read-order]。这意味着即便发现阶段由项目条目胜出，工具执行时也会按上述顺序逐个根查找同一 id，找到第一个能读取文件的位置。

`id` 的来源依次是 frontmatter `id`、frontmatter `name`、相对根目录的路径（根目录下的 `SKILL.md` 记为 `root`） [@ref-letta-code-skills-parse-fields]。两个不同目录中 `name` 相同但 `id` 不同的 Skill 不会被去重，因为 Map 的键是 `id`。

## SKILL.md 的 frontmatter 与正文解析 {#skills-format}

解析入口是 `parseFrontmatter(content)`，返回 `{ frontmatter, body }`；frontmatter 键值被保留为字符串或字符串数组。宿主实际读取的字段如下 [@ref-letta-code-skills-parse-fields][@ref-letta-code-skills-parse-return]：

| 字段 | 类型 | 必需 | 作用与默认 |
|---|---|---|---|
| `id` | 字符串 | 否 | Skill 唯一键；缺省时依次退化到 `name`、相对路径 |
| `name` | 字符串 | 否 | 展示名；缺省时用 `title`，再退化为 id 末段并转成标题式 |
| `title` | 字符串 | 否 | 仅作为 `name` 的次选来源 |
| `description` | 字符串 | 否 | 进入模型可见列表的描述；缺省时取正文第一段，仍为空则写 `No description available` |
| `when_to_use` | 字符串 | 否 | 追加到描述后，形成两段文本 |
| `argument-hint` | 字符串 | 否 | 记录到 `argumentHint`，供界面提示 |
| `disable-model-invocation` | 布尔字符串 | 否 | 默认 `false`；为 `true` 时模型不能通过 Skill 工具加载 |
| `user-invocable` | 布尔字符串 | 否 | 默认 `true`；为 `false` 时用户不能直接调用 |
| `category` | 字符串 | 否 | 记录分类，不参与可见性判断 |
| `tags` | 数组或空格分隔字符串 | 否 | 记录标签，不参与可见性判断 |

布尔字段只接受字符串 `"true"` / `"false"`（大小写不敏感），其他值视为未设置。字符串字段会去掉首尾成对的单双引号。`description` 的兜底是正文去除首尾空白后按空行切分的第一段，这也是“只写正文不写 frontmatter”的 Skill 仍能出现在技能列表的原因 [@ref-letta-code-skills-parse-fields]。

正文不做结构化解析，原样作为 `systemPrompt` 源材料；加载时只做两处文本替换（见下节）。解析出的 `Skill` 记录包含 `path` 与 `source`，用于后续读取与诊断 [@ref-letta-code-skills-interface]。

## 专有字段、资源目录与占位符 {#skills-extensions}

除通用字段外，本宿主对以下扩展做了实际处理：

- `disable-model-invocation`：加载正文时 `renderSkillContent` 会再次检查该字段，为真且未显式允许时抛出错误，错误文案说明该 Skill 只能由用户直接调用 [@ref-letta-code-skills-render]。
- `user-invocable`：解析为 `userInvocable`，默认 `true`；源码提供 `isUserInvocableSkill` 判断，供界面层过滤 [@ref-letta-code-skills-interface]。
- `argument-hint`、`category`、`tags`：解析并保存在 Skill 记录中，源码未展示它们对模型曝光或调用策略的影响 [@ref-letta-code-skills-parse-return]。
- 目录占位符：正文中的 `SKILL_DIR` 标签与 `${CLAUDE_SKILL_DIR}` 会被替换为实际 Skill 目录的绝对路径，随后追加一行“Skill directory: …”和“相对路径相对该目录”的提示 [@ref-letta-code-skills-render]。
- 资源清单：加载时递归列出 Skill 目录内除 `SKILL.md` 以外的文件，按名称排序，最多 200 条；超出时追加截断标记。清单以文件路径列表注入，不读取文件内容 [@ref-letta-code-skills-render]。

内置 Skill 的目录结构展示了宿主接受的附加形态：`references/*.md`、`scripts/*.mjs|ts`、`assets/*`。例如 `creating-skills` 带 `scripts/init-skill.ts`、`validate-skill.ts`，`using-mcp-tools` 带 `scripts/manage-managed-events.mjs`。官方文档也说明 Skill 可以包含可执行脚本，脚本以所选电脑上的工具与权限运行 [@ref-letta-code-skills-render]。

未发现对额外清单文件（如 `package.json`、`letta.yaml`）的解析；除 frontmatter 与资源清单外，固定来源没有 Skill 级元数据格式。

## 名称、描述与正文进入模型上下文的时机 {#skills-loading}

Skill 分两阶段进入上下文：

1. 每轮构建消息时，客户端生成 `clientSkills` 列表，只包含 `name` 与 `description`（以及 `id`、`path`、`source` 等辅助字段），不包含正文。与此同时生成 `skillPathById`，供宿主把 id 映射到磁盘路径 [@ref-letta-code-skills-payload]。
2. 系统提示中会出现技能列表提醒，每行格式为 `- id (source): description`，只列 `disableModelInvocation !== true` 的条目 [@ref-letta-code-skills-reminder]。
3. 模型决定使用某 Skill 时调用 Skill 工具，工具读取对应 `SKILL.md`，执行占位符替换、追加资源清单，并把正文包在技能内容标签中排队注入本轮对话 [@ref-letta-code-skills-tool][@ref-letta-code-skills-render]。

技能集合变化时不会重写整段系统提示，而是生成一条增量系统提醒，列出新增、描述变更和被移除的 Skill，并声明该提醒取代此前列表 [@ref-letta-code-skills-update-reminder]。因此“改完文件何时生效”取决于下一次构建载荷：缓存失效后新名字/描述进入列表，正文则在下一次 Skill 调用时重新读取。

正文只在调用时读取，资源文件不会被预读。这解释了为什么 Skill 可以携带大体积参考资料而不会挤占上下文，代价是首次调用必须能读到原路径。

## 显式与自动调用，以及禁用条件 {#skills-invocation}

三种调用路径都有固定来源：

- 模型自动调用：模型看到技能列表后自行决定，通过 Skill 工具按名称读取。工具对参数做非空校验，找不到时返回“Skill not found”类错误 [@ref-letta-code-skills-tool]。
- 用户显式调用：交互提示里使用斜杠语法 `/skill-name [可选指令]`，宿主把 Skill 指令载入对话后继续执行剩余请求；`/skills` 可按来源浏览可用 Skill [@ref-letta-code-docs-skills-invoke]。
- 安装后立即可用：`letta install skill-source --agent agent-id` 把 Skill 写入智能体 MemFS，之后按 `agent` 来源被发现 [@ref-letta-code-docs-skills-install]。

禁用条件分两类。字段级：`disable-model-invocation: true` 的 Skill 仍可由用户直接调用，但模型调用会被工具层拒绝；`user-invocable: false` 的 Skill 不提供用户入口。来源级：`--no-skills` 返回空来源集合，`--no-bundled-skills` 只去掉内置来源，`--skill-sources` 用逗号列表精确选择来源 [@ref-letta-code-skills-parse-return][@ref-letta-code-docs-cli-skills-flags]。

固定来源没有定义 Skill 间的依赖声明或“必须满足某条件才出现”的机制；唯一的自动过滤是来源开关与上述两个字段。

## 来源开关与其他生效条件 {#skills-conditions}

默认情况下四个来源全部开启，顺序固定为 `bundled`、`global`、`agent`、`project`。`--skill-sources` 接受 `all` 或任意来源组合，未知取值直接抛错并列出合法值；重复项会被归一化为固定顺序 [@ref-letta-code-skills-selection]。

`--no-skills` 优先级最高，直接返回空数组，意味着连内置 Skill 也不加载；`--no-bundled-skills` 只在已选集合里剔除 `bundled` [@ref-letta-code-skills-selection]。文档把这些开关列在 CLI 参数表中，并注明 `--skills path` 可指定自定义目录 [@ref-letta-code-docs-cli-skills-flags]。

两项隐式条件：

- `agent` 来源只有在调用方传入 `agentId` 时才加入根目录；无 agent 上下文时该目录被跳过 [@ref-letta-code-skills-roots]。
- MemFS 与共享记忆目录只有在至少选中一个来源时才参与；其路径依赖 `LETTA_MEMORY_DIR` / `MEMORY_DIR` 或 scoped memory 目录是否存在 [@ref-letta-code-skills-memory-dirs]。

固定来源没有把工作区信任作为 Skill 发现的前置条件；信任检查作用于 Hooks 与权限，不作用于 Skill。项目目录中的 Skill 因此会无条件参与扫描，这一点与“项目配置需要信任”形成对照。

## 诊断：列出、定位与重载 {#skills-diagnostics}

可用的检查入口：

- 列出智能体已安装的 Skill：`letta skills list --agent agent-id`；删除用 `letta skills delete name --agent agent-id` [@ref-letta-code-docs-skills-install]。
- 浏览当前会话可见 Skill 及来源：`/skills` [@ref-letta-code-docs-skills-invoke]。
- 排查“文件写了但没出现”：构建载荷时任何根目录或文件的错误都会汇总成 `path: message` 并传给日志回调，日志行以 `Failed to build some client_skills entries` 开头 [@ref-letta-code-skills-payload]。
- 排查“名字对了但正文不对”：按发现的 id 与实际读取顺序逐个根查找，同名不同目录时以读取顺序第一个成功者为正文来源 [@ref-letta-code-skills-read-order]。

重载方面，源码使用文件系统 watcher 监听所有技能根并在变化时失效缓存，没有专门的 Skill 重载命令；固定来源也未记录 `/reload` 对 Skill 的作用（官方 `/reload` 文档语境是 mods）。因此改动后最可靠的验证方式是在新会话或新提示中观察技能列表与描述是否更新。

本章 `skills.extensions` 与 `skills.diagnostics` 记为 `partial`：前者缺少字段对调用策略影响的官方说明，后者缺少统一“显示某 Skill 解析结果”的诊断命令；其余问题可由源码直接回答。
