# 制品溯源 (Artifact Provenance) {: #artifact-provenance }

!!! note "包含此功能的订阅方案 (Which plans include it)"

    制品溯源包含在 Professional 和 Enterprise 方案中，且默认开启。在其他方案上，文件会按原有方式保存，不会写入溯源记录。

    在 Professional 方案上，你可以选择每个项目记录的内容。在 Enterprise 方案上，由组织管理员为整个组织统一设置；一旦管理员进行了设置，各个项目便无法自行更改。请参阅[选择要记录的内容](#choosing-what-gets-recorded)。

当节点保存图像、视频或音频文件时，Griptape Nodes 会在工作区的溯源文件夹中为其写入一条**溯源记录 (provenance record)**：这是一个简短的 YAML 文件，记载了是哪个节点生成了该文件、使用了哪些设置、源自哪些其他文件，以及在哪个工作流中生成。记录绝不会被编辑或覆盖，因此一个文件的所有记录构成了产生该文件的每次保存操作的历史记录。

这些记录可以回答诸如“这个画面是由什么提示词和随机种子生成的？”、“这次编辑是从哪张源图像开始的？”以及“把渲染出这个镜头的工作流还原给我”之类的问题。

## 哪些内容会生成记录 (What gets a record) {: #what-gets-a-record }

Griptape Nodes 会记录节点通过 Griptape Nodes 保存的图像、视频和音频文件。节点通过其他方式自行写入的文件不会生成记录，其他类型的文件（例如文本文件以及你保存的工作流文件）也不会生成记录。

在独立算子库 Worker 进程中运行的节点所保存的文件，以及图像序列帧，目前暂不记录。

每次保存都会获得各自独立的记录，因此覆盖保存某个文件时，会在旧记录旁边新增一条记录，而不是替换旧记录。

## 记录的存放位置 (Where records go) {: #where-records-go }

记录存放在工作区根目录下的 `griptape-nodes-provenance` 文件夹中。同一个文件夹保存了该工作区中所有工作流和项目的记录，因此当你使用**另存为 (Save As)** 或在不同工作流之间切换时，文件的历史记录仍会集中保存在一起。

其内部包含两个文件夹，可通过两种方式查找相同的记录：

- **`by-path`** 镜像反映每个已保存文件的所在位置。`{workspace_dir}/outputs/images/hero_v001.png` 的记录位于 `griptape-nodes-provenance/by-path/outputs/images/hero_v001.png/` 下，每次保存对应一个 `.yaml` 文件。保存在工作区外部的文件位于 `by-path/_outside_workspace/` 下，后接其盘符或卷名（例如在 Windows 上为 `_outside_workspace/C/renders/...`，在 macOS 上为 `_outside_workspace/Volumes/Shared/...`）。
- **`by-hash`** 将每条记录归档在已保存文件的内容哈希值（content hash）下。即使你在 Griptape Nodes 外部移动或重命名了文件，只要未改变其字节内容，仍然可以在这里找到它的记录。

```text
griptape-nodes-provenance/
├── by-path/
│   └── outputs/
│       └── images/
│           └── edited_image_v001.png/
│               └── 20261204T211852892729Z-c82241b9.yaml    ← 溯源记录
└── by-hash/
    └── 34/
        └── 347faebaf4a414f369760669e98d3a78af9bc3c873c51df17f836fef2418ab72/
            └── 20261204T211852892729Z-c82241b9.yaml        ← 指向该记录的指针
```

记录的文件名即为其**记录 ID (record id)**：由保存时间（UTC，精确到微秒）加上随机后缀组成。按名称对文件夹中的记录进行排序即为按时间排序，因此最后一条就是最新的一次保存。

存放位置由你的项目决定：即 `griptape-nodes-provenance` [目录](projects/directories.md)和 [`save_artifact_provenance`](projects/situations.md#save_artifact_provenance) 情境。项目可以将它们指向其他位置，例如设为 `{project_dir}/griptape-nodes-provenance` 以按项目分别保存记录库。

## 查找文件的记录 (Finding the record for a file) {: #finding-the-record-for-a-file }

**按路径查找 (By path)**：打开 `griptape-nodes-provenance/by-path/`，然后沿着已保存文件在工作区内的路径一直找到以该文件自身命名的文件夹。该文件夹中的每个 `.yaml` 文件代表该文件的一次保存；按名称排在最后一个的文件即为最新记录。

**按内容查找 (By content)**（适用于已被移动、重命名或复制的文件）：

1. 计算文件的 BLAKE2b-256 哈希值。使用 Python 3：

    ```bash
    python3 -c "import hashlib, sys; print(hashlib.blake2b(open(sys.argv[1], 'rb').read(), digest_size=32).hexdigest())" path/to/file.png
    ```

    在 Linux 上，运行 `b2sum -l 256 path/to/file.png` 也会输出相同的哈希值。

1. 打开 `griptape-nodes-provenance/by-hash/<哈希值前两个字符>/<完整哈希值>/`。

1. 其中的每个 `.yaml` 文件都是一个指针。其 `record` 字段给出了该记录在 `griptape-nodes-provenance` 内部的相对路径：

    ```yaml
    "schema_version": "1.0.0"
    "record": "by-path/outputs/images/edited_image_v001.png/20261204T211852892729Z-c82241b9.yaml"
    "artifact_path": "{outputs}/images/edited_image_v001.png"
    ```

如果该文件夹不存在，说明当前溯源文件夹中没有与该文件当前字节内容匹配的记录：它可能在保存后被编辑过、来自其他地方，或者保存在将记录存于另一个溯源文件夹的项目或工作区中。

## 记录中包含的内容 (What a record holds) {: #what-a-record-holds }

以下记录对应一张在默认的 **Full workflow**（完整工作流）级别下保存的图像。在其工作流中，**Make Image** 节点绘制了一个方块，**Edit Image** 节点对其进行了模糊处理；这条记录针对的是模糊处理后的图像。捕获机器上的路径已缩写为 `{workspace_dir}`，且 `payload` 中标有 `...` 的位置已作省略：

```yaml
# Griptape Nodes artifact provenance record (schema 1.0.0).
# One immutable record per save event; never edited or overwritten.
# The 'payload' block is the ONLY faithful representation of node/workflow state.
# Everything else is identity, lineage, and display-level context.
"schema_version": "1.0.0"
"record_id": "20261204T211852892729Z-c82241b9"
"saved_at": "2026-12-04T21:18:52.897205+00:00"
"capture_policy": "full_workflow_snapshot"
"relationship": "produced"
"engine_version": "v0.114.0"
"summary_line": "Edit Image [EditImage, Provenance Demo 0.1.0] in 'provenance_demo_workflow' — image='{outputs}/images/made_image_v001.png' → {outputs}/images/edited_image_v001.png"

# The saved file's identity: final on-disk truth for this save event.
"artifact":
  "path_at_save": "{workspace_dir}/outputs/images/edited_image_v001.png"
  "macro_path": "{outputs}/images/edited_image_v001.png"
  "file_name": "edited_image_v001.png"
  "content_hash": "blake2b-256:347faebaf4a414f369760669e98d3a78af9bc3c873c51df17f836fef2418ab72"
  "size_bytes": 2914

# Which node performed the save; identity_source says attested vs inferred.
"producing_node":
  "name": "Edit Image"
  "node_type": "EditImage"
  "library_name": "Provenance Demo"
  "library_version": "0.1.0"
  "identity_source": "explicit"

# LOSSY display-only projection of parameter values. Do not rehydrate from this;
# the payload block is the truth. exclude_from_metadata parameters are omitted
# here (and named in parameters_omitted) but present in the payload, when the
# payload holds the node.
"parameters_preview":
  "image": "{outputs}/images/made_image_v001.png"
  "blur_radius": 3.0
  "output_file": "edited_image.png"

# Workflow context at save time; absent means the workflow was never saved.
"workflow":
  "name": "provenance_demo_workflow"
  "flow_name": "ControlFlow_1"
  "created": "2026-11-30T12:00:00+00:00"
  "modified": "2026-11-30T12:00:00+00:00"
  "engine_version_created_with": "0.114.0"
"situation":
  "name": "save_node_output"
  "macro": "{outputs}/{file_extension_directory?:/}{sub_dirs?:/}{file_name_base}_v{###}.{file_extension}"
  "policy":
    "on_collision": "create_new"
    "create_dirs": true
  "variables":
    "file_name_base": "edited_image"
    "file_extension": "png"
    "node_name": "Edit Image"

# Lineage: one entry per artifact this save was made from. record_id null =
# chain break (the source has no record). content_hash is the source AS CONSUMED.
"sources":
- "path_at_use": "{workspace_dir}/outputs/images/made_image_v001.png"
  "macro_path": "{outputs}/images/made_image_v001.png"
  "parameter_name": "image"
  "record_id": "20261204T211852415168Z-07f6a497"
  "content_hash": "blake2b-256:92db4156480e1518d59a126efd89c980ca9b698a1b5060eaf2e6c4f40e2ddedd"
  "matches_latest_record": true
  "summary": "Make Image [MakeImage, Provenance Demo 0.1.0] in 'provenance_demo_workflow' — output_file='made_image.png' → {outputs}/images/made_image_v001.png"

# Engine-deserializable truth; each field explains itself below.
"payload":
  "serialized_node":
    # ... the Edit Image node and its parameter values, about 120 lines
# The ENTIRE workflow as a runnable .py workflow file's text.
# Extract workflow_file_content to disk and any Griptape Nodes engine loads it.
  "serialized_workflow":
    "workflow_file_content": |
      # /// script
      # [tool.griptape-nodes]
      # name = "provenance_demo_workflow"
      # engine_version_created_with = "0.114.0"
      # node_libraries_referenced = [["Provenance Demo", "0.1.0"]]
      # ...
      # ///

      async def build_workflow() -> None:
          ...
          with GriptapeNodes.ContextManager().flow(GriptapeNodes.ContextManager().get_current_flow().flow_name):
              node1_name = (await GriptapeNodes.ahandle_request(CreateNodeRequest(node_type='MakeImage', specific_library_name='Provenance Demo', node_name='Make Image', ...))).node_name
              node2_name = (await GriptapeNodes.ahandle_request(CreateNodeRequest(node_type='EditImage', specific_library_name='Provenance Demo', node_name='Edit Image', ...))).node_name
              await GriptapeNodes.ahandle_request(CreateConnectionRequest(source_node_name=node1_name, source_parameter_name='image', target_node_name=node2_name, target_parameter_name='image', initial_setup=True))
              with GriptapeNodes.ContextManager().node(node2_name):
                  await GriptapeNodes.ahandle_request(SetParameterValueRequest(parameter_name='blur_radius', node_name=node2_name, value=decode_value(top_level_unique_values_dict['a416ea84421fa7e1351582da48235bac']), initial_setup=True, is_output=False))
              ...
    "workflow_file_hash": "blake2b-256:fa00655de56cf2eeab6a52ed276427682105d59c9a3fcbcd0af3578e80d7cfbb"
```

| 字段 | 说明 |
| :--- | :--- |
| `record_id`, `saved_at` | 标识这是哪一次保存，以及保存发生的时间（UTC）。 |
| `capture_policy` | 记录包含的信息量，对应项目文件中配置的[捕获级别](#capture-levels)取值。 |
| `summary_line` | 用单行文本概括节点、其所属算子库、工作流以及保存的文件名称。 |
| `artifact` | 已保存的文件信息：落盘位置、项目路径（如 `{outputs}/...`，在拥有相同项目的任何机器上均可使用）、文件名、大小和内容哈希。当 Griptape Nodes 为了匹配文件实际内容而更改了文件扩展名时，会出现 `extension_coerced_from`，其中记录了节点原本请求的扩展名。 |
| `producing_node` | 保存该文件的节点、其类型，以及它来自的算子库和版本。当节点明确声明了自身时，`identity_source` 为 `explicit`；当保存操作未指明节点、记录改为登记当时正在运行的节点时，则为 `inferred_resolving_node`（当多个节点同时运行时，此推断可能不准，且不包含算子库或版本信息）。无法识别节点时该字段缺失；此时记录中也不会包含预览、`sources` 以及节点副本。 |
| `parameters_preview` | 保存时节点的设置（如提示词、模型、随机种子或模糊半径），以易于阅读的形式呈现：媒体文件显示为其路径，而保存在内存中的图像则显示为包含名称和大小的单行文本，例如 `ImageArtifact 'render.png' (300 KB)`。仅供阅读参考：`payload` 中才保存着精确值。 |
| `parameters_omitted` | 节点所属算子库从预览中排除的设置名称列表。若未排除任何设置则省略此字段。 |
| `workflow` | 节点运行所在的工作流及其创建和修改日期。如果工作流从未保存过，或者文件是在工作流外部保存的，则省略此字段。 |
| `situation` | 文件保存时所经过的保存规则，以及填入其中的变量值。 |
| `sources` | 生成此文件所依据的源文件列表；详见下文。 |
| `payload` | 可粘贴回工作流中的节点副本；在 **Full workflow** 级别下，还包含整个工作流的副本。 |

### 源文件与血缘谱系 (Sources and lineage) {: #sources-and-lineage }

节点为生成当前文件而读取的每一个文件（例如节点所编辑的图像或所延展的视频片段），在 `sources` 中都有对应的一个条目。每个条目都会给出该文件传入时所通过的参数名、路径以及节点读取它时的内容哈希。

当源文件本身也有溯源记录时，`record_id` 会指明该记录，且 `summary` 会复制其摘要行，从而让你可以沿着生成它的每一个步骤向上追溯：打开源文件的记录（位于其 `macro_path` 或 `path_at_use` 对应的文件夹中）并以此类推。如果源文件在其最新一条记录之后被修改过，则 `matches_latest_record` 为 `false`，表明该记录描述的是该源文件的早期版本。

`record_id` 为 `null` 表示血缘链在此中断：源文件没有溯源记录（例如它是你外部导入的文件，或在开启溯源功能之前保存的文件）。其路径和哈希值仍会被记录下来。

### 有效载荷 (The payload) {: #the-payload }

`payload` 块记录了生成该文件时的精确状态：

- `serialized_node`：生成该文件的节点及其所有参数值，格式与 Griptape Nodes 复制和粘贴节点时使用的格式完全相同。仅当节点无法序列化时才会省略此项，此时引擎日志中会记录一条指明该节点的错误。
- `serialized_workflow`：以工作流 `.py` 文件文本形式（`workflow_file_content`）保存的完整工作流及其哈希值。仅在 **Full workflow** 级别下存在。

在 **Full workflow** 级别下，单条记录的大小至少与它所包含的工作流文件相当。

## 捕获级别 (Capture levels) {: #capture-levels }

每条记录均按以下三个级别之一进行保存，级别决定了记录中包含的信息量：

| 级别 | 项目文件配置值 | 记录包含的内容 |
| :--- | :--- | :--- |
| **Full workflow**（完整工作流） | `full_workflow_snapshot` | 包含 **Producing node only** 中的所有内容，外加整个工作流的完整副本。 |
| **Producing node only**（仅生成节点） | `producing_node_only` | 已保存的文件、生成它的节点及其设置、所依据的源文件，外加可粘贴回工作流的该节点副本。 |
| **Off**（关闭） | `no_provenance_recorded` | 不写入任何记录。 |

默认情况下，图像、视频和音频均按 **Full workflow** 级别进行记录。

如何选择捕获级别取决于你的订阅方案；请参阅[选择要记录的内容](#choosing-what-gets-recorded)。

## 选择要记录的内容 (Choosing what gets recorded) {: #choosing-what-gets-recorded }

Professional 和 Enterprise 方案在不同的位置设置溯源级别：

| 维度 | Professional | Enterprise |
| :--- | :--- | :--- |
| 设置人员 | 任何编辑该项目的人员 | 组织管理员 |
| 设置位置 | **Manage Projects** 中的 **Provenance** 卡片 | Permission Editor（权限编辑器）中的 **Provenance** 行 |
| 生效范围 | 当前正在编辑的项目 | 权限模板所覆盖的每个许可证密钥，或仅限其限定作用域的项目 |
| 可执行的操作 | 将每种文件类型设置为任意级别 | 将每种文件类型设置为任意级别，且项目无法自行更改 |

### Professional：按项目设置 (Professional: per project) {: #professional-per-project }

**Manage Projects** 中的 **Provenance** 卡片用于为你正在编辑的项目设置图像、视频和音频的捕获级别；请参阅项目 GUI 指南中的 [Provenance](projects/gui_guide.md#provenance)。

![Manage Projects 中的 Provenance 卡片，其中 Images 设为 Producing node only，Video 设为 Full workflow，Audio 设为 Off](../assets/img/projects/projects-gui-provenance.png)

该卡片会将设置保存到项目文件的 `provenance` 块中，你也可以使用[捕获级别](#capture-levels)中的项目文件配置值手动编辑该块：

```yaml
provenance:
  per_artifact_type:
    image: full_workflow_snapshot
    video: producing_node_only
```

在此示例中，图像按 **Full workflow** 记录，视频按 **Producing node only** 记录，而未列在表中的音频则不记录任何内容。没有 `provenance` 块的项目将使用[默认值](#capture-levels)。定制指南中的[溯源设置](projects/customization.md#provenance-settings)提供了更多详细信息。

### Enterprise：面向整个组织 (Enterprise: for the whole organization) {: #enterprise-for-the-whole-organization }

管理员可以在[权限编辑器 (Permission Editor)](../enterprise/admin_dashboard.md#provenance) 的 **Provenance** 行中将每种文件类型设置为 **Full workflow**、**Producing node only** 或 **Off**，或者在 [Raw Cedar](../enterprise/cedar_policies.md#limit-provenance-records) 策略模板中对 `RecordArtifactProvenance` 检查点设置 `forbid` 规则。

![权限编辑器的 Provenance 分类，其中图像溯源设为 Producing node only，视频和音频设为 Full workflow](../assets/img/enterprise/admin_dashboard-permission_editor-provenance.png)

在 Enterprise 方案上不会显示 **Provenance** 卡片，因此创作者无法从 **Manage Projects** 中更改溯源设置。一旦管理员将任何 **Provenance** 行设置为低于 **Full workflow**，或者 Raw Cedar 模板中指定了 `RecordArtifactProvenance`，项目文件中的 `provenance` 块也会被忽略：每种文件类型均从 **Full workflow** 起步，再由管理员的选项将其下调。在此之前，各项目自身的 `provenance` 块照常生效（与 Professional 方案一致）。

如果某个项目没有配置存放记录的位置（例如基于 [0.x 模板](#projects-on-a-0x-template)创建的项目），则无法保存需要记录的文件：节点会执行失败并说明原因。

是否具备溯源功能由订阅方案决定，因此任何策略模板都无法为不包含此功能的方案开启溯源。

## 当记录无法写入时 (When a record can't be written) {: #when-a-record-cant-be-written }

如果 Griptape Nodes 无法写入某个文件的溯源记录，它也不会保存该文件。节点会执行失败，并在错误消息中说明无法写入记录的原因（例如存放溯源文件夹的磁盘已满或为只读状态）。正在被覆盖保存的文件则会保留其原有的内容。

请先解决该问题，然后重新运行节点。

## 基于 0.x 模板的项目 (Projects on a 0.x template) {: #projects-on-a-0x-template }

`project_template_schema_version` 以 `0.` 开头的项目不会生成任何溯源记录。0.x 默认配置中没有溯源文件夹，也没有针对记录的保存规则，因此其文件会照常保存而不附带记录。在 Enterprise 方案上，一旦管理员设置了溯源策略，这类项目中需要写入记录的保存操作就会失败（请参阅 [Enterprise：面向整个组织](#enterprise-for-the-whole-organization)）。若要启用记录功能，请在 **Manage Projects** 中使用 "Upgrade schema" 操作将项目升级到当前默认的 1.x 模板架构；请参阅[跨主版本号升级](projects/projects.md#upgrading-across-a-major)。升级操作同时会将 `outputs`、`inputs` 及其他项目目录移入当前所运行工作流的文件夹下；请参阅[目录](projects/directories.md)。
