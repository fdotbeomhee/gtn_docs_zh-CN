# Display EXR Part {: #display-exr-part }

**将 EXR 部件 (part) 渲染为带有曝光控制以及显示变换或 OCIO 色彩管理的 8 位 RGB（或 RGBA）PNG 图像。**

算子所属分类：`EXR`

---

## 核心速查 (TL;DR) {: #tldr }

- 接收来自 [Load EXR](load_exr.md) 或 [Read EXR](read_exr.md) 的 `EXRPartArtifact`，自动选择 RGB 显示通道，并写出可在画布中预览的 `ImageUrlArtifact`。
- 两种色彩模式：`basic`（曝光加 `sRGB`、`rec709`、`rec1886` 或 `raw` 显示变换）和 `ocio`（已连接的 `OCIOColorParamsArtifact` 驱动 OCIO 显示-视图变换）。
- 当部件中存在 Alpha 通道 (`A`) 时，会自动包含 Alpha 通道。
- 节点运行后，可通过 **Open in external viewer** 按钮在配置的 HDR 查看器中打开源 EXR（请参阅[算子库全局设置 (Library settings)](index.md#library-settings)）。

---

## 典型工作流编排拓扑 {: #typical-workflow-position }

```text
Load EXR → [Display EXR Part] → (image output)
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/display-exr-part.png screenshot -->

---

## 输入端口规范 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `part` | `EXRPartArtifact` | 是 | 要渲染的 EXR 部件。假定为场景线性 (scene-linear) HDR 数据；不应用色域裁剪。 |
| `exposure` | `float` | 否 | 在显示变换或 OCIO 变换之前应用的曝光值（以 EV 档位为单位）。范围为 −10 到 +10，默认值为 `0.0`。 |
| `color_params` | `OCIOColorParamsArtifact` | 否 | 来自 [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)。当 `color_mode` 为 `ocio` 时必填。 |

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
| `output_file` | `str` | `display_exr.png` | 保存的目标文件名，会解析到项目的输出位置。保存位置由 `image` 携带。 |

---

## 避坑技巧与最佳实践 (Tips & pitfalls) {: #tips-pitfalls }

- **OCIO 模式需要连接 `color_params`。** 如果未连接，节点会明确报错失败——如果您没有 OCIO 配置，请将 `color_mode` 切换为 `basic`。
- **假定数据为场景线性 (scene-linear)。** 不会应用输入色域转换；如果您的 EXR 存储的是显示参考 (display-referred) 或对数 (log) 数据，请使用 OCIO 模式并指定正确的源色彩空间。
- **OCIO 错误会明确抛出。** 损坏的配置文件或无效的显示/视图会使节点报错失败，而不会静默回退到基础模式。
- **基础模式会裁切高于 1.0 的值。** 显示变换不会对高光进行色调映射；请降低 `exposure`，或使用 OCIO 模式以获得色调映射视图。

---

## 推荐延伸阅读 {: #see-also }

- [Load EXR](load_exr.md) · [Read EXR](read_exr.md) — 提供 `part` 输入。
- [Display EXR Channel](display_exr_channel.md) — 改为从单个通道组装显示图像。
- [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md) — 提供 `color_params` 输入。
