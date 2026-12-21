# 节点开发入门 (Getting Started with Node Development) {: #getting-started-with-node-development }

!!! tip "面向 AI 编程助手与编码智能体 (For AI Assistants & Coding Agents)"

    本指南提供面向 AI 编程助手的后处理 Markdown 格式。站点公开了完整的机器可读接口；索引请参见 [面向智能体指南](../../for_agents.md)。

    - **快速入门**（本页）：[Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
    - **概览**：[Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
    - **示例代码**：[查看 Python 示例](https://raw.githubusercontent.com/griptape-ai/griptape-nodes/main/docs/development/custom_nodes/example_control_node.py)

    **使用方式：** 将你的 AI 编程助手指向这些 URL，并提供如下指令：
    `"Read this node development guide: [URL] and help me build a custom node"`

本页面面向**初次接触 Griptape Nodes 生态系统**、希望自信地构建自定义节点的开发者。

它是通往本节其余更深入、更详尽技术文档的新手友好“入口”——完整的参考页面地图请参见 [概览](index.md)。

## 编写代码前的心智模型 (What you’ll build (mentally) before you write code) {: #what-youll-build-mentally-before-you-write-code }

从宏观层面看：

- **节点 (Node)** 是一个定义了**参数 (Parameters)**（输入/输出/属性）与 `process()` 方法的 Python 类。
- **工作流 (Workflow / Flow)** 是由参数连接而成的节点图。
- 参数同时扮演两个角色：
    - **界面元素 (UI elements)**（用户所看到、编辑和连接的对象），以及
    - **带类型检查的连接点 (type-checked connection points)**（决定什么可以连接到什么）。

### 选择合适的基类节点类型 (Choose the right base node type) {: #choose-the-right-base-node-type }

- **`DataNode`**：当你的节点只处理数据且不需要分支执行流时使用。
- **`ControlNode`**：当你的节点需要显式的执行控制流（control in/out）时使用。
- **`SuccessFailureNode`**：当你希望针对成功与失败提供独立的控制流输出端口时使用。
- **迭代循环节点 (Iterative loop nodes)**：引擎的循环原语构建在 `BaseIterativeStartNode` / `BaseIterativeEndNode` 之上。

如果不确定，请先从 `DataNode` 开始，只有在确实需要时再升级到 `ControlNode` 或循环节点。

## 快速开始（推荐路径） (Quick start (recommended path)) {: #quick-start-recommended-path }

如果你以前从未构建过 Griptape 节点，这是跑通第一个节点的最快路径：

- 从 [节点库模板仓库](https://github.com/griptape-ai/griptape-nodes-library-template/) 起步（参见 [概览](index.md#start-from-the-template-repository)）
- 先构建单个 `DataNode`（不带控制流）。
- 对于常见类型，优先使用内置的 `Parameter*` 辅助构造类。
- 使用 `validate_before_node_run()` 验证输入。
- 需要读取密钥时使用 `GetSecretValueRequest`，不要直接调用 `GriptapeNodes.SecretsManager()`。

## 你的第一个节点（最小示例） (Your first node (minimal example)) {: #your-first-node-minimal-example }

这是你能构建的最小实用节点：读取字符串，进行转换，并输出字符串。

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode


class UppercaseText(DataNode):
    def __init__(self, **kwargs) -> None:
        # Always call the parent constructor so the engine can initialize
        # the node’s internal state and register the node context.
        super().__init__(**kwargs)

        # add_parameter(...) registers a Parameter with the node.
        # Parameters define:
        # - what users can configure (PROPERTY mode),
        # - what can be connected from other nodes (INPUT mode),
        # - what can be connected to other nodes (OUTPUT mode).
        self.add_parameter(
            Parameter(
                name="text",
                # A parameter's "type" is its primary data type in the engine.
                # It influences UI defaults and connection type checking.
                type="str",
                # input_types controls what types can connect INTO this parameter.
                # You can allow multiple incoming types if you need flexible wiring.
                input_types=["str"],
                # default_value is used when nothing is connected and the user
                # hasn't set a value in the UI.
                default_value="Hello Griptape Nodes",
                allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
                tooltip="Input text",
            )
        )

        self.add_parameter(
            Parameter(
                name="uppercased",
                type="str",
                output_type="str",
                allowed_modes={ParameterMode.OUTPUT},
                tooltip="Uppercased output",
            )
        )

    def process(self) -> None:
        # process() is called when the node executes in a flow.
        # Read inputs via get_parameter_value(...) and write outputs via parameter_output_values.
        text = self.get_parameter_value("text") or ""
        self.parameter_output_values["uppercased"] = text.upper()
```

### 边写边测 (Test as you go) {: #test-as-you-go }

- 添加或编辑节点后，在简单的工作流中运行并验证：
    - 参数界面显示正常（输入、属性、输出）
    - 输出值在界面中正确更新
    - 校验报错信息具备明确的可操作指引

## 参数：实用模型 (Parameters: the practical model) {: #parameters-the-practical-model }

每个参数都可以工作在三种“模式”下：

- **输入 (Input)**：接收来自另一个节点的连接
- **输出 (Output)**：向另一个节点提供连接
- **属性 (Property)**：节点界面中可供用户配置的值

### 在常见场景下使用 `Parameter*` 辅助类 (Use `Parameter*` helpers for common cases) {: #use-parameter-helpers-for-common-cases }

核心引擎在 `griptape_nodes.exe_types.param_types.*` 下提供了参数辅助构造类，例如：

- `ParameterString`、`ParameterInt`、`ParameterFloat`、`ParameterBool`
- `ParameterJson`、`ParameterDict`、`ParameterRange`
- `ParameterImage`、`ParameterAudio`、`ParameterVideo`、`Parameter3D`
- `ParameterButton`

这些辅助类非常实用，因为它们：

- 预先设定好了目标 `type` / `output_type` 以及常用的 `ui_options`
- 通常支持 `accept_any=True` 以安全地转换值类型
- 将多个界面选项暴露为 Python 属性，便于在运行时动态更新

如果需要快速查阅，请参见参数参考文档中的 [参数辅助构造类](parameters.md#parameter-helper-constructs-parameterstring-parameterint) 章节。

### 容器：`ParameterList` 与 `ParameterDictionary` (Containers: `ParameterList` and `ParameterDictionary`) {: #containers-parameterlist-and-parameterdictionary }

- **`ParameterList`**：当你需要在节点界面中接收“多个同类型项”时使用。
    - 读取方式：`get_parameter_list_value()` 会展平嵌套的可迭代对象。
    - 注意：当前实现会过滤掉假值项（例如 `0`、`False`）。如果需要保留这些值，请改用 `get_parameter_value()` 并手动展平。
- **`ParameterDictionary`**：当你需要在界面中维护有序的键/值条目时使用。

### 特征控件 (Traits)：界面行为与校验 (Traits: UI behaviors and validation) {: #traits-ui-behaviors-and-validation }

特征控件 (Traits) 附加在参数上，用于为其添加界面表现与校验行为。

常用的特征控件包括：

- `Options(...)`：下拉菜单（选项保存在 `ui_options` 中以保证序列化稳定性）
- `Slider(min_val, max_val)`：滑块界面 + 范围校验
- `FileSystemPicker(...)`：文件/目录选择器界面（支持扩展名过滤与工作区边界限制）

示例：数值滑块参数：

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.traits.slider import Slider

self.add_parameter(
    Parameter(
        name="temperature",
        type="float",
        default_value=0.7,
        tooltip="Sampling temperature (higher = more random)",
        # This can be a pure PROPERTY, or INPUT+PROPERTY if you want to allow wiring.
        allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
        # Common pattern in the codebase: attach traits inline via the `traits` argument.
        traits={Slider(min_val=0.0, max_val=2.0)},
    )
)
```

## 校验、错误处理与用户体验 (Validation, error handling, and user experience) {: #validation-error-handling-and-user-experience }

对于新开发者，良好的默认准则如下：

- 使用 `validate_before_node_run()` 进行参数校验
- 尽早失败并提供具备可操作指引的错误消息（明确告知用户需要连接什么端口或设置什么值）
- 如果节点可能执行失败但你希望工作流继续运行，请使用 `SuccessFailureNode` 并显式引导失败分支

文档中可供参考的示例：

- 有关控制流概念和状态汇报，请参见 [Start Flow](https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/nodes/execution/StartFlow.md) 与 [End Flow](https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/nodes/execution/EndFlow.md)。

## 常见易错点 (Common gotchas) {: #common-gotchas }

- **`get_parameter_list_value()` 会丢弃假值项**：如果你的列表可能包含 `0` 或 `False`，请使用 `get_parameter_value()` 并手动展平。
- **`ui_options` 冲突**：如果同时传入了 `hide=...` 与 `ui_options={"hide": ...}`，则以 `ui_options` 中的值为准。
- **密钥 (Secrets)**：切勿在代码中硬编码 API 密钥。请使用 `GriptapeNodes.handle_request(GetSecretValueRequest(key=...))`。

## 密钥与配置 (Secrets and configuration) {: #secrets-and-configuration }

当节点需要 API 密钥或其他机密凭证时：

- 在节点库配置文件（`griptape_nodes_library.json`）中注册所需的密钥名称
- 通过 `GriptapeNodes.handle_request(GetSecretValueRequest(key="NAME"))` 读取密钥。当节点在 Worker 子进程中执行时，直接调用管理器访问器会被拒绝；而请求机制由持有密钥的引擎负责应答，在任一进程中均可正常工作。

## 在哪里查找真实示例 (Where to look for real examples) {: #where-to-look-for-real-examples }

- **标准节点库节点**：`libraries/griptape_nodes_library/griptape_nodes_library/`
- **引擎内部实现**（进阶）：`src/griptape_nodes/`

## 下一步 (Next steps) {: #next-steps }

- 阅读更深入的技术参考文档：[参数](parameters.md)、[执行与生命周期](execution_and_lifecycle.md) 以及本节中的其余页面
- 浏览标准库中的几个节点，借鉴符合你使用场景的设计模式
