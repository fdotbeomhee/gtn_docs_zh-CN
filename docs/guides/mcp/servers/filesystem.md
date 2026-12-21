# Filesystem MCP 服务器 (Filesystem MCP Server) {: #filesystem-mcp-server }

**[Filesystem MCP 服务器](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/README.md)**使 AI 智能体能够在您的本地计算机上执行文件和目录操作。它提供对特定目录的安全、受控访问，用于完成文件管理、内容整理和数据处理任务。

## 安装 (Installation) {: #installation }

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
        "/path/to/allowed/directory"],
    "env": {},
    "encoding": "utf-8",
    "encoding_error_handler": "strict"
    }
    ```

    如果服务器启动失败并报错 `[Errno 2] No such file or directory: 'npx'`，请参阅[服务器无法启动 (Server Won't Start)](../connection_types/stdio.md#server-wont-start)。

1. **点击 Create Server**

## 可用工具 (Available Tools) {: #available-tools }

- **`read_file`** - 读取文件内容
- **`write_file`** - 将内容写入文件
- **`list_directory`** - 列出目录内容
- **`create_directory`** - 创建新目录
- **`search_files`** - 按名称或模式查找文件
- **`move_file`** - 移动或重命名文件
- **`delete_file`** - 删除文件

## 配置选项 (Configuration Options) {: #configuration-options }

若要允许访问多个目录，请将它们作为单独的参数依次添加到数组中：

```json
{
  "transport": "stdio",
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "/Users/username/Desktop",
    "/Users/username/Downloads",
    "/Users/username/Documents"
  ],
  "env": {},
  "encoding": "utf-8",
  "encoding_error_handler": "strict"
}
```

## 参考资源 (Resources) {: #resources }

- [Filesystem MCP Server](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/README.md) - 官方仓库与文档
- [Node.js File System API](https://nodejs.org/api/fs.html) - 文件操作参考文档
