# Harness 扩大调研（2026-12-29）

在已有 48 个登记产品（见 [`catalog/harnesses.yaml`](../../catalog/harnesses.yaml)）与 2026-09-30 [目录调研](harness-catalog.md) 之外，寻找 2025 年中至 2026 年 12 月新出现的可独立安装的编程 agent harness，类似 Letta Code 这类带 skills／MCP／hooks／subagents 扩展面的产品。

## 方法与范围

- 两个只读研究子代理并行：一条核对既有候选名单（Orca Supported agents、OpenSpec `supported-tools.md`）的当前版本；一条按发布公告、GitHub、npm 与聚合目录检索新产品。
- 已覆盖 48 个产品与既有排除项（hermes、openclaw、agents、claude-agent-teams、windsurf、iflow、muse-code、zcode、ante、codearts）不作为新候选。
- 本报告只给候选与来源，不修改 catalog、registry 或知识章节。

## 固定名单增量

两份原名单（抓取日 2026-12-29）没有需要新收录的独立产品：

| 条目 | 出处 | 处置 | 依据 |
|---|---|---|---|
| Freebuff | Orca "Supported agents" | 改名承接 | npm `codebuff` 描述为 "Codebuff has shut down and has been replaced by Freebuff"；`codebuff.com` 302 到 `freebuff.com`。不新增，更新既有 `codebuff` 的官方来源即可 |
| Reasonix | Orca "Supported agents" | 已归档 | 独立产品（Go 单二进制，MIT），但 GitHub 仓库 `archived: true`，最后 push 2026-11-12，README 声明停止维护；见下节 |
| MiniMax（Orca 独立行） | Orca "Supported agents" | 重复 | 链接落到 MiniMax Code 产品页，与既有 `minimax-code` 为同一产品 |
| OpenSpec `supported-tools.md` | 39 个 ID | 无新增 | 全部是已覆盖产品、既有排除项或同产品别名 |

## 新候选总表

| candidate id | 产品名 | 官方来源 | 活跃时间 | 形态 | 官方扩展面 | 建议 |
|---|---|---|---|---|---|---|
| `letta-code` | Letta Code | https://github.com/letta-ai/letta-code · https://docs.letta.com/platform/cli | 仓库 2025-10-25；首发 2025-12-16；npm 持续更新至 2026-12 | CLI；另有浏览器、Slack/Telegram/Discord 通道 | Skills、Subagents、Hooks、Permissions、Crons、MemFS、可改写 harness 的 mods | 接入（第一顺位） |
| `codewhale` | Codewhale | https://github.com/codewhale-hq/Codewhale · https://codewhale.net | 仓库 2026-01-19；v0.10.6 于 2026-12-28 发布 | CLI/TUI + 桌面 + `serve --acp` + HTTP API | MCP、skills、hooks、plugins、subagents、Fleets；兼容 Claude Code 设置与插件、AGENTS.md | 接入；注明旧名 `deepseek-tui` |
| `mastra-code` | Mastra Code | https://code.mastra.ai/ · https://github.com/mastra-ai/mastra | 2026 年发布（具体日期仅二手来源） | 终端 TUI + headless + 可编程 `runMC` | MCP、hooks、skills、custom commands、subagents、暂不压缩的 observational memory | 接入 |
| `fx` | fx（Vercel Labs） | https://github.com/vercel-labs/fx · https://fx.sh | 仓库 2026-08-11 | Zig 单二进制 CLI；ACP + libfx | Skills、MCP、AGENTS.md、subagents、sessions | 接入；标注 Experimental |
| `mimo-code` | MiMo Code（小米） | https://github.com/XiaomiMiMo/MiMo-Code · https://mimo.xiaomi.com/coder | 仓库 2026-06-10 | 终端 CLI + MiMo Desktop 内核 | MCP、subagents、持久记忆、任务树；见 README | 接入 |
| `jcode` | jcode | https://github.com/1jehuang/jcode · https://jcode.sh | 仓库 2026-01-05，push 至 2026-12-28 | Rust CLI/TUI | Swarm 多 agent 协作、self-dev；README 未写 MCP（仅 repo topics 有），不要断言 MCP | 接入；MCP 能力先标 unknown |
| `reasonix` | Reasonix | https://github.com/esengine/DeepSeek-Reasonix | 2026-04-21 创建；2026-11-12 归档 | 曾为 Go 单二进制 CLI | 已停止维护 | 不接入，留作退役案例 |

## 观察项（一手证据不足）

| candidate id | 来源 | 缺什么 |
|---|---|---|
| `opensquilla` | https://github.com/TokenRhythm/opensquilla · https://opensquilla.ai | 扩展能力只见 repo topics |
| `openbitfun` | https://github.com/openBitFun/OpenBitFun | 二手描述，需一手 README 复核 |
| `vtcode` | https://github.com/vinhnx/VTCode | 体量小，扩展面未在 README 确认 |
| `sculptor` | https://github.com/imbue-ai/sculptor | 桌面形态，扩展面不明 |
| `freehand` | https://microsoft.github.io/FreeHand/ | 研究型极简 harness，非日常 CLI |
| `qm` | https://github.com/yc-software/qm · https://labs.ycombinator.com/qm | 通用多人 harness，非 coding-first |

## 排除与去重

- 改名／承接：Freebuff→`codebuff`、Grok Build、Antigravity CLI、Warp Oz、Devin CLI 等均为已有产品的能力或改名。
- 派生实现：Claw Code、claurst、free-code、claude-code-rust、Tau（Pi 的 Python 版）等，不算独立新产品。
- 旧产品重写或早于窗口：Open Interpreter、Neovate Code 等。
- 编排器而非 harness：Conductor、Emdash、Superset/Paradev、Proliferate、Vibe Kanban、symphony 等，驱动已有 CLI。
- 无法取得一手来源：`Harness²`、`HarnessMM`（仅付费 Medium 标题），标 blocked。

## 不确定性与核验

- 已直接核对一手 README／页面：Letta Code、Codewhale、fx、MiMo Code、Mastra Code；npm `codebuff` 与 `freebuff` 描述；Reasonix GitHub API `archived: true` 与 `pushed_at`；jcode GitHub API。
- Mastra Code 具体首发日期来自二手目录；Codewhale 旧名 `deepseek-tui` 来自子代理检索，未在本次核验中复现。
- jcode、OpenSquilla、VT Code 的 MCP 支持只在 repo topics 出现，不作为官方结论。
- 搜索窗口内大量 1k star 以下复刻品未逐条核验；聚合站（aq.dev、awesome-* 列表）仅用于发现线索。

## 下一步建议

1. 按 `harness-investigation` 接入 `letta-code`、`codewhale`、`mastra-code`、`fx`、`mimo-code`、`jcode`，每个产品先固定官方来源身份，再按 63 个固定问题采写八章。
2. 把既有 `codebuff` 的官方引用从旧域名更新到 `freebuff.com`，并在别名／说明中保留更名事实，不新增产品条目。
3. 观察项补到官方 README 一手证据后再决定是否进候选。
