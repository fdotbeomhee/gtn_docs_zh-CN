# 自定义算子开发新手入门指南 (Getting Started)

!!! tip "面向 AI 编程助手与 Coding Agents"

    本文档提供了便于大模型极速解析的标准 Markdown 格式；完整的索引请参见 [面向智能体索引](../../for_agents.md)。

    - **新手极速入门 (即本页)**：[Markdown 链接](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
    - **算子开发全景概览**：[Markdown 链接](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
    - **完整工业级范例源码**：[查看 Python 示例](https://raw.githubusercontent.com/griptape-ai/griptape-nodes/main/docs/development/custom_nodes/example_control_node.py)

    **推荐使用方式：** 将上述 URL 提供给你的 AI 编程助手并提示：
    `"请阅读该算子开发指南: [URL]，并指导我构建一个自定义 Griptape 算子"`

本篇入门教程专为**初次涉足 Griptape Nodes 生态系统**、希望快速且自信地构建出可用扩展算子的开发者编写。

它是通往本章节后续更深邃、更完备技术参考手册的亲切“第一道大门”——完整的高阶知识地图请参见 [算子开发概览](index.md)。

---

## 动笔编码前的心智模型 (Mental Model)

从宏观工程视角来看：

- **算子节点 (Node)**：是一个继承自基础基类的 Python 类，负责声明一组**属性参数 (Parameters)**（输入、输出与面板控件）并实现核心计算方法 `process()`；
- **工作流 (Flow)**：是一个有向无环图 (DAG)，由各个节点通过参数端口连线组合而成；
- **属性参数 (Parameters)** 同时扮演着双重角色：
    - **前端 UI 交互组件**：决定了用户在画布上看到的输入框、下拉框、滑块与连线端口；
    - **强类型校验连接锚点**：在底层严格把控“哪个端口能够连入哪个端口”，杜绝类型失配。

### 准确挑选算子基类

- **`DataNode` (数据节点)**：当节点专注于处理纯数据、无需分流或控制流程走向时使用；
- **`ControlNode` (控制节点)**：当节点需要显式接入执行控制流（带 `exec_in` / `exec_out` 连线）时使用；
- **`SuccessFailureNode` (分支决策节点)**：当需要在节点运行后分化出独立的“成功 (Success)”与“失败 (Failure)”双控制流出口时使用；
- **循环迭代算子**：引擎底层的循环原语基于 `BaseIterativeStartNode` / `BaseIterativeEndNode` 构建。

*建议：若初次开发且拿捏不准，**请始终率先从 `DataNode` 开始起步**；只有在真正需要控制流或长周期异步轮询时，再平滑重构升级至 `ControlNode`。*

---

## 极速起步推荐流水线 (Quick start)

构建首个 Griptape 算子的最高效路径：

1. 基于官方的 [算子库脚手架模板仓库](https://github.com/griptape-ai/griptape-nodes-library-template/) 快速派生初始化（详见 [模板指引](index.md#start-from-the-template-repository)）；
2. 率先构建单一的 `DataNode`（无需介入控制流连线）；
3. 尽量优先采用官方封装的 `Parameter*` 辅助快捷构造器处理通用类型；
4. 利用 `validate_before_node_run()` 在运行前实施输入健壮性校验；
5. 若需读取 API 密钥等敏感信息，必须通过 `GetSecretValueRequest` 请求，切勿直接实例化私有管理器。

---

## 你的第一个自定义算子 (最小化可用范例)

这是你能构建的最精简且功能完整的实用算子：接收一个字符串，将其转换为大写，并对外广播输出。

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode


class UppercaseText(DataNode):
    def __init__(self, **kwargs) -> None:
        # 始终显式调用父类构造函数，以便引擎初始化底层上下文与运行时状态机
        super().__init__(**kwargs)

        # add_parameter(...) 用于向节点注册一个属性参数
        # 参数定义了：
        # - 用户在 UI 面板上可调节的内容 (PROPERTY 模式)
        # - 允许来自上游其他节点的连线插槽 (INPUT 模式)
        # - 对外广播提供给下游节点的输出插槽 (OUTPUT 模式)
        self.add_parameter(
            Parameter(
                name="text",
                # 参数的 "type" 是其在引擎内部的基础强类型，用于决定前端渲染与连线校验
                type="str",
                # input_types 明确限定允许连入该参数的上游类型列表
                input_types=["str"],
                # default_value 是在未连线且用户未在 UI 手动输入时的默认缺省值
                default_value="Hello Griptape Nodes",
                allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
                tooltip="输入的待转换文本",
            )
        )

        self.add_parameter(
            Parameter(
                name="uppercased",
                type="str",
                output_type="str",
                allowed_modes={ParameterMode.OUTPUT},
                tooltip="转换后生成的大写输出文本",
            )
        )

    def process(self) -> None:
        # 当节点在工作流中被触发执行时，引擎会自动调用 process()
        # 通过 get_parameter_value(...) 读取输入，并将计算产出写入 parameter_output_values 字典
        text = self.get_parameter_value("text") or ""
        self.parameter_output_values["uppercased"] = text.upper()
```

### 敏捷即时验证

- 编写或修改算子后，在画布中拖出该节点搭建一条最小工作流：
    - 检查前端 UI 呈现是否符合预期（端口位置、输入框样式、悬停提示）；
    - 运行工作流，确认输出端口的数据是否正确更新；
    - 故意传入非法数据，测试验证错误提示是否清晰、具备可操作性。

---

## 属性参数体系实战 (Parameters)

每个参数均可工作在以下三种模式（允许组合）：

- **Input (输入端口)**：在节点左侧显现，接收来自其他上游节点的物理连线；
- **Output (输出端口)**：在节点右侧显现，将数据对外广播给下游节点；
- **Property (属性面板)**：在节点中央或右侧属性检查器中呈现为可编辑控件。

### 优先使用 `Parameter*` 辅助快捷构造器

引擎在 `griptape_nodes.exe_types.param_types.*` 命名空间下预装了极为丰富的强类型辅助构造器，例如：

- 基础标量类：`ParameterString`, `ParameterInt`, `ParameterFloat`, `ParameterBool`
- 结构化容器类：`ParameterJson`, `ParameterDict`, `ParameterRange`
- 多媒体资产类：`ParameterImage`, `ParameterAudio`, `ParameterVideo`, `Parameter3D`
- UI 交互类：`ParameterButton`

这些构造器的巨大优势在于：预先锁定了精准的 `type` / `output_type` 并配置好了开箱即用的 `ui_options`，且普遍支持 `accept_any=True` 宽容类型转换。详见 [参数辅助构造器指南](parameters.md#parameter-helper-constructs-parameterstring-parameterint)。

### 容器结构：`ParameterList` 与 `ParameterDictionary`

- **`ParameterList`**：用于在前端呈现“动态增删的多项同构列表”；
    - 读取时调用 `get_parameter_list_value()` 会自动展平嵌套迭代器；
    - *陷阱提醒：当前底层实现会默认忽略假值项（如 `0`、`False`）；若列表中包含此类布尔或零值，请通过 `get_parameter_value()` 提取后自行在 Python 代码中展平。*
- **`ParameterDictionary`**：用于在 UI 面板中维护一组有序的键值对映射表。

### 特征控件 (Traits)：赋予丰富的 UI 表现与范围约束

Traits 可以无侵入式附加到 Parameter 上，以赋予其高阶前端交互形态：

- `Options(...)`：下拉枚举选择菜单（选项列表安全持久化在 `ui_options` 中）；
- `Slider(min_val, max_val)`：数值滑动条控件，同时施加数值范围硬约束；
- `FileSystemPicker(...)`：文件/目录拾取对话框（支持扩展名过滤与工作区边界约束）。

范例：声明一个带滑动条的浮点温度参数：

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.traits.slider import Slider

self.add_parameter(
    Parameter(
        name="temperature",
        type="float",
        default_value=0.7,
        tooltip="采样随机度 (数值越高越具发散性)",
        allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
        # 通过 traits 参数以内联集合形式挂载控件特征
        traits={Slider(min_val=0.0, max_val=2.0)},
    )
)
```

---

## 校验机制、异常防御与用户体验 (Validation & UX)

为保障工业级稳定性，推荐遵循以下准则：

- 在执行实质运算前，使用 `validate_before_node_run()` 钩子拦截非法或空缺的必要参数；
- 尽早快速失败 (Fail-early)，并向用户提供明确指导如何修复的诊断报错（如“缺少输入端口连线，请连接上游提示词节点”）；
- 若某些节点允许非致命失败，且你希望主干工作流继续平稳运行，请选用 `SuccessFailureNode` 将成功与失败的控制流进行显式分流。

---

## 高频常见易错坑点 (Common gotchas)

- **`get_parameter_list_value()` 会静默丢弃假值**：若列表可能承载 `0`、空串或 `False`，请改用基础的 `get_parameter_value()` 获取原始数据并手动处理。
- **`ui_options` 键值冲突优先级**：若同时传递了 `hide=...` 别名参数与 `ui_options={"hide": ...}`，**字典形式的 `ui_options` 拥有最高裁决权**。
- **敏感凭据管理**：绝对不要在代码中硬编码任何 API 密钥或密码！请始终使用统一的请求机制读取：
  `GriptapeNodes.handle_request(GetSecretValueRequest(key=...))`。

---

## 敏感凭证与全局配置接入 (Secrets)

当算子依赖第三方商业云端 API 密钥时：

1. 在算子库清单 `griptape_nodes_library.json` 中声明所需的 Secret 键名；
2. 在节点代码中通过统一的引擎解耦请求提取：
   ```python
   from griptape_nodes.exe_types.requests import GetSecretValueRequest
   from griptape_nodes.retained_mode import GriptapeNodes
   
   api_key = GriptapeNodes.handle_request(GetSecretValueRequest(key="MY_SERVICE_API_KEY")).value
   ```
   *架构优势：无论算子运行在主进程还是 Worker 独立子进程沙盒中，该请求均能安全穿越进程边界并由掌握密钥的主核统一应答。*

---

## 寻找真实官方参考代码

- **官方标准算子库实现源码**：`libraries/griptape_nodes_library/griptape_nodes_library/`
- **引擎底层内核实现**（进阶）：`src/griptape_nodes/`

---

## 后续进阶学习路线

- 阅读核心技术参考手册：[参数体系全解 (Parameters)](parameters.md)、[生命周期与执行流 (Execution and Lifecycle)](execution_and_lifecycle.md)；
- 翻阅标准库中的经典算子源码，直接借鉴成熟的设计范式与工程结构。
