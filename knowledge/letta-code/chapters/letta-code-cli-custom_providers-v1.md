---
schema_version: 3
record_kind: production
edition_id: letta-code-cli-custom_providers-v1
harness_id: letta-code
topic: custom_providers
title: Letta Code 的 Provider 与模型接入：/connect 流程、本地 auth.json、OpenAI 兼容端点和推理等级映射
sections:
  - section_id: providers-scope
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-connect
      - ref-letta-code-providers-cloud-list
  - section_id: providers-entry
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-connect
      - ref-letta-code-providers-local-store
      - ref-letta-code-providers-storage-dir
  - section_id: providers-auth
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-env
      - ref-letta-code-docs-models-connect
      - ref-letta-code-providers-cloud-list
      - ref-letta-code-providers-local-store
  - section_id: providers-protocol
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-providers-cloud-list
      - ref-letta-code-providers-local-extra
      - ref-letta-code-providers-openai-compatible
  - section_id: providers-models
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-connect
      - ref-letta-code-docs-models-supported
      - ref-letta-code-providers-cloud-list
      - ref-letta-code-providers-local-extra
  - section_id: providers-metadata
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-local
      - ref-letta-code-docs-models-reasoning
  - section_id: providers-forwarding
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-reasoning
      - ref-letta-code-providers-local-store
  - section_id: providers-responses
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-models-local
      - ref-letta-code-docs-models-reasoning
  - section_id: providers-diagnostics
    surface_ids:
      - cli
    source_refs:
      - ref-letta-code-docs-cli-backend
      - ref-letta-code-docs-models-connect
      - ref-letta-code-providers-local-store
questions:
  - question_id: providers.entry
    answers:
      - surface_ids:
          - cli
        section_id: providers-entry
        status: answered
        source_refs:
          - ref-letta-code-docs-models-connect
          - ref-letta-code-providers-storage-dir
          - ref-letta-code-providers-local-store
  - question_id: providers.auth
    answers:
      - surface_ids:
          - cli
        section_id: providers-auth
        status: partial
        source_refs:
          - ref-letta-code-providers-local-store
          - ref-letta-code-docs-cli-env
          - ref-letta-code-providers-cloud-list
  - question_id: providers.protocol
    answers:
      - surface_ids:
          - cli
        section_id: providers-protocol
        status: partial
        source_refs:
          - ref-letta-code-providers-cloud-list
          - ref-letta-code-providers-openai-compatible
  - question_id: providers.models
    answers:
      - surface_ids:
          - cli
        section_id: providers-models
        status: partial
        source_refs:
          - ref-letta-code-docs-models-connect
          - ref-letta-code-docs-models-supported
          - ref-letta-code-providers-local-extra
  - question_id: providers.metadata
    answers:
      - surface_ids:
          - cli
        section_id: providers-metadata
        status: partial
        source_refs:
          - ref-letta-code-docs-models-reasoning
  - question_id: providers.forwarding
    answers:
      - surface_ids:
          - cli
        section_id: providers-forwarding
        status: partial
        source_refs:
          - ref-letta-code-docs-models-reasoning
          - ref-letta-code-providers-local-store
  - question_id: providers.responses
    answers:
      - surface_ids:
          - cli
        section_id: providers-responses
        status: partial
        source_refs:
          - ref-letta-code-docs-models-local
          - ref-letta-code-docs-models-reasoning
  - question_id: providers.diagnostics
    answers:
      - surface_ids:
          - cli
        section_id: providers-diagnostics
        status: partial
        source_refs:
          - ref-letta-code-docs-models-connect
          - ref-letta-code-docs-cli-backend
          - ref-letta-code-providers-local-store
---

## 固定来源、界面与结论边界 {#providers-scope}

本章依据 `https://docs.letta.com/configuration/models/index.md` 与仓库提交 `a298489ba9cec144b551fbffd3d75b3791bd1db6` 中的 `src/providers/*`、`src/backend/local/local-provider-auth-store.ts` 与本地存储路径模块。文档把 Provider 接入分成两条路线：本地运行时（`/connect`、`letta connect`）与 Letta 托管的 LLM 网关；两者支持的 provider 集合不同，本地推理端点的直连只对本地智能体可用 [@ref-letta-code-docs-models-connect]。

源码进一步把 provider 分为“云端 BYOK 列表”和“本地扩展列表”：云端列表通过 Letta API 创建 provider 记录，本地列表写入本机 `auth.json` [@ref-letta-code-providers-cloud-list]。

需要先说明结论边界：本提交没有把“每个 provider 的协议适配细节”集中成可独立引用的文档；`src/backend/dev/pi-provider-registry.ts` 等模块负责具体协议，但本章未逐项核对，相应问题记为 `partial`。所有 provider 功能都能从界面与存储形态确认，具体请求构造细节未完整覆盖。

## 在哪里定义 Provider 与作用域 {#providers-entry}

用户入口：

- 交互式：`/connect` 打开 provider 连接流程；`/model` 打开模型选择器并切换模型 [@ref-letta-code-docs-models-connect]。
- 命令行：`letta connect provider [options]`，与 `/connect` 使用同一 provider 流程。
- 本地模型：在 `/connect` 中选择内置 Ollama 或 LM Studio 条目并填端点；或选择 OpenAI 兼容条目填 base URL 与 API key [@ref-letta-code-docs-models-connect]。

存储入口分两种作用域：

- 本地运行时：`LETTA_LOCAL_BACKEND_DIR/providers/auth.json`。默认目录是 `~/.letta/lc-local-backend`，可由 `LETTA_LOCAL_BACKEND_DIR` 或 `LETTA_CONFIG_DIR` 改变 [@ref-letta-code-providers-storage-dir][@ref-letta-code-providers-local-store]。
- 云端账号：provider 通过 Letta API 的 providers 端点创建/更新，记录在服务端，本地只缓存连接元数据。

`auth.json` 是单个 JSON 文档，顶层 `version: 1` 与 `providers` 映射，键为 provider 名，值为 `LocalProviderRecord`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | 字符串 | 由 provider 名推导的稳定 id |
| `name` | 字符串 | provider 名，也是映射键 |
| `provider_type` | 字符串 | 协议类型标识，如 `anthropic`、`openai`、`ollama` |
| `provider_category` | 固定 `byok` | 本地 BYOK 类别 |
| `auth` | 对象 | `{ type: "api", key }` 或 `{ type: "oauth", access, refresh?, idToken?, expires, accountId? }` |
| `access_key`、`region`、`profile` | 可选字符串 | Bedrock 类凭据的附加字段 |
| `base_url` | 可选字符串 | 自定义端点 |
| `timeout` | 可选对象 | 本地 provider 超时设置 |
| `created_at`、`updated_at` | ISO 时间 | 记录时间 |

`auth.json` 由 `mkdirSync(dirname, { recursive: true, mode: 0o700 })` 创建目录，并以“写临时文件再 rename”的方式原子替换，配合文件锁防止并发写坏 [@ref-letta-code-providers-local-store]。

## 凭据、环境变量与 base URL 如何提供 {#providers-auth}

三种凭据来源：

- 交互录入：`/connect` / `letta connect` 按 provider 定义收集字段。例如 OpenAI 兼容条目收集 `apiKey`（secret）与 `baseUrl`；Bedrock 支持 IAM 访问键或 `~/.aws/credentials` 的 profile 两种方式 [@ref-letta-code-providers-cloud-list]。
- 环境变量：`LETTA_API_KEY` 与 `LETTA_BASE_URL` 是 Letta 自身 API 的鉴权与地址，不是第三方模型 provider 的 key；第三方 key 通过连接流程写入 provider 记录 [@ref-letta-code-docs-cli-env]。
- OAuth：`codex`（ChatGPT/Codex 订阅）、`grok`（xAI 订阅）、`openrouter-oauth` 标记为 `isOAuth: true`，走设备码或浏览器授权；记录中保存 access/refresh/expires 字段 [@ref-letta-code-providers-local-store]。

base URL 的提供方式取决于 entry：

- Ollama / LM Studio 条目只有 base URL 字段，并把 `apiKey` 设为 `not-needed` 占位（`LOCAL_PROVIDER_NO_API_KEY`） [@ref-letta-code-providers-local-store]。
- OpenAI 兼容条目要求 base URL 与 API key 同时提供 [@ref-letta-code-providers-cloud-list]。
- 云端托管智能体的自定义端点必须从公网可达并支持 Chat Completions 与工具调用 [@ref-letta-code-docs-models-connect]。

示例（只含占位凭据，依据 `auth.json` 记录形态）：

```json
{
  "version": 1,
  "providers": {
    "lc-openai-compatible": {
      "id": "provider-example",
      "name": "lc-openai-compatible",
      "provider_type": "openai",
      "provider_category": "byok",
      "auth": { "type": "api", "key": "sk-placeholder" },
      "base_url": "https://proxy.example.com/v1",
      "created_at": "2026-01-01T00:00:00.000Z",
      "updated_at": "2026-01-01T00:00:00.000Z"
    }
  }
}
```

缺口：OAuth 令牌的刷新时机与失败重试仅能从记录字段推断，本章未核对 `connect-provider-service` 的具体刷新逻辑；记为 `partial`。

## 请求协议、端点形态与兼容层 {#providers-protocol}

可确认的协议形态：

- OpenAI 兼容 Chat Completions：自定义端点必须支持 Chat Completions 与工具调用；`providerType: "openai"` 的条目即走该形态 [@ref-letta-code-providers-openai-compatible]。
- 原生 provider 类型：云端 BYOK 列表包含 `anthropic`、`openai`、`zai`、`zai_coding`、`minimax`、`google_ai`、`moonshot`、`moonshot_coding`、`openrouter`、`bedrock`、`xai`、`chatgpt_oauth` 等，各自对应不同后端协议 [@ref-letta-code-providers-cloud-list]。
- 本地推理端点：Ollama 的默认端点写为 `http://localhost:11434/v1`，说明本地 Ollama 也以 OpenAI 兼容形态接入；LM Studio 同类 [@ref-letta-code-providers-local-extra]。

兼容层职责：本地 provider 类型列表把 pi-ai 的 provider 类型映射为展示名（如 `amazon-bedrock`、`google-vertex`、`github-copilot`、`openai-codex`），并把 `chatgpt_oauth` 归到 ChatGPT Plus/Pro 条目；`isLocalProviderTypeSupported` 同时接受内置集合与已注册的 pi provider [@ref-letta-code-providers-local-extra]。

未确认项：各 provider 的流式分片、工具调用格式差异由 pi-ai 运行时处理，本章没有逐协议核对适配代码，`providers.protocol` 记为 `partial`。

## 模型 ID、别名、列表与发现 {#providers-models}

- 模型选择：`/model` 打开选择器并列出可用模型；本节不对 CLI 参数级模型别名做断言，固定来源未给出完整别名表 [@ref-letta-code-docs-models-connect]。
- 可用模型集合来自 provider 的模型目录；本地 provider 由 pi 运行时提供目录，云端由 Letta 网关提供。文档只承诺“运行 `/model` 可查看可用模型”，没有给出静态模型清单 [@ref-letta-code-docs-models-connect]。
- provider 列表本身是内置的：云端 14 项 BYOK、本地约 30 个展示名加上额外条目（zAI Coding、Ollama、Ollama Cloud、OpenAI 兼容等） [@ref-letta-code-providers-cloud-list][@ref-letta-code-providers-local-extra]。
- 自定义模型 ID 没有“先声明再使用”的配置文件；本地 `/model` 选择器的目录由 provider 的模型列表接口或运行时探测填充，固定来源未给出刷新缓存的具体策略。

文档的 provider 支持表列出约 40 个条目（含本地与云端两列的差异），可作为用户选择入口的权威清单 [@ref-letta-code-docs-models-supported]。`providers.models` 记为 `partial`：模型别名与刷新规则缺少源码级细节。

## 能力元数据：上下文窗口、工具、视觉与推理等级 {#providers-metadata}

可确认的元数据入口：

- 上下文窗口：会话记录与智能体设置可保存上下文窗口上限，固定来源未给出每个模型的元数据表；选择器与推理等级之外的元数据属于缺口。
- 推理等级：BYOK OpenAI 兼容 provider 的模型选择器提供推理控制，取值映射到 OpenAI 的 `reasoning_effort` 字段，见下节表格 [@ref-letta-code-docs-models-reasoning]。
- 工具能力：文档要求 OpenAI 兼容端点必须支持工具调用；不支持则 agent 无法正常使用工具 [@ref-letta-code-docs-models-local]。

未确认项：视觉输入、输出 token 上限、是否支持并行工具调用等元数据，固定来源没有给出统一的字段清单或 provider 元数据 schema；选择器可能按已知模型收窄选项（文档只说“可能显示更少的等级”） [@ref-letta-code-docs-models-reasoning]。因此 `providers.metadata` 记为 `partial`，只对推理等级与上下文窗口给出结论。

## 配置参数如何映射到请求 {#providers-forwarding}

目前有固定证据的映射只有一项：推理等级。

| 选择器 | 发送到网关的值 |
|---|---|
| Default | 省略 `reasoning_effort` 字段 |
| Off | `none` |
| Minimal | `minimal` |
| Low | `low` |
| Medium | `medium` |
| High | `high` |
| Extra-High | `xhigh` |
| Max | `max` |

网关负责接受、重映射或拒绝该值；若某等级导致请求失败，应回到 Default 让网关自行决定 [@ref-letta-code-docs-models-reasoning]。

其它可写参数：

- `base_url`：写入 provider 记录并用于请求地址，属于路由参数 [@ref-letta-code-providers-local-store]。
- `timeout`：本地 provider 的超时对象，属于客户端行为参数 [@ref-letta-code-providers-local-store]。

未确认项：温度、最大 token、top_p 等采样参数是否有 CLI 级配置入口；固定来源没有列出。`providers.forwarding` 记为 `partial`，只确认推理等级与两个连接参数。

## 流式、工具调用、错误与重试约定 {#providers-responses}

- 流式：CLI 以流式消息接收回答；分片包装与输出格式属于 headless 协议，本章未在此处展开。
- 工具调用：OpenAI 兼容端点必须支持工具调用，否则该端点不能作为完整 agent 后端 [@ref-letta-code-docs-models-local]。
- 错误与重试：固定来源没有为模型请求定义统一的重试策略。已知的处理是：自建 provider 的请求失败会以错误信息返回给会话；若只是推理等级不被网关接受，文档建议改用 Default [@ref-letta-code-docs-models-reasoning]。

因此 `providers.responses` 记为 `partial`：流式与工具调用的前提可确认，重试/退避/限流语义没有第一方文档。

## 诊断：配置可读、模型可选、请求已发送、后端可用 {#providers-diagnostics}

分层检查入口：

- 配置可读：检查 `auth.json` 是否存在且 JSON 可解析；该文件是本地 provider 的唯一凭据来源，损坏会导致 provider 不可用 [@ref-letta-code-providers-local-store]。
- 模型可选：`/model` 打开选择器；若某 provider 不在列表，通常是连接流程未完成或 provider 记录缺失 [@ref-letta-code-docs-models-connect]。
- 请求已发送与后端可用：CLI 展示流式回答；失败时错误文本来自 provider 请求。后端（cloud 或 local）的选择决定请求发往 Letta API 还是本机运行时，可用 `letta backend` 查看当前保存的默认值，`--backend` 仅为单次调用覆盖 [@ref-letta-code-docs-cli-backend]。
- 本地运行时状态：`letta memory status` 等 JSON 子命令检查本地后端；provider 记录没有独立 `provider list` 子命令的记录，读取 `auth.json` 是最直接的核对方式 [@ref-letta-code-providers-local-store]。

固定来源没有 `letta provider doctor` 一类命令，也没有把“请求是否到达网关”的日志入口写成文档。`providers.diagnostics` 记为 `partial`，四个层次中“请求已发送”的证据最弱。
