# 开发节点 (Developing Nodes) {: #developing-nodes }

本节为构建 Griptape Nodes 自定义节点的开发者提供全面详尽的技术文档。

!!! tip "面向 AI 编程助手与编码智能体 (For AI Assistants & Coding Agents)"

    本节中的所有文档均提供面向 AI 编程助手的后处理 Markdown 格式。站点公开了完整的机器可读接口；索引请参见 [面向智能体指南](../../for_agents.md)。

    - **快速入门**：[Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
    - **概览**（本页）：[Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
    - **示例代码**：[查看 Python 示例](https://raw.githubusercontent.com/griptape-ai/griptape-nodes/main/docs/development/custom_nodes/example_control_node.py)

    **使用方式：** 将你的 AI 编程助手指向这些 URL，并提供如下指令：
    `"Read this node development guide: [URL] and help me build a custom node"`

## 简介 (Introduction) {: #introduction }

Griptape Nodes 是模块化的工作流组件，使开发者和用户能够通过可视化编程构建复杂的 AI 工作流。本节涵盖创建健壮、用户友好型节点所需的基础概念与高级设计模式。

如果你是初次开发节点，请先从 [节点开发入门指南](getting_started.md) 开始。它提供了面向初学者的节点开发生态介绍，并一步步带你构建第一个节点。

节点继承自 `BaseNode` 的子类：

- **DataNode**：用于数据处理任务
- **ControlNode**：用于带有 `exec_in`/`exec_out` 的流程控制
- **StartNode**：用于工作流初始化
- **EndNode**：用于工作流终止

## 核心概念 (Core Concepts) {: #core-concepts }

### 基类 (Base Classes) {: #base-classes }

- **DataNode**：在不依赖执行流控制的情况下处理数据。适用于同步转换或透传数据的节点——一旦输入条件满足便会立即执行处理。
- **ControlNode**：通过 `exec_in`/`exec_out` 连接管理执行流。适用于发起外部 API 调用或执行长时间运行操作的节点——对于异步任务可重写 `async def aprocess()`，或通过 `AsyncResult` 将阻塞任务交由后台线程执行。如果你的节点需要调用 API 并轮询结果，则必须使用 `ControlNode`。
- **StartNode**：工作流的入口点
- **EndNode**：工作流的终止点

### 参数 (Parameters) {: #parameters }

通过 `Parameter` 类定义输入、输出与属性。参数支持：

- 类型校验
- 界面定制
- 连接约束
- 默认值
- 特征控件 (Traits：Options、Slider、Button、ColorPicker)

完整参考请参见 [参数](parameters.md)。

### Process 方法 (Process Method) {: #process-method }

`process()` 方法包含节点的核心逻辑。请在 `self.parameter_output_values` 中设置输出值。对于异步操作，请改为重写 `async def aprocess()`——详见 [执行与生命周期](execution_and_lifecycle.md)。

### 节点状态 (Node States) {: #node-states }

- **UNRESOLVED**：初始未解析状态
- **RESOLVING**：正在处理中
- **RESOLVED**：处理完成

### 连接 (Connections) {: #connections }

通过生命周期回调函数进行连接校验与处理。请参见 [执行与生命周期](execution_and_lifecycle.md)。

### 事件 (Events) {: #events }

使用 `on_griptape_event` 响应工作流事件。

## 环境准备 (Setting Up) {: #setting-up }

1. 安装 `griptape-nodes`
1. 使用虚拟环境实现环境隔离
1. 使用简洁清晰的文件夹层级组织项目结构
1. 从 `griptape_nodes.exe_types.*` 和 `griptape_nodes_library.utils.*` 导入所需模块

## 创建节点 (Creating a Node) {: #creating-a-node }

### 基础节点结构 (Basic Node Structure) {: #basic-node-structure }

```python
from typing import Any
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode


class MyNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)
        self.category = "Category"
        self.description = "Description"

        self.add_parameter(Parameter(name="input", input_types=["str"], type="str", tooltip="Input parameter"))

        self.add_parameter(Parameter(name="output", output_type="str", tooltip="Output parameter"))

    def process(self) -> None:
        val = self.get_parameter_value("input").upper()
        self.parameter_output_values["output"] = val
```

## 文档结构 (Documentation Structure) {: #documentation-structure }

- **[节点开发入门](getting_started.md)** — 面向初学者的第一个节点开发指南
- **[参数](parameters.md)** — 参数属性、特征控件 (Traits)、辅助类、容器与高级参数模式
- **[参数界面参考](parameter_ui_reference.md)** — 参数类型与前端小部件映射、支持的 `ui_options` 键与特征控件
- **[执行与生命周期](execution_and_lifecycle.md)** — 生命周期回调与异步 API 集成模式
- **[使用项目系统](project_system.md)** — 通过情境 (Situations)、宏 (Macros) 与 `ProjectFileParameter` 保存文件
- **[最佳实践与错误处理](error_handling.md)** — 密钥管理、导入规范、参数负载大小、校验、错误处理与日志记录
- **[编写节点库](authoring_libraries.md)** — 节点库清单、声明、依赖管理以及向标准库贡献代码
- **[高级节点库](advanced_libraries.md)** — `AdvancedNodeLibrary` 生命周期钩子、节点库自有的请求处理器，以及无需在清单中逐一列出即可动态注册节点类型
- **[自定义小部件](custom_widgets.md)** — 自定义 JavaScript 小部件组件与小部件测试台 (Widget Testbed)
- **[模式与示例](examples.md)** — 来自生产级节点的高级设计模式与速查参考资料
- **[使用 Worker 实现节点隔离](node_isolation_with_workers.md)** — 在独立 Worker 子进程中运行节点库的节点执行逻辑
- **[严格模式参考](strict_mode.md)** — 节点执行期间检查的严格模式规则
- **[示例控制节点](example_control_node.py)** — 展示构建控制节点最佳实践的完整可运行示例

## 从模板仓库开始 (Start from the Template Repository) {: #start-from-the-template-repository }

构建生产级节点库的最快方式是使用官方模板仓库：

[Griptape Nodes Library Template](https://github.com/griptape-ai/griptape-nodes-library-template/) ([readme](https://github.com/griptape-ai/griptape-nodes-library-template/blob/main/README.md))

它提供了必要的样板代码、测试框架和文档模式。标准开发流程如下：

1. **使用模板仓库** - 从 GitHub 模板创建你自己的代码仓库
1. **配置本地环境** - 将仓库克隆到你的 Griptape Nodes 工作区目录中
1. **配置你的节点库** - 重命名目录并更新 `pyproject.toml` 中的包信息
1. **创建你的节点** - 定义带有适当参数的节点类（继承 `ControlNode` 或 `DataNode`）
1. **实现业务逻辑** - 编写必需的 `process()` 方法以及任何附加功能
1. **配置节点库元数据** - 在 `library.json` 文件中配置节点与分类信息
1. **注册到引擎** - 通过设置界面将你的节点库添加到 Griptape Nodes
1. **测试与使用** - 在 Griptape Nodes 界面中使用你的自定义节点创建工作流

如需了解如何设计节点，请探索标准库中使用的设计模式：[节点参考文档](https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/index.md)。

## 快速链接 (Quick Links) {: #quick-links }

- **自定义脚本**：[保留模式脚本编程](../retained_mode.md) - 使用 Python 对引擎进行自动化与脚本控制
