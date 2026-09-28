# Diffusion Pipelines 扩散模型管线与本地推理加速架构

!!! warning "使用 Hugging Face 扩散模型管线节点前需完成前置环境配置"

    请参阅 [Hugging Face 集成配置指南](../../guides/integrations/hugging_face.md)，根据指引创建 Hugging Face 平台账号、申请专属 Access Token 并完成本地权重拉取与依赖环境安装，以确保节点能够全功能流畅运行。

## 节点体系概述 (What are they?)

**Diffusion Pipeline**（扩散模型管线）体系由两个高度协同的双生核心节点构成，专为高效、专业级图像与多模态生成管线设计：

- **Diffusion Pipeline Builder (管线构建器)**：负责拉取、构建、量化并常驻缓存 🤗 Diffusers 工业级扩散模型管线，供工作流中多个下游执行节点共享复用；
- **Generate Image (Diffusion Pipeline) (管线运行时生图)**：依托构建器缓存的高速管线，执行高并发或多轮次的实际图像生成。

这种模块化设计让创作者能够实现“一次加载构建，无限复用生成”，大幅消除重复载入几百吉字节（GB）模型权重的冷启动延迟，极大地释放显存利用率与推理吞吐速度。

## 支持的模型生态与供应商 (Supported Providers)

**Diffusion Pipeline Builder** 全面涵盖了当前开源界最前沿的生图、音视频与多模态模型底座：

- **Flux**：当今顶级的下一代大参数文生图模型架构（Flux.1-dev、Flux.1-schnell 等）；
- **Qwen**：通义千问多模态理解与跨模态生成生态；
- **Stable Diffusion**：主流经典开源扩散模型（SD 1.5、SD 2.1、SDXL 等）；
- **Allegro**：前沿高保真文生视频与动态视觉模型；
- **Amused**：极速轻量级的掩码图像建模架构（Masked Image Modeling）；
- **AudioLDM**：基于自然语言文本的音频与声音特效合成扩散模型；
- **WAN**：特色专用生成扩散模型；
- **Wuerstchen**：采用高度压缩隐空间的超轻量超高速扩散架构；
- **Custom**：支持完全自定义的本地管线配置与私有权重挂载。

## 典型适用场景 (When would I use it?)

在以下情况下使用这些节点：

- 在本地 GPU 或专业算力集群上直接运行各类前沿开源生成模型；
- 制作工业级艺术创作、概念设计与高画质影视分镜；
- 探索和比较不同模型架构（Flux vs. SDXL 等）的生成美学与提示词响应度；
- 在批量生成工作流中通过共享缓存管线消除反复冷启动开销；
- 探索文本生成音频（AudioLDM）或动态视频（Allegro）等多模态前沿管线。

## 使用指南 (How to use it)

### 基础工作流配置 (Basic Setup)

扩散模型管线体系遵循标准的“构建器 + 运行时”双节点协作范式：

1. **第一步：配置构建器 (Configure the Builder)**：
    - 在画布中添加 **"Diffusion Pipeline Builder"** 节点；
    - 选取目标供应商（如 Flux、Stable Diffusion 等）；
    - 配置专属模型参数（权重名称、挂载的 LoRA 适配器、显存优化策略等）；
    - 运行该构建器节点，使模型在显存与缓存中构建就绪。
2. **第二步：执行生图生成 (Generate Images)**：
    - 添加 **"Generate Image (Diffusion Pipeline)"** 运行时节点；
    - 将构建器节点的 `pipeline` 输出引脚连接至运行时的 `pipeline` 输入插槽；
    - 在运行时面板上输入 Prompt、图像物理尺寸、推理步数（Steps）与引导系数（Guidance Scale）；
    - 运行该节点即可极速产出高质量图像。

### 构建器参数规范 (Pipeline Builder Parameters)

构建器节点具备**响应式动态参数 (Dynamic Parameters)** 特性，面板选项会随选中的 Provider 自动重构：

- **provider**：选择目标模型供应商生态（Flux、Stable Diffusion 等）；
- **特定供应商参数**：模型版本拉取、多 LoRA 权重动态混合、显存优化开关；
- **pipeline**：向外输出打包好、已载入显存的管线句柄工件。

### 运行时参数规范 (Runtime Parameters)

运行时节点的属性面板同样会根据所接入的 Pipeline 动态自适应调整：

- **pipeline**：来自构建器的输入管线插槽；
- **动态生成参数**：提示词（Prompt）、负面提示词（Negative Prompt）、长宽尺寸、去噪推理步数、CFG 引导尺度；
- **output_image**：生成的全新图像工件（`ImageArtifact` 格式）；
- **seed**：用于确保结果 100% 可复现的整数随机数种子；
- **logs**：记录去噪步进与硬件调度的详细运行时日志。

## 显存优化参数深度调校 (Manual Memory Settings)

为了避免保守的自动化策略限制高端显卡的澎湃算力，构建器的 `memory_optimization_strategy`（显存优化策略）开箱**默认设为手动模式 (Manual)**。

以下深入解析手动模式下各项核心显存优化旋钮的物理机制、算力权衡与启用推荐准则：

### `attention_slicing` (注意力分块切片)

- **物理机制**：将多头自注意力计算（Attention Matrix）按切片分批串行计算，而非一次性全量并行张量展开，显著压低注意力阶段的显存峰值（Peak VRAM）。
- **权衡代价**：显存消耗降低，但牺牲了计算并发度（推理速度通常减慢 5%–20%）。
- **启用时机**：在生图过程中频繁触发 CUDA Out of Memory (OOM) 报错时启用；特别推荐显存小于 8GB 的入门级消费级显卡、统一内存小于 64GB 的 Apple Silicon (MPS) 或在纯 CPU 环境下开启。显存充裕时强烈建议保持关闭以释放极致速度。

### `vae_slicing` (VAE 潜空间解码分块)

- **物理机制**：在将隐空间 Latent 张量还原为真实 RGB 图像的最终阶段，对 VAE 解码器实施批次切片处理。
- **权衡代价**：极大幅度降低高分辨率解码时的显存瞬间峰值，计算速度开销几乎可忽略不计。
- **启用时机**：在单批次生成多张大图（Batch Size > 1），或在生成 2K/4K 超高分辨率时最终一瞬间爆显存时启用。对于单图生成而言此项几乎完全免费，强烈建议常开。

### `transformer_layerwise_casting` (逐层权重动态解算)

- **物理机制**：将庞大的 DiT Transformer（或 UNet）主体模型权重以低位宽 fp8 (`float8_e4m3fn`) 格式常驻保存在显存中，仅当特定计算层当前处于前向传播时，才瞬时将其动态升维（Upcast）至 bfloat16 进行矩阵乘法。
- **权衡代价**：相较于纯 bfloat16 节省近乎一半的 Transformer 显存占用；但逐层动态类型转换会带来轻微的计算耗时，个别模型可能伴随极微弱的精度波动。
- **启用时机**：当模型本体体积庞大（例如 Flux-dev 达到 24GB+），必须压缩权重方可在主流显卡上完全常驻，但您又不想承担整体量化质量损失时启用。若所用模型不支持该特性，节点会在日志中输出提示并优雅跳过。

### `cpu_offload_strategy` (CPU/GPU 内存分流卸载策略)

- **物理机制**：在主机内存（CPU RAM）与显卡显存（GPU VRAM）之间动态调度管线组件，打破显存物理天花板。
- **可选策略选项**：
    - **None (无卸载)**：全量组件常驻显存。推理速度极快，但显存开销最高；
    - **Model (整模型级轮替卸载)**：同一时刻仅在 GPU 中保留一个完整子模型（例如在文本编码时仅载入 Text Encoder，去噪时载入 Transformer，解码时载入 VAE），其余置于内存中按需置换。显存节省显著，耗时仅轻微增加；
    - **Sequential (逐层流水线卸载)**：极其细粒度的卸载——将 PyTorch `nn.Module` 的每一层逐个推入显存、计算完毕立即丢回内存。显存占用极低，但由于频繁的总线 PCIe 数据吞吐，耗时会大幅增加数倍。
- **选型推荐**：
    - 显存空间充裕：选 **None**；
    - 距离全量装载仅差几 GB 显存：选 **Model**；
    - 仅有 6GB–8GB 显卡却想挑战运行 24GB 巨型模型：将 **Sequential** 作为终极保底救命手段。

### `quantization_mode` (模型量化模式)

- **物理机制**：依托 `optimum-quanto` 框架，在推理前将管线各层权重离散量化为 `fp8`、`int8` 或 `int4` 位宽。
- **权衡代价**：显存占用呈断崖式下降（`int4` 体积仅为原始 bfloat16 的约四分之一）；但随着位宽降低，生成画面的艺术表现力与提示词理解度面临微弱劣化风险；且首轮启动需要执行一次性量化编译。
- **启用时机**：当即便开启卸载依然爆显存，或希望释放充沛显存以容纳更多 LoRA 权重与超大 Batch 批量时启用。通常 `fp8` 是最安全均衡的起点；非极限情况不建议直接降至 `int4`。

### 显存不足 (OOM) 时的排查与升级调优阶梯

当工作流遭遇 Out of Memory 报错时，请严格按照以下梯次依次逐项开启测试：
1. 勾选开启 **`vae_slicing`**；
2. 若依旧报错，开启 **`attention_slicing`**；
3. 若依旧报错，将 **`cpu_offload_strategy`** 切换为 **`Model`**；
4. 若依旧报错，开启 **`transformer_layerwise_casting`**；
5. 若依旧报错，启用 **`quantization_mode`** 并按阶梯下调（`fp8` $\rightarrow$ `int8` $\rightarrow$ `int4`）；
6. 终极保底手段：将 **`cpu_offload_strategy`** 调整为 **`Sequential`**。

### 拿不准时：一键切换为 Automatic (全自动模式)

若不想手动权衡复杂的底层开关，可将策略直接切换为 **Automatic**。全自动模式内嵌了硬件探测决策树（基于 `pipeline_utils.py` 中的 `_automatic_optimize_diffusion_pipeline` 算法），能够根据当前操作系统实际检测到的物理显存自动开启最佳安全配置。

## 性能调优实战指南 (Performance Optimization)

- **一处构建，多处复用 (Reuse Pipelines)**：单一构建器节点的 `pipeline` 引脚可同时分发连接给几十个下游运行时节点，彻底杜绝多次载入模型权重的开销；
- **哈希缓存自适应机制 (Cache Management)**：只要构建器参数与权重未发生变动，工作流重新触发时将直接秒级调用内存中已就绪的管线；
- **关闭中间预览加速**：在正式生产批处理中，关闭每一步的中间图像预览可大幅缩短单图推理总耗时。

## 常见问题与排查 (Common Issues)

- **缺少 Access Token**：必须在环境配置中正确填入 `HUGGINGFACE_HUB_ACCESS_TOKEN`，以便从官方 Hub 鉴权拉取受门禁保护的模型（如 Flux.1-dev 等）；
- **找不到管线缓存 (Pipeline Not Found)**：确保上游的 Pipeline Builder 节点已先于运行时节点成功执行完毕；
- **显存严重溢出**：根据上述阶梯指引，逐步调高显存优化级别或开启模型量化。
