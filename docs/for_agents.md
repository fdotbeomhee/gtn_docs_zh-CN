# 面向智能体 (For Agents) {: #for-agents }

本页面记录了 [docs.griptapenodes.com](https://docs.griptapenodes.com/) 面向 AI 编码智能体、MCP 技能以及任何希望基于引擎真实 API 开展工作的工具所公开的机器可读接口（surface）。

用于渲染本站点的同一批文件也会以经过后处理的 Markdown 格式发布，供智能体直接抓取。代码片段、宏以及 mkdocstrings 输出均已预先展开，这是 `raw.githubusercontent.com` 无法提供的。

## 接口列表 (Surface) {: #surface }

- [`/llms.txt`](https://docs.griptapenodes.com/en/stable/llms.txt) 是遵循 [llms.txt 约定](https://llmstxt.org/)构建的精选索引。它将高价值页面（脚本编写、项目系统、自定义节点开发、MCP 集成以及节点库索引）归入具名章节下，并附有简短描述和绝对 URL。
- [`/llms-full.txt`](https://docs.griptapenodes.com/en/stable/llms-full.txt) 是站点导航中所有页面拼接而成的完整后处理 Markdown 文档。当您希望将整套引擎文档一次性放入单个上下文窗口时，请使用该文件。
- 每个文档页面在其 HTML 渲染页面旁还提供独立的 Markdown 文件。其 URL 为渲染页面 URL 末尾加上 `/index.md`，例如 [`/development/custom_nodes/parameters/index.md`](https://docs.griptapenodes.com/en/stable/development/custom_nodes/parameters/index.md) 和 [`/retained_mode/index.md`](https://docs.griptapenodes.com/en/stable/development/retained_mode/index.md)。顶层页面位于 `/<page>/index.md`；嵌套页面则与渲染后的 URL 结构保持一致。

## 何时使用哪种接口 {: #when-to-use-which }

- 使用 **`/llms.txt`** 可以在不拉取全部语料库的情况下了解有哪些可用内容。它体积小巧、便于快速浏览，各章节描述会告诉您哪个页面涵盖哪个主题。
- 当您需要单次注入完整的背景知识（grounding）文档且上下文预算充足时，请使用 **`/llms-full.txt`**。它的内容与各单页 Markdown 文件相同，并按照 llms.txt 各章节声明的顺序拼接而成。
- 当您已经明确知道需要哪个页面时（例如正在编写自定义节点并需要参数参考，或者正在编写脚本并需要 `retained_mode.md`），请直接获取**单个页面的 `.md` 文件**。

## 引擎背景知识的高价值页面 {: #high-value-pages-for-engine-grounding }

如果您想让智能体通过少量页面快速建立基础认知，以下五个页面涵盖了引擎绝大部分第一方 API 接口：

- [脚本编写（保留模式 Retained mode）](https://docs.griptapenodes.com/en/stable/development/retained_mode/index.md)
- [自定义节点开发概览](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
- [节点开发快速入门](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
- [项目系统概览](https://docs.griptapenodes.com/en/stable/guides/projects/index.md)
- [MCP 集成概览](https://docs.griptapenodes.com/en/stable/guides/mcp/index.md)

## 节点库文档 (Library docs) {: #library-docs }

每个节点库都随附各自的文档，有两种读取方式：

- 当有引擎正在运行时，调用 `GetNodeDocumentationRequest`、`ListLibraryDocumentationRequest` 和 `GetLibraryDocumentationPageRequest`。它们会返回当前已安装节点库版本的文档，因此与您正在使用的节点完全一致。
- 当没有运行引擎时，请使用托管在 `/libraries/` 下的[节点库索引 (libraries index)](libraries/index.md)。它链接到各个节点库的代码仓库及其 `docs/index.md`。这些页面均为纯 Markdown。部分节点库（如 Diffusers）也会构建到本站点的 `/libraries/<library>/` 下并包含在 `llms-full.txt` 中；这些页面跟踪对应节点库的 `main` 分支，因此可能比您已安装的版本更新。

## 稳定性 (Stability) {: #stability }

- 该接口通过现有的文档部署流水线跟踪 `main` 分支。目前仅维护一个在线接口；暂不发布带版本号的 URL（例如 `/v0.40/llms.txt`）。
- 页面集合由 `mkdocs.yml` 中的 `llmstxt` 插件块驱动。新增文档页面不会自动加入 `/llms.txt` 或 `/llms-full.txt`；必须将该页面显式添加到该插件配置下的某个章节中。
