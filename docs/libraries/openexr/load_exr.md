# Load EXR {: #load-exr }

**加载 EXR 图像文件，并将其全貌结构——多层部件 (Parts)、通道 (Channels) 以及文件头元数据属性——解构暴露为强类型输出端口；出厂默认采用免读像素机制。**

算子所属分类：`EXR`

---

## 核心速查 (TL;DR) {: #tldr }

- 出厂默认采用纯文件头扫描模式（由全局设置 `openexr.header_only` 控制），因此即便是体积庞大、包含几十个图层的多层电影级渲染帧，也能在毫秒内完成结构剖析；
- 扫描完成后，节点会自动在属性面板中动态构建 **Parts (图层分块)** 与 **Channels (通道列表)** 专属分组：每个分层映射为一个 `EXRPartArtifact`，每个物理通道映射为一个 `EXRChannelArtifact`；
- 可将图层输出端口接入 [Display EXR Part](display_exr_part.md)，或将原生物理通道连接至 [Display EXR Channel](display_exr_channel.md) 乃至 [Save EXR](save_exr.md)；
- 面板内置 **Open in external viewer** 按钮，可直接调起本机绑定的专业 HDR 播放器对原文件进行实况监视。

---

## 典型工作流编排拓扑 {: #typical-workflow-position }

```text
[Load EXR 节点] → [Display EXR Part 节点] → (标准图像输出端口)
                ↘ [Display EXR Channel 节点] / [Save EXR 节点]
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/load-exr.png screenshot -->

---

## 输入端口规范 (Inputs) {: #inputs }

| 端口名称 | 数据类型 | 是否必填 | 详细功能与业务规范说明 |
| :--- | :--- | :--- | :--- |
| `file_path` | `str` | 是 | 指向本地磁盘中 `.exr` 实体文件的物理绝对路径（支持波浪号展开与宏插值）。 |

---

## 输出端口矩阵 (Outputs) {: #outputs }

| 端口名称 | 数据类型 | 详细功能与业务规范说明 |
| :--- | :--- | :--- |
| `image_width` / `image_height` | `int` | 根据 Data Window (数据视窗) 计算出的有效像素分辨率宽度与高度。 |
| `part_count` / `channel_count` | `int` | 文件中包含的总分层数 (Parts) 与总物理通道数 (Channels)。 |
| `compression` | `str` | 压缩算法标识，例如 `ZIP_COMPRESSION`、`PIZ_COMPRESSION`、`DWAA_COMPRESSION`、`DWAB_COMPRESSION` 等。 |
| `storage_type` | `str` | 底层像素瓦片存储架构：`scanlineimage` (扫描线)、`tiledimage` (分块)、`deepscanline` (深度扫描线)、`deeptiled` (深度瓦片)。 |
| `pixel_aspect_ratio` | `float` | 像素宽高比（用于非正方形像素变形宽银幕画幅还原）。 |
| `data_window` / `display_window` | `str` | 视窗坐标边界字符串：`"xmin,ymin - xmax,ymax"`。 |
| `time_code` | `str` | 影视时间码字符串，格式为 `HH:MM:SS:FF`（若未编码则输出空）。 |
| `software` | `str` | 创建该资产的源软件签名（例如 `Nuke 15.0`、`Houdini`、`Blender` 等）。 |
| `owner` | `str` | 资产所有者或制作人员签名。 |
| `chromaticities` | `str` | 色度坐标 JSON 字典，包含红绿蓝三原色与白平衡坐标：`red_x/y`, `green_x/y`, `blue_x/y`, `white_x/y`。 |
| `custom_attributes` | `str` | 文件头中包含的所有非标专有元数据的 JSON 序列化字符串。 |
| `parts` | `list[EXRPartArtifact]` | 当前文件所包含的所有分层结构的完整描述符清单。 |

此外，扫描完成后还会自动生成以下动态分组：

- **Parts** — 每个部件对应一个 `EXRPartArtifact` 输出端口，内部包含该部件专属的各个通道输出（在单部件文件中会自动隐藏，此时通道直接显示在 Channels 组中）。
- **Channels** — 每个原始通道对应一个 `EXRChannelArtifact` 端口，带有名称、像素类型和采样信息（仅限单部件文件）。通道按图层分组，并在每个图层内将 `R`、`G`、`B`、`A` 排在最前面（与 [Display EXR Channel](display_exr_channel.md) 一致），而不是按照文件中的字母顺序排列。

---

## 避坑技巧与最佳实践 (Tips & pitfalls) {: #tips-pitfalls }

- **在仅文件头 (header-only) 模式下，像素类型可能读取为近似值。** 如果您需要准确的逐通道像素类型，请将 `openexr.header_only` 设置改为 `false`；代价是在扫描时会将像素数据加载到内存中。
- **多部件文件会隐藏扁平的 Channels 组。** 对于多部件渲染图，逐通道输出会收纳在各自部件的分组内部。
- **若需快速查看，请使用 [Read EXR](read_exr.md)。** 它无需单独的显示节点即可直接输出可查看的图像。
- **对于帧序列，请使用 [Load EXR Sequence](load_exr_sequence.md)。** 它会为每一帧输出一个部件描述符。
- **下游节点采用延迟惰性加载 (Lazy Loading)。** 显示和保存节点会自行从描述符制品中读取像素数据，因此仅文件头扫描不会限制您在下游可以执行的操作。

---

## 推荐延伸阅读 {: #see-also }

- [Display EXR Part](display_exr_part.md) · [Display EXR Channel](display_exr_channel.md) — 将部件或通道渲染为可查看的图像。
- [Save EXR](save_exr.md) — 将通道数据写回 EXR。
