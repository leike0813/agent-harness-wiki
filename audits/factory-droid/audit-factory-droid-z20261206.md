# factory-droid 2026-12-05 观察：候选完成，独立复核不可用

本轮 precheck 观察到 factory-droid 的 6 份官方文档变化。writer 完成 hooks 主题的完整候选并通过候选校验，但推翻旧结论的改动需要独立复核，而复核模型同时被用量上限阻塞，因此候选未集成。

## 来源观察

变更文档：harness/hooks、models、droid-cli/cli-reference、enterprise/hierarchical-settings-and-org-control、autonomy-and-safety/auto-run、droid-exec/overview。无 Git 源。

## 短摘录复核

66 条被引短摘录中 51 条仍命中，15 条缺失；hooks 页仅 2/15 命中，属结构性重写。

## 已完成的候选工作

- 新章节 `factory-droid-cli-hooks-v2`（7 个小节，含新增 `hooks-plugins`），v1 保留为历史。
- 73 条新短摘录（逐行切片，逐条验证为观察原件连续子串，均不超过 800 字符）。
- 快照 `snapshot-source-factory-droid-docs-hooks-20261205`、归档原件身份 `artifact-source-factory-droid-docs-hooks-a02a7a06f291`（`raw_sha256` 与 `extracted_sha256` 均为观察哈希 `a02a7a06f291...`）。
- configuration 主题判定无实质变化：`config.defaults`、`config.migration` 两问引用的旧位置加载与归档、`hooksDisabled` 层级语义在观察原件中仍成立，保持 `factory-droid-cli-configuration-v3`。
- 候选通过 `pnpm maintenance:candidates check`（exit 0，490 文件）。

## 为什么未集成

v2 推翻了已发布 v1 的若干机制结论：hook 生效方式从启动快照改为设置变更即重载、`mcp__.*` 不再匹配全部 MCP 工具、`ask` 强制确认语义、`Notification` 去掉 `auth_success`。按维护 Skill 第 5 节，这属于需要独立 reviewer 的情形。`harness-maintenance-reviewer` 的既定模型在同一时段返回 HTTP 429，无法启动独立复核；按约定不以作者自审替代独立复核，也不替换模型。

按 Skill「未批准的新章、映射和改写留在候选外的任务工件中；取消 current 选择不足以阻止草稿作为历史版发布」，连草稿 edition 也未提交，hooks 保持 `factory-droid-cli-hooks-v1`。

## 保留的分歧

官方仓库 `Factory-AI/factory` 提交 `485a0c3b5d3d` 的 `docs/reference/hooks-reference.mdx` 仍描述启动时抓取 hook 快照、外部修改需 `/hooks` 复核；观察到的文档站页面描述设置变化即重载、变化的 hook 在当前会话内生效，并写 `FACTORY_PROJECT_DIR` 默认等于 Droid 的当前工作目录。两者可在版本/形态边界解释（页面标注 Script 工具规则自 CLI 1.26.0 生效），复核时需确定以哪一形态作为当前 CLI 行为。

## 范围外发现（未改写）

`factory-droid-cli-configuration-v3` 的 `config-sources`、`config-overrides`、`config-runtime`、`config-trust`、`config-diagnostics` 五个小节引用 19 条短摘录，在观察到的 cli-reference、org-control、autonomy、exec 文档中已不存在，需在后续轮次按固定问题重新限定入口。

## 结论

审计记为 `status: changed`、`review_status: pending`，`pending_question_ids` 列出 hooks 与 configuration 的 9 个未完成问题。候选为会话临时目录，随本轮结束释放；来源身份（快照、归档哈希、逐条短摘录）记录于本条审计与候选结果，下一轮可在相同哈希上重建。
