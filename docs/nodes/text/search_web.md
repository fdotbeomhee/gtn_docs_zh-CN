# Search Web 互联网网络搜索与结果检索节点

## 节点核心功能 (What is it?)

**Search Web** 节点是一个功能完备的联网搜索工具，允许创作者通过输入自然语言关键词或检索 Query，在互联网上执行实时搜索，并自动抓取与整理搜索结果中的核心文本内容。

## 典型适用场景 (When would I use it?)

在以下情况下使用该节点：

- 在互联网上动态搜索最新的实时资讯与专业数据；
- 抓取搜索引擎结果页中的摘要与核心内容片段；
- 从全网多个独立信源聚合参考资料；
- 为 downstream AI 智能体构建在线事实检索与自动化调研管线。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **Search Web** 节点。
2. 配置搜索检索词及相关参数。
3. 将输出引脚连接至需要消费网络搜索结果的下游节点。

### 参数输入插槽 (Parameters)

- **prompt**：用于网络检索的查询语句或关键词（`string`，例如 `"Latest developments in quantum computing 2026"`）。
- **summarize**：是否调度大语言模型（LLM）对聚合到的海量搜索结果进行智能提炼与归纳摘要（布尔值，`boolean`）。
- **search_engine**：指定底层的搜索引擎驱动（注：部分特定商业搜索引擎需要在全局或环境变量中配置对应的 API Key）。

### 输出引脚 (Outputs)

- **output**：从网络搜索结果中解析整理出的结构化纯文本内容工件。

## 典型工作流示例 (Example)

实时调研行业前沿技术并输出归纳文档：

1. 在工作流画布中添加 **Search Web** 节点。
2. 将 `prompt` 参数设置为 `"Open source AI agent frameworks overview"`。
3. 勾选 `summarize: true` 开启大模型自动提炼。
4. 将 `output` 结果引脚连接至 `DisplayText` 节点监看，或连入 `SaveText` 节点持久化保存为 Markdown 调研报告。

## 实现细节 (Implementation Details)

**Search Web** 节点充分调用了专业网络检索能力，能够在毫秒级内并发向各大搜索引擎分发查询，自动剔除无效链接与广告死链，并自适应抓取结果页的核心内容，以整洁易读的文本格式为下游 AI 模型提供新鲜可靠的外部知识。
