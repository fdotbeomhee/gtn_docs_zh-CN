# 目录 (Directories) {: #directories }

目录 (Directories) 是逻辑名称到物理路径的映射。您无需在各处硬编码诸如 `outputs/renders` 之类的路径，而是为其指定一个名称（如 `outputs`），然后在宏中使用该名称。如果日后需要更改输出文件的保存位置，只需在一处更新目录定义即可。

## 默认目录 (Default directories) {: #default-directories }

系统默认配置（模板架构 1.x）定义了九个目录：

| 名称                        | 默认路径                                    | 说明                                                                                                     |
| --------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `inputs`                    | `{workflow_dir?:/}inputs`                   | 导入项目的文件——上传、复制和下载的文件。                                                                 |
| `outputs`                   | `{workflow_dir?:/}outputs`                  | 工作流执行期间由节点生成的文件。                                                                         |
| `backups`                   | `{workflow_dir?:/}backups`                  | 工作流文件的备份，保留原有的子目录层级结构。                                                             |
| `workflow_run_failures`     | `{workflow_dir?:/}workflow_run_failures`    | 供事后调试使用的失败工作流快照，按 `foo_run_001.py`、`foo_run_002.py` 等顺序编号。                       |
| `temp`                      | `{workflow_dir?:/}temp`                     | 临时暂存文件；在两次运行之间可以安全删除。                                                               |
| `griptape-nodes-previews`   | `{workflow_dir?:/}.griptape-nodes-previews` | 生成的预览/缩略图产物；镜像反映源文件的目录层级结构。                                                    |
| `griptape-nodes-metadata`   | `{workflow_dir?:/}.griptape-nodes-metadata` | 项目文件的附属 (sidecar) 元数据；镜像反映源文件的目录层级结构。                                          |
| `griptape-nodes-provenance` | `{workspace_dir}/griptape-nodes-provenance` | 溯源记录：记录每个保存的文件源自何处。请参阅[溯源设置 (Provenance settings)](customization.md#provenance-settings)。 |
| `griptape-nodes-thumbnails` | `.griptape-nodes-thumbnails`                | 在 UI 中显示的工作流缩略图图像。                                                                         |

`{workflow_dir?:/}` 会将目录放置在正在运行的工作流所在的文件夹中；当没有打开任何工作流时，则放置在工作区根目录下。按架构 0.x 保存的项目会保留旧版默认配置：六个目录（`inputs`、`outputs`、`temp`、previews、metadata 和 thumbnails），均位于工作区根目录下，且不包含 `backups`、`workflow_run_failures` 或 `griptape-nodes-provenance`。

相对路径是相对于工作区目录进行解析的，而不是相对于存放项目文件的文件夹（请参阅[路径如何解析 (How paths resolve)](workspace.md#how-paths-resolve)）；若要将路径锚定到项目文件夹，请以 `{project_dir}` 开头。`griptape-nodes-provenance` 位于工作区下，因此单个存储库即可保存该工作区内所有工作流和项目的文件历史记录。如果某个项目希望拥有独立的溯源存储库，可将其设置为 `{project_dir}/griptape-nodes-provenance`。

## 在宏中使用目录名称 (Using directory names in macros) {: #using-directory-names-in-macros }

目录名称可以在任何宏中作为变量使用。解析宏时，项目系统会自动将目录名称替换为其配置的路径：

```
Template:  {outputs}/{file_name_base}.{file_extension}
           ↓
Resolved:  outputs/my_image.png
```

您无需在调用时手动提供目录值——它们来自目录定义。目录名称是**保留字 (reserved)**：如果您尝试传入与某个目录同名的变量，系统会报错并拒绝，以防止产生歧义。

## 自定义目录路径 (Customizing directory paths) {: #customizing-directory-paths }

在 `griptape-nodes-project.yml` 中覆盖某个目录的路径：

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  outputs:
    path_macro: "renders/final"
```

现在，任何宏中的 `{outputs}` 都会解析为 `renders/final`，而不是 `outputs`。

## 目录说明 (Directory descriptions) {: #directory-descriptions }

每个目录定义都可以带有一个可选的 `description`——用通俗易懂的语言说明该目录的用途和使用方式。这些说明会显示在展示项目目录的工具中（例如 GUI 中的 Project Management 界面），并使手动编辑的项目 YAML 文件更易于理解。

```yaml
directories:
  outputs:
    path_macro: "renders/final"
    description: "Final renders ready for delivery to clients."
```

`description` 是可选的，默认为 `null`。若要在覆盖配置中清除从基础模板或父模板继承的说明，请将其设置为 `null`：

```yaml
directories:
  outputs:
    description: null
```

## 添加新目录 (Adding new directories) {: #adding-new-directories }

添加默认配置中不存在的新目录：

```yaml
directories:
  deliverables:
    path_macro: "client_deliverables"
```

添加后，`{deliverables}` 即可在任何宏中使用。

## 带有宏的目录路径 (Directory paths with macros) {: #directory-paths-with-macros }

`path_macro` 字段支持波浪号 (`~`) 展开、宏语法以及环境变量引用：

```yaml
directories:
  downloads:
    path_macro: "~/Downloads"
```

无论在哪台计算机上运行，这都会将 `downloads` 目录映射到当前用户的 Downloads 文件夹。

```yaml
directories:
  outputs:
    path_macro: "$OUTPUT_BASE/renders"
```

如果在您的系统环境中（或项目的 `environment` 部分中）设置了 `$OUTPUT_BASE`，在解析路径时就会自动将其替换进去。

您还可以在目录路径中引用内置变量：

```yaml
directories:
  outputs:
    path_macro: "{workflow_dir}/renders"
```

这会将输出文件放置在当前工作流旁边的 `renders` 文件夹中，而不是那里默认的 `outputs` 文件夹中。

## 按平台区分的路径 (Per-platform paths) {: #per-platform-paths }

当不同操作系统上的正确路径有所区别时，目录的 `path_macro` 可以是一个单一字符串（在所有平台上通用），也可以是一个按平台区分的映射。当 Linux、macOS 和 Windows 上的协作者共享同一个工作区，且某个目录在各个平台上需要使用不同的绝对路径位置时，可以使用此配置。

```yaml
directories:
  scratch:
    path_macro:
      linux: "/mnt/fast-scratch"
      darwin: "/Volumes/scratch"
      windows: "D:/scratch"
      default: "{workspace_dir}/scratch"
```

在解析时，引擎会选择与当前运行平台（`linux`、`darwin` 或 `windows`）匹配的条目。如果未设置当前活动平台的键，则会回退到 `default`。这四个键中至少必须提供一个；否则项目将无法通过验证。

```yaml
directories:
  models:
    path_macro:
      darwin: "~/Library/Caches/models"
      default: "{workspace_dir}/.models"
```

按平台配置的值支持与字符串形式完全相同的语法——波浪号展开、环境变量和宏在每个平台上都以相同的方式工作。

该映射在覆盖合并期间是**原子性的 (atomic)**：提供按平台映射的子模板会完全替换父模板的 `path_macro`，而不是逐个键进行合并。若要保留某个平台的值并覆盖另一个平台的值，请将所有需要保留的键一并重新列出。

## 保留名称 (Reserved names) {: #reserved-names }

目录名称在整个变量命名空间中都是保留字。您不能在宏调用中将目录名称作为用户提供的变量传入——如果尝试这样做，系统将返回错误。这可以防止因变量名称冲突而意外覆盖目录路径。

内置变量（`project_dir`、`workspace_dir`、`workflow_name`、`workflow_dir`、`static_files_dir`）同样也是保留字，无法被覆盖。请参阅[环境与内置变量 (Environment & Builtin Variables)](environment.md)。
