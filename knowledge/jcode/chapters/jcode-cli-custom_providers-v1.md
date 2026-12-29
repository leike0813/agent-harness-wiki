---
schema_version: 3
record_kind: production
edition_id: jcode-cli-custom_providers-v1
harness_id: jcode
topic: custom_providers
title: "jcode CLI 的 Provider：命名配置、凭据、协议、模型目录与诊断"
sections:
  - section_id: providers-entry
    surface_ids: [cli]
    source_refs: [ref-jcode-docs-providers, ref-jcode-config-provider-types, ref-jcode-provider-fields, ref-jcode-provider-profile-table]
  - section_id: providers-auth
    surface_ids: [cli]
    source_refs: [ref-jcode-provider-fields, ref-jcode-docs-providers]
  - section_id: providers-protocol
    surface_ids: [cli]
    source_refs: [ref-jcode-config-provider-types, ref-jcode-provider-fields, ref-jcode-provider-catalog]
  - section_id: providers-models-metadata
    surface_ids: [cli]
    source_refs: [ref-jcode-provider-fields, ref-jcode-provider-catalog, ref-jcode-provider-profile-table]
  - section_id: providers-forwarding
    surface_ids: [cli]
    source_refs: [ref-jcode-provider-fields, ref-jcode-provider-extra-body]
  - section_id: providers-responses
    surface_ids: [cli]
    source_refs: [ref-jcode-provider-tiers, ref-jcode-provider-extra-body, ref-jcode-provider-catalog]
  - section_id: providers-diagnostics
    surface_ids: [cli]
    source_refs: [ref-jcode-provider-doctor, ref-jcode-provider-tiers, ref-jcode-model-usage-doc, ref-jcode-docs-providers]
questions:
  - question_id: providers.entry
    answers:
      - surface_ids: [cli]
        section_id: providers-entry
        status: answered
        source_refs: [ref-jcode-docs-providers, ref-jcode-provider-fields, ref-jcode-provider-profile-table]
  - question_id: providers.auth
    answers:
      - surface_ids: [cli]
        section_id: providers-auth
        status: answered
        source_refs: [ref-jcode-provider-fields, ref-jcode-docs-providers]
  - question_id: providers.protocol
    answers:
      - surface_ids: [cli]
        section_id: providers-protocol
        status: answered
        source_refs: [ref-jcode-config-provider-types, ref-jcode-provider-fields, ref-jcode-provider-catalog]
  - question_id: providers.models
    answers:
      - surface_ids: [cli]
        section_id: providers-models-metadata
        status: answered
        source_refs: [ref-jcode-provider-fields, ref-jcode-provider-catalog, ref-jcode-provider-profile-table]
  - question_id: providers.metadata
    answers:
      - surface_ids: [cli]
        section_id: providers-models-metadata
        status: partial
        source_refs: [ref-jcode-provider-fields, ref-jcode-provider-catalog]
  - question_id: providers.forwarding
    answers:
      - surface_ids: [cli]
        section_id: providers-forwarding
        status: partial
        source_refs: [ref-jcode-provider-fields, ref-jcode-provider-extra-body]
  - question_id: providers.responses
    answers:
      - surface_ids: [cli]
        section_id: providers-responses
        status: partial
        source_refs: [ref-jcode-provider-tiers, ref-jcode-provider-extra-body]
  - question_id: providers.diagnostics
    answers:
      - surface_ids: [cli]
        section_id: providers-diagnostics
        status: answered
        source_refs: [ref-jcode-provider-doctor, ref-jcode-provider-tiers, ref-jcode-model-usage-doc]
---
本章依据固定提交 `3cfcccca63d7eb20ec082931964bf35c00a71dd2` 的 `crates/jcode-config-types/src/lib.rs`（`NamedProviderType`、`NamedProviderConfig`、`NamedProviderModelConfig`）、`crates/jcode-provider-metadata/src/catalog.rs`、`crates/jcode-provider-openrouter-runtime/src/`、`docs/PROVIDER_DOCTOR.md`、`docs/MODEL_USAGE.md`，以及官网 `https://jcode.sh/docs` 的 Providers 段。源码级结论，不映射到具体发布版本。

## 定义位置与作用域 {#providers-entry}

Provider 分两类：

1. **内置 provider / 登录流程**：`jcode login --provider claude|openai|gemini|copilot|azure|ollama|lmstudio`，走订阅 OAuth 或本地服务；`jcode auth-test --all-configured` 验证已配置项 [@ref-jcode-docs-providers]。
2. **命名 provider profile**：写在 `~/.jcode/config.toml` 的 `[providers.my-gateway]` 这类表中，由 `--provider-profile my-gateway` 选择；类型枚举是 `openai-compatible`、`anthropic-compatible`、`openrouter` [@ref-jcode-config-provider-types]。

命名 profile 的字段（全部第一方键）：

| 键 | 类型 | 作用 |
|---|---|---|
| `type` | 枚举 | 请求协议族；默认 `openai-compatible` [@ref-jcode-config-provider-types] |
| `base_url` | 字符串 | API 根地址，通常要带 `/v1`；目录请求在其后拼 `/models` [@ref-jcode-provider-catalog] |
| `api` | 可选字符串 | 额外的 API/路由标识 |
| `auth` | `bearer`/`header`/`none` | 凭据放入方式；默认 Bearer [@ref-jcode-provider-fields] |
| `auth_header` | 可选字符串 | `auth=header` 时的头名 |
| `headers` | 字符串映射 | 每个请求附带的额外头 |
| `api_key_env` | 可选字符串 | 从环境变量读取密钥 |
| `api_key` | 可选字符串 | 直接内联密钥（不推荐） |
| `env_file` | 可选字符串 | 私有 env 文件名 |
| `default_model` | 可选字符串 | 未指定模型时的默认值 |
| `requires_api_key` | 可选布尔 | 无密钥的本地服务可设 false |
| `models` | 数组 | 每个模型的 id 与能力元数据（见后节） |
| `extra_body` | JSON 对象 | 注入到每个请求体的顶层字段 |
| `provider_routing` | 布尔 | 允许 OpenRouter 风格路由特性 |
| `model_catalog` | 布尔 | 是否从 `/models` 拉取目录 |
| `allow_provider_pinning` | 布尔 | 是否允许固定 provider |

官网给出的无交互写法是 `jcode provider add my-api --base-url ... --model ... --api-key-stdin --set-default`；它把 profile 写进 `~/.jcode/config.toml`，密钥从 stdin 读入而不进 shell history [@ref-jcode-docs-providers]。该命令的 flags 与源码中的 `--api-key-env`、`--no-api-key`、`--env-file`、`--overwrite` 等一致。

除 `config.toml` 外没有项目级 provider 文件；`JCODE_HOME` 改变 `config.toml` 的位置，但 profile 仍是用户级 [@ref-jcode-config-file]。静态内置 OpenAI 兼容 profile 另有 45 个（OpenRouter、DeepSeek、Moonshot、Hugging Face、Nebius、Groq 等），由代码表提供默认 base URL 与 key 环境变量 [@ref-jcode-provider-profile-table]；它们不是用户配置文件。

## 凭据与 base URL {#providers-auth}

凭据来源按字段优先级：`api_key` 内联值、`api_key_env` 指向的环境变量、`env_file` 私有文件，以及 `requires_api_key=false` 时无需凭据 [@ref-jcode-provider-fields]。`auth` 决定如何应用：`bearer` 写 `Authorization: Bearer ...`，`header` 用 `auth_header` 指定的头名，`none` 不发送凭据 [@ref-jcode-provider-fields]。

官网把密钥文件描述为 `~/.config/jcode/*.env`，并明确建议用 `--api-key-stdin` 写入而不是把密钥放命令行 [@ref-jcode-docs-providers]。示例里只使用环境变量名或占位符：

```toml
[providers.my-gateway]
type = "openai-compatible"
base_url = "https://llm.example.com/v1"
api_key_env = "MY_GATEWAY_API_KEY"
default_model = "my-model-id"
```

把 `MY_GATEWAY_API_KEY` 放在进程环境或对应私有 env 文件即可；配置文件中不出现真实密钥。`base_url` 必须是完整 API 版本根；目录错误的报错会提示“确认 base URL 含 /v1，且 provider 支持 GET /models” [@ref-jcode-provider-catalog]。本地无认证服务用 `auth = "none"` 或 `requires_api_key = false`，官网对应写法是 `--no-api-key` 加 localhost 地址 [@ref-jcode-docs-providers]。

## 请求协议与端点 {#providers-protocol}

`type` 决定协议族，取值由 [@ref-jcode-config-provider-types] 定义：

- `openai-compatible`：OpenAI Chat Completions 风格；模型目录 `GET {base_url}/models`，失败信息里直接打印 endpoint、auth 与状态 [@ref-jcode-provider-catalog]。会话请求按 OpenAI 消息/工具结构构造；源码另支持同一 profile 走 OpenCode Go 的 Responses API 变体，但那是特定 profile 的路径，不是用户可选的独立 `type`。
- `anthropic-compatible`：Anthropic Messages 风格；字段仍复用同一 `NamedProviderConfig` [@ref-jcode-provider-fields]，但协议细节在本章引用的来源中没有完整展开。
- `openrouter`：OpenRouter 聚合器，允许 `provider_routing` 等路由字段；`extra_body` 的最后合并对所有 OpenAI 兼容路径都生效 [@ref-jcode-provider-extra-body]。

`api` 字段是额外的路由标识，源码注释把它与登录 provider 区分；本提交没有把它暴露成用户文档。内置登录 provider（Claude/OpenAI/Gemini/Copilot/Azure/Ollama/LM Studio）不走 `[providers]` 表，而由凭据存储与专用 provider 实现处理 [@ref-jcode-docs-providers]。

兼容层承担的职责：把统一的消息、工具定义和流事件转换成对应协议；命名 profile 只声明端点、认证与少量能力，不提供请求改写脚本。

## 模型 ID、别名与目录刷新 {#providers-models-metadata}

模型列表有三种来源，按可用性合并：

1. `models` 数组里的显式 `id`；每项可带能力元数据 [@ref-jcode-provider-fields]。
2. `default_model`，当目录为空时作为唯一候选。
3. 实时 `GET /models` 目录；静态内置 profile 在没有实时目录时退回内置静态模型表 [@ref-jcode-provider-profile-table]。

`model_catalog = true`（或 CLI 的 `--model-catalog`）让 profile 使用远端目录；目录结果按 base URL 与 profile 命名空间缓存，过期后后台刷新，前台继续用缓存 [@ref-jcode-provider-catalog]。`--model` 与 `/model` 可临时切换，`refresh_model_list` 运行期命令执行真实目录刷新。

能力元数据字段：

| 字段 | 表达 | 生效方式 |
|---|---|---|
| `context_window` | 整数 token | 作为该模型的上下文上限；别名 `context_limit`、`context-length`、`context-window` 也接受 [@ref-jcode-provider-fields] |
| `reasoning` | 布尔 | 显式开关该模型的 `/effort` |
| `reasoning_effort` | 字符串 | 该模型激活时的努力度，覆盖全局 `[provider].openai_reasoning_effort` |
| `input` | 字符串数组 | 声明输入模态（如 image）；provider 实现按目录与显式配置组合判断图像/视频支持 |
| `supports_reasoning_effort`（provider 级） | 布尔 | 是否接受 DeepSeek 风格顶层 `reasoning_effort`；未设时按模型名启发式 |
| `disable_reasoning_heuristics`（provider 级） | 布尔 | 关闭模型名启发式，仅保留显式能力 |

输出上限没有 per-model 字段；源码只有 provider 级环境变量（如 `JCODE_OPENROUTER_MAX_TOKENS`）与请求体默认。工具调用能力没有声明字段，实际由模型行为与目录能力决定。视觉能力可被 `input` 显式覆盖，但视频、工具、并行调用等没有完整元数据表。因此 `providers.metadata` 记为部分回答。

## 参数转发 {#providers-forwarding}

用户可写的请求参数有三条通道：

1. `headers`：每个请求附带的自定义头 [@ref-jcode-provider-fields]；
2. `extra_body`：JSON 对象，在 jcode 生成请求体后**最后**合并，键会覆盖同名的生成字段；这意味着它既能补齐后端必需的非标准参数，也能有意改写内置值 [@ref-jcode-provider-extra-body]；
3. 环境变量 `JCODE_OPENAI_EXTRA_BODY` 或私有 env 文件中的同名键，值为 JSON 对象，优先级高于 profile 的 `extra_body` [@ref-jcode-provider-extra-body]。

`extra_body` 必须是对象；非对象只记日志并忽略，非法 JSON 同样忽略，不阻断 provider 构造。venice profile 还内置了 `venice_parameters.include_venice_system_prompt=false` 的默认，用户值仍可覆盖 [@ref-jcode-provider-extra-body]。

不进入请求体的配置：`provider_routing`、`allow_provider_pinning`、`model_catalog` 等只影响路由与目录；`provider` 对象的 OpenRouter 路由字段只在该协议下生成。哪些字段纯属 UI/路由、哪些进入请求体，固定来源没有一张完整映射表，故本问题部分回答。

## 流式、工具调用、错误与重试 {#providers-responses}

`provider-doctor` 的 full 层把后端必须满足的约定拆成可检查点：非流式回复、流式回复、工具调用解析、工具执行循环、工具结果回填、真实工具冒烟。只有全部通过才记为 READY；catalog 层只验证 `/models`，offline 层完全不发网络请求 [@ref-jcode-provider-tiers]。

请求默认以流式发送；OpenAI 兼容路径要求后端返回标准 SSE 事件，`extra_body` 可覆盖生成的 `stream_options` 一类字段，这也是某些网关需要 `stream_options.include_usage` 的原因 [@ref-jcode-provider-extra-body]。工具调用按 Chat Completions 的工具结构发送，工具结果作为后续消息回填。

错误与重试：目录请求失败会带 endpoint、认证类型、HTTP 状态与响应体（响应体来自 `http_error_body`），便于区分 DNS/TLS、base URL 与密钥问题 [@ref-jcode-provider-catalog]。会话请求还有账户/模型失败转移策略，但具体重试次数、退避和“哪些错误可转移”的完整表在固定来源中未集中给出；本问题只确认了流式与工具链要求，重试规则记为缺口。

## 诊断：配置、可选模型、请求与后端可用 {#providers-diagnostics}

分层检查：

1. `jcode provider-doctor {provider} --tier offline`：不发网络请求，验证 jcode 侧目录刷新、picker、fallback 标记与模型切换路由 [@ref-jcode-provider-tiers]；
2. `--tier catalog`（默认）：用真实密钥请求 `GET /models`，抓缺失/错误密钥、死端点、模型不在目录；同时验证目录热重载与 picker 可见 [@ref-jcode-provider-tiers]；
3. `--tier full`：真实聊天、流式、工具循环，花费余额；全部通过才 READY [@ref-jcode-provider-tiers]；
4. `--json` 输出包含各检查点与 spend；退出码非零表示该层未完全通过 [@ref-jcode-provider-doctor]；
5. `jcode provider-test-coverage` 是同一流水线的持久视图，按 provider/model 显示 READY 或“N/11”与第一个阻塞点，并附下一条要运行的 doctor 命令 [@ref-jcode-provider-doctor]；
6. `jcode auth-test --all-configured` 验证认证配置，`/model` 或 `--model` 切换实际模型 [@ref-jcode-docs-providers]；
7. 路由使用计数与最近使用时间来自本地 ledger `model-usage-v1.sqlite3`；缺失 `usage` 表示未知，不是“从未使用” [@ref-jcode-model-usage-doc]。

“配置可读但模型不可选”通常是目录未刷新或静态回退；doctor 的 `picker_fallback_labeling` 与 `model_switch_route` 检查点就是为此设计。“请求已发送但后端不可用”则看 full 层具体失败在流式还是工具检查点，错误信息会区分 HTTP/流协议问题 [@ref-jcode-provider-tiers]。
