# AnthropicPrompt 提示驱动配置与 Claude 模型连接节点

## 节点核心功能 (What is it?)

**AnthropicPrompt** 驱动节点专用于在 Griptape 工作流中建立与 Anthropic 前沿大语言模型（如 Claude 系列）的安全通信连接与超参数配置。

## 典型适用场景 (When would I use it?)

在以下情况下使用该节点：

- 在自动化工作流管线中挂载并调用 Anthropic Claude 对话与推理模型；
- 为 downstream Agent 或文本生成节点定制专属的推理驱动引擎；
- 精细微调 Claude 模型的采样超参数（如 Temperature、Top-P、Top-K、最大生成长度等）。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **AnthropicPrompt** 节点。
2. 将其输出引脚连接至支持提示词驱动的消费节点（例如 Agent 智能体节点）。

### 参数输入插槽 (Parameters)

- **model**：目标 Claude 模型名称标识（例如 `"claude-3-7-sonnet-latest"` 或 `"claude-3-5-sonnet-latest"`）。
- **stream**（布尔值）：流式传输开关。设为 `true` 时即时按 Token 流式吐出响应，设为 `false` 则等待完整生成后一次性返回。
- **temperature**（浮点数）：采样发散度与创造力调控系数（值越高回答越发散多变，值越低回答越聚焦确定）。
- **max_attempts_on_fail**（整数）：遭遇网络抖动或 API 限流错误时的最大重试尝试次数。
- **use_native_tools**（布尔值）：是否启用 Anthropic 原生的模型端工具调用（Function Calling / Tool Use）协议。
- **max_tokens**（整数）：单次生成响应的最大 Token 长度上限限制。
- **top_p**（浮点数）：核采样截断概率阈值（控制输出候选词的概率多样性）。
- **top_k**（整数）：Top-K 候选词采样窗口大小（控制候选 Token 的聚焦广度）。

### 输出引脚 (Outputs)

- **prompt_model_config**：打包封装完成的 Anthropic 提示模型驱动配置工件，供 Agent 等下游算子直接挂载消费。

## 典型工作流示例 (Example)

为智能体挂载高确定性的 Claude 3.7 推理引擎：

1. 添加一个 **AnthropicPrompt** 节点至画布。
2. 将其输出连接至 Agent 节点的 `prompt_driver` 输入插槽。
3. Agent 即被注入指定的 Claude 运行环境与超参数策略。

推荐尝试的调优组合：
- 将 `model` 指定为 `"claude-3-7-sonnet-latest"`；
- 将 `temperature` 设为 `0.2`（适合严格的代码编写与事实提取），或 `0.7`（适合文学创作与头脑风暴）；
- 将 `max_tokens` 设定为 `4000` 以允许更长篇幅的深度推理。

## 关键技术特性 (Important Notes)

- **API 凭据依赖**：运行环境中必须配置有效的 Anthropic API Key（环境变量 `ANTHROPIC_API_KEY` 或通过平台设置面板填入）。
- **启动自检验证**：节点在初始化阶段会自动核验 API 密钥的格式与连通性。

## 常见问题与排查 (Common Issues)

- **缺少 API Key (Missing API Key)**：确保已在系统环境变量或应用偏好设置中正确配置了 Anthropic 密钥。
- **连接超时或鉴权失败**：检查网络代理通畅度以及当前 API Key 是否具备足够的用量额度与调用权限。
