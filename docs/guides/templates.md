# 工作流模板 (Workflow templates) {: #workflow-templates }

**工作流模板 (workflow template)** 是您用于开始新工作的工作流。打开模板不会对其进行编辑：编辑器会在您的工作区中创建一个副本并打开该副本，因此模板本身保持原样。

模板分为两种类型：

- **节点库模板 (Library templates)** 随节点库一起提供。它们是只读的：您可以根据它们创建工作流，但不能覆盖保存、重命名或删除它们。
- **个人模板 (Personal templates)** 是您自己在保存时勾选了 **Save as template** 的工作流。您可以像编辑和删除任何其他工作流一样编辑和删除它们。

本页面仅介绍工作流模板。项目模板以及[宏 (macros)](projects/macros.md) 使用的 `{...}` 路径模式是互不相关的功能。

## 从模板创建工作流 {: #creating-a-workflow-from-a-template }

1. 打开 **Workflows** 窗口。
1. 在侧边栏中，选择 **Workspace** 下的 **Templates** 查看您的个人模板，或者选择 **Global Libraries** 下的某个节点库查看该节点库的模板。**Create New Workflow** 旁边下拉菜单中的 **New From Template** 选项会一次性选中所有这些模板。
1. 点击模板的名称、缩略图或其 **Create** 按钮。

编辑器会使用唯一名称将该模板复制到您的工作区中并打开该副本。该副本保留了模板的描述和缩略图，但它是一个普通工作流，而不是模板。如果当前已打开一个包含未保存更改的工作流，系统会要求您先将其保存。

若要在使用模板前进行查看，请点击其预览（眼睛）图标；预览界面中的 **Create from Template** 会创建副本。

在列表中，蓝色星光徽章标记节点库模板 ("Workflow Template")，紫色书签徽章标记个人模板 ("Personal Template")。

## 保存您自己的模板 {: #saving-your-own-template }

1. 打开您想要复用的工作流。
1. 打开 **Save As**（或从顶部标题栏打开工作流详情）。
1. 勾选 **Save as template**，并可选择设置描述和缩略图。
1. 保存。

该工作流现在会列在 **Templates** 下。它与您的其他工作流一起存储在工作区中；没有单独的模板文件夹。若要将画布上的某张图像设置为缩略图，请右键点击该图像并选择 **Make thumbnail**。

## 编辑和删除个人模板 {: #editing-and-deleting-a-personal-template }

个人模板的 **Create** 按钮带有一个包含两个选项的下拉菜单：

- **Create new workflow from template** 会如上所述创建一个副本。
- **Open template for editing** 会打开模板本身。保存操作会直接更新该模板。

若要删除个人模板，请使用 **Workflows** 窗口中该模板的 **More actions** 菜单里的 **Delete**。编辑器的 **File** 菜单无法删除模板。

## 节点库模板 {: #library-templates }

节点库在其 `griptape_nodes_library.json` 的 `workflows` 数组中列出其工作流文件。将文件列在其中并不会使其成为模板：其元数据头部还需要包含 `is_griptape_provided = true` 和 `is_template = true`。这两项设置的作用不同：

- `is_griptape_provided` 将文件标记为节点库自带的文件。它不能被覆盖保存、重命名或删除，且打开它时会打开一个副本。
- `is_template` 将文件列入该节点库的模板列表中。

在引擎注册该节点库并启动后，节点库模板会出现在 **Workflows** 窗口中该节点库的名称下。无论您通过何种方式打开节点库模板，都会获得一个未保存的副本：**Save** 会要求您为自己的文件指定名称和文件夹，而节点库的原始文件绝不会被修改。

[工作流节点 (workflow node)](../development/custom_nodes/authoring_libraries.md#nodes-from-workflow-files) 背后的工作流也是节点库工作流。引擎会将其标记为节点库自带的文件，因此它只需在头部包含 `is_template = true` 即可列入该节点库的模板列表中。

目前，随节点库发布模板是一个手动过程，需要在检出的节点库仓库中完成。有关其工作方式及当前限制，请参阅 [griptape-nodes-engine#5329](https://github.com/griptape-ai/griptape-nodes-engine/issues/5329)。
