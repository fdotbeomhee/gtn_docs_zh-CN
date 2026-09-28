# 最佳实践与异常防御规范 (Best Practices and Error Handling)

本篇文档系统梳理了构建工业级生产算子的通用最佳实践：包括敏感凭证安全管理、模块导入规范、代码规范与 Lint 治理、参数载荷体积优化、健壮的防御性校验、安全日志打印以及异常兜底策略。

---

## 算子开发核心原则 (Core Principles)

- **命名与提示词自解释 (Descriptive names & tooltips)**：参数名称简洁清晰，悬停说明富含业务指导价值；
- **全链路参数验证 (Robust error handling with validators)**：运行前实施前置静态与动态多维检查；
- **单一职责原则 (Single responsibility)**：每个算子仅专注完成一件清晰自洽的业务逻辑；
- **使用解耦请求读取 API 密钥 (Secrets via Request)**：跨进程序列化安全读取 Secrets，严禁硬编码；
- **模块顶层规范导入 (Module-level imports)**：遵循 PEP 8 标准，严禁在函数内散落隐藏导入；
- **计算逻辑幂等性 (Idempotent process)**：相同输入在多次重复计算下产出一致、安全无副作用。

---

## 敏感凭证与全局密钥管理 (Secrets Management)

读取 API 密钥等敏感信息时，请始终统一使用 `GetSecretValueRequest` 请求，切勿直接调用私有管理器：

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
        # 通过统一事件总线分发获取密钥请求
        result = GriptapeNodes.handle_request(GetSecretValueRequest(key=self.API_KEY_NAME))
        if not isinstance(result, GetSecretValueResultSuccess) or not result.value:
            raise ValueError(f"缺少必要的环境变量或密钥凭据: {self.API_KEY_NAME}")
        return result.value
```

**关键设计考量：**

- 在文件模块顶层导入，严禁在局部函数内部延迟引入；
- **为何严禁调用 `GriptapeNodes.SecretsManager()`**：当算子在独立的 Worker 子进程沙盒中运行时，管理器私有访问器会**直接拒绝并抛出异常**；而诸如密钥校验这类辅助函数同时会被进程内的 `process` 和主进程的编排校验逻辑调用。使用 `handle_request(GetSecretValueRequest(...))` 能天然安全穿透进程物理隔离边界，在两端均能稳定工作；
- 将 `API_KEY_NAME` 抽离为类级大写常量；
- 在使用密钥发起网络交互前，必须强制实施非空判空校验。

---

## 参数有效载荷大小控制 (Parameter Payload Size)

一个参数所承载的数值最终会全量广播或内嵌至以下两个关键核心通道：

1. **工作流存盘文件 (`.json` / `.py`)**：工作流序列化器会将非默认参数值原样内联序列化至存盘文件中，**没有任何体积上限截断**——值包含多少底层字节，存盘文件就会膨胀多少；
2. **WebSocket 实时通信通道**：流转在请求/响应事件中的参数值会被序列化并实时广播发送给**每一个当前连入的客户端**（Web 编辑器画布 UI、外部 MCP 服务端等）。

由于这两个底层通道均不对数据体积进行任何前置截断，若在参数中直接塞入大体积二进制字节（大分辨率图像、无损音频、4K 视频、3D 网格模型、权重权重张量等），将同时导致存盘文件膨胀到数百兆，并直接塞爆 WebSocket 网络帧造成编辑器前端卡死崩溃！**只要算子依赖的底层 API 允许，必须将大型二进制数据转存为文件路径或轻量 URL 引用，严禁在参数表面直接内联裸字节流**。

关于 `Parameter(serializable=False)`（参见 [参数核心属性](parameters.md#parameter-attributes)）：
它**仅能控制第一条通道**（让参数不参与磁盘工作流存盘，适用于驱动句柄、已打开的文件指针和大型临时缓存），但**对第二条通道完全无效**——该参数值依然会被全量广播发送给所有前端 WebSocket 客户端！对于 WebSocket 通道，**没有任何单独的参数级关闭开关，将参数本身保持为轻量字符串是你唯一的调控手段**。

!!! warning "牢记：始终保持参数值为轻量引用"

    `griptape.artifacts.BlobArtifact` 会直接持有全量裸二进制字节，而旧版的 `ImageArtifact` 与 `AudioArtifact` 都是它的直接子类——因此若在参数声明中错误使用了这些旧类型，整个大型媒体文件的全部二进制流不仅会直接在 WebSocket 中疯狂轰炸前端画布，还会把存盘文件塞爆。
    
    请务必采用 **`ImageUrlArtifact` / `AudioUrlArtifact`**（官方封装的 `ParameterImage` / `ParameterAudio` 快捷类已在底层强制锁定此规范——详见 [参数辅助构造类指南](parameters.md#parameterimage-recommended-for-image-parameters)）。无论背后的源素材体积多大，它们在参数中永远只占用一个极短的轻量 URL 字符串。

---

## 模块导入最佳实践 (Import Best Practices)

**严禁在函数或方法体内编写局部延迟导入（Lazy Import），必须统一置于模块文件顶层：**

❌ **反面教材（散落隐藏导入）：**

```python
def _get_image_data(self, image_artifact):
    try:
        from PIL import Image  # 严禁这样做
        from io import BytesIO
        img = Image.open(BytesIO(image_bytes))
```

✅ **推荐规范（顶层标准化声明）：**

```python
# 文件最顶层
from PIL import Image
from io import BytesIO


def _get_image_data(self, image_artifact):
    img = Image.open(BytesIO(image_bytes))
```

**工程收益：**

- 外部依赖一览无余，易于工程审计；
- 杜绝每次函数调用时无谓的全局模块表检索开销；
- 严格遵循 Python 官方 PEP 8 风格指南；
- 在模块装载初期即可极早暴露缺少依赖的缺陷，避免运行中途突发崩溃；
- 保障现代 IDE 与静态分析器的精准智能补全。

**例外场景**：仅在接入某些纯**可选安装**的大型可选扩展库时，允许在 `process()` 中通过 `try...except ImportError` 提供温和的安装引导提示：

```python
def process(self) -> None:
    try:
        from huggingface_hub import HfApi
    except ImportError:
        error_msg = "检测到未安装可选依赖 huggingface_hub，请执行 pip install huggingface_hub 进行安装"
        self.parameter_output_values["output"] = None
        raise ImportError(error_msg)
```

---

### 标准导入分组次序 (Import Organization)

遵循官方 PEP 8 规范，按三段式分组排版，组间以单个空行分隔：

```python
# 1. Python 原生标准库
import base64
import logging
from typing import Any

# 2. 第三方开源依赖库
import requests
from PIL import Image

# 3. Griptape Nodes 核心包与本地模块
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes
```

---

### 第三方库静态类型检查标注指南 (Type Checking for Third-Party Libraries)

在导入未提供类型存根的外部库时，可能遭遇类型检查器报错，请根据具体原因精确压制：

#### 场景 1：库已本地安装，但缺失类型存根 (`type stubs`)

适用于安装了但官方没有发布 `py.typed` 或 `.pyi` 的库（如 `sklearn`、`ultralytics`、`supervision`）：

```python
from sklearn.cluster import KMeans  # type: ignore[import-untyped]
from ultralytics import YOLO  # type: ignore[import-untyped]
from supervision import Detections  # type: ignore[import-untyped]
```

#### 场景 2：该库仅在运行时引入，CI 静态检查环境并未预装

针对特殊的工业级计算扩展（如 `color-matcher` 等特定域处理库）：

```python
from color_matcher import ColorMatcher  # type: ignore[reportMissingImports]
from color_matcher.normalizations import norm_img_to_uint8  # type: ignore[reportMissingImports]
```

| 错误类型标识 | 注释压制语法 | 适用判定标准 |
| :--- | :--- | :--- |
| `import-untyped` | `# type: ignore[import-untyped]` | 本地已正确安装，但上游作者未打包类型存根文件 |
| `reportMissingImports` | `# type: ignore[reportMissingImports]` | 仅在生产运行沙盒存在，CI 静态类型扫描环境未安装 |

---

## 优雅控制函数参数入参数量 (Function Parameter Management)

当私有计算辅助函数的形参过多（超过 5 个）时，请使用 `dataclass` 进行结构化封装：

❌ **反面教材（难以维护的长参数列表）：**

```python
def process_bbox(self, x: int, y: int, width: int, height: int,
                 dilation_percent: float, img_width: int, img_height: int):
    # 处理逻辑
```

✅ **推荐规范（强类型数据载体 Dataclass）：**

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
    # 通过 bbox.x, bbox.y 访问，具备极佳的可读性与重构安全性
```

---

## 代码质量、Lint 检查与常见陷阱 (Code Quality)

- **行尾空白清理**：清理所有行末无意义的空白字符（包括纯空行）；
- **统一缩进**：严格采用 4 个空格缩进，严禁混入制表符 Tab；
- **单行长度约束**：建议每行保持在 120 字符以内；
- **杜绝滥建包骨架**：只有在真正需要对外广播包命名空间时才创建 `__init__.py`，切勿到处盲目堆砌空文件；
- **避免将未跟踪文件残留在本地仓库**：全量 Lint/Type 检查会扫描未加入版本控制的脏文件，提交前请务必确认工作区干净。

### ⚠️ 重中之重警示：`parent_container_name` 严禁与 `parent_element_name` 混淆！

这两个属性在命名上高度形似，但其底层逻辑有着天壤之别：
- **`parent_container_name`** 专用于 `ParameterContainer`（`ParameterList`、`ParameterDictionary`），代表**数据的物理所有权与生命周期管理**；
- **`parent_element_name`** 专用于 `ParameterGroup`，仅用于前端面板上的**可折叠折叠框排版展示**。

若错误地将 `parent_container_name` 指向了折叠组，参数会在界面上脱壳、无法被组收纳、且在**工作流保存并重新加载时被反序列化器永久丢弃静默抹除**！

---

## 工业级异常防御体系 (Production Error Handling)

### 1. 全面健壮的前置校验 (`validate_before_node_run`)

在算子真正触发密集计算前，拦截一切由于前置输入不齐备导致的缺陷：

```python
def validate_before_node_run(self) -> list[Exception] | None:
    """在节点运行前执行深度参数静态校验。"""
    exceptions = []

    model = self.get_parameter_value("model")
    if model == "advanced":
        images = self.get_parameter_list_value("images") or []
        if len(images) > MAX_IMAGES:
            exceptions.append(ValueError(f"{self.name}: 当前模式允许最多接入 {MAX_IMAGES} 张图片，当前接入了 {len(images)} 张"))

    return exceptions if exceptions else None
```

### 2. 拓扑连线契约校验范式 (Connection Validation)

针对需要强依赖多条控制连线的复合算子（例如循环迭代节点）：

```python
def _validate_iterative_connections(self) -> list[Exception]:
    """校验执行循环所需的成对拓扑连线是否全部就绪。"""
    errors = []
    node_type = self._get_base_node_type_name()

    # 检查循环体单步控制流连线
    if not _outgoing_connection_exists(self.name, self.exec_out.name):
        errors.append(
            Exception(
                f"{self.name}: 缺少来自 'On Each Item' 的必要控制流输出连线。"
                f"【必须采取的修复操作】：请将 {node_type} Start 节点的输出连线拉至循环体内部的首个处理节点上。"
            )
        )

    # 检查是否与配对的循环终止节点绑定
    if self.end_node is None:
        errors.append(
            Exception(
                f"{self.name}: 缺少循环配对绑定连线。"
                f"【必须采取的修复操作】：请将 {node_type} Start 的 'Loop End Node' 端口连接至对应的 {node_type} End 节点。"
            )
        )

    return errors
```

**核心准则**：错误报错不仅要指明“什么地方坏了”，更要**向用户提供明确、手把手可执行的操作引导**。

### 3. 安全默认值兜底范式 (Safe Defaults Pattern)

在发生任何预期外崩溃抛出异常前，必须无条件将所有输出端口赋予安全、中性的初始默认值，防止下游连线节点接收到上一轮计算残留的“脏数据”：

```python
def _set_safe_defaults(self) -> None:
    """为所有输出端口重置安全兜底值。"""
    self.parameter_output_values["result"] = None
    self.parameter_output_values["status"] = "error"
    self.parameter_output_values["count"] = 0


def process(self) -> None:
    try:
        result = process_data()
        self.parameter_output_values["result"] = result
    except Exception as e:
        # 抛出异常前执行兜底重置
        self._set_safe_defaults()
        raise RuntimeError(f"数据计算失败: {str(e)}") from e
```

---

## 生产级日志安全与脱敏规范 (Logging Best Practices)

### 1. 防御性日志包装器 (Safe Logging)

防止日志组件因格式化异常反客为主打断节点正常算力：

```python
from contextlib import suppress
import logging

logger = logging.getLogger(__name__)


def _log(self, message: str) -> None:
    """使用静默上下文保护日志输出，防止日志打印异常中断主流程。"""
    with suppress(Exception):
        logger.info(message)
```

### 2. 敏感数据与巨型载荷自动脱敏 (Request Sanitization)

向日志输出请求报文时，必须自动裁剪长文本提示词并**剥离庞大的 Base64 字节流**：

```python
from copy import deepcopy
import json

PROMPT_TRUNCATE_LENGTH = 100


def _log_request(self, payload: dict[str, Any]) -> None:
    """安全记录请求载荷，脱敏敏感字段并截断巨幅载荷。"""
    with suppress(Exception):
        sanitized_payload = deepcopy(payload)

        # 截断过长 Prompt 避免日志刷屏
        prompt = sanitized_payload.get("prompt", "")
        if len(prompt) > PROMPT_TRUNCATE_LENGTH:
            sanitized_payload["prompt"] = prompt[:PROMPT_TRUNCATE_LENGTH] + "..."

        # 脱敏并精简 Base64 图像流
        if "image" in sanitized_payload:
            image_data = sanitized_payload["image"]
            if isinstance(image_data, str) and image_data.startswith("data:image/"):
                parts = image_data.split(",", 1)
                header = parts[0] if parts else "data:image/"
                b64_len = len(parts[1]) if len(parts) > 1 else 0
                sanitized_payload["image"] = f"{header},<base64 字节流已自动脱敏，长度={b64_len}>"

        self._log(f"发出的请求载荷摘要: {json.dumps(sanitized_payload, indent=2, ensure_ascii=False)}")
```
