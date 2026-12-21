# 媒体查看器与编辑器 (Media Viewers and Editors) {: #media-viewers-and-editors }

每当参数携带图像、视频、音频片段、3D 模型或高斯泼溅 (Gaussian splat) 数据时，编辑器都会将其替换为专为该媒体类型构建的查看器，而不是显示纯文本输入框。其中一些查看器同时也是编辑器——您无需离开画布即可绘制遮罩、裁剪画面或合成图层。本页将逐一介绍这些工具：它们出现在哪里、如何打开它们，以及打开后可以进行哪些操作。

使用哪种查看器取决于参数的类型：

| 参数类型                               | 查看器                                                        |
| -------------------------------------- | ------------------------------------------------------------- |
| `ImageArtifact` / `ImageUrlArtifact`   | [图像查看器](#viewing-an-image-and-its-right-click-actions)   |
| `VideoArtifact` / `VideoUrlArtifact`   | [视频播放器](#playing-and-comparing-video)                    |
| `AudioArtifact` / `AudioUrlArtifact`   | [音频播放器](#playing-audio)                                  |
| `ThreeDArtifact` / `ThreeDUrlArtifact` | [3D 模型查看器](#viewing-3d-models)                           |
| `SplatArtifact` / `SplatUrlArtifact`   | [高斯泼溅查看器](#viewing-gaussian-splats)                    |

对比滑块（图像和视频）并不是独立的参数类型——当某个节点通过单个参数暴露两个媒体值时，就会将该参数设为对比显示模式。（面向节点作者：完整的类型与控件映射关系记录在[参数 UI 参考 (Parameter UI Reference)](../../development/custom_nodes/parameter_ui_reference.md) 中。）

查看器上方显示哪些附加按钮（裁剪、遮罩、采集等）取决于节点作者在该参数上设置的选项。这无需您自行配置——它已内置在节点定义中——但这解释了为什么同一个图像参数在某个节点上显示裁剪图标，而在另一个节点上却显示遮罩图标。

## 查看图像及其右键菜单操作 (Viewing an image and its right-click actions) {: #viewing-an-image-and-its-right-click-actions }

图像参数通过标准图像查看器显示：上方是缩略图，下方显示图像的名称、尺寸和文件大小。将鼠标悬停在缩略图上会显示一个展开按钮，点击即可在灯箱 (lightbox) 中全屏打开该图像；按 **Escape** 或点击图像外部区域即可关闭。

右键点击任意图像（无论是节点中的缩略图，还是灯箱中放大的图像）都会打开包含以下操作的上下文菜单：

- **Copy image** — 将全分辨率图像以 PNG 格式复制到系统剪贴板（如果源图像是其他格式，会先重新编码为 PNG）。
- **Copy image URL** — 将图像的 URL 作为文本复制。
- **Save image** — 将全分辨率图像下载到磁盘。
- **Make thumbnail** — 将此图像设置为当前工作流的标题缩略图，即显示在工作流浏览器中的封面图。这会立即更新工作流已保存的元数据。

<!-- screenshot (#5166): right-click context menu open on an image node, showing Copy image / Copy image URL / Save image / Make thumbnail -->

## 使用滑块对比两张图像 (Comparing two images with a slider) {: #comparing-two-images-with-a-slider }

当节点通过单个对比参数暴露一对图像时，编辑器会将它们渲染为一张带有可拖曳垂直分隔线的图像：分隔线左侧是第一张图像，右侧是第二张图像。在对比区域内移动鼠标即可滑动分隔线。

悬停鼠标会显示展开按钮，点击可全屏打开相同的对比视图，两侧分别标有各自的文件名。按 Escape 即可关闭。

<!-- screenshot (#5166): image compare slider mid-drag, divider partway across the frame -->

## 裁剪图像 (Cropping an image) {: #cropping-an-image }

部分图像参数带有裁剪按钮（缩略图上方的裁剪图标），点击即可打开裁剪编辑器。在编辑器内部，拖曳覆盖层上的控制柄即可调整裁剪区域的大小，或者使用以下控制项：

- **Reset All** — 将裁剪区域重置为整张图像。
- **宽高比预设 (Aspect ratio presets)** — Square、16:9、3:2、4:3、9:16、2:3、3:4。
- **Zoom** — 10–300%，以闪烁的虚线覆盖层预览。
- **Rotation** — -180° 至 180°，带有指示正上方向的箭头指示器。
- **Crop Details** — 当前的 left/top/width/height 像素值。

**Accept & Save** 会将裁剪信息作为参数值（left、top、width、height、zoom、rotation）写入节点，而不是将其直接烘焙成新的图像文件——由节点自身在运行时负责应用裁剪。**Cancel** 则会丢弃您的更改。

<!-- screenshot (#5166): crop modal with drag handles on an image and the aspect-ratio preset buttons visible in the sidebar -->

## 绘制遮罩 (Painting a mask) {: #painting-a-mask }

启用了遮罩编辑功能的图像参数会显示一个遮罩图标；点击它会打开 Paint Mask（绘制遮罩）编辑器。您可以直接在覆盖于源图像之上的画布上进行绘制：

- **Brush** 绘制白色（显示区域）；**Erase** 绘制黑色（遮挡区域）。
- **Brush Size** 和 **Blur** 滑块控制笔触宽度和羽化柔边。按 `[` 和 `]` 键也可以在不触碰滑块的情况下快速调整画笔大小。
- **Show Mask / Show Composite** 在原始灰度遮罩与将遮罩作为透明度应用后的图像之间切换显示。
- **Invert Mask** 反转整个遮罩的黑白颜色。
- **Reset Mask** 将遮罩恢复为图像原始的 Alpha 通道。
- **Flood Fill** 使用当前工具的颜色填充整个遮罩。
- 按住 **Alt** 并拖曳可平移视图，或按住 **Alt**+滚轮滚动进行缩放；画布上方还设有专用的缩放按钮和重置视图按钮。

点击 **Apply** 保存的内容取决于该参数当前持有的内容：如果是普通图像，绘制操作会编辑该图像的 Alpha 通道并保存一张带有透明度的新图像；如果该参数已经与一个独立的遮罩配对，绘制操作则会改为编辑该遮罩并将其保存为独立的灰度文件，同时保持源图像不变。

<!-- screenshot (#5166): Paint Mask editor with a brush stroke mid-paint and the Invert/Reset/Flood Fill buttons visible in the sidebar -->

## Image Bash：合成图像与手绘图层 (Image Bash: compositing images and paint layers) {: #image-bash-compositing-images-and-paint-layers }

Image Bash 是编辑器的多层图像合成工具。部分图像参数带有铅笔图标，点击即可直接打开它；也可以从将状态存储为结构化图层数据的参数上通过 **Edit** 按钮打开同一个工具。Griptape 官方通过 Image Bash 传递图像的节点，通常使用它从多张源图像和手绘图层中拼合构建出画面构图，而不是用它就地修改单张图像。

在工具内部，每个图层要么是**图像图层 (image layer)**（您的一张源图像，可以使用画布上的变换控制柄进行移动、缩放和旋转），要么是**画笔图层 (brush layer)**（供您在上面绘画的可绘制画布）。侧边栏列出了每个图层的缩略图、可见性开关、不透明度以及用于拖曳排序的手柄；您可以重命名、删除或复制任何图层，还可以将图像图层复制为一个新的可绘制画笔图层。

绘画工具包含四种画笔类型——Pen（钢笔）、Soft（柔边笔）、Crayon（蜡笔）和 Spray（喷枪）——每种画笔都有各自的大小、颜色和不透明度，此外还为 Crayon（斑点大小、斑点密度、散布、方形比例、密度衰减）和 Spray（喷点大小、喷点密度、散布半径）提供了额外控制项。撤销/重做支持最近 50 次画笔笔触。您还可以直接在工具内调整画布尺寸并更改其背景颜色。

默认画笔和画布设置位于编辑器的 Settings 面板中——搜索“ImageBash”即可找到对应的设置卡片。在那里修改默认值仅会影响此后新打开的 Image Bash 会话。

<!-- screenshot (#5166): Image Bash open with several image layers and a brush layer in the sidebar, transform handles visible on the selected layer -->

## 播放与对比视频 (Playing and comparing video) {: #playing-and-comparing-video }

视频参数使用精确到帧的播放器：支持逐帧步进、正向或反向播放，以及在标记帧之间快速跳转。键盘快捷键与屏幕上的控制按钮功能一致：`←`/`→` 逐帧步进，`j`/`k`/`l` 分别对应倒放、暂停和正放。如果节点还暴露了帧选择参数，时间轴上会显示您可以添加（按 `.` 添加当前帧）、拖曳或清除的标记点，按 `n`/`m` 可跳转到上一个/下一个标记点。

底部控制栏显示播放帧率 FPS（可编辑，并带有恢复视频原生帧率的按钮）、当前帧/总帧数、静音开关和音量。可展开的 **Video Details** 面板会报告视频尺寸、文件大小、格式、编解码器、宽高比、时长和帧率。**Enlarge** 会在更大的对话框中打开播放器；**Fullscreen** 按钮则使用浏览器的全屏模式。

视频对比参数会将两个视频并排显示，并带有与图像对比相同的可拖曳分隔线，两个视频保持逐帧同步，同时提供一个开关供您选择播放哪一侧的音轨。

右键点击视频可执行 **Copy video URL** 和 **Save video**。

<!-- screenshot (#5166): video player with the frame timeline and markers visible, one marker being dragged -->

## 播放音频 (Playing audio) {: #playing-audio }

音频参数渲染为波形图，下方配有播放控制项：播放/暂停、已播放时长/总时长、静音开关和音量滑块。在波形图上的任意位置点击并拖曳即可跳转到对应位置。

## 从网络摄像头或麦克风采集 (Capturing from a webcam or microphone) {: #capturing-from-a-webcam-or-microphone }

启用了网络摄像头采集的图像参数在您授予摄像头访问权限后，会在原本显示缩略图的位置显示实时相机预览；点击相机按钮即可拍摄一张静态照片并上传，用抓拍的图像替换实时预览。点击重拍按钮可以重新拍摄。

启用了麦克风采集的音频参数会在波形图旁边显示一个录制按钮。点击它即可开始录音——按钮会变成正在计时的计时器——再次点击即可停止；录音会自动编码并上传。点击垃圾桶图标可清除已采集的录音，以便重新录制。

这两项功能都需要您授予浏览器摄像头或麦克风权限；如果拒绝访问，组件将显示错误消息而不是采集控制项。

## 查看 3D 模型 (Viewing 3D models) {: #viewing-3d-models }

3D 模型参数会在交互式查看器中打开：左键拖曳可环绕旋转视角 (orbit)，滚轮滚动可缩放，右键拖曳可平移。支持的格式包括 glTF/GLB（包括 Draco 压缩网格）、OBJ、FBX、DAE、3DS、STL 和 PLY；USDZ 文件仅在采用纯文本 USDA 变体时才能加载预览——由 Rodin 或 Apple QuickLook 等工具导出的二进制 USDC 文件无法直接预览，但文件本身仍会正常保存并可供下载。不自带材质的格式（如 STL、PLY、纯 OBJ）会自动应用默认的中性材质，以便清晰呈现立体几何形态。

将鼠标悬停在查看器上并点击展开图标即可全屏打开同一个模型，打开期间模型会缓慢自动旋转。按 Escape 或点击关闭按钮即可退出。

<!-- screenshot (#5166): 3D model viewer with an orbited glTF model and the expand icon visible on hover -->

## 查看高斯泼溅 (Viewing Gaussian splats) {: #viewing-gaussian-splats }

Splat 参数（`.splat` 和 `.ksplat` 文件）使用与 3D 模型查看器相同的环绕旋转/缩放相机控制方式，但通过高斯泼溅 (Gaussian splatting) 渲染器而不是三角网格进行渲染。点击展开图标可全屏打开该 splat 视图；按 Escape 或点击关闭按钮即可退出。

## 从图像加载工作流 (Loading a workflow from an image) {: #loading-a-workflow-from-an-image }

Griptape Nodes 可以将工作流的节点图嵌入到它导出为缩略图的 PNG 文件内部。将此类 PNG 文件拖放到画布上，如果编辑器检测到嵌入的工作流元数据，它会询问您希望如何处理该图像，而不是仅仅添加一个普通图像节点：

- **Add Image** — 将其当作普通图像对待，并根据它创建一个常规的图像加载节点。
- **Add Nodes from Workflow** — 将生成该图像的节点添加到您当前的工作流中，同时导入引用的节点库、静态文件以及它所依赖的任何子工作流。您可以在提交前展开对话框中的节点、节点库和依赖项列表，预览即将添加的内容。

如果一次拖放多个 PNG 文件，系统会弹出同一对话框的批量处理版本：它会告知您拖放的图像中有多少张带有工作流元数据，并将您的选择（作为图像添加，或从工作流添加节点）一次性应用到所有图像。不带嵌入元数据的图像无论您选择哪个选项，始终都会作为普通图像节点添加。

由 Griptape Nodes 0.102.0 或更早版本导出的 PNG 文件目前仍可加载，但后续版本将停止读取它们。请重新导出此类图像以保持其工作流可加载。由 0.103.0 或更高版本导出的 PNG 无法在 0.102.0 或更早版本中加载其工作流。

<!-- screenshot (#5166): the "Workflow found in image" dialog with "Add Nodes from Workflow" selected and the node/library lists expanded -->
