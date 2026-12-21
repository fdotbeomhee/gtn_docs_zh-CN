# 管理模型与节点库 (Managing Models and Libraries) {: #managing-models-and-libraries }

部分节点会在本地运行 AI 模型，需要先将模型文件下载到磁盘上才能运行；还有一些节点来自您尚未安装的节点库。这两者都可以在编辑器的 **Manage** 菜单中，通过 **Model Management** 和 **Library Management** 窗口进行管理。本页将涵盖这两个窗口。

<!-- screenshot (#5166): the Manage menu open, showing Model Management and Library Management items -->

有关节点库背后的核心概念——各个节点库的安装如何彼此隔离、节点库的节点在何处执行，以及出现问题时该如何处理——请参阅[节点库 (Libraries)](../libraries.md)。本页主要介绍这两个管理窗口本身的操作。

## 模型管理 (Model Management) {: #model-management }

打开 **Manage → Model Management** 即可搜索、下载和清理模型。

此窗口中的所有功能也可以在终端中通过 `gtn models` 命令完成（搜索、下载、列出、删除以及查看下载状态）——请参阅 [CLI 参考文档](../../reference/command_line_interface.md#models)。

<!-- screenshot (#5166): the Model Management window with the search box, filter chips, and a couple of installed models listed -->

### 搜索模型 (Searching for a model) {: #searching-for-a-model }

在搜索框中输入内容，系统会在您输入的同时实时搜索 Hugging Face 上的匹配模型。匹配结果会显示在搜索框下方的下拉菜单中，列出每个模型的 ID、说明（如果有）、下载量、点赞数以及部分标签；您已经安装的模型会标有 **Installed**。点击某个结果即可选中它——随后该字段会显示该模型的大小（待引擎查询完毕后）以及在 Hugging Face 上打开该模型的链接。

如果您已经知道确切的模型 ID，可以直接输入它，而无需搜索并从下拉菜单中选择。

### 下载模型 (Downloading a model) {: #downloading-a-model }

选中模型后，点击 **Download**。下载会在后台开始——您可以继续工作、关闭窗口或切换到 Library Management，下载将在后台继续进行。

### 跟踪进度 (Tracking progress) {: #tracking-progress }

**Downloads** 部分列出了所有正在进行和最近完成的下载任务，每个任务都带有一个状态徽章：

| 状态            | 含义                                                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Downloading** | 正在下载。显示进度条、已完成的 GB 数与总大小，以及完成百分比。                                                                               |
| **Completed**   | 已完成；进度条变为绿色填满状态。                                                                                                             |
| **Failed**      | 下载未完成。条目下方会显示错误消息（如果是由于权限问题导致的，还会包含 Hugging Face 访问申请链接——详见下文[受限模型](#gated-models-need-a-token)）。 |

使用列表上方的 **All / Downloads / Models** 筛选标签，可以将列表范围缩小为仅显示活动下载或仅显示已安装的模型。

### 取消下载 (Cancelling a download) {: #cancelling-a-download }

点击仍在下载中的条目上的垃圾桶图标即可取消下载。系统会先弹出一个 **Cancel Download** 确认对话框——点击 **Keep Downloading** 会返回继续下载，点击 **Cancel Download** 则会停止下载并移除未完成的下载记录。

<!-- screenshot (#5166): the Cancel Download confirmation dialog -->

### 删除模型 (Deleting a model) {: #deleting-a-model }

**Installed Models** 部分列出了您已经下载的所有模型及其本地路径和大小。点击垃圾桶图标即可移除模型。系统会先弹出 **Delete Model** 对话框进行确认——删除操作是永久性的，会从本地存储中移除文件，并且任何依赖该模型的工作流都将无法运行，直到您重新下载该模型或将工作流指向另一个模型。

<!-- screenshot (#5166): the Delete Model confirmation dialog -->

### 受限模型需要访问令牌 (Gated models need a token) {: #gated-models-need-a-token }

Hugging Face 上的部分模型是受限模型 (gated models)——您需要先在模型的页面上申请访问权限，并且在 Griptape Nodes 中配置好 Hugging Face 访问令牌后才能下载它们。如果尚未配置令牌，Model Management 窗口顶部会显示一条横幅说明解决方法：在 Hugging Face 上创建一个令牌，然后在 **Settings → API Keys & Secrets** 下将其添加为 `HF_TOKEN`。点击横幅上的链接可直接跳转到该设置页面。

有关完整操作指南（包括如何申请特定受限模型的访问权限），请参阅[使用 Hugging Face 的节点设置指南](../integrations/hugging_face.md)。

## 节点库管理 (Library Management) {: #library-management }

打开 **Manage → Library Management** 即可安装、更新和移除节点库。在终端中，`gtn libraries download <git-url>` 和 `gtn libraries sync` 涵盖了安装和更新操作——请参阅 [CLI 参考文档](../../reference/command_line_interface.md#libraries)。

<!-- screenshot (#5166): the Library Management window with the filter bar and a few installed libraries listed -->

顶部的筛选栏允许您按名称搜索已安装的节点库，并使用 **All / Updates / Errors** 筛选标签缩小列表范围——**Errors** 是查找加载失败节点库的最快方式。筛选标签旁边的两个图标按钮可让您**检查所有节点库的更新**或仅**刷新**列表。

点击任意节点库所在的行即可将其展开，查看其说明、Git 远程仓库地址和引用（针对通过 Git 安装的节点库），以及引擎在加载它时报告的任何问题。

### 安装节点库 (Installing a library) {: #installing-a-library }

点击 **Add Library** 打开 **Add Library** 对话框。粘贴 Git URL（例如托管社区节点库的 GitHub 仓库地址）并点击 **Install**。

<!-- screenshot (#5166): the Add Library dialog with a Git URL entered and Advanced Options expanded -->

在实际克隆仓库之前，编辑器会先检查该仓库并向您显示确认信息，包含该节点库的名称、说明、版本和节点数量，因此如果它不是您期望的节点库，您可以随时取消返回。

**Advanced Options**（URL 字段下方的展开项）允许您设置：

- **Branch / Tag / Commit** — 安装指定的 Git 引用，而不是仓库的默认分支。
- **Download Directory** — 如果您不想使用默认的节点库目录，可以指定将该节点库克隆到哪个目录。点击文件夹图标可浏览选择目录。

不确定该安装什么？点击表单下方的 **Browse Community Libraries** 可打开一份精选社区节点库目录，您可以从中复制 URL 并粘贴回上方的输入框中。

如果目标目录中已经存在内容（例如同一节点库此前的安装内容，或不相关的文件），系统会弹出确认提示询问是否覆盖。覆盖操作具有破坏性：它会删除该目录下的所有现有内容（包括 Git 检出目录中任何未提交的修改），并将其替换为新安装的内容。当您更新包含本地修改的节点库时，也会看到相同的覆盖确认提示。

### 更新节点库 (Updating a library) {: #updating-a-library }

展开带有 Git 远程仓库的节点库并点击 **Check for Updates**，即可将其与远程仓库进行比对。如果有可用更新，该行上会出现一个 **Update** 按钮（当引擎获知目标版本号时，按钮上会标明版本号，例如 **Update to 1.4.0**）；点击该按钮即可拉取更新。如果某个更新处于暂缓期——新发布的版本需要经过最短冷却时间后才会开放更新，以免您拉取到几分钟前刚发布的版本——该行会显示距离可更新还剩多长时间，而不会显示 Update 按钮。

您也可以直接从展开的行中将节点库切换到不同的分支、标签或提交：点击当前的引用名称即可就地编辑，然后确认即可。

如果某个节点库的依赖项未能自动安装，点击其展开行上的 **Install Dependencies** 可以仅重试安装依赖这一步，而无需重新克隆该节点库。

### 移除节点库 (Removing a library) {: #removing-a-library }

Library Management 窗口本身不会从磁盘上删除节点库的文件——关于如何删除磁盘文件，以及如何在不移除节点库的情况下将其关闭停用，请参阅[节点库指南](../libraries.md)中的[启用/禁用与移除节点库](../libraries.md#toggling-and-removing-libraries)。
