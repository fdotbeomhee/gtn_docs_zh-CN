# 参数 (Parameters) {: #parameters }

参数定义了节点的输入、输出与属性。本页面涵盖了 `Parameter` 的所有属性、特征 (Traits) 系统、参数辅助类、容器，以及用于构建动态参数界面的高级模式。

关于参数类型到编辑器控件的映射、受支持的 `ui_options` 键以及特征，请参阅 [参数 UI 参考指南](parameter_ui_reference.md)。

## 参数属性 (Parameter Attributes) {: #parameter-attributes }

所有 Parameter 属性：

- **name**：str，唯一标识符，不可包含空格
- **tooltip**：str 或 list[dict]，用于 UI 帮助提示文本
- **default_value**：Any，默认值
- **type**：str（例如 `"str"`、`"list[str]"`、`ParameterTypeBuiltin.STR.value`）
- **input_types**：list[str]，允许连入的连接类型
- **output_type**：str，连出的连接类型
- **allowed_modes**：set[ParameterMode] `{INPUT, OUTPUT, PROPERTY}`
- **ui_options**：dict，用于 UI 自定义配置
- **converters**：list\[Callable\[[Any], Any\]\]，用于数值转换
- **validators**：list\[Callable\[[Parameter, Any], None\]\]，用于数值校验
- **hide/hide_label/hide_property**：常用 UI 标志（也可通过 `ui_options` 设置；发生冲突时以 `ui_options` 为准）
- **allow_input/allow_property/allow_output**：用于配置模式的便捷标志（若显式设置了 `allowed_modes` 则会被忽略）
- **settable**：bool（默认 True）—— 对于计算得出或只读输出的参数设为 False
- **serializable**：bool（默认 True）—— 对于不可序列化的值（驱动器、文件句柄等）设为 False。在输出端设置时，这还会将值保留在生成它的进程内，并跨工作进程边界发送轻量键 —— 参见 [传递不可序列化的值](passing_unserializable_values.md)
- **user_defined**：bool（默认 False）
- **private**：bool（默认 False）—— 对常规用户编辑隐藏（供节点库/内部使用）
- **exclude_from_metadata**：bool（默认 False）—— 将此参数的值排除在保存文件旁或文件内写入的元数据之外：附属 JSON、嵌入式 PNG 文本块以及溯源记录的参数预览。参数名称仍会记录在 `parameters_omitted` 中，以便省略操作可供审计。在节点本身被序列化的任何地方，该值仍然会被保存：已保存的工作流、复制的节点以及用于按原样重建节点的溯源记录载荷。这并非将机密信息排除在文件之外的方法。请将凭据作为密钥读取（参见 [编写节点库](authoring_libraries.md) 中的 `secrets_to_register`），并对绝不能写入任何地方的值设置 `serializable=False`。
- **parent_container_name**：str|None —— 将此参数指定为 `ParameterContainer`（即 `ParameterList` 或 `ParameterDictionary`）的子项。用于列表式所有权管理。
- **parent_element_name**：str|None —— 将此参数嵌套在 `ParameterGroup`（UI 分组元素）之下。用于节点 UI 中的视觉分组。
- **deprecation**：ParameterDeprecation|None（默认 None）—— 标记仅为了使旧工作流仍能加载而保留的参数，并指定应当改用的替代参数名称。参见 [将参数标记为已弃用](#marking-a-parameter-deprecated)。

## 参数值 (Parameter Values) {: #parameter-values }

参数值会在以下时机进行序列化：

- 保存工作流时
- 复制节点时
- 将工作流嵌入导出图像时
- 节点在其所属节点库的独立进程中运行时（参见 [使用工作进程实现节点隔离](node_isolation_with_workers.md)）
- 循环或子流组使用 **Local Execution**（本地执行）以外的 **Execution Environment**（执行环境）运行时

以下类型会按原样直接序列化：

- `None`、`bool`、`int`、`float`、`str`，以及由它们组成的列表和字典
- 元组 (tuple)、命名元组 (named tuple)、集合 (set)、`bytes` 以及带有非字符串键的字典
- 枚举 (enum)、`pathlib` 路径、日期与时间、`timedelta`、`UUID` 与 `Decimal`
- pydantic 模型、dataclass 以及 attrs 类
- griptape 对象，例如产件 (artifact) 与规则集 (ruleset)

若要序列化任何其他类，请使用 `register_value_codec` 装饰该类，并为其提供返回上述类型的 `to_state()` 方法，以及从这些类型重建对象的 `from_state()` 类方法。其子类同样会被涵盖：

```python
from griptape_nodes.exe_types.core_types import register_value_codec


@register_value_codec
class Palette:
    def __init__(self, colors: list[str]) -> None:
        self.colors = colors

    def to_state(self) -> dict:
        return {"colors": self.colors}

    @classmethod
    def from_state(cls, state: dict) -> "Palette":
        return cls(state["colors"])
```

对于您无法直接修改的类（例如来自其他包的类），请改为传入转换函数。它们仅针对该特定类生效（不包含其子类），且仅适用于没有其他保存方式的类。请在节点库的 `before_library_nodes_loaded` 中注册它们，以便每个加载您节点库的进程都具备这些转换函数：

```python
import numpy as np

from griptape_nodes.exe_types.core_types import register_value_codec
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary


class MyLibrary(AdvancedNodeLibrary):
    def before_library_nodes_loaded(self, library_data, library) -> None:
        register_value_codec(
            np.ndarray,
            to_state=lambda array: {"dtype": str(array.dtype), "shape": list(array.shape), "data": array.tobytes()},
            from_state=lambda state: np.frombuffer(state["data"], state["dtype"]).reshape(state["shape"]),
        )
```

任何其他类的值在保存工作流以及复制或粘贴节点时都会被忽略，并在日志中输出一条指明节点与参数名称的警告。对于本就不应被保存的值，请在该参数上设置 `serializable=False`，这样在忽略它时就不会产生警告。

## 特征 (Traits) {: #traits }

通过 `add_trait()` 添加功能：

- **Options**：`Options(choices=list[str] | list[tuple[str, Any]], show_search: bool = True, search_filter: str = "", allow_custom: bool = False)`
- **Slider**：`Slider(min_val: float, max_val: float, soft_limits: bool = False)` —— `soft_limits=True` 会将该范围设为软限制：它决定了滑块轨道的尺寸，但在范围之外手动输入的值会被接受而非拒绝。
- **Button**：`Button(label: str = "", variant=..., size=..., button_link=... | on_click=..., get_button_state=...)`
- **ColorPicker**：`ColorPicker(format="hex")`
- **DatePicker**：`DatePicker(include_time: bool = False, min: str | None = None, max: str | None = None)` —— 值为 ISO 8601 本地日期（`2026-10-14`），或当 `include_time=True` 时为日期加时间（`2026-10-14T09:30`）。
- **FileSystemPicker**：`FileSystemPicker(...)`（文件/目录选择 UI）
- **FileFormat**：`FileFormat(kind: FileFormatKind | str)` —— 将格式下拉菜单的候选项标记为某一种类的文件格式（`image`、`video`、`audio`、`threed`），以便运行该工作流的宿主能够隐藏其无法打开的格式。

关于特征的完整列表、其渲染的控件以及所管理的 `ui_options` 键，请参阅 [参数 UI 参考指南](parameter_ui_reference.md)。

**保存特征状态**：特征通过 `to_state()` 与 `apply_state()` 选择加入状态持久化。请返回与构造函数结构一致的状态，其中包含文本、数值、布尔值以及由这些值组成的列表或字典。不支持的值会被忽略并记录警告。使用默认方法的特征不会保存状态。

**接收 UI 选项写入**：实现 `state_from_ui_options()` 可将来自节点代码、编辑器或已保存文件的 `ui_options` 写入映射为 `apply_state()` 所接受的相同状态。默认行为会忽略写入，这适合没有可变状态的纯渲染键。若某次写入本会改变特征所渲染的内容，但该特征并未接受此写入，系统会记录一条日志。

## 参数辅助类 (Parameter helper constructs) (`ParameterString`, `ParameterInt`, ...) {: #parameter-helper-constructs-parameterstring-parameterint }

Griptape Nodes 在 `griptape_nodes.exe_types.param_types.*` 下提供了一组便捷的 Parameter 子类。
它们旨在让常见的参数模式变得**简单、一致且支持运行时修改**（许多辅助类将 UI 选项暴露为 Python 属性）。

### 快速参考表 (Quick reference table) {: #quick-reference-table }

| 辅助类            | 强制指定的 `type` / `output_type`             | 默认 `input_types` 行为                                | 核心 UI 便捷参数                                                                   | 说明                                                          |
| ----------------- | --------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `ParameterString` | `"str"` / `"str"`                             | `accept_any=True` → `["any"]`，带转换为 `str` 的转换器 | `markdown`, `multiline`, `placeholder_text`, `is_full_width`                       | 构造函数中的 `type`、`output_type` 与 `input_types` 参数会被忽略 |
| `ParameterBool`   | `"bool"` / `"bool"`                           | `accept_any=True` → `["any"]`，带转换为 `bool` 的转换器 | `on_label`, `off_label`                                                            | 转换常见字符串，如 `"true"/"false"`、`"yes"/"no"`             |
| `ParameterInt`    | `"int"` / `"int"`                             | `accept_any=True` → `["any"]`，带转换为 `int` 的转换器 | `step`, `slider`, `min_val`, `max_val`, `validate_min_max`                         | 根据参数添加约束特征 (Clamp/MinMax/Slider)                    |
| `ParameterFloat`  | `"float"` / `"float"`                         | `accept_any=True` → `["any"]`，带转换为 `float` 的转换器 | `step`, `slider`, `min_val`, `max_val`, `validate_min_max`                         | 根据参数添加约束特征 (Clamp/MinMax/Slider)                    |
| `ParameterDict`   | `"dict"` / `"dict"`                           | `accept_any=True` → `["any"]`，带转换为 `dict` 的转换器 | （无）                                                                             | 使用 `griptape_nodes.utils.dict_utils.to_dict()` 进行转换     |
| `ParameterJson`   | `"json"` / `"json"`                           | `accept_any=True` → `["any"]`，带转换为 JSON 的转换器  | `button`, `button_label`, `button_icon`                                            | 使用 `json_repair.repair_json()` 实现稳健的字符串 → JSON 转换 |
| `ParameterRange`  | `"list"` / `"list"`                           | `accept_any=True` → `["any"]`，带转换为 `list` 的转换器 | `range_slider` + `min_val/max_val/step`，标签                                      | 范围滑块仅在值为包含 2 个数字的列表时才有意义                 |
| `ParameterImage`  | `"ImageUrlArtifact"` / `"ImageUrlArtifact"`   | `accept_any=True` → `["any"]`（无转换）                | `clickable_file_browser`, `webcam_capture_image`, `edit_mask`, `pulse_on_run`      | 主要是 UI 便捷封装；如需类型转换请添加 converters             |
| `ParameterAudio`  | `"AudioUrlArtifact"` / `"AudioUrlArtifact"`   | `accept_any=True` → `["any"]`（无转换）                | `clickable_file_browser`, `microphone_capture_audio`, `edit_audio`, `pulse_on_run` | 主要是 UI 便捷封装；如需类型转换请添加 converters             |
| `ParameterVideo`  | `"VideoUrlArtifact"` / `"VideoUrlArtifact"`   | `accept_any=True` → `["any"]`（无转换）                | `clickable_file_browser`, `webcam_capture_video`, `edit_video`, `pulse_on_run`     | 主要是 UI 便捷封装；如需类型转换请添加 converters             |
| `Parameter3D`     | `"ThreeDUrlArtifact"` / `"ThreeDUrlArtifact"` | `accept_any=True` → `["any"]`（无转换）                | `clickable_file_browser`, `expander`, `pulse_on_run`                               | 主要是 UI 便捷封装；如需类型转换请添加 converters             |
| `ParameterButton` | `"button"` / `"str"`                          | `["str", "any"]`                                       | `label`, `variant`, `size`, `icon`, `state`, `href` / `on_click`                   | **`label` 为显示文本；`default_value` 为存储值**              |

### 辅助类的共通行为 (Shared behavior across helpers) {: #shared-behavior-across-helpers }

- 所有辅助类均会转发标准 `Parameter` 构造函数的配置项（`allowed_modes` 或 `allow_input/allow_property/allow_output`、`hide/hide_label/hide_property`、`settable`、`serializable` 等）。
- 许多辅助类默认启用 `accept_any=True`。启用后，辅助类通常会将 `input_types=["any"]` 并在最前面插入一个转换器（例如 `ParameterString` 会将任意输入转换为 `str`）。如果需要严格类型检查，请将其关闭。
- 如果同时提供了显式便捷参数（例如 `hide=True`）以及 `ui_options` 中的同名键（例如 `ui_options={"hide": False}`），**以 `ui_options` 为准**，且 Griptape Nodes 会针对该冲突发出警告。

### 辅助类详细说明 (Detailed helper notes) {: #detailed-helper-notes }

#### `ParameterString` {: #parameterstring }

- 强制指定 `type="str"` 与 `output_type="str"`。
- `accept_any=True` 会将 `None` 转换为 `""`，其余值则使用 `str(value)`。
- UI 便捷属性：`markdown`、`multiline`、`placeholder_text`、`is_full_width`（均为可在运行时设置的属性）。

#### `ParameterBool` {: #parameterbool }

- 强制指定 `type="bool"` 与 `output_type="bool"`。
- `accept_any=True` 会将常见的字符串表示（例如 `"true"`、`"yes"`、`"on"`、`"1"`）转换为 `True`，并将（`"false"`、`"no"`、`"off"`、`"0"`）转换为 `False`。
- UI 便捷属性：`on_label`、`off_label`（可在运行时设置的属性）。

#### `ParameterInt` / `ParameterFloat`（基于 `ParameterNumber`） {: #parameterint-parameterfloat-via-parameternumber }

- 强制指定数值类型的 `type` / `output_type`，并可在 `accept_any=True` 时前置添加转换器。
- `step`：存储在 `ui_options["step"]` 中并进行校验（数值必须是当前步长的整数倍）。
- `slider`、`min_val`、`max_val`、`validate_min_max`：按优先级添加以下约束特征之一：
    - 若 `slider=True`，则添加 `Slider(min_val, max_val)`
    - 若 `validate_min_max=True`，则添加 `MinMax(min_val, max_val)`
    - 若同时提供了 `min_val` 与 `max_val`，则添加 `Clamp(min_val, max_val)`
- `soft_limits`：仅在配合 `slider=True` 时有效。将滑块的范围设为软限制 —— 轨道仍跨越 `min_val`–`max_val`，但手动输入的超出范围的值会被接受而不会抛出异常。也可在运行时通过 `soft_limits` 属性进行读写。

#### `ParameterJson` {: #parameterjson }

- 强制指定 `type="json"` 与 `output_type="json"`。
- `accept_any=True` 会尝试使用 `json_repair.repair_json()` 修复/解析 JSON 字符串（同时也会尝试将非字符串输入序列化为字符串）。
- UI 便捷功能：可选的编辑器按钮（`button`、`button_label`、`button_icon`）。

#### `ParameterDict` {: #parameterdict }

- 强制指定 `type="dict"` 与 `output_type="dict"`。
- `accept_any=True` 使用 `to_dict(...)` 将常见输入转换为字典。

#### `ParameterRange` {: #parameterrange }

- 强制指定 `type="list"` 与 `output_type="list"`。
- `accept_any=True` 会将 `None` 转换为 `[]`，列表保持为列表，任何其他值转换为 `[value]`。
- UI 便捷功能：`range_slider`（嵌套的 `ui_options["range_slider"]` 对象），带有 `min_val/max_val/step` 及标签可见性选项。
- 范围滑块 UI 仅在值为恰好包含两个数值的列表时才适用。

#### `ParameterImage`（图像参数推荐使用） {: #parameterimage-recommended-for-image-parameters }

**对于图像输入/输出，请始终使用 `ParameterImage` 而非通用的 `Parameter`。** 它提供：

- 自动设置 `type="ImageUrlArtifact"` 与 `output_type="ImageUrlArtifact"`
- 内置文件浏览器、摄像头抓拍与蒙版编辑等 UI 选项
- 在所有图像处理节点之间保持一致的行为

这还能保持参数值体积小巧：`ImageUrlArtifact` 仅保存简短的 URL 字符串，而通用的替代方案 `ImageArtifact` 会将图像的完整字节载荷内联到 WebSocket 流量中，并且除非参数声明了 `serializable=False`，否则还会内联到保存的工作流中 —— 参见 [参数载荷大小](error_handling.md#parameter-payload-size)。

**基本用法：**

```python
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage

# Input image parameter
self.add_parameter(
    ParameterImage(
        name="input_image",
        tooltip="Input image for processing",
        allow_output=False,  # Input only
    )
)

# Output image parameter
self.add_parameter(
    ParameterImage(
        name="output_image",
        tooltip="Generated image result",
        allow_input=False,  # Output only
        allow_property=False,
    )
)
```

**可用的 UI 选项：**

- `clickable_file_browser`：启用用于选择图像的文件浏览器
- `webcam_capture_image`：启用摄像头抓拍
- `edit_mask`：启用蒙版编辑覆盖层
- `pulse_on_run`：图像更新时的视觉脉冲反馈

**动态可见性模式：**

针对仅在特定模型类型下才应显示的参数：

```python
def __init__(self, **kwargs) -> None:
    super().__init__(**kwargs)

    # Add image parameter (hidden by default)
    self.add_parameter(
        ParameterImage(
            name="input_image",
            tooltip="Input image for image-to-image generation",
            allow_output=False,
        )
    )

    # Initialize visibility based on default model
    self._initialize_parameter_visibility()


def _initialize_parameter_visibility(self) -> None:
    """Initialize parameter visibility based on default model."""
    model = self.get_parameter_value("model") or "default"
    if model in ["model-with-image-support", "another-model"]:
        self.show_parameter_by_name("input_image")
    else:
        self.hide_parameter_by_name("input_image")


def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Update visibility when model changes."""
    if parameter.name == "model":
        if value in ["model-with-image-support", "another-model"]:
            self.show_parameter_by_name("input_image")
        else:
            self.hide_parameter_by_name("input_image")
            self.set_parameter_value("input_image", None)  # Clear when hiding

    return super().after_value_set(parameter, value)
```

**为什么优先使用 `ParameterImage` 而非通用 `Parameter`：**

| 维度     | 通用 `Parameter`                | `ParameterImage`                     |
| -------- | ------------------------------- | ------------------------------------ |
| 类型安全 | 手动设置 `type`/`input_types`   | 自动绑定产件类型                     |
| UI 特性  | 手动配置 `ui_options`           | 内置文件浏览器、摄像头抓拍、蒙版编辑 |
| 一致性   | 因具体实现而异                  | 跨节点标准化                         |
| 维护成本 | 更多样板代码                    | 代码更少、更整洁                     |

**旧版写法（请避免使用）：**

```python
# ❌ Don't do this - use ParameterImage instead
self.add_parameter(
    Parameter(
        name="input_image",
        input_types=["ImageArtifact", "ImageUrlArtifact", "str"],
        type="ImageArtifact",
        default_value=None,
        tooltip="Input image",
        allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
        ui_options={"display_name": "Input Image"},
    )
)
```

**为什么 `ParameterImage` 更好：**

- **参数值体积小：** 声明的是 `ImageUrlArtifact` 而非 `ImageArtifact` —— 参见 [参数载荷大小](error_handling.md#parameter-payload-size)
- **标准化的类型转换逻辑：** 一致地处理 ImageArtifact、ImageUrlArtifact 与字符串输入
- **内置 UI 特性：** 文件浏览器、摄像头抓拍、蒙版编辑
- **更少样板代码：** 自动配置类型与选项
- **稳健的错误处理：** 优雅地处理各种输入格式（URL、文件路径、Data URI）

**推荐写法：**

```python
# ✅ Use ParameterImage for cleaner, more maintainable code
self.add_parameter(
    ParameterImage(
        name="input_image",
        tooltip="Input image",
        allow_output=False,
    )
)
```

`ParameterImage` 标准化了节点处理不同图像输入类型的方式，从而减少转换错误并提高可靠性。

#### `ParameterAudio` / `ParameterVideo` / `Parameter3D` {: #parameteraudio-parametervideo-parameter3d }

- 强制指定其对应的 `*UrlArtifact` 作为 `type` / `output_type`（例如 `AudioUrlArtifact`、`VideoUrlArtifact`、`ThreeDUrlArtifact`）。
- 这些辅助类主要提供 UI 选项（文件浏览器 / 录制捕获 / 编辑 / 展开器）。如果您需要将例如 `str` 转换为产件，请提供 `converters` 和/或在节点的 `before_value_set()` / `process()` 逻辑中进行处理。
- 对于这些媒体类型，请遵循与 `ParameterImage` 相同的模式。
- **音频：** `ParameterAudio` 在载荷大小方面的重要性与 `ParameterImage` 完全相同 —— `AudioArtifact`（通用替代方案）会将整个字节载荷内联到 WebSocket 流量中，并且除非参数声明为 `serializable=False`，否则还会内联到保存的工作流中；而 `AudioUrlArtifact` 仅保存简短的 URL。参见 [参数载荷大小](error_handling.md#parameter-payload-size)。
- **视频：** 不存在原始字节形式的 `VideoArtifact` 类，因此该名称没有载荷大小风险。在新节点中请声明 `VideoUrlArtifact` —— 这是实际生成的类型，而且连接类型检查会严格匹配类型名称，因此 `"VideoArtifact"` 与 `"VideoUrlArtifact"` **不可**互换。部分节点库会在 `input_types` 中同时列出两者以兼容两种写法。
- **3D：** `ThreeDArtifact` 同样保存原始字节，因此请优先使用 `ThreeDUrlArtifact`（由 `Parameter3D` 强制指定）。参见 [参数载荷大小](error_handling.md#parameter-payload-size)。

#### `ParameterButton` {: #parameterbutton }

按钮提供在点击时触发操作的交互式 UI 元素，例如更新参数、执行计算或在不同状态之间导航。

**基本属性：**

- 强制指定 `type="button"` 与 `output_type="str"`
- 默认情况下，它是**仅限属性 (property-only)** 的 UI 元素（`allow_property=True`、`allow_input=False`、`allow_output=False`）
- 接受 `href="..."`（简单链接）或 `on_click=...`（自定义回调）参数
- `label` 是按钮上展示的显示文本
- `icon` 添加视觉图标（可选）
- `icon_position` 控制图标位置（`"left"` 或 `"right"`，默认为 `"left"`）

**重要提示：** `on_click` 处理函数与 `href` 是作为参数**直接传给 `ParameterButton`** 的，而不是通过 `Button` 特征传入。

**实现模式：**

按钮必须包裹在 `ParameterButtonGroup` 容器中：

```python
from griptape_nodes.exe_types.core_types import ParameterButtonGroup
from griptape_nodes.exe_types.param_types.parameter_button import ParameterButton
from griptape_nodes.traits.button import Button, ButtonDetailsMessagePayload


class MyNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Create button group with context manager
        with ParameterButtonGroup(name="my_button_group") as button_group:
            ParameterButton(
                name="update_button",
                label="Update Date/Time",
                icon="calendar",
                on_click=self._handle_button_click,  # Pass on_click directly
            )
        self.add_node_element(button_group)

        # Add parameter that will be updated by button
        self.add_parameter(
            Parameter(
                name="display_value",
                tooltip="Value updated by button",
                type=ParameterTypeBuiltin.STR.value,
                allowed_modes={ParameterMode.PROPERTY},
                ui_options={
                    "display_name": "Display Value",
                    "readonly": True,  # Prevent manual editing
                },
                default_value="Click button to update",
            )
        )

    def _handle_button_click(
        self,
        button: Button,
        button_payload: ButtonDetailsMessagePayload,
    ) -> None:
        """Button click handler.

        Args:
            button: The Button trait instance
            button_payload: Contains click event details
        """
        # Update parameter value
        new_value = "Updated at " + datetime.now().strftime("%H:%M:%S")
        self.set_parameter_value("display_value", new_value)
```

**单个组中包含多个按钮：**

```python
with ParameterButtonGroup(name="navigation_buttons") as nav_buttons:
    ParameterButton(
        name="previous",
        label="Previous",
        icon="arrow-left",
        on_click=self._previous_item,  # Pass on_click directly
    )
    ParameterButton(
        name="next",
        label="Next",
        icon="arrow-right",
        icon_position="right",
        on_click=self._next_item,  # Pass on_click directly
    )
self.add_node_element(nav_buttons)
```

**常见用例：**

1. **更新显示值**

    ```python
    def _update_datetime(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Update datetime display when button is clicked."""
        current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.set_parameter_value("datetime_display", current_time)
    ```

1. **在项目之间导航**

    ```python
    def _next_image(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Increment index and update display."""
        current_index = self.get_parameter_value("image_index")
        self.set_parameter_value("image_index", current_index + 1)
        self._update_display()
    ```

1. **触发计算**

    ```python
    def _calculate(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Perform calculation and update result parameter."""
        input_value = self.get_parameter_value("input")
        result = self._perform_complex_calculation(input_value)
        self.set_parameter_value("result", result)
    ```

1. **重置为默认值**

    ```python
    def _reset(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Reset parameters to default values."""
        self.set_parameter_value("counter", 0)
        self.set_parameter_value("display", "")
    ```

**链接按钮（`on_click` 的替代方案）：**

用于跳转到外部 URL 的简单导航：

```python
ParameterButton(
    name="docs_link",
    label="View Documentation",
    icon="external-link",
    href="https://docs.griptape.ai",  # Pass href directly
)
```

**最佳实践：**

- 使用能清晰表明操作意图的描述性按钮标签
- 选择与操作相匹配的图标（例如日期/时间使用 `"calendar"`，导航使用 `"arrow-left"`/`"arrow-right"`）
- 保持按钮处理函数简短且专注于单一操作
- 对于只应由按钮更新的值，使用只读 (`readonly`) 参数
- 避免在按钮处理函数中直接触发耗时操作（可考虑改为设置由 `process()` 检查的标志位）
- 将相关按钮组合在同一个 `ParameterButtonGroup` 中

**常见模式：**

| 模式     | 按钮动作                 | 更新的参数类型       | 用例                       |
| -------- | ------------------------ | -------------------- | -------------------------- |
| 更新显示 | 更新只读文本参数         | `PROPERTY`（只读）   | 显示当前时间、状态、计数   |
| 导航     | 递增/递减索引值          | 隐藏的 `PROPERTY` 参数 | 图像轮播、列表浏览         |
| 切换状态 | 在不同状态之间切换       | `PROPERTY` 参数      | 启用/禁用功能              |
| 触发操作 | 设置由 `process()` 检查的标志 | 隐藏的 `PROPERTY` 参数 | 刷新数据、重新计算         |

**完整示例：**

请参阅 `example_control_node.py` 与 `image_carousel.py` 中展示以下功能的完整实现：

- 创建带图标的按钮
- 按钮组的使用
- 更新只读参数
- 处理函数的方法签名
- 导航模式
- 符合区域设置的日期时间格式化

## 容器 (Containers) {: #containers }

- **ParameterList**：拥有多个子 `Parameter` 项的容器参数（使用 `get_parameter_list_value()` 展平取值）
- **ParameterDictionary**：拥有有序键值对的容器参数（有别于作为 `dict` 类型值参数辅助类的 `ParameterDict`）
- **ParameterGroup**：用于 UI 分组

**容器语义（重要）：**

- 容器参数在引擎中表示为 `ParameterContainer` 对象。即使为空，它们也**始终为真值 (always truthy)**（重写了 `__bool__()` 以避免因过期缓存值引发的错误）。
- `ParameterList` 支持多种 UI 便捷选项（例如 `collapsed`、网格显示以及列数），这些选项会在运行时合并到 `ui_options` 中。
- `ParameterDictionary` 是键值对子项的有序集合（内部表示为列表以保持顺序）。

**`parent_container_name` 与 `parent_element_name` —— 关键区别：**

参数具有两个用途截然不同的父级指针属性：

| 属性                    | 指向对象                                                      | 用途                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `parent_container_name` | `ParameterContainer`（`ParameterList`、`ParameterDictionary`） | **所有权。** 该参数是列表/字典容器的子项。引擎将其用于 `add_parameter()`、子项清理、数值聚合以及序列化/重新加载。                      |
| `parent_element_name`   | `ParameterGroup`                                              | **UI 分组。** 该参数在节点 UI 中视觉嵌套在可折叠组下方。引擎将其用于 `add_parameter()` 位置排布、`_remove_existing_*()` 查找以及序列化/重新加载。 |

**切勿混淆两者。** 如果在本应使用 `parent_element_name` 时误用了 `parent_container_name`（反之亦然），该参数将会：

1. 出现在节点根级别，而非预期的组/容器内部
1. 在多次运行之间无法被清理（例如残留过期的输出）
1. 在保存/重新加载后无法恢复 —— 重新加载处理程序会按您指定的名称查找 `ParameterContainer` 或 `ParameterGroup`，如果类型不匹配，该参数会在应用已保存的值之前被静默丢弃

**经验法则：**

- 将参数放入 **`ParameterList`** 或 **`ParameterDictionary`** 中？ → 使用 `parent_container_name`
- 将参数放入 **`ParameterGroup`** 中进行视觉组织？ → 使用 `parent_element_name`

```python
# ✅ CORRECT: Nesting under a ParameterGroup for UI grouping
param = ParameterImage(
    name="cell_0_0",
    parent_element_name=self._grid_cells_group.name,  # ParameterGroup
    ...
)

# ❌ WRONG: Using parent_container_name for a ParameterGroup
param = ParameterImage(
    name="cell_0_0",
    parent_container_name=self._grid_cells_group.name,  # BUG: this is a ParameterGroup, not a ParameterContainer
    ...
)
```

## ParameterList 模式 (ParameterList Pattern) {: #parameterlist-pattern }

适用于接收多个同类型输入的参数：

```python
self.add_parameter(
    ParameterList(
        name="tools",
        input_types=["Tool", "list[Tool]"],
        default_value=[],
        tooltip="Connect individual tools or a list of tools",
        allowed_modes={ParameterMode.INPUT},
    )
)

# Retrieve in process method
tools = self.get_parameter_list_value("tools")  # Always returns a list
for tool in tools:
    # Process each tool
```

**优势：**

- UI 中支持多个连接点
- 自动聚合输入
- 灵活的工作流设计
- 遵循 Griptape 设计模式

**重要行为说明：** `get_parameter_list_value()` 会展平嵌套的可迭代对象并**丢弃假值项 (falsey items)**（例如 `0`、`False`、`""`、空字典/列表）。如果需要保留假值，请使用 `get_parameter_value()` 并自行处理展平逻辑。

**逐项转换：** 传入 `item_converters` 可以每次转换一个列表项，例如将文件路径转换为产件 (artifact)。无论某个项是在其自身的行中设置的，还是通过连接随整个列表传入的，它们都会对该项运行。`converters` 则在每一行上运行，并在连接向列表传入整个列表时在该列表上运行，但不会在由各行构建出的列表值上运行。

```python
from functools import partial

from griptape.artifacts import ImageArtifact, ImageUrlArtifact

from griptape_nodes.utils.artifact_normalization import normalize_artifact_input

ParameterList(
    name="images",
    input_types=["ImageUrlArtifact", "list[ImageUrlArtifact]"],
    tooltip="Images to combine",
    allowed_modes={ParameterMode.INPUT},
    item_converters=[
        partial(normalize_artifact_input, artifact_type=ImageUrlArtifact, accepted_types=(ImageArtifact,))
    ],
)
```

**行与完整列表：** 单行可以接受单个项、该项类型的 `list[...]`，或未指定元素类型的 `list`。接收到列表的行会将其中的项添加到列表中，因此列表的值是其各行的拼接结果，而 `max_items` 统计的也是这些项的数量。超出 `max_items` 的行值会被拒绝；如果某条连接传入的项数超出了可容纳的上限，该连接也会在建立之前被拒绝，并抛出指明列表名称与上限的错误。一旦列表已持有 `max_items` 个项，继续添加项的操作就会被拒绝。尚未赋值的项不计入数量。尚未运行的上游源没有可计数的项，因此超出上限的工作流会在实际运行时报错。当列表指定了具体的项类型时，即使它同时声明了 `list` 或 `list[...]` 以表示单行可接受列表，行中的列表也会将其元素逐一加入。它们的添加方式与 `get_parameter_list_value` 读取它们的方式一致：列表内部的嵌套列表会在每一层深度被展开，且 `None` 会被跳过，因此 `get_parameter_value` 与 `get_parameter_list_value` 会返回相同的项。只有当列表自身的项允许为列表时（单独声明为 `any`、`all` 或 `list`），行中的列表才会作为单个项处理。

**当已连接的列表增长超出上限时：** 当连接到设置了 `max_items` 的列表的内容总和超过 `max_items` 时（例如因为上游列表变长），该列表会保留其先前的项，同时引擎会将其 `over_limit` 设置为 `{"item_count": ..., "max_items": ...}`。编辑器会据此在列表下方显示一条“Too many items”消息（包括位于分组内部的列表）。一旦项数重新符合上限（当上游列表缩小、连接被删除或行被移除时），`over_limit` 会恢复为 `None`。在上游节点运行时、打开工作流时以及锁定或解锁节点时（锁定的节点不会运行，因此永远不会超出上限），也会对此进行检查。该状态不会随工作流保存，不会改动列表的徽标，也不会向节点添加任何元素，因此节点排布的名称与索引均保持原样。

**设置完整列表：** 没有任何连接的列表将其项保存在各行中，自身没有独立的值：读取它会根据各行构建列表。通过 `SetParameterValueRequest` 或 `self.set_parameter_value("images", [...])` 设置整个列表时，会将现有行替换为每个条目对应一行。有三种写入不会改动行：节点正在运行时进行的写入（会被记录为节点的结果）、工作流加载期间进行的写入，以及在列表或其某一行上的 `before_value_set` 或 `after_value_set` 中进行的写入（会记录一条警告日志）。请勿在这些钩子中为了转换列表项而重写列表：请使用 `item_converters`。通过连接到列表本身的连线供值的列表，会直接持有传入的完整列表。

## 将参数标记为已弃用 (Marking a Parameter Deprecated) {: #marking-a-parameter-deprecated }

当您替换某个参数时，通常不能直接删除旧参数：已保存的工作流仍会为其设置值并按名称连接到它。请保留该参数，并将其 `deprecation` 设置为指明替代参数名称的 `ParameterDeprecation`：

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterDeprecation, ParameterMode

self.add_parameter(
    Parameter(
        name="image",
        type="ImageArtifact",
        input_types=["ImageArtifact"],
        tooltip="Image to describe. Replaced by 'images'.",
        allowed_modes={ParameterMode.INPUT},
        hide=True,
        deprecation=ParameterDeprecation(replacement="images", deprecation_message="Takes several images now."),
    )
)
```

这两个字段均为可选。`replacement` 是同一节点上应当改用的参数名称。`deprecation_message` 用于说明原因或读者需要了解的任何其他信息。

辅助类（`ParameterImage`、`ParameterString` 等）与容器（`ParameterList` 等）同样接受 `deprecation`：

```python
self.add_parameter(
    ParameterImage(
        name="image",
        tooltip="Image to describe. Replaced by 'images'.",
        hide=True,
        deprecation=ParameterDeprecation(replacement="images"),
    )
)
```

`replacement` 必须指定该节点实际拥有的参数名称。如果该名称不存在，`DescribeNodeTypeRequest` 会报告一条警告并省略该节点的参数列表，因此拼写错误在首次描述该节点时就会暴露出来。

`DescribeNodeTypeRequest` 会在参数的 `deprecation` 字段上报告该信息，因此 MCP 客户端与内置聊天功能会在新工作流中忽略已弃用的参数，并改用替代参数。该信息每次创建节点时都直接来自节点代码，绝不会写入已保存的工作流文件中，因此日后修改或移除它都是安全的。

`deprecation` 仅用于标记参数。若要在编辑器中隐藏它，请使用 `hide=True`。若要将现有的值与连接迁移到替代参数，请使用 `before_value_set` 等生命周期钩子。
若要在创作者打开旧工作流时向其发出提示，请按 [已弃用模型的迁移与用户通知](execution_and_lifecycle.md#deprecated-model-migration-and-user-notification) 中的说明显示 `ParameterMessage`。
若要弃用整个节点，请改为在节点库 JSON 的节点 `metadata` 中设置 `deprecation`。

## 常见参数模式 (Common Parameter Patterns) {: #common-parameter-patterns }

### 带占位文本的搜索输入 (Search Input with Placeholder) {: #search-input-with-placeholder }

```python
Parameter(
    name="search_query",
    input_types=["str"],
    type="str",
    tooltip="Search term to find models",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={"placeholder_text": "e.g., llama, bert, stable-diffusion"},
)
```

### 全宽列表输出 (Full-Width List Output) {: #full-width-list-output }

```python
Parameter(
    name="results",
    output_type="list[dict]",
    type="list[dict]",
    tooltip="Search results with full information",
    allowed_modes={ParameterMode.OUTPUT},
    ui_options={"is_full_width": True},
)
```

### 多行文本输入 (Multiline Text Input) {: #multiline-text-input }

```python
Parameter(
    name="prompt",
    input_types=["str"],
    type="str",
    tooltip="Description of desired output",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={"multiline": True, "placeholder_text": "Describe what you want..."},
)
```

### 带文件浏览器的文件路径 (File Path with Browser) {: #file-path-with-browser }

若要让用户从磁盘选取文件或目录，请为 `str` 参数添加 `FileSystemPicker` 特征。该参数的值即为所选路径：

```python
from griptape_nodes.traits.file_system_picker import FileSystemPicker

Parameter(
    name="config_path",
    type="str",
    tooltip="Path to the configuration file",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    traits={
        FileSystemPicker(
            allow_files=True,
            allow_directories=False,
            file_extensions=[".json", ".yaml"],
        )
    },
)
```

`FileSystemPicker` 默认仅允许选择目录，因此需要文件选择器时请传入 `allow_files=True`。它还支持 `multiple`、`workspace_only`、文件大小限制以及包含/排除模式 —— 参见 [参数 UI 参考指南](parameter_ui_reference.md#traits)。

媒体参数的运作方式则不同。`ParameterImage`、`ParameterAudio`、`ParameterVideo` 与 `Parameter3D` 各自在媒体查看器中提供点击浏览上传功能（`clickable_file_browser`，默认开启），选中的文件会被上传并作为 `*UrlArtifact` 而非路径字符串传递给您的节点。处理媒体时请选用这些辅助类而非 `str` 路径 —— 参见上方的 [`ParameterImage`](#parameterimage-recommended-for-image-parameters)。

## 高级参数模式 (Advanced Parameter Patterns) {: #advanced-parameter-patterns }

### 动态参数可见性 (Dynamic Parameter Visibility) {: #dynamic-parameter-visibility }

使用 `after_value_set()` 回调构建具备上下文感知能力的 UI：

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Update parameter visibility based on model selection."""
    if parameter.name == "model":
        if value == "text-to-image":
            self.hide_parameter_by_name("input_image")
            self.show_parameter_by_name("prompt")
        elif value == "image-to-image":
            self.show_parameter_by_name("input_image")
            self.show_parameter_by_name("prompt")

    return super().after_value_set(parameter, value)
```

### 动态选项更新 (Dynamic Options Updates) {: #dynamic-options-updates }

在运行时更新参数的候选项。这些选项会作为特征状态保存：

```python
from griptape_nodes.traits.options import Options


def _update_option_choices(self, param_name: str, choices: list, default_value: str):
    """Update Options trait choices dynamically."""
    param = self.get_parameter_by_name(param_name)
    if not param:
        return

    # Traits are stored as child elements on the Parameter
    # (most commonly, you'll be updating an Options trait)
    for trait in param.find_elements_by_type(Options):
        trait.choices = choices
        break
    self.set_parameter_value(param_name, default_value)
```

### 使用 ParameterTransitionComponent 实现动态参数结构 (Dynamic Parameter Schemas with ParameterTransitionComponent) {: #dynamic-parameter-schemas-with-parametertransitioncomponent }

某些节点会暴露一个下拉菜单 —— 模型选择器、模式选择器、操作选择器 —— 其中每个选项都对应着一组截然不同的输入与输出参数。简单粗暴的做法（清空所有参数并从头重建）会破坏用户已经建立的所有连接。`ParameterTransitionComponent` 通过计算当前参数界面与新选项所需界面之间的差异 (diff) 来解决此问题，随后按参数名称采取以下四种操作之一：

- **Preserve（保留）** —— 名称在两侧均存在且签名完全一致。不做任何改动。
- **Replace（替换）** —— 名称在两侧均存在，但签名发生了变化（类型、模式或两者皆变）。组件会捕获现有的连入与连出连接，移除旧参数，添加具有新签名的新参数，然后通过 `CreateConnectionRequest` 重新分发每条捕获的连接。平台的连接处理程序会校验类型兼容性，因此在新签名下依然合法的连接会自动恢复；不再合法的连接则会被丢弃。由于重建连接走的是与新建连接完全相同的路径，数据会按正常方式重新流经连入边。
- **Remove（移除）** —— 名称在目标结构中已不存在。通过 `RemoveParameterFromNodeRequest` 移除，并清理所有相关连接。
- **Add（添加）** —— 全新的参数名称。通过调用方提供的工厂函数添加。

一律替换带来的一个结果是：被替换参数所存储的*属性*值会丢失（新的 Parameter 初始为空）。得以保留的是连接及其重新流入的值。如果节点针对某些同名同签名的情况不希望触发此行为，声明完全一致的签名即可让该参数留在保留 (preserve) 集合中。

#### 演练 —— 多模型图像生成（假设示例） (Walkthrough — Multi-model image generation (hypothetical)) {: #walkthrough-multi-model-image-generation-hypothetical }

> **关于本示例的说明。** 下方使用的 `MultiModelImageGenerator` 节点是**假设的** —— 目前 Griptape 中并不存在该节点，本演练也不是对任何已发布节点工作方式的描述。我们在此使用假设的整合节点，是因为这正是节点作者可能会*基于* `ParameterTransitionComponent` 构建的节点类型，而且它能面向创作者受众把“在不同结构之间切换”的过程讲得具体清晰。
>
> 它旨在演示类型收窄 (type narrowing) 的机制，而非关于参数类型的推荐规范。下方将 `reference_image` 的类型设为 `ImageArtifact`，纯粹是为了让 SDXL 与 SD3 之间的签名变化易于理解。真实节点应当声明 `ImageUrlArtifact` —— 参见 [参数载荷大小](error_handling.md#parameter-payload-size)。

**假设的节点。** `MultiModelImageGenerator` 有一个 **Model** 下拉菜单，提供 **FLUX**、**SDXL** 和 **Stable Diffusion 3**，外加一个表示未配置初始状态的 "— none —" 选项。所有模型共享一部分参数；每个模型又各有其专属的额外参数。以下是各模型的参数界面：

| 参数              | FLUX  | SDXL          | SD3               |
| ----------------- | ----- | ------------- | ----------------- |
| `prompt`          | str   | str           | str               |
| `width`           | int   | int           | int               |
| `height`          | int   | int           | int               |
| `seed`            | int   | int           | int               |
| `guidance`        | float | —             | —                 |
| `steps`           | —     | int           | —                 |
| `cfg_scale`       | —     | float         | —                 |
| `reference_image` | —     | **str (URL)** | **ImageArtifact** |
| `negative_prompt` | —     | —             | str               |

请注意，`reference_image` 同时出现在 SDXL 与 SD3 中，但类型不同 —— SDXL 的驱动器接受 URL 字符串，而 SD3 的驱动器接受 Griptape 原生的 `ImageArtifact`。真实的图生图 API 正是这样产生分歧的：有些需要 URL，有些需要上传的字节流，有些则需要原生产件对象。

**用户会话。** 创作者打开一个工作流。`MultiModelImageGenerator` 节点初始时未选择任何模型 —— 除了 Model 下拉菜单本身之外，其参数界面为空。

**步骤 1 —— 首次选择 (FLUX)。** 创作者选择 **FLUX**。所有 FLUX 参数（`prompt`、`width`、`height`、`seed`、`guidance`）随之出现。创作者将 `TextPrompt` 节点连接到 `prompt`，将 `ResolutionPicker` 节点连接到 `width` 与 `height`，在 `seed` 中输入 `42`，将 `guidance` 保持为默认值，然后执行渲染。

*在底层：* 组件看到“当前”集合为空，而 FLUX 的“目标”集合完整。所有 FLUX 参数都归入 `to_add`。`to_remove` 与 `to_preserve` 为空。

**步骤 2 —— 对比模型 (FLUX → SDXL)。** 创作者希望看看 SDXL 如何处理相同的提示词，于是将下拉菜单切换为 **SDXL**。

- `prompt`、`width`、`height` → `to_preserve`。连接到 `TextPrompt` 与 `ResolutionPicker` 的连线完好无损。
- `seed` → `to_preserve`。名称相同，且均为 `int`。数值 `42` 得以保留。
- `guidance` → `to_remove`。SDXL 没有该参数。
- `steps`、`cfg_scale`、`reference_image` → `to_add`。SDXL 专属的参数出现，可供创作者调节。

创作者微调了 `steps`，将 `ImageURL` 节点连接到 `reference_image`，然后执行渲染。他们在步骤 1 中设置的所有连接依然有效，无需重做任何工作。

**步骤 3 —— 签名变化 (SDXL → SD3)。** 出于对 SD3 的好奇，创作者再次切换下拉菜单。

- `prompt`、`width`、`height`、`seed` → `to_preserve`。签名未变，因此不做任何改动。
- `reference_image` → `to_replace`。两个模型都使用名称 `reference_image`，但 SDXL 接受 URL 字符串，而 SD3 接受 `ImageArtifact`。组件捕获来自 `ImageURL` 的现有连接，移除旧参数，添加 `ImageArtifact` 类型的新参数，然后通过 `CreateConnectionRequest` 重新分发捕获的连接。连接处理程序发现上游源提供的是 `str`，而新参数仅接受 `ImageArtifact`，于是拒绝该连接。最终结果：`reference_image` 以新签名存在，没有连接，随时可供创作者连接产件源（例如 `LoadImage` 节点）。
- `steps`、`cfg_scale` → `to_remove`。SD3 不使用它们。
- `negative_prompt` → `to_add`。SD3 的特有参数出现，初始为空，随时可接收输入。

类型收窄的行为完全符合创作者的直觉预期。如果 `reference_image` 原本接受 `[ImageArtifact, str]` 且连接提供的是 `ImageArtifact`，而新结构将其收窄为 `[ImageArtifact]`，那么替换路径会捕获该连接、重建参数并重新分发连接 —— 平台的连接处理程序发现 `ImageArtifact` 依然有效，连线便会自动恢复。只有不再满足类型兼容性的连接才会被丢弃。

**步骤 4 —— 清空节点（SD3 → 未选择）。** 创作者觉得这个节点不合适，从下拉菜单中选择了 "— none —"。节点所管理的一切参数全部进入 `to_remove`。`prompt`、`width`、`height`、`seed`、`reference_image`、`negative_prompt` —— 全部移除。参数界面恢复为仅剩 Model 下拉菜单。创作者可以重新开始或改用其他方案。

#### 节点作者编写的代码 (What the node author writes) {: #what-the-node-author-writes }

```python
from griptape_nodes.exe_types.param_components.parameter_transition_component import (
    ParameterTransitionComponent,
    TransitionParameter,
)

# In MultiModelImageGenerator.__init__:
self._model_params = ParameterTransitionComponent(
    self,
    manages_parameter=lambda p: p.name in self._MODEL_PARAM_NAMES,
)

# In the model-dropdown change handler:
desired = self._build_transition_parameters_for_model(selected_model)  # author's domain logic
self._model_params.transition_to(desired)
```

`_build_transition_parameters_for_model` 由节点作者自行实现 —— 组件并不关心该列表是如何计算出来的（无论来自 dataclass、配置文件、注册表还是手动编写）。它只关心最终生成的 `list[TransitionParameter]`。作者还决定了 `manages_parameter` 如何限定组件对节点参数的管辖范围（此处为一组已知的模型参数名称，排除了 Model 下拉菜单本身以及节点拥有的任何其他常驻参数）。

#### API 参考 (API reference) {: #api-reference }

**构造函数：**

```python
ParameterTransitionComponent(
    node: BaseNode,
    *,
    manages_parameter: Callable[[Parameter], bool],
)
```

- `node` —— 拥有该参数界面的节点实例。
- `manages_parameter` —— 用于识别该节点的哪些参数由此组件管理的断言函数 (predicate)。断言范围之外的所有参数均保持不动。

**`TransitionParameter` 字段：**

- `name: str` —— 参数名称，在单次 `transition_to` 调用中必须唯一。
- `allowed_modes: frozenset[ParameterMode]` —— 参数支持的模式（`INPUT`、`PROPERTY`、`OUTPUT`）。若要保留参数，必须与现有 Parameter 的 `allowed_modes` 一致。
- `input_types: frozenset[str]` —— 参数接受作为输入的类型集合，与创建后 `Parameter.input_types` 返回的结果相匹配。当底层请求未声明输入类型时，该属性会应用回退逻辑，因此请填充此字段以反映*实际生效*的签名（例如，对于使用 `output_type="X"` 构建的纯输出参数，请使用 `frozenset({"X"})`，因为 `Parameter.input_types` 会回退为 `[output_type]`）。
- `output_type: str` —— 参数发出的类型，与创建后 `Parameter.output_type` 返回的结果相匹配。对于使用 `input_types=[X, Y, Z]` 构建的纯输入参数，请使用 `X`，因为该属性会回退为第一个输入类型。
- `add_request_factory: Callable[[], AddParameterToNodeRequest]` —— 无参可调用对象，组件仅针对确实需要添加的参数调用它。通常是包装了作者构建方法的 `functools.partial`。

**`TransitionPlan` 字段：**

- `to_preserve: frozenset[str]` —— 完全保持不动的参数（名称 + 签名均匹配）。由于未分发任何请求，连接与存储的值均不受影响。
- `to_replace: frozenset[str]` —— 签名存在差异的同名参数。组件捕获了其现有连接，移除了旧 Parameter，添加了新参数，并通过 `CreateConnectionRequest` 重新分发了每条连接（平台会校验类型兼容性并拒绝不再合法的连接）。被替换参数上存储的属性值会丢失；连接值则会正常重新流入。
- `to_remove: frozenset[str]` —— 通过 `RemoveParameterFromNodeRequest` 移除的参数。
- `to_add: frozenset[str]` —— 通过 `AddParameterToNodeRequest` 添加的参数。

**签名匹配检查。** 当两个同名参数的 `allowed_modes`、`input_types` 与 `output_type` *三者全部*完全一致时，才被视为匹配。组件会从现有 Parameter 的公共属性读取这些值（与别处用于连接类型检查的访问器相同）。任何差异 —— 扩宽的输入类型列表、移除的模式、更改的输出类型 —— 都会将该参数归入替换 (replace) 集合。这是针对有效结构的恒等相等性检查，而非单向的类型兼容性检查：两个碰巧赋值兼容但声明方式不同的参数，代表着不同的结构设计意图。

#### 何时使用此组件 (When to reach for this) {: #when-to-reach-for-this }

- 单个节点的参数界面取决于**离散的用户选项**（模型选择器、模式选择器、操作选择器）。
- 用户在正常的工作流编写过程中会在不同选项之间切换，且不应在每次切换时丢失连接。

#### 何时不应使用此组件 (When NOT to reach for this) {: #when-not-to-reach-for-this }

- 您只想根据某个值**隐藏或显示**参数 —— 请使用搭配 `hide_parameter_by_name` / `show_parameter_by_name` 的 [动态参数可见性](#dynamic-parameter-visibility) 模式。
- 您只需要**更新下拉菜单的候选项** —— 请使用 [动态选项更新](#dynamic-options-updates) 模式。
- 参数集合是固定的，只有值会发生变化。

#### 与 ParameterGroup 配合使用 (Working with ParameterGroups) {: #working-with-parametergroups }

该组件按名称管理单个参数。如果您的动态界面使用了分组，请在 `add_request_factory` 中传入 `parent_element_name`，以便新添加的参数落入正确的分组中；分组的创建与清理由调用方自行处理。

### ParameterList 高级用法 (Advanced ParameterList Usage) {: #advanced-parameterlist-usage }

同时包含单个类型与列表类型以实现最大灵活性。此处的 `ImageArtifact` 条目仅用于接受来自旧工作流的连接 —— 新列表参数请针对 `ImageUrlArtifact` 进行声明（参见 [参数载荷大小](error_handling.md#parameter-payload-size)）：

```python
self.add_parameter(
    ParameterList(
        name="images",
        input_types=[
            "ImageUrlArtifact",
            "ImageArtifact",  # legacy input compatibility only
            "str",
            "list",
            "list[ImageUrlArtifact]",
            "list[ImageArtifact]",  # legacy input compatibility only
        ],
        default_value=[],
        tooltip="Input images (up to 10 images total)",
        allowed_modes={ParameterMode.INPUT},
        ui_options={"expander": True, "display_name": "Input Images"},
    )
)
```

### 由另一个列表驱动的列表 (Lists Driven by Another List) {: #lists-driven-by-another-list }

传入 `driven_by` 可让一个列表针对同一节点上另一个列表的每一行都按相同顺序持有一行。请先声明驱动列表 (driver)。如果列表指定的驱动列表尚未在节点中声明，则会引发错误。

```python
self.add_parameter(ParameterList(name="cases", type="str", tooltip="Cases", allowed_modes={ParameterMode.INPUT}))
self.add_parameter(
    ParameterList(
        name="optional_inputs",
        type="any",
        tooltip="Data to pass on for each case",
        allowed_modes={ParameterMode.INPUT},
        driven_by="cases",
        label_from_driver_value=True,
    )
)
```

当驱动列表的行发生变化时，引擎会自动添加、移除并重新排序受驱动行 (driven rows)，因此这两个列表绝不会失去同步。受驱动行根据其对应的驱动行命名，因此在驱动列表重新排序时仍能保留其值与连接。移除驱动行会一并移除其对应的受驱动行及连入其中的所有连接。直接针对受驱动列表添加、移除或重排行数据的请求会被拒绝。多个列表可以指定同一个驱动列表，而且受驱动列表也可以继续驱动其他列表。

受驱动行的名称格式为 `<driven list>_for_<driver row name>`。对于已经使用自定义行名称保存在工作流中的列表，如果切换到默认命名格式，那么在其驱动列表首次发生变化时就会丢失这些行及其值与连接。为了保留它们，请传入 `driven_row_name` —— 这是一个接收驱动行并返回受驱动行现有名称的函数。该名称在节点内必须唯一，且针对同一个驱动行每次都必须返回相同的名称。

默认情况下，受驱动行会像普通列表行一样进行编号。设置 `label_from_driver_value=True` 后，它会改为显示其驱动行的值，并在该值为空时保留编号。

若要对照驱动列表读取受驱动列表，请逐行遍历并按名称（`<driven list>_for_<driver row name>`）查找每个受驱动行。列表自身的值会跳过空行，这会导致配对发生错位。

### 控制参数在 UI 中的排列顺序 (Controlling Parameter Order in the UI) {: #controlling-parameter-order-in-the-ui }

参数按照通过 `add_parameter()` 添加的先后顺序显示在 UI 中。这对用户体验至关重要 —— 相关的参数应当按逻辑分组排列。

**问题**：像 `BaseImageProcessor` 这样的基类会在其 `__init__` 中自动添加参数（例如 `input_image`），而这可能并非您想要的顺序。

**解决方案**：直接继承 `SuccessFailureNode` 而非 `BaseImageProcessor`，从而完全掌控参数的排列顺序：

```python
from griptape_nodes.exe_types.node_types import SuccessFailureNode
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage


class ColorMatch(SuccessFailureNode):
    """Transfer colors from a reference image to a target image."""

    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Reference image FIRST - the source of the color palette
        self.add_parameter(
            ParameterImage(
                name="reference_image",
                tooltip="Reference image - the source of the color palette to transfer",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Target image SECOND - the image to modify
        self.add_parameter(
            ParameterImage(
                name="target_image",
                tooltip="Target image - the image to apply the color transfer to",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Additional parameters in desired order...
```

**何时使用此模式**：

- 语义顺序至关重要的双图像节点（参考图 → 目标图）
- 需要基类未提供的特定参数分组的节点
- 当基类的参数顺序与您的用户体验目标冲突时

**权衡**：您会失去专用基类提供的辅助方法，但能获得对节点 UI 结构的完全控制权。

### 双图像处理节点模式 (Two-Image Processing Node Pattern) {: #two-image-processing-node-pattern }

对于同时处理两张图像的节点（混合、色彩匹配、合成），请使用此模式：

```python
from typing import Any, ClassVar
from PIL import Image

from griptape.artifacts import ImageUrlArtifact
from griptape_nodes.exe_types.core_types import Parameter
from griptape_nodes.exe_types.node_types import SuccessFailureNode
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)
from griptape_nodes_library.utils.file_utils import generate_filename


class TwoImageProcessor(SuccessFailureNode):
    """Base pattern for nodes processing two images."""

    CATEGORY: ClassVar[str] = "image"

    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # First image input
        self.add_parameter(
            ParameterImage(
                name="image_a",
                tooltip="First input image",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Second image input
        self.add_parameter(
            ParameterImage(
                name="image_b",
                tooltip="Second input image",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Output image
        self.add_parameter(
            ParameterImage(
                name="output_image",
                tooltip="Processed result",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

    def _get_image_artifact(self, param_name: str) -> ImageUrlArtifact | None:
        """Convert parameter value to ImageUrlArtifact."""
        value = self.get_parameter_value(param_name)
        if value is None:
            return None
        if isinstance(value, dict):
            return dict_to_image_url_artifact(value)
        return value

    def _process_images(self) -> None:
        """Process both images and set output."""
        image_a_artifact = self._get_image_artifact("image_a")
        image_b_artifact = self._get_image_artifact("image_b")

        if not image_a_artifact or not image_b_artifact:
            return

        # Load as PIL images
        pil_a = load_pil_from_url(image_a_artifact.value)
        pil_b = load_pil_from_url(image_b_artifact.value)

        # Process images (override in subclass)
        result_pil = self._do_processing(pil_a, pil_b)

        # Save result
        filename = generate_filename(self.name, suffix="processed")
        output_artifact = save_pil_image_with_named_filename(result_pil, filename)
        self.parameter_output_values["output_image"] = output_artifact

    def _do_processing(self, image_a: Image.Image, image_b: Image.Image) -> Image.Image:
        """Override this method with actual processing logic."""
        raise NotImplementedError

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        """Trigger live preview when both images are available."""
        if parameter.name in ("image_a", "image_b"):
            image_a = self.get_parameter_value("image_a")
            image_b = self.get_parameter_value("image_b")
            if image_a and image_b:
                self._process_images()

        return super().after_value_set(parameter, value)

    def process(self) -> None:
        """Main processing entry point."""
        self._process_images()
```

**使用的核心工具函数**：

- `dict_to_image_url_artifact()`：将字典表示转换为产件
- `load_pil_from_url()`：从 URL（包括 localhost）加载 PIL Image
- `save_pil_image_with_named_filename()`：保存 PIL Image 并返回产件
- `generate_filename()`：结合节点名称生成一致的文件名
