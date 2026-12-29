# github-copilot 维护报告（2026-12-12 观察轮）

- 审计 ID：`audit-github-copilot-a918c4c3-d4ad-4946-b45d-7be9153ee459`
- 前一轮：`audit-github-copilot-z20261206`（上一轮因模型用量上限阻塞，未做判定）
- 状态：`changed`；复核状态：`pending`（7 个主题已完成两轮独立复核并切换；`local_transcripts` 的第三轮复验因既定模型用量上限中断，保持 v2）
- 固定来源：冻结观察 `obs-github-copilot.json`（35 个来源，15 份官方文档变化 + 1 个 Git 源变化，npm 未变）；Git 源固定在协调者提供的只读工作区（工作区标识不写入审计记录，commit `ec33a3025ed18084949a1efb16dd63517bec88be`）

## 观察到的来源变化

| 来源 | 状态 | 关键变化 |
| --- | --- | --- |
| `source-github-copilot-docs-allowing-tools` | changed | `--available-tools` 与 `--excluded-tools` 同时使用时改为**两份清单都生效**，excluded 里的工具即使也在 available 里也被禁用（旧文：allowlist 生效、denylist 被忽略） |
| `source-github-copilot-docs-configure` | changed | 目录信任＝允许加载项目配置（如项目级 MCP server 设置），与路径权限、沙箱相互独立；`--disallow-temp-dir` 只阻止自动授予临时目录访问 |
| `source-github-copilot-docs-cfgdir` | changed | `/settings` 仪表盘与 Problems 入口位置、扩展 `extensions.enabled`、`cross_location_approvals`、仓库默认项可被本地覆盖、托管 `strictPluginOnlyCustomization` 不可放宽、`mcp-config.json` 的 `mcpServers` 结构与环境变量展开、`providers.json` 完整字段表与 `apiKeyCommand` |
| `source-github-copilot-docs-cmdref` | changed | `/settings`／`/config` 斜杠命令新形态与侧边栏设置入口、`permissions.disableBypassPermissionsMode` 新增 `"allow-auto-only"`、扩展改为 Enabled/Disabled、工作区 MCP JSON 支持注释与尾随逗号、内置 MCP server 表 `computer-use` 改为 macOS/Windows/Linux 并新增 Alpine 等限制、`run_program` 工具名、会话选择器范围与排序、`--continue` 顺序、`-p` 退出码 130/143 |
| `source-github-copilot-docs-cli-concept` | changed | 交互界面三种模式；信任语义改写；自动压缩措辞由“95% 不中断”改为“接近模型上下文上限时后台压缩”；新增 Microsoft 365 Copilot 模型路径与 Browser use 小节；Computer use 平台扩到 Linux；管道用法改为“选项作为参数传入”；云沙箱新增 `--cloud` 与跨客户端引导 |
| `source-github-copilot-docs-agents-howto` | changed | agent 文件接受 `.agent.md` 或 `.md`；Review content 改为只读预览且不写回；子代理不能使用 `ask_user`；按推断措辞弱化 |
| `source-github-copilot-docs-plugins-concept` / `-install` / `-marketplace` | changed | 新增“组织团队默认项”这一层启用来源、仓库默认项优先、团队市场本地不可移除、“关闭组织团队默认项”步骤 |
| `source-github-copilot-docs-auth` / `-auth-trouble` | changed | 凭据顺序第 4 位含明文 `config.json` 内的 OAuth token；`gh` 回退条件改为“其它凭据无法完成认证时”；401 归入新的“令牌无法被验证”一节；钥匙串提示改为 **System vault not available** |
| `source-github-copilot-docs-hooks-ref` | changed | 工具名表新增 `run_program`；其余为表格重排与锚点增加 |
| `source-github-copilot-docs-install` | changed | 新增 macOS 14+ 与 Linux OpenSSL 运行库要求 |
| `source-github-copilot-docs-invoke-agents` | changed | 内置 agent 表收窄为举例；按推断措辞改为“通常会推断”；“三种用法”枚举与作用域表未变 |
| `source-github-copilot-docs-prog-ref` | changed | 仅新增 `-p` 中断退出码 |
| `source-github-copilot-repo` | changed | 只有 `README.md`、`changelog.md`、`container/`、`.github/` 变化 |

## 与已发布章节的冲突及处置

1. **配置规则被推翻（最高影响）**：configuration 章节原写“两者同用时 allowlist 生效、denylist 被忽略”，与官方新文相反 → 新版 `github-copilot-cli-configuration-v6` 改为“两份清单同时应用，excluded 优先”，并引用 changelog 的发布说明级证据。
2. **目录信任语义变化（跨主题）**：configuration、skills、mcp、plugins 都依赖目录信任；官方现改为“信任＝加载项目配置”，与路径权限、沙箱分离 → configuration 与 skills 两章同步改写。
3. **providers.json 字段被公开**：custom_providers 章节原写“没有公开任一键内部的字段名、类型或示例”，与配置目录参考页现公开的 provider／model 字段表矛盾 → 该章按新字段表重写，`providers.entry`、`providers.auth`、`providers.metadata` 状态由 `partial` 改为 `answered`。
4. **插件启用来源新增一层**：native_plugins 章节补入组织团队默认项、团队市场不可本地移除、关闭团队默认项的步骤。
5. **自定义 agent 三条机制变化**：custom_agents 章节补入 `.md` 扩展名、只读预览、子代理禁用 `ask_user`，并把“内置 agent 不在 /agent 列表”“四种调用方式”的归属从使用页改到 how-to 页。
6. **Hook 工具名清单不完整**：hooks 章节补入 `run_program`。
7. **MCP server 定义格式**：mcp 章节补入工作区 JSON 支持注释与尾随逗号、用户级 `mcp-config.json` 的 `mcpServers` 与环境变量展开。
8. **会话选择与删除**：local_transcripts 章节更新 `--continue` 顺序、会话选择器快捷键与排序、`/session delete` 的“Delete local and synced data”、`copilot sessions list`。

## 未受影响或仅需重排的来源

- `cli-concept` 与 `cmdref` 已按小节逐条重判，结论见审计的 `investigation_notes`（两种模式→三种模式、管道用法、云沙箱与新增 Browser use 小节、Computer use 平台扩展均不影响已发布答案；自动压缩措辞、信任语义、Microsoft 365 Copilot 模型路径、内置 MCP server 表、扩展模式、`/settings` 与 `/config`、会话选择器、`--continue` 与 `-p` 退出码、`allow-auto-only`、`run_program` 影响已发布答案并已改写）。
- `hooks-ref` 除新增 `run_program` 行外为表格重排；`prog-ref` 仅新增退出码。
- `invoke-agents` 本轮只改了按推断的措辞与内置 agent 表（收窄为举例），其“三种用法”枚举未变，已发布章节对该页的引用改固定到本轮快照的作用域落点。
- `install` 的系统要求只作为平台前提写入 configuration 的默认值小节，不改变配置机制。
- 观察为 unchanged 的 17 个来源不需处置。

## 独立复核后的更正

首轮独立复核给出 `changes_requested`：两条高影响结论（allowlist/denylist 合并语义翻转、目录信任改写）获维持，但要求更正 10 处。已按复核意见逐条处理：

1. `mcp-v5` 内置 MCP server 表重新固定到 `snapshot-source-github-copilot-docs-cmdref-20261212`：`computer-use` 改为 macOS/Windows/Linux，并补入 Alpine（musl libc）不可用、桌面辅助功能设置、Wayland 经 XWayland 启动应用、以 root 运行无浏览器沙箱等限制（新增 3 条引用）。
2. `local_transcripts-v3` 的自动压缩改为本轮 cli-concept 快照的措辞（“接近模型上下文上限时在后台压缩”），旧快照仅作为历史措辞保留（新增 1 条引用）。
3. `ref-github-copilot-cmdref-extension-modes-20261212` 的摘录改为 cmdref 原文“lets Copilot manage them”。
4. `ref-github-copilot-cmdref-prompt-exit-20261212` 的摘录去掉 `SIGTERM` 外层 `<kbd>`。
5. `ref-github-copilot-progref-prompt-exit-20261212` 同样去掉 `SIGTERM` 外层 `<kbd>`。
6. 审计 `investigation_notes` 重写为 `cli-concept` 与 `cmdref` 的逐小节重判（逐节标注是否影响已发布答案）。
7. 审计 `impacts[custom_agents].reason` 更正为“使用页只改了按推断措辞与内置 agent 表，三种用法枚举未变”。
8. `native_plugins-v4` 的发行说明段落不再称“本轮 commit `17631dc`”，改为“下列引用所固定的 commit `17631dc`”。
9. `configuration-v6` 的认证来源顺序改引 `ref-github-copilot-auth-storage-20261212`，并补上“以明文存放在 `config.json` 里的那份 OAuth token”变体。
10. 审计 `impacts[mcp].reason` 更正为“已发布 mcp-v4 已覆盖 `mcpServers` 形状与变量展开的部分，本轮新增的是用户级 `mcp-config.json` 文件本身”。
11. 复核之后追加的一处回退：`custom_agents-v3` 恢复已发布 v2 中“使用页把用法归纳为三种”的事实——观察原件仍写 “Custom agents can be used in three ways”，因此新增 `ref-github-copilot-invoke-agents-threeways-20261212`（摘录取自本轮观察原件 49–69 行：三种用法及其三条条目），正文并列写明使用页的三种用法与 how-to 页的四种用法，两者不冲突；审计 `impacts[custom_agents].reason` 同步改为“三种用法枚举并未改变，已重新绑定到本轮快照”。

复核同时暴露了作者自检脚本的缺陷：首轮“摘录逐条子串校验”因解析 bug 实际比对了空串。已改用逐行解析块标量后重跑，59 条新引用的摘录全部字节级命中（此前 3 处偏差即复核指出的第 3、4、5 条）。

## 二轮复核后的更正

第二轮独立复核确认首轮 10 条已解决（59/59 新引用摘录字节级命中、0 孤儿、0 悬空引用、15/15 归档原件 hash 一致），另提 1 条中等问题与 4 条低问题，并建议做一次遗留扫描。已处理：

1. **M1** — `local_transcripts-v3` 生命周期小节仍以发行说明旧措辞写“`--continue` 优先当前工作目录的会话”，与同章命名小节发布的现行顺序冲突。已改为写出现行顺序（当前仓库与分支 → 当前仓库 → 当前工作目录 → 全局最近被触碰的会话），把发行说明措辞标为旧版形式，并补引 `ref-github-copilot-cmdref-continue-order-20261212`；`transcripts-lifecycle-and-compaction` 小节与 `transcripts.lifecycle` 答案均已加入该引用。
2. **L2** — 审计 cmdref 重判记录修正：MCP server loading priority 这一 hunk 中，注释/尾随逗号那半影响已发布答案并已补入 mcp-v5；“不可读或语法错误文件”的处理由“整份跳过”改写为“忽略其当前内容”只属措辞变化、结论不变，已发布 mcp-v5 的答案继续有效，故 mcp-v5 有意保留旧的 cmdref-priority 快照引用。
3. **L3** — `custom_agents-v3` 的解释改写：两页枚举的是同一套调用机制、只是粒度不同（使用页把“按推断”并入“在 prompt 里点名”这一条，how-to 页把它单列为第四条），不再说成“作用域维度与调用方式维度不同”。
4. **L4** — 审计 cli-concept 重判记录修正：Copilot Memory 条目确有实质变化（同时保存仓库级事实与个人偏好、存储新记忆前征求用户同意），但没有对应主题、也没有章节覆盖它，因此不影响已发布答案——改为显式描述变化与该判定，不再归入“逐行无差异”。
5. **L5** — 审计 cmdref 重判记录补上会话选择器打开方式的变化（“`/resume` 或 `--continue`” → “`/resume` 或 `--resume`”），并说明该变化已写入 local_transcripts 的命名小节。
6. **遗留扫描**（按复核建议）逐章核对 8 个新版本：命中 2 处遗留——M1 与 `hooks-v5` 生效条件小节的信任断言（仍写“信任目录控制 CLI 能读、改、执行哪些文件”并引用旧的 cli-concept 快照）。两处均已改写：hooks 小节改写为现行信任语义并补引 `ref-github-copilot-conc-trust-20261212` 与 `ref-github-copilot-conc-trust-heuristic-20261212`。其余旧快照引用逐项复核后确认：或已另行改写引用，或所引小节在观察原件中未变（例如 cli-concept 的 “Allowed tools” 三个选项、cmdref 的 `/plugin list` 行、cfgdir 用户设置表中未变的键），旧快照引用继续有效。

## 候选改动

- 已切换的新章节版次（均保留旧版）：`configuration-v6`、`custom_agents-v3`、`custom_providers-v3`、`hooks-v5`、`mcp-v5`、`native_plugins-v4`、`skills-v5`。
- 候选内已写但**未集成**：`local_transcripts-v3`——第三轮复验因既定模型返回 HTTP 429 中断，`registry/chapter-current.yaml` 仍为 `github-copilot-local_transcripts-v2`。
- 新增 16 个快照（15 份文档 + 1 个 Git `source_revision`）、16 个 artifact（15 个 `archived_document` + 1 个 `git_source_file`）、59 条新引用；已发布的引用与快照一律保留。2026-12-23 的 PR 独立复核另补登 6 条引用，合计 65 条。
- 归档原件写入 `archive/github-copilot/artifact-source-github-copilot-docs-<name>-<sha12>/source.md`（15 份，逐份 sha256 校验一致）。

## 自检

- `pnpm maintenance:candidates check --candidate <candidate-root>` 退出码 0。
- 59 条新引用的短摘录逐条在对应观察原件中做子串校验，全部命中。
- 15 份归档原件与 artifact 记录的 sha256 全部一致。
- 未改 `registry/chapter-current.yaml`，未发布、未运行受管二进制、未提交、未推送。

## 复核

本轮推翻了已发布的配置规则并改变了跨主题的目录信任加载语义，按 Skill 属于需要独立复核的高影响结论。7 个主题已经过两轮独立复核并切换（见上文两节）。`review_status` 仍为 `pending` 的原因是 `local_transcripts` 的第三轮复验因既定模型返回 HTTP 429 中断、该主题未集成，`pending_question_ids` 保留 `transcripts.lifecycle`；先前的 pending 审计链继续保留在 `pending_audit_refs`。

## PR 独立复核后的更正（2026-12-23）

PR 交付前的独立复核结论为需要更正后合入。已按复核意见修订 `custom_providers-v3`（补登 6 条新引用，本轮合计 65 条；补齐正文引用但未登记进小节 `source_refs` 的缺口；补入第四种 provider 类型 `local_model` 与最小 `providers.json` 示例），并把本报告的复核状态与 held 主题表述改为与审计 YAML 一致。审计的 `status`、`review_status` 与 `pending_question_ids` 均未改变，`local_transcripts` 仍未集成；该 held 候选带来的 6 条引用未被任何已发布章节引用，按 staged 证据保留，不删除。
