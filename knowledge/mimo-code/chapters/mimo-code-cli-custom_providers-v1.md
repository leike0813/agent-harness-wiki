---
schema_version: 3
record_kind: production
edition_id: mimo-code-cli-custom_providers-v1
harness_id: mimo-code
topic: custom_providers
title: "MiMo Code CLI 的自定义 Provider：定义、认证、协议、模型与诊断"
sections:
  - section_id: providers-entry
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-schema, ref-mimo-code-providers-merge]
  - section_id: providers-auth
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-auth-file, ref-mimo-code-providers-auth-env, ref-mimo-code-providers-cli-list]
  - section_id: providers-protocol
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-sdk, ref-mimo-code-providers-schema, ref-mimo-code-providers-model-schema]
  - section_id: providers-models
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-model-schema, ref-mimo-code-providers-merge, ref-mimo-code-providers-models-cli]
  - section_id: providers-metadata
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-metadata, ref-mimo-code-providers-model-schema, ref-mimo-code-providers-limit]
  - section_id: providers-forwarding
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-schema, ref-mimo-code-providers-timeout, ref-mimo-code-hooks-interface-a]
  - section_id: providers-responses
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-retry, ref-mimo-code-providers-timeout]
  - section_id: providers-diagnostics
    surface_ids: [cli]
    source_refs: [ref-mimo-code-providers-models-cli, ref-mimo-code-providers-cli-list, ref-mimo-code-config-debug]
questions:
  - question_id: providers.entry
    answers:
      - surface_ids: [cli]
        section_id: providers-entry
        status: answered
        source_refs: [ref-mimo-code-providers-schema, ref-mimo-code-providers-merge]
  - question_id: providers.auth
    answers:
      - surface_ids: [cli]
        section_id: providers-auth
        status: answered
        source_refs: [ref-mimo-code-providers-auth-file, ref-mimo-code-providers-auth-env, ref-mimo-code-providers-cli-list]
  - question_id: providers.protocol
    answers:
      - surface_ids: [cli]
        section_id: providers-protocol
        status: answered
        source_refs: [ref-mimo-code-providers-sdk, ref-mimo-code-providers-schema]
  - question_id: providers.models
    answers:
      - surface_ids: [cli]
        section_id: providers-models
        status: answered
        source_refs: [ref-mimo-code-providers-model-schema, ref-mimo-code-providers-merge, ref-mimo-code-providers-models-cli]
  - question_id: providers.metadata
    answers:
      - surface_ids: [cli]
        section_id: providers-metadata
        status: answered
        source_refs: [ref-mimo-code-providers-metadata, ref-mimo-code-providers-model-schema]
  - question_id: providers.forwarding
    answers:
      - surface_ids: [cli]
        section_id: providers-forwarding
        status: partial
        source_refs: [ref-mimo-code-providers-schema, ref-mimo-code-providers-timeout, ref-mimo-code-hooks-interface-a]
  - question_id: providers.responses
    answers:
      - surface_ids: [cli]
        section_id: providers-responses
        status: partial
        source_refs: [ref-mimo-code-providers-retry, ref-mimo-code-providers-timeout]
  - question_id: providers.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: providers-diagnostics
        status: answered
        source_refs: [ref-mimo-code-providers-models-cli, ref-mimo-code-providers-cli-list]
---

本章固定来源是 commit `0435afc6` 的 `packages/cli/src/config/provider.ts`、`packages/cli/src/provider/provider.ts`、`packages/cli/src/auth/index.ts`、`packages/cli/src/session/retry.ts` 与 README 的 “Custom OpenAI-Compatible Endpoints” 示例。Provider 定义、模型元数据与 SDK 适配都在源码内可核对；不声明与某个发布版本的对应关系。

## 定义入口 {#providers-entry}

Provider 只写在主配置的 `provider` 映射下；键是 provider ID，值包含 `name`、`npm`、`api`、`env`、`whitelist`/`blacklist`、`options`、`retry`、`models` 与 `only_configured_models` [@ref-mimo-code-providers-schema]。作用域沿用配置合并：全局 `~/.config/mimocode/mimocode.jsonc` 先加载，项目 `.mimocode/mimocode.jsonc` 后加载，字段级覆盖；数组字段（如 `env`、`whitelist`）整体替换，`options` 深层合并。

即使 provider ID 不在 models.dev 目录里，配置也会先建立一个 `source: "config"` 的 provider 记录，因此任意 OpenAI 兼容端点都可以接入；`only_configured_models: true` 会把它变成隐式白名单，只显示 `models` 里列出的模型，默认 false 仅增补/覆盖目录模型 [@ref-mimo-code-providers-schema]。

```jsonc
// 依据 README 的 Custom OpenAI-Compatible Endpoints 示例；项目 .mimocode/mimocode.jsonc
{
  "$schema": "https://mimo.xiaomi.com/mimocode/config.json",
  "model": "custom/MODEL_NAME",
  "provider": {
    "custom": {
      "name": "Custom",
      "npm": "@ai-sdk/openai-compatible",
      "only_configured_models": true,
      "models": {
        "MODEL_NAME": { "name": "MODEL_NAME" }
      },
      "options": {
        "baseURL": "https://api.example.com/v1",
        "apiKey": "{env:CUSTOM_API_KEY}"
      }
    }
  }
}
```

配置对象出现在 `provider` 映射即可被发现；同名的 `models` 条目会与 models.dev 目录深层合并，未命中的 provider 不会凭空出现，除非配置显式建立它 [@ref-mimo-code-providers-merge]。

## 认证与凭据 {#providers-auth}

凭据有三种来源，优先级由运行时合并体现：

1. **配置文件**：`provider.ID.options.apiKey`，也可用 `{env:VAR}` 引用环境变量；这是 README 推荐的自定义端点写法。
2. **环境变量**：provider 的 `env` 数组列出候选变量名，运行时取第一个非空值，来源标记 `source: "env"`；`MIMOCODE_DISABLE_PROVIDER_ENV` 可关闭这套自动点灯 [@ref-mimo-code-providers-auth-env]。
3. **凭据文件**：数据目录下的 `auth.json`，键为 provider ID，值为 `api` 或 OAuth 凭据；`mimo providers login` / `logout` 与 `/connect` 写入此文件，`mimo providers list` 显示路径与当前条目 [@ref-mimo-code-providers-auth-file] [@ref-mimo-code-providers-cli-list]。

`auth.json` 是全局文件，不存在项目级凭据。源码没有 keychain 或加密层，凭据以明文 JSON 存储；示例与文档必须使用占位值，且不要把 `options.apiKey` 提交进仓库。OAuth 类 provider（如 Codex、xAI、GitHub Copilot）由内置插件提供登录流程，凭据同样落在这个文件；`MIMOCODE_AUTH_CONTENT` 仅作为兼容入口，宿主更推荐进程内注入以免子进程读到环境变量 [@ref-mimo-code-providers-auth-file]。

## 协议与端点 {#providers-protocol}

请求协议由模型的 `api.npm` 选择 SDK，而不是由 provider 的 `npm` 全局决定：

- 内置适配器包括 `@ai-sdk/openai`、`@ai-sdk/openai-compatible`、`@ai-sdk/anthropic`、`@ai-sdk/google`、`@ai-sdk/google-vertex`、`@ai-sdk/azure`、`@ai-sdk/amazon-bedrock`、`@openrouter/ai-sdk-provider`、`@ai-sdk/xai`、`@ai-sdk/mistral`、`@ai-sdk/groq`、`@ai-sdk/cerebras`、`@ai-sdk/cohere`、`@ai-sdk/togetherai`、`@ai-sdk/perplexity`、`@ai-sdk/vercel`、`@ai-sdk/alibaba`、`gitlab-ai-provider`、`@ai-sdk/github-copilot`、`venice-ai-sdk-provider` 等 [@ref-mimo-code-providers-sdk]。
- 若模型没有指定 `provider.npm`，解析顺序是：模型级 `provider.npm` → provider 级 `npm` → 目录中该模型的 npm → `@ai-sdk/openai-compatible` [@ref-mimo-code-providers-model-schema]。因此自定义 OpenAI 兼容端点只需写 `npm` 或直接留空（默认即兼容适配器）。
- `api` 可以是 provider 级端点 URL，或模型级 `provider.api`；最终模型记录的 `api.url` 会按这个顺序回落。字段名必须精确为 `baseURL` 与 `apiKey`，MiMoCode 不会自动补 `/v1` [@ref-mimo-code-providers-schema]。

服务若使用非 OpenAI wire protocol，必须提供对应 SDK（`npm`）或由插件 `provider.models` 钩子扩展；仅改 `baseURL` 不能切换协议。

## 模型定义与发现 {#providers-models}

- `models` 的键是模型 ID（也是选择列表中的 ID），`id` 字段可映射到不同的上游 API ID；模型 ID 中含 `/` 时，顶层 `model` 只按第一个 `/` 切分 provider 与模型，因此 `custom/xiaomi/mimo-v2.6-flash` 这类 ID 合法 [@ref-mimo-code-providers-model-schema]。
- 默认目录来自 models.dev 的缓存/快照；`mimo models --refresh` 强制刷新目录，`mimo models 提供者ID` 只列出该 provider。目录提供默认的 `name`、成本、上下文与 npm；配置 `models` 覆盖这些字段 [@ref-mimo-code-providers-models-cli]。
- `only_configured_models: true` 且 `models` 非空时，provider 只显示这些键；否则配置只增补目录。`whitelist`/`blacklist` 仍会在最终模型集合上做过滤，`disabled_providers`/`enabled_providers` 控制 provider 整体 [@ref-mimo-code-providers-merge]。
- 模型发现：GitLab 等带 `discoverModels` 的 provider 会在启动时追加目录中不存在的模型；普通自定义 provider 没有通用“拉取 /models”发现器，必须显式列出模型。

## 能力元数据 {#providers-metadata}

每个模型最终会得到一份 `capabilities` 与 `limit`，来源优先级是“配置字段 → 目录同名字段 → 硬编码默认” [@ref-mimo-code-providers-metadata] [@ref-mimo-code-providers-model-schema]：

| 字段 | 默认 | 作用 |
| --- | --- | --- |
| `temperature` | false | 是否允许 temperature/top_p |
| `reasoning` | false | 是否支持推理内容 |
| `attachment` | false | 是否允许附件 |
| `tool_call` | true | 是否支持工具调用 |
| `modalities.input/output` | input text=true，其余 false；output text=true | 文本/图像/音频/视频/PDF |
| `interleaved` | DeepSeek 兼容模型默认 `reasoning_content` | 推理与正文的交错字段 |
| `limit.context` | 目录值，否则 `DEFAULT_CONTEXT_WINDOW` 并告警 | 上下文窗口 |
| `limit.output` | 目录值，否则 `ProviderTransform.DEFAULT_OUTPUT_TOKEN_LIMIT` | 输出上限 |
| `cost.input/output/cache_read/cache_write` | 0 | 成本统计 |
| `variants` | 空 | 按模型变体配置生成的子模型 |

`limit.context` 缺失会记一条 warn 并回落到默认值；`limit.output` 与成本缺失是静默默认。`modalities` 同时决定媒体工具是否在工具列表中暴露。元数据只影响客户端行为（压缩点、媒体工具、成本展示），后端是否真正支持仍以请求结果为准 [@ref-mimo-code-providers-limit]。

## 参数转发与请求改写 {#providers-forwarding}

可写入并由客户端处理的字段：

- `options`：任意键会与 SDK 选项深合并。已知的特殊键有 `apiKey`、`baseURL`、`enterpriseUrl`、`setCacheKey`、`timeout`、`headerTimeout`、`chunkTimeout`；其余键原样交给 SDK，是否被识别取决于所选适配器 [@ref-mimo-code-providers-schema]。
- `headers`：provider 级与模型级 `headers` 合并后附加到请求。
- 超时：`timeout`（整请求，默认 300000 毫秒，false 关闭）、`headerTimeout`（等待响应头）、`chunkTimeout`（SSE 块间隔）分别在不同阶段中止 [@ref-mimo-code-providers-timeout]。
- 插件钩子：`chat.params` 可改 temperature/topP/topK/maxOutputTokens/options，`chat.headers` 可改请求头；`provider.models` 可扩展模型目录 [@ref-mimo-code-hooks-interface-a]。

哪些字段“只影响界面/路由”无法从类型定义完全区分：`options` 是开放字典，具体映射由 SDK 适配器决定；源码只在少数 adapter（如 Bedrock、Vertex、Copilot）中显式解释。因此本节标为 partial：通用转发路径清楚，逐 provider 的字段语义需要查对应适配器。

## 响应、流式、错误与重试 {#providers-responses}

- 请求预算默认：`request` 4 次重试/30 秒窗口，`stream` 5 次/10 分钟，`maxCandidate` 与 `maxJudge` 各 3 次/3 分钟，`network` 与 `server`/`rateLimit` 为 persistent（只受取消或截止时间限制），`unknown` 8 次/15 分钟；根级与 provider 级 `retry` 可覆盖这些预算 [@ref-mimo-code-providers-retry]。
- 重试退避默认 2 秒、指数因子 2、抖动 0.1；请求头等待与流块等待分别有独立超时，超时会中止并进入对应错误分类 [@ref-mimo-code-providers-timeout]。
- 流式：OpenAI 兼容适配器启用 `includeUsage`，SSE 块超时可中止；生成中的 `finish`/错误会落到 assistant 消息的重试 part 与会话状态。工具调用通过 AI SDK 的 tool schema 与调用结果归一化；MCP 与本地工具的审批层不改变 provider 的 wire 格式。
- 后端约定：返回标准 SSE/JSON 响应、遵守所选 SDK 的 schema；错误若带 401/403 会被识别为认证失败，传输错误按形状分类并重试。源码没有提供“后端必须实现的完整 wire 契约”文档，因此本节为 partial：客户端行为有据，服务端最低契约只能由 SDK 规范反推。

## 诊断 {#providers-diagnostics}

- `mimo models [provider]`：列出解析后的模型、名称、上下文与压缩点；`--verbose` 加成本等元数据；`--refresh` 先刷新 models.dev 缓存 [@ref-mimo-code-providers-models-cli]。
- `mimo providers list`（别名 `mimo auth list`）：显示 `auth.json` 路径及每个 provider 的凭据来源/类型，便于区分“配置可读”和“凭据存在” [@ref-mimo-code-providers-cli-list]。
- `mimo debug config`：输出合并后的 `provider` 映射，确认自定义 provider 是否真正进入结果 [@ref-mimo-code-config-debug]。
- 链路分层：配置 → 凭据 → 模型可选 → 请求发送 → 后端可用。前两步用 `debug config` 与 `providers list`；模型是否可选看 `mimo models`；请求阶段看会话错误 part 与日志中的 API 错误；后端可用性只能由一次真实调用或 `/connect` 验证。源码没有内置的 provider 连通性自检命令。

固定来源未提供逐 provider 的“测试请求”CLI；OAuth 登录成功不等于模型可用，模型列表里存在也不等于配额/权限足够。
