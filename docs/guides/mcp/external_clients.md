# 将外部 MCP 客户端连接至 Griptape Nodes

Griptape Nodes 内置启动了专属的原生 MCP 服务端，使得各类外部智能体宿主（Claude Desktop、Claude Code、Cursor、VS Code 等）能够直接程序化反向驱动引擎主核。本篇文档与本章节其他页面逻辑互为逆向：其他页面主要介绍 Griptape Nodes 如何作为客户端消费外部 MCP 服务，而本页重点阐述**如何将 Griptape Nodes 本身作为服务端暴露给外部 AI 工具调用**。

---

## 服务监听地址 (URL) {: #url }

引擎在默认配置下会监听以下地址：

```text
http://localhost:8125/mcp/
```

其通信传输协议为 **Streamable HTTP**。强烈建议保留末尾的正斜杠 `/`；对于会自动剥离末尾斜杠的客户端，服务端也会在 `/mcp` 处响应。

---

## 令牌 (Token) {: #token }

Griptape Nodes 仅接受来自你已配置应用的连接。每个请求都必须携带通过 `Authorization` 标头发送的令牌：

```text
Authorization: Bearer <token>
```

同一个令牌不仅适用于 MCP，也允许连接到引擎的其他直接传输层 `websocket_direct` 和 `http_direct`——请参阅[凭据](../transports.md#credentials)。

最简单的设置方式是在编辑器中操作：打开 **Settings > MCP Servers**，在 **Connect Other Apps** 下复制引擎创建的令牌（**Generate Token** 仅在尚未生成令牌时显示）。同一区域会显示地址和令牌，点击 **Copy Config** 按钮即可复制适用于 Claude Code、Cursor、VS Code 或 Claude Desktop 的现成配置。新令牌会立即生效，无需重启引擎。

该令牌会保存为 `GTN_ENGINE_ACCESS_TOKEN` 密钥（Secret）。你也可以自行将其设置为环境变量或在 **Secrets** 设置页面中配置；环境变量优先于保存的密钥，且编辑器无法修改环境变量的值。任何足够长的随机字符串均可使用，例如 `openssl rand -hex 32` 的输出。请妥善保管该令牌：任何持有该令牌的程序都可以控制引擎。

当由 Griptape Nodes Desktop 运行此引擎时，Desktop 会自行设置令牌：Connect Other Apps 会以只读方式显示该令牌，并在 Desktop 自身的窗口中链接到 Desktop 的 [Settings > Engine Access Token](../desktop/app_settings.md#engine-access-token)。在该处点击 **Regenerate** 会重启引擎——正在其上运行的任何工作流都会停止，且仍在沿用旧令牌的任何应用必须换用新令牌后才能重新连接。

如果未设置令牌，引擎会在首次启动时创建一个令牌并将其保存为 `GTN_ENGINE_ACCESS_TOKEN` 密钥，因此 Connect Other Apps 始终有令牌可供显示——除非设置了 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`（此时不会创建令牌）。编辑器自带的聊天智能体也使用同一个令牌。未携带正确令牌的请求会收到 `401 Unauthorized`。网页同样无法连接：服务端不发送 CORS 标头，因此浏览器不会允许网页读取其响应，并且除非请求来自 Griptape Nodes 编辑器或列在 `transport_allowed_origins` 中的源（origin），否则服务端会直接拒绝浏览器的请求。

对于无法发送标头的客户端，请设置 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`。设置后，MCP 和其他直接传输层将接受通过本地回环（loopback，包括通过本地代理或隧道；对于 MCP，仅限 `Host` 为 `localhost` 或回环地址的请求）到达引擎的无令牌请求；通过任何其他方式到达的请求仍然需要令牌。开启此项后，你机器上的任何程序都可以控制引擎，因此请仅在完全信任本机运行的所有程序时使用。

---

## 节点库工具 (Library tools) {: #library-tools }

部分节点库提供其专属的 MCP 工具（请参阅 [`get_mcp_tools`](../../development/custom_nodes/advanced_libraries.md#get_mcp_tools)）。这些工具不会在上方的主地址中提供。编辑器的聊天智能体会直接自动加载它们，无需任何额外设置（请参阅[节点库工具](../agent/mcp_servers.md#library-tools)）。

若要使用某个节点库的工具，请将其地址作为单独的服务器添加到你的客户端中。该地址以节点库的小写名称结尾，其中的空格和标点符号替换为下划线。例如，对于名为 "Acme Render Tools" 的节点库：

```text
http://localhost:8125/mcp/libraries/acme_render_tools/
```

或者，若要从同一个服务器同时获取引擎工具和多个节点库的工具，请将这些节点库附加到主地址后，并以逗号分隔。例如，对于 "Acme Render Tools" 和 "Paint & Composite Tools"：

```text
http://localhost:8125/mcp/?libraries=acme_render_tools,paint_composite_tools
```

---

## 环境变量覆盖与参数定制 (Overrides) {: #overrides }

服务端由以下环境变量控制：

| 环境变量名称 | 默认值 | 详细功能说明与适用场景 |
| :--- | :--- | :--- |
| `GTN_MCP_SERVER_HOST` | `localhost` | 绑定的 IPv4 网络接口。显式指定请使用 `127.0.0.1`；开放给局域网 (LAN) 请使用 `0.0.0.0`。 |
| `GTN_MCP_SERVER_PORT` | `8125` | TCP 端口号。计算机上的每个引擎都需要各自独立的端口。 |
| `GTN_ENGINE_ACCESS_TOKEN` | 首次启动时创建 | 客户端发送至此服务器、`websocket_direct` 和 `http_direct` 的令牌。请参阅[令牌 (Token)](#token)。 |
| `GTN_REQUIRE_ENGINE_ACCESS_TOKEN` | `true` | 设为 `false` 时，在此服务器及其他直接传输层上接受通过回环 (loopback) 到达的无令牌请求。 |

除 `GTN_ENGINE_ACCESS_TOKEN` 和 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN` 外，引擎会在启动时（加载 `.env` 文件之前）读取所有变量，因此请在启动引擎的环境中设置它们；在 `.env` 文件或 Secrets 页面中配置这些变量不会生效。上述两个令牌相关变量则也可以来自 `.env` 文件或 Secrets 页面。修改 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN` 后请重启引擎。

引擎会严格在此地址上监听。如果端口已被占用（通常是由另一个引擎占用），引擎会在启动时停止并提示 "Address In Use" 消息。若要在同一台计算机上运行多个引擎，请为每个引擎分配各自的端口（例如 `GTN_MCP_SERVER_PORT=8135`），并将该引擎的 MCP 客户端指向对应端口。

!!! warning "出厂默认仅限本地环回访问 (Local-only by default)"

    引擎默认绑定至 `localhost`，这意味着只有同一台机器上的进程可以访问它。服务端会拒绝来自 Griptape Nodes 编辑器及 `transport_allowed_origins` 所列源（origins）以外页面的浏览器请求，从而阻止网页通过 DNS 重绑定（DNS rebinding）或其他方式访问引擎。当绑定至 `0.0.0.0` 或其他网络接口时，令牌是唯一的保护机制，且它会通过纯文本 HTTP 未加密传输。请仅在你信任的网络上暴露此端口。

---

## 常见客户端集成配置 (Client configuration) {: #client-configuration }

### 1. Claude Code {: #claude-code }
在 `~/.claude.json` 配置文件中添加如下条目（或通过系统终端运行 `claude mcp add`）：

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

### 2. Cursor {: #cursor }
创建全局访问配置 `~/.cursor/mcp.json`，或在具体项目根目录下创建专属 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

### 3. VS Code {: #vs-code }
在当前工作区根目录下创建 `.vscode/mcp.json`，或通过命令面板执行 **MCP: Open User Configuration**：

```json
{
  "servers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

*注意：VS Code 规范采用 `servers`（而非 `mcpServers`），且协议类型字段指定为 `"type": "http"`。*

### 在配置中指定工作流 (Name a workflow in the configuration) {: #name-a-workflow-in-the-configuration }

若要将客户端指向某个特定工作流，请将其 ID 作为 `X-Griptape-Workflow-Id` 标头添加。请参阅[选择工作流](#choose-the-workflow)。在 Claude Code 中配置如下：

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>", "X-Griptape-Workflow-Id": "<workflow id>" }
    }
  }
}
```

Cursor 和 VS Code 同样在 `url` 旁使用相同的 `headers` 对象。

### 4. Claude Desktop {: #claude-desktop }
Claude Desktop 的 `claude_desktop_config.json` 仅支持 `stdio` 服务器，且应用内的 **Settings → Connectors → Add custom connector** 无法发送令牌。请在配置文件中改用 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) 包装该 URL：

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:8125/mcp/", "--header", "Authorization:${GTN_AUTH_HEADER}"],
      "env": { "GTN_AUTH_HEADER": "Bearer <token>" }
    }
  }
}
```

标头值放在 `env` 中，以保持 `args` 内不含空格，因为在 Windows 上 `npx` 不会保留参数内部的空格。

---

## 验证连接连通性 (Verifying the connection) {: #verifying-the-connection }

验证通信最简明且无交互干扰的手段是使用官方的 [MCP Inspector](https://github.com/modelcontextprotocol/inspector) 命令行工具。由于引擎采用 Streamable HTTP 协议，请显式附带 `--transport http` 参数：

```bash
npx -y @modelcontextprotocol/inspector --cli http://localhost:8125/mcp/ \
  --transport http --method tools/list --header "Authorization: Bearer $GTN_ENGINE_ACCESS_TOKEN"
```

*提示：若未传递 `--transport http`，Inspector 会默认走 SSE 协议，此时控制台会捕获到 `SSE error: Non-200 status code (400)` 报错——这是引擎在没有建立合法 MCP 会话时按规范主动拒绝 SSE 式 GET 请求的正常防御机制。*

Inspector 同时支持图形化浏览器视窗：

```bash
npx -y @modelcontextprotocol/inspector
```

在打开的网页中将 `http://localhost:8125/mcp/` 填入 URL 字段，选定 **Streamable HTTP** 作为传输方式，并添加 `Authorization` 标头。若连接失败并提示 `403 Origin not allowed` 或网络错误，说明浏览器正在直接调用服务器。由于服务器拒绝该源（origin）且不发送 CORS 标头，因此将其添加到 `transport_allowed_origins` 也无济于事。请改用上方的 CLI 命令。

---

## 选择工作流 (Choose the workflow) {: #choose-the-workflow }

用于构建或修改工作流的工具调用会作用于某一个已打开的工作流。客户端可以通过以下两种方式之一指定目标工作流：

- **通过请求标头 (A header)**：在 `X-Griptape-Workflow-Id` 标头中发送工作流的 ID。所有工具调用都会作用于该工作流，包括 `EventRequestBatch` 内部的每个请求。工作流在保存后仍会保留其 ID。`ListOpenWorkflowsRequest` 会列出所有已打开的工作流及其 ID。
- **使用会话自身的工作流 (The session's own workflow)**：不发送标头的客户端可以使用 `OpenWorkflowRequest` 打开一个工作流。指定某个已打开工作流的 `workflow_id` 即可在该工作流中作业：返回结果会设置 `already_open`，且不会对该工作流做任何更改。若不指定 `workflow_id` 并将 `create_flow` 设为 `true`，则会新建一个工作流。同一 MCP 会话中的后续调用都会作用于该工作流。任何在 `open_workflow` 中报告其所打开工作流的调用也是如此，例如 `SetWorkflowContextRequest`，或打开了工作流时的 `EnsureWorkflowAndFlowRequest`。

当调用所针对的工作流未处于打开状态时（例如其标签页已被关闭），调用会失敗并返回 `WorkflowNotOpenResultFailure`。其 `open_workflows` 会列出当前处于打开状态的工作流，以便你使用 `OpenWorkflowRequest` 打开其中之一。工作流关闭后，会话仍会保持指向该工作流，因此在会话打开另一个工作流之前，所有调用都会以此方式失败——除非是该会话自己通过 `CloseWorkflowRequest` 或 `ClearAllObjectStateRequest` 将其关闭的。若要关闭工作流，请发送带有其 `workflow_id` 的 `CloseWorkflowRequest`；无论标头或会话指向哪个工作流，该请求都会关闭指定的工作流。如果某个作用于工作流的调用既没有提供标头，其会话自身也没有绑定工作流，则即使引擎中恰好只打开了一个工作流，该调用也会失败并返回 `WorkflowNotNamedResultFailure`。请发送标头，或先使用 `OpenWorkflowRequest` 打开一个工作流。

---

## 撤销与重做 (Undo) {: #undo }

智能体所做的更改可以按每次工具调用逐步撤销，而 `EventRequestBatch` 会作为一个整体步骤撤销。调用 `UndoRequest` 和 `RedoRequest` 可以向后撤销或向前重做，也可以在多次调用上设置相同的 `undo_group` 以将它们一并撤销。请参阅[撤销与重做](../transports.md#undo-and-redo)。

---

## 参数值传输规范 (Parameter values) {: #parameter-values }

参数和流变量的值以普通 JSON 格式传递。JSON 不支持的数据类型会转换为最接近的 JSON 形式：元组（tuple）和集合（set）转换为列表，枚举（enum）转换为其值，路径转换为文本，而制品（artifact）及其他对象则转换为其字段：

```json
{"type": "ImageUrlArtifact", "value": "https://example.com/cat.png"}
```

发回参数值时同样使用普通 JSON。不过有两种字典在送达时会被包装，发回时也应保持其送达时的包装形式：本身带有 `"$type"` 键的字典会被包装，以免该键被误读为类型标记；键在转为文本后会发生冲突的字典（例如 `1` 和 `"1"`）则会以键值对列表的形式送达，以免丢失条目：

```json
{"$type": "builtins:dict", "$value": {"$type": "app.bsky.feed.post", "text": "hi"}}
{"$type": "builtins:dict", "$value": [[1, "a"], ["1", "b"]]}
```

无法写为 JSON 的值（例如已打开的文件）在仅用于展示的字段中会以其 Python `str()` 字符串形式发送，例如 `"<_io.TextIOWrapper name='notes.txt' mode='r' encoding='UTF-8'>"`。在其他任何需要实际传输结果的地方则无法发送，请求会收到一条在错误消息中指明该值的失败结果。

---

## 安装工作流编排技能库 (Workflow-construction skill) {: #install-the-workflow-construction-skill }

引擎官方维护了一套 [`griptape-nodes-workflows` 技能集 (Skill)](https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/)，该文档能教会外部大语言模型智能体如何熟练调度上述暴露出的 MCP 工具链（包含冷启动流程设计、`EventRequestBatch` 批量事件批处理技巧以及常见排坑指南）。Claude Code、Cursor 与 VS Code 原生支持遵循 [agentskills.io](https://agentskills.io) 规范的 `name` + `description` 元数据格式，只需将其下载至对应目录即可即刻加载。

官方发布的完整 Markdown 规范源文件地址：

```text
https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/index.md
```

无论选择哪种作用域，目标文件夹名称**必须且只能命名为** `griptape-nodes-workflows`（必须与文档元数据中的 `name` 字段严格一致），且文件本身**必须命名为** `SKILL.md`。

### 各客户端支持的安装目录矩阵

| 目标客户端 | 项目专属作用域 (Project scope) | 全局用户作用域 (User scope) |
| :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/griptape-nodes-workflows/SKILL.md` | `~/.claude/skills/griptape-nodes-workflows/SKILL.md` |
| **Cursor** | `.cursor/skills/griptape-nodes-workflows/SKILL.md` | `~/.cursor/skills/griptape-nodes-workflows/SKILL.md` |
| **VS Code (Copilot)** | `.github/skills/griptape-nodes-workflows/SKILL.md` | `~/.copilot/skills/griptape-nodes-workflows/SKILL.md` |

*注：Cursor 与 VS Code 同样会自动探测 `.agents/skills/`（项目根目录）与 `~/.agents/skills/`（用户主目录）；此外 VS Code 还能自动识别 `.claude/skills/`。若希望一个通用路径服务于本机安装的所有编辑器客户端，建议统一将其放置于 `~/.agents/skills/griptape-nodes-workflows/SKILL.md`。*

### 一键极速下载脚本

参照上表设定对应的 `DEST` 目录并运行以下命令：

```bash
DEST="$HOME/.claude/skills/griptape-nodes-workflows"
mkdir -p "$DEST" \
  && curl -fsSL https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/index.md \
       -o "$DEST/SKILL.md"
```

安装完成后，在聊天窗口中输入 `/skills`（适用于 Claude Code 或 VS Code）或在 Cursor 的 Customization 面板中查看 Skills 标签页，即可确认该能力已被外部智能体成功识别并装载！
