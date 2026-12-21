# MCP 快速入门：Fetch 服务器教程 (Getting Started with MCP: Fetch Server Tutorial) {: #getting-started-with-mcp-fetch-server-tutorial }

本教程将引导您使用 **[Fetch MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)** 设置您的第一个 MCP 服务器——这是一个简单易用的网页内容抓取工具，非常适合初学者。

## 我们将构建什么 (What We're Going to Build) {: #what-were-going-to-build }

我们将设置 [Fetch MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)，它提供网页内容抓取功能。该服务器使您的 AI 智能体能够检索和处理网页内容，并将 HTML 转换为 Markdown 以便于阅读和分析。

**为什么选择 Fetch？**

- **易于设置** - 使用 `uvx` 自动安装
- **无复杂依赖项** - 只需互联网连接即可
- **立竿见影** - 配置完成后可以立即测试
- **实际用途广泛** - 非常适合资料调研和内容分析

## MCP 在 Griptape Nodes 中的工作原理 (How MCP Works in Griptape Nodes) {: #how-mcp-works-in-griptape-nodes }

```mermaid
graph LR
    A[Agent] --> B[MCPTask Node]
    B --> C[MCP Server]
    C --> D[External System/Tool]
    D --> E[Results/Data]
    E --> C
    C --> B
    B --> A
```

MCPTask 节点充当 Griptape Nodes 工作流与外部 MCP 服务器之间的桥梁，使您的 AI 智能体能够与外部系统无缝交互。

## 分步教程 (Step-by-Step Tutorial) {: #step-by-step-tutorial }

### 步骤 1：打开 MCP 服务器设置 {: #step-1-open-mcp-server-settings }

1. 打开 Griptape Nodes

1. 前往 **Settings** → **MCP Servers**

    ![MCP Server menu](images/mcp_server.png)

1. 如果这是您第一次打开 MCP 服务器设置，列表中将还没有任何已配置的 MCP 服务器。

    ![Blank MCP Server Settings](images/mcp_server_blank.png)

### 步骤 2：创建 MCP 服务器 {: #step-2-creating-an-mcp-server }

若要创建新的 MCP 服务器，您需要配置相应的 MCP 服务器设置。

1. 点击 **+ New MCP Server**

    ![New MCP Server](images/blank_mcp_server.png)

1. 将 **Server Name/ID** 设置为 `fetch`

1. 如果尚未设置，请将 **Connection Type** 设置为 `Local Process (stdio)`。

1. 查看 **Configuration (JSON)**。它看起来类似于：

    ```json
    {
        "transport": "stdio",
        "command": "",
        "args": [],
        "env": {},
        "encoding": "utf-8",
        "encoding_error_handler": "strict"
    }
    ```

    这就是您需要填写的信息，用于告知*客户端*（Griptape Nodes）如何连接到*服务器*。

    大多数 MCP 服务器文档都会提供如何针对 Claude 或 VS Code 进行配置的说明。Fetch 服务器也不例外，我们将把它的说明适配到我们的配置中。

1. 访问 [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) MCP 服务器的 GitHub 页面

1. 向下滚动直到看到 [Configuration](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch#configuration) 部分

1. 在 **Configure for Claude.app** 部分中，您会看到“Using `uvx`”。展开它并查看其中的说明：

    ```json
    {
        "mcpServers": {
            "fetch": {
            "command": "uvx",
            "args": ["mcp-server-fetch"]
            }
        }
    }
    ```

    我们关注的部分是 `command` 和 `args`。这就是我们要在服务器配置中填入的内容。

1. 将 **Configuration (JSON)** 修改为如下内容：

    ```json
    {
        "transport": "stdio",
        "command": "uvx",
        "args": ["mcp-server-fetch"],
        "env": {},
        "encoding": "utf-8",
        "encoding_error_handler": "strict"
    }
    ```

    可以看到，我们只是修改了 **command** 和 **args** 设置，使其与文档中的说明保持一致。

    如果服务器启动失败并报错 `[Errno 2] No such file or directory: 'uvx'`，请参阅[服务器无法启动 (Server Won't Start)](./connection_types/stdio.md#server-wont-start)。

    **可选：添加自定义规则 (Custom Rules)**

    您可以选择在 **Rules** 文本区域中添加自定义规则，为 AI 智能体在使用此 MCP 服务器时提供指令。当智能体使用来自该服务器的工具时，这些规则会自动应用。

    例如，您可以输入：

    ```
    Always validate URLs before fetching. Return errors in JSON format if a fetch fails.
    ```

    规则有助于引导智能体在与该特定 MCP 服务器交互时的行为，确保使用方式一致且恰当。

1. 点击 **Create Server**

    ![Fetch Server Created](images/fetch_server_created.png)

### 步骤 3：管理您的服务器 {: #step-3-manage-your-server }

创建完成后，您可以在列表中看到您的服务器。您可以：

- 使用开关按钮**启用/禁用 (Enable/Disable)** 服务器
- 点击 Edit 按钮**编辑 (Edit)** 服务器（您可以在此处添加或修改规则）
- 使用删除按钮**删除 (Delete)** 服务器

完成后关闭设置窗口。

### 步骤 4：创建 MCP Task {: #step-4-create-an-mcp-task }

1. 在工作流编辑器中，从 **Agent** 类别拖出一个 **MCP Task** 节点

    ![MCP Server Task dragged to workflow editor](images/mcp_task.gif)

1. 在 MCP Task 节点中，从 **mcp_server_name** 下拉菜单中选择 `fetch`

    ![MCP Server Options](images/mcp_server_options.png)

1. 如果未显示该服务器，请点击**重新加载按钮 (reload button)** 刷新列表

### 步骤 5：测试您的设置 {: #step-5-test-your-setup }

在提示词字段中，针对互联网上的某个网页内容提问。例如：

```
Explain MCP: https://www.anthropic.com/news/model-context-protocol
```

![Explain MCP Prompt](images/explain_mcp_prompt.png)

然后点击节点上的 **Run** 按钮。

### 步骤 6：查看结果 {: #step-6-see-the-results }

节点将执行并返回类似以下的结果：

![Results](images/mcp_results.png)

## 后续步骤：串联多个任务 (Next Steps: Chaining Tasks) {: #next-steps-chaining-tasks }

现在您已经拥有了一个正常工作的 MCP 服务器，您可以：

### 串联多个任务 (Chain Multiple Tasks) {: #chain-multiple-tasks }

- 将另一个 **MCP Task** 节点连接到第一个节点之后
- 第二个任务可以询问更多信息，并在需要时继续使用该 MCP 服务器
- 如果需要，您也可以在每个任务中使用不同的 MCP 服务器

![Multiple Tasks](images/mcp_chained_task.png)

请注意，在第二个任务中，我们向智能体询问了有关官方 MCP 网站的信息，但并没有*显式*提及具体的 URL。这是因为在上一次回复中，MCP 服务器已经返回了该链接。智能体记住了对话历史，并能够在此基础上继续深入。

## 接下来做什么？ (What's Next?) {: #whats-next }

成功设置好第一个 MCP 服务器后，您可以进一步探索：

- **[将 MCPTask 与智能体结合使用](./mcp_task_agents.md)** - 高级集成模式
- **[示例 MCP 服务器](./servers/index.md)** - 其他实用服务器的设置指南
- **[连接类型](./index.md#connection-types)** - 了解连接外部应用程序的不同方式
