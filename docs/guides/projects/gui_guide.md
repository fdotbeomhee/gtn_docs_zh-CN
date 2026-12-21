# 在 GUI 中管理项目 (Managing Projects in the GUI) {: #managing-projects-in-the-gui }

**项目 (project)** 是一套已保存的配置，用于告知 Griptape Nodes 您的文件保存在何处以及使用哪些节点库和引擎版本。切换到某个项目会改变您执行所有操作的上下文环境：渲染生成的图像和下载的文件保存在哪里、显示哪些工作流，以及可以使用哪些节点库。

本页介绍您可以在 GUI 中完成的每一项项目管理任务：在项目之间切换、创建新项目、查看和编辑项目以及移除项目。有关项目背后的核心概念（文件格式、宏、版本锁定），请参阅[项目概览 (Project overview)](index.md)。

> 本页介绍的所有操作均在 **Project Management** 窗口中进行。您可以从顶部菜单栏打开它：**Manage → Project Management**。

![展开的 Manage 菜单，显示 Project Management 菜单项](../../assets/img/projects/projects-gui-manage-menu.png)

## 项目管理窗口 (The Project Management window) {: #the-project-management-window }

Project Management 窗口打开时默认显示**项目列表 (project list)**。项目以树状结构展示：子项目嵌套显示在其父项目下方。您当前所处的项目标有 **Active** 徽章。

![显示项目列表的 Project Management 窗口，包含一个活动项目和一个嵌套的子项目](../../assets/img/projects/projects-gui-list-view.png)

右上角的两个按钮可用于向列表中添加项目：

- **Register Template…**：指向磁盘上已经存在的项目文件并将其添加到列表中。
- **Create New Template…**：从头开始创建一个全新的项目。

点击列表中的任意项目即可打开其详情视图，您可以在其中查看和编辑该项目。

## 切换项目 (Switching projects) {: #switching-projects }

切换项目是您最常执行的操作。您可以从 Project Management 窗口进行切换（点击某个项目，然后点击 **Activate**），但最快捷的方式是使用工作流选择器中的**项目选择器 (project picker)**。

该选择器会显示您当前所在的项目。打开它可以搜索列表并选择另一个项目；当前活动项目旁带有一个对勾标记。

![展开的项目选择器下拉菜单，列出了各个项目并在活动项目旁标有对勾](../../assets/img/projects/projects-gui-switch-picker.png)

当您选择另一个项目时，Griptape Nodes 会请您确认。对话框会显示您即将离开的项目以及即将切换到的目标项目。

![显示源项目和目标项目的 Switch Project 确认对话框](../../assets/img/projects/projects-gui-switch-confirm.png)

> **切换项目会重新加载引擎。** 所有已打开的工作流（包括其他标签页中的工作流）都会先关闭，因为项目决定了所有工作流保存文件的位置。如果有未保存的更改，系统会提示您保存。随后工作流列表会刷新以显示新项目的工作流。切换完成后，从新项目中打开一个工作流即可继续工作。
>
> 当有工作流正在运行时无法切换项目。请等待运行结束或取消运行，然后再进行切换。

如果您要切换到的项目锁定了特定的节点库版本，系统会先弹出一个**环境配置预览 (provisioning preview)**，以便您在实际切换发生前查看（并批准）即将安装或更改的任何节点库。

![列出即将安装或更改的节点库的环境配置预览](../../assets/img/projects/projects-gui-provisioning-preview.png)

进度指示器会显示 **Switching to <project>…**，切换完成后会显示 **Switched to <project>** 确认提示。

![Switched to 确认提示](../../assets/img/projects/projects-gui-switch-toast.png)

## 创建项目 (Creating a project) {: #creating-a-project }

点击 **Create New Template…** 打开 **New Project Template** 对话框。对于大多数项目，您只需填写一个名称即可；其余所有选项都具有合理的默认值。

![已填写名称和说明的 New Project Template 对话框](../../assets/img/projects/projects-gui-create-form.png)

顶部的副标题显示“Creating a new project template inside *Default Project*.”。其中高亮显示的名称即为**位置 (location)**：一个用于选择将新项目保存到哪个项目文件夹下的选择器。它默认为您当前的活动项目（或 Default Project）。点击它可以选择其他位置。

填写基本信息：

- **Project Name**：在 GUI 各处显示的易读名称。这是唯一的必填字段。
- **Description**：描述该项目用途的可选备注。
- **Location**：项目文件 (`griptape-nodes-project.yml`) 的写入位置。默认情况下，它与上方选择的位置相关联，并显示为以 `your-project-name/griptape-nodes-project.yml` 结尾的只读路径，因此会随着您输入项目名称而自动更新。若要手动设置路径，请点击该路径（或点击文件夹按钮浏览选择）；点击 **Reset** 链接可将其重新关联回默认路径。

![使用文件夹选择器浏览选择保存位置](../../assets/img/projects/projects-gui-create-browse.png)

### 高级设置 (Advanced Settings) {: #advanced-settings }

大多数创作者完全不需要打开此部分。展开 **Advanced Settings** 可显示：

- **Project ID**：项目的唯一、永久标识符。它默认根据项目名称加上一小段随机后缀自动生成，您可以保持原样。点击它可以手动输入自定义 ID（仅限小写字母、数字和连字符；必须唯一）。项目一旦创建，其 ID 即不可更改。
- **Inherits settings from**：父项目。子项目以父项目的配置为基础，并且仅存储您修改过的内容。默认情况下它与位置选择器相关联，因此选择保存位置也会同时设置父项目；如果您不希望继承任何自定义项目，请在此处选择 **Default Project**。有关继承机制的工作原理，请参阅[项目 (Projects)](projects.md#parent-projects)。
- **Workspace directory**：新项目存放其工作流和生成文件的位置。新项目默认为 `./`（即其自身的文件夹），从而实现自包含。您可以将其修改为指向其他位置，或者将其清空以继承父项目的工作区。（仅针对采用当前架构版本的项目显示；请参阅[架构版本 (Schema versions)](projects.md#schema-versions)。）

![展开后的 Advanced Settings，显示 Project ID、Inherits-settings-from 和 Workspace directory 字段](../../assets/img/projects/projects-gui-create-advanced.png)

点击 **Create**。进度面板会依次执行保存项目、向引擎注册项目、激活项目以及收尾工作。创建项目会将其直接设为活动项目，因此引擎会重新加载（与任何切换项目时发生的重新加载相同）；如果您有未保存的工作流处于打开状态，系统会先提示您保存。

![逐步执行保存、注册和激活的创建进度面板](../../assets/img/projects/projects-gui-create-progress.png)

> 如果所选位置或父项目锁定了特定的节点库版本，此处同样会弹出切换项目时显示的[环境配置预览](#switching-projects)，以便您在新项目激活前查看并批准这些节点库。

准备就绪后，系统会显示 **Project created** 确认提示。

## 查看与编辑项目 (Viewing and editing a project) {: #viewing-and-editing-a-project }

点击列表中的某个项目即可打开其详情视图。标题区域显示项目的名称、文件路径（带有复制按钮），以及 **Active** 和 **Unsaved changes** 徽章。

![显示名称、徽章、inherits-from 下拉菜单和文件路径的详情视图标题区域](../../assets/img/projects/projects-gui-detail-header.png)

点击名称旁边的铅笔图标可就地编辑**名称 (name)** 和**说明 (description)**。

![处于编辑模式下的项目名称和说明](../../assets/img/projects/projects-gui-detail-edit-name.png)

**Inherits from** 下拉菜单用于设置（或清除）父项目。详情视图还展示了该项目的各个可编辑配置部分：

### 工作区目录 (Workspace directory) {: #workspace-directory }

**Workspace dir** 字段用于设置该项目工作的根目录：相对路径、输出文件和下载文件均相对于该文件夹进行解析。这是选择工作区优先级最高的方式，会覆盖单用户设置和全局设置。

将其留空时，项目会使用引擎根据您的常规设置计算出的工作区；留空状态下，该字段会以灰色占位符文本显示该**计算出的 (calculated)** 路径，方便您无需进行任何设置即可看清项目文件的落盘位置。输入路径可显式锁定工作区，也可点击文件夹按钮浏览选择目录。与 Directories 一样，它也提供一个按平台区分的开关，以便在 Linux、macOS 和 Windows 上为工作区指定不同的路径。

![以灰色占位符文本显示计算出的工作区路径的 Workspace dir 字段](../../assets/img/projects/projects-gui-workspace-dir.png)

完整参考请参阅[工作区目录 (Workspace directory)](projects.md#workspace-directory) 和[工作区 (Workspace)](workspace.md)。

### 节点库目录 (Libraries directory) {: #libraries-directory }

**Libraries dir** 字段用于设置该项目安装和解析其节点库的目录，与工作区相互独立。利用它可以让多个相关项目共享同一个节点库安装位置，而无需每个项目各自重新下载一份副本。

将其留空时，项目会继承其父项目的节点库目录；如果整个父项目链上均未声明，则回退到工作区内的 `libraries` 文件夹。新建的顶层项目默认预填为 `./libraries`，以便其子项目默认继承该共享位置；而新建的子项目该字段默认为空。输入路径可锁定特定位置，也可点击文件夹按钮浏览选择目录。与工作区字段一样，它也提供一个按平台区分的开关，以便在 Linux、macOS 和 Windows 上设置不同的路径。

![项目详情视图中的 Libraries dir 字段](../../assets/img/projects/projects-gui-libraries-dir.png)

完整参考请参阅[节点库目录 (Libraries directory)](projects.md#libraries-directory)。

### 目录 (Directories) {: #directories }

**Directories** 将简短的逻辑名称（如 `outputs`）映射到真实的文件夹路径。工作流和节点只引用逻辑名称，由项目决定它实际指向何处。使用 **Add Directory** 可创建新目录，使用单行上的按平台开关可在 Linux、macOS 和 Windows 上为同一个目录指定不同的路径。

![显示名称到路径映射行以及 Add Directory 按钮的 Directories 部分](../../assets/img/projects/projects-gui-directories.png)

![展开为 Default、Linux、macOS 和 Windows 路径输入框的目录配置](../../assets/img/projects/projects-gui-directories-per-platform.png)

完整参考请参阅[目录 (Directories)](directories.md)。

### 文件扩展名目录 (File Extension Directories) {: #file-extension-directories }

**File Extension Directories** 根据文件扩展名将文件路由到对应的子文件夹中（例如 `png → images`、`mp4 → videos`）。展开该部分即可添加或编辑映射关系。

![展开后的 File Extension Directories 部分，显示扩展名到文件夹的映射](../../assets/img/projects/projects-gui-file-extension-dirs.png)

完整参考请参阅[文件扩展名目录 (File Extension Directories)](file_extension_directories.md)。

### 环境变量 (Environment) {: #environment }

**Environment** 是该项目提供的一组自定义键值对变量。您可以在项目的其他位置引用它们。点击 **Add Variable** 可添加新变量。

![显示键值对行和 Add Variable 按钮的 Environment 部分](../../assets/img/projects/projects-gui-environment.png)

完整参考请参阅[环境与内置变量 (Environment & Builtin Variables)](environment.md)。

### 溯源 (Provenance) {: #provenance }

!!! note "哪些订阅计划包含此功能"

    **Provenance** 卡片仅在专业版 (Professional) 计划且引擎版本为 0.116.0 或更高版本时显示。在企业版 (Enterprise) 中，改由组织管理员在[权限编辑器 (Permission Editor)](../../enterprise/admin_dashboard.md#provenance) 中设置溯源策略。

**Provenance** 用于设置在此项目中保存的每个图像、视频和音频文件记录哪些关于其生成过程的信息。每种文件类型都有各自的一行和三个选项，将鼠标悬停在选项上会显示它记录的具体内容：

- **Full workflow：** 生成该文件的节点及其设置和所使用的源文件，外加整个工作流。这是默认选项。
- **Producing node only：** 仅记录生成该文件的节点、其设置和所使用的源文件，但不包含整个工作流。
- **Off：** 不记录任何内容。

![Images 设为 Producing node only、Video 设为 Full workflow、Audio 设为 Off 的 Provenance 卡片](../../assets/img/projects/projects-gui-provenance.png)

没有地方存放溯源记录的项目（例如采用模板架构 0.x 的项目）会显示一句说明文字而不显示选项；[升级其架构版本](#upgrading-a-projects-schema)即可解决此问题。内置的 **Default Project** 会显示该卡片，但无法修改。

该卡片会随项目的其余配置一起保存到项目的 `provenance` 块中。修改任意一行会将整张映射表保存到当前项目中，此后其所继承的父项目上的后续更改将不再影响当前项目的溯源设置。有关溯源记录包含的内容及保存位置，请参阅[产物溯源 (Artifact Provenance)](../provenance.md)。

### 场景策略 (Situations) {: #situations }

**Situations** 是命名的文件保存场景（例如保存节点的输出，或下载 URL）。每个场景策略都有一个路径模板（即宏）以及一个规定当同名文件已存在时如何处理的冲突策略。点击 **Add Situation** 可定义一个新场景策略。

![显示带有宏、冲突策略和回退方案的场景策略的 Situations 部分](../../assets/img/projects/projects-gui-situations.png)

完整参考请参阅[场景策略 (Situations)](situations.md)。

### 保存、验证与重新加载 (Saving, validating, and reloading) {: #saving-validating-and-reloading }

详情视图顶部的工具栏提供了针对当前正在编辑的项目的各项操作：

- **Validate**：在不保存的情况下检查项目是否存在问题。发现的问题会列出对应的字段和说明；如果检查无误，则会报告 **Template is valid**。
- **Reload from Disk**：丢弃您在窗口中所做的未保存修改，并从磁盘重新加载已保存的文件内容。
- **Save Changes**：将您的修改写回项目文件。（仅当存在未保存的更改时可用。）
- **Upgrade schema**：仅当项目采用的架构版本低于引擎当前的架构版本时显示。详见下文[升级项目的架构版本](#upgrading-a-projects-schema)。
- **Back to Projects**：返回项目列表。如果您有未保存的更改，系统会在丢弃更改前请您确认。

![包含 Back to Projects、Validate、Reload from Disk 和 Save Changes 的详情视图工具栏](../../assets/img/projects/projects-gui-detail-toolbar.png)

如果项目锁定了特定的节点库版本，**Library Pins** 面板会显示锁定的具体版本信息。

![列出项目锁定的节点库版本的 Library Pins 面板](../../assets/img/projects/projects-gui-library-pins.png)

### 升级项目的架构版本 (Upgrading a project's schema) {: #upgrading-a-projects-schema }

当项目是基于比当前引擎所带架构更早的主架构版本创建的时（例如在当前架构为 `1.x` 的引擎上打开 `0.x` 项目），工具栏中会出现一个 **Upgrade schema** 按钮。升级会将项目的基准重置为当前版本的默认配置：您显式自定义的设置会保留下来，而所有保持旧版默认值的项目都会采用新版默认值。

这是一项**破坏性 (breaking)** 更改——它可能会改变项目解析其工作区、节点库和保存文件的位置——因此绝不会自动执行。在写入任何内容之前，确认对话框会明确列出升级带来的影响；您可以随时取消。（系统完全支持继续停留在旧版本；仅当您需要新版行为时才进行升级。）

当您有未保存的更改时，该按钮处于禁用状态——请先保存或重新加载，因为升级操作会从磁盘重新读取项目文件。

![警告升级具有破坏性的 Upgrade schema 确认对话框](../../assets/img/projects/projects-gui-upgrade-schema.png)

## 注册现有项目 (Registering an existing project) {: #registering-an-existing-project }

如果磁盘上已经存在项目文件（例如团队共享的项目），请在项目列表中使用 **Register Template…**，浏览找到其 `griptape-nodes-project.yml`，即可将其添加到您的列表中。之后您就可以像对待任何其他项目一样激活、查看或编辑它。

## 移除项目 (Removing a project) {: #removing-a-project }

若要从列表中移除某个项目，请打开该项目并点击垃圾桶图标（或直接点击列表中该项目行上的垃圾桶图标）。然后在 **Remove Template** 对话框中确认即可。

![Remove Template 确认对话框](../../assets/img/projects/projects-gui-remove-confirm.png)

> **移除操作仅会取消注册该项目。** 磁盘上的项目文件**不会**被删除，因此您日后随时可以使用 **Register Template…** 重新注册它。

## 导出与导入项目 (Exporting and importing projects) {: #exporting-and-importing-projects }

您可以将项目打包为单个 `.zip` 文件，以便将其迁移到另一台计算机、交给团队成员或作为备份保存。压缩包会将项目文件及其依赖的节点库打包在一起，因此项目在另一端无需手动配置即可直接工作。

> **机密信息的值绝不会包含在压缩包中。** 诸如 API 密钥之类的信息仅按名称引用。导入项目后，您需要自行在 **Settings** 中设置这些密钥；导入对话框会准确列出您需要配置哪些密钥。

### 导出项目 (Exporting a project) {: #exporting-a-project }

在项目列表中，每个项目行上都有一个小打包图标。点击它，选择一个目标文件夹，Griptape Nodes 就会在该位置写入 `<project-name>.zip`。完成后会显示包含保存路径的确认提示；如果该项目依赖任何密钥，提示中还会列出导入该压缩包的人需要提供的密钥名称。

![项目列表中某一行上的打包（导出）图标](../../assets/img/projects/projects-gui-export-button.png)

### 导入项目 (Importing a project) {: #importing-a-project }

点击项目列表右上角的 **Import Project…** 并选择一个 `.zip` 压缩包。在解压任何内容之前，**Import project** 对话框会先向您展示压缩包内的详情：

- **Package**：项目的原始名称。
- **New project name**（可选）：重命名导入的副本。留空则保持原始名称。在需要派生分支或复制项目时，重命名非常实用。
- **Libraries**：包含的每个节点库，标有 **bundled**（压缩包内包含完整副本）或 **referenced**（导入时重新下载）。
- **Secrets to set**：此项目需要但您当前环境中尚未设置的任何密钥。请在运行该项目前先在 **Settings** 中设置这些密钥。

![显示压缩包内容、重命名字段、打包的节点库以及所需密钥的 Import project 对话框](../../assets/img/projects/projects-gui-import-dialog.png)

点击 **Choose location & import**，选择要解压到的目标文件夹，该项目就会注册到您的列表中。确认提示会显示其落盘位置（并提醒您需要设置的任何密钥）。导入的项目会添加到您的列表中，但**不会**自动激活；准备就绪后手动切换到该项目即可。

## 默认项目 (The Default Project) {: #the-default-project }

Griptape Nodes 始终内置一个 **Default Project**。它是只读的：您可以查看它，但无法编辑或保存它。当您打开它时，顶部横幅会说明这一点，并提供一个 **Create a custom project** 快捷按钮，方便您定义自己的目录、场景策略和变量。

![显示只读横幅的 Default Project 详情视图](../../assets/img/projects/projects-gui-default-project.png)

当没有其他项目处于活动状态时，您所处的也是这个 Default Project。

## 查看项目的工作流 (Seeing a project's workflows) {: #seeing-a-projects-workflows }

工作流选择器仅显示属于您当前所在项目的工作流，因此切换项目也会同时切换您看到的工作流列表。

![仅显示当前活动项目工作流的工作流选择器](../../assets/img/projects/projects-gui-workflows-in-project.png)

## 后续步骤 (Where to go next) {: #where-to-go-next }

- [项目概览 (Project overview)](index.md)：各个组成部分是如何协同工作的
- [工作区 (Workspace)](workspace.md)：根工作上下文以及相对路径的解析方式
- [项目 (Projects)](projects.md)：项目文件格式、父项目以及合并模型
- [版本锁定 (Version Pinning)](version_pinning.md)：将项目锁定到特定的引擎版本和节点库版本
- [宏 (Macros)](macros.md)：在场景策略和目录中使用的模板语法
- [目录 (Directories)](directories.md)、[场景策略 (Situations)](situations.md)、[文件扩展名目录 (File Extension Directories)](file_extension_directories.md)、[环境与内置变量 (Environment & Builtin Variables)](environment.md)
