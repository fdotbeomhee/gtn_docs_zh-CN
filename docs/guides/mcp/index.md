# 让智能体连接广阔世界 (Connect Your Agent to the World)

你可以将 **MCP (Model Context Protocol，模型上下文协议)** 形象地理解为一个通用的万能翻译官，它赋予了 AI 智能体 (Agent) 与各种外部应用及云端服务深度交互的能力。借助 MCP，智能体不再局限于封闭的计算小圈子中，而是能够主动触达外部世界：调用真实工具、读取实时数据并操控各类生产级应用程序。

---

## 借助 MCP，智能体能做到什么？

通过集成 MCP，AI 智能体现在可以：

- **操作本地文件**：在你的计算机上自主读取、编写并规范归档各类文档；
- **控制专业软件**：实时精准操控 Blender、Maya 等重工业级 3D 建模工具；
- **全网检索数据**：通过 Brave 等现代化搜索引擎检索并汇总最新网络资讯；
- **协同即时通讯**：向团队的 Slack 频道发送阶段性成果并与人类同侪协作；
- **纳管外部数据库**：安全连接各类关系型与向量数据库以存取关键业务数据；
- **具备长期记忆**：在多轮跨会话之间持续追踪与沉淀关键工程信息。

---

## 为什么这项能力至关重要？

在接入 MCP 之前，AI 智能体就如同一位被锁在密闭房间里的聪慧助理，虽有一身能力却与外界物理隔绝。而 MCP 相当于亲手将整座大厦的所有大门钥匙交到了这位助手手中——它能够自由穿梭于各个工具之间，使用任何生产设施来协助你完成真实的复杂工作流。

**真实业务场景展示：**

- 向智能体下达指令：“*将我当前 Blender 场景中的所有模型按规范重命名为...*”——智能体会直接通过 MCP 协议连接 Blender 并实时执行重命名；
- 告诉它：“*检索关于最新多模态生成模型的突破*”——智能体会穿透网络实时搜索并提炼出真实可信的成果报告；
- 吩咐它：“*向合成团队汇报今天的渲染阶段进度*”——智能体会自动提炼元数据并向 Slack 指定频道推送精炼简报；
- 提出需求：“*整理我下载目录下的素材*”——智能体会自主分析文件类型并将其物理分类归档入库。

---

## 核心连接类型 (Connection Types) {: #connection-types }

智能体主要通过两种标准化途径连接到外部应用程序：

1. **[本地应用程序 (Local Apps / stdio)](./connection_types/stdio.md)** — 连接到本机上直接安装运行的软件与命令行服务。
    - **典型代表**：[Fetch](./servers/fetch.md)（抓取网页内容）、[Filesystem](./servers/filesystem.md)（本地文件系统操作）、[Time](./servers/time.md)（精准日期与日历调度）；
    - **最佳适用场景**：已在本机环境中完成部署的各类本地应用与工具。

2. **[网络服务 (Web Services / Streamable HTTP)](./connection_types/streamable_http.md)** — 连接基于现代 Web 的云端应用程序与流式微服务。
    - **典型代表**：[Exa](./servers/exa.md)（专业网页语义检索）、实时数据流源、动态事件驱动中枢；
    - **最佳适用场景**：远程微服务、SaaS 平台与流式双向通信架构。

### 其它通信机制选项

- **[Server-Sent Events (SSE)](./connection_types/sse.md)** — ⚠️ 已弃用（其核心特性现已全面平滑整合并升级至 Streamable HTTP 协议体系）；
- **[WebSocket](./connection_types/websocket.md)** — 自定义双向全双工传输协议（可由特定客户端或服务端扩展实现）。

---

## 学习路线指引

1. **[快速上手教程 (Getting Started Tutorial)](./getting_started.md)** — 以 Fetch MCP 服务器为例，手把手带领你完成首个 MCP 工具链的接入；
2. **[在智能体中集成 MCPTask (Using MCPTask with Agents)](./mcp_task_agents.md)** — 学习如何让 AI 智能体自主发现并调度这些强大的工具；
3. **[MCP 服务器交互规则 (MCP Server Rules)](./rules.md)** — 为特定 MCP 服务器配置专属的指导规则，规约智能体的行为边界；
4. **[智能体与本地离线模型 (Local Models with Agents)](./advanced_local_models.md)** — 针对绝密或高隐私数据场景，借助本地部署的 AI 模型运行智能体；
5. **[典型 MCP 服务器范例库 (Example MCP Servers)](./servers/index.md)** — 主流开源 MCP 服务器的实战部署与接入指南。

---

## 扩展学习资源

- [MCP 官方权威文档 (Official MCP Documentation)](https://modelcontextprotocol.io/docs/getting-started/intro) — 深入了解 MCP 背后的底层规范与设计哲学；
- [官方 MCP Servers 代码仓库](https://github.com/modelcontextprotocol/servers) — 探索更多由社区与官方共同维护的开箱即用型 MCP 服务器；
- [MCP 规范手册 (MCP Specification)](https://modelcontextprotocol.io/specification/2025-06-18) — 面向协议开发者与架构师的完整技术规格参考。

---

## 准备好连接你的第一个外部应用了吗？

请直接翻阅我们的 [快速上手指南 (Getting Started Guide)](./getting_started.md)——只需寥寥数分钟，即可让你的智能体第一次触碰现实世界！
