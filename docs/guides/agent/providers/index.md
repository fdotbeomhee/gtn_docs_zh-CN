# AI 模型提供商总览 (AI Providers)

Griptape Nodes 具备强大的多模型提供商协同能力，支持在侧边栏 [智能体 (Agent)](../index.md) 与画布上的 **Agent 算子节点** 中自由调度不同的 AI 提供商。平台出厂默认集成了 Griptape Cloud 全托管云代理；同时你可以随心接入本地私有离线模型或任何兼容 OpenAI 标准规范的第三方 API 终结点。

---

## 支持的提供商类型矩阵 (Available Providers)

| 提供商名称 | 架构类型 | API Key 凭证要求 | 详细接入向导 |
| :--- | :--- | :--- | :--- |
| **Griptape Cloud** | 官方云端聚合代理（出厂默认） | 需要 Griptape 官方 API 密钥（开箱已配） | [详细配置手册](./griptape_cloud.md) |
| **Ollama** | 本地离线私有化部署 | **无需 API Key**（零成本纯本地运行） | [详细配置手册](./ollama.md) |
| **LM Studio** | 本地桌面级模型工作站 | **无需 API Key**（直观图形界面管理） | [详细配置手册](./lm_studio.md) |
| **Custom 自定义提供商** | 任何兼容 OpenAI 规范的端点 | 通常需要对应平台的 API Key | [详细配置手册](./custom.md) |

---

## 添加全新的模型提供商 (Adding a Provider)

从顶部菜单栏进入 **Settings → Agent Settings**。在 **AI Providers** 区域，点击 **+ Add Provider** 按钮。

系统将弹出引导式接入向导，包含三个清晰步骤：
1. **Choose Type**：选择你希望接入的提供商类型（Ollama、LM Studio、Custom 等）；
2. **Configure**：填写基础服务地址（Base URL）、凭据密钥与备选模型列表；
3. **Test**：发起实时连通性探测测试，验证接口与模型响应状态。

---

## 纳管与维护提供商 (Managing Providers)

除出厂常驻的 Griptape Cloud 外，所有自定义提供商卡片均配备三个直观的操作控件：

| 控制按钮 | 业务操作与运行效果 |
| :--- | :--- |
| **启用/挂起开关 (Toggle)** | 一键启用或禁用该提供商。被禁用的提供商及其所有模型会自动从前端下拉选择器中隐藏。 |
| **编辑铅笔 (Edit)** | 调整服务商的自定义别名、Base URL 地址、API Key 或默认模型偏好。 |
| **删除垃圾桶 (Delete)** | 彻底注销并移除该提供商配置。 |

---

## 由项目或工作区设置的提供商列表 (Provider Lists Set by a Project or Workspace) {: #provider-lists-set-by-a-project-or-workspace }

项目或工作区配置文件可以提供自己的 `agent.providers` 列表（以及 `agent.active_provider` 默认值），例如用于统一团队共享的提供商标准。当配置文件设置了该项时，它将完全接管整个列表：**AI Providers** 区域会以只读形式显示这些提供商，并且在项目或工作区停止设置 `agent.providers` 之前，**+ Add Provider**、编辑和删除功能均不可用。

---

## 在侧边栏对话中快速选用提供商 {: #using-a-provider-in-the-chat-sidebar }

一旦提供商成功配置并启用，其名下的所有模型将自动同步呈现在侧边栏对话界面的 **Model** 下拉菜单中，并按提供商名称清晰分组。点击任意模型即可瞬间无感热切换。

---

## 在画布工作流中多模型混合编排

画布上的 **Agent 算子节点** 暴露了独立的 `provider` 属性。你可以为特定任务节点指定最契合的提供商（例如：使用本地 Ollama 节点处理内网机密数据，而将复杂的创意总结节点指派给 Griptape Cloud 上的 Claude 3.7 Sonnet）。

每个节点均可独立配置专属的 `prompt model`，从而实现在同一条大型工作流中不同节点协同调度不同大模型的高效生产力矩阵。
