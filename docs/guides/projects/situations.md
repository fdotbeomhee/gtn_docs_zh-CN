# 场景策略 (Situations) {: #situations }

场景策略 (situation) 是命名的文件保存场景。它定义了：

- 文件保存在**何处**（通过宏模板）
- 当目标位置已存在同名文件时**如何处理**（通过冲突策略）
- 如果保存失败**该怎么办**（通过可选的回退场景策略）

当节点需要保存文件时，它会指定所处的场景策略名称（例如 `save_node_output`），项目系统随后使用该场景策略的宏解析出具体路径并应用冲突策略。

## 冲突策略 (Collision policies) {: #collision-policies }

| 策略         | 行为                                                                                                                                                                                                                 |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create_new` | 递增文件名中的计数器，直到找到不冲突的名称。宏可以包含 `{_index?:NN}`（可选——首次保存时省略，发生冲突时追加编号）或 `{_index:NN}`（必填——从首次保存起就带有编号）。如果两者均未包含，系统在发生冲突时会在解析出的文件名后追加 `_1`、`_2`…… |
| `overwrite`  | 不经询问直接替换现有文件。                                                                                                                                                                                           |
| `fail`       | 如果文件已存在，则停止并报告错误。                                                                                                                                                                                   |

`create_dirs` 字段控制是否自动创建中间父目录（设为 `true` 时如同 `mkdir -p` 自动创建；设为 `false` 时若父目录缺失则报错）。

## 回退方案 (Fallbacks) {: #fallbacks }

一个场景策略可以指定另一个回退场景策略 (fallback situation)。如果主场景策略无法解析其宏（例如由于缺少必填变量），系统就会尝试使用回退场景策略。默认的 `save_file` 场景策略是大多数其他场景策略所使用的最简回退方案。

## 默认场景策略 (Default situations) {: #default-situations }

### `save_file` {: #save_file }

```
macro:  {file_name_base}{_index?:03}.{file_extension}
policy: create_new, create_dirs: true
```

保存在项目根目录（或调用方路径上下文所指定的任何位置）的通用文件保存规则。这是大多数其他场景策略的回退方案。`{_index?:03}` 变量采用零填充且为可选项——首次保存时省略，发生冲突时依次为 `001`、`002`……（在整个序列中保持填充宽度一致）。

### `copy_external_file` {: #copy_external_file }

```
macro:    {inputs}/{node_name?:_}{parameter_name?:_}{file_name_base}{_index?:03}.{file_extension}
policy:   create_new, create_dirs: true
fallback: save_file
```

当用户将外部文件复制或拖入项目时使用。文件会被放置在 `inputs` 目录中。节点名称和参数名称会作为可选前缀添加到文件名前面，以帮助识别文件的来源。

**示例：**

```
node_name="LoadImage", parameter_name="source", file_name_base="photo", file_extension="jpg"
→ inputs/LoadImage_source_photo.jpg

node_name not provided, file_name_base="photo", file_extension="jpg"
→ inputs/photo.jpg
```

### `download_url` {: #download_url }

```
macro:    {inputs}/{sanitized_url}
policy:   overwrite, create_dirs: true
fallback: save_file
```

当节点从 URL 下载文件时使用。URL 会被清理转换为安全的文件名。从同一个 URL 下载的文件会被直接覆盖，而不会重复创建副本。

### `save_node_output` {: #save_node_output }

```
macro:    {outputs}/{sub_dirs?:/}{node_name?:_}{file_name_base}{_index?:03}.{file_extension}
policy:   create_new, create_dirs: true
fallback: save_file
```

当节点生成并保存输出时使用。文件会进入 `outputs` 目录。可选的子目录 (`{sub_dirs?:/}`) 允许在 outputs 内部嵌套多层子文件夹。节点名称作为可选前缀。

**示例：**

```
outputs="outputs", node_name="ImageGen", file_name_base="render", _index=1, file_extension="png"
→ outputs/ImageGen_render001.png

sub_dirs="lighting/pass_a", node_name="ImageGen", file_name_base="render", file_extension="exr"
→ outputs/lighting/pass_a/ImageGen_render.exr
```

### `save_output_directory` {: #save_output_directory }

```
macro:  {outputs}/{sub_dirs?:/}{dir_name}_v{###}
policy: create_new, create_dirs: true
```

当节点将其输出写入一个文件夹而不是单个文件时使用。每次运行都会创建一个带编号的新文件夹，因此早期的结果绝不会被覆盖。编号从磁盘上已有的最高版本继续向上递增，并会填补中间缺失的空隙。

**示例：**

```
dir_name="renders"
→ outputs/renders_v001      (first run)
→ outputs/renders_v002      (second run)
```

### `save_file_sequence` {: #save_file_sequence }

```
macro:  {outputs}/{file_extension_directory?:/}{sub_dirs?:/}{file_name_base}_v{###}/{file_name_base}.####.{file_extension}
policy: create_new, create_dirs: true
```

当节点写入一系列带编号的文件（例如从视频中提取的序列帧）时使用。每次运行都会获得其专属的版本文件夹，而其中的序列帧则单独编号。

两组 `#` 符号各司其职。花括号内的 `{###}` 是文件夹的版本号。花括号外的裸 `####` 则是放置每一帧帧号的位置。一个宏中只允许包含一个 `{###}`，因此请使用不带花括号的形式表示帧号。有关帧编号的更多信息，请参阅[序列 (Sequences)](sequences.md)。

**示例：**

```
file_name_base="frames", file_extension="png"
→ outputs/images/frames_v001/frames.0001.png
→ outputs/images/frames_v001/frames.0002.png
→ outputs/images/frames_v002/frames.0001.png   (second run)
```

上述两个场景策略随当前版本的项目模板一起提供。基于旧版模板创建的项目不包含它们，因此节点会回退使用生成相同目录布局的内置宏。

### `save_preview` {: #save_preview }

```
macro:    {previews}/{drive_volume_mount?:/}{source_relative_path?:/}{source_file_name}.{preview_format}
policy:   overwrite, create_dirs: true
fallback: save_file
```

用于生成预览缩略图。预览图会镜像反映源文件的目录层级结构，从而确保每个源文件恰好对应一张预览图。预览图采用直接覆盖策略而不进行版本控制。`previews` 目录默认为 `.griptape-nodes-previews`（隐藏文件夹）。

### `save_static_file` {: #save_static_file }

```
macro:    {workflow_dir?:/}{static_files_dir}/{file_name_base}{###?:^_}.{file_extension}
policy:   overwrite, create_dirs: true
fallback: save_file
```

由静态文件管理器用于保存静态资产。文件会进入当前工作流所在目录下的 `static_files_dir` 子目录中。重新生成时这些文件会被覆盖。如果某个节点改为使用 `create_new` 策略保存，则会保留现有文件并在发生冲突时获得补零编号的名称：先是 `image.png`，随后是 `image_001.png`、`image_002.png`。基于旧版模板创建的项目在此处使用的是 `{file_name_base}.{file_extension}`，因此在旧版项目中发生冲突时会被命名为 `image_1.png`。

### `save_temp_file` {: #save_temp_file }

```
macro:    {temp}/{node_name?:_}{file_name_base}{_index?:03}.{file_extension}
policy:   overwrite, create_dirs: true
fallback: save_file
```

当节点在处理期间需要写入中间文件或临时暂存文件时使用（例如在色彩空间转换步骤之间写入的临时 EXR 文件）。文件会进入 `temp` 目录，并且应由节点在使用完毕后自行删除。

### `save_artifact_provenance` {: #save_artifact_provenance }

```
macro:    {griptape-nodes-provenance}/by-path/{drive_volume_mount?:/}{source_relative_path?:/}{source_file_name}/{provenance_record_id}.yaml
policy:   fail, create_dirs: true
fallback: none
```

仅存在于模板架构 1.x 的默认配置中。当启用溯源记录时，用于指定已保存文件的溯源记录存放在何处（请参阅[溯源设置 (Provenance settings)](customization.md#provenance-settings)）。每次保存都会生成一条以唯一记录 ID 命名的独立记录，因此记录绝不会被覆盖。`by-path` 下的文件夹结构镜像反映了所保存文件的存放路径。

### `save_workflow` {: #save_workflow }

```
macro:    {workspace_dir}/{sub_dirs?:/}{file_name_base}.{file_extension}
policy:   overwrite, create_dirs: true
fallback: save_file
```

每次写入工作流文件时都会使用此场景策略：包括您手动保存时，以及编辑器为您创建工作流文件时（例如派生工作流分支，或从模板创建副本）。这些操作都会走此场景策略，因此将 `save_workflow` 指向其他位置会一并移动所有这些操作生成的文件，而不仅仅是手动保存的文件。

工作流文件保存在工作区根目录下，并通过可选的 `{sub_dirs?:/}` 前缀保留任何子目录层级结构。保存工作流会直接覆盖现有文件而不进行版本递增；如果希望生成带编号的保存序列，请参阅下文的 [`create_versioned_workflow`](#create_versioned_workflow)。

**示例：**

```
workspace_dir="/projects/demo", file_name_base="my_workflow", file_extension="py"
→ /projects/demo/my_workflow.py

sub_dirs="archived", file_name_base="my_workflow", file_extension="py"
→ /projects/demo/archived/my_workflow.py
```

### `create_versioned_workflow` {: #create_versioned_workflow }

```
macro:    {workspace_dir}/{sub_dirs?:/}{file_name_base}_v{_index:03}.{file_extension}
policy:   create_new, create_dirs: true
fallback: save_file
```

当以保存新版本的意图保存工作流时使用。每次保存都会使用序列中的下一个补零编号生成一个新文件——`my_workflow_v001.py`、`my_workflow_v002.py`……——从而让用户能够保留历史快照而不会覆盖早期的工作成果。

版本递增是由**宏驱动的 (macro-driven)**：当执行版本化保存时，引擎会将上一次保存的路径与此场景策略的宏进行反向匹配，并提取宏定义的每一个变量（包括绑定的补零槽位）。下一次保存会原样复用这些变量，并通过冲突递增检测将补零索引推进到超过所有现有文件。由于版本后缀没有任何硬编码逻辑，因此自定义该宏（例如将 `_v{_index:03}` 替换为 `.{_index:04}`）依然能够正常工作——新的模式将同时成为正向保存和反向匹配的契约。

> **提示：** 自定义项目可以将自动索引槽位切换为更直观的 `_v{###}` 语法（请参阅[序列槽位 (`{###}`)](macros.md#sequence-slot)）。在默认的 3 位数情况下，它的行为与 `{_index:03}` 完全一致，并且在超过 `999` 时能够自然溢出扩展位数，而不是报错或截断。

在 API 层，通过在 `SaveWorkflowRequest` 上传入 `create_versioned=True` 来选择此场景策略；UI 则将其作为单独的菜单项公开（例如“Save As New Version”）。有关自动索引规则，请参阅[宏 — 数字填充 (Macros — Numeric padding)](macros.md#numeric-padding)。

> **注意**：如果直接修改 `save_workflow` 使其使用 `create_new`（而不是使用 `create_versioned_workflow` + 版本化标志），在保存时会发出警告。该配置虽然仍能运行——第一次保存会落盘为 `_v001`——但随后的每一次保存都会命中就地覆盖分支并反复写回 `_v001`，而不会递增到 `_v002`。若需要真正的版本控制，请使用 `create_versioned_workflow`。

**示例：**

```
workspace_dir="/projects/demo", file_name_base="my_workflow", file_extension="py"
  First save  → /projects/demo/my_workflow_v001.py
  Second save → /projects/demo/my_workflow_v002.py
  Third save  → /projects/demo/my_workflow_v003.py
```

## 节点如何使用场景策略 (How nodes use situations) {: #how-nodes-use-situations }

节点使用哪个场景策略是由编写该节点的开发者决定的，而不是由用户在节点面板上选择的。保存文件的节点使用 `ProjectFileParameter`，而场景策略名称在构建该参数时就已经内置其中。**节点外观上没有用于选择场景策略的字段。** 节点只显示一个文件名参数（通常称为 **Output File**），而场景策略则在幕后发挥作用。

该文件名参数*就是* `ProjectFileParameter`。您在其中输入的任何内容都会成为 `file_name_base` 和 `file_extension` 变量，再由场景策略的宏决定文件最终落盘的实际位置。因此，在使用 `save_node_output` 的节点中输入 `render.png` 会生成 `outputs/MyNode_render.png`，而不是项目根目录下的 `render.png`。节点负责提供文件名部分；项目系统则负责提供其余所有部分（目录路径、内置变量）。

几乎所有的生成和保存节点都使用 `save_node_output`。其他场景策略则由它们所命名的系统模块各自调用：拖入文件使用 `copy_external_file`，URL 下载使用 `download_url`，缩略图使用 `save_preview`，而保存工作流则使用 `save_workflow`。

### 将单个节点的输出发送到完全不同的位置 (Sending one node's output somewhere else entirely) {: #sending-one-nodes-output-somewhere-else-entirely }

输入像 `render.png` 这样的普通文件名会让场景策略决定保存目标位置，这在绝大多数情况下正是您想要的行为。您还可以输入另外两种内容，以仅针对该节点覆盖默认位置：

- **相对文件夹路径** — 输入 `lighting/pass_a/render.png` 会将文件嵌套保存在该场景策略的目录内部，因此 `save_node_output` 会将其放置在 `outputs/lighting/pass_a/` 中。起始根目录仍然由场景策略决定。
- **绝对路径** — 输入 `/mnt/studio/renders/render.png`、`C:\renders\render.png` 或两者的 `file:///mnt/studio/renders/render.png` 写法。此时您指定了磁盘上的确切位置，因此场景策略不再拼接构建路径，文件会直接保存在您指定的位置：不会放入 `outputs` 目录、不会添加节点名称前缀，也不会在文件名中添加版本号。但当该位置已经存在同名文件时，仍然由该场景策略决定如何处理——在 `save_node_output` 下会生成 `render_1.png` 以免丢失此前的渲染结果——并且它仍然会自动创建路径中尚不存在的任何父文件夹。

网页地址不能作为保存目标位置。节点无法保存到 `https://example.com/render.png`，输入网址会直接报错，而不会在意想不到的地方创建文件。

由于绝对路径跳过了项目系统，它也同时失去了项目系统带来的可移植性：该路径特定于您的本地计算机，因此携带绝对路径的工作流在其他人的计算机上将找不到该位置。如果路径指定了当前计算机不存在的盘符（例如在 macOS 或 Linux 上打开包含 `C:` 的路径），系统会直接报错，而不会在某个意外位置创建名为 `C:` 的文件夹。当您希望更改*所有*节点的写入位置时，请改为编辑项目文件中的场景策略。

### 查看节点使用的是哪个场景策略 (Finding out which situation a node uses) {: #finding-out-which-situation-a-node-uses }

将鼠标悬停在节点的文件名参数上。其工具提示 (tooltip) 会指明所使用的场景策略名称，例如：

```
Output filename (uses 'save_node_output' situation template)
```

目前没有集中列出每个节点及其对应场景策略的面板，因此查看工具提示是检查特定节点的可靠方式。在自定义节点的源代码中，它对应传递给 `ProjectFileParameter` 的 `situation=` 参数。

### 在单个节点上覆盖场景策略 (Overriding a situation on one node) {: #overriding-a-situation-on-one-node }

若要在不编辑项目文件的情况下修改单个节点的写入位置，请点击该节点文件名参数上的**齿轮 (cog)** 按钮。这会创建一个连接到该参数的 **File Output Settings** 节点，其中已预先填入了该节点的场景策略和当前文件名。

File Output Settings 节点会将原本隐藏在幕后的场景策略配置暴露出来，每个字段都可以独立修改：

- **Situation**：选择任意场景策略，包括项目文件中的自定义场景策略。更改此项会重新加载下方的宏和冲突策略。
- **Macro**：路径模板，可针对当前这一条连接单独编辑。
- **If File Exists**：冲突策略（Increment Version、Overwrite Existing 或 Abort / Error）。
- **Auto Create Path**：是否自动创建缺失的父目录。

您在此处设置的任何内容仅对它所连接的那个节点生效。若要更改*所有*节点的写入位置，请改为编辑项目文件中的场景策略。

## 将文件的尺寸、帧率或编解码器写入文件名 (Putting a file's size, frame rate, or codec in its name) {: #putting-a-files-size-frame-rate-or-codec-in-its-name }

场景策略的宏可以包含正在保存的图像或视频的媒体属性信息。只需添加一个 `media.` 变量，引擎就会在保存文件时直接从文件中读取对应的值。节点无需任何代码修改，且适用于所有场景策略。

| 变量                  | 包含的值                                                                                                                                                                     | 适用的文件类型 |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `{media.width}`       | 像素宽度                                                                                                                                                                     | 图像、视频     |
| `{media.height}`      | 像素高度                                                                                                                                                                     | 图像、视频     |
| `{media.fps}`         | 每秒帧数，例如 `24` 或 `23.976`                                                                                                                                              | 视频           |
| `{media.duration}`    | 时长（秒）                                                                                                                                                                   | 视频           |
| `{media.codec}`       | 编解码器名称，例如 `h264`                                                                                                                                                    | 视频           |
| `{media.channels}`    | 颜色通道数量，例如 RGB 为 `3`                                                                                                                                                | 图像           |
| `{media.color_space}` | Pillow 图像模式（例如 `RGB` 或 `RGBA`）或 OpenImageIO 读取器的色彩空间标签（部分 JPEG 为 `srgb_rec709_scene`，部分 EXR 为 `lin_rec709_scene`，读取器未提供标签时为 `Unknown`） | 图像           |

例如，以下宏会将一张 1920x1080 的图像保存为 `render_1920x1080.png`：

```yaml
macro: "{outputs}/{file_name_base}_{media.width}x{media.height}.{file_extension}"
```

当某个变量不适用于当前文件时（例如图像上的 `{media.fps}`，或文本文件上的任何 `media.` 变量），该变量没有值。请使用 `?` 将其标记为可选，以便在无值时自动省略，而不会中止保存操作。将围绕它的分隔符文本放在变量花括号内部的冒号之后，这样当变量无值时分隔符文本也会一并省略：`^_` 会在值前面加上 `_`，而 `fps` 会在值后面加上 `fps`。以下宏会为图像和视频添加尺寸，并仅为视频添加帧率：

```yaml
macro: "{outputs}/{file_name_base}{media.width?:^_}{media.height?:^x}{media.fps?:fps:^_}.{file_extension}"
```

它会将文件分别保存为 `render_1920x1080.png`、`render_1920x1080_24fps.mp4` 和 `render.txt`。写在花括号外面的文本始终会保留，因此 `{file_name_base}_{media.width?}x{media.height?}` 会将文本文件保存为 `render_x.txt`。

注意事项：

- 这些值读取自文件的实际内容，而非文件扩展名。如果某个节点将 PNG 图像以 `.jpg` 文件名保存，系统仍会使用该 PNG 的实际尺寸。
- 引擎必须能够识别该文件格式，才能填充这些变量。
- 如果使用了不在上表中的 `media.` 名称，项目页面会显示警告。项目仍会正常加载，拼写错误的变量将被视为无值。
- `ListMediaVariablesRequest` 会返回当前引擎版本支持填充的每一个 `media.` 变量名称及其简短说明，供在场景策略文件路径模板中提供变量提示的工具使用。
- 节点不能自行提供自定义的 `media.` 值。该前缀专为引擎从文件中读取的属性而保留。
- 在文件序列中，每一帧都会在保存时被读取，因此 `media.` 变量可以用于单帧的文件名中。但它们在序列所在的文件夹名称中没有值，因为文件夹名称是在任何帧生成之前就已经确定的。
- 目前暂不支持读取音频文件属性，因此 `media.` 变量对音频文件没有值。

## 添加自定义场景策略 (Adding custom situations) {: #adding-custom-situations }

有关具体示例，请参阅[自定义指南 (Customization Guide)](customization.md)。

在您的项目文件中重新定义诸如 `save_node_output` 之类的默认场景策略，会直接改变所有使用该策略的节点的保存目标位置，无需对节点做任何编辑。而添加*全新的*场景策略，则只有在某处显式选用它时才会生效：要么是由自定义节点传入 `situation=`，要么是通过指向它的 **File Output Settings** 节点进行选择。
