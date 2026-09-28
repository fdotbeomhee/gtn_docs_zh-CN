# Web Scraper 智能体网页正文抓取工具节点

## 节点核心功能 (What is it?)

**Web Scraper** 工具节点是一个专用的网页信息提取外挂构件，可赋予 AI 智能体（Agent）自主从指定网页中解析、抓取与提取正文信息的能力。

## 典型适用场景 (When would I use it?)

在以下情况下使用该节点：

- 赋能 AI Agent 自主从目标 URL 网址中提取结构化与非结构化数据；
- 抓取特定网页的正文、新闻通稿或技术文档；
- 从互联网在线资源中自动聚合参考材料；
- 实现智能体主导的全自动化网络数据抓取与分析管线。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **Web Scraper** 节点。
2. 将该节点的 `tool` 输出引脚连接至需要网页抓取能力的智能体（例如 `Agent` 节点的 `tools` 输入插槽）。

### 输出引脚 (Outputs)

- **tool**：封装配置完成的网页抓取工具对象工件（供下游 Agent 节点注册并挂载使用）。

## 典型工作流示例 (Example)

构建一个能够根据用户给出的链接自主阅读文章并回答问题的阅读助理智能体：

1. 在画布中添加一个 **Web Scraper** 节点。
2. 将其 `tool` 输出端连接至 `Agent` 节点的 `tools` 输入端。
3. 当用户在对话中发送一个网页链接并提问“这篇文章的核心观点是什么？”时，Agent 将自主调起该工具抓取网页正文，并结合上下文生成精准解读。

## 实现细节 (Implementation Details)

**Web Scraper** 工具底层依托 Griptape 原生 `WebScraperTool` 类实现，为 Agent 暴露了结构化抽取网页 HTML 核心文段的接口。

## 关键技术特性与规范 (Important Notes)

- **合规性**：工具底层自动遵循目标网站的 `robots.txt` 爬虫协议与服务条款；
- **渲染特征**：对标准 HTML 静态文本内容解析效果最好；对于高度依赖客户端复杂 JavaScript 动态渲染的单页应用（SPA），提取能力可能受到一定限制；
- **网络礼仪与频控**：建议合理规划调用频次，避免因过于高频的并发抓取导致触发目标服务器的限流风控（Rate Limiting）。

## 常见问题与排查 (Common Issues)

- **访问被拒绝 (Access Denied / 403 Forbidden)**：部分设有严格反爬风控机制（如 Cloudflare WAF）的站点可能会拦截自动化请求。
- **动态 JS 渲染内容缺失 (Content Not Found)**：若网页核心内容完全通过异步 JS 动态生成，纯文本爬虫可能无法直接捕获，需考虑预先渲染。
- **超大页面上下文超限 (Processing Large Pages)**：超长篇幅的网页抓取后可能导致上下文 Token 飙升，建议结合 RAG 或 SummarizeText 协同处理。
