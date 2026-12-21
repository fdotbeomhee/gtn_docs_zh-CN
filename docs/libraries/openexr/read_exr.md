# Read EXR {: #read-exr }

**在单个节点中读取 EXR 文件或序列中的单帧，并输出可查看的图像以及部件 (part) 和通道 (channel) 描述符。**

类别：`EXR`

## 核心速查 (TL;DR) {: #tldr }

- 在单个节点中涵盖常见的 `Load EXR → Display EXR Part` 流程：将其指向一个文件，它就会将所选部件和图层渲染为 PNG。
- 接受单个 `.exr` 路径、帧模式（如 `render.####.exr`）或已连接的 `Sequence`（来自 **Scan Sequence**）。
- 每次运行渲染一帧。若要遍历序列，请将 **For Loop Start** 的 `index` 连接到 `frame`。
- 同时输出 `EXRPartArtifact` 和 `EXRChannelArtifact` 描述符列表。部件输出可连接到 [Display EXR Part](display_exr_part.md)；[Display EXR Channel](display_exr_channel.md) 和 [Save EXR](save_exr.md) 接受单个通道，因此请使用 [Get From List](../../nodes/lists/get_from_list.md) 从 `channels` 中提取各个通道。
- 色彩管理与 [Display EXR Part](display_exr_part.md) 相同。
- **Open in external viewer** 按钮可在配置的 HDR 查看器中打开源 EXR（请参阅[节点库设置 (Library settings)](index.md#library-settings)）。

## 典型工作流位置 {: #typical-workflow-position }

```text
[Read EXR] → (image output)
           ↘ part → Display EXR Part
           ↘ channels → Get From List → Display EXR Channel / Save EXR
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/read-exr.png screenshot -->

## 输入 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| ----------- | ----------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `str \| Sequence` | 是 | `.exr` 文件路径，或帧模式（如 `render.####.exr`）。已连接的 `Sequence` 会原样使用。 |
| `part_name` | `str` | 否 | 要读取的文件部件。对于单部件文件会自动隐藏。 |
| `layer` | `str` | 否 | 要渲染的所选部件的图层。当部件只有一个图层时会自动隐藏。 |
| `frame` | `int` | 否 | 要读取的绝对帧编号，与磁盘上的文件名匹配。对于单个文件会自动隐藏。可连接 **For Loop Start** 的 `index` 进行遍历。 |

## 参数 (Parameters) {: #parameters }

| 名称 | 类型 | 默认值 | 说明 |
| ------------- | ----- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `output_file` | `str` | `read_exr.png` | 保存的目标文件名，会解析到项目的输出位置。对于序列，帧编号会自动添加到文件名中。保存位置由 `image` 携带。 |

### 色彩管理 (Color Management) *(默认折叠)* {: #color-management-collapsed-by-default }

| 名称 | 类型 | 默认值 | 说明 |
| --------------------- | ---------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `exposure` | `float` | `0.0` | 在显示变换或 OCIO 变换之前应用的曝光值（以 EV 档位为单位）。范围为 −10 到 +10。 |
| `color_mode` | `basic \| ocio` | 如果已安装 OpenColorIO 节点库则为 `ocio`，否则为 `basic` | `basic` 使用本地显示变换；`ocio` 使用已连接的 `OCIOColorParamsArtifact`。 |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | 当 `color_mode` 为 `basic` 时的显示变换。请参阅 [OpenColorIO 集成](index.md#opencolorio-integration)。在 `ocio` 模式下隐藏。 |
| `color_params` | `OCIOColorParamsArtifact` | — | 来自 [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)。当 `color_mode` 为 `ocio` 时必填。 |
| `embed_color_profile` | `bool` | `false` | 嵌入指明该显示变换的 ICC 配置文件。在 `ocio` 模式下隐藏。 |

## 输出 (Outputs) {: #outputs }

| 名称 | 类型 | 说明 |
| ---------- | -------------------------- | ---------------------------------------------------------------------------- |
| `image` | `ImageUrlArtifact` | 当前帧的 8 位 PNG，使用所选显示变换进行编码。 |
| `part` | `EXRPartArtifact` | 所读取部件的描述符。 |
| `channels` | `list[EXRChannelArtifact]` | 所读取部件中每个通道对应的描述符列表。 |

### EXR 信息 (EXR Info) *(默认折叠)* {: #exr-info-collapsed-by-default }

| 名称 | 类型 | 说明 |
| ------------------------------ | ----- | -------------------------------------------------------- |
| `image_width` / `image_height` | `int` | 图像尺寸（以像素为单位）。 |
| `part_count` | `int` | 文件中的部件数量。 |
| `channel_count` | `int` | 所读取部件中的通道数量。 |
| `first_frame` / `last_frame` | `int` | 最小和最大帧编号；对于单个文件为 `0`。 |
| `frame_count` | `int` | 帧数量；对于单个文件为 `1`。 |

## 技巧与注意事项 {: #tips-pitfalls }

- **`part_name`、`layer` 和 `frame` 在扫描后才会显示。** 在节点读取文件并确认是否存在多个部件、图层或帧可供选择之前，它们会保持隐藏状态。
- **`frame` 是磁盘上的编号，而不是列表位置。** 对于 `render.1001.exr`–`render.1100.exr`，第 `1001` 帧是第一帧。请根据序列的首帧和末帧设置循环范围（`first_frame` 和 `last_frame` 输出会显示这些编号）。
- **超出范围的帧会被钳制 (clamped)，而不会报错失败。** 序列范围之外的 `frame` 会渲染最近的首帧或末帧；结果详情中会注明该钳制操作。但序列范围内部缺失的帧仍会报错失败。
- **`openexr.header_only` 设置不适用。** Read EXR 始终会解码所选部件的像素。若要在不加载像素的情况下检查文件头，请使用 [Load EXR](load_exr.md)。
- **每个节点仅处理一个部件。** 若要同时处理多部件文件的多个部件，请使用 [Load EXR](load_exr.md)。

## 另请参阅 {: #see-also }

- [Load EXR](load_exr.md) — 一次获取完整文件头详情和所有部件。
- [Load EXR Sequence](load_exr_sequence.md) — 用于 `ForEach` 循环的逐帧描述符。
- [Display EXR Part](display_exr_part.md) · [Display EXR Channel](display_exr_channel.md) — 将描述符渲染为可查看的图像。
