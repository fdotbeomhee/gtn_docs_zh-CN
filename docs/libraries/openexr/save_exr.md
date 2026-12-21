# Save EXR {: #save-exr }

**将 8 位常规图像或 EXR 通道制品保存为单部件 (single-part) EXR 文件，并在通道模式下完整保留高精度浮点数据。**

算子所属分类：`EXR`

---

## 核心速查 (TL;DR) {: #tldr }

- 支持两种写入模式：**模式 A (Mode A)** 接收 8 位的 `ImageArtifact`/`ImageUrlArtifact`，将 [0, 255] 归一化为 [0.0, 1.0] 浮点数；**模式 B (Mode B)** 接收最多四个 `EXRChannelArtifact` 插槽，并保留原始浮点精度。
- 模式 B 优先：只要连接了任何一个通道插槽，`image_in` 输入就会被忽略。
- 输出包含刚写入部件的 `EXRPartArtifact` 描述符，因此您可以直接将其连接到 [Display EXR Part](display_exr_part.md) 进行即时验证。
- 默认折叠的 **Metadata (元数据)** 分组提供常见文件头字段（所有者、时间码、注释、自定义 JSON 属性）的控制。

---

## 典型工作流编排拓扑 {: #typical-workflow-position }

```text
(image node) ─────────→ [Save EXR] → Display EXR Part / Load EXR
Load EXR (channels) ──↗
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/save-exr.png screenshot -->

---

## 输入端口规范 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `image_in` | `ImageArtifact \| ImageUrlArtifact` | 否 | 8 位图像源（模式 A）。只要连接了任何通道插槽，此项即被忽略。 |
| `channel_r` | `EXRChannelArtifact` | 否 | 作为红色平面写入的通道（模式 B）。 |
| `channel_g` | `EXRChannelArtifact` | 否 | 作为绿色平面写入的通道（模式 B）。 |
| `channel_b` | `EXRChannelArtifact` | 否 | 作为蓝色平面写入的通道（模式 B）。 |
| `channel_a` | `EXRChannelArtifact` | 否 | 作为 Alpha 平面写入的通道（模式 B）。 |

---

## 输出端口矩阵 (Outputs) {: #outputs }

| 名称 | 类型 | 说明 |
| ------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `output_part` | `EXRPartArtifact` | 已写入部件的描述符——可连接到 [Display EXR Part](display_exr_part.md) 或 [Load EXR](load_exr.md) 的下游消费节点。 |

---

## 属性参数调优 (Parameters) {: #parameters }

| 名称 | 类型 | 默认值 | 说明 |
| ------------- | ------------------------------------ | ------------ | -------------------------------------------------------------------- |
| `compression` | `ZIP \| ZIPS \| PIZ \| DWAA \| NONE` | `ZIP` | 应用于输出文件的编解码器。 |
| `pixel_type` | `HALF \| FLOAT` | `HALF` | `HALF` 为 16 位浮点数（标准）；`FLOAT` 为 32 位全精度浮点数。 |
| `output_file` | `str` | `output.exr` | 保存的目标文件名，会解析到项目的输出位置。 |

### 元数据 (Metadata) *(默认折叠)* {: #metadata-collapsed-by-default }

| 名称 | 类型 | 默认值 | 说明 |
| ----------------------------- | ------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `metadata_part_name` | `str` | `""` | 此 EXR 部件的名称。 |
| `metadata_pixel_aspect_ratio` | `float` | `1.0` | 像素宽高比。 |
| `metadata_owner` | `str` | `""` | 资产所有者。 |
| `metadata_comments` | `str` | `""` | 自由文本注释。 |
| `metadata_capture_date` | `str` | `""` | 拍摄或生成日期（例如 `2025-01-01T12:00:00`）。 |
| `metadata_software` | `str` | `""` | 创作应用程序名称。 |
| `metadata_time_code` | `str` | `""` | 剪辑时间码 (`HH:MM:SS:FF`)。 |
| `metadata_custom` | `json` | `{}` | 作为 JSON 对象的非标准文件头属性。与上述字段重复的键（作为 EXR 属性名称，如 `owner`、`comments`）即使在上述字段为空时也会被丢弃并以上述字段为准；设置由写入器拥有的键会导致节点报错失败（见下文）。 |

---

## 避坑技巧与最佳实践 (Tips & pitfalls) {: #tips-pitfalls }

- **自定义属性不能覆盖文件结构。** 如果 `metadata_custom` 设置了由写入器拥有的键（`compression`、`type`、`channels`、`dataWindow`、`displayWindow`、`tiles`、`chunkCount`、`lineOrder`、`screenWindowCenter`、`screenWindowWidth`、`chromaticities`）或者不是有效的 JSON 对象，节点会报错失败。重复的强类型字段会在结果详情中列出。
- **模式 B 优先。** 如果您本想保存 `image_in`，但某个通道插槽仍连接着连线，图像会被静默忽略——请断开通道插槽的连线。
- **8 位源不会变成 HDR。** 模式 A 只是将显示参考 (display-referred) 的 8 位数据归一化到 [0.0, 1.0]；它不会恢复高光细节。若需真正的 HDR 数据，请结合浮点通道使用模式 B。
- **对于大型主渲染图 (beauty renders)，请选择 `DWAA`。** 它是有损压缩，但体积显著减小；对于需要精确数值的数据通道（深度、法线），请保留使用 `ZIP`/`PIZ`。
- **`FLOAT` 文件的体积是 `HALF` 的两倍。** 仅在确实需要 32 位精度时（例如深度或世界空间位置通道）才使用 `FLOAT`。

---

## 推荐延伸阅读 {: #see-also }

- [Load EXR](load_exr.md) — 提供通道输入或重新读取已写入的文件。
- [Display EXR Part](display_exr_part.md) — 通过 `output_part` 预览保存的部件。
