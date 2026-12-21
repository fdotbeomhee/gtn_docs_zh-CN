# 参数 UI 参考指南 (Parameter UI Reference) {: #parameter-ui-reference }

本页面详细介绍了您在 Python 中于 `Parameter` 上声明的配置如何映射至编辑器界面所渲染的视觉控件。共有三项要素共同决定了参数的 UI 呈现：

1. **参数的 `type`** 决定选用何种基础控件：`str` 呈现单行文本框、`bool` 呈现开关切换钮、`ImageUrlArtifact` 呈现图像查看器，以此类推。
1. **`ui_options`** 对该控件进行样式微调：将其完全隐藏、拉伸至全宽、将文本框改为多行文本区域、添加实时摄像头抓拍按钮等。
1. **特征 (Traits)** 将 UI 与行为逻辑捆绑封装：`Slider` 渲染数值滑块*同时*校验范围边界，`Options` 渲染下拉菜单*同时*约束数值必须为候选项之一。在底层，特征会自动将相应的配置键写入 `ui_options` 中——使用特征是正确设置这些配置键的官方受支持途径。

当存在对应的辅助工具时，请优先选用 [参数辅助类](parameters.md#parameter-helper-constructs-parameterstring-parameterint)（`ParameterString`、`ParameterImage` 等）与特征；仅在需要本页面列出的展示微调时才直接使用原始 `ui_options` 键。

!!! warning "未收录于文档的键属于内部私有属性"

    编辑器读取的 `ui_options` 键远多于本页面所列出的项目。任何未在此处列出（或非由特征自动输出）的键皆属编辑器内部实现细节，未来可能在不另行通知的情况下修改或移除。

## 控件选取顺序 (How the widget is chosen) {: #how-the-widget-is-chosen }

针对每个参数，编辑器按以下顺序挑选控件：

1. 若 `ui_options` 带有 `widget` 与 `library`（由 [`Widget` 特征](#traits) 设置），编辑器会从该节点库加载自定义控件。
1. 否则，参数的 `type` 会从下方表格挑选内置控件。`list[...]` 类型（无论元素类型为何）一律选用列表控件。
1. 没有映射规则的类型完全不会渲染行内控件——该参数仍会显示名称标签与连线句柄，但无法就地编辑。

## 类型与控件映射表 (Type-to-widget mapping) {: #type-to-widget-mapping }

| `type`                                                                                                                                                                                         | 控件 (Widget)                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `str`                                                                                                                                                                                          | 单行文本框（通过下方的 `ui_options` 与特征可变为多行文本框、Markdown 编辑器及选择器变体）                                    |
| `int`, `float`                                                                                                                                                                                 | 数字输入框（通过 `Slider` 特征可变为滑块；通过 `step` 设置步长）                                                             |
| `bool`                                                                                                                                                                                         | 开关切换钮 (Toggle switch)                                                                                                   |
| `json`, `JsonArtifact`                                                                                                                                                                         | JSON 查看器/编辑器                                                                                                           |
| `python`, `yaml`                                                                                                                                                                               | 语法高亮代码编辑器                                                                                                           |
| `html`, `xml`                                                                                                                                                                                  | HTML/XML 模式的代码编辑器                                                                                                    |
| `dict`                                                                                                                                                                                         | 键值对 (Key-value) 编辑器；同时承载图像/视频对比滑块（参见 [dict 选项](#dict)）                                              |
| `list`, `list[...]`                                                                                                                                                                            | 列表编辑器，为每个元素渲染一个子项控件                                                                                       |
| `button`                                                                                                                                                                                       | 可点击按钮（通过 `Button` 特征进行配置）                                                                                     |
| `Status`                                                                                                                                                                                       | 状态/消息提示块                                                                                                              |
| `UrlArtifact`                                                                                                                                                                                  | URL 链接展示                                                                                                                 |
| `ImageUrlArtifact` / `ImageArtifact`, `VideoUrlArtifact` / `VideoArtifact`, `AudioUrlArtifact` / `AudioArtifact`, `ThreeDUrlArtifact` / `ThreeDArtifact`, `SplatUrlArtifact` / `SplatArtifact` | 媒体查看器与编辑器——各自功能请参阅 [媒体查看器与编辑器](../../guides/editor/media_editors.md)                                |
| 其他任意类型                                                                                                                                                                                   | 无行内控件；仅显示标签与连线句柄                                                                                             |

`GLTFArtifact` / `GLTFUrlArtifact` 为了向后兼容仍会渲染为 3D 查看器；在新节点中请统一使用 `ThreeD` 系列类型。

## 通用 `ui_options`（适用所有类型） (Common `ui_options` (any type)) {: #common-ui_options-any-type }

| 键名                        | 效果                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------ |
| `hide`                      | 完全隐藏该参数（包含标签、控件与连线句柄）。                                         |
| `hide_label`                | 隐藏名称标签，保留控件。                                                             |
| `hide_property`             | 隐藏行内控件，保留名称标签与连线句柄。                                               |
| `display_name`              | 当需要与参数名称不同时，在 UI 中显示的标签文本。                                     |
| `is_full_width`             | 将控件横向拉伸至占满节点的完整宽度。                                                 |
| `parameter_render_location` | 参数相对于同级相邻参数的渲染位置：`"top"`（顶部）、`"in-order"`（默认）或 `"bottom"`（底部）。 |

## 按类型划分的 `ui_options` (Per-type `ui_options`) {: #per-type-ui_options }

### `str` {: #str }

| 键名               | 效果                                                       |
| ------------------ | ---------------------------------------------------------- |
| `multiline`        | 使用多行文本域替代单行文本框。                             |
| `markdown`         | 以 Markdown 格式渲染/编辑文本。                            |
| `placeholder_text` | 字段为空时显示的占位提示文本（在代码编辑器中同样生效）。   |

### `int` / `float` {: #int-float }

| 键名           | 效果                                                                                   |
| -------------- | -------------------------------------------------------------------------------------- |
| `step`         | 输入框微调器 (Stepper) 使用的步进增量；引擎也会据此校验数值。                          |
| `progress_bar` | 将数值渲染为进度条而非可编辑输入框（适用于节点汇报的数值，如 0–100）。                 |

若需带范围限制的滑块，请使用 `Slider` 特征，而非手动编写 `ui_options["slider"]`——该特征还会自动校验范围。
当范围仅用于设定滑块轨道尺寸、且允许用户手动输入超出范围的数值时，请传入 `soft_limits=True`。

### 图像类型 (Image types) {: #image-types }

| 键名                     | 效果                                                                 |
| ------------------------ | -------------------------------------------------------------------- |
| `clickable_file_browser` | 点击空白参数区域打开文件选择器；拖入或选中的文件会自动上传。         |
| `expander`               | 允许展开/折叠查看器。                                                |
| `crop` / `crop_image`    | 显示用于打开裁剪编辑器的裁剪按钮。                                   |
| `edit_mask`              | 显示用于打开 Paint Mask 蒙版编辑器的蒙版按钮。                       |
| `edit_excalidraw`        | 显示用于打开 Image Bash 的编辑按钮。                                 |
| `webcam_capture_image`   | 将缩略图替换为实时摄像头预览与抓拍按钮。                             |
| `aspect_ratio`           | 将显示区域固定为指定宽高比（例如 `"16:9"`）。                        |
| `object_fit`             | 图像填充画框的方式（CSS object-fit 值，如 `"contain"` / `"cover"`）。 |
| `hide_details`           | 隐藏缩略图下方的名称/尺寸/文件大小信息行。                           |
| `pulse_on_run`           | 节点执行期间让查看器呈现脉冲动效（同样适用于音频）。                 |

### 音频类型 (Audio types) {: #audio-types }

| 键名                       | 效果                                   |
| -------------------------- | -------------------------------------- |
| `clickable_file_browser`   | 点击浏览并上传，行为与图像一致。       |
| `microphone_capture_audio` | 显示通过麦克风录制音频的录音按钮。     |
| `pulse_on_run`             | 节点执行期间让播放器呈现脉冲动效。     |

### `dict` {: #dict }

| 键名            | 效果                                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| `compare`       | 将字典（`{"input_image_1": ..., "input_image_2": ...}`）渲染为图像对比滑块。请配合 `CompareImagesTrait` 校验结构。 |
| `video_compare` | 将字典渲染为并排视频对比播放器。                                                                                   |

### `json` {: #json }

| 键名    | 效果                                           |
| ------- | ---------------------------------------------- |
| `modal` | 在模态弹窗中打开 JSON 编辑器，而非行内展开。   |

### `list` {: #list }

| 键名        | 效果                                     |
| ----------- | ---------------------------------------- |
| `collapsed` | 初始状态下折叠列表。                     |
| `columns`   | 将列表项按指定列数的网格进行排列。       |

`ParameterList` 会自动为您设置常用的列表选项——参见 [ParameterList 模式](parameters.md#parameterlist-pattern)。

## 特征 (Traits) {: #traits }

特征位于 `griptape_nodes.traits` 中，通过参数上的 `add_trait()` 或 `traits={...}` 附加。下方表格列出了每个特征渲染的内容及其管理的 `ui_options` 键。请始终通过设置特征而非直接修改这些键来配置。特征对其管理的键具有高于存储值的优先级。无论来自节点代码、编辑器还是已保存文件，所有 `ui_options` 写入操作都会经由 [`state_from_ui_options`](parameters.md#traits) 进行路由处理。

| 特征                 | 常见适用类型        | 功能说明                                                                                                                                      | 写入的 `ui_options`                                               |
| -------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Options`            | `str`, 任意类型     | 限定在固定候选项内的下拉菜单，支持可选搜索。设置 `allow_custom=True` 时变为输入自动补全 (Typeahead)。                                         | `simple_dropdown`, `show_search`, `search_filter`, `allow_custom` |
| `MultiOptions`       | `list`              | 多选下拉菜单。                                                                                                                                | `multi_options`                                                   |
| `Slider`             | `int`, `float`      | 介于 `min_val` 与 `max_val` 之间的滑块。除非设置 `soft_limits=True`，否则超出范围的值将无法通过校验。                                         | `slider`                                                          |
| `Clamp`              | `int`, `float`, 序列 | 在赋值时将数值钳位限制在范围内。本身无独立 UI。                                                                                               | —                                                                 |
| `Button`             | `button`            | 配置按钮的标签、变体样式、尺寸与点击行为。                                                                                                    | `button_label`, `variant`, `size`, `state`, `full_width`          |
| `ColorPicker`        | `str`               | 点击打开取色器的色块；校验颜色格式（如 `"hex"` 等）。                                                                                         | `color_picker`                                                    |
| `DatePicker`         | `str`               | 用于 ISO 日期的日历选择器（`include_time=True` 可附加时间）；校验格式以及 `min`/`max` 范围。                                                  | `date_picker`                                                     |
| `FileSystemPicker`   | `str`               | 打开带过滤选项的文件/目录选择器的浏览按钮。                                                                                                   | `fileSystemPicker`                                                |
| `NumbersSelector`    | `dict`              | 最小值/最大值/步长数值范围选择器。                                                                                                            | `numbers_selector`                                                |
| `FileFormat`         | `str`               | 将值标记为特定种类的文件格式（`image`、`video`、`audio`、`threed`）。编辑器会将该键复制到 Start Flow 参数上，并由工作流结构向宿主报告。请配合 `Options` 使用。 | `file_format`                                                     |
| `CompareImagesTrait` | `dict`              | 校验对比滑块所使用的双图像字典结构（配合 `ui_options["compare"]` 使用）。                                                                     | —                                                                 |
| `Widget`             | 任意类型            | 将内置控件替换为由节点库提供的自定义控件。                                                                                                    | `widget`, `library`                                               |

关于构造函数签名与示例，请参阅 [参数参考文档中的特征章节](parameters.md#traits)。

### 当候选项仅作为输入提示时 (When the choices are only hints) {: #when-the-choices-are-only-hints }

默认情况下，`Options` 将 `choices` 视为全部合法值的集合：参数渲染为下拉菜单，列表之外的值会被强制回退为第一个候选项，且直接赋值不在列表中的项会导致校验失败。

当列表仅用于提供便利而非完整集合时，请传入 `allow_custom=True`。此时参数会渲染为文本框，在用户输入时提供匹配的候选项建议，并原样保存用户输入的任何内容：

```python
Parameter(
    name="model",
    type="str",
    tooltip="Pick a suggested model or type your own id",
    traits={Options(choices=SUGGESTED_MODELS, allow_custom=True)},
    default_value=SUGGESTED_MODELS[0],
)
```

该标志会移除转换器 (converter) 与校验器 (validator)，因此可以在运行时替换 `choices`，而不会有使节点已持有的值失效的风险。

当列表无法预知的值依然合法时，请使用此模式：例如节点发布后服务商新增的模型 ID，或用户自己的微调 (fine-tune) 模型。若未识别的值在运行时必然报错，则应保持默认行为——在前端提前拦截错误输入的下拉菜单，远胜于在工作流执行中途报错的节点。
