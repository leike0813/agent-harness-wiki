---
schema_version: 3
record_kind: production
edition_id: codewhale-cli-custom_providers-v1
harness_id: codewhale
topic: custom_providers
title: "Codewhale CLI 的 Provider：配置、协议、模型解析、元数据、转发与诊断"
sections:
  - section_id: provider-entry-auth
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-config, ref-codewhale-providers-wire, ref-codewhale-providers-auth]
  - section_id: provider-protocol
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-wire, ref-codewhale-providers-config]
  - section_id: provider-models
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-models, ref-codewhale-providers-resolver]
  - section_id: provider-metadata
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-metadata, ref-codewhale-providers-models, ref-codewhale-providers-resolver]
  - section_id: provider-forwarding
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-reasoning, ref-codewhale-providers-wire, ref-codewhale-providers-metadata]
  - section_id: provider-responses
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-retry, ref-codewhale-providers-stream, ref-codewhale-providers-gotchas, ref-codewhale-providers-metadata]
  - section_id: provider-diagnostics
    surface_ids: [cli]
    source_refs: [ref-codewhale-providers-diagnostics, ref-codewhale-providers-gotchas]
questions:
  - question_id: providers.entry
    answers:
      - surface_ids: [cli]
        section_id: provider-entry-auth
        status: answered
        source_refs: [ref-codewhale-providers-config, ref-codewhale-providers-wire]
  - question_id: providers.auth
    answers:
      - surface_ids: [cli]
        section_id: provider-entry-auth
        status: answered
        source_refs: [ref-codewhale-providers-auth, ref-codewhale-providers-config]
  - question_id: providers.protocol
    answers:
      - surface_ids: [cli]
        section_id: provider-protocol
        status: answered
        source_refs: [ref-codewhale-providers-wire]
  - question_id: providers.models
    answers:
      - surface_ids: [cli]
        section_id: provider-models
        status: answered
        source_refs: [ref-codewhale-providers-models, ref-codewhale-providers-resolver]
  - question_id: providers.metadata
    answers:
      - surface_ids: [cli]
        section_id: provider-metadata
        status: answered
        source_refs: [ref-codewhale-providers-metadata, ref-codewhale-providers-resolver]
  - question_id: providers.forwarding
    answers:
      - surface_ids: [cli]
        section_id: provider-forwarding
        status: answered
        source_refs: [ref-codewhale-providers-reasoning, ref-codewhale-providers-wire]
  - question_id: providers.responses
    answers:
      - surface_ids: [cli]
        section_id: provider-responses
        status: answered
        source_refs: [ref-codewhale-providers-retry, ref-codewhale-providers-stream, ref-codewhale-providers-gotchas]
  - question_id: providers.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: provider-diagnostics
        status: answered
        source_refs: [ref-codewhale-providers-diagnostics, ref-codewhale-providers-gotchas]
---

本章固定来源是 commit `431c4c6` 上的 `docs/PROVIDERS.md`、`docs/MODELS_AND_PROVIDERS.md` 与 `docs/CONFIGURATION.md`。这些来源描述的是源码时点，不等同于某个 npm 发行版本的行为承诺。

Codewhale 的 Provider 是“路由身份”，不是模型名前缀。Provider 决定凭据、协议方言、默认端点与默认模型；模型字符串里的 `deepseek/`、`qwen/`、`arcee-ai/` 等前缀只属于所选 Provider 的 wire ID 或目录命名空间，不会自动切换到另一家 Provider 。

## 定义入口与凭据 {#provider-entry-auth}

Provider 在 `config.toml` 的顶层 `provider` 与 `[providers.TABLE]` 表中定义。内置 Provider 有固定 id；任意 OpenAI 兼容或 Anthropic 兼容端点可以用用户命名的 `[providers.NAME]` 自定义表接入，`kind = "openai-compatible"` 是这种自定义表的默认语义 [@ref-codewhale-providers-wire]。Provider 表可覆盖 `base_url`、`model`、`api_key`、`api_key_env`、`wire`、`path_suffix`、`context_window`、`http_headers` 与 `vendor` 等字段 [@ref-codewhale-providers-config]。

自定义 OpenAI 兼容网关的最小完整配置如下，依据配置文档的 Custom OpenAI-Compatible Gateways 段：

```toml
provider = "lm-studio"

[providers.lm-studio]
kind = "openai-compatible"
base_url = "http://127.0.0.1:1234/v1"
api_key = "lm-studio"
model = "qwen-2.5-7b"
```

如果只有一家网关，也可以保留 `provider = "openai"`，把端点与模型放进 `[providers.openai]`；这样走内置 OpenAI 兼容路径，而不是新建一个 Provider 身份。命名自定义 Provider 还能被 AgentProfile 的 `provider = "NAME"` 精确 pin，未知或未配置的 Provider 在 spawn 前失败。

凭据解析对活动 Provider 按以下顺序，先命中者胜：路由特定 auth 契约（OAuth 或禁用 API key 的路线在此停止）；显式 `--api-key`；`[providers.NAME].api_key`；`api_key_env` 指定的环境变量；`codewhale auth set` 写入的秘密存储；Provider 自己的环境变量；最后是无凭据回退（仅自托管与 loopback 可成功）。仓库本地配置从不携带凭据，项目 overlay 忽略 `api_key`，写凭据会被重新定向到用户全局配置 [@ref-codewhale-providers-auth]。

因此示例只写占位值。首选 `api_key_env = "MY_GATEWAY_KEY"` 或 `codewhale auth set --provider ID`，不要把真 token 提交进仓库。`insecure_skip_tls_verify` 这类旧键现在只会被 doctor 报告为陈旧，Provider 客户端会拒绝它而不是关闭 TLS 校验；私有 CA 用 `SSL_CERT_FILE`。

## 协议与端点形态 {#provider-protocol}

第一方协议主要有四种：OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Google Gemini 原生 Generate Content。多数内置路由是 Chat Completions；`openai-codex` 使用 Responses；`deepseek-anthropic`、`anthropic`、`openmodel` 使用 Messages；`google` 使用 `models/{model}:streamGenerateContent?alt=sse` 与 `x-goog-api-key`。`deepseek` 还是模型感知的：默认 `deepseek-flash` 走 Responses，`deepseek-v4-pro` 走 Chat Completions [@ref-codewhale-providers-wire]。

自定义表默认发送 Chat Completions；加 `wire = "responses"` 后发到 `base_url` 下的 `/responses`，加 `wire = "anthropic"` 后用 Messages。`responses_profile` 仅允许 `standard`，且只在 `wire = "responses"` 时有效；`codex` 与未知 id 被拒绝。OpenAI 兼容网关若只接受 `POST /chat/completions` 而不接受 `/v1/chat/completions`，用 `path_suffix = "/chat/completions"`，该后缀只影响聊天请求，模型列表与 DeepSeek beta 路径保持内建路由 [@ref-codewhale-providers-config]。

端点选择是显式的。活动 Provider 的 `base_url` 由 Provider 表、`CODEWHALE_BASE_URL` 或 Provider 专属变量决定；当请求被 pin 到另一 Provider（子代理、Fleet worker、路由工具、自动路由器）时，它只读那家自己的表、专属变量与默认，不继承活动会话的 host。没有 `base_url` 的自定义路由会在 loopback 占位地址上失败关闭，而不是借用别家端点 [@ref-codewhale-providers-wire]。

## 模型 ID、别名与解析 {#provider-models}

每个 Provider 的 `models` 块有一个 `ids` 策略、`accept` glob、`strip_prefixes`、`aliases` 与 `wire_slugs`。四种策略是：`catalog` 解析别名并匹配该 Provider 的 offering，未知 id 原样透传；`strict` 只接受别名、已知 offering 或 `accept` glob 匹配的 id，否则报 `ForeignModelForDirectProvider`；`roster` 只接受 curated roster，连自定义 `base_url` 也不能放宽；`verbatim` 只做 trim 与前缀剥离，保留调用方原拼写 [@ref-codewhale-providers-models]。

`resolve_model` 的步骤是：trim 并识别 `auto`；先查用户声明的自定义模型，再对自定义 `base_url` 应用原样透传规则；剥离 `strip_prefixes`；规范化查找键并查 `aliases`；匹配 offering 与 `wire_slugs`；最后按 `ids` 策略拒绝或给出权威拼写。`wire_slugs` 命中时 `logical` 保持候选名，`wire_id` 变成厂商期望的 slug，随后按该 slug 联结 offering 元数据 [@ref-codewhale-providers-resolver]。

配置期还有一个统一选择链：CLI `--model`、进程环境 `CODEWHALE_MODEL` 或 Provider 专属模型变量、`[providers.NAME].model`、声明为自定义模型的 `default_text_model`、Kimi Code 默认、根 `default_text_model`、根 `model`、最后路由默认。选出的字符串再过 `resolve_model_for_configured_route`；被拒绝的 id 会让配置加载、`codewhale model resolve`、TUI 与 Runtime API 以同一个错误失败，而不是静默发送原始字符串 [@ref-codewhale-providers-resolver]。

模型列表发现与解析分开。`codewhale models --update` 刷新公共目录并调用各已配置 Provider 的 `/models`，不发起推理请求、不改变已保存 Provider/模型；`codewhale models --provider ID --json` 读取该 Provider 的列表。缓存按 Provider 身份与端点隔离，失败保留旧行。列表中出现不等于账户可调用，`account_access: unverified` 的条目只是公共/内置事实 [@ref-codewhale-providers-models]。

## 能力元数据与上下文窗口 {#provider-metadata}

`codewhale doctor --json` 的 `capability` 对象是静态元数据，不是 live API 探测，字段为 `resolved_provider`、`resolved_model`、`context_window`、`max_output`、`thinking_supported`、`cache_telemetry_supported` 与 `request_payload_mode`。配置无法加载或校验时，doctor 以非零退出并输出有界、脱敏的 `config_validation` 错误封套，而不是给出误导的路由或能力信息 [@ref-codewhale-providers-metadata]。

上下文窗口、输出上限、推理支持与载荷模式都从“已解析路由 + catalog offering + Provider 的 wire policy”派生，而不是靠前缀猜。网关或自托管运行时的真实窗口与静态表不同，可在 `[providers.NAME]` 写 `context_window = N`；该值成为提示预算、上下文压力、压缩与输出封顶的有效窗口。`max_output` 若路由没有可站得住的上限就是 `null`，不会用占位值回填，也不会对请求的 `max_tokens` 施加兼容性夹取；只有具体路由上限才收窄请求 [@ref-codewhale-providers-models]。

工具与视觉能力也来自 catalog 与 reviewed 事实。`tool_support` 是目录字段，表示该路由的 reviewed 选择是否支持工具；自定义 OpenAI 兼容端点仍可能拒绝 `tools` 载荷，即便 Codewhale 能发送 schema。Google 的 thought signatures 与 thinking 开关从 reviewed intrinsic 事实读取，而不是匹配模型名。`max_output` 是能力上限，不是每轮请求预算；每轮预算另由请求封顶与上下文预算决定 [@ref-codewhale-providers-resolver]。

## 参数转发与路由映射 {#provider-forwarding}

`reasoning_effort` 在客户端被翻译成各 Provider 的 wire 方言，然后才发请求。`off` 在支持的路由上关闭 thinking；Kimi K3 的两个精确路由把 `off` 归一到 `low`，且绝不换模型来满足 `off`。`auto` 由 Codewhale 的自动推理选择器解析成具体档位再发送；只有完全省略推理设置时才让 Provider 默认生效。不同 Provider 的映射不同：DeepSeek 系用 `thinking` 与 `reasoning_effort`；OpenRouter 与 Novita 用透传 effort 加 thinking 开关；Ollama 用 `think`；vLLM 用 `chat_template_kwargs.enable_thinking`；OpenAI 与 Wanjie Ark 对这些档位完全省略 [@ref-codewhale-providers-reasoning]。

有些配置只影响路由或界面：`vendor` 在 OpenRouter 请求里变成 `"provider": {"order": ["SLUG"], "allow_fallbacks": false}`，可用完整 slug 选择变体；不存在的 pin 在 OpenRouter 侧失败。`http_headers` 给模型 API 请求加自定义头，`Authorization` 与 `Content-Type` 由客户端管理，不能被覆盖。`path_suffix` 只改聊天路径。`model` 与 `provider` 的 UI 选择最终仍落到同一解析器 [@ref-codewhale-providers-wire]。

模型字符串还保留厂商自有的修饰符，例如 OpenRouter 的 `:floor`、`:nitro` 与 `@preset/...` 会原样透传。Codewhale 不抓取每 vendor 的端点价格或可用性；被 pin 的调用把成本报告为 routing-dependent unknown，而不是目录估价。`fallback_providers` 是整条路由在可恢复错误后的切换，不是 vendor 级 fallback [@ref-codewhale-providers-metadata]。

## 流式、工具调用、错误与重试 {#provider-responses}

所有模型响应走流式。Chat Completions 流里工具调用来自 `tool_calls` 或 `delta.tool_calls`；如果本地模型把工具 JSON 当普通文本打印，Codewhale 不会把它转成可信工具调用，也无法在事后把 prose 变成工具调用。排查本地工具调用时，先确认端点接受 `tools` 数组、模型/chat template 配置了 function call、server 返回 `tool_calls` 而不是纯 JSON 文本、兼容层没有剥掉 tools [@ref-codewhale-providers-gotchas]。

HTTP 重试由 `[retry]` 控制：`enabled` 默认 true，`max_retries` 默认 3，`initial_delay` 默认 1 秒。流式还有独立预算：`stream_chunk_timeout_secs` 是块间空闲超时，默认 900 秒、夹在 1–3600；`stream.open_timeout_secs` 是连接加响应头等待，默认 180 秒、夹在 5–600，正的配置键覆盖环境变量。`open_retries` 控制无响应头时的一次重发 [@ref-codewhale-providers-retry] [@ref-codewhale-providers-stream]。

错误语义要按 Provider 区分。冷模型首次调用可能 90–150 秒，然后降到一秒以内；不要把它读成“模型不可用”，先提高 `open_timeout_secs`。目录里可见的模型可能每次都以同一错误失败，例如固定 “resources busy” 502，这不是瞬态；真正忙的上游会在尝试之间有成功。推理模型可能把全部 `max_tokens` 花在 reasoning，当 `completion_tokens` 恰好等于请求上限且 finish reason 是 `stop` 时，Codewhale 把它当作在封顶处截断（`stop_contradicts_output_ceiling`），重试同一提示会停在同一计数 [@ref-codewhale-providers-gotchas]。

请求载荷模式也影响错误处理：Chat Completions、Responses 与 Anthropic Messages 的流事件、工具参数拼装与 reasoning 字段不同。Codewhale 负责把已支持方言映射到统一会话事件；它不承诺把任意 Provider 的非标准 SSE 事件解释成工具调用。自定义端点必须遵守其所选 `wire` 的基本约定，否则会在解析或工具参数完整性检查处失败 [@ref-codewhale-providers-metadata]。

## 诊断：配置、模型、请求与后端四层 {#provider-diagnostics}

区分四层：配置可读、模型可选、请求已发送、后端实际可用。`codewhale doctor` 与 `--json` 走同一配置解析，报告 `config_path`、`api_key.source`、`api_key.availability`、`base_url`、`default_text_model` 与 `capability`；它默认离线，不检查 release 服务、Provider API、本地端点或 MCP 进程。`--probe-api` 或 `--probe-local` 才进入 live 边界，且 live 标志与 `--json` 冲突 [@ref-codewhale-providers-diagnostics]。

`codewhale auth status` 检查活动 Provider 的配置来源、密钥后端、环境变量、胜出来源与末四位标签，但不打印密钥。`codewhale model resolve MODEL --provider PROVIDER` 报告精确 wire ID、规范 ID、限制与已实现能力；`codewhale models --provider ID --json` 报告目录来源、抓取时间与新鲜度。`/preview-request` 可查看主请求的路由字段，`/turn inspect` 看本轮延迟与成本。

“请求已发送但后端不可用”与“配置错”要分开。`api_key.source` 只是声明来源，不是凭据存在的证明；`present`/`not_required`/`not_probed`/`unavailable` 的语义不同。环境变量、外部 auth、OAuth、同意与秘密存储声明保持 `not_probed`，不能仅凭它们让结构化的 Setup 或 Fleet readiness 变真。遇到 401 先看 `codewhale auth status` 与 `codewhale mcp login` 类诊断；遇到 429 看重试与 rate-limit governor；遇到同一错误反复出现，按 gotchas 的“listed is not callable”处理，而不是继续重试 [@ref-codewhale-providers-gotchas]。
