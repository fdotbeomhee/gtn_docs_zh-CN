# 智能体 (Agent) {: #agent }

智能体 (Agent) 是一个内置的 AI 助手，可以直接访问您的工作流。您可以通过日常对话向它提问、让它构建节点、运行工作流或检查画布上的内容。

<!-- TODO(#5095): screenshot of the full sidebar showing the chat tab active, the model dropdown, and a sample conversation -->

## 打开侧边栏 (Open the sidebar) {: #open-the-sidebar }

侧边栏位于 Griptape Nodes 画布的右侧。点击**聊天气泡**标签页（Sidebar Panels 标题栏中的第一个图标）即可将其打开。

<!-- TODO(#5095): screenshot highlighting the Sidebar Panels tabs, with the chat tab indicated -->

## 选择模型 (Choose a model) {: #choose-a-model }

在聊天面板顶部，点击 **Model** 下拉菜单以查看按提供商分组的所有可用模型：

<!-- TODO(#5095): screenshot of the model dropdown open, showing Griptape Cloud models at top and an Ollama section below -->

- 顶部组包含 **Griptape Cloud** 模型（Claude、GPT、Gemini、DeepSeek、Llama 等）——默认可用，无需任何配置
- 您配置的任何其他提供商都会在下方作为带有各自标签的分组显示
- 使用 **Search models...** 按名称筛选模型
- 点击底部的 **Manage providers...** 可打开[模型提供商 (Providers)](./providers/index.md)

## 发送消息 (Send a message) {: #send-a-message }

在底部的 **Write a message...** 输入框中输入内容，然后按 **Enter** 或点击发送按钮。您也可以使用回形针图标附加文件。

智能体会实时流式传输其回复。当它执行操作（例如读取画布或运行工作流）时，您会看到该步骤内联显示在对话中，从而随时掌握它正在执行的操作。

<!-- TODO(#5095): screenshot of an in-progress response with a tool call visible -->

例如，您可以让它：

- **“What nodes are in my workflow?”**（我的工作流中有哪些节点？） — 它会读取画布并告诉您上面有什么
- **“Add a Text Input node and connect it to the Agent”**（添加一个 Text Input 节点并将其连接到 Agent） — 它会为您创建节点并完成连线
- **“Run my workflow and tell me what the output was”**（运行我的工作流并告诉我输出结果是什么） — 它会先征求您的[批准 (approval)](./approvals.md)，然后运行工作流并汇报结果
- **“Change the prompt on my Agent node to...”**（将我的 Agent 节点上的提示词更改为……） — 它会直接更新节点参数
- **“Explain what this workflow does”**（解释一下这个工作流是做什么的） — 它会读取您的工作流结构并给出通俗易懂的总结

!!! tip "智能体是如何控制我的工作流的？"

    Griptape Nodes 随引擎一起运行了一个内置的 **MCP 服务器**。MCP（模型上下文协议，Model Context Protocol）是一项开放标准，允许 AI 模型调用工具——在这里是指用于读取画布、创建节点、运行工作流等操作的工具。智能体会研究并自动连接到该服务器，无需您进行任何配置。

## 当预算中止回复时 (When a budget stops a reply) {: #when-a-budget-stops-a-reply }

如果您的组织在 Griptape Cloud 上设置了支出预算，且某次回复会超出该预算，智能体就会停止并在对话线程中显示以下提示来代替回答：

> Budget stopped this reply. It was blocked by the budget "Marketing Q3".
> Contact your Griptape administrator.

智能体的回复以及它生成的图像都会计入当前打开项目的预算，以及整个组织的预算。

该消息会列出阻止此次回复的每一个预算名称。请将这些名称告知您的 Griptape 管理员，管理员可以在管理仪表板 (Admin Dashboard) 的[支出与预算 (Spend & Budgets)](../../enterprise/admin_dashboard.md#spend-budgets) 页面中提高额度或解除冻结。预算中止工作流运行时的显示方式有所不同——请参阅[当预算中止运行时 (When a budget stops a run)](../editor/running_workflows.md#when-a-budget-stops-a-run)。

## 后续步骤 (What's next) {: #whats-next }

- [对话线程 (Threads)](./threads.md) — 对话是如何保存的以及在哪里查找它们
- [审批确认 (Approvals)](./approvals.md) — 让智能体在运行工作流、生成图像或使用您的 MCP 工具前先征求同意
- [个性化设置 (Personalization)](./personalization.md) — 自定义智能体的语气和上下文背景
- [技能 (Skills)](./skills.md) — 为智能体提供额外的领域知识
- [外部工具 (MCP Servers)](./mcp_servers.md) — 为智能体连接文件访问、网页搜索和其他外部工具
- [模型提供商 (Providers)](./providers/index.md) — 添加 Ollama、LM Studio 或自定义端点
- [在工作流中使用 (Using in Workflows)](./using_in_workflows.md) — 用于自动化流程的 Agent 节点
