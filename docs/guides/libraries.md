# 节点库 (Libraries) {: #libraries }

**节点库 (library)** 是您可以在编辑器中使用的节点集合。有些随引擎内置提供，有些通过 Git URL 安装，还有些由您自己编写。本页专为安装和使用节点库的创作者编写——而非面向开发节点库的开发者。（节点库开发者请参阅[自定义节点指南 (Custom Nodes)](../development/custom_nodes/index.md) 和[使用 Worker 实现节点隔离 (Node Isolation with Workers)](../development/custom_nodes/node_isolation_with_workers.md)。）

如果您担心安装的两个节点库会发生冲突，可以直接跳至[共存保障](#coexistence-guarantees)——简而言之，两个节点库的 Python 依赖项绝不会互相破坏，但若两个节点库包含同名节点则可能会产生歧义，此时引擎会向您发出提示。

## 初始自带的节点库 (What you start with) {: #what-you-start-with }

引擎支持**沙盒节点库 (Sandbox Library)**，这是一个草稿性质的节点库，可让您快速开发自己的自定义节点，而无需编写完整的节点库工程。无需更改任何设置：**Sandbox Library Directory** 默认指向工作区内名为 `sandbox_library` 的文件夹。引擎不会自动为您创建该文件夹，因此您可以自行创建，或者在 **Settings → Libraries → Sandbox Settings** 下点击该字段旁的 **Create**。若要使用其他文件夹，请在该字段中输入其路径；相对路径会相对于工作区进行解析。

若要添加节点，请将定义了 `BaseNode` 子类的 `.py` 文件放入该文件夹（子文件夹也会被扫描），然后运行[刷新节点库](#refreshing-libraries)。该节点随后会以其类名出现在编辑器的 **Sandbox** 类别中。引擎会自动为您生成该文件夹的 `griptape_nodes_library.json`，无需您手动编写。导入失败的文件会被跳过，并且在 **Libraries** 面板的 Sandbox Library 行中会列出该问题，指明对应的文件名和错误信息。

沙盒节点库还可以将您自己保存的工作流转换为节点。详见下文[将工作流转换为节点](#turning-a-workflow-into-a-node)。

其他节点库（无论是官方第一方还是社区节点库）均由您通过编辑器自行安装。

## 在编辑器中安装节点库 (Installing a library (in the editor)) {: #installing-a-library-in-the-editor }

编辑器的 **Libraries** 面板是主要的安装界面。您可以从顶部栏的 **Manage** 菜单 → **Library Management** 打开它。

点击右上角的 **Add Library** 打开 **Add Library** 模态框。粘贴 Git URL（例如托管社区节点库的 GitHub 仓库地址）并点击 **Install**。编辑器会克隆该仓库，读取节点库的 `griptape_nodes_library.json` 清单，安装其依赖项并完成注册。模态框中的 **Advanced Options** 允许您选择特定的分支、标签或提交，而不使用仓库默认分支。

不确定该安装什么？点击模态框底部的 **Browse Community Libraries** 按钮，即可打开一份精选的可安装社区节点库列表。

安装成功后，新节点库会出现在面板的节点库列表中。每个条目显示：

- 节点库的名称和版本。
- 它提供的节点数量。
- **Open** 操作按钮，可在系统的文件管理器中打开该节点库所在的目录。
- **Advanced** 展开项，显示该节点库的 Git 远程仓库地址、引用（分支或标签）以及当前提交哈希。如果您需要报告 Bug，此处显示的提交哈希就是要引用的精确版本。

您可以使用列表上方的筛选标签按 **All**、**Updates** 或 **Errors** 筛选列表。当某个节点库出现问题时，**Errors** 是您的排查第一站——它会集中展示安装失败、依赖安装失败以及加载时失败的所有错误。

## 更新节点库 (Updating libraries) {: #updating-libraries }

在同一个 **Libraries** 面板中，面板标题栏中的按钮可让您：

- **Check for updates** — 扫描所有已安装的节点库以查找新版本。任何有可用更新的节点库都会显示在 **Updates** 筛选器下。
- **Refresh Libraries** — 重新加载所有节点库。请参阅[刷新节点库](#refreshing-libraries)。

对于后台自动更新感知，**Configuration Editor → Libraries** 控制着引擎自行检查节点库更新的频率和方式。

**Update Notifications** 选项：

- **Enable sidebar notifications** — 当有可用更新时，在 Libraries 标签页和各个节点库按钮上显示角标。
- **Notification color / animation** — 角标的视觉样式。
- **Check on startup** — 每次引擎加载时扫描更新。
- **Check periodically** — 按固定周期重复检查（Never、Hourly 等）。
- **Check Now** — 立即触发一次扫描。

您并非必须配置这些选项；默认设置对大多数创作者来说已经足够。

## 刷新节点库 (Refreshing libraries) {: #refreshing-libraries }

**Refresh Libraries** 会卸载所有节点库并从您的配置中重新加载它们，同时重新扫描 Sandbox Library 文件夹。当您添加或编辑了沙盒节点、修改了磁盘上的节点库文件或更改了要注册的节点库列表后，请使用此功能。它在三个位置提供：

- 顶部栏的 **File** 菜单 → **Refresh Libraries**。
- 左侧边栏底部的 **Refresh Libraries** 按钮。
- **Libraries** 面板标题栏中紧邻 **Check for updates** 的 **Refresh Libraries** 按钮。

刷新会清空当前在编辑器中加载的工作流。如果工作流有未保存的更改，编辑器会先询问您：**Save & Refresh** 会先保存工作流，并在重新加载完成后重新打开它；**Don't Save** 则会丢弃更改。已保存的工作流会自动重新打开。

## 启用/禁用与移除节点库 (Toggling and removing libraries) {: #toggling-and-removing-libraries }

同一个 **Configuration Editor → Libraries** 视图还显示了 **Library Registration → Libraries To Register**。该列表中的每个条目都是引擎在启动时加载的节点库。每个条目有两个控制项：

- 开关（左侧） — 关闭后可将节点库保留在磁盘上，但在引擎启动时停止加载它。
- 垃圾桶图标（右侧） — 完全移除该条目。磁盘上克隆的文件仍保留在原处；如果您想收回磁盘空间，请手动删除其目录。

节点库的节点在何处运行并不是一个配置项。节点库会声明哪些依赖项仅在节点运行时才需要，引擎会据此自动路由执行方式；详见下文[进程隔离](#process-isolation)。

下方的 **Add Library** 按钮允许您将引擎指向磁盘上已有的 `griptape_nodes_library.json`（例如您手动克隆的节点库，或正在本地开发的节点库）。

## 共存保障 (Coexistence guarantees) {: #coexistence-guarantees }

并排安装两个节点库的核心要求是它们不能互相破坏。以下三个层面决定了这一保障的实现程度：

### Python 依赖隔离 (Python dependency isolation) {: #python-dependency-isolation }

每个注册的节点库都会获得其专属的**虚拟环境 (virtual environment)**——一套隔离的 Python 包集合，不与引擎自身的包或任何其他节点库的包共享状态。节点库 A 可以锁定 `torch==2.4.1`；节点库 B 可以锁定 `torch==2.0.0`。两者会分别安装到独立的 `.venv` 目录中，并且每个节点库在其节点运行时都使用各自的环境。

无论节点库的节点在何处运行（请参阅[进程隔离](#process-isolation)），这一点都成立：`.venv` 始终保存在磁盘上紧邻该节点库清单文件的位置。唯一的区别在于由哪个进程加载这些包。从创作者的角度来看，依赖隔离的效果完全一致。

**您可以将版本锁定互不兼容的节点库安装在一起，而不会引发 pip 依赖解析冲突。** 这是本页最重要的一项保障。

#### 编辑时依赖与执行时依赖 (Edit-time vs. execution dependencies) {: #edit-time-vs-execution-dependencies }

节点库可以在其清单文件中将依赖项拆分为两组：

- `pip_dependencies` — **编辑时依赖 (edit-time)**：在编辑器中显示节点库的节点、将其放置到画布上以及编辑其参数所需的包。这一组应保持轻量。
- `pip_dependencies_exec` — **执行时依赖 (execution)**：仅当节点实际*运行*时才需要的重量级包（如 torch、diffusers 等）。

执行时依赖会安装到一个独立的环境中（位于节点库 `.venv` 旁边的 `.venv-exec`），并且仅在执行节点的进程中加载——绝不会加载到主引擎进程中。这意味着即使节点库依赖于数 GB 大小的机器学习软件栈，编辑器依然能保持轻量，而且两个锁定了相互冲突的重量级依赖版本的节点库仍然可以并排编辑。

不声明 `pip_dependencies_exec` 始终是安全的：所有依赖项都会被视为编辑时依赖，该节点库将作为单环境节点库进行安装和运行。

#### 声明执行时依赖带来的变化 (What declaring execution dependencies changes) {: #what-declaring-execution-dependencies-changes }

声明了执行时依赖的节点库在运行时有三个不同之处：

- **其节点在节点库专属的进程中执行。** 主引擎可以显示、编辑和保存这些节点（因为它拥有编辑时依赖），但节点的实际运行发生在安装有重量级包的独立进程中。如果该进程尚未就绪，运行节点时会明确报告该状态，而不会莫名其妙地失败。
- **节点代码向引擎请求状态，而不是直接读取状态。** 在 `process()` 内部，直接访问管理器（配置、密钥、文件）会引发错误，并提示您改用对应的请求事件。节点库的进程自身不保存任何设置或密钥，因此直接读取会从错误的位置获取结果。保存静态文件仍然按常规方式正常工作。
- **无法表示为纯数据形式的值会留在构建它们的进程内。** 将此类输出标记为 `serializable=False`（如实时模型句柄、张量），引擎就会将该对象保留在节点库的进程中，并向下一个节点发送指向它的引用。无法表示为纯数据形式但未添加该标记的输出会使节点运行失败，并在错误中指出该输出的名称。

### 进程隔离 (Process isolation) {: #process-isolation }

声明了执行时依赖的节点库会在其专属进程中运行其节点，这还为您带来了：

- **容错能力 (Fault tolerance)。** 如果节点库在运行节点时崩溃，只有该节点库会停止工作——引擎的其余部分继续正常运行。
- **资源隔离 (Resource isolation)。** 节点库加载到内存中的任何内容（模型权重、GPU 显存、后台线程）都保存在该节点库自己的进程中，不会拖慢其他节点库。

重量级机器学习节点库（扩散模型、Transformers、自定义 CUDA 软件栈）通常会声明执行时依赖；轻量级节点库（简单的 HTTP / 数据处理节点）则无需声明执行时依赖，直接在主引擎进程中运行。这由节点库作者在 `griptape_nodes_library.json` 中决定——有关架构规范，请参阅[使用 Worker 实现节点隔离 (Node Isolation with Workers)](../development/custom_nodes/node_isolation_with_workers.md)。创作者无需对此进行任何配置。

### 节点名称冲突：未自动解决 (Node-name collisions: not solved) {: #node-name-collisions-not-solved }

如果两个节点库注册了同名的节点类（例如两者都包含 `MyImageNode`），引擎会同时接受两者。**引擎不会在安装时向您发出警告。** 当您创建该节点时：

- 如果您的工作流显式指定了节点库名称，则可以正常工作。
- 如果未显式指定，引擎会抛出错误并列出这两个节点库，以便您消除歧义。

这是引擎不会自动为您解决的唯一一项共存问题。如果您怀疑存在名称冲突，最稳妥的解决方法是从 **Libraries To Register** 列表中移除您不需要的那个节点库。

## 故障排查 (When something goes wrong) {: #when-something-goes-wrong }

### “我安装了节点库，但看不到它的节点” ("I installed the library but I don't see its nodes") {: #i-installed-the-library-but-i-dont-see-its-nodes }

打开 **Libraries** 面板并将筛选器切换到 **Errors**。这里集中展示了所有安装失败、依赖安装失败或加载失败的节点库。点击出问题的节点库即可查看具体的错误信息。

常见原因：

- 节点库锁定的 wheel 包（预构建的 Python 包）不存在适用于您的 Python 版本或操作系统的版本——例如针对不受支持的 CUDA 版本的 `torch` wheel 包。
- 您的网络阻止了安装（企业代理，或安装步骤期间断网）。
- 磁盘空间已满（引擎会明确报告此错误）。

解决根本问题后，重新触发安装（在 **Add Library** 模态框中重新粘贴 URL，或使用下文的 CLI 替代命令并加上 `--overwrite`）。

### “节点库在安装或更新后停止工作” ("A library stopped working after an install or update") {: #a-library-stopped-working-after-an-install-or-update }

节点库的 Python 包有时会损坏：例如安装中途停止、更新失败，或者从 Griptape Nodes 外部修改了某个包。请在 **Libraries** 面板中点击该节点库行上的 **Reset**。在 **Errors** 筛选器下的节点库上也会显示该按钮。Reset 会删除该节点库的虚拟环境（`.venv` 和 `.venv-exec`）并重新安装其依赖包。节点库的文件和您的设置保持不变。

Reset 会重新下载该节点库的依赖包，因此对于重量级节点库可能需要一些时间。如果引擎已经从该节点库加载了包，则无法在运行期间直接替换它们。在这种情况下，重置会在下次引擎启动时完成，Griptape Nodes 会提示您重启引擎。由您的工作室环境提供的节点库无法在此处重置，请联系配置该环境的管理员。

### “节点库警告它安装了旧版组件” ("A library warns that it installs older components") {: #a-library-warns-that-it-installs-older-components }

该警告显示为“Installs components older than the ones Griptape Nodes runs on”，并会列出每个冲突的包及其两个版本号。由于节点库的环境优先级高于 Griptape Nodes 自身的包，Griptape Nodes 会使用这些旧版本副本，从而可能导致与该节点库无关的功能出现故障。该节点库本身则会继续工作。

这些旧版本的包通常是早期安装残留的，例如在您自己开发的节点库中运行了 `uv sync`（这同时也会安装该节点库的开发工具）。更新或重新加载节点库不会移除它们。在这种情况下，按上文所述点击该节点库行上的 **Reset**，即可根据该节点库当前声明的依赖重新构建其环境并消除警告。

![Libraries 面板中 Griptape Nodes 节点库行显示红色 Problems 标签，旁边有一个 Reset 按钮](../assets/img/libraries/libraries-reset_on_problem_row.png)

如果节点库本身就要求使用旧版本，那么 Reset 也无法解决此问题：重置后警告仍会再次出现。请将该问题报告给该节点库的作者。

### “编辑器中的某个节点看起来损坏了或显示为红色” ("A node looks broken or red in the editor") {: #a-node-looks-broken-or-red-in-the-editor }

引擎无法构造该节点——通常是因为其所属的节点库加载失败。编辑器会将其替换为一个占位节点，以防止您的工作流文件损坏。请查看 **Libraries** 面板中的 **Errors** 筛选器以找出底层的加载错误；修复后，重新打开工作流即可恢复使用真实的节点。

### 查看原始错误文本 (Looking for the raw error text) {: #looking-for-the-raw-error-text }

运行引擎的终端窗口（即您启动引擎的那个窗口）保存有详细的错误日志，包括堆栈跟踪信息。当节点在节点库自身的独立进程中运行时抛出的错误，会在该终端中带有 `Worker-<id>` 前缀。

## CLI 替代方案 (CLI alternatives) {: #cli-alternatives }

如果您更倾向于使用命令行（用于自动化、无头引擎或出于个人偏好），编辑器的节点库操作均有对应的 `gtn` 命令：

| 编辑器操作                          | CLI 等效命令                       |
| ----------------------------------- | ---------------------------------- |
| Add Library → Install               | `gtn libraries download <git_url>` |
| Check for updates → install pending | `gtn libraries sync`               |
| 覆盖本地修改进行同步                | `gtn libraries sync --overwrite`   |

完整参考请参阅[命令行界面 (Command Line Interface)](../reference/command_line_interface.md)。

## 将工作流转换为节点 (Turning a workflow into a node) {: #turning-a-workflow-into-a-node }

您放入沙盒文件夹（即 **Settings → Library → Sandbox Settings** 下的 **Sandbox Library Directory**）中的任何已保存工作流，都会在节点选择器中作为一个节点显示。您可以在 **Sandbox Library** 的 **Sandbox** 标题下找到它，就在您在此处开发的任何自定义节点旁边。可以像对待任何其他开发中的节点一样对待它：一旦定型，就可以将其移入独立的节点库中。

要符合转换条件，该工作流需要包含一个 **Start Flow** 节点和一个 **End Flow** 节点。Start Flow 节点的参数会成为该节点的输入，而 End Flow 节点的参数会成为其输出，因此您连入该节点的数据就是工作流接收到的数据，而工作流结束时产生的数据就是该节点向下游传递的数据。

节点的名称源自工作流的名称：例如 `shout_workflow` 会变成 **ShoutWorkflow**。它在节点选择器中的显示名称和说明均来自该工作流自身的名称和说明。

有几点需要注意：

- **更改会在加载节点库时显现。** 引擎启动时以及每次您选择 **Refresh Libraries** 时都会读取沙盒文件夹。在此期间添加、编辑或移除的工作流要到下次刷新时才会被识别。
- **重命名工作流会生成一个不同的节点。** 由于节点的名称来自工作流的名称，更改工作流名称会将其变成一个新节点。原先已经在使用旧节点的工作流将无法再找到它。
- **发布工作流时不会自动附带该子工作流。** 使用了此类节点的工作流在另一台安装环境中无法直接运行，除非该节点背后的工作流也存在于该环境中。
- **问题会显示在 Libraries 面板中。** 如果某个工作流无法成为节点（例如没有 Start Flow 或 End Flow 节点，或者无法读取其保存的详细信息），**Libraries** 面板中的 **Sandbox Library** 条目会说明原因。修复并保存后，选择 **Refresh Libraries** 即可。
- **工作流和自定义节点不能共用同一个名称。** 如果某个工作流的节点名称与沙盒中的某个自定义节点重名，工作流的节点会优先占用该名称，而自定义节点会被略过。**Sandbox Library** 条目会显示重名问题。重命名其中一个，然后选择 **Refresh Libraries** 即可。

## 节点库在磁盘上的存储位置 (Where libraries are stored on disk) {: #where-libraries-are-stored-on-disk }

- **配置 (Config)**：`~/.config/griptape_nodes/griptape_nodes_config.json`（或对应平台的等效路径——请参阅[引擎配置 (Engine Configuration)](configuration.md)）。其中的 `app_events.on_app_initialization_complete.libraries_to_register` 列表就是编辑器的 Libraries To Register 列表所编辑的内容。
- **克隆与虚拟环境 (Clones / venvs)**：位于编辑器克隆该节点库的目标目录中；节点库的 `.venv` 紧邻其 `griptape_nodes_library.json` 存放。
- **沙盒节点库 (Sandbox library)**：默认位于工作区中的 `sandbox_library`，除非您将 **Sandbox Library Directory** 设置为了其他文件夹。

若要将项目锁定到特定的节点库版本（以便在激活该项目时自动配置并在需要时覆盖节点库以保持匹配），请参阅[锁定引擎与节点库版本 (Pinning engine and library versions)](projects/version_pinning.md)。

面向节点库作者：请参阅[自定义节点 (Custom Nodes)](../development/custom_nodes/index.md) 和[使用 Worker 实现节点隔离 (Node Isolation with Workers)](../development/custom_nodes/node_isolation_with_workers.md)。
