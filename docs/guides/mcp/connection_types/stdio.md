# 本地进程 (stdio) 连接 {: #local-process-stdio-connection }

**stdio** 连接类型允许 Griptape Nodes 使用标准输入/输出流与作为本地进程运行的 MCP 服务器进行通信。

## 何时使用 stdio {: #when-to-use-stdio }

- **本地应用程序**：在同一台计算机上运行 MCP 服务器
- **命令行工具**：与基于 CLI 的 MCP 服务器交互
- **开发调试**：测试和开发场景
- **简单设置**：当您希望将配置开销降至最低时

## stdio MCP 服务器示例 {: #example-stdio-mcp-servers }

以下是几个常见示例。当然，您可以设置更多类型的 MCP 服务器，这里列出的几个示例可帮助您快速上手：

- **[Fetch](../servers/fetch.md)** - 网页内容抓取与处理
- **[Filesystem](../servers/filesystem.md)** - 文件与目录操作

## 配置 {: #configuration }

### 必填字段 {: #required-fields }

| 字段      | 类型   | 说明                     | 示例                                            |
| --------- | ------ | ------------------------ | ----------------------------------------------- |
| `command` | string | 启动 MCP 服务器的命令    | `"npx"`、`"python"`、`"uvx"`                    |
| `args`    | array  | 传递给命令的参数列表     | `["-y", "@modelcontextprotocol/server-memory"]` |

### 可选字段 {: #optional-fields }

| 字段                     | 类型   | 说明         | 默认值   |
| ------------------------ | ------ | ------------ | -------- |
| `env`                    | object | 环境变量     | `{}`     |
| `cwd`                    | string | 工作目录     | 当前目录 |
| `encoding`               | string | 文本编码     | `"utf-8"` |
| `encoding_error_handler` | string | 错误处理策略 | `"strict"` |

## 配置示例 {: #example-configurations }

### Memory 服务器 (Node.js) {: #memory-server-nodejs }

```json
{
  "name": "memory",
  "transport": "stdio",
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-memory"],
  "description": "Persistent memory storage for conversations"
}
```

### Filesystem 服务器 {: #filesystem-server }

```json
{
  "name": "filesystem",
  "transport": "stdio",
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "/allowed/path"],
  "env": {
    "NODE_ENV": "production"
  },
  "cwd": "/home/user/projects"
}
```

## 设置步骤 {: #setup-steps }

### 1. 安装 MCP 服务器 {: #1-install-mcp-server }

```bash
# For Node.js servers
npm install -g @modelcontextprotocol/server-memory

# For Python servers
pip install mcp-server-git
# or
uvx mcp-server-git
```

### 2. 在 Griptape Nodes 中配置 {: #2-configure-in-griptape-nodes }

1. 打开 Griptape Nodes 设置
1. 导航至 MCP 服务器配置
1. 添加使用 stdio 传输的新服务器
1. 填写命令 (command) 和参数 (args)
1. 保存连接

### 3. 在工作流中使用 {: #3-use-in-workflow }

1. 将 MCPTask 节点添加到您的流中
1. 选择您配置好的 stdio 服务器
1. 输入您的提示词
1. 执行工作流

## 优势 {: #advantages }

- **低延迟**：直接进程间通信
- **设置简单**：所需的配置极少
- **本地控制**：完全掌控服务器进程
- **资源高效**：没有网络传输开销

## 限制 {: #limitations }

- **仅限本地**：无法连接到远程服务器
- **进程管理**：必须处理服务器生命周期
- **平台相关**：命令语法因操作系统而异
- **单一连接**：每个服务器实例仅支持一个连接

## 故障排除 {: #troubleshooting }

### 服务器无法启动 (Server Won't Start) {: #server-wont-start }

如果错误为 `[Errno 2] No such file or directory: 'npx'`（或 `'uvx'`、`'python'`），说明引擎在其 `PATH` 上找不到该命令：

- **桌面应用 (Desktop app)**：更新到 v0.27.0 或更高版本。早期版本在 macOS 和 Linux 上不会继承登录 shell 的 `PATH`，因此通过 Homebrew、nvm 或类似工具安装的命令对引擎不可见。
- **在桌面应用外部运行引擎**（终端、服务、容器）且没有登录 shell 的 `PATH`：可以在启动引擎前将该工具所在的目录加入 `PATH`，或者将 `command` 设置为其绝对路径（使用 `which npx` 查找）并在 `env` 中设置完整的 `PATH`。在 `env` 中设置 `PATH` 会*替换*继承的 `PATH` 而不是追加扩展它，因此请务必包含您的其他工具所需的每一个目录，而不仅仅是当前命令所在的目录。

如果命令已启动但服务器仍然失败，请同时检查：

- 文件权限
- 是否已安装所有依赖项
- 在终端中手动运行该命令是否能够正常工作

### 连接超时 (Connection Timeout) {: #connection-timeout }

- 检查服务器是否正在响应 stdio
- 验证编码设置
- 查看服务器错误消息
- 检查工作目录权限

### 权限错误 (Permission Errors) {: #permission-errors }

- 确保拥有适当的文件系统权限
- 检查当前用户是否有权访问所需的目录
- 验证环境变量访问权限

## 最佳实践 {: #best-practices }

1. **使用绝对路径**：仅当引擎的 `PATH` 不包含您的命令所在目录时才需要，详见上文[服务器无法启动](#server-wont-start)
1. **设置环境变量**：用于传递配置和密钥
1. **优雅地处理错误**：实现完善的错误处理
1. **监控资源占用**：留意内存泄漏或高 CPU 占用
1. **测试命令**：在写入配置前先验证服务器命令能否独立正常工作

## 后续步骤 {: #next-steps }

- [SSE 连接](./sse.md) - 基于 HTTP 的流式传输
- [Streamable HTTP](./streamable_http.md) - 支持流式传输的 HTTP
- [WebSocket 连接](./websocket.md) - 全双工通信
