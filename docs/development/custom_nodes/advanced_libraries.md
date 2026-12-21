# 高级节点库 (Advanced Libraries) {: #advanced-libraries }

大多数节点库只需通过其 `griptape_nodes_library.json` 清单文件即可完整描述：引擎读取该清单，导入其中指定的节点模块，并注册这些类。**高级节点库 (advanced library)** 是一个可选的 Python 类，允许您的节点库在其自身生命周期的各个时间点运行代码：在节点加载之前、节点加载之后，以及节点库注销之前。它还可以将需要代表您的节点库注册的项交给引擎：请求处理程序、分发后钩子 (post-dispatch hooks) 以及事件监听器。

本页面是该类的编写者参考指南。有关清单文件本身（元数据、分类、声明、依赖项管理）的信息，请参阅[编写节点库 (Authoring Libraries)](authoring_libraries.md)。

## 我需要编写一个吗？ (Should I write one?) {: #should-i-write-one }

**在以下情况下您不需要编写**：您的节点库只是由一组固定的节点类组成，且这些类所在的源文件可以直接列在清单中。这是最常见的情况，除了节点本身之外不需要编写额外的 Python 代码。

**在以下情况下请编写一个**——如果您需要：

- **在节点库加载和卸载时获取或释放进程级资源**：GPU 上下文、原生 SDK 的 Python 绑定、后台线程、连接池。
- **注册未在清单中列出的节点类型**，因为节点集合是由数据驱动或动态生成的。请参阅[无需在清单中列出即可注册节点类型](#registering-node-types-without-listing-them-in-the-manifest)。
- **提供归您的节点库所有的请求类型服务**，以便其他节点库和节点可以调用它。请参阅 [`get_request_handlers`](#get_request_handlers)。
- **通过引擎的 MCP 服务器为 AI 智能体提供适用于您产品的工具**，例如列出或启动渲染任务。请参阅 [`get_mcp_tools`](#get_mcp_tools)。
- **在引擎处理完其自身拥有的请求后做出响应**，例如每次保存工作流时运行您自己的步骤。请参阅 [`get_post_dispatch_hooks`](#get_post_dispatch_hooks)。
- **监控工作流运行的每一个节点**（包括群组和循环内部的节点）：记录每个节点何时开始以及如何结束、对其进行计时，或者将其发送到您自己的监控系统。请参阅 [`get_execution_event_listeners`](#get_execution_event_listeners) 和[计时示例](#example-a-library-that-times-every-node-run)。
- **对引擎进程中发生的事件做出响应**，例如设置发生更改。请参阅 [`get_app_event_listeners`](#get_app_event_listeners)。
- **为引擎请求类型注册竞争提供程序**，例如工作流发布程序。请参阅[发布 (Publishing)](../../guides/publishing.md)。
- **阻止工作流运行**，当该工作流或其周围的图违反了只有您的节点库知晓的规则时。请参阅 [`validate_flow_before_run`](#validate_flow_before_run)。

## 配置与接入 (Wiring one up) {: #wiring-one-up }

在清单中使用 `advanced_library_path` 指向一个 Python 文件（路径相对于清单文件）：

```json
{
  "name": "My Library",
  "advanced_library_path": "advanced_library.py",
  "nodes": []
}
```

然后在该文件中继承 `AdvancedNodeLibrary`，并仅重写您需要的钩子。每个钩子都有默认的空操作 (no-op) 实现：

```python
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary


class MyLibrary(AdvancedNodeLibrary):
    def after_library_nodes_loaded(self, library_data, library) -> None:
        print(f"Loaded {len(library.get_registered_nodes())} nodes")
```

引擎查找和构建您的类遵循三条规则。违反任何一条都会导致整个节点库加载失败，因此务必了解：

- **该类必须定义在那个文件中。** 引擎会扫描该模块，寻找 `__module__` 与刚刚导入的模块相匹配的 `AdvancedNodeLibrary` 子类。*导入*到该文件中的子类会被跳过。如果您希望将实现放在某个包中，请在清单所指定的文件中继承它。
- **第一个匹配项优先。** 引擎会按模块顺序选取找到的第一个符合条件的子类并停止搜索。请仅定义一个子类以避免歧义。
- **`__init__` 不能有必填参数。** 引擎在实例化您的类时不会传入任何参数。请在 `__init__` 或各个钩子中推导出您所需的任何状态。

如果模块导入失败、不包含符合条件的子类或无法实例化，该节点库会被标记为 `UNUSABLE`，注册失败，并且编辑器会显示带有底层错误信息的 `AdvancedLibraryLoadFailureProblem`。

## 加载顺序 (The load sequence) {: #the-load-sequence }

理解每个钩子所处的位置，是让钩子正常工作与悄无声息地失效之间的关键区别。注册一个节点库会按顺序执行以下步骤：

| 步骤 | 引擎执行的操作                                                      |
| ---- | ------------------------------------------------------------------- |
| 1    | 解析并验证 `griptape_nodes_library.json`                            |
| 2    | 将节点库目录及其虚拟环境 (venv) 的 site-packages 添加到 `sys.path`  |
| 3    | 导入您的高级节点库模块并实例化您的类                                |
| 4    | 在 `LibraryRegistry` 中注册 `Library`                               |
| 5    | 持久化清单声明的所有节点库设置                                      |
| 6    | **调用 `before_library_nodes_loaded`**                              |
| 7    | 遍历 `library_data.nodes`，注册每个节点类型                         |
| 8    | 注册清单中的小组件 (widgets)                                        |
| 9    | **调用 `after_library_nodes_loaded`**                               |
| 10   | **调用 `get_request_handlers`** 并注册其返回的内容                  |
| 11   | **调用 `get_mcp_tools`** 并暴露其返回的内容                         |
| 12   | **调用 `get_post_dispatch_hooks`** 并注册其返回的内容               |
| 13   | **调用 `get_execution_event_listeners`** 并将其注册                 |
| 14   | **调用 `get_app_event_listeners`** 并将其注册                       |
| 15   | 计算节点库健康度 (fitness) 并将节点库标记为 `LOADED`                |

有两个重要结论需要牢记：

- 您的类在节点库注册（步骤 4）之前就已经存在（步骤 3），因此 `__init__` 无法在 `LibraryRegistry` 中查找自身。
- 步骤 7 在步骤 6 运行*之后*才读取 `library_data.nodes`，这正是动态注册能够实现的原因。

注销过程则按相反的逻辑运行：

| 步骤 | 引擎执行的操作                                                       |
| ---- | -------------------------------------------------------------------- |
| 1    | **调用 `before_library_unregistered`**                               |
| 2    | 移除节点库的应用和执行事件监听器及其分发钩子                         |
| 3    | 移除其注册的请求处理程序以及暴露的 MCP 工具                          |
| 4    | 注销节点库的小组件                                                   |
| 5    | 从 `LibraryRegistry` 中移除该节点库                                  |

## 钩子详解 (The hooks) {: #the-hooks }

### `before_library_nodes_loaded` {: #before_library_nodes_loaded }

```python
def before_library_nodes_loaded(self, library_data: LibrarySchema, library: Library) -> None: ...
```

在您的节点库注册之后、任何节点类型注册之前运行。使用它来设置节点导入所依赖的前置条件，或向 `library_data.nodes` 添加节点定义。

`library_data` 是 `Library` 所持有的实时 `LibrarySchema` 对象，而非副本。在此处修改它会改变引擎在步骤 7 中加载的内容以及随后报告的内容。

如果此钩子引发异常，引擎会记录一个 `BeforeLibraryCallbackProblem` 并**继续加载**。节点库最终会处于 `FLAWED`（有缺陷）状态而非完全失败，因此损坏的钩子会产生一个节点可以工作但前置设置未运行的节点库。请勿盲目依赖它一定已成功执行。

### `after_library_nodes_loaded` {: #after_library_nodes_loaded }

```python
def after_library_nodes_loaded(self, library_data: LibrarySchema, library: Library) -> None: ...
```

在清单中的每个节点类型都注册完毕后运行一次。此时 `library.get_registered_nodes()` 会返回完整列表，因此需要查看完整节点库的工作应在此处进行。

这里也是您通过 `LibraryManager.on_register_event_handler()` 注册竞争提供程序事件处理程序的地方，节点库正是通过这种方式将自身声明为工作流发布程序的。

错误处理方式与 before 钩子相同：记录一个 `AfterLibraryCallbackProblem` 并继续加载。

### `before_library_unregistered` {: #before_library_unregistered }

```python
def before_library_unregistered(self, library_data: LibrarySchema, library: Library) -> None: ...
```

在引擎销毁任何内容之前运行，因此在它执行期间，您的监听器和处理程序仍然处于已注册状态。使用它来释放您在加载时获取的资源：原生绑定、GPU 上下文、后台线程、连接池。

此处的错误会被**记录到日志并吞掉**。无论如何注销都会继续进行，因此失败的清理逻辑不会卡死引擎。但反过来，如果您未能成功释放某个资源，它会悄无声息地发生泄漏。

### `get_request_handlers` {: #get_request_handlers }

```python
def get_request_handlers(self) -> list[tuple[type[RequestPayload], Callable]]: ...
```

返回 `(request_type, handler)` 对，引擎会代表您进行注册，并在您的节点库卸载时自动注销。同步和异步处理程序均可工作。节点库正是通过这种方式暴露一项可供其自身节点、其他节点库和外部客户端调用的服务。

需要构建三个部分。要结合上下文查看全部内容，请参阅[完整示例](#example-a-library-that-serves-a-request-type)。

**1. 定义有效负载 (Payloads)。** 一个请求类型和至少一个结果类型，每个都是向 `PayloadRegistry` 注册的 dataclass，以便可以通过名称在 WebSocket 和 MCP 接口上进行解析：

```python
@dataclass
@PayloadRegistry.register
class ConvertColorspaceRequest(RequestPayload):
    color: tuple[float, float, float]
    source: str
    target: str


@dataclass
@PayloadRegistry.register
class ConvertColorspaceResultSuccess(WorkflowNotAlteredMixin, ResultPayloadSuccess):
    color: tuple[float, float, float]


@dataclass
@PayloadRegistry.register
class ConvertColorspaceResultFailure(WorkflowNotAlteredMixin, ResultPayloadFailure):
    pass
```

将它们放在独立的模块中，供您的高级节点库和节点共同导入。在任意一方加载时，节点库目录都已经在 `sys.path` 中，因此简单的 `import colorspace_events` 即可解析，并且两个文件会获得同一个模块对象，进而获得相同的有效负载类。请为该模块起一个独特的名称：每个节点库目录都会进入同一个 `sys.path`，因此命名为 `events.py` 会有解析到其他节点库文件的风险。

携带参数值（例如工件 artifact）的字段必须使用来自 `griptape_nodes.serialization.values` 的 `Value` 进行类型注解（`image: Value`），以便在另一个引擎进程中读回时保持相同类型。客户端（例如编辑器）会将其作为纯 JSON 接收。如果字段持有的值无法用 JSON 表示，则会发送失败。

**2. 从钩子返回配对。**

```python
def get_request_handlers(self) -> list[tuple[type[RequestPayload], Callable]]:
    return [(ConvertColorspaceRequest, self._handle_convert_colorspace)]
```

请使用不带参数的裸 `Callable` 来注解返回值。基类声明的是 `Callable[[RequestPayload], ResultPayload]`，而使用具体请求类型注解的处理程序无法赋值给它，因为参数类型是逆变的 (contravariant)。保持处理程序自身类型注解的精确性，比严格匹配基类签名更有价值。

**3. 分发请求。** 编排器 (orchestrator) 进程中的任何调用方都可以通过普通事件总线发送该请求并取回您的结果：

```python
result = GriptapeNodes.handle_request(ConvertColorspaceRequest(color=(1.0, 0.0, 0.0), source="rgb", target="hsv"))
if result.failed():
    msg = f"Attempted to convert a color in '{self.name}'. Failed because {result.result_details}"
    raise RuntimeError(msg)

success = cast("ConvertColorspaceResultSuccess", result)
```

调用方需遵守两条规则：

- **从 `process` 中分发，切勿从 `__init__` 中分发。** 发送请求的节点构造函数可能会与等待引擎启动的处理程序发生死锁。
- **始终处理失败情况。** 提供该服务的节点库可能未安装、加载失败或已被卸载。在这些情况下，该请求根本没有对应的处理程序，引擎会返回一个通用的失败结果，而非您的节点库定义的失败类型。在收窄转换为成功类型之前，请先检查 `result.failed()`。

该机制的限制条件：

- **您的节点库必须拥有该请求类型。** 请在您自己的包中定义 `RequestPayload` 子类。
- **每种请求类型在整个引擎范围内只能有一个处理程序。** 注册已有处理程序的类型会引发异常，并表现为 `RequestHandlerRegistrationProblem`。对于多个节点库相互竞争、由调用方按名称挑选其一的请求类型，请改在 `after_library_nodes_loaded` 中使用 `LibraryManager.on_register_event_handler()`。
- **按进程注册。** 每个节点库都会在编排器上加载，因此其处理程序始终服务于在那里分发的请求。节点在工作进程 (worker) 中执行的节点库也会在该工作进程中加载并注册其自己的副本；两个进程都不会将处理程序请求转发给对方。请参阅[使用工作进程隔离节点 (Node Isolation with Workers)](node_isolation_with_workers.md)。

其他代码可以使用 `library.get_registered_request_handler_types()` 发现已加载节点库所暴露的请求类型，然后使用 `dataclasses.fields()` 和 `typing.get_type_hints()` 检查每个类型。

### `get_mcp_tools` {: #get_mcp_tools }

```python
def get_mcp_tools(self) -> list[MCPTool]: ...
```

返回要在引擎的 MCP 服务器上作为工具提供给 AI 智能体的请求类型（Claude Code 和 Cursor 等外部客户端会连接到该服务器）。每个工具都是您的节点库已经通过 [`get_request_handlers`](#get_request_handlers) 提供服务的请求，因此来自智能体的调用会像任何其他请求一样运行您的处理程序。

```python
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary, MCPTool


class RenderLibrary(AdvancedNodeLibrary):
    def get_request_handlers(self):
        return [
            (ListRendersRequest, self._handle_list_renders),
            (StartRenderRequest, self._handle_start_render),
        ]

    def get_mcp_tools(self) -> list[MCPTool]:
        return [
            MCPTool(ListRendersRequest, read_only=True),
            MCPTool(StartRenderRequest),
        ]
```

智能体会以请求的名称看到该工具。它会读取请求的文档字符串 (docstring) 来了解该工具的用途，并读取其字段来了解要发送的内容，因此请面向从未见过您产品的智能体编写文档字符串。对于仅读取状态的工具，请设置 `read_only=True`。客户端会利用此标志跳过调用前向用户确认的步骤。

在编辑器中，您的节点库会显示在聊天侧边栏 **MCP servers** 下拉菜单的 **Libraries** 下方，因此用户无需任何设置即可将您的工具提供给内置智能体。在调用任何未设置 `read_only=True` 的工具之前，智能体都会先询问用户。

您的工具不会混入引擎自身的地址中，因此不使用您产品的智能体不必加载它们。当服务器位于默认地址 `http://localhost:8125/mcp/` 时：

| 地址                                  | 提供的工具                               |
| ------------------------------------- | ---------------------------------------- |
| `/mcp/libraries/<slug>/`              | 仅您的节点库的工具                       |
| `/mcp/?libraries=<slug>,<other slug>` | 引擎的工具加上指定节点库的工具           |

`<slug>` 是您的节点库名称的小写形式，其中连续的空格和标点符号会被替换为单个下划线，例如 "Render Library" 会变成 `render_library`。请参阅[连接外部 MCP 客户端 (Connect External MCP Clients)](../../guides/mcp/external_clients.md#library-tools)。

该机制的限制条件：

- **仅暴露您实际处理的请求。** 每个请求类型都必须同时来自 `get_request_handlers`。违反此规则的工具或不是 `MCPTool` 的条目会被报告为 `MCPToolRegistrationProblem`，并且您的所有工具都不会被暴露。
- **使用 Pydantic 可以描述的字段。** 输入模式 (schema) 由 Pydantic 生成，因此使用任意自定义类标注类型的字段没有对应的模式。这种情况也会以同样的方式报告错误。
- **同名工具以先出现者为准。** 如果某个请求与引擎自带的工具同名，组合地址会提供引擎的工具。如果同一地址上的两个节点库共享同一个工具名称，则在 `?libraries=` 中排在前面的节点库优先。

### `get_post_dispatch_hooks` {: #get_post_dispatch_hooks }

```python
def get_post_dispatch_hooks(self) -> list[tuple[type[RequestPayload], Callable]]: ...
```

返回 `(request_type, callback)` 对，引擎会代表您进行注册，并在您的节点库卸载时注销。当引擎自身针对该请求类型的处理程序产生结果后，您的回调函数会被调用并传入 `(request, result)`。当引擎处理某个不属于该节点库所有的请求类型时，节点库可以通过这种方式运行自己的后续步骤，例如追加审计日志、向聊天频道发送消息或触发导出操作。

它是 [`get_request_handlers`](#get_request_handlers) 的镜像机制，两者的区别在于所有权：

|                      | `get_request_handlers`       | `get_post_dispatch_hooks`                  |
| -------------------- | ---------------------------- | ------------------------------------------ |
| 是否声明拥有请求类型 | 是，全引擎唯一处理程序       | 否，任意数量的节点库都可以挂载同一请求类型 |
| 运行时机             | *替代*引擎处理程序           | 在引擎处理程序产生结果*之后*               |
| 能否改变结果         | 它**本身就是**结果           | 否，仅用于通知                             |

正因为如此，您可以挂载 `SaveWorkflowRequest`——该请求已归 `WorkflowManager` 所有，如果使用 `get_request_handlers` 则无法声明其所有权。

同步和异步回调函数均可工作。从钩子返回配对即可：

```python
def get_post_dispatch_hooks(self):
    return [(SaveWorkflowRequest, self._on_workflow_saved)]


async def _on_workflow_saved(self, request: RequestPayload, result: ResultPayload) -> None:
    if not isinstance(result, SaveWorkflowResultSuccess):
        return
    await self._append_audit_line(result.file_path)
```

该机制的限制条件：

- **仅用于通知。** 返回值会被忽略，回调函数无法修改结果或使操作失败。引发异常的回调会被记录到日志中并被忽略，且不会阻止同一请求上的其他钩子运行。
- **成功和失败均会触发。** 无论结果是成功还是失败（包括因处理程序未捕获异常而合成的失败结果），回调都会触发。请像上面的示例那样根据结果类型进行分支过滤。
- **通常是分离执行的，但并非总是如此。** 只要引擎存在活动的事件循环，该钩子就会被调度为分离的任务 (detached task)，因此结果无需等待钩子完成即可到达编辑器。某些路径（例如 CLI 命令、引导工作流运行和工作线程）没有这样的事件循环，在这些路径上钩子会内联运行，并**阻塞调用方直到返回**。如果钩子可能在这些路径上触发，请保持钩子快速执行，或将耗时工作移到进程外。
- **精确类型匹配。** 为某个请求类型注册的钩子仅对该精确类型触发，绝不会对其子类触发。
- **参数只读。** 请勿修改请求或结果对象；引擎即将序列化的结果事件仍然引用着这两个对象。标记为 `omit_from_result` 的字段在您收到请求时已被清空，因此无法通过钩子读取这些字段。
- **切勿在钩子中发出引擎请求。** 引擎的操作深度和节点执行状态是进程级共享的，因此从钩子发送的请求可能会干扰仍在进行中的操作。请改做外部工作，例如 HTTP 调用或文件写入。
- **按进程注册。** 钩子注册在加载该节点库的进程的事件管理器上。节点在工作进程中执行的节点库会在两个进程中都加载，因此每个副本只能观察到其自身进程所处理的请求。请参阅[使用工作进程隔离节点 (Node Isolation with Workers)](node_isolation_with_workers.md)。
- **不保证持久化。** 进程退出时仍在进行中的钩子会被丢弃。请勿在必须保证送达的场景下使用它们。

当配对中的回调不可调用或其键不是请求类型时，该配对即属于格式错误。格式错误的配对会被报告为 `PostDispatchHookRegistrationProblem`，并停止注册列表中的其余部分，使节点库处于 `FLAWED` 状态。在错误项之前已注册的配对保持有效，并且在节点库卸载时仍会被正常移除。

### `get_execution_event_listeners` {: #get_execution_event_listeners }

```python
def get_execution_event_listeners(self) -> list[tuple[type[ExecutionPayload], Callable]]: ...
```

返回 `(event_type, callback)` 对。当 Griptape Nodes 运行工作流时，每次发生该类型的事件，都会使用该事件调用您的回调函数。引擎会在您的节点库加载时注册这些配对，并在卸载时将其移除。

|              | `get_post_dispatch_hooks` | `get_execution_event_listeners` | `get_app_event_listeners` |
| ------------ | ------------------------- | ------------------------------- | ------------------------- |
| 响应对象     | 引擎已处理的请求          | 运行期间发生的事件              | 应用程序发生的事件        |
| 调用参数     | `(request, result)`       | 事件对象                        | 事件对象                  |
| 同步或异步   | 两者皆可                  | 仅限同步                        | 两者皆可                  |
| 运行时机     | 请求处理完成之后          | 事件发生时立即运行              | 事件发生时立即运行        |

编写监听器的规则：

- **保持快速执行。** 工作流会等待您的回调返回，因此缓慢的回调会拖慢工作流。请将网络调用或写入文件等耗时工作交给后台线程处理。[计时示例](#example-a-library-that-times-every-node-run)展示了具体做法。
- **仅限同步函数。** `async` 回调会被报告为 `ExecutionEventListenerRegistrationProblem`。
- **仅用于通知。** 返回值会被忽略。如果您的回调引发异常，错误会被记录到日志中，工作流继续执行。
- **请勿修改事件对象。** 其他监听器也会收到同一个事件对象。
- **精确类型匹配。** 针对某个事件类型的监听器仅接收该精确类型，绝不会接收其子类。

当配对中的回调不可调用或其键不是执行事件类型时，该配对即属于格式错误。格式错误的配对会被报告为 `ExecutionEventListenerRegistrationProblem`，并停止注册列表中的其余部分，使节点库处于 `FLAWED` 状态。在错误项之前已注册的配对保持有效，并且在节点库卸载时仍会被正常移除。

### `get_app_event_listeners` {: #get_app_event_listeners }

```python
def get_app_event_listeners(self) -> list[tuple[type[AppPayload], Callable]]: ...
```

返回针对应用事件的 `(event_type, callback)` 对：即发生在 Griptape Nodes 自身的事件，例如设置更改时的 `ConfigChanged` 或用户切换项目时的 `CurrentProjectChanged`。例如，一个根据自身某项设置构建并缓存了 API 客户端的节点库，可以在该设置发生更改时丢弃该客户端，以便下一次节点运行时构建新的客户端：

```python
def get_app_event_listeners(self):
    return [(ConfigChanged, self._on_config_changed)]


def _on_config_changed(self, event: ConfigChanged) -> None:
    # An empty key means the whole configuration was replaced.
    if event.key in ("my_library.base_url", ""):
        self._client = None
```

回调可以是同步函数或 `async` 函数。其余规则与[执行事件监听器](#get_execution_event_listeners)相同，格式错误的配对会被报告为 `AppEventListenerRegistrationProblem`。需要注意一点：节点库是在 Griptape Nodes 启动期间加载的，因此针对 `AppInitializationComplete` 的监听器不会收到加载该节点库的那次启动事件。请将该工作放在 [`after_library_nodes_loaded`](#after_library_nodes_loaded) 中完成。

### `validate_flow_before_run` {: #validate_flow_before_run }

```python
def validate_flow_before_run(self, flow: ControlFlow, nodes: list[BaseNode]) -> list[Exception] | None: ...
```

在由用户发起的全新入口点（启动工作流，或解析单个节点）处，当每个节点自身的 `validate_before_workflow_run()` 都已运行完毕后、在该入口点的任何节点开始执行前，针对进程中已加载的每个节点库各运行一次。`nodes` 是该入口点即将运行的所有节点，而不仅仅是归您的节点库所有的节点，因此这里非常适合编写只有同时检查多个节点才有意义的规则：根据许可证限制检查节点数量、检查不能同时出现的两种节点类型、检查缺失的必需节点。`nodes` 包含嵌套在群组内部的节点。

这是本页面中唯一**不是**仅用于通知的钩子。所有其他钩子（尤其是同样监控运行过程但只能进行观察的 [`get_execution_event_listeners`](#get_execution_event_listeners)）都仅用于通知，引发异常的回调会被记录并忽略，而运行过程继续进行。但在本钩子中，返回非空列表或引发异常会**阻止工作流启动**：

```python
class LicenseLibrary(AdvancedNodeLibrary):
    def validate_flow_before_run(self, flow: ControlFlow, nodes: list[BaseNode]) -> list[Exception] | None:
        if len(nodes) > self._max_nodes_per_run:
            return [RuntimeError(f"Flow '{flow.name}' exceeds the node limit for this license.")]
        return None
```

您返回的异常会与各个节点自身的 `validate_before_workflow_run()` 所引发的异常放入同一个列表中，调用方会将它们视为验证失败，而不是已经启动然后失败的运行。

该机制的限制条件：

- **每个节点库的钩子都会运行。** 某个节点库的验证失败不会阻止引擎继续检查其余节点库——每个已注册节点库的钩子都会运行，并且所有失败都会被收集起来，这与按节点收集 `validate_before_workflow_run()` 失败的方式完全一致。用户无需先修复一个节点库的拒绝原因并重新运行，才能发现下一个问题。
- **保持快速执行。** 运行过程必须等待此钩子返回后才能开始。
- **`nodes` 包含的内容取决于入口点。** 在未指定节点的情况下启动工作流时，会传入工作流中的每一个节点，包括嵌套在群组（普通的 `BaseNodeGroup` 或 `SubflowNodeGroup`，无论嵌套多深）内部的节点——因为 `SubflowNodeGroup` 的子节点位于群组自身的 `nodes` 中，且一旦群组运行就会处于独立的子流中，如果不包含在内，仅查看顶层工作流的检查将无法看到它们。从指定节点启动工作流时，会传入该节点所在连通分量中的每一个节点，其中可能包括已经运行过且不会再次运行的上游节点。解析单个节点（`ResolveNodeRequest`）时，仅传入该节点自身的依赖链，而不包含工作流的其余部分。无论在哪种情况下，`WorkflowNode` 自身的子流都会被排除在外——因为它只有在该节点开始运行时才会被构建，无法预先检查。
- **每个全新入口点仅调用一次，连续自动执行时不会重复调用。** 子流或循环迭代的启动（例如 `ForEachGroupNode` 的循环体）属于已在入口点验证过的运行过程的自动延续，而非全新的运行，因此不会再次调用节点库钩子。

## 无需在清单中列出即可注册节点类型 (Registering node types without listing them in the manifest) {: #registering-node-types-without-listing-them-in-the-manifest }

如果您的节点集合是数据驱动的、动态生成的，或者数量庞大到手动维护清单十分繁琐，您可以在清单中保留 `"nodes": []`，并在 `before_library_nodes_loaded` 中合成节点定义。

这之所以可行，得益于[加载顺序](#the-load-sequence)中的步骤 6 和步骤 7：钩子先运行，`library_data` 正是引擎接下来要读取的同一个对象，而且 `library_data.nodes` 是一个普通的列表。

```python
class MyLibrary(AdvancedNodeLibrary):
    def before_library_nodes_loaded(self, library_data, library) -> None:
        library_data.nodes.extend(
            NodeDefinition(
                class_name=spec["class_name"],
                file_path="generated_nodes.py",
                metadata=NodeMetadata(
                    category="dynamic",
                    description=spec["description"],
                    display_name=spec["display_name"],
                ),
            )
            for spec in load_specs()
        )
```

编辑器读取的所有内容都不是直接来自清单的 `nodes` 列表。`ListNodeTypesInLibrary` 和 `GetAllInfoForLibrary` 读取的都是内存中的 `Library`，因此合成的节点类型会像显式声明的节点类型一样出现在节点面板中。分类仍然从清单中读取，因此请声明您打算合成节点所归属的每一个分类。没有任何机制会将节点的分类与已声明的分类键进行核对验证，因此分类不匹配会悄无声息地失败：节点类型可以正常注册，但编辑器没有对应的分类来归档显示它。

通过这种方式添加的定义与手写的定义毫无区别，这意味着它们继承了加载器的全部行为：延迟模块加载、即使多个类共享同一个文件也只进行一次记忆化导入、稳定的命名空间别名（以便保存的工作流、复制的节点和图像能够重建您的类所定义的值）、按节点报告问题以及正确的健康度计算。

### 节点类的来源 (Where the classes come from) {: #where-the-classes-come-from }

引擎通过导入 `NodeDefinition.file_path` 中的文件并调用 `getattr(module, class_name)` 来解析节点类型。模块级的 `__getattr__`（[PEP 562](https://peps.python.org/pep-0562/)）可以满足这一机制，因此单个文件即可在不使用任何 `class` 语句的情况下支撑起节点库中的所有节点类型：

```python
def __getattr__(name: str) -> type[DataNode]:
    spec = find_spec(name)
    if spec is None:
        msg = f"module {__name__!r} has no attribute {name!r}"
        raise AttributeError(msg)
    node_class = build_node_class(spec)
    globals()[name] = node_class  # cache: next lookup skips __getattr__
    return node_class
```

请将构建好的类缓存在模块的全局命名空间 (`globals()`) 中。对同一节点类型的两次查找必须返回同一个对象，因为引擎会缓存解析后的类，且 `isinstance` 检查会与该缓存对象进行比较。

!!! warning "构建类时请显式设置 `__module__`"

    `type(name, bases, namespace)` 不会自动为您设置当前模块。如果命名空间字典中没有 `__module__` 键，类的创建过程会从调用栈帧的全局变量中读取 `__name__`。由于 `BaseNode` 子类带有 `ABCMeta`，该调用栈帧位于标准库的 `abc` 模块内部，导致您的类最终声称自己的 `__module__ == "abc"`。

    在加载时不会有任何报错。故障会在稍后显现：重新打开已保存的工作流时会在 `__module__` 中查找 `__qualname__`，结果您的类所定义的值在读回时变成了普通数据，而不是您的类实例。请显式传入这两个属性：

    ```python
    return type(
        spec["class_name"],
        (DataNode,),
        {
            "__init__": __init__,
            "process": process,
            "__module__": __name__,
            "__qualname__": spec["class_name"],
        },
    )
    ```

### 为什么不直接注册类？ (Why not register classes directly?) {: #why-not-register-classes-directly }

`Library.register_new_node_type()` 和 `Library.register_lazy_node_type()` 是公开方法，在 `after_library_nodes_loaded` 中调用它们同样可以注册能够工作的节点类型。尽管如此，仍建议优先采用合成定义的方式，原因有二：

- **健康度 (Fitness)。** 引擎会根据步骤 7 中由清单驱动的循环来判断节点库是否加载成功。一个在清单中写着 `"nodes": []` 却在 after 钩子中注册所有节点的节点库会被评定为 `UNUSABLE`，且其注册会被报告为失败，即便那些节点类型实际上已经注册成功。
- **稳定的命名空间。** 加载器还会注册一个待处理的稳定模块加载器，以便在重新打开已保存的工作流时能够解析 `griptape_nodes.node_libraries.<library>.<file>`。直接注册类会跳过这一步，您将不得不自行处理由此引发的问题。

### 限制 (Limitations) {: #limitations }

- **声明验证仅检查清单文件。** 对 `model_usage` 和 `model_provider_usage` 引用的验证是针对从磁盘读取的清单文件运行的，因此合成节点上的这些声明永远不会被检查。错误的模型引用会在运行时而非加载时失败。
- **节点名称冲突规则仍然适用。** 合成的类名与显式声明的类名一样，都会经过跨节点库的名称冲突检查，而自动生成的名称同样很容易发生冲突。请为它们加上前缀。

## 示例 (Examples) {: #examples }

以下提供七个完整且可直接运行的节点库。将任意一个文件夹复制到您工作区的 `libraries` 目录中，通过编辑器的节点库设置进行注册，然后重启引擎即可。

### 示例：提供请求类型服务的节点库 (Example: a library that serves a request type) {: #example-a-library-that-serves-a-request-type }

一个拥有 `ConvertColorspaceRequest`、从其高级节点库提供该请求服务，并在其自身节点中调用该请求的节点库：

- [`griptape_nodes_library.json`](example_request_handler_library/griptape_nodes_library.json)：声明了一个节点和高级节点库的清单
- [`colorspace_events.py`](example_request_handler_library/colorspace_events.py)：向 `PayloadRegistry` 注册的请求和结果有效负载
- [`advanced_library.py`](example_request_handler_library/advanced_library.py)：从 `get_request_handlers` 返回处理程序并实现它
- [`nodes.py`](example_request_handler_library/nodes.py)：在 `process()` 中分发该请求并处理失败情况的节点

添加一个 **Convert Colorspace** 节点，将 `color` 设置为 `[0, 0.5, 1]`，`source` 设置为 `rgb`，`target` 设置为 `hsv`，然后运行它。现在，同一引擎中的任何其他节点库都可以发送 `ConvertColorspaceRequest` 并获得相同的计算结果。

### 示例：动态注册节点类型的节点库 (Example: a library that registers node types dynamically) {: #example-a-library-that-registers-node-types-dynamically }

一个在清单中不声明任何节点，而是从 JSON 文件动态注册四个节点类型的节点库：

- [`griptape_nodes_library.json`](example_dynamic_library/griptape_nodes_library.json)：包含 `"nodes": []` 和一个已声明分类的清单
- [`node_specs.json`](example_dynamic_library/node_specs.json)：用于派生节点集合的数据文件
- [`advanced_library.py`](example_dynamic_library/advanced_library.py)：在 `before_library_nodes_loaded` 中为每个规格合成一个 `NodeDefinition`
- [`generated_nodes.py`](example_dynamic_library/generated_nodes.py)：按需构建每个 `DataNode` 子类的模块级 `__getattr__`

您应该会看到一个包含四个节点的 **Dynamic** 分类。在 `node_specs.json` 中复用现有的 `operator` 值添加一个新条目，重启引擎后，无需修改清单或 Python 代码即可看到第五个节点出现。

### 示例：为每次节点运行计时的节点库 (Example: a library that times every node run) {: #example-a-library-that-times-every-node-run }

一个记录工作流中每个节点（包括群组和循环内部的节点）运行耗时以及每次运行结束状态的节点库：

- [`griptape_nodes_library.json`](example_node_timing_library/griptape_nodes_library.json)：声明了一个节点和高级节点库的清单
- [`advanced_library.py`](example_node_timing_library/advanced_library.py)：监听 `NodeStartProcessEvent` 和 `NodeFinishProcessEvent`，并从后台线程为每次节点运行写入一行日志
- [`nodes.py`](example_node_timing_library/nodes.py)：一个等待指定秒数的 **Wait** 节点，以便提供可供计时的对象

添加两个 **Wait** 节点，为它们设置不同的 `seconds`，将它们连接起来并运行工作流。引擎日志会为每个节点记录一行信息，例如 `Wait_1 (WaitNode) succeeded in 2.00s`。将一个 **Wait** 节点放入 **ForEach Group** 内部，每次迭代都会产生一行日志，外加群组本身的一行日志。若要将计时数据发送到其他位置，只需替换 `_on_finish` 中的日志记录调用即可；节点库的其余部分保持不变。

### 示例：记录每次节点运行输入的节点库 (Example: a library that logs the inputs of every node run) {: #example-a-library-that-logs-the-inputs-of-every-node-run }

`NodeStartProcessEvent` 包含节点的名称，但不携带任何参数值。需要获取模型、提示词或任何其他输入的节点库可以在事件到达时通过发送请求来读取它们：

- [`griptape_nodes_library.json`](example_node_inputs_library/griptape_nodes_library.json)：声明了高级节点库且不包含自身节点的清单
- [`advanced_library.py`](example_node_inputs_library/advanced_library.py)：在每次收到 `NodeStartProcessEvent` 时，列出节点的参数，保留接受输入或属性值的参数，读取每个值，并从后台线程为每次节点运行写入一个 JSON 对象

不包含任何节点的节点库也是合法的。它的 `nodes` 列表为空，但它仍然会正常加载并注册其监听器。

运行任意工作流。引擎日志会为每个带有输入的节点记录一行信息，例如：

```json
{"node_name": "Agent", "node_type": "Agent", "execution_id": "cd88...", "inputs": {"model": "claude-sonnet-5", "prompt": "Write a haiku about rain."}}
```

关于输出结果需要注意的事项：

- **记录的值是节点启动时所持有的值。** 直接在节点上输入的提示词和从上游节点连线传入的提示词都会显示为文本，因为引擎此时已经解析了连线。
- **不包含循环体内部的节点。** 循环在运行时会将循环体作为画布节点的副本进行执行。事件中指定的是画布节点名称，而画布节点仍然持有循环开始之前的值。因此，循环中的节点在每次迭代时都会记录相同的值，而不是当前迭代正在使用的元素值。循环外部的节点则能被正确记录。
- **长文本会被截断。** 超过 500 个字符的文本会被缩短，并在日志行中注明原始长度。修改 `MAX_VALUE_CHARS` 可以调整该长度阈值。
- **对象仅显示其类型。** 图像、音频片段或驱动程序会显示为其类型名称，例如 `<ImageUrlArtifact>`。
- **模型参数的名称不一定叫 `model`。** 不同的节点库可能将其命名为 `model`、`model_name` 或 `model_id`。此示例会记录所有输入参数，因此无需事先知晓具体名称。
- **提示词会写入日志。** 此示例会将完整的输入写入引擎日志。如果这对您的工作流存在安全或隐私影响，请将它们发送到您自己的存储系统中，或者排除保存敏感信息的参数。日志中的 `execution_id` 与 `NodeFinishProcessEvent` 上的 ID 一致，因此可以将该行与计时示例中同一次运行的日志行关联起来。

### 示例：遇到禁用词时取消运行的节点库 (Example: a library that cancels a run on blocked terms) {: #example-a-library-that-cancels-a-run-on-blocked-terms }

一个检查指定参数中是否包含特定词汇，并在发现时取消工作流的节点库。这是一种尽力而为 (best-effort) 的检查，而非严格的合规控制手段。提示词仍有可能到达模型提供商，且循环内部的节点永远不会被检查（这两点均在下文说明）。对于任何必须严格强制执行的规则，请使用本节末尾所示的引发异常的节点。

- [`griptape_nodes_library.json`](example_node_blocked_terms_library/griptape_nodes_library.json)：声明了高级节点库且不包含自身节点的清单
- [`advanced_library.py`](example_node_blocked_terms_library/advanced_library.py)：在每次收到 `NodeStartProcessEvent` 时，读取 `BLOCKED_TERMS_BY_PARAMETER` 中指定的参数，并在任一参数包含禁用词时为该节点所在的工作流发送 `CancelFlowRequest`

禁用词按参数名称进行设置：

```python
BLOCKED_TERMS_BY_PARAMETER = {
    "prompt": ("CONFIDENTIAL",),
}
```

- 每个键都是一个参数名称。`"prompt"` 会检查任何拥有 `prompt` 参数的节点上的该参数。
- 键 `"*"` 会检查每个节点上的所有文本输入。
- 匹配时忽略大小写。仅检查文本值。

运行一个 **Agent** 节点的提示词中包含 `CONFIDENTIAL` 的工作流。引擎日志会记录一条警告，例如 `Agent_1 contains blocked term 'CONFIDENTIAL'. Cancelled flow ControlFlow_1: CancelFlowResultSuccess`，并且该工作流在编辑器中会显示为已取消。

此示例中有三点极易出错：

- **取消操作必须在引擎的事件循环上运行。** 同步的 `GriptapeNodes.handle_request` 会在临时事件循环上运行处理程序，从而导致取消操作因 "attached to a different loop" 而失败。此示例使用 `asyncio.run_coroutine_threadsafe` 将 `GriptapeNodes.ahandle_request` 调度到引擎的事件循环上，该调用会立即返回，从而保持监听器快速执行。
- **这只会取消运行，并不会阻止节点启动。** 监听器仅用于通知，且取消请求是在节点正在启动时发出的。当取消操作生效时，节点可能已经在运行中，因此提示词仍有可能到达模型提供商。如果绝对不能发送包含禁用词的提示词，请在模型节点之前放置一个当文本包含禁用词时引发错误的节点。引发异常的节点会在下一个节点启动之前停止运行。请参阅本列表下方的代码框架。
- **不包含循环体内部的节点。** 该检查读取的是画布节点，而画布节点持有的是循环开始之前的值。如果 **ForEach** 将每个元素传入 **Agent** 的 `prompt`，包含禁用词的元素不会取消运行。此示例也不会检查列表内部的内容，因此无法检查输入给循环的列表。这是当前的限制：节点库目前还无法检查或拦截循环中的单个元素。

强制执行规则的节点会在 `process` 中引发异常，从而在下一个节点启动之前停止运行。以下代码框架包含一个文本输入，并在文本干净合规时将其原样传递出去：

```python
class BlockedTermsGate(DataNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)
        self.add_parameter(ParameterString(name="text", tooltip="Text to check", allow_output=False))
        self.add_parameter(ParameterString(name="checked_text", tooltip="The text, if it is clean", allow_input=False))

    def process(self) -> None:
        text = self.get_parameter_value("text") or ""
        for term in BLOCKED_TERMS:
            if term.lower() in text.lower():
                msg = f"Attempted to pass the text on. Failed because it contains the blocked term '{term}'."
                raise ValueError(msg)
        self.parameter_output_values["checked_text"] = text
```

将此节点连接在生成文本的节点与模型节点之间。有关引发包含更多详细信息的错误的方法，请参阅[错误处理 (Error handling)](error_handling.md)。

### 示例：检查节点输出的节点库 (Example: a library that checks node outputs) {: #example-a-library-that-checks-node-outputs }

`NodeFinishProcessEvent` 会指明运行是如何结束的，但不携带节点的任何输出值。需要查看节点生成内容的节点库可以在事件到达时通过发送请求来读取这些值。这是禁用词示例的镜像版本（禁用词示例在节点运行前检查输入）：

- [`griptape_nodes_library.json`](example_node_output_check_library/griptape_nodes_library.json)：声明了高级节点库且不包含自身节点的清单
- [`advanced_library.py`](example_node_output_check_library/advanced_library.py)：在每次收到运行成功的 `NodeFinishProcessEvent` 时，读取 `FLAGGED_TERMS_BY_PARAMETER` 中指定的参数，并在文本值包含标记词汇时记录一条警告日志

标记词汇按参数名称进行设置，方式与禁用词示例相同：

```python
FLAGGED_TERMS_BY_PARAMETER = {
    "output": ("CONFIDENTIAL",),
}
```

运行一个 **Agent** 节点回答的文本中包含 `CONFIDENTIAL` 的工作流。引擎日志会记录一条警告，例如 `Agent_1 (Agent) output 'output' contains flagged term 'CONFIDENTIAL'. execution_id=cd88...`。

关于此示例需要注意的事项：

- **它仅作报告，不会改变任何内容。** 此时节点已经运行结束，因此输出已经存在于节点上，并且可能正在流向下一个节点。若要对标记的内容采取行动，请像[禁用词示例](#example-a-library-that-cancels-a-run-on-blocked-terms)那样发送 `CancelFlowRequest`，但请预期下一个节点可能会在取消生效前启动。
- **仅检查成功的运行。** 失败或被取消的节点没有完成状态的输出。
- **输出文本不会写入日志。** 警告信息仅指明节点、参数和匹配到的词汇。如果您需要记录文本内容，可以自行添加，但请记住输出内容可能与提示词一样敏感。
- **仅检查文本。** 图像或其他对象会被跳过。
- **不包含循环体内部的节点。** 事件指定的是画布节点名称，而画布节点只有在整个循环全部结束后才会接收到最后一次迭代的输出。在循环进行期间，该检查读取到的是旧的输出值。

### 示例：阻止工作流运行的节点库 (Example: a library that blocks a flow from running) {: #example-a-library-that-blocks-a-flow-from-running }

一个完全拒绝让工作流启动的节点库，它通过磁盘上的标志文件进行切换，因此您可以在不重启引擎的情况下从终端切换通过/失败状态：

- [`griptape_nodes_library.json`](example_flow_validation_library/griptape_nodes_library.json)：声明了高级节点库且不包含自身节点的清单
- [`advanced_library.py`](example_flow_validation_library/advanced_library.py)：实现 `validate_flow_before_run`，只要标志文件存在就返回一个异常

```sh
touch /tmp/gtn_flow_validation_should_fail   # the next flow start is blocked
rm /tmp/gtn_flow_validation_should_fail      # the next flow start succeeds
```

运行任意工作流。当标志文件存在时，`StartFlowRequest` 会在任何节点运行之前失败，并且 `result_details` 会携带该示例自己的错误消息（其中指明了该节点库的名称，因为您返回或引发的异常会原封不动地传递出去）。删除该文件后，同一个工作流即可正常运行。解析单个节点（`ResolveNodeRequest`）也会以同样的方式被阻止。启动子流或循环迭代则不受任何影响——因为那些是已在入口点验证过的运行过程的自动延续，而非独立的全新入口点。
