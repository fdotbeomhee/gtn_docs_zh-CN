# 执行与生命周期 (Execution and Lifecycle) {: #execution-and-lifecycle }

本页介绍节点为参与工作流生命周期而可以重写的回调函数，以及处理长时间运行的异步任务（例如带有轮询的外部 API 集成）的设计模式。

## 生命周期回调 (Lifecycle Callbacks) {: #lifecycle-callbacks }

所有回调均可重写：

- **allow_incoming_connection**、**allow_outgoing_connection**：返回 `bool` 以进行连接验证
- **after_incoming_connection**、**after_outgoing_connection**：处理连接建立后的逻辑
- **after_incoming_connection_removed**、**after_outgoing_connection_removed**：处理断开连接逻辑
- **before_value_set**：在设置值之前返回修改后的值
- **after_value_set**：响应参数值更改
- **validate_before_workflow_run**、**validate_before_node_run**：返回 `list[Exception]|None`。
    `validate_before_workflow_run` 在任何连接传递值之前运行，因此已连接的输入在该阶段可能仍保持其默认值。在将某个参数报告为缺失之前，请先检查该参数是否已连接；`validate_empty_parameter(..., skip_if_connected=True)` 会执行此检查。`validate_before_node_run` 则在节点的输入到达之后运行。
- **on_griptape_event**：处理工作流事件
- **initialize_spotlight**：设置 Spotlight 功能
- **get_next_control_output**：返回 `Parameter|None` 以控制执行流向

### 辅助方法 (Helper Methods) {: #helper-methods }

- `hide_parameter_by_name()`、`show_parameter_by_name()`
- `append_value_to_parameter()`
- `publish_update_to_parameter()`
- `show_message_by_name()`、`hide_message_by_name()`、`get_message_by_name_or_element_id()`

## 异步 API 集成 (Asynchronous API Integration) {: #asynchronous-api-integration }

节点有两种方式可以在不阻塞引擎的情况下执行长时间运行的任务：

1. **重写 `async def aprocess()`（推荐）。** 引擎会在其事件循环中直接 `await` 该方法，因此真正的异步集成（异步 HTTP 客户端、`await asyncio.sleep()` 轮询）能够与引擎的其余部分并发运行。
1. **重写 `process()` 并 `yield` 可调用对象 (`AsyncResult`)。** 每个 `yield` 出的可调用对象都会**在后台线程上同步**执行——引擎保持响应，但任务本身仍然是阻塞式的顺序代码。

如果你正在编写新的集成，请优先选择 `aprocess()` 和异步 I/O。当你的集成构建在不想重写的同步库（如 `requests`、阻塞式 SDK）之上时，再使用 `yield` 模式。

### 使用 `aprocess()` 进行异步处理（推荐） (Async Processing with `aprocess()` (Preferred)) {: #async-processing-with-aprocess-preferred }

```python
import asyncio

import httpx
from griptape_nodes.exe_types.node_types import ControlNode

POLLING_INTERVAL = 10  # seconds (use API-recommended value)
MAX_POLLING_ATTEMPTS = 60  # 10 minutes max


class MyAsyncNode(ControlNode):
    async def aprocess(self) -> None:
        """Process the request asynchronously."""
        try:
            # Set safe defaults
            self._set_safe_defaults()

            # Validate API key
            api_key = self._validate_api_key()

            async with httpx.AsyncClient(timeout=60) as client:
                # Submit task
                task_id = await self._submit_task(client, api_key)

                # Poll for completion
                result = await self._poll_for_completion(client, task_id, api_key)

            # Process result
            self.parameter_output_values["output"] = result

        except Exception as e:
            self._set_safe_defaults()
            self._log(f"Processing failed: {e}")
            raise

    async def _submit_task(self, client: httpx.AsyncClient, api_key: str) -> str:
        response = await client.post(
            "https://api.example.com/v1/tasks",
            json=self._build_payload(),
            headers={"Authorization": f"Bearer {api_key}"},
        )
        response.raise_for_status()
        return response.json()["task_id"]

    async def _poll_for_completion(self, client: httpx.AsyncClient, task_id: str, api_key: str) -> str:
        for attempt in range(MAX_POLLING_ATTEMPTS):
            await asyncio.sleep(POLLING_INTERVAL)  # never time.sleep() in aprocess

            response = await client.get(
                "https://api.example.com/v1/query/task",
                params={"task_id": task_id},
                headers={"Authorization": f"Bearer {api_key}"},
            )
            response.raise_for_status()
            status_data = response.json()

            if status_data["status"] == "Success":
                return status_data["result"]
            if status_data["status"] == "Fail":
                error_msg = status_data.get("error_message", "Unknown error")
                raise RuntimeError(f"Task failed: {error_msg}")
            # Continue polling for "Processing", "Pending", etc.

        raise RuntimeError(f"Task did not complete within {MAX_POLLING_ATTEMPTS * POLLING_INTERVAL} seconds")
```

**关键要点：**

- 重写 `async def aprocess()` 而不是 `process()`——引擎会直接 `await` 它
- 全程使用异步 I/O：使用 `httpx.AsyncClient` 发送请求，使用 `await asyncio.sleep()` 进行轮询延迟
- 在 `aprocess()` 内部进行阻塞调用（`requests`、`time.sleep()`）会阻塞引擎的事件循环——如果必须调用阻塞函数，请使用 `await asyncio.to_thread(blocking_fn)` 将其包装起来
- 基类默认的 `aprocess()` 包装了 `process()`，因此节点只需重写两者之一即可

### 在后台线程上执行阻塞工作 (`process()` + `yield`) (Blocking Work on a Background Thread (`process()` + `yield`)) {: #blocking-work-on-a-background-thread-process-yield }

对于基于同步库构建的集成，请重写 `process()` 并 `yield` 一个可调用对象。引擎会在后台线程上同步运行每个 `yield` 出的可调用对象，并用其返回值恢复生成器——引擎保持响应，但这**并不会**使工作本身变成异步的：

```python
from griptape_nodes.exe_types.node_types import ControlNode, AsyncResult


class MyBlockingNode(ControlNode):
    def process(self) -> AsyncResult | None:
        """Yield the blocking work to a background thread."""
        yield lambda: self._process()

    def _process(self) -> None:
        """Main processing method (runs synchronously on a background thread)."""
        try:
            # Set safe defaults
            self._set_safe_defaults()

            # Validate API key
            api_key = self._validate_api_key()

            # Submit task
            task_id = self._submit_task(api_key)

            # Poll for completion
            result = self._poll_for_completion(task_id, api_key)

            # Process result
            self.parameter_output_values["output"] = result

        except Exception as e:
            self._set_safe_defaults()
            self._log(f"Processing failed: {e}")
            raise
```

**关键要点：**

- `process()` 返回 `AsyncResult | None` 并 `yield` 一个可调用对象
- 每个 `yield` 出的可调用对象都在后台线程上同步运行；生成器通过其返回值恢复执行
- 适用于现有的同步代码（`requests`、阻塞式 SDK），但新集成请优先使用 `aprocess()`

### 启动自定义线程 (Starting Your Own Threads) {: #starting-your-own-threads }

引擎通过运行节点的代码上下文来获知节点所属的工作流。`aprocess()`、`yield` 出的可调用对象以及 `asyncio.to_thread` 都会自动传递该上下文。而你自己启动的线程则不会：`threading.Thread`、`ThreadPoolExecutor` 和 `loop.run_in_executor` 启动时的上下文是空的。此类线程中的代码无法找到节点所属的工作流，因此像 `{workflow_dir}` 和 `{outputs}` 这样的工作流相对路径将无法解析。

请优先使用 `asyncio.to_thread`。当你确实需要自己的线程或线程池时，请在当前上下文的独立副本中运行每个任务：

```python
import contextvars
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor() as pool:
    futures = [pool.submit(contextvars.copy_context().run, render_frame, frame) for frame in frames]
```

### 长时间运行任务的轮询模式 (Polling Pattern for Long-Running Tasks) {: #polling-pattern-for-long-running-tasks }

当与使用异步任务处理的 API（视频生成、模型训练等）集成时，请实现三步模式。以下示例使用同步 `requests` 调用，适用于上文的后台线程模式；在 `aprocess()` 中，请如前文所示改用 `httpx.AsyncClient` 和 `await asyncio.sleep()`。

#### 步骤 1：任务提交 (Step 1: Task Submission) {: #step-1-task-submission }

```python
def _submit_task(self, params: dict[str, Any], headers: dict[str, str]) -> dict[str, Any]:
    """Submit task and return response with task_id."""
    payload = self._build_payload(params)

    response = requests.post(self.API_BASE_URL, json=payload, headers=headers, timeout=DEFAULT_TIMEOUT)
    response.raise_for_status()

    response_data = response.json()
    task_id = response_data.get("task_id")
    return response_data
```

#### 步骤 2：状态轮询 (Step 2: Status Polling) {: #step-2-status-polling }

```python
POLLING_INTERVAL = 10  # seconds (use API-recommended value)
MAX_POLLING_ATTEMPTS = 60  # 10 minutes max


def _poll_for_completion(self, task_id: str, headers: dict[str, str]) -> str | None:
    """Poll API for task completion and return result identifier."""
    query_url = "https://api.example.com/v1/query/task"

    for attempt in range(MAX_POLLING_ATTEMPTS):
        time.sleep(POLLING_INTERVAL)  # Wait before each poll

        response = requests.get(
            query_url,
            headers=headers,
            params={"task_id": task_id},  # Use query params, not path
            timeout=DEFAULT_TIMEOUT,
        )
        response.raise_for_status()

        status_data = response.json()
        status = status_data.get("status")

        self._log(f"Polling attempt {attempt + 1}: Status = {status}")

        if status == "Success":
            file_id = status_data.get("file_id")
            return file_id
        elif status == "Fail":
            error_msg = status_data.get("error_message", "Unknown error")
            raise RuntimeError(f"Task failed: {error_msg}")
        # Continue polling for "Processing", "Pending", etc.

    raise RuntimeError(f"Task did not complete within {MAX_POLLING_ATTEMPTS * POLLING_INTERVAL} seconds")
```

#### 步骤 3：结果获取 (Step 3: Result Retrieval) {: #step-3-result-retrieval }

```python
def _retrieve_result(self, file_id: str, headers: dict[str, str]) -> str:
    """Retrieve download URL from result identifier."""
    retrieve_url = "https://api.example.com/v1/files/retrieve"

    response = requests.get(retrieve_url, headers=headers, params={"file_id": file_id}, timeout=DEFAULT_TIMEOUT)
    response.raise_for_status()

    response_data = response.json()
    download_url = response_data.get("file", {}).get("download_url")

    return download_url
```

**关键注意事项：**

- 始终使用 API 推荐的轮询间隔（通常为 5–10 秒）
- 设置合理的最大尝试次数以防止死循环
- 对于 `task_id`，使用查询参数而非路径参数（请核对 API 文档）
- 处理所有状态：Success、Fail、Processing、Pending
- 记录轮询尝试日志以便调试
- 在失败时设置安全默认值

### 基于输入动态选择端点 (Dynamic Endpoint Selection Based on Inputs) {: #dynamic-endpoint-selection-based-on-inputs }

当节点可以根据所连接的输入在多种模式下运行时（例如提供图像时为图生视频 image-to-video，未提供图像时为文生视频 text-to-video），请在求值处理方法中动态选择 API 端点，而不要硬编码单个 URL：

```python
IMAGE2VIDEO_URL = "https://api.example.com/v1/videos/image2video"
TEXT2VIDEO_URL = "https://api.example.com/v1/videos/text2video"


def _process(self):
    image_data = self._get_image_data("start_frame")
    has_images = image_data is not None

    if has_images:
        api_url = IMAGE2VIDEO_URL
    else:
        api_url = TEXT2VIDEO_URL

    payload = self._build_payload()
    if image_data:
        payload["image"] = image_data

    response = requests.post(api_url, headers=headers, json=payload, timeout=30)
    # ... polling uses the same api_url for status checks
    poll_url = f"{api_url}/{task_id}"
```

这避免了在用户仅希望进行纯文本生成时强制要求图像输入，并确保针对每种模式调用正确的 API 端点。轮询 URL 应当使用相同的基础端点。

### 将图像构件转换为 Base64 (Image Artifact Conversion to Base64) {: #image-artifact-conversion-to-base64 }

下方的 `ImageArtifact` 分支是为了兼容仍可能从旧版保存的工作流或尚未更新的上游节点传入的值。新参数应当（通过 `ParameterImage`）声明 `ImageUrlArtifact` 而非 `ImageArtifact`——参见[参数载荷大小](error_handling.md#parameter-payload-size)。

**关键警告：Localhost URL 处理**

向外部 API 发送图像时，来自静态存储的 `ImageUrlArtifact` URL 是 `localhost` 地址，外部服务无法访问。请务必检测并将 `localhost` URL 转换为 base64：

```python
import base64


def _get_image_data(self, image_artifact: ImageArtifact | ImageUrlArtifact) -> str:
    """Convert image artifact to URL or base64 data URI."""

    # ImageUrlArtifact - check if localhost or public URL
    if isinstance(image_artifact, ImageUrlArtifact):
        url = image_artifact.value

        # Localhost URLs must be converted to base64 for external APIs
        if url.startswith(("http://localhost", "http://127.0.0.1", "https://localhost", "https://127.0.0.1")):
            self._log(f"Converting localhost URL to base64: {url[:100]}...")
            response = requests.get(url, timeout=30)
            response.raise_for_status()
            image_bytes = response.content

            # Detect MIME type from headers
            mime_type = response.headers.get("content-type", "image/jpeg")
            if not mime_type.startswith("image/"):
                mime_type = "image/jpeg"

            base64_data = base64.b64encode(image_bytes).decode("utf-8")
            return f"data:{mime_type};base64,{base64_data}"

        # Public URLs can be passed through
        self._log(f"Using public URL: {url[:100]}...")
        return url

    # ImageArtifact - use .base64 property (preferred method)
    if isinstance(image_artifact, ImageArtifact):
        # PREFERRED: Use built-in properties
        if hasattr(image_artifact, "base64") and hasattr(image_artifact, "mime_type"):
            base64_data = image_artifact.base64  # Raw base64 (no prefix)
            mime_type = image_artifact.mime_type  # e.g., 'image/jpeg'

            # Check if already has data URI prefix
            if base64_data.startswith("data:"):
                self._log("Using ImageArtifact.base64 (already has data URI)")
                return base64_data

            # Add data URI prefix
            self._log(f"Using ImageArtifact.base64 with mime_type: {mime_type}")
            return f"data:{mime_type};base64,{base64_data}"

        # FALLBACK: Manual byte extraction
        self._log("Falling back to manual base64 encoding")
        if hasattr(image_artifact, "value") and hasattr(image_artifact.value, "read"):
            image_artifact.value.seek(0)
            image_bytes = image_artifact.value.read()
        elif hasattr(image_artifact, "data"):
            if isinstance(image_artifact.data, bytes):
                image_bytes = image_artifact.data
            elif hasattr(image_artifact.data, "read"):
                image_artifact.data.seek(0)
                image_bytes = image_artifact.data.read()
            else:
                raise ValueError("Unsupported ImageArtifact format")
        else:
            raise ValueError("Unsupported ImageArtifact format")

        # Detect MIME type with PIL
        mime_type = "image/jpeg"
        try:
            from PIL import Image
            from io import BytesIO

            img = Image.open(BytesIO(image_bytes))
            format_to_mime = {"JPEG": "image/jpeg", "PNG": "image/png", "WEBP": "image/webp"}
            mime_type = format_to_mime.get(img.format, "image/jpeg")
        except Exception:
            pass

        base64_data = base64.b64encode(image_bytes).decode("utf-8")
        return f"data:{mime_type};base64,{base64_data}"

    raise ValueError("Unsupported artifact type")
```

**关键要点：**

1. **始终检测 localhost URL** - 外部 API 无法访问它们
1. **使用 `ImageArtifact.base64` 属性** - 标准的 Griptape 方式（返回原始 base64）
1. **使用 `ImageArtifact.mime_type` 属性** - 自动检测 MIME 类型
1. **记录所使用的路径** - 对调试至关重要
1. **下载 localhost 文件** - 在发送到 API 之前转换为 base64

**参数定义：**

```python
Parameter(
    name="image_input",
    input_types=["ImageUrlArtifact", "ImageArtifact"],  # ImageArtifact: legacy input compatibility only
    type="ImageUrlArtifact",
    tooltip="Image input (file or URL)",
    ui_options={"clickable_file_browser": True},  # Enable file browser
)
```

### 多图像输入验证 (Multi-Image Input Validation) {: #multi-image-input-validation }

当节点接收多个图像参数时，请使用带有清晰参数标识的可复用验证方法。与上文相同，`ImageArtifact` 分支仅用于兼容旧版输入，不应作为声明 `ImageArtifact` 新参数的理由：

```python
def _validate_image(self, image_artifact: ImageArtifact | ImageUrlArtifact, param_name: str) -> list[Exception]:
    """Validate image with parameter name in error messages."""
    exceptions = []

    if isinstance(image_artifact, ImageArtifact):
        # Get image bytes
        if hasattr(image_artifact, "value") and hasattr(image_artifact.value, "read"):
            image_artifact.value.seek(0)
            image_bytes = image_artifact.value.read()
            image_artifact.value.seek(0)
        else:
            return exceptions

        # Validate size
        size_mb = len(image_bytes) / (1024 * 1024)
        if size_mb >= 20:
            exceptions.append(ValueError(f"{param_name} size must be < 20MB (current: {size_mb:.1f}MB)"))

        # Validate format and dimensions
        try:
            from PIL import Image
            from io import BytesIO

            img = Image.open(BytesIO(image_bytes))

            if img.format not in ["JPEG", "PNG", "WEBP"]:
                exceptions.append(ValueError(f"{param_name} format must be JPG, PNG, or WebP (current: {img.format})"))

            width, height = img.size
            short_edge = min(width, height)
            if short_edge <= 300:
                exceptions.append(ValueError(f"{param_name} short edge must be > 300px (current: {short_edge}px)"))
        except ImportError:
            self._log("PIL not available for validation")
        except Exception as e:
            self._log(f"Error validating {param_name}: {e}")

    return exceptions


def validate_before_node_run(self) -> list[Exception] | None:
    """Validate all image parameters."""
    exceptions = []

    # Validate each image parameter independently
    first_frame = self.get_parameter_value("first_frame_image")
    if first_frame:
        exceptions.extend(self._validate_image(first_frame, "first_frame_image"))

    last_frame = self.get_parameter_value("last_frame_image")
    if last_frame:
        exceptions.extend(self._validate_image(last_frame, "last_frame_image"))

    return exceptions if exceptions else None
```

**优势：**

- 错误消息清晰指明是哪个图像参数存在问题
- 在多个图像输入之间复用验证逻辑
- 对每个参数进行独立验证
- 为用户提供可操作的反馈

### 依赖模型的参数管理 (Model-Dependent Parameter Management) {: #model-dependent-parameter-management }

当不同模型支持不同的参数组合时：

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Handle model-dependent parameter visibility and options."""
    if parameter.name == "model":
        if value == "AdvancedModel":
            # Show model-specific parameters
            self.show_parameter_by_name("advanced_option")

            # Update dropdown choices dynamically
            resolution_param = self.get_parameter_by_name("resolution")
            if resolution_param:
                for child in resolution_param.children:
                    if hasattr(child, "choices"):
                        child.choices = ADVANCED_MODEL_RESOLUTIONS
                        break
        else:
            # Hide and reset for other models
            self.hide_parameter_by_name("advanced_option")

            # Update to standard choices
            resolution_param = self.get_parameter_by_name("resolution")
            if resolution_param:
                for child in resolution_param.children:
                    if hasattr(child, "choices"):
                        child.choices = STANDARD_RESOLUTIONS
                        break
                self.set_parameter_value("resolution", "720P")

    return super().after_value_set(parameter, value)
```

**特定于模型的验证：**

```python
def validate_before_node_run(self) -> list[Exception] | None:
    """Validate model-specific parameter combinations."""
    exceptions = []

    model = self.get_parameter_value("model")
    duration = self.get_parameter_value("duration")
    resolution = self.get_parameter_value("resolution")

    # Example: 10s only for specific model/resolution
    if duration == 10:
        if model != "AdvancedModel":
            exceptions.append(ValueError("10s duration only supported by AdvancedModel"))
        elif resolution == "4K":
            exceptions.append(ValueError("10s duration not supported with 4K resolution"))

    # Model-specific parameter requirements
    if model in ["ModelB", "ModelC"]:
        required_param = self.get_parameter_value("required_for_model_b_c")
        if not required_param:
            exceptions.append(ValueError(f"Parameter required for {model}"))

    return exceptions if exceptions else None
```

### 已弃用模型的迁移与用户通知 (Deprecated Model Migration and User Notification) {: #deprecated-model-migration-and-user-notification }

当模型提供商弃用某些端点（例如预览版模型被正式版 GA 模型取代）时，节点应当自动迁移已保存的工作流并通知用户。该模式使用三个组件协同工作：

1. 将旧模型名称映射到其替代模型的 `DEPRECATED_MODELS` 字典
1. 充当可关闭信息横幅的隐藏 `ParameterMessage` 元素
1. 在已弃用的值生效之前对其进行拦截并替换的 `before_value_set` 生命周期钩子

**步骤 1：定义弃用映射表与当前模型**

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMessage
from griptape_nodes.traits.button import Button

MODELS = [
    "veo-3.1-generate-001",
    "veo-3.1-fast-generate-001",
]

# Mapping of deprecated model names to their replacements.
# When a saved workflow references one of these, the node auto-migrates.
DEPRECATED_MODELS: dict[str, str] = {
    "veo-3.1-generate-preview": "veo-3.1-generate-001",
    "veo-3.1-fast-generate-preview": "veo-3.1-fast-generate-001",
    "veo-3.0-generate-001": "veo-3.1-generate-001",
    "veo-2.0-generate-001": "veo-3.1-generate-001",
}
```

**步骤 2：在 `__init__` 中添加隐藏的 ParameterMessage**

将其放在模型参数之后，使其在界面中显示在模型选择器附近。`hide=True` 使其在需要之前保持不可见。带有 `on_click` 的 `Button` 特征为用户提供“Dismiss”按钮。

```python
def __init__(self, **kwargs):
    super().__init__(**kwargs)

    # ... model parameter added above ...

    # Hidden deprecation notice — shown when a deprecated model is detected
    self.add_node_element(
        ParameterMessage(
            name="model_deprecation_notice",
            title="Model Deprecation Notice",
            variant="info",
            value="",
            traits={
                Button(
                    full_width=True,
                    on_click=lambda _, __: self.hide_message_by_name("model_deprecation_notice"),
                )
            },
            button_text="Dismiss",
            hide=True,
        )
    )
```

**步骤 3：实现 `before_value_set` 以拦截已弃用的模型**

`before_value_set` 在参数值被应用之前触发。这是将已弃用模型替换为其替代模型的最佳时机，因为 `after_value_set`（以及任何依赖该模型值的逻辑）都将直接看到替换后的新值。

```python
def before_value_set(self, parameter: Parameter, value: Any) -> Any:
    """Auto-migrate deprecated models and show a deprecation notice."""
    if parameter.name == "model" and value in DEPRECATED_MODELS:
        replacement = DEPRECATED_MODELS[value]
        message = self.get_message_by_name_or_element_id("model_deprecation_notice")
        if message is not None:
            message.value = (
                f"The '{value}' model has been deprecated. "
                f"The model has been updated to '{replacement}'. "
                "Please save your workflow to apply this change."
            )
            self.show_message_by_name("model_deprecation_notice")
        value = replacement

    return super().before_value_set(parameter, value)
```

**步骤 4：当用户选择有效模型时隐藏通知**

在 `after_value_set` 中，当当前模型不属于已弃用模型时关闭横幅。这处理了用户在自动迁移后手动选择其他模型的情况。

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    if parameter.name == "model":
        # ... model-specific logic (update duration choices, etc.) ...
        if value not in DEPRECATED_MODELS:
            self.hide_message_by_name("model_deprecation_notice")

    return super().after_value_set(parameter, value)
```

**端到端工作流程：**

1. 用户打开一个使用 `"veo-3.1-generate-preview"` 保存的工作流。
1. 框架使用保存的值调用 `before_value_set`。
1. 该钩子在 `DEPRECATED_MODELS` 中检测到该值，将其替换为 `"veo-3.1-generate-001"`，并显示信息横幅。
1. `after_value_set` 使用替换后的值触发——依赖模型的界面更新（时长选项、参数可见性等）能够正常工作，因为它们看到的是有效的正式版 (GA) 模型。
1. 用户看到横幅提示：*"The 'veo-3.1-generate-preview' model has been deprecated. The model has been updated to 'veo-3.1-generate-001'. Please save your workflow to apply this change."*
1. 用户可以手动关闭横幅，或者在下一次选择有效模型时横幅会自动隐藏。

**使用的核心 API 方法：**

| 方法                                           | 用途                                 |
| ---------------------------------------------- | ------------------------------------ |
| `self.add_node_element(ParameterMessage(...))` | 将消息元素添加到节点                 |
| `self.get_message_by_name_or_element_id(name)` | 获取消息元素以更新其内容值           |
| `self.show_message_by_name(name)`              | 使隐藏的消息变为可见                 |
| `self.hide_message_by_name(name)`              | 再次隐藏消息                         |

**参考实现：**

- `griptape_nodes_library/config/prompt/griptape_cloud_prompt.py` 中的 `GriptapeCloudPrompt`（标准节点库）
- `griptape-nodes-library-googleai` 外部节点库中的 `VeoVideoGenerator`、`VeoImageToVideoGenerator`、`VeoTextToVideoWithRef`

### 面向 API 集成的增强型调试日志 (Enhanced Debug Logging for API Integration) {: #enhanced-debug-logging-for-api-integration }

对于与外部 API 集成的节点，请实现全面的调试日志记录以便快速诊断问题：

```python
# Task Submission - Log full response
def _submit_task(self, params: dict, headers: dict) -> dict:
    response = requests.post(API_URL, json=payload, headers=headers)
    response.raise_for_status()

    response_data = response.json()
    self._log(f"Task submission response: {json.dumps(response_data, indent=2)}")
    return response_data


# Payload Sizes - Log data sizes before sending
def _log_request(self, payload: dict) -> None:
    if "first_frame_image" in payload:
        img_len = len(payload.get("first_frame_image", ""))
        self._log(f"first_frame_image data length: {img_len} chars (~{img_len / 1024:.1f}KB)")

    if "last_frame_image" in payload:
        img_len = len(payload.get("last_frame_image", ""))
        self._log(f"last_frame_image data length: {img_len} chars (~{img_len / 1024:.1f}KB)")


# Error Responses - Log full API error details
def _poll_for_completion(self, task_id: str, headers: dict) -> str:
    status_data = response.json()
    status = status_data.get("status")

    if status == "Fail":
        # Log complete error response for debugging
        self._log(f"Full API error response: {json.dumps(status_data, indent=2)}")
        error_msg = status_data.get("error_message", "Unknown error")
        raise RuntimeError(f"Task failed: {error_msg}")


# Processing Paths - Log which code path is executed
def _get_image_data(self, image_artifact) -> str:
    if isinstance(image_artifact, ImageUrlArtifact):
        if url.startswith("http://localhost"):
            self._log(f"Converting localhost URL to base64: {url[:100]}...")
        else:
            self._log(f"Using public URL: {url[:100]}...")
    elif isinstance(image_artifact, ImageArtifact):
        if hasattr(image_artifact, "base64"):
            self._log(f"Using ImageArtifact.base64 with mime_type: {mime_type}")
        else:
            self._log("Falling back to manual base64 encoding")
```

**需要记录的内容：**

- **完整的 API 响应**（提交、轮询、结果获取）
- **载荷大小**（尤其是 base64 数据）
- **处理路径**（执行了哪个代码分支）
- 正在使用的**模型/参数组合**
- **错误详情**（来自 API 的完整错误响应）

**优势：**

- 快速定位故障发生的位置
- 了解实际发送的数据内容
- 跟踪执行了哪些代码路径
- 获取准确的 API 错误消息和错误码
- 无需复现问题即可进行调试

### API 文档核验 (API Documentation Verification) {: #api-documentation-verification }

**关键最佳实践：** 始终直接根据官方文档核验 API 规范。

**应避免的常见陷阱：**

1. **模型名称**：检查准确的大小写（例如是 `MiniMax-Hailuo-02` 而非 `video-01`）
1. **端点**：核实准确的 URL（例如是 `/v1/query/video_generation` 而非 `/v1/video_generation/{id}`）
1. **参数**：确认是查询参数 (query params) 还是路径参数 (path params)
1. **响应结构**：核实准确的字段名称（例如 `file_id` 与 `file_list` 的区别）
1. **轮询间隔**：使用 API 推荐的值

**示例：正确与错误的轮询对比：**

```python
# ✅ CORRECT: Query parameter
response = requests.get("https://api.example.com/v1/query/task", params={"task_id": task_id})

# ❌ INCORRECT: Path parameter (unless API specifies this)
response = requests.get(f"https://api.example.com/v1/query/task/{task_id}")
```

**当无法访问文档时：**

- 明确说明无法访问网页（例如重度依赖 JavaScript 渲染的文档页面）
- 请用户提供相关的文档章节内容
- 切勿在未经验证的情况下假设或推断 API 模式
- 当用户提供代码示例后及时更新实现
