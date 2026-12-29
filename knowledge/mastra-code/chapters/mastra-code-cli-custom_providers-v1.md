---
schema_version: 3
record_kind: production
edition_id: mastra-code-cli-custom_providers-v1
harness_id: mastra-code
topic: custom_providers
title: "Mastra Code 的自定义 Provider：settings.json、OpenAI 兼容协议、模型与故障处理"
sections:
  - section_id: providers-entry
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-setting, ref-mastra-code-providers-parse, ref-mastra-code-providers-source, ref-mastra-code-doc-custom-providers]
  - section_id: providers-auth
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-setting, ref-mastra-code-doc-custom-providers, ref-mastra-code-doc-provider-env, ref-mastra-code-doc-provider-priority]
  - section_id: providers-protocol
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-no-redirect, ref-mastra-code-providers-headers, ref-mastra-code-doc-custom-providers]
  - section_id: providers-models
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-parse, ref-mastra-code-providers-packs, ref-mastra-code-providers-custom-packs, ref-mastra-code-providers-check-list, ref-mastra-code-doc-custom-providers]
  - section_id: providers-metadata
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-thinking, ref-mastra-code-providers-packs, ref-mastra-code-providers-setting]
  - section_id: providers-forwarding
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-headers, ref-mastra-code-providers-setting, ref-mastra-code-providers-header-rules]
  - section_id: providers-responses
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-rotation, ref-mastra-code-providers-rotation-known, ref-mastra-code-providers-custom-packs, ref-mastra-code-doc-custom-providers]
  - section_id: providers-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mastra-code-providers-check-list, ref-mastra-code-providers-check-error, ref-mastra-code-providers-timeout, ref-mastra-code-providers-headers, ref-mastra-code-doc-custom-providers]
questions:
  - question_id: providers.entry
    answers:
      - surface_ids: [cli]
        section_id: providers-entry
        status: answered
        source_refs: [ref-mastra-code-providers-setting, ref-mastra-code-providers-parse, ref-mastra-code-providers-source, ref-mastra-code-doc-custom-providers]
  - question_id: providers.auth
    answers:
      - surface_ids: [cli]
        section_id: providers-auth
        status: answered
        source_refs: [ref-mastra-code-providers-setting, ref-mastra-code-doc-provider-env, ref-mastra-code-doc-provider-priority]
  - question_id: providers.protocol
    answers:
      - surface_ids: [cli]
        section_id: providers-protocol
        status: answered
        source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-no-redirect, ref-mastra-code-doc-custom-providers]
  - question_id: providers.models
    answers:
      - surface_ids: [cli]
        section_id: providers-models
        status: partial
        source_refs: [ref-mastra-code-providers-parse, ref-mastra-code-providers-packs, ref-mastra-code-providers-custom-packs, ref-mastra-code-providers-check-list]
  - question_id: providers.metadata
    answers:
      - surface_ids: [cli]
        section_id: providers-metadata
        status: partial
        source_refs: [ref-mastra-code-providers-thinking, ref-mastra-code-providers-packs]
  - question_id: providers.forwarding
    answers:
      - surface_ids: [cli]
        section_id: providers-forwarding
        status: answered
        source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-headers, ref-mastra-code-providers-setting]
  - question_id: providers.responses
    answers:
      - surface_ids: [cli]
        section_id: providers-responses
        status: partial
        source_refs: [ref-mastra-code-providers-chatmodel, ref-mastra-code-providers-rotation, ref-mastra-code-providers-custom-packs]
  - question_id: providers.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: providers-diagnostics
        status: answered
        source_refs: [ref-mastra-code-providers-check-list, ref-mastra-code-providers-check-error, ref-mastra-code-providers-timeout, ref-mastra-code-doc-custom-providers]
---

来源为提交 `68c7a7e82556c8a54e1e46b18b69ce93b3707dbb` 的 `mastracode/sdk/src/onboarding/settings.ts`、`agents/custom-provider-*.ts`、`auth/` 与 code.mastra.ai 文档。未映射到 npm 版本。

## Provider 定义入口与作用域 {#providers-entry}

自定义 provider 只存在一种用户级入口：应用数据目录中 `settings.json` 的 `customProviders` 数组。TUI 用 `/custom-providers` 管理它：添加 provider（名称、base URL、可选 API key、若干 model ID）、增删模型、编辑、删除，以及连接测试。[@ref-mastra-code-doc-custom-providers]

读取时 `parseCustomProviders()` 做净化：只接受数组元素对象，`name` 与 `url` 去空白后必须非空，其余条目静默丢弃；模型名去掉重复项与空的，并剥离 `providerId/` 前缀。providerId 由名称 slug 生成（`getCustomProviderId`）。[@ref-mastra-code-providers-parse] [@ref-mastra-code-providers-setting]

嵌部署（多用户宿主）可以注册 `CustomProvidersSource`，此时 provider 列表按租户从数据库读取，并且**完全取代** `settings.json`（包括空列表）；本地 TUI 没有注册这个 source，继续读设置文件。[@ref-mastra-code-providers-source]

字段结构（`CustomProviderSetting`）：`name`、`url`、`apiKey`、`authScheme`（`bearer` 缺省或 `x-api-key`）、`headers`（`name`/`value`/`secret`）、`models`（字符串数组）。[@ref-mastra-code-providers-setting]

最小配置（文档示例，名称/URL/密钥为占位）：[@ref-mastra-code-doc-custom-providers]

```json
{
  "customProviders": [
    {
      "name": "Acme Gateway",
      "url": "https://llm.acme.dev/v1",
      "apiKey": "sk-acme-...",
      "authScheme": "x-api-key",
      "headers": [
        { "name": "X-Org-Id", "value": "org-123", "secret": false },
        { "name": "X-Gateway-Token", "value": "gw-...", "secret": true }
      ],
      "models": ["acme-large"]
    }
  ]
}
```

## 凭据、环境变量与 base URL {#providers-auth}

自定义 provider 的密钥写入 `apiKey` 或 `headers`，文档明确这些值以明文保存在本地 `settings.json`，只应在可信账户与机器上使用。请求头中的 `secret` 缺省视为 secret（只影响界面遮罩与日志脱敏，不改变发送）。[@ref-mastra-code-doc-custom-providers] [@ref-mastra-code-providers-setting]

内置 provider 走另一条路径：Mastra model router 依据模型 ID 与环境变量（如 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`DEEPSEEK_API_KEY`）选择供应商；`/connect` 可把密钥存入 `auth.json` 并注入当前进程环境。环境变量始终优先于存储值。[@ref-mastra-code-doc-provider-env]

Anthropic 的凭据解析顺序是 Claude Max OAuth、`ANTHROPIC_API_KEY`/存储密钥、OAuth 登录提示。混合使用 OAuth 与 API key 时要先 `/logout` 再设环境变量。[@ref-mastra-code-doc-provider-priority]

示例中绝不写真实凭据；自定义 provider 用 `sk-...` 占位，内置 provider 用环境变量引用。没有发现针对 `customProviders` 的 `${VAR}` 展开规则，因此密钥必须直接写入（或由部署方的 source 提供）。[@ref-mastra-code-providers-setting]

## 请求协议与端点形态 {#providers-protocol}

自定义 provider 统一按 **OpenAI 兼容 Chat Completions** 接入：`createOpenAICompatible({ name, baseURL, headers, fetch })` 后用 `provider.chatModel(modelId)` 构造语言模型。base URL 应是 `https://host/v1` 这类前缀，路径由 SDK 追加；带查询串或 fragment 的 base URL 不受支持（会被拼进每个请求路径中间）。[@ref-mastra-code-providers-chatmodel]

所有自定义 provider 请求都使用一个拒绝重定向的 fetch：遇到 3xx 直接失败，避免把已保存 URL 的请求引向未声明的地址。检查与正式请求都遵守这一点。[@ref-mastra-code-providers-no-redirect]

模型列表探测是独立的 `GET baseURL/models`（见诊断一节），它不代表 Chat Completions 端点可用；协议判定以实际 chat 请求为准。[@ref-mastra-code-doc-custom-providers]

认证头选择由 `authScheme` 决定：bearer 发送 `Authorization: Bearer 密钥`，x-api-key 发送 `x-api-key: 密钥`；密钥不放进 AI SDK 的 `apiKey` 字段，而是作为最后合并的请求头，避免被同名自定义头覆盖。[@ref-mastra-code-providers-headers] [@ref-mastra-code-providers-chatmodel]

## 模型 ID、别名与发现 {#providers-models}

模型 ID 是自由字符串，保存前去掉空值与重复，并剥离 `providerId/` 前缀；实际调用时模型以 `providerId/modelId` 出现在选择器中。没有单独的别名表。`/custom-providers` 的 “Add model” 会先向端点请求模型列表，再让人挑选、一次加一个、全部添加或手输 ID。[@ref-mastra-code-providers-parse] [@ref-mastra-code-providers-check-list]

模型选择由“模型包（pack）”承载：内置包按 provider 给出 Build/Plan/Explore/OM 默认模型；自定义包是 `{name, models: {mode: modelId}, createdAt}` 并可由 `/models` 激活。更新包会改变所有使用该包的线程在对应模式下的模型；线程记住自己的活动包。[@ref-mastra-code-providers-packs] [@ref-mastra-code-providers-custom-packs]

刷新规则来源不足：没有看到模型列表缓存或定期刷新机制；探测是用户动作，模型定义以 `settings.json` 内容为准。自定义 provider 的模型是否在某次会话中可用，还取决于对应 provider 是否已配置密钥。[@ref-mastra-code-doc-custom-providers]

## 上下文窗口、工具与推理能力元数据 {#providers-metadata}

自定义 provider 的配置结构中没有上下文窗口、输出上限、视觉、工具调用或推理强度字段；只有模型 ID。模型能力由 provider 端点与 AI SDK 决定，Mastra Code 不提供用户可写的覆盖入口。[@ref-mastra-code-providers-setting]

可观测到的能力相关机制是“思考等级”：目录按模型 ID 从 Mastra core 的 `getModelReasoningOptions` 推导可用等级，再把会话选择映射为实际请求参数；这依赖 core 对该模型的认知，而不是 `settings.json` 字段。[@ref-mastra-code-providers-thinking]

内置模型包的 OM 默认模型也写在代码常量里，属于产品默认值而非用户元数据。[@ref-mastra-code-providers-packs]

因此 `providers.metadata` 记为 partial：能确认没有第一方元数据字段与推导式思考等级，但无法从来源确定自定义端点模型被 core 识别到什么程度（未知模型可能只得到保守默认）。

## 参数如何映射到请求 {#providers-forwarding}

请求头合并顺序是：自定义 headers（忽略大小写去重）→ 认证头（最后，任何同名自定义头不能覆盖它）。宿主传入的每请求头（如线程/资源标识）先与自定义头合并，自定义头可以覆盖它们，但认证头仍不可覆盖。[@ref-mastra-code-providers-chatmodel] [@ref-mastra-code-providers-headers]

因此“在 provider 配置里加一个 `Authorization` 头”不会改变认证；要改认证方式必须改 `authScheme` 或删掉 `apiKey`。header 名必须是合法 HTTP 头名且大小写无关唯一，最多 20 个、每个值最长 4096 字符；HTTP 客户端自带的头（`Host`、`Content-Type`）与当前认证头名会被拒绝。修改 base URL 到不同 origin 会清空 secret headers，避免把密钥发往新地址。[@ref-mastra-code-providers-header-rules] [@ref-mastra-code-providers-setting]

只影响界面/路由的设置：`/custom-providers` 的 Test connection 与模型添加流程；它们不改变后续请求路由。真正决定请求走向的是活动 pack 解析出的模型 ID 与 provider 配置。[@ref-mastra-code-providers-chatmodel]

## 流式、工具调用、错误与重试 {#providers-responses}

请求通过 AI SDK 的 `streamText` 与 OpenAI 兼容 provider 执行；流式增量、工具调用与文本都走同一模型适配器。源码没有为自定义 provider 单独定义 SSE 解析或工具调用约定，遵循 OpenAI 兼容端点的通用契约（尤其是 `tools` 与流式 chunk 格式）。[@ref-mastra-code-providers-chatmodel]

错误处理分两层：

- **账户轮换**只适用于 OAuth provider 注册表（anthropic、kimi-for-coding、xai、openai-codex、github-copilot 等）。自定义 provider 只有 API key，不参与轮换；429/402 不会换账户。[@ref-mastra-code-providers-rotation] [@ref-mastra-code-providers-rotation-known]
- **模型包回退链**：当活动包的所有账户都不可用（限流或持续故障并耗尽重试）时，回合跳到回退包对应模式的模型；链可多跳，环最多重访一次；每次跳转在对话中留下通知并持久化。自定义包也支持回退。[@ref-mastra-code-providers-custom-packs] [@ref-mastra-code-doc-custom-providers]

自定义 provider 自身的重试次数没有配置入口；429/5xx 的处理属于共享的流错误重试处理器，其具体预算未在本次来源中量化。断流（`ERR_STREAM_DESTROYED`）被视为非致命条件，不改变模型选择。这一题因此记为 partial。

## 诊断：配置、模型、请求与后端可用性 {#providers-diagnostics}

四层区分：

| 层 | 检查方式 | 能证明什么 |
| --- | --- | --- |
| 配置可读 | `/custom-providers` 列表、`settings.json` 结构、`parseCustomProviders` 的净化规则 | provider 已被保存且名称/URL 非空 |
| 模型可选 | `/models`、`/model` 选择器是否出现该模型；`models` 数组是否含它 | 模型 ID 已进入目录 |
| 端点可达 | **Test connection**：`GET baseURL/models`，默认 10 秒超时，报告模型数量与延迟；失败时给出 HTTP 状态、URL 与上游错误摘要 | 端点与凭据能完成列表请求；**不证明** Chat Completions 可用 |
| 请求可用 | 发送真实对话；失败显示上游错误；`testCustomProviderModel` 可发一次测试消息（30 秒超时，报告回复与 finishReason） | 模型确实能生成 |

检查不会跟随重定向；失败文本里会脱敏密钥与 secret header 值；响应体读取上限 2 MiB，详情摘要上限 1000 字符。编辑 provider 改变 origin 时会移除 secret headers，这是排查“搬地址后 401”的关键。[@ref-mastra-code-providers-check-list] [@ref-mastra-code-providers-check-error] [@ref-mastra-code-providers-timeout] [@ref-mastra-code-providers-headers]

缺口：没有发现把 provider 健康状态持久化或后台探测的机制；诊断依赖用户主动测试与真实请求。[@ref-mastra-code-doc-custom-providers]
