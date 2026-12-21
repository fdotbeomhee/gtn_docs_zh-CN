# OpenEXR 算子库 (OpenEXR Library) {: #openexr-library }

专为视觉特效 (VFX) 与高动态范围 (HDR) 管线打造的专业 [OpenEXR](https://openexr.com/) 支持。支持读取 EXR 文件和帧序列、检查其内部结构、将单个部件 (parts) 或手动组装的通道显示为可查看的图像、将序列编码为预览视频，以及将图像或通道数据保存回 EXR。

- **开源代码仓库**：[griptape-ai/griptape-nodes-library-openexr](https://github.com/griptape-ai/griptape-nodes-library-openexr)
- **环境要求**：Griptape Nodes 引擎 0.104.0 或更高版本（可选配 [OpenColorIO 算子库](../opencolorio/index.md) 以实现色彩管理显示）
- **节点分类**：节点选择器中的 `EXR` 分类

## 安装与集成途径 (Installation) {: #installation }

在编辑器顶部菜单栏依次打开 **Manage → Library Management**，点击 **Add Library** 并粘贴 Git 仓库地址：

```text
https://github.com/griptape-ai/griptape-nodes-library-openexr
```

亦可通过命令行工具 CLI 极速下载：

```bash
gtn libraries download https://github.com/griptape-ai/griptape-nodes-library-openexr
```

常规的安装、更新与故障排查请参阅[节点库管理手册](../../guides/libraries.md)。

## 核心节点列表 (Nodes) {: #nodes }

| 节点 | 说明 |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Read EXR](read_exr.md) | 在单个节点中读取 EXR 文件或序列中的单帧，并输出可查看的图像以及部件和通道描述符 |
| [Load EXR](load_exr.md) | 加载 EXR 文件并将其完整结构（部件、通道、文件头属性）公开为强类型输出——默认仅读取文件头 (header-only)，因此即使面对大型多部件渲染图也极为快速 |
| [Load EXR Sequence](load_exr_sequence.md) | 扫描 EXR 序列中每一帧的文件头并输出按顺序排列的部件描述符列表，可直接用于 `ForEach` 循环 |
| [Display EXR Part](display_exr_part.md) | 将 EXR 部件渲染为带有曝光控制和显示变换（或 OCIO 色彩管理）的 8 位 RGB/RGBA PNG |
| [Display EXR Channel](display_exr_channel.md) | 将 1–4 个独立的 EXR 通道组合为 8 位显示图像，并可选在背景上进行 Alpha 合成 |
| [Save EXR](save_exr.md) | 从 8 位图像或 EXR 通道制品保存单部件 EXR，具备压缩算法、像素类型和文件头元数据控制功能 |
| [EXR Sequence to Preview](exr_sequence_to_preview.md) | 将 EXR 帧序列编码为带有曝光控制和显示变换（或 OCIO 色彩管理）的 MP4 或 MOV 预览视频 |

## 快速上手 (Quick start) {: #quick-start }

```text
Read EXR → (image output)
         ↘ part → Display EXR Part
         ↘ channels → Get From List → Display EXR Channel / Save EXR
```

1. 添加一个 **Read EXR** 节点，并将 `path` 指向 `.exr` 文件或帧模式（如 `render.####.exr`）。它会输出所选部件、图层和帧的可查看 PNG。
1. 若需完整的文件头详情或同时处理多个部件，请使用 **Load EXR** 并将其部件输出连接到 **Display EXR Part**（或将单个通道连接到 **Display EXR Channel**）。
1. 使用 **Save EXR** 将图像或通道数据重新写出为 EXR。

对于帧序列，**Load EXR Sequence** 可将逐帧数据输入到 `ForEach` 循环中进行逐帧处理，而 **EXR Sequence to Preview** 则可将整个序列编码为视频。

在编辑器显示制品预览的任何位置（例如文件浏览器），EXR 文件还会自动生成预览缩略图。

## OpenColorIO 集成 {: #opencolorio-integration }

Read EXR、Display EXR Part、Display EXR Channel 和 EXR Sequence to Preview 支持两种色彩模式：

- **`basic`** — 曝光加本地显示变换，通过 `tone_mapping` 选择：
    - `sRGB`（默认）— sRGB 传输函数。
    - `rec709` — BT.709 OETF。
    - `rec1886` — BT.1886 (gamma 2.4)。
    - `raw` — 钳制到 [0, 1]，不应用传输函数。
- **`ocio`** — 已连接的 `OCIOColorParamsArtifact`（来自 [OpenColorIO 算子库](../opencolorio/index.md)）驱动 OCIO 显示-视图 (display-view) 变换。

`basic` 变换与 Nuke 默认配置中的视图一致，并且与该查看器一样，会裁切高于 1.0 的场景值。若需色调映射视图，请使用 `ocio` 模式。

当安装了 OpenColorIO 算子库时，这些节点会自动默认为 `ocio` 模式；否则默认为 `basic`。OCIO 依赖项是可选的——没有它所有功能也能正常工作。

### 嵌入色彩配置文件 {: #embedding-a-color-profile }

如果没有配置文件，查看器会将所有 PNG 作为 sRGB 读取，因此 `rec709` 和 `rec1886` 在屏幕上的显示效果会与它们编码的内容不同。在 Read EXR、Display EXR Part 或 Display EXR Channel 上启用 `embed_color_profile`（默认关闭，仅限 `basic` 模式）可写入指明该变换的 ICC 配置文件，从而使 Photoshop 或浏览器等支持色彩管理的应用程序能够正确显示它。EXR Sequence to Preview 没有此开关：视频无法携带 ICC 配置文件，因此在 `basic` 模式下它会改为标记视频的色彩传输特性。

### 使用 `filmic` 或 `linear` 保存的工作流 {: #workflows-saved-with-filmic-or-linear }

算子库 v0.3.0 替换了 `filmic` 和 `linear` 选项。仍在 `basic` 模式下使用这两个选项的工作流会报错失败，并提示替代方案：使用 `sRGB`、使用 `raw` 获取未编码的线性输出，或使用 `ocio` 模式获取真正的色调映射视图变换。

## 算子库全局设置 (Library settings) {: #library-settings }

设置项位于引擎配置的 `openexr` 分类下。

| 设置项 | 默认值 | 说明 |
| --------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `openexr.header_only` | `true` | 当为 `true` 时，**Load EXR** 仅读取文件头（速度快）。设置为 `false` 可读取准确的逐通道像素类型，代价是将像素数据加载到内存中。Read EXR 和 Load EXR Sequence 会忽略此设置。 |
| `openexr.viewer_executable` | `""` | 外部 HDR 查看器可执行文件的完整路径（例如 `/usr/bin/djv` 或 Nuke 二进制文件）。为空时使用操作系统默认的文件关联。 |
| `openexr.viewer_args` | `""` | 在文件路径之前传递给查看器的额外命令行参数，例如 `--hdr --linear`。按照 Shell 风格的引号规则进行解析。 |

Read EXR、Load EXR、Display EXR Part 和 Display EXR Channel 均带有 **Open in external viewer** 按钮，可在配置的查看器（或操作系统默认程序）中打开源 EXR。查看器以异步非阻塞方式启动——点击该按钮绝不会阻塞画布。

## 技术支持与反馈 (Support) {: #support }

若遇到问题或有功能建议，请访问 [GitHub Issues 页面](https://github.com/griptape-ai/griptape-nodes-library-openexr/issues) 提交反馈。
