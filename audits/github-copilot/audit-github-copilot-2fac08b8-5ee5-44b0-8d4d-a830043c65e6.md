# github-copilot 2026-11-28 观察：写入阻塞

本轮 precheck 观察到 github-copilot 的登记来源变化，但每个产品的维护 writer 都无法启动。

## 来源观察

- Precheck 2026-11-28T18:01Z observed eleven changed documents (custom agents how-to, BYOK models, CLI config-dir reference, change-settings, CLI command reference, custom instructions, hooks how-to, invoke custom agents, MCP servers, plugin creation, skills) plus source-github-copilot-repo a9ba11a19125 -> 9e146c6ea962 (README.md, changelog.md, container packaging).
- Excerpt re-check against the observed documents: custom-instructions 6/6 unchanged; agents how-to 3/4, invoke-agents 2/3, plugins-create 2/3, skills 6/7, hooks-howto 4/5, change-settings 5/7, mcp 13/16, cfgdir 35/43, cmdref 57/75, byok 0/9. The BYOK page no longer contains any cited excerpt and the command/config-dir references drop 26 excerpts, which is a substantive documentation change across custom_providers, configuration, mcp, hooks and skills.

## 阻塞

harness-maintenance-worker 的既定模型 `minimax-code-cn/MiniMax-M3.1-Flash-Preview` 连续返回 HTTP 429（Token Plan 用量上限）。5 个并行派发在 2.5 秒内全部失败，随后三次单独探测同样失败。按 monitor skill 的约定不替换模型，因此本轮没有章节、快照、引用或映射改动。

## 保留

- Repository diff is limited to changelog/README/container packaging; the pinned workspace ws-9e146c6ea962-298d3751-6c51-49db-be26-83632dd1d7f2 was opened for it, but no worker could examine the changelog entries.
- Maintenance writer could not start: five parallel harness-maintenance-worker dispatches and three later probes on minimax-code-cn/MiniMax-M3.1-Flash-Preview failed with HTTP 429 'Token Plan usage cap' before any edit. No chapter, snapshot, reference or mapping was changed and no model substitution was made.
- Candidate batch prepared and untouched at /tmp/ahw-monitor-bd3688e7-342a-4490-8daa-da5d9f8c66bb-LWFH1Z/batch-a/candidates/github-copilot; temporary, released with the session.
- No knowledge conclusion is claimed and the processed baseline is not advanced.

## 结论

审计记为 `status: blocked`、`review_status: pending`，processed 基线不推进。下一轮同日观察会重新看到相同哈希，需要以完整候选流程维护上述主题。
