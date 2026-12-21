# 最佳实践与错误处理 (Best Practices and Error Handling) {: #best-practices-and-error-handling }

生产级节点的通用最佳实践：密钥、导入、代码质量、错误处理、验证和日志记录。

## 最佳实践 (Best Practices) {: #best-practices }

### 核心原则 (Core Principles) {: #core-principles }

- **描述性的名称和工具提示 (tooltips)**
- **结合验证器的健壮错误处理**
- **每个节点保持单一职责**
- **使用 `SecretsManager` 管理 API 密钥和机密信息**
- **在模块级别导入所有依赖项**
- **幂等的 `process` 方法**

### 密钥管理 (Secrets Management) {: #secrets-management }

使用 `GetSecretValueRequest` 读取密钥：

```python
from griptape_nodes.retained_mode.events.secrets_events import (
    GetSecretValueRequest,
    GetSecretValueResultSuccess,
)
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes


class MyNode(DataNode):
    SERVICE_NAME = "MyService"
    API_KEY_NAME = "MY_SERVICE_API_KEY"

    def _validate_api_key(self) -> str:
        result = GriptapeNodes.handle_request(GetSecretValueRequest(key=self.API_KEY_NAME))
        if not isinstance(result, GetSecretValueResultSuccess) or not result.value:
            raise ValueError(f"Missing {self.API_KEY_NAME}")
        return result.value
```

**关键要点：**

- 在模块级别导入，不要在函数内部导入
- 使用请求而非 `GriptapeNodes.SecretsManager()`。当节点在工作进程 (worker) 中执行时，管理器访问器**会被拒绝**，而像这样的辅助函数既可能从 `process`（在工作进程中）调用，也可能从验证逻辑（在编排器中）调用——因此管理器版本在一个调用方中有效，而在另一个调用方中会抛出异常。使用请求在两种环境下都正确。
- 将 `API_KEY_NAME` 定义为类常量以保持一致性
- 在使用密钥之前始终验证其是否存在

### 参数载荷大小 (Parameter Payload Size) {: #parameter-payload-size }

参数值最终可能会完整内嵌到以下两个地方：

- **保存的工作流文件。** 工作流序列化器会将唯一的参数值内联写入保存的 `.py` 文件中，且没有大小限制——无论该值持有多少 Python 状态，都会被完整写出。
- **WebSocket 事件。** 在请求/响应事件中传输的参数值会被序列化并发送给每一个已连接的客户端（编辑器界面、MCP 服务器）。

这两条路径都不会预先检查值的大小，因此默认情况下，过大的值会同时导致保存的工作流文件膨胀，并增加发往每个已连接客户端的流量。只要节点的底层 API 允许，请通过引用（文件路径或 URL）来存储大型二进制数据（图像、音频、视频、3D 资产、模型权重），而不要直接内联原始字节。

`Parameter(serializable=False)`（参见[参数属性](parameters.md#parameter-attributes)）**仅涵盖第一条路径**。它会将值排除在保存的工作流文件之外——对于绝不应持久化的值（例如驱动器、文件句柄和大型临时缓冲区）来说，这是正确的选择——但它对第二条路径无效：该值仍会发送给每个已连接的客户端。WebSocket 路径没有按参数单独退出的机制，因此保持值本身足够小是你唯一可用的控制手段。在输出参数上，同一声明还会将该值保留在生成它的进程内，并在跨越工作进程边界时仅发送一个键——参见[传递无法序列化的值](passing_unserializable_values.md)。

!!! warning "保持参数值小巧"

    `griptape.artifacts.BlobArtifact` 存储原始字节，而 `ImageArtifact` / `AudioArtifact` 都是它的子类——因此使用其中任意一种作为参数类型的节点会将完整的字节载荷发送给每个已连接的客户端，并且除非参数声明了 `serializable=False`，否则还会将其写入保存的工作流中。请改用 `ImageUrlArtifact` / `AudioUrlArtifact`（`ParameterImage` / `ParameterAudio` 辅助类会强制使用它们——参见[参数](parameters.md#parameterimage-recommended-for-image-parameters)），无论它们指向的文件有多大，都只保存一个简短的 URL 字符串。

    原始字节并不局限于 `BlobArtifact` 及其子类——`ThreeDArtifact` 同样持有原始字节（尽管它不会通过 WebSocket 发送其字节）。请根据参数实际持有的值大小来判断，而不是仅看其类型名称是否显得安全。

### 导入最佳实践 (Import Best Practices) {: #import-best-practices }

**始终在模块级别导入依赖项，而不要在函数内部导入：**

❌ **错误做法** - 条件/延迟导入：

```python
def _get_image_data(self, image_artifact):
    try:
        from PIL import Image  # Don't do this
        from io import BytesIO
        img = Image.open(BytesIO(image_bytes))
```

✅ **正确做法** - 模块级别导入：

```python
# At top of file
from PIL import Image
from io import BytesIO


def _get_image_data(self, image_artifact):
    img = Image.open(BytesIO(image_bytes))
```

**原因：**

- 使依赖关系清晰可见
- 避免在整个文件中出现重复导入
- 遵循 Python 最佳实践 (PEP 8)
- 更容易及早捕获缺失的依赖项
- 更好的 IDE 支持和代码补全

**例外情况**：仅对可能未安装的真正可选依赖项使用条件导入：

```python
def process(self) -> None:
    try:
        from huggingface_hub import HfApi
    except ImportError:
        error_msg = "huggingface_hub library not installed"
        self.parameter_output_values["output"] = None
        raise ImportError(error_msg)
```

### 导入组织规范 (Import Organization) {: #import-organization }

按标准顺序组织导入，并在不同分组之间留出空行：

```python
# Standard library imports
import base64
import logging
from typing import Any

# Third-party imports
import requests
from PIL import Image

# Local/Griptape imports
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes
```

### 第三方库的类型检查 (Type Checking for Third-Party Libraries) {: #type-checking-for-third-party-libraries }

导入第三方库时，你可能会遇到类型检查错误。请根据具体情况使用恰当的 `type: ignore` 注释：

#### 场景 1：库已安装但缺少类型存根 (Scenario 1: Library Installed but Missing Type Stubs) {: #scenario-1-library-installed-but-missing-type-stubs }

对于已安装但缺少类型注解的库（如 `sklearn`、`ultralytics`、`supervision`）：

```python
# ✅ Library exists but has no type stubs
from sklearn.cluster import KMeans  # type: ignore[import-untyped]
from ultralytics import YOLO  # type: ignore[import-untyped]
from supervision import Detections  # type: ignore[import-untyped]
```

#### 场景 2：CI 类型检查环境中未安装该库 (Scenario 2: Library Not Installed in CI Type Checking Environment) {: #scenario-2-library-not-installed-in-ci-type-checking-environment }

对于属于运行时依赖但未安装在 CI 类型检查环境中的库（如 `color-matcher`、专用处理库）：

```python
# ✅ Library not installed in type checking environment
from color_matcher import ColorMatcher  # type: ignore[reportMissingImports]
from color_matcher.normalizations import norm_img_to_uint8  # type: ignore[reportMissingImports]
```

#### 何时使用哪一种 (When to Use Which) {: #when-to-use-which }

| 错误类型               | 注释                                   | 适用情况                     |
| ---------------------- | -------------------------------------- | ---------------------------- |
| `import-untyped`       | `# type: ignore[import-untyped]`       | 库已安装，但没有类型存根     |
| `reportMissingImports` | `# type: ignore[reportMissingImports]` | CI 环境中未安装该库          |

**通用指南：**

- 当两者都可用时，优先使用 `import-untyped`——它更加精确
- 当类型检查期间无法访问该库时，必须使用 `reportMissingImports`
- 查看 CI 日志以确定你实际遇到的是哪种错误

### 函数参数管理 (Function Parameter Management) {: #function-parameter-management }

通过使用 `dataclass` 将函数参数数量保持在较低水平（少于 6 个）：

❌ **错误做法** - 参数过多：

```python
def process_bbox(self, x: int, y: int, width: int, height: int,
                 dilation_percent: float, img_width: int, img_height: int):
    # Process bounding box
```

✅ **正确做法** - 使用 `dataclass`：

```python
from dataclasses import dataclass

@dataclass
class BoundingBox:
    x: int
    y: int
    width: int
    height: int
    dilation_percent: float
    img_width: int
    img_height: int

def process_bbox(self, bbox: BoundingBox):
    # Process bounding box using bbox.x, bbox.y, etc.
```

**优势：**

- 提高可读性
- 类型安全
- 更易于维护
- 自文档化代码

### 代码质量 (Code Quality) {: #code-quality }

**其他代码检查 (linting) 最佳实践：**

- 移除所有行（包括空行）末尾的空白字符
- 使用一致的缩进（仅使用空格，不使用制表符 tab）
- 尽可能将行长度保持在 120 个字符以内
- 使用具有描述性的变量名称
- 避免添加不必要的 Python 包脚手架。仅当你确实需要一个包（或所选打包方式需要）时才创建 `__init__.py` 文件。

#### 提交前检查（必选） (Pre-commit checks (required)) {: #pre-commit-checks-required }

在 `griptape-nodes` 中提交代码前，请运行格式化和检查并修复所有错误：

```bash
make format
make check/lint
make check/types
```

#### 节点文档与导航 (Node docs + navigation) {: #node-docs-navigation }

向核心节点库添加新节点时，请同时添加节点参考文档：

- 在以下位置创建文档页面：`docs/nodes/<category>/<node>.md`
- 将其添加到 `mkdocs.yml` 的对应位置：`nav -> Nodes Reference -> <Category>`

#### 常见注意事项 (Common gotchas) {: #common-gotchas }

- 全仓库范围的 lint/type 检查也会暴露**未跟踪 (untracked)** 文件中的问题。在运行检查或准备 PR 时，请避免在仓库中遗留未跟踪的文件夹或文件（例如复制的临时文件夹）。
- 如果 ruff 标记了函数复杂度过高（例如 `C901`、`PLR0912`），请优先将其重构为更小的辅助函数，而不是直接抑制告警。
- **`parent_container_name` ≠ `parent_element_name`**：这两个 `Parameter` 属性看起来很像，但用途完全不同。`parent_container_name` 用于 `ParameterContainer`（列表/字典归属关系），而 `parent_element_name` 用于 `ParameterGroup`（UI 分组）。将两者混淆会导致参数落入节点根部、跳过多次运行之间的清理逻辑，并在保存/重新加载时静默消失。有关完整区别，请参见[容器](parameters.md#containers)章节。

## 生产环境错误处理 (Production Error Handling) {: #production-error-handling }

### 编写错误消息 (Writing Error Messages) {: #writing-error-messages }

当节点执行失败时，编辑器会在你的消息旁显示节点名称和异常类型。
请面向创作者（艺术家）编写错误消息，并省略编辑器已经显示的内容：

- **不要以节点名称开头。** 编辑器知道是哪个节点失败了。引擎会替你移除开头的 `"{self.name}: "`，但新代码不应再添加它。
- **说明出了什么问题以及如何解决。** “编辑需要图像。请将图像连接到‘Input Image’。”比“无效输入。”更好。
- **不要将服务商的响应直接粘贴到消息中。** 转储的字典会掩盖真正的错误原因。请改用 `NodeError` 将其作为附件附上（如下所述）。

❌ **错误做法** - 带有名称前缀和转储的响应：

```python
raise RuntimeError(f"{self.name}: Processing failed.\n\nFull API response:\n{response_json}")
```

✅ **正确做法** - 使用 `NodeError`，在消息中写明原因并附上其余信息：

```python
from griptape_nodes.exe_types.core_types import NodeError, NodeErrorLink

raise NodeError(
    f"Processing failed: {response_json['status_detail']['details']}",
    fields={"generation_id": response_json["generation_id"]},
    response=response_json,
)
```

`NodeError` 接收三个可选的关键字参数。编辑器会在错误面板的不同区域分别展示它们：

| 参数       | 用途                                                                                                     | 限制                                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `fields`   | 用户向技术支持反馈时可能需要引用的带标签值，例如请求 ID。                                                | 文本或数字值。                                                                                               |
| `response` | 服务商的响应正文，以便在需要时查看详细信息。                                                             | 仅限正文，绝不包含请求头/响应头。超过 16 KB 时，长字符串会被截断。如果仍然过大或不是 JSON，则会被丢弃。      |
| `links`    | 解释失败原因的 `NodeErrorLink(label=..., url=...)` 页面，或用户在编辑器中可以修复该问题的位置。           | 最多 3 个。支持 `http`、`https` 或指向编辑器内部位置的 `#`。标签最长 80 个字符。                             |

```python
raise NodeError(
    "Image format 'image/heic' is not supported.",
    links=[
        NodeErrorLink(
            label="Supported image formats",
            url="https://github.com/griptape-ai/griptape-nodes-library-standard/blob/main/docs/nodes/image/LoadImage.md",
        )
    ],
)
```

任何超出限制的内容都会被丢弃，而错误消息的其余部分仍会正常送达编辑器。当节点在工作进程 (worker) 中运行时，`NodeError` 的工作方式完全相同。其他异常类型依然有效，其消息和类型也会正常显示，但编辑器仅从 `NodeError` 中读取 `fields`、`response` 和 `links`。

#### 服务商调用辅助方法 (Helpers for provider calls) {: #helpers-for-provider-calls }

`NodeError` 为所有服务商调用共有的每种失败情形提供了构造方法。请使用它们，而不要自己编写辅助函数：

| 辅助方法                                               | 适用场景                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `NodeError.from_missing_secret(name, key_url=...)`     | API 密钥未设置。会生成指向“设置 (Settings)”中对应密钥的链接。                  |
| `NodeError.from_http_response(response, provider=...)` | 返回了节点无法使用的响应。接收 `requests` 或 `httpx` 的响应对象。              |
| `NodeError.from_request_exception(e, provider=...)`    | 调用抛出异常。可处理带有响应的异常、超时以及连接失败。                         |
| `NodeErrorLink.from_secret(name, label)`               | 当你自行编写错误消息，并希望附上“在设置中打开此密钥”的链接时使用。             |

```python
def validate_before_node_run(self) -> list[Exception] | None:
    if not self._api_key():
        return [NodeError.from_missing_secret("ACME_API_KEY", key_url="https://acme.example/keys")]
    return None


try:
    response = requests.post(url, json=payload, timeout=60)
    response.raise_for_status()
except requests.RequestException as e:
    raise NodeError.from_request_exception(e, provider="Acme", secret_name="ACME_API_KEY") from e
```

`from_http_response` 会将状态码、请求 ID（来自响应头或正文）和错误代码提取到 `fields` 中，并将 JSON 正文（或非 JSON 正文的开头文本）作为 `response` 附上。当正文中包含服务商自身的错误说明（包括验证问题列表）时，将使用该说明作为错误消息；否则使用针对该状态码的简明描述语句。对于 401 或 403 状态码，会提示密钥被拒绝，并在提供了 `secret_name` 时附上“Update the API key”链接。对于用户可能需要引用的任何其他信息，可通过 `fields={"job_id": ...}` 传入。如果 2xx 响应的正文不是 JSON，也请对其调用 `from_http_response`，以免它被误报为连接失败。

#### 常见失败情形 (Common failures) {: #common-failures }

- **服务调用抛出异常。** 捕获 SDK 自身的异常并通过 `raise NodeError(...) from e` 重新抛出。`from e` 会在日志中保留原始回溯信息 (traceback)。使用服务商的错误说明作为消息，并将状态码和请求 ID 放入 `fields`。
- **缺少必需的 API 密钥。** 在 `validate_before_node_run` 中进行检查，以便节点在开始运行前就快速失败。指明具体的密钥名称，并提示用户在 **Settings → API Keys & Secrets** 中添加。验证异常也可以是 `NodeError`，因此它可以携带链接。以 `#` 开头的链接会打开编辑器内部的位置，让用户能够直接跳转到对应密钥：`NodeErrorLink(label="Add the API key", url=f"#settings-secrets?filter={quote(API_KEY_NAME)}")`（其中 `quote` 导入自 `urllib.parse`）。编辑器会决定允许打开哪些 `#` 链接，并且只会跳转至导航位置，绝不会执行任何修改操作。
- **轮询超时放弃。** 说明节点等待了多长时间以及接下来该怎么做。将任务 ID 或生成 ID 放入 `fields`，以便用户稍后查询。
- **响应中包含图像数据。** 原样附上即可。超过 16 KB 的响应会被引擎自动压缩：base64 数据会替换为数据长度，超过 2000 个字符的字符串会被截断。只有在压缩后仍然过大时才会被丢弃。
- **用户点击了“Stop”。** 这不是错误失败，因此不要将其报告为失败。不要捕获 `asyncio.CancelledError` 或 `BaseException`。使用 `except Exception` 可以让取消信号正常传递。

要在编辑器中直观查看每种失败的效果，请将 [example_node_error_node.py](example_node_error_node.py) 复制到你的沙盒节点库文件夹中，将该节点添加到工作流，选择一个“Failure”选项并运行。它涵盖了失败的服务商任务、被拒绝的 HTTP 请求、不支持的输入、缺失的 API 密钥、普通的 `KeyError` 以及参数验证问题。

### 全面验证 (Comprehensive Validation) {: #comprehensive-validation }

使用 `validate_before_node_run()` 进行复杂验证：

```python
def validate_before_node_run(self) -> list[Exception] | None:
    """Validate parameters before running the node."""
    exceptions = []

    model = self.get_parameter_value("model")
    if model == "advanced":
        images = self.get_parameter_list_value("images") or []
        if len(images) > MAX_IMAGES:
            exceptions.append(ValueError(f"Maximum {MAX_IMAGES} images allowed, got {len(images)}"))

    return exceptions if exceptions else None
```

### 连接验证模式 (Connection Validation Patterns) {: #connection-validation-patterns }

对于具有多项连接要求的复杂节点：

```python
def _validate_iterative_connections(self) -> list[Exception]:
    """Validate that all required connections are properly established."""
    errors = []
    node_type = self._get_base_node_type_name()

    # Check if exec_out has outgoing connections
    if not _outgoing_connection_exists(self.name, self.exec_out.name):
        errors.append(
            Exception(
                "Missing required connection from 'On Each Item'. "
                f"REQUIRED ACTION: Connect {node_type} Start to interior loop nodes. "
                "The start node must connect to other nodes to execute the loop body."
            )
        )

    # Check if loop has outgoing connection to End
    if self.end_node is None:
        errors.append(
            Exception(
                "Missing required tethering connection. "
                f"REQUIRED ACTION: Connect {node_type} Start 'Loop End Node' to {node_type} End 'Loop Start Node'. "
                "This establishes the explicit relationship between start and end nodes."
            )
        )

    return errors
```

**最佳实践**：提供详细且可操作的错误消息，准确告知用户缺少哪些连接以及如何修复。编辑器会将返回的每个异常单独列在一行中，因此请针对每个问题分别返回一个异常，而不要将多个问题拼接成一条消息。

### 安全默认值模式 (Safe Defaults Pattern) {: #safe-defaults-pattern }

在抛出异常之前始终设置安全默认值：

```python
def _set_safe_defaults(self) -> None:
    """Set safe default values for all outputs."""
    self.parameter_output_values["result"] = None
    self.parameter_output_values["status"] = "error"
    self.parameter_output_values["count"] = 0


def process(self) -> None:
    try:
        # Processing logic
        result = process_data()
        self.parameter_output_values["result"] = result
    except Exception as e:
        self._set_safe_defaults()
        raise RuntimeError(f"Processing failed: {str(e)}") from e
```

### URL 构建 (URL Construction) {: #url-construction }

使用 `urllib.parse.urljoin()` 安全地构建 URL：

```python
from urllib.parse import urljoin
import os


def __init__(self, **kwargs):
    super().__init__(**kwargs)

    # Safe URL construction
    base = os.getenv("API_BASE_URL", "https://api.example.com")
    base_slash = base if base.endswith("/") else base + "/"
    api_base = urljoin(base_slash, "api/")
    self._endpoint = urljoin(api_base, "v1/process/")
```

## 日志记录最佳实践 (Logging Best Practices) {: #logging-best-practices }

### 安全日志模式 (Safe Logging Pattern) {: #safe-logging-pattern }

防止日志记录失败中断节点的正常执行：

```python
from contextlib import suppress
import logging

logger = logging.getLogger(__name__)


def _log(self, message: str) -> None:
    """Safe logging with exception suppression."""
    with suppress(Exception):
        logger.info(message)
```

### 请求数据脱敏 (Request Sanitization) {: #request-sanitization }

在日志中对敏感数据进行脱敏处理：

```python
from copy import deepcopy
import json

PROMPT_TRUNCATE_LENGTH = 100


def _log_request(self, payload: dict[str, Any]) -> None:
    """Log request with sanitized sensitive data."""
    with suppress(Exception):
        sanitized_payload = deepcopy(payload)

        # Truncate long prompts
        prompt = sanitized_payload.get("prompt", "")
        if len(prompt) > PROMPT_TRUNCATE_LENGTH:
            sanitized_payload["prompt"] = prompt[:PROMPT_TRUNCATE_LENGTH] + "..."

        # Redact base64 image data
        if "image" in sanitized_payload:
            image_data = sanitized_payload["image"]
            if isinstance(image_data, str) and image_data.startswith("data:image/"):
                parts = image_data.split(",", 1)
                header = parts[0] if parts else "data:image/"
                b64_len = len(parts[1]) if len(parts) > 1 else 0
                sanitized_payload["image"] = f"{header},<base64 data length={b64_len}>"

        self._log(f"Request: {json.dumps(sanitized_payload, indent=2)}")
```
