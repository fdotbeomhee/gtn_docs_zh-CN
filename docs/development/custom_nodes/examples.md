# 模式与示例 (Patterns and Examples) {: #patterns-and-examples }

本页汇集了一系列高级模式与参考资料：API 集成方法、来自生产环境节点的 UI/UX 模式、灵活的制品 (Artifact) 处理方式，以及导入、工具函数和类型的快速参考表。

## 高级主题 (Advanced Topics) {: #advanced-topics }

### REST API 与 SDK 集成对比 (REST API vs SDK Integration) {: #rest-api-vs-sdk-integration }

**问题**：Python SDK 在支持新功能方面往往滞后于 REST API。REST API 文档中提供的参数可能尚未在 SDK 库中暴露。

**何时直接使用 REST API**：

- SDK 缺少文档中已有的 API 功能（例如 Gemini 的 `image_config`）
- 需要立即访问新的 API 参数
- SDK 存在缺陷或限制
- 希望使用更轻量级的依赖项

**REST API 实现模式**：

```python
import base64
import requests
from google.oauth2 import service_account
from google.auth.transport.requests import Request

# Authentication
credentials = service_account.Credentials.from_service_account_file(
    service_account_file, scopes=["https://www.googleapis.com/auth/cloud-platform"]
)


def _get_access_token(self, credentials) -> str:
    """Get access token from credentials."""
    if not credentials.valid:
        credentials.refresh(Request())
    return credentials.token


# Build JSON payload matching REST API spec
payload = {
    "contents": {
        "role": "USER",
        "parts": [
            {"text": prompt},
            {"inline_data": {"mime_type": "image/jpeg", "data": base64.b64encode(image_bytes).decode("utf-8")}},
        ],
    },
    "generation_config": {
        "temperature": 1.0,
        "topP": 0.95,
        "candidateCount": 1,
        "response_modalities": ["TEXT", "IMAGE"],
        "image_config": {  # Feature not in SDK!
            "aspect_ratio": "16:9"
        },
    },
}

# Make authenticated request
access_token = self._get_access_token(credentials)
headers = {"Authorization": f"Bearer {access_token}", "Content-Type": "application/json"}

api_endpoint = f"https://{location}-aiplatform.googleapis.com/v1/projects/{project_id}/locations/{location}/publishers/google/models/{model}:generateContent"

response = requests.post(api_endpoint, headers=headers, json=payload, timeout=120)
response.raise_for_status()
response_data = response.json()

# Parse JSON response (handle both camelCase and snake_case)
candidates = response_data.get("candidates", [])
for cand in candidates:
    parts_list = cand.get("content", {}).get("parts", [])
    for part in parts_list:
        if "inlineData" in part or "inline_data" in part:
            inline_data = part.get("inlineData") or part.get("inline_data", {})
            mime = inline_data.get("mimeType") or inline_data.get("mime_type")
            data_b64 = inline_data.get("data", "")
            data_bytes = base64.b64decode(data_b64)
```

**关键注意事项**：

1. **依赖项**：使用 `google-auth` 替代完整的 SDK（`google-cloud-aiplatform`、`google-genai`）
1. **区域可用性**：部分模型仅在特定区域（例如 `us-central1`）可用，而在 `global` 中不可用
1. **模型名称**：注意预览版模型与稳定版模型之间的 `-preview` 后缀差异
1. **身份验证范围 (Scopes)**：针对 Vertex AI 使用 `https://www.googleapis.com/auth/cloud-platform`
1. **响应格式**：同时兼容处理 camelCase（API）和 snake_case（部分 SDK）字段名称
1. **Base64 编码**：REST API 要求二进制数据采用 base64 编码的字符串格式
1. **错误处理**：解析 JSON 错误响应以获取详细的错误消息

**权衡对比**：

- ✅ 立即访问所有 API 功能
- ✅ 更轻量级的依赖项
- ✅ 完全控制请求
- ❌ 更多的实现工作量
- ❌ 必须手动处理身份验证和令牌 (Token)
- ❌ 需要自行跟踪 API 变更

### 复杂类型管理系统 (Complex Type Management Systems) {: #complex-type-management-systems }

适用于需要在多个参数之间进行复杂类型协商的节点：

```python
class IfElse(BaseNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Sophisticated connection tracking for type management
        self._possibility_space: list[str] = []  # Types acceptable to output target
        self._locked_type: str | None = None  # Specific type locked by input
        self._connected_inputs: set[str] = set()  # Track input connections
        self._output_connected: bool = False  # Track output connections

    def _update_parameter_types(self) -> None:
        """Update all parameter types based on current state."""
        if self._locked_type:
            # Locked to specific type - everything uses that type
            self.output_if_true.input_types = [self._locked_type]
            self.output_if_false.input_types = [self._locked_type]
            self.output.output_type = self._locked_type
        elif self._possibility_space:
            # Flexible within possibility space
            self.output_if_true.input_types = self._possibility_space.copy()
            self.output_if_false.input_types = self._possibility_space.copy()
            self.output.output_type = ParameterTypeBuiltin.ALL.value
        else:
            # Default state - accept any type
            self.output_if_true.input_types = ["any"]
            self.output_if_false.input_types = ["any"]
            self.output.output_type = ParameterTypeBuiltin.ALL.value
```

**最佳实践**：对于在多个输入和输出之间路由数据的节点，请使用复杂的类型管理系统。

### 智能体节点 (Agentic Nodes) {: #agentic-nodes }

继承自 ControlNode 以进行智能体 (Agent) 管理：

```python
from griptape.structures import Agent
from griptape_nodes.exe_types.node_types import ControlNode


class MyAgentNode(ControlNode):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.add_parameter(Parameter(name="agent_in", input_types=["Agent"], type="Agent"))
        self.add_parameter(Parameter(name="agent_out", output_type="Agent"))

    def process(self) -> None:
        agent_state = self.get_parameter_value("agent_in")
        agent = Agent.from_dict(agent_state) if agent_state else Agent()
        # Process with agent
        self.parameter_output_values["agent_out"] = agent.to_dict()
```

### 节点族的抽象基类 (Abstract Base Classes for Node Families) {: #abstract-base-classes-for-node-families }

为相关节点创建抽象基类以共享通用功能：

```python
from abc import abstractmethod
from typing import Any

from griptape_nodes.exe_types.base_iterative_nodes import BaseIterativeStartNode


class BaseCustomIterativeStartNode(BaseIterativeStartNode):
    """Base class for a family of custom iterative start nodes."""

    @abstractmethod
    def _get_compatible_end_classes(self) -> set[type]:
        """Return the set of End node classes that this Start node can connect to."""

    @abstractmethod
    def _get_parameter_group_name(self) -> str:
        """Return the name for the parameter group containing iteration data."""

    @abstractmethod
    def _get_exec_out_display_name(self) -> str:
        """Return the display name for the exec_out parameter."""

    @abstractmethod
    def _get_exec_out_tooltip(self) -> str:
        """Return the tooltip for the exec_out parameter."""

    @abstractmethod
    def _get_iteration_items(self) -> list[Any]:
        """Get the list of items to iterate over."""

    @abstractmethod
    def is_loop_finished(self) -> bool:
        """Return True if the loop has completed all iterations."""
```

**最佳实践**：使用抽象基类在节点族之间共享通用逻辑，同时强制子类实现特定方法。

### 缓存 (Caching) {: #caching }

使用 ClassVar 共享资源：

```python
from typing import ClassVar, Any


class CachedModelNode(DataNode):
    _cache: ClassVar[dict[str, Any]] = {}

    def get_model(self, model_id: str) -> Any:
        if model_id not in self._cache:
            self._cache[model_id] = load_model(model_id)
        return self._cache[model_id]
```

### Hub 集成（例如 HuggingFace）(Hub Integration) {: #hub-integration-eg-huggingface }

```python
# Gated model detection
is_gated = getattr(model, "gated", False)
model_dict["gated"] = is_gated

# Status updates for gated models
if getattr(model_info, "gated", False):
    self.publish_update_to_parameter("status", "🔒 GATED MODEL - May require approval")
```

### 用于外部链接和状态更新的 ParameterMessage (ParameterMessage for External Links and Status Updates) {: #parametermessage-for-external-links-and-status-updates }

```python
from griptape_nodes.exe_types.core_types import ParameterMessage

# External link example
ParameterMessage(
    name="model_card_link",
    title="Model Card",
    variant="info",
    value="View model documentation",
    button_link=f"https://huggingface.co/{model_id}",
    button_text="View on HuggingFace",
)


# Dynamic status message example
class MyIterativeNode(BaseIterativeStartNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Status message parameter for real-time updates
        self.status_message = ParameterMessage(
            name="status_message",
            variant="info",
            value="",
        )
        self.add_node_element(self.status_message)

    def _update_status_message(self, status_type: str = "normal") -> None:
        """Update status message based on current state."""
        if self._total_iterations == 0:
            status = "Completed 0 (of 0)"
        elif status_type == "break":
            status = f"Stopped at {self._current_iteration_count} (of {self._total_iterations}) - Break"
        elif self.is_loop_finished():
            status = f"Completed {self._total_iterations} (of {self._total_iterations})"
        else:
            status = f"Processing {self._current_iteration_count} (of {self._total_iterations})"

        self.status_message.value = status
```

**最佳实践**：使用 ParameterMessage 处理静态外部链接、动态状态更新以及弃用通知。有关弃用通知模式（隐藏消息 + `before_value_set` 自动迁移）的完整演练，请参阅[已弃用模型迁移与用户通知](execution_and_lifecycle.md#deprecated-model-migration-and-user-notification)。

## 现代 UI/UX 模式 (Modern UI/UX Patterns) {: #modern-uiux-patterns }

### UI 选项 (UI Options) {: #ui-options }

受支持的 `ui_options` 键、每种参数类型渲染的控件以及管理它们的特征 (Trait) 均在[参数 UI 参考](parameter_ui_reference.md)中进行了权威记录。未在该文档中列出的键属于编辑器内部属性，可能会在不另行通知的情况下发生变更。

#### 隐藏参数最佳实践 (Hidden Parameters Best Practice) {: #hidden-parameters-best-practice }

使用 `"hide": True` 从界面 (UI) 中隐藏参数（适用于高级/专家设置）：

```python
num_images_param = Parameter(
    name="num_images",
    input_types=["int"],
    type="int",
    default_value=1,
    tooltip="Number of images to generate (1-9)",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={
        "display_name": "Number of Images",
        "hide": True,
    },
)
num_images_param.add_trait(Slider(min_val=1, max_val=9))
self.add_parameter(num_images_param)
```

在少数较旧的节点中还存在遗留的 `"hidden": True` 键；请优先使用 `"hide": True`。

**隐藏参数的常见使用场景：**

- 高级/专家配置选项
- 内部控制信号
- 调试参数
- 可选的高级功能
- 仅应通过编程方式设置的参数

### 成功/失败节点模式 (Success/Failure Node Pattern) {: #successfailure-node-pattern }

对于可能成功或失败的节点，请继承自 SuccessFailureNode：

```python
from griptape_nodes.exe_types.node_types import SuccessFailureNode


class LoadImage(SuccessFailureNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Add status parameters using the helper method
        self._create_status_parameters(
            result_details_tooltip="Details about the image loading operation result",
            result_details_placeholder="Details on the load attempt will be presented here.",
        )

    def process(self) -> None:
        # Reset execution state at start
        self._clear_execution_status()

        # Clear output values to prevent stale data on errors
        self.parameter_output_values["image"] = None

        try:
            # Processing logic here
            result = load_image()
            self.parameter_output_values["image"] = result

            # Success case
            success_details = f"Image loaded successfully from {source}"
            self._set_status_results(was_successful=True, result_details=f"SUCCESS: {success_details}")

        except Exception as e:
            error_details = f"Failed to load image: {e}"
            self._set_status_results(was_successful=False, result_details=f"FAILURE: {error_details}")
            self._handle_failure_exception(e)
```

**最佳实践**：对于可能失败且需要向用户报告状态的操作，请使用 SuccessFailureNode。

### 参数初始化 (Parameter Initialization) {: #parameter-initialization }

在创建节点时初始化参数可见性：

```python
def _initialize_parameter_visibility(self) -> None:
    """Initialize parameter visibility based on default values."""
    default_model = self.get_parameter_value("model") or "default"
    if default_model == "text-only":
        self.hide_parameter_by_name("image_input")
    else:
        self.show_parameter_by_name("image_input")
```

### 制品路径绑定模式 (Artifact Path Tethering Pattern) {: #artifact-path-tethering-pattern }

对于处理文件的节点，使用制品绑定 (Artifact Tethering) 模式使路径参数和制品参数保持同步：

```python
from griptape_nodes_library.utils.artifact_path_tethering import (
    ArtifactPathTethering,
    ArtifactTetheringConfig,
)


class LoadImage(SuccessFailureNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Configuration for artifact tethering
        self._tethering_config = ArtifactTetheringConfig(
            dict_to_artifact_func=dict_to_image_url_artifact,
            extract_url_func=self._extract_url_from_image_value,
            supported_extensions=self.SUPPORTED_EXTENSIONS,
            default_extension="png",
            url_content_type_prefix="image/",
        )

        # Create artifact parameter
        self.image_parameter = Parameter(
            name="image",
            input_types=["ImageUrlArtifact", "ImageArtifact", "str"],
            type="ImageUrlArtifact",
            output_type="ImageUrlArtifact",
            ui_options={"clickable_file_browser": True},
        )

        # Create path parameter using tethering utility
        self.path_parameter = ArtifactPathTethering.create_path_parameter(
            name="path",
            config=self._tethering_config,
            display_name="File Path or URL",
        )

        # Tethering helper keeps parameters in sync
        self._tethering = ArtifactPathTethering(
            node=self,
            artifact_parameter=self.image_parameter,
            path_parameter=self.path_parameter,
            config=self._tethering_config,
        )

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        # Delegate tethering logic to helper
        self._tethering.on_after_value_set(parameter, value)
        return super().after_value_set(parameter, value)
```

**最佳实践**：使用制品绑定实现无缝的文件/URL 参数同步。

## 双模式 UI 模式（简单 + 自定义）(Two-Mode UI Pattern (Simple + Custom)) {: #two-mode-ui-pattern-simple-custom }

**使用场景**：创建对新手友好的节点，同时为高级用户提供精细控制功能。

**示例**：音乐/视频生成 API 通常具有“简单描述”模式和“详细控制”模式。

### 实现模式 (Implementation Pattern) {: #implementation-pattern }

```python
class GenerativeNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Mode selector
        mode_param = Parameter(
            name="custom_mode",
            input_types=["bool"],
            type="bool",
            default_value=False,
            tooltip="Custom Mode: Full control. Simple Mode: Auto-generate from prompt.",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"display_name": "Custom Mode"},
        )
        self.add_parameter(mode_param)

        # Prompt (meaning changes by mode)
        prompt_param = Parameter(
            name="prompt",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip=[
                {"type": "text", "text": "Custom Mode: Exact lyrics/script"},
                {"type": "text", "text": "Simple Mode: General description"},
            ],
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"multiline": True, "display_name": "Prompt"},
        )
        self.add_parameter(prompt_param)

        # Advanced parameters (custom mode only)
        style_param = Parameter(
            name="style",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip="Style/genre (Custom Mode only)",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"hide": True},  # Hidden by default
        )
        self.add_parameter(style_param)

        title_param = Parameter(
            name="title",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip="Title (Custom Mode only)",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"hide": True},  # Hidden by default
        )
        self.add_parameter(title_param)

        # Initialize visibility
        self._initialize_parameter_visibility()

    def _initialize_parameter_visibility(self) -> None:
        """Initialize parameter visibility based on default mode."""
        custom_mode = self.get_parameter_value("custom_mode") or False
        if custom_mode:
            self.show_parameter_by_name("style")
            self.show_parameter_by_name("title")
        else:
            self.hide_parameter_by_name("style")
            self.hide_parameter_by_name("title")

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        """Update UI based on mode selection."""
        if parameter.name == "custom_mode":
            if value:
                self.show_parameter_by_name("style")
                self.show_parameter_by_name("title")
            else:
                self.hide_parameter_by_name("style")
                self.hide_parameter_by_name("title")

        return super().after_value_set(parameter, value)

    def validate_before_node_run(self) -> list[Exception] | None:
        """Validate based on selected mode."""
        exceptions = []
        custom_mode = self.get_parameter_value("custom_mode")

        if custom_mode:
            # Custom mode requires style and title
            style = self.get_parameter_value("style") or ""
            title = self.get_parameter_value("title") or ""

            if not style.strip():
                exceptions.append(ValueError("Style required in Custom Mode"))
            if not title.strip():
                exceptions.append(ValueError("Title required in Custom Mode"))
        else:
            # Simple mode just needs prompt
            prompt = self.get_parameter_value("prompt") or ""
            if not prompt.strip():
                exceptions.append(ValueError("Prompt required in Simple Mode"))

        return exceptions if exceptions else None
```

**面向首次使用用户的最佳实践**：默认使用简单模式，并在文档中给出推荐说明：

```markdown
### Getting Started

#### Simple Mode (Recommended for First-Time Users)

1. Leave "Custom Mode" unchecked
2. Enter a description: "A calm piano melody"
3. Run!

#### Custom Mode (Advanced)

1. Check "Custom Mode"
2. Fill in style, title, and detailed prompt
3. Fine-tune advanced parameters
```

## 音乐/音频生成 API 模式 (Music/Audio Generation API Patterns) {: #musicaudio-generation-api-patterns }

### 按模型划分的字符数限制 (Character Limits by Model) {: #character-limits-by-model }

许多生成类 API 都具有特定于模型的字符数限制。请将这些限制存储为类常量：

```python
class MusicGenerationNode(DataNode):
    # Prompt length limits by model
    PROMPT_LIMITS_CUSTOM = {
        "V3_5": 3000,
        "V4": 3000,
        "V4_5": 5000,
        "V5": 5000,
    }
    PROMPT_LIMIT_SIMPLE = 500

    # Style length limits by model
    STYLE_LIMITS = {
        "V3_5": 200,
        "V4": 200,
        "V4_5": 1000,
        "V5": 1000,
    }

    TITLE_LIMIT = 80

    def validate_before_node_run(self) -> list[Exception] | None:
        """Validate with model-specific limits."""
        exceptions = []
        model = self.get_parameter_value("model")
        custom_mode = self.get_parameter_value("custom_mode")

        if custom_mode:
            prompt = self.get_parameter_value("prompt") or ""
            prompt_limit = self.PROMPT_LIMITS_CUSTOM.get(model, 3000)
            if len(prompt) > prompt_limit:
                exceptions.append(
                    ValueError(
                        f"Prompt exceeds {prompt_limit} character limit for {model} (current: {len(prompt)} characters)"
                    )
                )

            style = self.get_parameter_value("style") or ""
            style_limit = self.STYLE_LIMITS.get(model, 200)
            if len(style) > style_limit:
                exceptions.append(
                    ValueError(
                        f"Style exceeds {style_limit} character limit for {model} (current: {len(style)} characters)"
                    )
                )

        return exceptions if exceptions else None
```

### 带详细工具提示的模型选择 (Model Selection with Detailed Tooltips) {: #model-selection-with-detailed-tooltips }

使用字典列表格式的工具提示 (Tooltip) 进行模型对比说明：

```python
model_param = Parameter(
    name="model",
    input_types=["str"],
    type="str",
    default_value="V5",
    tooltip=[
        {"type": "text", "text": "Model version for generation:"},
        {"type": "text", "text": "• V5: Superior quality, fastest (4 min max)"},
        {"type": "text", "text": "• V4_5PLUS: Richest sound, up to 8 min"},
        {"type": "text", "text": "• V4_5: Superior blending, up to 8 min"},
        {"type": "text", "text": "• V4: Best quality, refined structure (4 min)"},
        {"type": "text", "text": "• V3_5: Creative diversity (4 min)"},
    ],
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
)
model_param.add_trait(Options(choices=["V5", "V4_5PLUS", "V4_5", "V4", "V3_5"]))
```

### 双音轨输出模式 (Dual Track Output Pattern) {: #dual-track-output-pattern }

适用于生成多个变体的 API：

```python
# Output parameter for multiple tracks
music_urls_param = Parameter(
    name="music_urls",
    output_type="list[str]",
    type="list[str]",
    tooltip="Download URLs for generated tracks (2 variations)",
    allowed_modes={ParameterMode.OUTPUT},
    settable=False,
    ui_options={"is_full_width": True, "display_name": "Music URLs"},
)
self.add_parameter(music_urls_param)


def process(self) -> None:
    # ... generation logic ...
    urls = self._extract_music_urls(response_data)
    self.parameter_output_values["music_urls"] = urls

    # Build detailed result
    result_lines = [
        f"✓ Generated {len(urls)} track variation(s)",
        "",
        "Music URLs:",
    ]
    for i, url in enumerate(urls, 1):
        result_lines.append(f"{i}. {url}")

    self.parameter_output_values["result_details"] = "\n".join(result_lines)
```

### 长时间操作期间的状态更新 (Status Updates During Long Operations) {: #status-updates-during-long-operations }

在轮询期间实时更新状态参数：

```python
def _poll_for_completion(self, task_id: str, api_key: str) -> dict[str, Any]:
    """Poll API with real-time status updates."""
    for attempt in range(self.MAX_POLLING_ATTEMPTS):
        time.sleep(self.POLLING_INTERVAL)

        # Update status parameter with progress
        status_msg = f"Generating... ({attempt + 1}/{self.MAX_POLLING_ATTEMPTS})"
        self.publish_update_to_parameter("status", status_msg)

        response = requests.get(query_url, headers=headers, params={"ids": task_id})
        # ... check completion ...
```

**最佳实践**：对于耗时超过 10 秒的操作，请始终提供进度反馈。

报告进度时，请使用 `publish_update_to_parameter` 而非 `set_parameter_value`。在具有输出的任何参数上，这两个方法都会将该值记录为节点生成的结果，但只有 `publish_update_to_parameter` 会在值产生时立即将其推送到编辑器，从而让状态在运行中途实时可见。

## 灵活的制品处理 (Flexible Artifact Processing) {: #flexible-artifact-processing }

以下模式用于处理从旧工作流或上游节点传入时仍可能为 `ImageArtifact` 的值——它们属于运行时输入处理方式，而非声明新参数的模板。新参数应声明为 `ImageUrlArtifact`（请参阅[参数载荷大小](error_handling.md#parameter-payload-size)）。

### 制品的鸭子类型 (Duck Typing for Artifacts) {: #duck-typing-for-artifacts }

优雅地处理多种制品格式：

```python
def _extract_image_value(self, image_input: Any) -> str | None:
    """Extract string value from various image input types."""
    if isinstance(image_input, str):
        return image_input

    try:
        # ImageUrlArtifact: .value holds URL string
        if hasattr(image_input, "value"):
            value = getattr(image_input, "value", None)
            if isinstance(value, str):
                return value

        # ImageArtifact: .base64 holds raw or data-URI
        if hasattr(image_input, "base64"):
            b64 = getattr(image_input, "base64", None)
            if isinstance(b64, str) and b64:
                return b64
    except Exception as e:
        self._log(f"Failed to extract image value: {e}")

    return None
```

### 面向外部 API 的图像格式转换 (Image Format Conversion for External APIs) {: #image-format-conversion-for-external-apis }

**问题**：外部 API 通常有严格的格式要求（例如仅支持 JPEG、PNG、WebP），但相机可能会将 3D/连拍照片保存为 MPO (Multi Picture Object) 等不受支持的格式。

**解决方案**：自动检测并转换不受支持的格式：

```python
# Import at top of file
from PIL import Image
from io import BytesIO


def _get_image_data(self, image_artifact: ImageArtifact | ImageUrlArtifact) -> str:
    """Convert image to API-compatible format."""
    # ... extract image_bytes ...

    try:
        img = Image.open(BytesIO(image_bytes))

        # Convert unsupported formats (MPO, TIFF, BMP, etc.) to JPEG
        if img.format not in ["JPEG", "PNG", "WEBP"]:
            self._log(f"Converting {img.format} to JPEG for API compatibility")
            # Convert to RGB if needed (for formats like MPO)
            if img.mode not in ["RGB", "L"]:
                img = img.convert("RGB")
            # Save as JPEG to bytes
            output = BytesIO()
            img.save(output, format="JPEG", quality=95)
            image_bytes = output.getvalue()
            mime_type = "image/jpeg"
        else:
            format_to_mime = {"JPEG": "image/jpeg", "PNG": "image/png", "WEBP": "image/webp"}
            mime_type = format_to_mime.get(img.format, "image/jpeg")
    except Exception as e:
        self._log(f"Could not detect image format: {e}")
        mime_type = "image/jpeg"

    # Encode as base64 data URI
    base64_data = base64.b64encode(image_bytes).decode("utf-8")
    return f"data:{mime_type};base64,{base64_data}"
```

**关键要点**：

- 在所有图像输入点（ImageArtifact、ImageUrlArtifact、localhost URL）应用转换
- 使用高质量 (95%) 以保留图像保真度
- 处理色彩模式转换（MPO 通常使用非 RGB 模式）
- 记录转换日志以便调试
- 如果格式检测失败，优雅地回退到 JPEG

### 工具函数模式 (Utility Function Patterns) {: #utility-function-patterns }

为常见操作创建可复用的工具函数：

```python
# Connection checking utilities.
#
# These ask through a request rather than reaching for GriptapeNodes.FlowManager(). The manager
# accessor is refused while a node executes in a worker, where connections belong to the
# orchestrator; the request is answered by whichever process owns them.
def _connections_for(node_name: str) -> ListConnectionsForNodeResultSuccess | None:
    from griptape_nodes.retained_mode.events.connection_events import (
        ListConnectionsForNodeRequest,
        ListConnectionsForNodeResultSuccess,
    )
    from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

    result = GriptapeNodes.handle_request(ListConnectionsForNodeRequest(node_name=node_name))
    if isinstance(result, ListConnectionsForNodeResultSuccess):
        return result
    return None


def _outgoing_connection_exists(source_node: str, source_param: str) -> bool:
    """Check if a source node/parameter has any outgoing connections."""
    connections = _connections_for(source_node)
    if connections is None:
        return False

    return any(c.source_parameter_name == source_param for c in connections.outgoing_connections)


def _incoming_connection_exists(target_node: str, target_param: str) -> bool:
    """Check if a target node/parameter has any incoming connections."""
    connections = _connections_for(target_node)
    if connections is None:
        return False

    return any(c.target_parameter_name == target_param for c in connections.incoming_connections)
```

**最佳实践**：为连接检查、验证和数据处理等常见操作创建工具函数。

### 灵活的图像处理 (Flexible Image Processing) {: #flexible-image-processing }

```python
def _image_to_bytes(self, image_artifact) -> bytes:
    """Convert various image artifact types to bytes."""
    if not image_artifact:
        raise ValueError("No input image provided")

    try:
        # Handle dictionary format (serialized artifacts)
        if isinstance(image_artifact, dict):
            image_url_artifact = self._dict_to_image_url_artifact(image_artifact)
            image_bytes = image_url_artifact.to_bytes()
        # Handle artifact objects directly
        elif isinstance(image_artifact, (ImageArtifact, ImageUrlArtifact)):
            image_bytes = image_artifact.to_bytes()
        else:
            # Try generic to_bytes method
            image_bytes = image_artifact.to_bytes()

        # Verify we have valid image data
        if not image_bytes or len(image_bytes) < 100:
            raise ValueError("Image data is empty or too small")

        return image_bytes

    except Exception as e:
        raise ValueError(f"Failed to extract image data: {str(e)}")
```

## 附录 (Appendix) {: #appendix }

### 导入 (Imports) {: #imports }

```python
# Core imports
from griptape_nodes.exe_types.core_types import (
    Parameter,
    ParameterList,
    ParameterMode,
    ParameterTypeBuiltin,
    ParameterGroup,
    ParameterMessage,
    ControlParameterInput,
    ControlParameterOutput,
)
from griptape_nodes.exe_types.node_types import DataNode, ControlNode, BaseNode, SuccessFailureNode, StartNode, EndNode
from griptape_nodes.exe_types.base_iterative_nodes import BaseIterativeStartNode, BaseIterativeEndNode
from griptape_nodes.traits.options import Options
from griptape_nodes.traits.slider import Slider
from griptape_nodes.traits.color_picker import ColorPicker
from griptape_nodes.traits.file_system_picker import FileSystemPicker

# Artifacts
from griptape.artifacts import ImageArtifact, ImageUrlArtifact, TextArtifact

# Utilities
from griptape_nodes_library.utils.artifact_path_tethering import ArtifactPathTethering, ArtifactTetheringConfig
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)
from griptape_nodes_library.utils.file_utils import generate_filename
```

### 工具函数参考 (Utility Function Reference) {: #utility-function-reference }

#### 图像工具 (Image Utilities) (`griptape_nodes_library.utils.image_utils`) {: #image-utilities-griptape_nodes_libraryutilsimage_utils }

| 函数                                                | 用途                                               | 返回值             |
| --------------------------------------------------- | -------------------------------------------------- | ------------------ |
| `dict_to_image_url_artifact(d)`                     | 将字典表示转换为 ImageUrlArtifact                  | `ImageUrlArtifact` |
| `load_pil_from_url(url)`                            | 从 URL 加载 PIL Image（支持处理 localhost）        | `PIL.Image.Image`  |
| `save_pil_image_with_named_filename(img, filename)` | 使用项目系统保存 PIL Image（见下方说明）           | `ImageUrlArtifact` |

**使用示例：**

```python
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)

# Convert parameter value to artifact
value = self.get_parameter_value("image")
if isinstance(value, dict):
    artifact = dict_to_image_url_artifact(value)
else:
    artifact = value

# Load as PIL for processing
pil_image = load_pil_from_url(artifact.value)

# Process image...
processed = pil_image.filter(...)

# Save and get output artifact
output_artifact = save_pil_image_with_named_filename(processed, "result.png")
self.parameter_output_values["output"] = output_artifact
```

#### 文件工具 (File Utilities) (`griptape_nodes_library.utils.file_utils`) {: #file-utilities-griptape_nodes_libraryutilsfile_utils }

| 函数                                        | 用途               | 返回值 |
| ------------------------------------------- | ------------------ | ------ |
| `generate_filename(node_name, suffix, ext)` | 创建一致的文件名   | `str`  |

**使用示例：**

```python
from griptape_nodes_library.utils.file_utils import generate_filename

# Generate filename like "ColorMatch_processed_abc123.png"
filename = generate_filename(self.name, suffix="processed", ext="png")
```

#### 项目系统 (Project System) (`griptape_nodes.files.project_file`) {: #project-system-griptape_nodesfilesproject_file }

| 类/函数                                   | 用途                               | 返回值                   |
| ----------------------------------------- | ---------------------------------- | ------------------------ |
| `ProjectFileDestination.from_situation()` | 使用命名场景 (Situation) 创建文件目标 | `ProjectFileDestination` |
| `ProjectFileParameter`                    | 用于可配置文件输出的参数组件       | -                        |

**使用示例：**

```python
from griptape_nodes.files.project_file import ProjectFileDestination

# Save file using project system
dest = ProjectFileDestination.from_situation(filename="output.mp4", situation="save_node_output")
saved = dest.write_bytes(file_bytes)
artifact = VideoUrlArtifact(saved.location)
```

**注意：** 工具函数 `save_pil_image_with_named_filename()` 及类似辅助函数在内部使用项目系统。对于新代码，建议直接使用 `ProjectFileParameter` 或 `ProjectFileDestination` 以完全控制文件处理。有关完整文档，请参阅[使用项目系统](project_system.md)。

### 高级参数类型 (Advanced Parameter Types) {: #advanced-parameter-types }

- **ControlParameterInput/Output**：用于执行流控制
- **ParameterGroup**：用于通过可折叠界面组织相关参数
- **ParameterMessage**：用于状态更新和外部链接
- **ParameterList**：用于接收多个相同类型的输入

### 枚举 (Enumerations) {: #enumerations }

- **NodeResolutionState**：UNRESOLVED、RESOLVING、RESOLVED
- **ParameterMode**：INPUT、OUTPUT、PROPERTY
- **ParameterTypeBuiltin**：STR("str")、BOOL("bool")、INT("int")、FLOAT("float")、ANY("any")、NONE("none")、CONTROL_TYPE("parametercontroltype")、ALL("all")

### 高级节点类型 (Advanced Node Types) {: #advanced-node-types }

- **BaseNode**：用于自定义实现的最基础节点类型
- **DataNode**：用于不带执行流的数据处理
- **ControlNode**：用于管理执行流的节点
- **SuccessFailureNode**：用于可能成功或失败的操作
- **BaseIterativeStartNode/BaseIterativeEndNode**：用于迭代操作
- **AsyncResult**：用于将阻塞工作让出给后台线程的生成器类型（对于真正的异步工作，建议重写 `async def aprocess()`）

### 自定义制品 (Custom Artifacts) {: #custom-artifacts }

继承自 BaseArtifact 并按需重写方法：

```python
from griptape.artifacts import BaseArtifact


class CustomArtifact(BaseArtifact):
    def __init__(self, value: Any, **kwargs):
        super().__init__(value, **kwargs)

    def to_text(self) -> str:
        return str(self.value)
```

### 高级生命周期方法 (Advanced Lifecycle Methods) {: #advanced-lifecycle-methods }

#### 焦点控制 (Spotlight Control) {: #spotlight-control }

用于条件依赖解析：

```python
def initialize_spotlight(self) -> None:
    """Custom spotlight initialization - only include evaluate parameter initially."""
    evaluate_param = self.get_parameter_by_name("evaluate")
    if evaluate_param and ParameterMode.INPUT in evaluate_param.get_mode():
        self.current_spotlight_parameter = evaluate_param


def advance_parameter(self) -> bool:
    """Custom parameter advancement with conditional dependency resolution."""
    if self.current_spotlight_parameter is None:
        return False

    # Special handling for conditional parameters
    if self.current_spotlight_parameter is self.evaluate:
        try:
            evaluation_result = self.check_evaluation()
            next_param = self.output_if_true if evaluation_result else self.output_if_false

            if ParameterMode.INPUT in next_param.get_mode():
                self.current_spotlight_parameter.next = next_param
                next_param.prev = self.current_spotlight_parameter
                self.current_spotlight_parameter = next_param
                return True
        except Exception:
            self.current_spotlight_parameter = None
            return False

    return super().advance_parameter()
```

#### 控制流管理 (Control Flow Management) {: #control-flow-management }

```python
def get_next_control_output(self) -> Parameter | None:
    """Return the appropriate control output based on evaluation."""
    if "evaluate" not in self.parameter_output_values:
        self.stop_flow = True
        return None

    if self.parameter_output_values["evaluate"]:
        return self.get_parameter_by_name("Then")
    return self.get_parameter_by_name("Else")
```
