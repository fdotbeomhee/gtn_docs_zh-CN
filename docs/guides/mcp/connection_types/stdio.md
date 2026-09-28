# 本地进程 (stdio) 连接规范 (Local Process stdio Connection)

**stdio (标准输入输出)** 连接类型允许 Griptape Nodes 直接作为父进程，通过操作系统的原生输入输出流（Standard Input / Output Streams）与本机运行的 MCP 服务子进程进行极速管道通信。

---

## 适用场景 (When to Use stdio)

- **本地原生应用集成**：MCP 服务器与 Griptape Nodes 运行在同一台物理机器上；
- **命令行工具生态**：直接调度基于 CLI 构建的各类独立 MCP 进程工具；
- **本地开发与高频调试**：零复杂网络端口配置，便于就地查看标准输出日志；
- **轻量开箱即用**：无需配置反向代理、TLS 证书或监听外部 IP 地址。

---

## 典型 stdio MCP 服务范例

社区中存在海量的开源 stdio MCP 服务，以下是两款最常用的基础设施：

- **[Fetch](../servers/fetch.md)** — 极速抓取网页内容并转换为结构化 Markdown；
- **[Filesystem](../servers/filesystem.md)** — 本地文件系统的安全沙箱化读取、写入与目录编排。

---

## 字段配置规范参考 (Configuration)

### 必填字段 (Required Fields)

| 字段名称 | 数据类型 | 物理含义与功能说明 | 典型配置范例 |
| :--- | :--- | :--- | :--- |
| `command` | 字符串 | 启动 MCP 服务进程的系统可执行命令 | `"npx"`, `"python"`, `"uvx"` |
| `args` | 字符串数组 | 传递给启动命令的参数列表 | `["-y", "@modelcontextprotocol/server-memory"]` |

### 可选高级字段 (Optional Fields)

| 字段名称 | 数据类型 | 物理含义与功能说明 | 默认值 |
| :--- | :--- | :--- | :--- |
| `env` | 键值字典 | 注入子进程的环境变量映射表 | `{}` |
| `cwd` | 字符串 | 子进程启动时的当前工作物理目录 | 当前工程/工作空间目录 |
| `encoding` | 字符串 | 标准流通信的文本字符编码 | `"utf-8"` |
| `encoding_error_handler` | 字符串 | 遇到无法解码字节时的容错处理策略 | `"strict"` |

---

## 典型生产配置范例 (Example Configurations)

### 长期记忆服务器 (Node.js Memory Server)

```json
{
  "name": "memory",
  "transport": "stdio",
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-memory"],
  "description": "面向跨会话多轮对话的长期结构化记忆存储中枢"
}
```

### 文件系统安全服务器 (Filesystem Server)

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

---

## 部署与接入流程 (Setup Steps)

### 1. 安装目标 MCP 服务器包

根据技术栈选择现代包管理工具：

```bash
# 针对 Node.js / NPM 生态服务：
npm install -g @modelcontextprotocol/server-memory

# 针对 Python 生态服务（推荐使用 uvx 极速按需加载）：
uvx mcp-server-git
# 或传统 pip 全局安装：
pip install mcp-server-git
```

### 2. 在 Griptape Nodes 全局配置中登记

1. 打开 **Settings** → **MCP Servers**；
2. 新建服务并选择 **Local Process (stdio)** 连接类型；
3. 准确填入 `command` 与 `args` 参数；
4. 点击保存完成注册。

### 3. 在画布工作流中调度

1. 在画布中添加 **MCPTask** 节点；
2. 在下拉框中选择配置好的 stdio 服务；
3. 输入指导提示词并连接数据流；
4. 点击运行节点触发计算。

---

## 核心架构优势与局限性对比

### 架构优势 (Advantages)

- **极致低延迟 (Low Latency)**：基于操作系统的匿名管道与 IPC 原生通信，无 TCP/IP 握手与网络包封包开销；
- **配置极简 (Simple Setup)**：无需申请网络端口，杜绝防火墙拦截与端口冲突；
- **本地绝对控制 (Local Control)**：父进程可精准感知子进程的存活、退出代码与生命周期；
- **计算资源零浪费 (Resource Efficient)**：无额外的网络轮询与 HTTP 协议头部开销。

### 固有局限 (Limitations)

- **仅限本地运行 (Local Only)**：原生 stdio 无法跨物理主机直接连接远程服务器；
- **进程强依赖宿主环境 (Platform Dependent)**：不同操作系统（Windows vs macOS/Linux）的可执行文件后缀与路径规范存在差异；
- **单对单管道独占 (Single Connection)**：单个 stdio 进程实例通常与启动它的客户端保持独占管道。

---

## 常见疑难排查 (Troubleshooting)

### 服务子进程启动失败 (Server Won't Start)

- 在系统终端中直接运行该命令，排查 `npx` 或 `uvx` 是否已经正确加入操作系统的 `PATH` 环境变量中；
- 检查命令指向的可执行文件是否具备合法的系统执行权限；
- 检查环境依赖（如 Node.js 或 Python 运行时版本）是否齐备。

### 管道通信超时 (Connection Timeout)

- 检查服务端进程是否在启动后立即阻塞在等待用户键盘输入的交互提示中；
- 确认字符编码设置（如中文环境下是否存在非 UTF-8 乱码导致管道解析阻塞）；
- 检查子进程的 `stderr` 输出流，排查是否有底层依赖崩溃报错。

### 权限被拒绝 (Permission Errors)

- 确保当前运行 Griptape Nodes 的操作系统用户对 `cwd` 目录与目标访问目录具备真实的物理读写权限；
- Windows 用户应注意路径中的正反斜杠转义规范。

---

## 生产级最佳实践 (Best Practices)

1. **采用规范绝对路径**：对于非全局 PATH 中的工具和工作目录，尽量声明清晰的绝对路径；
2. **环境隔离与凭证注入**：通过 `env` 字段显式注入子进程专属的环境变量，避免依赖脏污染全局环境；
3. **前置离线验证**：在将命令填入 JSON 配置前，务必先在宿主机原生终端中手动执行一次以验证输出；
4. **资源监控防泄漏**：关注长时间运行的本地子进程，防止第三方脚本存在显存或内存持续泄漏。

---

## 推荐延伸阅读

- **[Streamable HTTP 连接规范](./streamable_http.md)** — 现代基于 HTTP 的流式双向服务规范；
- **[SSE 连接规范](./sse.md)** — 基于传统 HTTP Server-Sent Events 的流式传输；
- **[WebSocket 连接规范](./websocket.md)** — 跨主机全双工双向交互规范。
