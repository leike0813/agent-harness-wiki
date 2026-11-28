# factory-droid 2026-11-28 观察：写入阻塞

本轮 precheck 观察到 factory-droid 的登记来源变化，但每个产品的维护 writer 都无法启动。

## 来源观察

- Precheck 2026-11-28T18:01Z observed eight changed documents: harness/mcp, harness/subagents, harness/hooks, model-independence/byok, droid-cli/cli-reference, enterprise/hierarchical-settings-and-org-control, autonomy-and-safety/permission-rules, droid-exec/overview. Repository and npm were unchanged.
- Excerpt re-check against the observed documents: org-control 16/16 and permission-rules 4/4 unchanged; mcp 17/18, cli-reference 11/13, subagents 15/18, byok 27/34, exec 9/14, hooks 4/15. The hooks document in particular no longer contains 11 of its 15 cited excerpts, which points to a structural rewrite of hook configuration and I/O, not a typographic pass.

## 阻塞

harness-maintenance-worker 的既定模型 `minimax-code-cn/MiniMax-M3.1-Flash-Preview` 连续返回 HTTP 429（Token Plan 用量上限）。5 个并行派发在 2.5 秒内全部失败，随后三次单独探测同样失败。按 monitor skill 的约定不替换模型，因此本轮没有章节、快照、引用或映射改动。

## 保留

- Scope implied by the changed docs: hooks, mcp, custom_agents, custom_providers, configuration, skills conditions and local_transcripts scope/retention via org-control.
- Maintenance writer could not start: five parallel harness-maintenance-worker dispatches and three later probes on minimax-code-cn/MiniMax-M3.1-Flash-Preview failed with HTTP 429 'Token Plan usage cap' before any edit. No chapter, snapshot, reference or mapping was changed and no model substitution was made.
- Candidate batch prepared and untouched at /tmp/ahw-monitor-bd3688e7-342a-4490-8daa-da5d9f8c66bb-LWFH1Z/batch-a/candidates/factory-droid; temporary, released with the session.
- No knowledge conclusion is claimed and the processed baseline is not advanced.

## 结论

审计记为 `status: blocked`、`review_status: pending`，processed 基线不推进。下一轮同日观察会重新看到相同哈希，需要以完整候选流程维护上述主题。
