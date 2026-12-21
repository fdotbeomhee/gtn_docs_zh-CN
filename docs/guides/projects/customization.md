# 自定义指南 (Customization Guide) {: #customization-guide }

所有自定义设置均写入工作区目录下的 `griptape-nodes-project.yml` 文件中。您只需包含想要修改的内容——其余所有设置都会自动继承系统默认值。

## 修改 outputs 目录路径 (Changing the outputs directory path) {: #changing-the-outputs-directory-path }

将所有节点输出移动到名为 `renders` 的文件夹中：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  outputs:
    path_macro: "renders"
```

现在，所有使用 `{outputs}` 的场景策略 (situations) 都会将文件保存到 `renders` 文件夹，而不是 `outputs`。

## 修改 inputs 目录路径 (Changing the inputs directory path) {: #changing-the-inputs-directory-path }

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  inputs:
    path_macro: "source_files"
```

## 添加自定义目录 (Adding a custom directory) {: #adding-a-custom-directory }

为客户最终交付物添加一个专属目录：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  deliverables:
    path_macro: "client/final"
```

现在可以在任何宏中将 `{deliverables}` 作为变量使用。

## 添加自定义场景策略 (Adding a custom situation) {: #adding-a-custom-situation }

添加一个采用覆盖策略 (overwrite policy) 将最终渲染结果保存到 deliverables 目录的场景策略：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  deliverables:
    path_macro: "client/final"

situations:
  save_deliverable:
    macro: "{deliverables}/{workflow_name?:_}{file_name_base}.{file_extension}"
    policy:
      on_collision: overwrite
      create_dirs: true
    description: "Final deliverable for client"
```

## 修改现有场景策略 (Modifying an existing situation) {: #modifying-an-existing-situation }

修改 `save_node_output`，使其在文件名中始终包含工作流名称：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

situations:
  save_node_output:
    macro: "{outputs}/{workflow_name:_}{file_name_base}{_index?:03}.{file_extension}"
```

此处仅替换了 `macro` 字段。冲突策略 (policy)、回退方案 (fallback) 和说明 (description) 均继承自默认配置。

## 添加环境变量 (Adding environment variables) {: #adding-environment-variables }

定义供宏使用的自定义变量值：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

environment:
  CLIENT_CODE: "ACME"
  SEASON: "S03"
```

在目录路径或场景策略宏中引用它们：

```yaml
directories:
  outputs:
    path_macro: "{CLIENT_CODE}/{SEASON}/renders"
```

## 按文件扩展名路由文件 (Routing files by extension) {: #routing-files-by-extension }

使用 `file_extension_directories` 可以将不同类型的文件保存到不同的子文件夹中，而无需为每种类型单独编写场景策略。完整参考请参阅[文件扩展名目录 (File Extension Directories)](file_extension_directories.md)。

```yaml
project_template_schema_version: "0.3.0"
name: "My Project"

file_extension_directories:
  png: "images"
  jpg: "images"
  mp4: "videos"
  wav: "audio"

situations:
  save_node_output:
    macro: "{outputs}/{file_extension_directory?:/}{node_name?:_}{file_name_base}{_index?:03}.{file_extension}"
```

扩展名也可以解析为一个宏。若要将视频路由到共享驱动器，同时让其他所有文件保留在 `outputs` 下，可以使用允许由路由值决定根目录的场景策略宏：

```yaml
project_template_schema_version: "0.3.0"
name: "My Project"

file_extension_directories:
  png: "{outputs}/images"
  mp4: "{workspace_dir}/shared/videos"

situations:
  save_node_output:
    macro: "{file_extension_directory?:/}{node_name?:_}{file_name_base}{_index?:03}.{file_extension}"
```

## 溯源设置 (Provenance settings) {: #provenance-settings }

溯源记录 (provenance record) 用于记录保存的文件源自何处：生成它的节点与设置、生成它所使用的源文件以及所属的工作流。仅当您拥有包含产物溯源功能的许可证，且项目的模板定义了指明记录保存位置的 `save_artifact_provenance` 场景策略时，Griptape Nodes 才会记录这些信息。模板架构 1.x 的默认设置已定义了该场景策略及其写入的 `griptape-nodes-provenance` 目录；没有定义该场景策略的项目无论这些设置如何配置，都不会记录任何内容。在节点库 Worker 进程中运行的节点所保存的文件以及图像序列帧目前尚不支持记录。在企业版 (Enterprise) 中，一旦组织管理员设置了溯源策略，项目中的这些设置就会被忽略，且缺少该场景策略的项目将无法保存需要生成记录的文件。请参阅[产物溯源 (Artifact Provenance)](../provenance.md#choosing-what-gets-recorded)。

`provenance` 块用于设置针对每类文件记录哪些内容：

```yaml
provenance:
  per_artifact_type:
    image: full_workflow_snapshot
    video: producing_node_only
```

- `per_artifact_type` 将文件类型（`image`、`video`、`audio`）映射为其记录所保存的内容级别：

    - `producing_node_only`：节点的名称、类型和设置，生成该文件所使用的源文件，以及经过序列化以便精确重建的节点自身
    - `full_workflow_snapshot`：除上述内容外，还包含作为可运行工作流文件的整个工作流

    `no_provenance_recorded` 不写入任何记录，未列出的文件类型也不会记录任何内容。如果不包含 `provenance` 块，图像、视频和音频默认都会记录完整的工作流快照 (`full_workflow_snapshot`)。记录溯源信息的应用程序可以将保存级别限制为低于项目所请求的级别（例如当许可证设置了较低级别上限时）。

需要生成记录的文件绝不会在没有记录的情况下单独保存。如果无法写入其溯源记录，文件保存操作将失败并在日志中记录一条包含文件名和原因的错误：不会创建新文件，被覆盖的文件也会保留其原有内容不变。

该配置块会作为一个整体进行替换：设置 `per_artifact_type` 会替换整个映射表，而设置 `provenance: null` 则会移除从基础项目继承的 `provenance` 块。溯源记录会保存在 [`save_artifact_provenance`](situations.md#save_artifact_provenance) 场景策略所指定的位置（位于 [`griptape-nodes-provenance`](directories.md) 目录下）。

## 引用操作系统环境变量 (Referencing OS environment variables) {: #referencing-os-environment-variables }

从操作系统环境中提取变量值：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

environment:
  SHARED_DRIVE: "$STUDIO_SHARED_STORAGE"

directories:
  outputs:
    path_macro: "{SHARED_DRIVE}/renders"
```

如果操作系统环境变量 `STUDIO_SHARED_STORAGE` 设置为 `/mnt/studio`，那么 `{outputs}` 将解析为 `/mnt/studio/renders`。

## 综合示例 (Putting it all together) {: #putting-it-all-together }

以下是一个适用于视觉特效 (VFX) 项目的完整自定义项目文件：

```yaml
project_template_schema_version: "0.1.0"
name: "VFX Pipeline"
description: "Customized layout for VFX production"

environment:
  SHOW_CODE: "AURORA"

directories:
  inputs:
    path_macro: "source"
  outputs:
    path_macro: "renders"
  plates:
    path_macro: "source/plates"
  deliverables:
    path_macro: "deliverables/{SHOW_CODE}"

situations:
  save_node_output:
    macro: "{outputs}/{workflow_name?:_}{file_name_base}{_index?:03}.{file_extension}"

  save_deliverable:
    macro: "{deliverables}/{workflow_name?:_}{file_name_base}.{file_extension}"
    policy:
      on_collision: overwrite
      create_dirs: true
    fallback: save_file
    description: "Final deliverable"
```
