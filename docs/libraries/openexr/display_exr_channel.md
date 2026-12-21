# Display EXR Channel {: #display-exr-channel }

**将 1–4 个独立的 EXR 通道组合为 8 位 RGB 或 RGBA PNG，并可选在背景图像上进行 Alpha 合成。**

算子所属分类：`EXR`

---

## 核心速查 (TL;DR) {: #tldr }

- 每个插槽（R、G、B、A）均接受一个 `EXRChannelArtifact` 且均为可选项——通道可以来自不同的 EXR 文件或不同的部件 (parts)。
- 未连接的 RGB 插槽会填充为零；连接 A 插槽会生成 RGBA 输出，或者在连接了 `background` 时生成合成在背景之上的不透明 RGB 图像。
- 至少必须连接一个 RGB 插槽，且所有已连接的通道必须具有相同的像素尺寸。
- 色彩管理与 [Display EXR Part](display_exr_part.md) 相同：`basic` 显示变换，或通过已连接的 `OCIOColorParamsArtifact` 使用 `ocio`。

---

## 典型工作流编排拓扑 {: #typical-workflow-position }

```text
Load EXR (channel outputs) → [Display EXR Channel] → (image output)
Read EXR (channels) → Get From List → [Display EXR Channel]
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/display-exr-channel.png screenshot -->

---

## 输入端口规范 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `channel_r` | `EXRChannelArtifact` | 否 | 映射到红色平面的通道。 |
| `channel_g` | `EXRChannelArtifact` | 否 | 映射到绿色平面的通道。 |
| `channel_b` | `EXRChannelArtifact` | 否 | 映射到蓝色平面的通道。 |
| `channel_a` | `EXRChannelArtifact` | 否 | 用作 Alpha 的通道。连接后输出为 RGBA（除非合成了 `background`）。 |
| `exposure` | `float` | 否 | 在显示变换或 OCIO 变换之前应用的曝光值（以 EV 档位为单位）。范围为 −10 到 +10，默认值为 `0.0`。 |
| `color_params` | `OCIOColorParamsArtifact` | 否 | 来自 [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)。当 `color_mode` 为 `ocio` 时必填。 |
| `background` | `ImageArtifact \| ImageUrlArtifact \| str` | 否 | 用于 A-over-B 合成的背景图像。未连接 Alpha 通道时会被忽略。 |

---

## 输出端口矩阵 (Outputs) {: #outputs }

| 名称 | 类型 | 说明 |
| ------- | ------------------ | ------------------------------------------------------------------------------------------ |
| `image` | `ImageUrlArtifact` | 使用所选显示变换编码的 8 位 RGB 或 RGBA PNG，用于在画布中显示。 |

---

## 属性参数调优 (Parameters) {: #parameters }

| 名称 | 类型 | 默认值 | 说明 |
| --------------------- | ---------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `color_mode` | `basic \| ocio` | 如果已安装 OpenColorIO 算子库则为 `ocio`，否则为 `basic` | `basic` 使用本地显示变换；`ocio` 使用已连接的 `OCIOColorParamsArtifact`。 |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | 当 `color_mode` 为 `basic` 时的显示变换。请参阅 [OpenColorIO 集成](index.md#opencolorio-integration)。在 `ocio` 模式下隐藏。 |
| `embed_color_profile` | `bool` | `false` | 嵌入指明该显示变换的 ICC 配置文件，以便支持色彩管理的查看器正确显示 `rec709`/`rec1886`/`raw`。在 `ocio` 模式下隐藏。 |
| `output_file` | `str` | `display_exr_channel.png` | 保存的目标文件名，会解析到项目的输出位置。保存位置由 `image` 携带。 |

---

## 避坑技巧与最佳实践 (Tips & pitfalls) {: #tips-pitfalls }

- **至少连接一个 RGB 通道。** 仅连接 Alpha 通道而将 R、G、B 全部留空是不受支持的，会导致节点报错失败。
- **所有已连接通道的尺寸必须一致。** 混用不同分辨率的通道会导致失败——请先在上游重新缩放。
- **非常适合检查 AOV。** 将单个 AOV 通道（如 `depth` 或 `normal.x`）连接到 `channel_r` 可在红黑灰阶中将其可视化，或者将 `normal.x/y/z` 组装到 RGB 中。
- **背景合成需要 Alpha。** 除非连接了 `channel_a`，否则 `background` 输入会被静默忽略。
- **在 `basic` 模式下，背景在线性光下混合。** 背景会作为 sRGB 读取，在线性光下与 EXR 混合，然后通过相同的显示变换显示。使用 `sRGB` 时看起来没有变化；`rec709` 和 `rec1886` 会使其略有偏移，而 `raw` 会使其看起来暗得多（除非查看器应用了嵌入的配置文件）。

---

## 推荐延伸阅读 {: #see-also }

- [Load EXR](load_exr.md) — 提供通道输入。
- [Display EXR Part](display_exr_part.md) — 自动渲染完整部件。
- [Save EXR](save_exr.md) — 将组装好的通道写回 EXR 文件。
