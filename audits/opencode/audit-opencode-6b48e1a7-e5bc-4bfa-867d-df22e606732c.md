# opencode 2026-11-28 观察：写入阻塞

本轮 precheck 观察到 opencode 的登记来源变化，但每个产品的维护 writer 都无法启动。

## 来源观察

- Precheck 2026-11-28T18:02Z observed one changed source: source-opencode-repo dev 3f393d78bfc3 -> cc0677159ed1. npm stayed at 1.19.6 with the same integrity, so the observation is source-level only.
- The raw changed_paths list is a branch-wide refactor touching thousands of files. Restricting the diff to the 86 file locators cited by current opencode references still yields 83 changed files, covering configuration load order and normalize/policy, skills discovery/scanning/permissions, MCP catalog/lifecycle/oauth, providers timeouts/transforms, plugin loader/shared, hooks interface, and transcript database/schema/transfer/compaction.

## 阻塞

harness-maintenance-worker 的既定模型 `minimax-code-cn/MiniMax-M3.1-Flash-Preview` 连续返回 HTTP 429（Token Plan 用量上限）。5 个并行派发在 2.5 秒内全部失败，随后三次单独探测同样失败。按 monitor skill 的约定不替换模型，因此本轮没有章节、快照、引用或映射改动。

## 保留

- This is a maintain-grade observation for every opencode topic; it is not classifiable as reviewed_no_impact from paths or version metadata alone.
- Maintenance writer could not start: five parallel harness-maintenance-worker dispatches and three later probes on minimax-code-cn/MiniMax-M3.1-Flash-Preview failed with HTTP 429 'Token Plan usage cap' before any edit. No chapter, snapshot, reference or mapping was changed and no model substitution was made.
- Pinned workspace ws-cc0677159ed1-ce771965-4a13-44be-9e87-8c1791b2b005 was opened for the cited-file diff and closed unused. Candidate batch prepared and untouched at /tmp/ahw-monitor-bd3688e7-342a-4490-8daa-da5d9f8c66bb-LWFH1Z/batch-a/candidates/opencode; temporary, released with the session.
- No knowledge conclusion is claimed and the processed baseline is not advanced.

## 结论

审计记为 `status: blocked`、`review_status: pending`，processed 基线不推进。下一轮同日观察会重新看到相同哈希，需要以完整候选流程维护上述主题。
