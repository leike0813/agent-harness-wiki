# antigravity 2026-12-05 观察：写入与复核阻塞

本轮 precheck 观察到 antigravity 的多份官方文档与 Git 源变化，维护 writer 在写入中途被模型用量上限打断，候选不完整，未集成。

## 来源观察

- 15 份官方文档变化：skills、mcp、hooks、plugins、marketplace、subagents、agent-settings、install（getting-started）、models、settings、rules、permissions、sandbox、cli/reference、cli/gcli-migration。
- Git 源 `source-agy-repo`：`77b1aad0cb85 -> c639628ea965`，变更仅 `CHANGELOG.md`（新增 1.5.24、1.5.25 两节，861 行）与 `agy-cli-demo.gif`。当前章节没有引用仓库文件；22 条 local_transcripts 引用固定在旧 revision `274d81b9929a` 的 CHANGELOG 行区间，按维护规则不因上游行号移动改写旧快照。

## 短摘录复核

213 条被引短摘录中 95 条仍在观察原件中命中，118 条缺失。单页命中率最低的是 hooks（3/15）、native_plugins（2/12）、custom_providers 的 install 来源（0/5），说明这些页面是结构性重写而非排版微调。

## 语义 triage

- **mcp**：出现 `agy mcp` 子命令族（add/remove/list/enable/disable 及传输、认证参数）。
- **hooks**：工具名改名（如 `view_file` -> `read_file`），且 `PreToolUse` 由失败即阻断改为对执行错误放行，属机制变化。
- **skills**：新增尺寸与 token 预算限制（单次读取 800 行 / 45 KiB、预载正文 24 KB、共用 20,000 token 定制预算）与 Remote Agents 技能加载，属机制变化。
- 上述结论按维护 Skill 第 5 节属需要独立复核的高影响变化。

## 阻塞

`harness-maintenance-worker` 与 `harness-maintenance-reviewer` 的既定模型 `minimax-code-cn/MiniMax-M3.1-Flash-Preview` 在 2026-12-06T02:32Z 前后返回 HTTP 429（Token Plan 用量上限，错误码 2056）。维护 writer 在写入中途失败，候选内 143 个文件，其中 `knowledge/antigravity/chapters/antigravity-cli-custom_agents-v6.md` 未通过候选校验（`QUESTION_SOURCE_MISSING`：`agents.invocation`、`agents.limits` 的问题引用缺失或不出现在所属小节）。独立复核同样无法启动。按约定不替换模型。

## 保留

- 候选未集成；`registry/chapter-current.yaml` 未改动，八个主题都保持当前 edition。
- 临时候选位于 `/tmp/ahw-batch-1796494178-9909/candidates/antigravity`，随本轮会话结束释放；其来源身份见 YAML 审计的 checks。
- Git 源工作区 `ws-c639628ea965-cd5ebe9e-84a7-413a-a60d-48795b4a7bf2` 仅用于核对 CHANGELOG 变更，复核结束由协调者关闭。

## 结论

审计记为 `status: changed`、`review_status: pending`，`pending_question_ids` 列出本轮未完成的 48 个问题。processed 基线不推进，下一轮同日观察会重新看到相同哈希并以完整流程重做。
