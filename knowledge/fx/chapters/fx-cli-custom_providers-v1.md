---
schema_version: 3
record_kind: production
edition_id: fx-cli-custom_providers-v1
harness_id: fx
topic: custom_providers
title: "fx Provider 与模型连接：定义、协议、元数据与转发"
sections:
  - section_id: provider-entry
    surface_ids: [cli]
    source_refs: [ref-fx-docs-providers-select, ref-fx-docs-config-project, ref-fx-docs-config-env]
  - section_id: provider-auth
    surface_ids: [cli]
    source_refs: [ref-fx-docs-auth-credentials, ref-fx-docs-providers-fields]
  - section_id: provider-protocol
    surface_ids: [cli]
    source_refs: [ref-fx-docs-providers-protocols, ref-fx-docs-providers-fields, ref-fx-docs-acp]
  - section_id: provider-models
    surface_ids: [cli]
    source_refs: [ref-fx-docs-models-catalog, ref-fx-docs-providers-select, ref-fx-docs-models-selection]
  - section_id: provider-metadata
    surface_ids: [cli]
    source_refs: [ref-fx-docs-providers-metadata, ref-fx-docs-providers-effort]
  - section_id: provider-forwarding
    surface_ids: [cli]
    source_refs: [ref-fx-docs-providers-request, ref-fx-docs-providers-fields]
  - section_id: provider-responses
    surface_ids: [cli]
    source_refs: [ref-fx-docs-ask-retries, ref-fx-docs-ask-scripts, ref-fx-docs-providers-protocols]
  - section_id: provider-diagnostics
    surface_ids: [cli]
    source_refs: [ref-fx-docs-cli-diagnostics, ref-fx-docs-auth-credentials, ref-fx-docs-providers-select]
questions:
  - question_id: providers.entry
    answers:
      - surface_ids: [cli]
        section_id: provider-entry
        status: answered
        source_refs: [ref-fx-docs-providers-select, ref-fx-docs-config-project]
  - question_id: providers.auth
    answers:
      - surface_ids: [cli]
        section_id: provider-auth
        status: answered
        source_refs: [ref-fx-docs-auth-credentials, ref-fx-docs-providers-fields]
  - question_id: providers.protocol
    answers:
      - surface_ids: [cli]
        section_id: provider-protocol
        status: answered
        source_refs: [ref-fx-docs-providers-protocols, ref-fx-docs-providers-fields]
  - question_id: providers.models
    answers:
      - surface_ids: [cli]
        section_id: provider-models
        status: answered
        source_refs: [ref-fx-docs-models-catalog, ref-fx-docs-providers-select]
  - question_id: providers.metadata
    answers:
      - surface_ids: [cli]
        section_id: provider-metadata
        status: answered
        source_refs: [ref-fx-docs-providers-metadata, ref-fx-docs-providers-effort]
  - question_id: providers.forwarding
    answers:
      - surface_ids: [cli]
        section_id: provider-forwarding
        status: answered
        source_refs: [ref-fx-docs-providers-request, ref-fx-docs-providers-fields]
  - question_id: providers.responses
    answers:
      - surface_ids: [cli]
        section_id: provider-responses
        status: answered
        source_refs: [ref-fx-docs-ask-retries, ref-fx-docs-ask-scripts]
  - question_id: providers.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: provider-diagnostics
        status: answered
        source_refs: [ref-fx-docs-cli-diagnostics, ref-fx-docs-auth-credentials]
---
本章依据 fx.sh 的 Models、Custom model connections、Authentication、Configuration 与 fx ask 页面。fx 的 CLI 发行物只有内置 provider 与 `~/.fx/settings.json` 中的自定义连接，没有 provider 插件机制。

## 定义位置与选择作用域 {#provider-entry}

自定义连接只能写在 `~/.fx/settings.json` 的顶层 `providers` 对象中；`models` 映射按 provider/连接名保存每个 provider 选中的模型。`fx provider 名称` 保存选择；`FX_PROVIDER` 只影响当前进程；`FX_MODEL` 同理覆盖模型。[@ref-fx-docs-providers-select]

作用域限制：项目 `.fx.json` 不能定义或选择自定义连接；`~/.fx/settings.json` 的 workspace 条目可以“选择”某个连接，但连接定义仍留在顶层。连接名以字母开头，只含字母、数字、`_`、`-`；`gateway`、`google`、`codex`、`grok` 是保留名。未知字段会让连接加载失败，避免拼写错误被静默忽略。[@ref-fx-docs-config-project] 内置 provider 通过 `fx login`/`fx provider` 与各自的凭据连接，环境变量 `FX_PROVIDER`、`AI_GATEWAY_API_KEY`、`GEMINI_API_KEY` 等可覆盖当前进程。[@ref-fx-docs-config-env]

## 凭据与环境变量 {#provider-auth}

自定义连接的 `auth` 只有两种：`{"type": "none"}` 或 bearer，bearer 从 `auth.env` 指定的环境变量读取。`headers` 的每个值也来自环境变量，发送请求时才读取、从不写入磁盘，错误信息里按密钥方式掩码；变量缺失或为空会在发送前失败，并指出头名、连接与变量名。`Authorization` 等 fx 自己写入的头不能被替换，最多 16 个头。[@ref-fx-docs-providers-fields]

内置 provider 的凭据来源顺序：已保存的明确来源优先；否则依次检查 `VERCEL_OIDC_TOKEN`、`AI_GATEWAY_API_KEY`、Vercel 登录、已保存的 API key。macOS 存 Keychain，Linux 存 `~/.fx/auth.json`、`~/.fx/api-key`、`~/.fx/google-auth.json`、`~/.fx/gemini-api-key`（`0600`）；ChatGPT 与 Grok 登录始终是文件。`FX_DISABLE_KEYCHAIN=1` 强制文件存储，并停用已保存的 AI Gateway key。[@ref-fx-docs-auth-credentials]

`fx logout` 会尽力在 provider 端撤销登录；provider 不确认时 fx 会说明，并保留 token 重试，最长 30 天。示例中凭据只用环境变量占位，不写进 JSON。

## 协议与端点 {#provider-protocol}

| 协议 | 端点 | 说明 |
| --- | --- | --- |
| `openai-chat-completions` | `{base_url}/chat/completions` | 默认；`tool_choice_mode` 默认 `omit`，服务器支持时改 `send` |
| `openai-responses` | `{base_url}/responses` | `store: false`，不保留服务端状态；声明 effort 时请求加密推理并回传 |
| `anthropic-messages` | `{base_url}/messages` | 默认带 `anthropic-version: 2023-06-01`，可用 `headers` 覆盖 |

`base_url` 必须 HTTPS，回环地址（`localhost`、`127.0.0.1`、`[::1]`）可用 HTTP；不能带用户名、密码、查询或片段。内置 provider 是 `gateway`、`google`、`codex`、`grok`，不走上述三个自定义协议字段。ACP 会话不支持 `--provider-order` 与 `--provider-strict`，其余 provider/model 标志与 `fx ask` 相同。[@ref-fx-docs-providers-protocols][@ref-fx-docs-acp] 连接字段与保留名的完整约束见连接字段表。[@ref-fx-docs-providers-fields]

## 模型 ID、别名与刷新 {#provider-models}

模型选择按 provider 保存：`models` 是 `{"gateway": "...", "local": "..."}` 形式的映射。未选择时，AI Gateway 默认 `google/gemini-4-neon`（团队有 Token Pass 时为 `deepseek/deepseek-v4.1-flash`）；Google 默认 `gemini-4-hydrogen`；Codex 与 Grok 使用上次模型或目录中的第一个。`fx models ls` 列出当前 provider 的 ID。[@ref-fx-docs-models-catalog]

自定义连接默认只列“声明过的”ID；`fetch_models: true` 时还会请求 `GET {base_url}/models` 并合并服务器返回的模型，失败时仍显示声明项并给出原因。服务器返回但未声明的模型使用 `model_defaults`。Google 侧接受 `gemini-flash-lite-latest` 作为 `gemini-3.5-flash-lite` 的别名；未在元数据中声明的 ID 仍可选择，但端点必须认识它，而且 fx 无法为其计算自动压缩阈值。设置文件上限 64 KiB，单个连接最多声明 256 个模型。[@ref-fx-docs-providers-select]

选择顺序：`--model` 高于 `FX_MODEL`，两者都高于保存偏好；workspace 偏好高于全局偏好。ACP 中加载会话时 `--model` 覆盖保存模型，新会话的 effort/fast 来自启动标志，加载/恢复的会话保留自己的值。[@ref-fx-docs-models-selection]
## 能力元数据 {#provider-metadata}

自定义连接用 `model_metadata` 描述已知模型，用 `model_defaults` 提供该连接所有模型的默认值；模型自身字段覆盖默认。可用字段：

| 字段 | 作用 |
| --- | --- |
| `context_window` | 自动压缩使用的上下文上限 |
| `max_output_tokens` | 回复输出上限；与上下文同时设置时必须更小 |
| `supports_tool_use` | 记录模型是否支持 function tools |
| `supports_vision` | 是否接受图片；`false` 且连接有 `vision_model` 时图片走回退模型 |
| `reasoning_efforts` | 该模型提供的 effort 级别，按顺序，每级带写入请求的 JSON 字段 |
| `request` | 每个请求都附加的字段，如 `temperature` 或服务器特有选项 |
| `output_limit_field` | `max_tokens`（默认）或 `max_completion_tokens`，仅 Chat Completions |

`reasoning_efforts` 的键就是 `/effort`、`--effort` 与 `effort` 设置使用的级别名，值是选中时并入请求的 JSON；fx 只发送模型声明过的级别，当前 effort 未声明时省略并每会话提示一次。每个模型最多 16 个级别，`request` 片段最多 32 个字段、16 KiB。示例（依据文档中的 Ollama 示例，凭据无关）：

```json
{
  "provider": "local",
  "providers": {
    "local": {
      "protocol": "openai-chat-completions",
      "base_url": "http://localhost:11434/v1",
      "auth": { "type": "none" },
      "model_metadata": {
        "qwen2.5:1.5b": {
          "context_window": 32768,
          "max_output_tokens": 2048,
          "supports_tool_use": true,
          "reasoning_efforts": {
            "low": { "reasoning_effort": "low" },
            "high": { "reasoning_effort": "high" }
          }
        }
      }
    }
  },
  "models": { "local": "qwen2.5:1.5b" }
}
```

`context_window` 必须与本地服务器实际上下文一致（例如 Ollama 的 `OLLAMA_CONTEXT_LENGTH`），否则自动压缩会按错误阈值工作。[@ref-fx-docs-providers-metadata] 不同协议的 effort 写法不同：Responses 用 `{"reasoning":{"effort":"high"}}`，Anthropic Messages 用 `{"thinking":{"type":"enabled","budget_tokens":8192}}`；这些只是请求片段，fx 不解释其语义。[@ref-fx-docs-providers-effort]

## 请求字段如何转发 {#provider-forwarding}

fx 先写自己的协议字段，再附加 `request` 字段，最后附加所选 effort 级别的字段；同一字段被两边设置时只发送一次，以级别值为准。片段不能写 fx 自己负责的字段；违规会让设置加载失败并指出路径，例如 `providers.local.model_metadata.m.request.messages: fx writes this field itself; remove it`。[@ref-fx-docs-providers-request]

| 协议 | fx 自己写入、片段不可覆盖的字段 |
| --- | --- |
| `openai-chat-completions` | `model`、`messages`、`stream`、`stream_options`、`tools`、`tool_choice`、`parallel_tool_calls`、`max_tokens`、`max_completion_tokens`、`response_format` |
| `openai-responses` | `model`、`input`、`instructions`、`stream`、`store`、`tools`、`tool_choice`、`parallel_tool_calls`、`max_output_tokens`、`include`、`text` |
| `anthropic-messages` | `model`、`messages`、`system`、`stream`、`tools`、`tool_choice`、`max_tokens` |

其余可经 `headers`、`timeouts`、`tool_choice_mode`、`output_limit_field` 调整：headers 每个值运行时从环境变量读取并掩码；超时字段 `connect_ms` 默认 30 秒、`first_response_ms` 默认 120 秒、`stall_ms` 默认 600 秒。首次响应超时会点名连接与该设置，提示该调大哪个值。[@ref-fx-docs-providers-fields]

这些字段只影响请求构造；`fetch_models`、模型选择器与 `fx models` 只影响目录显示与选择，不会改变已发请求。Gateway 专用的搜索、credit、Fast mode、provider order 在自定义连接上不可用。

## 响应、重试与错误约定 {#provider-responses}

三种自定义协议都支持流式文本、推理与 function tools，前提是服务器提供模型所需的 chat template 与 tool/推理 parser。fx 对中断与失败的处理与其他 provider 相同：网络或服务端失败会重试，`fx ask` 在首次失败后最多重试 5 分钟，随后以退出码 1 结束并在 stderr 给出原因；被内容过滤器拦截的回复最多连续重发 3 次；回复因输出上限被截断时会要求模型续写，连续第三次截断才报错。[@ref-fx-docs-ask-retries]

“需要用户”的失败不重试而立即结束：额度用尽、达到用量上限、内容过滤器连续第四次拦截、provider 拒绝请求、上下文过长、凭据被拒。`fx ask --json` 用 `recovery.state`（`recovered`、`failed`、`need_user`）、`attempt`、`cause`、`need` 表达结局，凭据失败另有 `auth_failure` 的 `source`、`reason`、`http_status`；成功结果的 `resolved_provider` 只在 Gateway 报告路由时出现。[@ref-fx-docs-ask-scripts]

协议约定：参数必须是 JSON object（最多 1 MiB），服务器按自己的 schema 校验，fx 原样报告工具错误；Responses 协议保持 `store:false` 并通过 `include` 请求加密推理，Anthropic 请求带 `anthropic-version` 除非被 headers 覆盖；usage 包含服务器报告的缓存读 token 与推理 token。[@ref-fx-docs-providers-protocols]

会话粘性：已保存会话固定在启动时的连接上；若之后更改该连接的 `protocol`、`base_url` 或 `auth`，或删除连接，恢复会话与已打开会话的下一轮都会拒绝发送并说明原因，改回或新建会话才能继续。仅 timeouts、headers、effort 等变化会应用到恢复的会话。[@ref-fx-docs-providers-select]

## 诊断：区分配置、选择、发送与后端 {#provider-diagnostics}

| 层级 | 观察点 |
| --- | --- |
| 配置可读 | `fx status --json` 的 `provider_endpoint` 与 `model`；`fx doctor config` 列出未知/旧键；连接中未知字段会让加载失败并指出路径 |
| 模型可选 | `fx models ls`（含 `--json`）；`fx provider 名称` 保存选择；`fx status`/`/status` 显示当前 provider、model 与凭据来源 |
| 请求已发送 | `fx ask --json` 的 `resolved_provider`、`recovery`、`usage`；stderr 的 `[notice] Gateway error · retrying in 8s (try 5)` 等重试行 |
| 后端实际可用 | `fx doctor auth` 实际读取凭据与 provider 模型列表（联网）；HTTP 错误按端点响应排查；`fx ask` 首次失败后 5 分钟仍失败则退出 1 |

`fx doctor auth` 是唯一会联网检查凭据与模型列表的区域；`fx doctor config` 只读本地文件与环境变量，不会发送请求。`fx status` 只读配置，不连接 provider。[@ref-fx-docs-cli-diagnostics]

凭据缺失时按 `auth.env` 指定的变量名设置；内置 provider 则按凭据来源顺序检查，`fx logout` 后保存来源被清除但环境变量仍可能生效。连接名拼错或未保存时 `fx provider` 会拒绝选择。[@ref-fx-docs-auth-credentials] `fx status --json` 也暴露 `provider_order`/`provider_strict` 等 Gateway 路由配置，便于确认请求是否被限制到指定 provider。[@ref-fx-docs-providers-select]
