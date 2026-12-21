# 运行完全本地化的流水线 (Running a Fully Local Pipeline) {: #running-a-fully-local-pipeline }

您可以构建每个模型都在您自己的计算机上运行的工作流：使用本地大语言模型 (LLM) 处理文本，使用 Diffusion 节点库 (Diffusion Library) 处理图像和视频。提示词、生成的图像和工作流都将保留在该计算机上。本页面按顺序介绍配置过程，并链接到详细说明每个步骤的页面。

## 哪些内容需要保持在线 {: #what-stays-online }

Griptape Nodes 在运行时需要许可证会话。它会在启动时从 Griptape Cloud 或您工作室的[管理服务器 (Admin Server)](../enterprise/admin_server.md) 获取会话，并定期续期。任何工作流内容都不会参与该交换过程。[与 Griptape Cloud 通信的内容](../architecture.md#what-talks-to-griptape-cloud)列出了所有涉及通信的项。

配置阶段也需要互联网连接：安装节点库、其 Python 包以及每个模型都需要下载。一旦这些内容下载到计算机上，您就可以阻止后续下载，具体操作请参阅[配置完成后断开网络](#cut-the-network-after-setup)。

## 1. 在您的计算机上运行编辑器 {: #1-run-the-editor-on-your-machine }

如果您使用的是 Griptape Nodes 桌面版 (Griptape Nodes Desktop)，这一步已经完成：桌面应用会在您的计算机上运行编辑器，并将其直接连接到引擎。

如果您使用 `gtn` 运行引擎，请遵循[在本地运行编辑器](local_editor.md)。否则，编辑器会从 `nodes.griptape.ai` 加载，其事件也会经过 Griptape Cloud。

## 2. 配置本地 LLM {: #2-set-up-a-local-llm }

安装 [Ollama](agent/providers/ollama.md) 或 [LM Studio](agent/providers/lm_studio.md)，在其中下载一个模型，并在 **Settings → Agent Settings** 下将其添加为提供商。这两个页面都提供了详细步骤。

智能体侧边栏默认使用 Griptape Cloud，这会将您的消息发送到托管模型。在其 **Model** 下拉菜单中选择您的 Ollama 或 LM Studio 提供商下的模型，即可将消息保留在本地。在工作流中，请以同样的方式设置智能体节点 (Agent node) 的 `provider` 参数。

## 3. 安装 Diffusion 节点库 {: #3-install-the-diffusion-library }

[Diffusion 节点库 (Diffusion Library)](../libraries/diffusers/index.md) 使用 Hugging Face Diffusers 运行图像和视频模型。它需要 NVIDIA 显卡 (CUDA) 或搭载 Apple 芯片的 Mac (MPS)。

1. 打开 **Manage → Library Management**。
1. 点击 **Add Library** 并粘贴 `https://github.com/griptape-ai/griptape-nodes-library-diffusers`。
1. 点击 **Install**。

首次安装会下载 PyTorch 以及该节点库的其余依赖项，这需要一些时间。

## 4. 生成您的第一张图像 {: #4-make-your-first-image }

打开 **Text2Image** 模板。在模型下载到磁盘之前，其中的 Build Pipeline 节点会显示 **Open Model Manager to Download** 按钮。点击该按钮，等待下载完成，输入提示词并运行工作流。[Text2Image](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/workflows/Text2Image.md) 介绍了其中的每个节点。

部分模型（例如 FLUX.1 dev）受访问限制 (gated)：您需要在 Hugging Face 上接受其使用条款并添加 `HF_TOKEN`，然后模型管理器 (Model Manager) 才能下载它们。请参阅 [Hugging Face 与 Diffusers](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/hugging-face-and-diffusers.md)。

## 5. 让模型适配您的显卡 {: #5-fit-the-model-to-your-graphics-card }

图像和视频模型体积庞大，最常见的失败原因是显存不足。[Estimate Pipeline Memory](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/nodes/PipelineMemoryEstimateNode.md) 节点可以在您开始运行前告知此次运行需要多少内存。

如果模型无法装入显存，Build Pipeline 提供了用速度或质量换取显存的设置，例如量化 (quantization)、fp8 转换 (fp8 casting) 和 CPU 卸载 (CPU offload)。具体哪种有效取决于您的硬件，且 NVIDIA 显卡和 Mac 的表现有所不同。[内存设置 (Memory settings)](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/how-pipelines-work.md#memory-settings) 解释了每项设置，并给出了针对这两种硬件的起点建议。它还解释了为什么在同一会话中使用高级媒体节点库 (Advanced Media Library) 可能会导致内存耗尽。

## 配置完成后断开网络 {: #cut-the-network-after-setup }

模型下载完成后，请在启动 Griptape Nodes 之前设置 `HF_HUB_OFFLINE=1`。已缓存的模型将继续正常工作，并且不会再从 Hugging Face 获取任何内容。设置该变量期间，模型管理器无法进行搜索或下载。[阻止下载 (Block downloads)](integrations/hugging_face.md#block-downloads) 介绍了其他变化，而[使用共享或受管缓存 (Use a shared or managed cache)](integrations/hugging_face.md#use-a-shared-or-managed-cache) 介绍了如何将模型保存在网络驱动器上。

对于完全没有互联网访问权限的计算机，[离线与代理安装 (Offline and Proxy Installs)](../offline_and_proxy_installs.md#without-internet-access) 解释了如何将节点库、包和模型导入其中。

## 保持工作流本地化 {: #keeping-a-workflow-local }

工作流的本地化程度取决于其中的节点。调用托管提供商（例如 OpenAI 或 Griptape Cloud）的节点无论编辑器在哪里运行，都会将其输入发送给该提供商。请对图像和视频使用 Diffusion 节点库节点，并对文本使用设置为 Ollama 或 LM Studio 的智能体节点。

Build Pipeline 仅从采用 Diffusers 格式的 Hugging Face 仓库加载模型，因此来自模型网站的单个 `.safetensors` 检查点无法作为完整模型加载。[Hugging Face 与 Diffusers](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/hugging-face-and-diffusers.md#how-the-two-fit-together) 解释了该格式以及替代做法。
