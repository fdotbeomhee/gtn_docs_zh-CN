# 资产与输出管理 (Assets and Outputs) {: #assets-and-outputs }

当工作流中的节点生成图像、视频、音频片段或任何其他文件时，该文件必须保存在磁盘上的某个位置并能被编辑器访问，以便您预览和下载。本页说明这些文件默认保存在何处、如何更改保存位置，以及如何将外部文件导入工作流（通过上传或拖放）。

## 生成文件的保存位置 (Where generated files go) {: #where-generated-files-go }

节点不会将文件写入硬编码的路径。每次保存都通过您的**项目 (project)** 进行：项目定义了一组命名目录（`inputs`、`outputs`、`temp` 等）以及一组称为**场景策略 (situations)** 的命名文件保存规则，用于决定特定类型的文件保存在哪个目录以及如何命名。在默认项目配置下，具体表现为：

- 节点的渲染输出（图像、渲染视频、生成的音频）通过 [`save_node_output`](projects/situations.md#save_node_output) 场景策略保存到项目的 `outputs` 目录中。
- 您拖入编辑器或从项目外部复制的文件通过 [`copy_external_file`](projects/situations.md#copy_external_file) 场景策略保存到 `inputs` 目录中。
- 节点在处理期间写入并在事后清理的临时暂存文件会进入 `temp` 目录。
- 编辑器为您生成的缩略图和预览图像会进入隐藏的 `.griptape-nodes-previews` / `.griptape-nodes-thumbnails` 文件夹。

这些路径均未硬编码在引擎内部——它们来自项目配置，项目文件可以将其中任何一个指向其他位置（共享驱动器、不同的子文件夹、按平台区分的路径），或者更改同名文件已存在时的处理方式。请参阅[目录 (Directories)](projects/directories.md) 查看完整的命名目录列表，参阅[场景策略 (Situations)](projects/situations.md) 了解每种文件遵循的保存规则，并参阅[项目 (Project)](projects/index.md) 了解如何自定义所有配置。

<!-- screenshot (#5166): the default project's folder layout in a file manager, with inputs and outputs visible -->

## 缩略图精度 (Thumbnail precision) {: #thumbnail-precision }

引擎在启动时选择其标准缩略图后端，并以 INFO 级别在日志中记录其名称。安装有 OpenImageIO 时会优先使用 OpenImageIO，否则使用 Pillow；该选择在重启前保持不变。安装 `griptape-nodes-engine[openimageio]` 即可启用 OpenImageIO。应用打包是独立更新的，因此应用的依赖声明决定了是否安装该扩展依赖项。

使用 OpenImageIO 时，标准缩略图生成器会在 PNG 预览中保留 16 位源图像精度。JPEG 和 WebP 预览使用 8 位通道。预览的格式决定了它是否能保留源图像的位深。包括普通 PNG 保存在内，PNG 工作流元数据会在不重新编码像素的情况下写入，原始文件保持不变。

标准缩略图通过引擎的常规文件读取操作读取源字节。OpenImageIO 会将它们复制到项目 `temp` 目录下的私有子目录中进行解码和编码；Pillow 则在内存中进行解码和编码。源文件和预览暂存文件会在渲染后删除，预览字节通过引擎的常规文件写入操作保存。

标准缩略图和 OpenImageIO 圆角预览会在解码像素前检查存储的源图像尺寸。`max_thumbnail_source_pixels` 默认为 `178956970`，与之前的 Pillow 拒绝阈值一致。该设置可以降低任一后端的上限。Pillow 还会强制执行其自身的像素上限，因此将该设置提高到超过该上限需要安装 OpenImageIO。请安装 `griptape-nodes-engine[openimageio]` 并重启引擎以选择该后端。仅当您的计算机有足够内存时才提高该设置。该限制统计的是数据窗口 (data-window) 像素数，并不限制编码后的源字节数、通道数、位深或总处理内存。源字节在此项检查前已缓冲到内存中。

启用 `auto_inject_workflow_metadata` 时，PNG 缩略图会包含工作流元数据。默认情况下会丢弃源 PNG 文本，这与之前的缩略图行为一致。将 `preserve_source_metadata_in_thumbnails` 设置为 `true` 可保留源文本，包括创作者备注和源工作流字段。保留的文本在 PNG 文本大小限制内会对长值使用压缩，并保留 Unicode。当前工作流元数据会替换匹配的键；仅存在于源文件中的字段会保留下来，因此预览可以同时包含源溯源信息和当前溯源信息。此设置仅适用于标准 PNG 缩略图中的 PNG 源文本，且独立于 `auto_inject_workflow_metadata`。如果 OpenImageIO 能够解码图像但其源文本已损坏，缩略图仍会正常渲染。启用源文本保留功能时，引擎会记录一条警告。普通 PNG 保存仍保持其现有的元数据策略。缩略图写入仅在编码和编解码器验证成功后才会替换之前的预览，因此写入失败时之前的预览依然可用。

透明图像在调整大小时会按 Alpha 通道对颜色进行加权，因此完全透明像素中隐藏的颜色不会在可见边缘产生暗边或杂色边缘。

灰度图像也会生成 WebP 和 JPEG 预览。WebP 保留灰度透明度；JPEG 在恢复直通颜色 (straight colour) 后移除透明度，而不会合成到新背景上。PNG 保留灰度通道和透明度。OpenImageIO 使用声明的 Alpha 通道处理不透明度，并在存在颜色通道时省略深度 (depth) 通道。额外通道仍保留在原始文件中。

<a id="generator-level-format-support"></a>

### 标准缩略图源格式 (Standard thumbnail source formats) {: #standard-thumbnail-source-formats }

安装 OpenImageIO 后，当对应扩展名的读取器已安装时，`GeneratePreviewRequest` 和 `GeneratePreviewFromDefaultsRequest` 可以从 OpenEXR、Radiance HDR、DPX 和 PFM 等格式生成标准缩略图。内置的 `Image` 提供程序和对 `OpenImageIOThumbnailGenerator` 的直接调用共享一份显式的源扩展名列表。仅当某个扩展名的读取器已安装时才会声明支持该扩展名。Pillow 标准缩略图继续支持 PNG、JPEG、GIF、BMP、WebP、TIFF 和 TGA。

OpenImageIO 提供程序从第一个图像头部读取源元数据。预览元数据会报告裁剪后 EXR 的显示窗口 (display window) 尺寸并计入图像方向。它会报告 OpenImageIO 的色彩空间标签，若标签不存在则报告 `Unknown`。项目目录路由保持其现有的格式支持。

对于由 OpenImageIO 新增支持的格式（如 EXR），如果注册了专用提供程序，自动预览和元数据会使用该专用提供程序。针对 `Image` 提供程序的显式请求仍使用 OpenImageIO。如果源元数据后端发生了变化，缓存的预览会在下一次允许重新生成的请求中重新生成。后续工作在 [#6180](https://github.com/griptape-ai/griptape-nodes-engine/issues/6180) 中跟踪。

对于 OpenImageIO 标准缩略图和圆角预览，EXR 输出会显示显示窗口，从而保留裁剪渲染的位置和比例，并排除过扫描 (overscan) 区域。缺失的像素会根据源通道显示为黑色或透明，包括整个图像位于显示窗口之外的情况。诸如 EXR 和 HDR 之类的场景线性 (scene-linear) 源图像会使用内置色彩配置转换为 sRGB。不受支持的色彩空间（如相机对数 DPX）会保留其像素值并产生警告。原始文件保持不变。

OpenImageIO 标准缩略图和圆角预览会保留透明 BMP 和 ICO 图像以及 DXT2 或 DXT4 DDS 纹理的源颜色。PNG 和 WebP 保留透明度。标准 JPEG 缩略图会丢弃透明度，而圆角 JPEG 预览则会合成到白色背景上。对于动态 WebP，两个生成器都会使用第一帧在完整画布上呈现的样子（包括其透明区域）。

### 圆角图像预览生成 (Rounded Image Preview Generation) {: #rounded-image-preview-generation }

安装 OpenImageIO 后，内置的 `Image` 提供程序会使用 OpenImageIO 生成圆角预览。圆角预览可以读取与 OpenImageIO 标准缩略图相同的源格式，在安装相应读取器时包括 OpenEXR、Radiance HDR 和 DPX。未安装 OpenImageIO 时，圆角预览仍使用 Pillow。

OpenImageIO 在 PNG 和 WebP 圆角预览中保留源透明度，并在写入 PNG 时保留 16 位源图像的 16 位精度。仅包含 Alpha 通道的 OpenEXR 文件会以该文件的透明度渲染为黑色。JPEG 预览会合成到白色背景上。当紧邻透明区域的亮边调整大小时，JPEG 背景保持白色。OpenImageIO 圆角 JPEG 预览中的无效浮点采样在渲染前会被视为零。预览生成器名称、设置和缓存行为保持不变。缓存的预览在重新生成前保持其现有外观。

OpenImageIO 圆角预览会省略源文本、EXIF、GPS 和 XMP。当前工作流元数据仍会根据 `auto_inject_workflow_metadata` 添加。

OpenImageIO 标准和圆角 PNG 预览会保留兼容的嵌入式 ICC 配置文件及其颜色值。JPEG 和 WebP 预览会将带有配置文件的颜色转换为 sRGB。如果预览无法使用某个配置文件，引擎会记录警告并使用源色彩空间标签或常规默认设置进行渲染。

### 已知的 OpenImageIO 预览限制 (Known OpenImageIO preview limitations) {: #known-openimageio-preview-limitations }

在直通 Alpha (straight-alpha) JPEG 2000 (`.jp2`) 图像以及部分 DDS、SGI 和 RLA 图像的半透明区域中，标准缩略图和圆角预览可能会出现颜色发白的情况。OpenImageIO 3.2.2 无法可靠地报告这些文件如何将颜色与 Alpha 一起存储。预览对这些布局保持现有的解释方式。原始文件保持不变。

## 编辑器如何预览和下载文件 (How the editor previews and downloads files) {: #how-the-editor-previews-and-downloads-files }

当引擎需要向您展示文件或让您下载文件时，它不会直接向浏览器返回原始文件系统路径，而是生成一个 URL。对于工作区内部的文件，这通常是直接指向本地静态文件服务器的 URL（默认为 `http://localhost:8124/workspace/...`）。对于任何其他路径——工作区外部的路径、`file://` 路径或像 `{outputs}/render.png` 这样的宏路径——引擎会按需签发一个短期的预签名下载 URL。无论哪种方式，底层机制都是相同的：编辑器请求 URL，引擎根据文件实际所在的位置解析该 URL，然后浏览器使用该 URL 获取或下载文件。您无需自己管理这些 URL；它们是按需生成的，并非长期有效，也不应在会话外部共享。

对于自行解码文件的引擎 API 客户端，`ReadFileRequest(return_raw_bytes=True)` 会返回带有 MIME 元数据且无文本编码的原始字节。它会跳过文本解码和缩略图转换。省略 `return_raw_bytes` 则保持现有的读取行为。

您可能还会在工作区中看到一个 `staticfiles` 文件夹（确切名称由 `static_files_directory` 设置指定）。它属于早期版本的旧保存路径，大多数节点已不再使用（它们改为通过上文所述的项目系统目录保存），但通过引擎静态文件 API 保存的文件仍会存放在那里。

## 向工作流上传文件 (Uploading files into a workflow) {: #uploading-files-into-a-workflow }

将外部文件（参考照片、源视频、音频片段）导入工作流的过程正好相反：您将文件拖到节点上，或使用节点的文件选择器，编辑器就会将其上传到项目中。文件的落盘位置由项目的 [`copy_external_file`](projects/situations.md#copy_external_file) 场景策略决定。在默认项目下，文件会进入 `inputs` 目录，并在文件扩展名可识别时归入按类型划分的子文件夹（`images`、`videos`、`audio`、`text`）；如果同名文件已存在，新上传的文件会添加编号后缀（如 `photo_001.png`）而不是覆盖原有文件。

<!-- screenshot (#5166): dragging a file onto a node's file parameter, showing the drop target highlighted -->

在底层，这是一个两步交接过程，而不是浏览器直接访问您的文件系统：编辑器先向引擎请求上传 URL，然后通过 PUT 请求将文件字节发送到该 URL。

## 相关页面 (Related pages) {: #related-pages }

- [目录 (Directories)](projects/directories.md) — 命名目录（`inputs`、`outputs`、`temp` 等）的完整列表以及如何自定义其路径。
- [场景策略 (Situations)](projects/situations.md) — 节点写入的每类文件背后的保存规则（文件去向、重名冲突处理方式）。
- [序列 (Sequences)](projects/sequences.md) — 将包含连续编号输出文件的目录（`render.0001.exr`、`render.0002.exr`……）作为单个有序集合重新读入。
- [宏 (Macros)](projects/macros.md) — 场景策略用于构建文件路径的路径模板语法（`{outputs}/{file_name_base}.{file_extension}`），方便您自定义文件保存位置。
- [配置参考 (Configuration Reference)](../reference/configuration_reference.md) — 具体的配置项（`static_files_directory`、`workspace_directory` 等）及其默认值和环境变量覆盖规则。
