# 在工作流中使用 (Using in Workflows) {: #using-in-workflows }

**Agent 节点**是将 AI 引入工作流的方式。与交互式对话的聊天侧边栏不同，Agent 节点作为自动化序列的一部分运行，从其他节点接收输入并将输出传递到下游。

## 关键参数 (Key parameters) {: #key-parameters }

- **provider** — 要使用的 AI 提供商（与您在[提供商 (Providers)](./providers/index.md) 中配置的提供商相匹配）
- **prompt model** — 来自该提供商的特定模型
- **rulesets** — 连接一个 Ruleset 节点或 TextInput 以塑造智能体的行为；工作流中不支持技能 (skills)
- **tools** — 赋予智能体的工具能力
- **output_schema** — 可选地将输出约束为特定的 JSON 结构

## 完整参考 (Full reference) {: #full-reference }

有关完整的参数列表、输出架构示例和常见问题，请参阅 [Agent 节点参考文档](https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/nodes/agents/Agent.md)。
