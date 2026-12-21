# 直接调用模型提供商的预算控制 (Budgets for Direct Provider Calls) {: #budgets-for-direct-provider-calls }

Griptape Cloud 会对经过 Griptape 代理的每一次调用执行支出预算控制。如果某个节点直接调用模型提供商（例如使用用户自己的 OpenAI 或 Anthropic 密钥），就会绕过该代理，因此 Cloud 无法感知该调用。通过以下两个请求，这类节点也能纳入预算管理：

- `BudgetAccessRequest` 在调用**之前**发送，向 Cloud 询问本次调用是否符合当前打开项目的预算。
- `ReportUsageRequest` 在调用**之后**发送，告知 Cloud 本次调用的费用，以便计入相关预算并显示在用量审计（usage auditing）中。

引擎会自动为这两个请求补充项目、工作流、引擎和会话信息。请在这两个请求中都发送模型提供商自身的模型名称（例如 `gpt-5-nano`），以便在用量审计中将被拒绝的调用及其本应产生的支出归入同一个模型下。将节点的类名作为 `node_type` 传入。`node_id` 仅用于传递不透明标识符；切勿传入节点名称，因为节点名称由用户输入，可能包含不希望共享的信息。

## 调用前：`BudgetAccessRequest` (Before the call: `BudgetAccessRequest`) {: #before-the-call-budgetaccessrequest }

```python
from griptape_nodes.retained_mode.events.budget_events import (
    BudgetAccessRequest,
    BudgetAccessResultFailure,
)
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

check = await GriptapeNodes.ahandle_request(
    BudgetAccessRequest(
        model="gpt-5-nano",
        estimated_cost_micro_usd=40_000,
        node_type=type(self).__name__,
    )
)
if isinstance(check, BudgetAccessResultFailure):
    raise check.exception
```

- 在 `aprocess()` 中，按上方示例使用 `await GriptapeNodes.ahandle_request(...)`，以便在等待 Griptape Cloud 检查结果时引擎仍能继续运行。在同步方法 `process()` 中，请改用 `GriptapeNodes.handle_request(...)`。
- 请从 `process()` 或 `aprocess()` 内部（或它们调用的代码中）发送这两个请求。如果您自行启动了线程或线程池，由于该线程不知道节点所属的工作流，请求中将不包含工作流名称，也不会标记为该节点的工作流。在这种情况下，请改用 `self.workflow.handle_request(...)` 发送。
- **失败（Failure）**表示预算拒绝了此次调用。请勿发起调用，直接抛出 `raise check.exception`：运行将停止并显示一条指出节点名称及所有拒绝该调用的预算的消息，同时编辑器会显示 "Run blocked" 提示栏。
- **成功（Success）**表示可以继续执行。当无法连接到 Cloud 或未设置 Griptape Cloud 凭据时，`checked` 为 `False`；此时调用仍被放行。网络问题绝不应阻塞正常工作。
- `estimated_cost_micro_usd` 是可选参数。如果不提供该值，则只有剩余额度为零的预算才会拒绝调用。

## 调用后：`ReportUsageRequest` (After the call: `ReportUsageRequest`) {: #after-the-call-reportusagerequest }

上报模型提供商返回的令牌（token）数量。Griptape Cloud 会负责计算价格，因此您的节点无需维护价格表。

```python
from griptape_nodes.retained_mode.events.budget_events import ReportUsageRequest

await GriptapeNodes.ahandle_request(
    ReportUsageRequest(
        input_tokens=1_000,
        output_tokens=500,
        cache_read_tokens=900,
        provider="openai",
        model="gpt-5-nano",
        activity_type="chat_completion",
        node_type=type(self).__name__,
        correlation_id=check.correlation_id,
    )
)
```

- `input_tokens` 是提示词令牌的**总计**数量（包含缓存令牌）。`cache_read_tokens` 是其中命中缓存的份额，`cache_write_tokens` 是写入缓存的令牌数量。如果提供商未返回某项数据，可以将其省略。不同提供商报告总量的方式有所不同：

    | 提供商             | `input_tokens`                                                             | `cache_read_tokens`                   | `cache_write_tokens`                       |
    | ------------------ | -------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------ |
    | OpenAI             | `prompt_tokens`                                                            | `prompt_tokens_details.cached_tokens` | `prompt_tokens_details.cache_write_tokens` |
    | Anthropic          | `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens` | `cache_read_input_tokens`             | `cache_creation_input_tokens`              |
    | Bedrock (Converse) | `inputTokens` + `cacheReadInputTokens` + `cacheWriteInputTokens`           | `cacheReadInputTokens`                | `cacheWriteInputTokens`                    |

    Anthropic 和 Bedrock 的输入计数中不包含缓存令牌，因此如果仅传入它们的输入计数会导致少报，且当缓存计数超过输入计数时，Griptape Cloud 会拒绝该报告。

- 当调用包含音频输入时，还需发送 `input_audio_tokens`（即 `input_tokens` 中音频所占的份额，含缓存音频）以及 `cache_audio_read_tokens`（音频中命中缓存的份额）。缓存的音频同样计入 `cache_read_tokens` 中。OpenAI 将输入音频报告为 `prompt_tokens_details.audio_tokens`。对于不包含音频的调用，请省略这两个参数。

- 如果您的节点通过 pydantic-ai 运行模型，可直接将其 `RunUsage` 的计数（包括音频）原样传入：对于所有提供商，`RunUsage.input_tokens` 都已经是总计数量，且 `input_audio_tokens` 和 `cache_audio_read_tokens` 遵循相同的规则。

- 上报令牌数量时必须提供 `model`，因为 Griptape Cloud 按模型计价。请发送与预算检查时相同的提供商模型名称。

- 令牌数量按聊天补全（chat completion）计价。对于聊天调用，可以省略 `activity_type` 或将其设为 `chat_completion`。对于任何其他类型的调用，请改传 `declared_cost_micro_usd`。

- 如果您的节点知道具体费用但没有令牌数量，请改传 `declared_cost_micro_usd`（以百万分之一美元为单位）。两者只能选其一发送，切勿同时发送。

- 用量报告会在后台发送并立即返回。发送失败时会进行简短重试，若仍失败则放弃并在引擎日志中记录一行信息。

- **切勿因为用量报告而使节点失败。** 请忽略报告的返回结果。既没有令牌数量也没有声明费用（或两者兼有）的报告会直接返回失败并附带原因。Griptape Cloud 会校验所有其他内容（例如模型名称或缓存计数），被拒绝的报告会记录到日志并丢弃。无论哪种情况，节点都应继续正常执行。

- 请传入预算检查成功时返回的 `correlation_id`，以便 Cloud 将检查请求与用量报告配对。
