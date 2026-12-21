# 节点库 (Node Libraries) {: #node-libraries }

节点库（Node libraries）是用于扩展 Griptape Nodes 的可安装节点包。[标准节点库 (Standard Library)](../nodes/overview.md) 默认已安装。其他所有节点库均托管在各自独立的 Git 仓库中，可通过编辑器的 **Libraries** 面板或 `gtn` CLI 进行安装。

关于安装、更新、依赖隔离以及进程隔离（process isolation）的工作原理，请参阅[节点库指南 (Libraries guide)](../guides/libraries.md)。

## 节点库文档 (Library documentation) {: #library-documentation }

每个节点库的文档（包括每个节点的独立页面）随附在该节点库自身的 `docs/` 文件夹中。从引擎 0.110.0 版本开始，这些文档会直接显示在编辑器的 **Docs** 面板中。在旧版本引擎上，您可以在 GitHub 上阅读它们。这些页面均为纯 Markdown。部分节点库（如 Diffusers）的文档也会使用同一个文件夹构建并发布在本站点上。

- **[Standard Library](https://github.com/griptape-ai/griptape-nodes-library-standard)**：默认节点：智能体、文本、图像、视频、音频、列表、字典、JSON、执行流等。默认已安装。
    [Docs 文件夹](https://github.com/griptape-ai/griptape-nodes-library-standard/tree/main/docs) | [docs/index.md](https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/index.md) | [本站中文文档](../nodes/overview.md)
- **[Diffusers](https://github.com/griptape-ai/griptape-nodes-library-diffusers)**：模块化 Diffusers 流水线。通过独立、可连接的扩散阶段构建媒体生成工作流。需要 GPU（CUDA 或 MPS）。
    [本站文档](diffusers/index.md) | [Docs 文件夹](https://github.com/griptape-ai/griptape-nodes-library-diffusers/tree/main/docs)
- **[Nuke](https://github.com/griptape-ai/griptape-nodes-library-nuke)**：从画布以无头（headless）方式运行 `.nk` 脚本，并将工作流发布为带版本管理的 Nuke gizmo。需要本地安装 Foundry Nuke 及有效许可证。
    [Docs 文件夹](https://github.com/griptape-ai/griptape-nodes-library-nuke/tree/main/docs) | [docs/index.md](https://github.com/griptape-ai/griptape-nodes-library-nuke/blob/main/docs/index.md) | [本站中文文档](nuke/index.md)
- **[OpenColorIO](https://github.com/griptape-ai/griptape-nodes-library-opencolorio)**：使用 OCIO 配置进行色彩管理，这是电影、VFX 和动画流水线的行业标准。需要 OCIO 配置文件。
    [Docs 文件夹](https://github.com/griptape-ai/griptape-nodes-library-opencolorio/tree/main/docs) | [docs/index.md](https://github.com/griptape-ai/griptape-nodes-library-opencolorio/blob/main/docs/index.md) | [本站中文文档](opencolorio/index.md)
- **[OpenEXR](https://github.com/griptape-ai/griptape-nodes-library-openexr)**：面向 VFX 和 HDR 图像工作流读取、检查、显示和保存 OpenEXR 文件及帧序列。需要引擎 0.104.0 或更高版本。
    [Docs 文件夹](https://github.com/griptape-ai/griptape-nodes-library-openexr/tree/main/docs) | [docs/index.md](https://github.com/griptape-ai/griptape-nodes-library-openexr/blob/main/docs/index.md) | [本站中文文档](openexr/index.md)

## 已收录文档的节点库 {: #documented-libraries }

| 节点库                                            | 节点数 | 用途                                                                                       | 要求                                                     |
| ------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| [Standard Library](../nodes/overview.md)          | 284    | 默认节点 —— 智能体、文本、图像、视频、音频、列表、字典、JSON、执行流等                     | 无（默认已安装）                                         |
| [Advanced Media Library](advanced_media/index.md) | 28     | 本地媒体生成与处理 —— 扩散流水线、图像/视频辅助处理、LoRA、人脸检测                        | 推荐使用 GPU；下载模型需 Hugging Face 账号               |
| [OpenColorIO](opencolorio/index.md)               | 2      | 使用 OCIO 配置进行专业色彩管理 —— 电影、VFX 和动画流水线的行业标准系统                     | OCIO 配置文件（`$OCIO` 环境变量或显式路径）              |
| [OpenEXR](openexr/index.md)                       | 7      | 面向 VFX 和 HDR 图像工作流读取、检查、显示和保存 OpenEXR 文件及帧序列                      | 引擎 0.104.0 或更高版本（可选搭配 OpenColorIO 使用）     |
| [Nuke](nuke/index.md)                             | 3      | 从画布以无头方式运行 `.nk` 脚本，并将工作流发布为带版本管理的 Nuke gizmo                   | 本地安装 Foundry Nuke 及有效许可证                       |
| [Diffusers](diffusers/index.md)                   | 19     | 模块化 🧨 Diffusers 流水线 —— 通过独立、可连接的扩散阶段构建媒体生成工作流                 | GPU（CUDA 或 MPS）                                       |

更多第一方和社区节点库可在 [Griptape Nodes 目录 (directory)](https://github.com/griptape-ai/griptape-nodes-directory) 中找到。您也可以在编辑器的 **Add Library** 模态框中通过 **Browse Community Libraries** 按钮直接浏览它们。

## 安装节点库 {: #installing-a-library }

Standard Library 会自动注册。本页面上的其他所有节点库均采用相同的方式安装：

1. 在编辑器中，打开 **Manage → Library Management**。
1. 点击 **Add Library** 并粘贴该节点库的 Git URL。
1. 点击 **Install**。引擎会克隆该仓库、将节点库的 Python 依赖安装到隔离的虚拟环境中，并注册其节点。

或者从命令行安装：

```bash
gtn libraries download <git_url>
```

每个节点库的依赖都与引擎以及其他所有节点库相互隔离，因此可以安全地组合安装任意节点库。详情请参阅[共存保障 (Coexistence guarantees)](../guides/libraries.md#coexistence-guarantees)。

## 文档组织方式 {: #how-these-docs-are-organized }

每个节点库包含：

- **概览页面** —— 节点库的功能、安装方法、前置条件（环境变量、硬件、账号）及其设置项。
- **逐节点参考页面** —— 采用统一格式，包含 TL;DR 速览、节点在工作流中的典型位置，以及输入/输出/参数表格。
