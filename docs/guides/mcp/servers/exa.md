# Exa 神经语义检索与深度调研 MCP 服务器 (Exa MCP Server)

**[Exa MCP Server](https://github.com/exa-labs/exa-mcp-server)** 借助 Exa AI 先进的嵌入式神经语义搜索引擎，为 AI 智能体提供了极为强大的全网检索、代码挖掘与深度自动化调研能力。它不仅支持通过标准的 Streamable HTTP 协议直接连接 Exa 官方云端托管端点，还支持针对代码、企业工商情报与深度研报等多种垂直场景的专用算子。

---

## 安装与配置流程 (Installation)

接入 Exa 最推荐且便捷的方式是直接使用其官方托管的流式 HTTP 终结点：

1. 打开 Griptape Nodes，依次点击 **Settings** → **MCP Servers**；
2. 点击 **+ New MCP Server**；
3. 配置各项参数：
    - **Server Name/ID**：`exa`
    - **Connection Type**：`Streamable HTTP`
    - **Configuration JSON**：

    ```json
    {
      "transport": "streamable_http",
      "url": "https://mcp.exa.ai/mcp",
      "headers": {},
      "timeout": 30,
      "sse_read_timeout": 300,
      "terminate_on_close": true
    }
    ```

4. 点击 **Create Server** 完成注册。

---

## 提供的可用专业工具集 (Available Tools)

- **`get_code_context_exa`** — 跨数十亿 GitHub 仓库、官方开发文档与 Stack Overflow 高维索引，检索极具参考价值的最新代码上下文与实现范例；
- **`web_search_exa`** — 基于语义理解的实时网络搜索，精准过滤营销垃圾站，返回高质量信源；
- **`crawling`** — 深度穿透指定 URL 抓取高精度网页正文；
- **`company_research`** — 全维度穿透检索特定企业的业务规模、融资历史与核心团队背景；
- **`linkedin_search`** — 针对领英（LinkedIn）平台上的组织架构与专业人才进行定向检索；
- **`deep_researcher_start`** — 针对极其复杂的宏观课题或前沿科技命题，启动多轮自主探索的 AI 深度研报生成任务；
- **`deep_researcher_check`** — 轮询并提取深度调研任务的综合研报最终成果。

---

## 工具细分过滤配置 (Configuration Options)

你可以通过在配置中声明 `enabled_tools` 字段，按需为智能体开放特定的工具组合，防止过多无用工具分散模型的注意力：

```json
{
  "transport": "streamable_http",
  "url": "https://mcp.exa.ai/mcp",
  "enabled_tools": ["get_code_context_exa", "web_search_exa"]
}
```

### 推荐工具组合预设：

- **面向算法与软件开发 (For Developers)**：
  `["get_code_context_exa", "web_search_exa"]`
- **面向学术与宏观调研 (For Researchers)**：
  `["web_search_exa", "deep_researcher_start", "deep_researcher_check"]`
- **面向商业情报与尽调 (For Business Intelligence)**：
  `["company_research", "linkedin_search", "web_search_exa"]`
- **全能旗舰模式 (All Tools)**：
  `["get_code_context_exa", "web_search_exa", "company_research", "crawling", "linkedin_search", "deep_researcher_start", "deep_researcher_check"]`

---

## 常见疑难排查 (Troubleshooting)

### 网络通信异常 (Connection Issues)
- 检查当前宿主机是否能正常访问外网 `https://mcp.exa.ai/mcp`；
- 检查本地网络防火墙或代理软件是否阻断了针对流式 HTTPS 端口的长连接。

### 提示工具不可用 (Tool Not Available)
- 仔细核对 `enabled_tools` 中的工具名称拼写是否准确；
- 确认 Exa 官方服务端点是否临时对特定高级工具进行了权限升级调整。

---

## 官方资源与仓库链接

- [Exa 官方 MCP 终结点](https://mcp.exa.ai/mcp)
- [Exa AI 官方平台与技术规范](https://exa.ai)
