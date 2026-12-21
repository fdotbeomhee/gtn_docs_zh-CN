# 使用项目系统 (Working with the Project System) {: #working-with-the-project-system }

**项目系统 (project system)** 是 Griptape Nodes 的集中式文件管理框架，负责跨所有工作流处理文件的组织、命名与保存操作。它消除了硬编码的文件路径，为文件操作提供了一致且可配置的方案。本页面介绍节点开发者一侧的内容：节点如何通过项目系统保存文件。

## 核心概念 (Concepts) {: #concepts }

项目系统背后的概念——工作区 (workspace)、项目模板 (project templates)、情境 (situations)、宏 (macros)、目录 (directories) 以及环境变量——记录在 [项目系统指南](../../guides/projects/index.md) 中：

- [概览](../../guides/projects/index.md) — 各个部分如何协同工作
- [情境 (Situations)](../../guides/projects/situations.md) — 具名文件保存场景、重名冲突策略以及默认情境的完整表格
- [宏 (Macros)](../../guides/projects/macros.md) — 用于构建文件路径的模板语法
- [目录 (Directories)](../../guides/projects/directories.md) — 宏中引用的逻辑名称到路径的映射
- [定制指南 (Customization Guide)](../../guides/projects/customization.md) — 用户如何通过 `griptape-nodes-project.yml` 覆盖路径与情境

面向节点作者的简明总结：**情境 (situation)** 用于命名文件保存场景（例如 `save_node_output`），其**宏 (macro)** 模板（例如 `{outputs}/{node_name?:_}{file_name_base}{_index?:03}.{file_extension}`）用于生成具体路径，而用户可以自定义所有这些内容，无需对你的节点代码做任何修改。

## 在节点中使用项目系统 (Using the Project System in Nodes) {: #using-the-project-system-in-nodes }

在节点中处理项目文件主要有两种模式：

### 模式 1：ProjectFileParameter（节点输出推荐首选） (Pattern 1: ProjectFileParameter (Recommended for Node Outputs)) {: #pattern-1-projectfileparameter-recommended-for-node-outputs }

当你的节点具有一个可供用户自定义配置的输出文件参数时，请使用 `ProjectFileParameter`。

```python
from griptape_nodes.exe_types.param_components.project_file_parameter import ProjectFileParameter
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape.artifacts.video_url_artifact import VideoUrlArtifact


class MyVideoNode(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Add regular output parameter
        self.add_parameter(
            Parameter(
                name="output_video",
                output_type="VideoUrlArtifact",
                tooltip="Generated video",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

        # Add project file parameter for output file configuration.
        # `situation` declares which situation this node saves under. It defaults
        # to "save_node_output", but pass it explicitly so the choice is visible.
        self._output_video_file = ProjectFileParameter(
            node=self,
            name="output_video_file",
            default_filename="output_video.mp4",
            situation="save_node_output",
        )
        self._output_video_file.add_parameter()

    def process(self) -> None:
        # ... generate video_bytes ...

        # Use build_file() to get a ProjectFileDestination
        dest = self._output_video_file.build_file()
        saved = dest.write_bytes(video_bytes)

        # Set the output parameter with the saved location
        self.parameter_output_values["output_video"] = VideoUrlArtifact(saved.location)
```

**关键要点：**

- `ProjectFileParameter` 会创建一个可供用户配置的界面参数
- 调用 `build_file()` 获取 `ProjectFileDestination` 实例
- 使用 `write_bytes()` 保存文件
- 通过 `saved.location` 访问已保存文件的 URL/路径

**情境是如何选定的：**

`situation` 参数是节点声明其所属情境的唯一位置。它是构造函数参数，而不是节点上的参数：用户永远不会在节点面板上看到或编辑情境字段。它默认为 `save_node_output`，因此省略它是合法的，但建议显式传入，以便阅读节点代码的人能够一眼看出使用的是哪个情境。

它创建的界面参数（通常命名为 `output_file`）保存的是文件名，而不是路径。`build_file()` 会将该文件名拆分为 `file_name_base` 和 `file_extension`，然后通过情境的宏进行解析，因此参数值只是最终路径的一部分。用户在 `save_node_output` 节点上输入 `render.png`，最终会得到 `outputs/MyNode_render.png`。

情境名称不会显示在参数值中，但会出现在 `add_parameter()` 生成的悬停提示中（`Output filename (uses 'save_node_output' situation template)`），用户正是通过这里了解到该情境的。

用户可以通过参数上的齿轮按钮按节点覆盖情境，点击后会生成一个预先填入你所声明情境的 `FileOutputSettings` 节点。当连接了该设置节点时，`build_file()` 会返回*该节点*的 `FileDestination`，而你传入的 `situation` 参数会被绕过。请选择如实描述你节点操作的情境，并让用户在此基础上按需重定向。

`build_file()` 会通过 `GetConnectedFileDestinationRequest` 读取已连接的设置节点，该请求会在设置节点所在的进程中得到应答，因此当你的节点在 Worker 中运行时也能正常工作。如果你的节点不经过 `ProjectFileParameter` 而直接读取已连接的设置节点，请自行发送该请求，并使用 `griptape_nodes.files.project_file` 中的 `file_destination_from_spec(spec, self.workflow)` 重建目标对象，以便从任何线程都能写入你节点所属的工作流。切勿按名称查找设置节点：Worker 进程中没有该节点。`ProjectDirectoryParameter` 和 `ProjectFileSequenceParameter` 也以同样的方式使用 `GetConnectedDirectoryDestinationRequest` 和 `GetConnectedFileSequenceDestinationRequest`。

**常见错误：未捕获 `write_bytes()` 的返回值**

```python
# WRONG - Don't do this:
dest = self._output_video_file.build_file()
dest.write_bytes(video_bytes)  # Return value not captured
artifact = VideoUrlArtifact(dest.location)  # Using dest, not saved file

# This will fail with: "Failed because missing required variables: file_extension, file_name_base"
```

**失败原因：** 诸如 `{file_extension}` 和 `{file_name_base}` 之类的宏变量是在 `write_bytes()` 保存文件并返回已保存文件对象时才解析的，而不是由 `build_file()` 解析的。在写入前使用 `dest.location` 会导致宏解析错误。

```python
# CORRECT:
dest = self._output_video_file.build_file()
saved = dest.write_bytes(video_bytes)  # Capture return value
artifact = VideoUrlArtifact(saved.location)  # Use saved file's resolved location
```

`saved` 对象包含已填入所有宏变量的完整解析文件路径。

### 模式 2：直接使用 ProjectFileDestination（适用于工具函数） (Pattern 2: ProjectFileDestination Directly (For Utility Functions)) {: #pattern-2-projectfiledestination-directly-for-utility-functions }

在工具函数中，或者不需要用户配置时，请直接使用 `ProjectFileDestination.from_situation()`。

```python
from griptape_nodes.files.project_file import ProjectFileDestination
from griptape.artifacts.video_url_artifact import VideoUrlArtifact


def frames_to_video_artifact(frames: list, fps: int = 30, video_format: str = "mp4") -> VideoUrlArtifact:
    """Convert a list of frames to a VideoUrlArtifact."""
    # ... process frames into video_bytes ...

    # Save using project file system
    dest = ProjectFileDestination.from_situation(filename=f"video.{video_format}", situation="save_node_output")
    saved = dest.write_bytes(video_bytes)

    return VideoUrlArtifact(saved.location)
```

**关键要点：**

- 使用 `from_situation()` 通过具名情境创建保存目标
- `filename` 参数是基础文件名（将由情境的宏进行转换）
- 情境（例如 `"save_node_output"`）决定了最终路径和重名冲突处理行为

### 标识保存文件的节点名称 (Naming the Node That Saved a File) {: #naming-the-node-that-saved-a-file }

通过 `ProjectFileParameter.build_file()` 保存的文件会自动标记保存它的节点、所属节点库以及节点库版本，因此溯源记录（参见 [溯源设置 (Provenance settings)](../../guides/projects/customization.md#provenance-settings)）能够准确指明对应的节点。当你自行调用 `ProjectFileDestination.from_situation()` 时，请传入 `producing_node` 以实现相同的效果：

```python
from griptape_nodes.retained_mode.file_metadata.provenance import ProducingNodeIdentity

dest = ProjectFileDestination.from_situation(
    filename="video.mp4",
    situation="save_node_output",
    producing_node=ProducingNodeIdentity(name=self.name, node_type=type(self).__name__),
)
```

如果不传该参数，溯源记录会根据当前正在运行的节点进行猜测，并注明该结果来自猜测。当多个节点同时运行时，这种猜测可能会指向错误的节点。

引擎本身不会记录任何溯源信息。应用程序可以通过 `EventManager.set_artifact_capture_hook` 安装一个产物捕获钩子 (artifact capture hook) 来添加该功能；相关协议记录在 `retained_mode/managers/artifact_capture.py` 中。如果未安装该钩子，保存操作携带的溯源信息会被忽略。

### 从线程或线程池中保存文件 (Saving from a Thread or Thread Pool) {: #saving-from-a-thread-or-thread-pool }

诸如 `{outputs}` 之类的宏会针对你节点所在的工作流进行解析。`File`、`FileDestination`、`Directory` 或 `FileSequence` 会记住构建它时所属的工作流，因此无论从哪个线程调用，它都会写入该工作流。无论你在何处调用 `ProjectFileParameter.build_file()` 及其他参数构建器（包括在 `threading.Thread` 或 `ThreadPoolExecutor` 任务内部），它们都会针对节点所属的工作流进行构建：

```python
with ThreadPoolExecutor() as pool:
    list(pool.map(lambda job: self._output_file.build_file().write_bytes(render(job)), jobs))
```

在普通线程或线程池中运行的代码并不知道自己归属于哪个工作流，因此在那里通过 `ProjectFileDestination.from_situation()` 或 `File(...)` 构建的句柄没有自带的工作流上下文。请在 `process()` 或 `aprocess()` 中构建好句柄后再传给线程，或者显式指定工作流：调用 `ProjectFileDestination.from_situation_in_workflow(self.workflow, ...)`，或者向 `File`、`FileDestination`、`Directory` 或 `FileSequence` 构造函数传入 `workflow=self.workflow`。

你在后台线程中自行发送的请求（例如 `ResolveMacroPathRequest` 或 `CreateStaticFileDownloadUrlFromPathRequest`）也是如此。它们在普通线程中不会指定工作流，因此 `{workflow_dir}` 会被省略，且默认项目的 `{outputs}` 会解析到工作区根目录下而非工作流专属文件夹下。请使用 `self.workflow.handle_request(...)` 发送这些请求，或者在节点上下文的副本中启动线程：

```python
threading.Thread(target=contextvars.copy_context().run, args=(work,)).start()
```

## 从 StaticFilesManager 迁移 (Migration from StaticFilesManager) {: #migration-from-staticfilesmanager }

### 旧模式（已弃用） (Old Pattern (Deprecated)) {: #old-pattern-deprecated }

```python
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes
import uuid


def old_save_video(video_bytes: bytes) -> VideoUrlArtifact:
    filename = f"{uuid.uuid4()}.mp4"
    url = GriptapeNodes.StaticFilesManager().save_static_file(video_bytes, filename)
    return VideoUrlArtifact(url)
```

### 新模式 (New Pattern) {: #new-pattern }

```python
from griptape_nodes.files.project_file import ProjectFileDestination


def new_save_video(video_bytes: bytes) -> VideoUrlArtifact:
    dest = ProjectFileDestination.from_situation(filename="video.mp4", situation="save_node_output")
    saved = dest.write_bytes(video_bytes)
    return VideoUrlArtifact(saved.location)
```

**迁移收益：**

- 不再需要手动生成 UUID
- 跨所有节点保持一致的文件组织结构
- 用户可通过项目模板自定义文件路径
- 更好的文件追踪与管理能力
- 自动处理文件名冲突

## 常见情境及其适用场景 (Common Situations and When to Use Them) {: #common-situations-and-when-to-use-them }

- **`save_node_output`**：节点生成文件（图像、视频、音频等）的主要情境
- **`copy_external_file`**：从外部来源导入/复制文件时使用
- **`download_url`**：从 URL 下载文件时使用
- **`save_preview`**：用于生成缩略图或预览图像
- **`save_static_file`**：用于在多次运行间保持不变的静态资源

有关默认情境、其宏模板以及冲突策略的完整表格，请参见 [情境指南](../../guides/projects/situations.md#default-situations)。

用户可以通过两种方式覆盖这些设置（路径、宏、冲突策略），而你的节点无需修改任何代码即可自动遵循：

- **项目级全局覆盖**：在 `griptape-nodes-project.yml` 中重新定义某个情境，会改变所有使用该情境的节点行为。请参见 [定制指南](../../guides/projects/customization.md)。
- **单节点级覆盖**：点击 `ProjectFileParameter` 上的齿轮按钮连接一个 `FileOutputSettings` 节点，仅针对该节点单独覆盖情境、宏与冲突策略。

## 最佳实践 (Best Practices) {: #best-practices }

1. **始终使用项目系统**保存文件——切勿使用硬编码路径
1. **选择合适的模式**：对于用户可配置的输出使用 `ProjectFileParameter`，对于工具函数使用 `ProjectFileDestination`
1. **使用语义化的情境**：选择最能准确描述你操作的情境
1. **让宏负责命名**：不要自行生成 UUID 或时间戳——交由情境的宏和冲突策略自动处理
1. **妥善处理临时文件**：中间处理过程请使用 Python 的 `tempfile`，仅通过项目系统保存最终结果
1. **清理临时文件**：在复制到项目系统后，务必及时清理临时文件

## 示例：完整的视频处理节点 (Example: Complete Video Processing Node) {: #example-complete-video-processing-node }

```python
import tempfile
from pathlib import Path
from typing import Any

from griptape.artifacts.video_url_artifact import VideoUrlArtifact
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import ControlNode, AsyncResult
from griptape_nodes.exe_types.param_components.project_file_parameter import ProjectFileParameter
from griptape_nodes.files.file import File


class ProcessVideo(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        self.add_parameter(
            Parameter(
                name="input_video",
                input_types=["VideoUrlArtifact"],
                type="VideoUrlArtifact",
                tooltip="Input video to process",
            )
        )

        self.add_parameter(
            Parameter(
                name="output_video",
                output_type="VideoUrlArtifact",
                tooltip="Processed video",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

        # Add project file parameter for output
        self._output_video_file = ProjectFileParameter(
            node=self,
            name="output_video_file",
            default_filename="processed_video.mp4",
            situation="save_node_output",
        )
        self._output_video_file.add_parameter()

    def process(self) -> AsyncResult:
        yield lambda: self._process()

    def _process(self) -> None:
        # Get input video
        input_artifact = self.get_parameter_value("input_video")
        input_bytes = File(input_artifact.value).read_bytes()

        # Process in temporary location
        with tempfile.NamedTemporaryFile(suffix=".mp4", delete=False) as temp_file:
            temp_path = Path(temp_file.name)

        try:
            # Write input to temp file
            temp_path.write_bytes(input_bytes)

            # ... perform processing on temp_path ...

            # Read processed result
            output_bytes = temp_path.read_bytes()

            # Save using project system
            dest = self._output_video_file.build_file()
            saved = dest.write_bytes(output_bytes)

            # Set output
            self.parameter_output_values["output_video"] = VideoUrlArtifact(saved.location)

        finally:
            # Clean up temporary file
            if temp_path.exists():
                temp_path.unlink()
```
