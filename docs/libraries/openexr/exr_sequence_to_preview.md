# EXR Sequence to Preview {: #exr-sequence-to-preview }

**将 EXR 帧序列编码为 MP4 或 MOV 预览视频，并带有曝光控制以及显示变换或 OCIO 色彩管理。**

类别：`EXR`

## 核心速查 (TL;DR) {: #tldr }

- 接受一个 `Sequence`（来自 **Scan Sequence**），将每一帧转换为 8 位，并使用 ffmpeg 对结果进行编码。
- 色彩模式与 [Display EXR Part](display_exr_part.md) 相同：`basic` 显示变换，或通过已连接的 `OCIOColorParamsArtifact` 使用 `ocio`。
- 在 `basic` 模式下，会标记视频的色彩传输特性以匹配显示变换。`ocio` 输出则保持未标记状态。由于视频无法携带 ICC 配置文件，因此没有 `embed_color_profile` 开关。
- 帧转换在可配置数量的工作线程之间并行运行。

## 典型工作流位置 {: #typical-workflow-position }

```text
Scan Sequence → [EXR Sequence to Preview] → (video output)
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/exr-sequence-to-preview.png screenshot -->

## 输入 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| -------------- | ------------------------- | -------- | ------------------------------------------------------------------------------------------------------------ |
| `sequence` | `Sequence` | 是 | 来自 **Scan Sequence** 的 EXR 帧序列。 |
| `color_params` | `OCIOColorParamsArtifact` | 否 | 来自 [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)。当 `color_mode` 为 `ocio` 时必填。 |

## 参数 (Parameters) {: #parameters }

| 名称 | 类型 | 默认值 | 说明 |
| ------------------ | ---------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `frame_rate` | `float` | `24.0` | 输出帧率（以 fps 为单位）。 |
| `part_index` | `int` | `0` | 从每一帧读取的从零开始的 EXR 部件索引。 |
| `exposure` | `float` | `0.0` | 在显示变换或 OCIO 变换之前应用的曝光值（以 EV 档位为单位）。范围为 −10 到 +10。 |
| `color_mode` | `basic \| ocio` | 如果已安装 OpenColorIO 节点库则为 `ocio`，否则为 `basic` | `basic` 使用本地显示变换；`ocio` 使用已连接的 `OCIOColorParamsArtifact`。 |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | 当 `color_mode` 为 `basic` 时的显示变换。请参阅 [OpenColorIO 集成](index.md#opencolorio-integration)。在 `ocio` 模式下隐藏。 |
| `format` | `mp4 \| mov` | `mp4` | 输出容器格式。 |
| `processing_speed` | `fast \| balanced \| quality` | `balanced` | 编码速度与质量之间的权衡。 |
| `output_file` | `str` | `preview.mp4` | 保存的目标文件名，会解析到项目的输出位置。保存位置由 `video` 携带。 |

### 高级 (Advanced) *(默认折叠)* {: #advanced-collapsed-by-default }

| 名称 | 类型 | 默认值 | 说明 |
| --------- | ----- | ------- | ----------------------------------------------------- |
| `threads` | `int` | `4` | 并发帧转换工作线程数 (1–16)。 |

## 输出 (Outputs) {: #outputs }

| 名称 | 类型 | 说明 |
| ------------------ | ------------------ | ----------------------------------------------------------------------------- |
| `video` | `VideoUrlArtifact` | 编码后的预览视频。 |
| `frame_count` | `int` | 序列中的总帧数。 |
| `frames_processed` | `int` | 到目前为止已完成的帧数（包括转换失败的帧），在运行期间实时更新。 |

## 技巧与注意事项 {: #tips-pitfalls }

- **如果每一帧都转换失败，** 节点会报告单帧错误而不是 ffmpeg 错误。
- **选择 `mov` 时请重命名 `output_file`。** 文件名默认为 `preview.mp4`，不会自动随 `format` 更改。
- **`rec1886` 会被标记为 BT.709。** 视频不存在专门针对 gamma 2.4 的标记，因此播放器会将其作为 BT.709 处理。
- **`fast` 以质量换取速度。** 请将其用于快速检查，而对于要分享的预览请使用 `quality`。

## 另请参阅 {: #see-also }

- [Load EXR Sequence](load_exr_sequence.md) — 用于自定义逐帧处理的逐帧描述符。
- [Read EXR](read_exr.md) — 检查序列中的单帧。
