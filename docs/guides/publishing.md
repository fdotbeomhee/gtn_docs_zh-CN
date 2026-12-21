# 发布工作流 (Publishing a workflow) {: #publishing-a-workflow }

发布 (Publishing) 会将已保存的工作流转换为一个自包含的打包产物 (bundle)——包含工作流本身以及它所需的节点库、Python 依赖项、配置和文件——并将其交付到可以运行的地方：磁盘上的文件夹或 Foundry Nuke 内部的 gizmo。负责打包和交付该产物的组件称为*发布器 (publisher)*，每个目标平台都有其专属的发布器。

每个发布器都遵循相同的生命周期，并以相同的方式发现依赖项。本页先介绍这些通用的共享行为，然后再说明各个发布器的不同之处。如果您发布的工作流缺少它所加载的媒体文件（图像、音频片段、视频或文本文件），请直接跳至[静态文件：确保将其打包](#static-files-making-sure-they-get-bundled)。

## 发布器 (Publishers) {: #publishers }

发布机制内置于引擎中，但具体的发布器来自各个节点库。任何节点库都可以注册发布器，因此您看到的列表取决于安装了哪些节点库。Griptape 官方提供以下发布器：

| 发布器                | 提供方                 | 工作流的去向                                                               |
| --------------------- | ---------------------- | -------------------------------------------------------------------------- |
| **Publish To Folder** | Griptape Nodes Library | 磁盘上的一个自包含文件夹，您可以无头 (headlessly) 运行它。                 |
| **Publish To Nuke**   | Foundry Nuke Library   | 安装到 Foundry Nuke 安装目录中的版本化 `.gizmo`，可直接从 Nuke 的 UI 运行。 |

发布时，您可以选择要使用的发布器。每个发布器自行决定需要您提供哪些选项——Publish To Folder 会询问输出目录；Publish To Nuke 会询问要安装到哪个 Nuke 安装环境和 gizmo 目录中，以及是更新现有版本还是发布新版本。

## 发布之前 (Before you publish) {: #before-you-publish }

**Publish Workflow** 按钮位于顶部工具栏最右侧、侧边栏面板上方（紧邻引擎状态指示器）。这是一个全局编辑器操作——无论您最终在对话框中选择哪个节点库或发布器，该按钮及其位置都保持不变。

![位于顶部工具栏最右侧、侧边栏面板上方、紧邻引擎状态指示器的 Publish Workflow 按钮](../assets/img/publishing/publish-workflow-button.png)

- **您的工作流必须至少保存过一次**，以便在磁盘上拥有对应的文件。任何未保存的更改都会在发布时自动保存，因此您无需在发布前手动再保存一次——但从未保存过的工作流没有文件路径，必须先保存一次才能发布。
- **选择发布器。** 根据您希望工作流交付到的目标位置选择对应的发布器（见上表）。如果只有一个节点库提供了发布器，系统会自动为您选中它。
- **填写发布器选项。** 发布对话框会显示所选发布器要求的各个字段——例如 Publish To Folder 的输出目录。在可能的情况下，这些字段会自动预填您上次发布时填写的值。

## 发布时会发生什么 (What happens when you publish) {: #what-happens-when-you-publish }

无论您选择哪个发布器，其生命周期都是相同的。引擎会将所有未保存的更改保存到工作流文件中，然后交由所选的发布器处理；发布器会遍历整个工作流以发现并打包其依赖的所有内容，最后将其交付到目标位置：

```mermaid
flowchart TD
    A[You click Publish] --> B[Engine saves unsaved changes to the workflow file]
    B --> C[Engine hands off to the selected publisher]
    C --> D[Publisher walks every node in the workflow]
    D --> E[Discovers dependencies:<br/>libraries, pip packages, static files]
    E --> F[Bundles workflow + dependencies + config]
    F --> G{Destination}
    G -->|Publish To Folder| H[Self-contained folder on disk]
    G -->|Publish To Nuke| J[Versioned gizmo in Nuke]
```

在执行过程中，发布器会通过诸如 `Copying libraries...` 之类的消息报告进度，方便您观察打包过程。

## 打包产物中包含哪些内容 (What ends up in the bundle) {: #what-ends-up-in-the-bundle }

每个发布器都会组装相同的核心要素，因为工作流在任何地方运行都需要这些内容：

- **工作流文件**本身。
- 工作流引用的**节点库**，包括其传递依赖项（即这些节点库所依赖的其他节点库），确保不会遗漏工作流间接依赖的任何组件。
- 告知引擎应加载哪些节点库的**配置 (Configuration)**。
- 一个以明文形式写入的 **`.env` 文件**，其中包含您的**整个**工作区环境、配置的所有密钥 (secrets)，以及发布时所在 shell 环境中导出的任何此类密钥。请参阅下方的安全警告。
- 一个**项目模板 (project template)**，以便[目录宏 (directory macros)](projects/macros.md) 和[场景策略 (situations)](projects/situations.md) 能在运行时正确解析。
- **Python 依赖项**，锁定到构建该工作流时所使用的引擎和节点库版本。
- 当工作流使用了 Hugging Face 模型时，还会包含 **Hugging Face 模型下载步骤**。

!!! warning "打包产物以明文形式包含您的所有密钥"

    打包生成的 `.env` **不会**仅筛选出工作流实际使用的密钥。它会将您的整个工作区 `.env` 与密钥管理器 (Secrets Manager) 中配置的每一个密钥以明文形式合并——包括此工作流从未触及的服务 API 密钥。它还会收集您发起发布的 shell 中作为环境变量设置的任何已知密钥，且导出的环境变量值优先于文件中的值，这与引擎自身解析密钥的方式完全一致。系统仅会从环境中读取引擎已知的密钥名称，绝不会读取您的整个系统环境。任何收到您发布的文件夹的人（或安装了该 gizmo 的计算机上的任何人）都将获得所有这些凭据。**在分享发布的打包产物之前，请务必检查打包的 `.env` 文件并移除工作流不需要的任何机密信息。**

不同之处在于最终交付产物的*形态*：

- **Publish To Folder** 会将这些内容写入磁盘上的一个文件夹中，并附带一个 `run.py` 入口脚本和一份 `README.md`。README 中记录了安装依赖项 (`uv sync`) 和运行工作流 (`uv run python run.py --help`) 的方法。
- **Publish To Nuke** 会将这些内容作为版本化的 `.gizmo`（外加一个运行器脚本）安装到所选 Nuke 安装环境的 gizmo 目录中，并在 Nuke 工具栏中添加一个 Griptape 子菜单，以便您直接从 Nuke 内部运行该工作流。再次发布同一个工作流可以选择更新当前版本或新增一个版本，且输出结果会被路由保存在 Nuke 脚本旁边。

## 依赖项是如何被发现的 (How dependencies are discovered) {: #how-dependencies-are-discovered }

发布器会遍历工作流中的每一个节点，并询问每个节点它依赖哪些内容。它会在整个工作流范围内汇总三类依赖项：

- **节点库 (Libraries)** — 正在使用的节点库（按名称和版本）。这些节点库及其所依赖的任何其他节点库始终会被收集。
- **Python (pip) 依赖项** — 每个被引用的节点库在其清单中声明的 Python 包，经过版本锁定以使打包产物能够重现构建该工作流时的环境。
- **静态文件 (Static files)** — 节点从项目中读取的媒体和数据文件（图像、音频、视频、文本等）。只有**当节点将它们声明为依赖项时**，这些文件才会被打包进去。

最后一点正是发布功能容易让人感到意外的地方，而且这对所有发布器都同样适用。

## 静态文件：确保将其打包 (Static files: making sure they get bundled) {: #static-files-making-sure-they-get-bundled }

!!! warning "引用的文件可能会从打包产物中缺失"

    静态文件只有在使用它的节点将其*声明*为依赖项时才会被包含在打包产物中，但并非每个节点都会这样做。如果某个节点加载了文件却未声明它，该文件就会**被遗漏**，导致发布后的工作流在尝试读取该不存在的文件时运行失败。无论使用哪个发布器都是如此。

确保文件被打包进来的可靠方法是将其通过 **`SelectFromProject`** 节点进行路由，该节点随 [Griptape Nodes Library](https://github.com/griptape-ai/griptape-nodes-library-standard) 一起提供：

1. 添加一个 `SelectFromProject` 节点，并将其 `selected_path` 输入设置为您想要包含的文件（或目录）。
1. 将其 `project_path` 输出连接到使用该文件的目标节点。

`SelectFromProject` 会显式将其 `selected_path` 声明为静态文件依赖项，因此发布器始终会打包该文件。通过该节点传递文件可确保文件随发布的工作流一起迁移。

!!! tip "项目内部的文件保持可移植性"

    当所选文件位于您的项目内部时，`SelectFromProject` 会将其解析为相对于项目的[宏 (macro)](projects/macros.md) 路径，而不是绝对路径。这使打包产物在移动到另一台计算机后，文件引用依然有效。

!!! warning "项目文件夹外部的文件不会随包迁移"

    从随包迁移的文件夹之外访问的文件——例如外部驱动器或网络挂载盘上的文件，无论是直接引用还是通过指向那里的[目录 (directory)](projects/directories.md) 引用——在打包产物内部没有对应的存放位置，因此会保留在原处。发布后的工作流仍然会在同一个绝对路径下查找该文件，因此在存在该路径的任何地方都能正常运行，而在不存在该路径的地方则会失败。

    对于渲染农场已经挂载的共享存储，这正是您想要的效果。对于需要随包一起迁移的文件，请将其复制到您的项目文件夹中并引用该副本。

    每个未被打包的文件都会在引擎日志中记录为 `will not be bundled because ...` 并附带原因。如果发布后的工作流找不到所需的文件，可以从该日志行开始排查；请参阅[导出引擎日志 (Exporting engine logs)](../troubleshooting.md#exporting-engine-logs)。

**我什么时候需要使用它？** 对于从项目中加载但未出现在发布产物中的任何文件（例如节点读取了某个图像、音频片段、视频或文本文件，但在发布后丢失），请使用 `SelectFromProject`。

如果您自己编写节点，一劳永逸的解决办法是让您的节点声明它所使用的文件，这样用户就永远不需要使用这种变通方法。请参阅下文[面向节点库作者](#for-library-authors)。

## 面向节点库作者 (For library authors) {: #for-library-authors }

发布系统是可扩展的：节点库可以提供针对任何目标平台的自定义发布器，并且其节点可以精确声明它们需要哪些文件。

**注册发布器。** 节点库继承 `AdvancedNodeLibrary`，并在 `after_library_nodes_loaded` 中通过 `LibraryManager.on_register_event_handler(...)` 为 `PublishWorkflowRequest` 注册处理程序。注册时还会指定该节点库自己的开始/结束流节点类型（以及可选的 `get_publish_options` 回调函数，用于提供对话框字段）。该处理程序随后会成为发布对话框中可选择的发布器。参考实现包括：

- **Publish To Folder** — [Griptape Nodes Library](https://github.com/griptape-ai/griptape-nodes-library-standard) (`griptape_nodes_library_advanced.py`)，提供输出目录的发布选项，并将工作流打包到本地文件夹。
- **Publish To Nuke** — [Foundry Nuke Library](https://github.com/griptape-ai/griptape-nodes-library-nuke) (`nuke_library_advanced.py`)，注册了 `NukeStartFlow`/`NukeEndFlow` 节点类型，提供多字段对话框（包含联动字段和版本控制字段），复用共享打包器处理通用组件，然后执行其专属的 Nuke 安装逻辑。

发布器可以自由选择以何种方式交付其打包产物；引擎只要求它处理 `PublishWorkflowRequest` 并返回结果即可。需要打包通用组件的发布器可以直接复用引擎的 `WorkflowPackager`（正如 Folder 和 Nuke 发布器所做的那样），而无需重新实现该逻辑。

**记住发布目标的设置。** 如果发布器希望下一次发布默认沿用这一次填写的选项（如安装路径、版本号、已部署 ID），可以为该发布目标提供一个配置节点 (Configuration node)，而不是将这些信息存储在 Start Flow 节点上。从 `griptape_nodes.exe_types.node_types` 继承 `ConfigurationNode`，为每个设置项添加一个 PROPERTY 参数，在节点库 JSON 中将其列为 `"hidden_from_library": true` 并指定一个显示名称（如“Nuke Configuration”，目前编辑器尚未对此字段进行过滤，因此该节点目前仍会显示在节点库和搜索结果中），然后在注册发布器时指定它：

```python
PublishWorkflowRegisteredEventData(
    ...,
    configuration_node_type="NukeConfiguration",
    configuration_node_library_name=library_data.name,
)
```

随后引擎会负责其余工作：

- 您的 `get_publish_options` 回调和发布处理程序会通过 `request.configuration` 接收该节点的值（首次发布前为 `None`）。您可以用它预填对话框并读取已保存的状态。
- 在您的发布处理程序运行之前，如果工作流中还没有该配置节点，引擎会将其添加到工作流中并保存工作流，因此您的处理程序生成的打包产物中已经引用了该节点以及提供它的节点库。
- 将需要记住的值作为 `PublishWorkflowResultSuccess.configuration` 返回。发布成功后，引擎会将这些值写入该节点并再次保存工作流。

如果您的发布目标此前是将设置保存在 Start Flow 节点的元数据 (metadata) 上，当 `request.configuration` 为空（或 `None`）时，请自行保留读取该元数据的回退逻辑：引擎只会解析 Configuration 节点的值，绝不会读取 Start 节点的元数据。

一个工作流针对每个发布目标只保留一个 Configuration 节点。它不属于执行流的一部分：没有控制端口，运行时绝不会执行它，也不属于工作流的输入或输出。当已发布的工作流运行时，由目标平台提供的值会放在 OUTPUT 参数上，用户可以将其连入流中。允许复制或创建 Configuration 节点的副本，但系统会发出警告说明副本不会用于发布；原始节点仍然是下一次发布读取和写入的唯一节点。

由于引擎在将工作流交给发布器之前就会创建该节点，因此包括首次发布在内，每个打包产物中都包含该节点（及其所在的节点库）。但它的*值*则是另一回事：引擎只有在发布器返回结果之后——也就是在打包产物已经打包完成之后——才会把发布器返回的值写回节点并保存工作流。因此，打包产物中的节点携带的仍然是*上一次*发布记住的值（或者在首次发布时为节点未设置的默认值），而绝不会是生成该打包产物的当次发布所返回的值。

发布到多个目标平台的工作流会为每个目标平台各保留一个 Configuration 节点。当 `package_to_folder` 将工作流写入打包产物时，所有其他目标平台的配置节点都会重置为其默认值写入，因此某个目标平台记住的设置（如已部署 ID、主机地址）绝不会泄漏到另一个目标平台的打包产物中。只有当前目标平台自己的配置节点会保留其值。这一重置仅发生在写入打包产物的副本中：当前打开的工作流及其保存的文件仍然保留所有目标平台的设置。

**在打包产物中定位工作流文件。** `package_to_folder` 会返回一个 `PackagedBundle`，告知您各个文件的存放位置。其上的每个路径都是相对于您打包的目标文件夹的相对路径。每当您需要指向工作流文件时（例如在入口脚本、复制到版本文件夹的操作或 README 中），请使用 `entrypoint_workflow_path`（即发布器要启动的工作流）。请勿根据工作流的文件名自行拼接路径；打包器负责管理打包产物的目录布局，且将来可能会更改它：

```python
packaged = self._packager.package_to_folder(destination, workflow)
workflow_in_bundle = destination / packaged.entrypoint_workflow_path
```

`packaged.library_paths` 保存了每个已复制节点库的定义文件路径。

**保留发布器自身的文件名。** 如果您的发布器自己也会向打包产物中写入文件，请将这些文件名告知打包器，以便它们获得与引擎自有文件相同的防冲突保护——否则打包的工作流或静态文件可能会与您的文件重名并静默覆盖它（或被它覆盖）。请将它们作为相对于打包产物根目录的路径传递给 `package_to_folder`：

```python
self._packager.package_to_folder(
    destination,
    workflow,
    additional_reserved_paths=[Path("run.py"), Path("README.md")],
)
```

**声明节点依赖项。** 彻底解决上文提到的静态文件遗漏问题的方法是让每个节点声明它所使用的文件，这会让*所有*发布器都受益。重写 `get_node_dependencies()` 并将文件添加到 `NodeDependencies.static_files` 中。当节点这样做之后，发布器就会自动打包其文件，不再需要使用 `SelectFromProject` 变通方案：

```python
def get_node_dependencies(self) -> NodeDependencies | None:
    deps = super().get_node_dependencies()
    if deps is None:
        deps = NodeDependencies()
    value = self.get_parameter_value("path")
    if value and isinstance(value, str):
        deps.static_files.add(value)
    return deps
```

请务必先调用 `super().get_node_dependencies()` 以保留节点库和控件依赖项，然后再添加您自己的依赖项。

要查看正确实现此功能的节点示例，可以参考 [Griptape Nodes Library](https://github.com/griptape-ai/griptape-nodes-library-standard) 中的 `SelectFromProject` (`griptape_nodes_library/files/select_from_project.py`)——它将自己的 `selected_path` 声明为了静态文件依赖项，这正是通过它路由文件能够保证文件被打包的原因。[自定义节点开发文档 (Custom Nodes)](../development/custom_nodes/index.md) 全面介绍了节点开发的通用知识。
