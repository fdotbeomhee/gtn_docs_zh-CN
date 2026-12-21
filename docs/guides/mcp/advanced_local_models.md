# 在智能体中使用本地模型 (Local Models with Agents) {: #local-models-with-agents }

!!! tip "想在聊天侧边栏或 Agent 节点中直接使用本地模型？"

    如果您想将 Ollama 或 LM Studio 直接作为**聊天侧边栏**或 **Agent 节点**的 AI 提供商，请参阅 [AI 提供商 (AI Providers)](../agent/providers/index.md)。对于大多数用例而言，那是更简单的路径。

    本教程介绍的是另一种模式：在工作流内部**通过 MCP 服务器路由本地模型**，使模型能够访问本地文件和工具，同时将所有数据保留在您的本地计算机上。

本进阶教程演示如何将**本地 AI 模型**与 MCP 服务器结合使用，以便在不将数据发送到外部服务的情况下处理敏感数据。这非常适合处理内部文档、私密文件或您希望完全保留在本地计算机上的任何数据。

## 为什么结合使用本地模型与 MCP？ {: #why-use-local-models-with-mcp }

### 安全优势 {: #security-benefits }

- **数据绝不离开您的计算机** - 所有内容均保留在本地
- **零 API 费用** - 在您自己的硬件上运行模型
- **完全隐私保护** - 非常适合处理敏感文档
- **离线运行能力** - 无需互联网连接即可工作

### 理想应用场景 {: #perfect-use-cases }

- **内部文档** - 公司文件、合同、敏感报告
- **个人数据** - 私人笔记、密码、个人信息
- **专有代码** - 您不想对外共享的源代码
- **本地文件管理** - 整理计算机上的文件

## 我们将构建什么 {: #what-were-building }

我们将创建一个执行以下操作的工作流：

1. **设置 [Filesystem MCP](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/README.md) 服务器**以访问本地文件
1. **使用 Ollama 运行本地模型** (`qwen3:1.7b`) 进行 AI 处理
1. 通过读取一个“机密”文件**演示安全的文件访问**
1. **展示敏感数据如何在整个处理过程中始终保留在本地**

## 前置条件 {: #prerequisites }

- 您已了解基本的 MCP 概念（参阅[快速入门](./getting_started.md)）
- 拥有一台 Mac、Windows 或 Linux 计算机
- 熟悉基本的文件操作

## 步骤 1：安装 Ollama {: #step-1-install-ollama }

### 下载并安装 Ollama {: #download-and-install-ollama }

1. **访问 [ollama.org](https://ollama.org)**
1. **下载适用于您操作系统的 Ollama**
1. 按照安装说明**安装 Ollama**
1. 打开终端并运行以下命令以**验证安装**：
    ```bash
    ollama --version
    ```

### 下载 Qwen3 模型 {: #download-the-qwen3-model }

1. **打开终端**并运行：
    ```bash
    ollama pull qwen3:1.7b
    ```
1. **等待下载完成** - 根据您的网络速度，这可能需要几分钟时间
1. **验证模型**是否可用：
    ```bash
    ollama list
    ```

> **为什么选择 Qwen3:1.7b？** 该模型体积足够小，可以在大多数计算机上流畅运行，同时仍然支持 MCP 集成所必需的工具调用 (tool use) 能力。

## 步骤 2：设置 Filesystem MCP 服务器 {: #step-2-set-up-filesystem-mcp-server }

[Filesystem MCP 服务器](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/README.md)提供对本地文件系统的安全访问，允许 AI 智能体读取、写入和管理文件及目录。该服务器非常适合本地数据处理，因为它只能访问您显式允许的目录，从而确保您的敏感文件受到保护。该服务器支持常见的文件操作，如列出目录、读取文件、创建新文件以及整理本地存储——同时将所有操作完全保留在您的本地计算机上。

有关 Filesystem 服务器的功能和配置选项的详细信息，请参阅我们的 [Filesystem 服务器文档](./servers/filesystem.md)。

### 创建 MCP 服务器配置 {: #create-the-mcp-server-configuration }

1. **打开 Griptape Nodes** 并前往 **Settings** → **MCP Servers**
1. **点击 + New MCP Server**
1. **配置服务器**：
    - **Server Name/ID**：`filesystem`
    - **Connection Type**：`Local Process (stdio)`
    - **Configuration JSON**：

```json
{
  "transport": "stdio",
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "/Users/<username>/Desktop",
    "/Users/<username>/Downloads"
  ],
  "env": {},
  "cwd": null,
  "encoding": "utf-8",
  "encoding_error_handler": "strict"
}
```

> **重要提示**：请将 `/Users/<username>/Desktop` 和 `/Users/<username>/Downloads` 替换为您实际的桌面和下载文件夹路径。Filesystem 服务器只能访问您显式允许的目录。

如果服务器启动失败并报错 `[Errno 2] No such file or directory: 'npx'`，请参阅[服务器无法启动 (Server Won't Start)](./connection_types/stdio.md#server-wont-start)。

1. **点击 Create Server**

### 测试文件系统访问 {: #test-the-filesystem-access }

1. 在桌面上**创建一个测试文件**，命名为 `secret.txt`
1. **向文件中添加一些内容**：
    ```
    The password is: CAPYBARA
    ```
1. **保存文件**

## 步骤 3：构建本地 AI 工作流 {: #step-3-build-the-local-ai-workflow }

### 创建 Ollama Prompt 配置 {: #create-the-ollama-prompt-configuration }

1. **将一个 Ollama Prompt 节点拖入**您的工作流
1. **配置模型参数**：
    - **Model**：`qwen3:1.7b`
    - **Temperature**：`0.1`（以获得稳定的结果）
    - **Max Tokens**：`-1`（无限制）
    - **Stream**：`True`
    - **Use Native Tools**：`True`（MCP 必需）

### 创建 Agent 节点 {: #create-the-agent }

1. **将一个 Agent 节点拖入**您的工作流
1. **将 Ollama Prompt 的 `prompt_model_config` 输出连接**到 Agent 的 `prompt_model_config` 输入
1. **配置 Agent**：
    - **Prompt**：暂时留空
    - **Additional Context**：暂时留空

### 创建 MCP Task 节点 {: #create-the-mcp-task }

1. **将一个 MCPTask 节点拖入**您的工作流
1. **将 Agent 的 `agent` 输出连接**到 MCPTask 的 `agent` 输入
1. **配置 MCPTask**：
    - **MCP Server Name**：`filesystem`
    - **Prompt**：`"what's the password in secret.txt? it's in the desktop folder"`

## 步骤 4：运行安全工作流 {: #step-4-run-the-secure-workflow }

### 执行工作流 {: #execute-the-workflow }

1. 首先**运行 Ollama Prompt 节点**以初始化模型
1. **运行 Agent 节点**以创建具有本地模型访问能力的智能体
1. **运行 MCPTask 节点**以执行文件访问

### 预期结果 {: #expected-results }

MCPTask 应返回类似以下的内容：

```
<think>
Okay, the user asked for the password in secret.txt. After checking the allowed directories and listing the contents, the secret.txt file was found. Reading the file revealed the password "CAPYBARA". Since the user requested the password, the assistant needs to provide it. The previous steps were successful, so the final answer is the password.
</think>

The password in secret.txt is **CAPYBARA**.
```

## 为什么这种方案是安全的 {: #why-this-is-secure }

### 数据流分析 {: #data-flow-analysis }

```mermaid
graph LR
    A[Local Files] --> B[Filesystem MCP Server]
    B --> C[Local Ollama Model]
    C --> D[Your Computer Only]
    
    subgraph Security ["Everything Stays Local"]
        A
        B
        C
        D
    end
```

### 已验证的安全优势 {: #security-benefits-demonstrated }

1. **无外部 API 调用** - AI 模型直接运行在您的本地计算机上
1. **无外部数据传输** - 文件在本地读取、在本地处理
1. **无云端存储** - 没有任何内容被发送到外部服务器
1. **完全可控** - 您精确控制 AI 可以访问哪些目录和文件

## 高级配置选项 {: #advanced-configuration-options }

### 模型选择 {: #model-selection }

根据您的需求选择合适的模型：

| 模型         | 体积 | 速度 | 能力         | 最适合的场景 |
| ------------ | ---- | ---- | ------------ | ------------ |
| `qwen3:1.7b` | 小型 | 快   | 基础工具调用 | 简单任务     |
| `qwen3:4b`   | 中型 | 中等 | 更强的推理   | 复杂分析     |
| `llama4`     | 大型 | 较慢 | 高级推理能力 | 复杂工作流   |

### 文件系统安全 {: #filesystem-security }

将 Filesystem 服务器配置为仅访问特定目录：

```json
{
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "/Users/<username>/Documents/Work",
    "/Users/<username>/Documents/Projects"
  ]
}
```

### 性能优化 {: #performance-optimization }

- **分配充足的内存**（运行较大模型建议 8GB 以上）
- 运行大型模型时**关闭其他应用程序**
- **使用较小的模型**以获得更快的响应速度

## 故障排除 {: #troubleshooting }

### 常见问题 {: #common-issues }

#### 找不到模型 (Model Not Found) {: #model-not-found }

```bash
# Check available models
ollama list

# Pull the model if missing
ollama pull qwen3:1.7b
```

#### 文件系统访问被拒绝 (Filesystem Access Denied) {: #filesystem-access-denied }

- 检查 MCP 服务器配置中的目录路径是否正确
- 确认这些目录存在且可访问
- 确保您拥有这些目录的读取权限

#### 模型性能问题 (Model Performance Issues) {: #model-performance-issues }

- 尝试使用像 `qwen3:1.7b` 这样较小的模型
- 关闭其他应用程序以释放内存
- 检查系统资源占用情况（CPU、内存使用率）

#### 工具调用不起作用 (Tool Use Not Working) {: #tool-use-not-working }

- 确保在 Ollama Prompt 中将 `use_native_tools` 设置为 `True`
- 确认所选模型支持工具调用（Qwen3 模型均支持）
- 检查 MCP 服务器是否已正确配置

## 后续步骤 {: #next-steps }

掌握了如何将本地模型与 MCP 服务器结合使用后，您可以进一步探索：

- **[示例 MCP 服务器](./servers/index.md)** - 设置其他服务器以获得更多外部工具能力
- **[连接类型](./index.md#connection-types)** - 探索连接外部系统的不同方式
