# 传输层：连接到引擎 (Transports: Connecting into the Engine) {: #transports-connecting-into-the-engine }

Griptape Nodes 引擎是运行你工作流的程序。编辑器是与它通信的一种方式，但并非唯一方式：管线脚本、DCC 软件内部的面板、工作室监控看板或终端中的命令，都可以向引擎发送请求并读取返回结果。

**传输层 (transport)** 是外部程序用于连接引擎的通道。如果你配置过 [MCP 服务器](mcp/index.md)，你已经在那里选择过传输方式（stdio、SSE、Streamable HTTP、WebSocket）；引擎传输层是相同的概念，只是方向相反。不是由引擎向外连接到服务器，而是由你的程序向内连接到引擎。

## 选择传输层 (Choosing a transport) {: #choosing-a-transport }

| 传输层 | 访问位置 | 双向通信？ | 默认开启 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| `local_socket` | 同一台机器上的程序 | 是 | 是 | `gtn request` 命令、本地智能体与脚本 |
| `websocket_direct` | `ws://127.0.0.1:18125` | 是 | 否 | 同一台机器上的编辑器、DCC 面板、自定义前端 |
| `http_direct` | `http://127.0.0.1:18126` | 否 | 否 | 即发即忘（Fire-and-forget）脚本、Webhook、渲染农场钩子、简单网页 |
| `websocket_api` | 任何地方（通过 Griptape Cloud） | 是 | 是（当设置了 Griptape Cloud API 密钥时） | 浏览器中的编辑器驱动另一台机器上的引擎 |

几点经验法则：

- **只在同一台机器上运行？** 使用 `local_socket` 或 `websocket_direct`。数据不会离开本机。
- **只需要触发启动某项任务？** 使用 `http_direct`。任何能发送 HTTP POST 的程序都可以使用它，无需保持长连接。
- **需要获取返回结果？** 使用 `local_socket` 或 `websocket_direct`。`http_direct` 仅负责接收：它只确认你的请求已送达，而结果会通过支持发送的传输层投递（请参阅[获取返回结果](#getting-results-back)）。
- **编辑器和引擎在不同的机器上？** 使用 `websocket_api`。请参阅[编辑器如何与应用程序通信](../architecture.md#how-the-editor-reaches-the-application)。

你可以同时运行多个传输层，引擎会在所有开启的传输层上响应。

本地传输层（`local_socket`、`websocket_direct`、`http_direct`）仅在引擎拥有许可证或 Griptape Cloud API 密钥（`GT_CLOUD_API_KEY`，由 `gtn init` 设置）时才会启动。如果两者都没有，引擎会在日志中记录该传输层需要其中之一，并保持其关闭状态。

## 凭据 (Credentials) {: #credentials }

当编辑器自身的服务器位于本地回环（loopback，默认设置）时，编辑器会自动完成自身认证，无需额外设置。若绑定在非回环地址上，`/local-config.json` 会提供 `engineAccessToken: null`，因此编辑器也没有令牌可发送。本节其余内容面向你自行编写的脚本、DCC 面板和自定义前端。

连接到 `websocket_direct` 或 `http_direct` 的每个连接都必须出示凭据：引擎访问令牌（Engine Access Token）或 Griptape Cloud 连接授权（connect grant）。这能阻止浏览器中打开的网页以及其他计算机访问引擎。但它不会阻止你本机上的程序：当编辑器服务器绑定到 `127.0.0.1` 时，这台计算机上的任何程序（包括由其他用户账户运行的程序）都可以从中读取令牌。

请从编辑器的 **Settings > MCP Servers > Connect Other Apps** 获取令牌（请参阅[令牌 (Token)](mcp/external_clients.md#token)）——该令牌不仅适用于 MCP，也适用于所有传输层。

- **浏览器外部的任何客户端**（脚本、DCC 面板、自定义前端）在 WebSocket 升级（upgrade）或 HTTP 请求中将其作为 `Authorization: Bearer <token>` 标头发送。连接授权（connect grant）仅在 `http_direct` 上放入该标头：在 `websocket_direct` 上，升级请求中的连接授权专用于外部连入的其他引擎，因此普通客户端需在下文所述的 `authenticate` 帧中发送其连接授权。

- **连接到 `websocket_direct` 的浏览器**无法在 WebSocket 升级请求上设置标头，因此改为将凭据作为连接的第一帧发送：

    ```json
    {"type": "authenticate", "payload": {"credential": "<token>"}}
    ```

    引擎会回复 `{"type": "authenticated"}`，并且在此之前不会处理任何其他帧。向 `http_direct` 发送 POST 请求的浏览器不属于 WebSocket 升级，因此会像其他客户端一样发送 `Authorization` 标头。

| 凭据发送位置 | 拒绝行为 |
| :--- | :--- |
| `websocket_direct`，升级请求的 `Origin` | 当升级请求指定了非 Griptape Nodes 编辑器且未列在 `transport_allowed_origins` 中的 `Origin`（浏览器页面）时，会在检查任何凭据之前直接以 `403` 拒绝升级。不发送 `Origin` 的客户端（如脚本或 DCC 面板）不受影响。 |
| `http_direct`，`Authorization` 标头 | 凭据缺失或无效时返回 `401`（附带 `WWW-Authenticate: Bearer`）。若连接授权已过期、属于其他引擎或组织，或引擎尚无法核验，则返回 `403`。 |
| `websocket_direct`，`Authorization` 标头 | 在任何 WebSocket 打开之前直接拒绝升级：无效令牌返回 `401`，与 `http_direct` 相同原因被拒绝的连接授权返回 `403`。此处的连接授权仅允许连入的其他引擎使用：发送了连接授权的客户端如果发送除 `identify` 帧以外的任何内容，连接将以 `1008` 关闭。 |
| `websocket_direct`，`authenticate` 帧 | 凭据缺失、无效或被拒绝，先发送了 `authenticate` 以外的帧，或 5 秒内未发送任何帧时，连接将以 `4401` 关闭。 |
| `websocket_direct`，`authenticate` 帧 | 当引擎尚无法核验凭据时（例如在引擎向 Griptape Cloud 完成注册前收到的连接授权，或无法读取的令牌），连接将以 `1013` 关闭。请重试连接。 |

对于完全无法发送凭据的客户端，设置 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false` 可允许通过回环（loopback，包括通过本地代理或隧道）到达引擎的连接免凭据接入；通过任何其他方式到达的连接仍然需要凭据。此设置并不安全：这台计算机上的任何程序随后都可以控制引擎。下文的源（origin）检查仍然生效。

## 开启与关闭传输层 (Turning transports on and off) {: #turning-transports-on-and-off }

传输层在 `griptape_nodes_config.json` 文件的 `transports` 键下按传输层名称进行设置。只需指定你想要修改的传输层，其余传输层保持其默认值。例如，要同时开启两个直接传输层：

```json
{
    "transports": {
        "websocket_direct": {"enabled": true},
        "http_direct": {"enabled": true}
    }
}
```

修改传输层后请重启引擎。有关配置文件的存放位置和加载顺序，请参阅[引擎配置](configuration.md)。

你也可以通过环境变量使用 [`GTN_CONFIG_` 覆写机制](configuration.md#environment-variable-overrides)来设置传输层。路径依次为 `transports`、传输层名称、配置项名称，中间用双下划线连接：

```bash
GTN_CONFIG_TRANSPORTS__HTTP_DIRECT__ENABLED=true gtn
GTN_CONFIG_TRANSPORTS__WEBSOCKET_DIRECT__PORT=19125 gtn
```

`transport_allowed_origins` 是一个列表，因此与其他列表设置一样，只能在配置文件中设置。从环境变量设置的值不是列表，因此会被忽略并在日志中记录错误，同时传输层仅允许编辑器自身的源（origins）。

### 配置项 (Settings) {: #settings }

| 配置项 | 默认值 | 功能说明 |
| :--- | :--- | :--- |
| `transports.local_socket.enabled` | `true` | 提供本地套接字服务（在 Windows 上为命名管道 Named Pipe）。 |
| `transports.websocket_direct.enabled` | `false` | 提供本地 WebSocket 服务。 |
| `transports.websocket_direct.host` | `127.0.0.1` | 监听地址。 |
| `transports.websocket_direct.port` | `18125` | 监听端口。 |
| `transports.websocket_direct.advertise_url` | 无 | 当其他程序访问此引擎的地址与监听地址不同时，应使用的 `ws://` 或 `wss://` 地址（见下文）。 |
| `transports.http_direct.enabled` | `false` | 提供本地 HTTP 端点服务。 |
| `transports.http_direct.host` | `127.0.0.1` | 监听地址。 |
| `transports.http_direct.port` | `18126` | 监听端口。 |
| `transports.websocket_api.enabled` | 有 API 密钥时为 `true`，否则为 `false` | 连接到 Griptape Cloud，以便远程编辑器访问此引擎。需要 `GT_CLOUD_API_KEY`。 |
| `transport_allowed_origins` | `[]` | 除 Griptape Nodes 编辑器之外，允许从浏览器调用 `websocket_direct` 或 `http_direct` 的网页源列表。引擎的 [MCP 服务器](mcp/external_clients.md)也会拒绝不在此列表中的浏览器页面源，但由于它不发送 CORS 标头，因此任何网页都无法直接调用它。这是一个顶层设置，不嵌套在 `transports` 下。请参阅[从网页调用](#calling-from-a-web-page)。 |

当引擎在一个地址上监听、但外部通过另一个地址访问它时（例如运行在容器中、位于端口映射之后，或监听在 `0.0.0.0` 上），`advertise_url` 就非常重要。例如：`"advertise_url": "ws://render-node-12.local:18125"`。

!!! warning "除非确有需要，否则请保持默认主机地址"

    默认主机 `127.0.0.1` 仅接受来自同一台机器的连接。将 `host` 设置为 `0.0.0.0` 或网络地址会让任何能访问该端口的机器都能向你的引擎发送请求。请仅在你信任的网络上这样设置。

    即使在 `127.0.0.1` 上，你机器上运行的任何程序也都可以获取引擎访问令牌并连接到本地传输层。请仅开启你实际使用的传输层。

### 当配置项有误时 (When a setting is wrong) {: #when-a-setting-is-wrong }

引擎会在启动时检查每个传输层的设置。带有错误值（例如端口超出范围）的传输层会被**关闭**，同时引擎会记录一条警告，指明该传输层及具体问题。若 `transport_allowed_origins` 中的某个条目不是合法的源（origin）格式，该条目会被丢弃并在日志中记录错误，而传输层保持开启。其他传输层仍会正常启动。拼写错误的配置项名称或引擎无法识别的传输层名称会被忽略并记录警告。

如果在没有 Griptape Cloud API 密钥的情况下启用 `websocket_api`，它同样会保持关闭并记录警告。

引擎至少需要一个能够发送结果的传输层：`local_socket`、`websocket_direct` 或 `websocket_api`。仅靠 `http_direct` 本身是不够的。

## 发送请求 (Sending requests) {: #sending-requests }

所有传输层承载的都是相同的请求：即编辑器用于创建节点、设置参数值、运行流等操作的请求。请求是一条如下所示的 JSON 消息：

```json
{
    "type": "EventRequest",
    "payload": {
        "event_type": "EventRequest",
        "request_type": "ListFlowsInCurrentContextRequest",
        "request_id": "my-request-1",
        "response_topic": "my-app/response",
        "request": {}
    }
}
```

- `request_type` 指定请求类型名称，`request` 包含其字段。例如，带 `{}` 的 `StartFlowRequest` 会运行当前打开的流，而 `ListFlowsInCurrentContextRequest` 会列出你可以指定的其他流。
- `request_id` 是你任选的字符串。返回结果会原样带回该值，以便你将请求与结果配对。
- `response_topic` 是结果发送的目标主题。为你的程序选择一个名称并在其上监听（见下一节）。
- `open_workflow_id` 为可选项。它指明请求在哪个已打开的工作流（例如你标签页中的工作流）中运行。如果没有已打开的工作流具有该 ID，请求将以 `WorkflowNotOpenResultFailure` 失败且不执行任何操作。针对引擎本身而非特定工作流的请求会忽略 `open_workflow_id`：`EngineHeartbeatRequest`、工作流和算子库列表、`ClearAllObjectStateRequest`，以及按名称、ID 或文件打开工作流的请求（`OpenWorkflowRequest`、`SetWorkflowContextRequest`、`RunWorkflowFromRegistryRequest` 和 `RunWorkflowFromScratchRequest`）。`EnsureWorkflowAndFlowRequest` 会作用于 `open_workflow_id` 所指定的工作流，若省略该项则会新建一个工作流。作用于工作流的请求若省略了该项，则即使当前恰好只打开了一个工作流，也会以 `WorkflowNotNamedResultFailure` 失败；请使用 `open_workflow_id` 明确指定。在没有工作流时也能运作的请求（例如解析路径或列出文件夹）在省略该项时不会作用于任何工作流，此时 `{workflow_dir}` 和 `{workflow_name}` 不会被解析。另一个引擎发送的不带 `open_workflow_id` 的请求也不会作用于任何工作流。[已打开的工作流](#open-workflows)介绍了如何打开和关闭它们。在 Python 中，请将 `open_workflow_id` 传递给 `RequestClient.request` 或 `RequestClient.request_batch`。

[保留模式脚本 (Retained Mode Scripting)](../development/retained_mode.md) 介绍了如何在编辑器内部通过 Python 执行相同的操作。

### 获取返回结果 (Getting results back) {: #getting-results-back }

结果会投递到你所指定的 `response_topic` 上，发送给所有订阅了该主题的连接。在 `websocket_direct` 和 `local_socket` 上，通过发送以下消息进行订阅：

```json
{"type": "subscribe", "topic": "my-app/response", "payload": {}}
```

随后，结果会作为 `type` 为 `success_result` 或 `failure_result` 的消息送达，你的 `request_id` 位于 `payload` 内部。结果的 `open_workflow_id` 指明了该请求是在哪个已打开的工作流中运行的。该值即为你所指定的工作流 ID，或者（当你省略时）对于某次运行所发出的请求而言是该次运行自身的工作流。对于针对引擎本身而非单个工作流的请求，即使你指定了工作流 ID，该值也为 `null`。这包括 `EngineHeartbeatRequest` 以及打开、关闭、移动或删除工作流的请求（如 `OpenWorkflowRequest`、`CloseWorkflowRequest` 和 `ClearAllObjectStateRequest`）：下述事件会说明它们打开或关闭了哪个工作流，并且打开工作流的结果会在 `open_workflow` 中携带该工作流。在运行前就失败的请求（返回 `WorkflowNotOpenResultFailure` 或 `WorkflowNotNamedResultFailure`）会指明你发送的 ID（若未发送则为 `null`），以便你分辨失败针对的是你的哪个工作流。

在流运行期间，引擎还会发送执行事件：当前正在运行哪个节点、参数值的实时变化以及运行结束通知。每个事件都会在 `open_workflow_id` 中指明其所属的工作流（不属于任何工作流时为 `null`）；发布进度事件则会指明正在发布的工作流。

日志行会作为 `LogHandlerEvent` 应用事件送达。节点在运行期间记录的日志行会在 `node_name` 中指明该节点，并在应用事件的 `open_workflow_id` 中指明其所属的工作流。引擎的其他日志行不指定工作流。

当任何客户端打开或关闭工作流时，引擎会通知当前会话上的每一个连接：

- `WorkflowOpenedEvent` 在 `open_workflow` 中携带该工作流，格式与 `ListOpenWorkflowsRequest` 列出的相同。加载的工作流会在构建完成后发出通知；在此之前，只有 `ListOpenWorkflowsRequest` 和心跳会列出它，且构建失败会直接将其关闭而不发送 `WorkflowClosedEvent`。
- `WorkflowClosedEvent` 在 `workflow_id` 中指明被关闭的工作流，每关闭一个工作流发送一条（即使是由算子库重载或项目切换触发的关闭）。当某个请求为了打开新工作流而先关闭旧工作流时，关闭事件会在打开事件之前送达。保存操作不会发送这两个事件。

当已打开工作流的 `state` 发生变化时，引擎也会通知所有连接：无论是由哪个客户端编辑、保存或运行了该工作流，`WorkflowStateChangedEvent` 都会在 `workflow_id` 中指明该工作流并携带其最新的 `state`。

当 `ListOpenWorkflowsRequest` 为已打开工作流列出的任何其他信息（如名称、文件、描述、缩略图或模板标志）发生变化时，无论是由哪个请求引起的更改，`WorkflowDetailsChangedEvent` 都会在 `open_workflow` 中携带该工作流当前的状态。

### 已打开的工作流 (Open workflows) {: #open-workflows }

为每个工作流维护一个标签页的客户端可以使用以下三个请求及上述事件：

- `ListOpenWorkflowsRequest` 返回 `engine_run_id` 以及 `open_workflows` 中的已打开工作流列表，每个工作流包含其 `workflow_id`、`name`、`display_name`、`workflow_file_path`、`is_saved`、`has_active_flow`、`description`、`image`、`is_template` 和 `state`。请向用户展示 `display_name`（不唯一），并通过 `workflow_id` 寻址工作流。在建立连接时发送此请求即可找到你标签页对应的工作流。当且仅当工作流尚未保存时，`workflow_file_path` 为 `null` 且 `is_saved` 为 `false`。`image` 与工作流元数据一样指明缩略图：位于 `save_workflow_thumbnail` 情境下的文件或一个 URL。
- `state` 说明了工作流当前的状态：
    - `has_unsaved_changes` 在请求修改工作流后变为 `true`，在保存操作写入其自身文件或重命名操作移动文件后恢复为 `false`。将工作流保留在原文件上的另存为（Save As）操作会让它保持为 `true`。工作流刚打开时该值为 `false`。
    - `run_state` 在工作流运行期间（包括暂停在断点处时）为 `running`，其余时间为 `idle`。
    - `queued_run_count` 表示正在等待当前运行结束的排队运行次数。
    - `last_run_error` 说明最近一次运行失败的原因。当该次运行成功或被取消时为 `null`，并在下一次运行开始时清空。
    - `undo_label` 和 `redo_label` 指明 `UndoRequest` 和 `RedoRequest` 将撤销或恢复的操作名称，例如 "Set Parameter Value"。当没有可撤销或重做的操作时，各自为 `null`。请参阅[撤销与重做](#undo-and-redo)。
- `OpenWorkflowRequest` 按 `workflow_id` 或 `workflow_name` 打开工作流；若两者均未指定，则打开一个新的未保存工作流。`create_flow` 会为新工作流创建保存所需的顶层流，`working_directory` 则设置首次保存前文件的写入位置。对于已经打开的工作流，返回结果会设置 `already_open`（如果另一个请求仍在打开它，则等构建完成后返回）。该请求会在已打开的工作流旁打开新工作流，绝不会关闭现有工作流。它在以下情况下会失败：
    - `WorkflowNotFoundResultFailure`：未知的 ID 或名称（未保存的工作流一旦关闭或在引擎重启后就会变成未知状态）。
    - `OpenWorkflowResultFailure`：工作流文件构建失败。
    - `InvalidWorkingDirectoryResultFailure`：`working_directory` 指向了一个文件而非目录。
- `CloseWorkflowRequest` 关闭其 `workflow_id` 所指定的工作流；如果该工作流未处于打开状态，则返回结果会设置 `already_closed`。若要在标签页中切换显示另一个工作流，请先关闭当前打开的工作流，然后再打开下一个。

通过任何请求打开 Griptape 官方提供的工作流时，都会打开一个新的未保存副本，并分配其专属的 `workflow_id`。该副本首次保存时会以算子库中的文件名命名。

工作流 ID 在引擎重启前一直有效；引擎重启会改变 `ListOpenWorkflowsRequest`、`AppGetSessionRequest`、`SessionHeartbeatRequest` 和 `AppInitializationComplete` 所报告的 `engine_run_id`——当该值改变时，请丢弃你手中原有的工作流 ID。`AppInitializationComplete` 仅在引擎完成启动时发送一次，因此只有在重启期间始终保持连接的客户端（例如通过中继连接的客户端）才会收到它。连接曾断开的客户端在重新连接后应主动发送上述请求之一。每个 Worker 引擎也会发送自己的 `AppInitializationComplete`（其 `is_worker` 设为 `true`）；请忽略这些事件。

若要在连接到会话期间持续跟踪引擎状态，请在连接时发送 `AppGetSessionRequest`。它会报告 `session_id`、`engine_version`、`engine_os`、`engine_run_id` 和 `is_initializing`（在启动或重载算子库期间，只要引擎仍在加载算子库和工作流，该值就保持为 `true`）。随后请定期发送 `SessionHeartbeatRequest`。它会报告 `session_id`、`engine_run_id` 和 `is_initializing`，并在引擎未持有会话时返回失败。当 `engine_run_id` 改变时，请再次发送 `AppGetSessionRequest`，因为重启后的引擎可能运行着另一个版本。当 `session_id` 指向另一个会话时，说明引擎已不再持有你的会话。

旧版请求同样会打开和关闭工作流：

- `SetWorkflowContextRequest` 和 `RunWorkflowFromRegistryRequest` 会在已打开的工作流旁打开它们的工作流。在不启用全新状态（clean slate）的情况下，如果目标工作流已处于打开状态，`RunWorkflowFromRegistryRequest` 会失败。
- `RunWorkflowFromScratchRequest` 以及启用了 clean slate 的 `RunWorkflowFromRegistryRequest` 会从头重新启动工作流：如果工作流已打开，它们会先将其关闭。对于 Griptape 官方提供的工作流，它们只会关闭上一次 clean slate 运行所打开的副本，绝不会关闭标签页打开的副本。其他已打开的工作流保持打开状态。
- `ClearAllObjectStateRequest` 会关闭所有已打开的工作流。
- `RunWorkflowWithCurrentStateRequest` 会构建到 `open_workflow_id` 所指定的工作流中；若省略该项，则会将文件作为新工作流打开。

`RenameWorkflowRequest`、`MoveWorkflowRequest`、`DeleteWorkflowRequest`、`BranchWorkflowRequest`、`MergeWorkflowBranchRequest`、`ResetWorkflowBranchRequest`、`CompareWorkflowsRequest`、`GetWorkflowMetadataRequest`、`SetWorkflowMetadataRequest` 和 `GetWorkflowInfoRequest` 作用于它们自身所指定的已保存工作流，而不是 `open_workflow_id` 指定的工作流，因此标签页可以重命名或删除未处于打开状态的工作流。你可以通过 `workflow_id`（在重命名或移动后保持不变）或 `workflow_name`（随重命名或移动而改变）来指定目标工作流。同时提供这两者的请求除非指向同一个工作流，否则会失败。`CompareWorkflowsRequest` 以同样的方式通过 `compare_workflow_id` 或 `compare_workflow_name` 指定第二个工作流。`ImportWorkflowAsReferencedSubFlowRequest`、`SaveSubflowToWorkflowRequest`、`GetWorkflowShapeRequest`、`GetWorkflowRunCommandRequest` 和 `GetPublishOptionsRequest` 在作用于你当前打开的工作流的同时，也会指定一个已保存或已导入的工作流，并以同样的方式接受 `workflow_id`。`PublishWorkflowRequest` 发布的是 `open_workflow_id` 所指定的工作流，因此它提供的 `workflow_id` 必须是同一个。请求或结果内部的 `workflow_id` 指明该请求或结果所针对的工作流（可能并未打开，例如另存为操作创建的副本）。重命名已打开的工作流会将其保存到新文件中；重命名未打开的工作流则会移动其文件。无论哪种情况，重命名都绝不会覆盖另一个工作流的文件。`EnsureWorkflowAndFlowRequest` 以及打开、加载或保存工作流的请求，其返回结果都会携带 `open_workflow`（即操作完成后处于打开状态的工作流，格式与 `ListOpenWorkflowsRequest` 相同）。保存之后，请将其 `workflow_id` 与结果自身的 ID 进行比较：相同时，说明当前打开的工作流就是保存后的文件；不同时，说明保存操作写入了一个副本，而原工作流仍保持打开。设置了 `continue_in_copy` 的另存为（Save As）或版本化保存会将当前打开的工作流、其 `workflow_id` 及其中的所有内容切换到新文件上，并将原文件注册为一个具有新 ID 的独立工作流。此时结果的 `open_workflow` 会报告新的名称和文件。保存操作绝不会覆盖另一个已打开工作流的文件。

如果你的组织使用许可证密钥，引擎会根据你的许可证检查每个请求。许可证不允许的请求会被直接拒绝，而不会执行。

### 撤销与重做 (Undo and redo) {: #undo-and-redo }

当请求携带 `undo_group`（你任选的字符串）时，该请求就成为可撤销的。共享同一个 `undo_group` 的多个请求会作为一个整体步骤进行撤销，因此请为用户执行的每项独立操作（例如一次拖动多个节点）开启一个新的组。`undo_label` 用于为该步骤命名，例如 "Move 3 nodes"。若未提供，该步骤会以组内的第一个请求命名。

`UndoRequest` 会撤销 `open_workflow_id` 所指定工作流中的最后一个步骤，`RedoRequest` 则会将其恢复。开始一个新步骤会清空可重做的历史，任何其他修改工作流的请求也是如此，因为重做操作会在不包含该修改的情况下重建工作流。运行工作流不会清空重做历史，保持工作流原样不变的请求也不会。当工作流正在运行，或该步骤中的某个请求仍在运行时，撤销和重做都会失败。开启新步骤的请求会等待前一个步骤中的所有请求完成，因此同时编辑的两个客户端（例如编辑器和智能体）绝不会互相打断对方的步骤。绝不修改工作流的请求（例如只读查询请求）不属于任何步骤：它既不会结束某个步骤，也不会等待步骤完成。

撤销操作仅修改该步骤所更改过的节点，并将每个节点恢复到该步骤之前保存文件重新打开时的状态：

- 该步骤未更改的节点保持原样，保留其最新计算结果以及保存在内存中的任何内容（例如已加载的模型）。仅被更改了位置、大小或锁定状态的节点会在原位直接恢复。被该步骤更改过的任何其他节点则会连同其下游的所有节点一起重建，并标记为需要重新运行。节点组（Group）会与其成员一起重建。
- 由不带 `undo_group` 的请求或由运行操作所产生的更改，会随其前一个步骤一并被撤销。运行、单步调试、取消和重置运行本身绝不会成为独立的撤销步骤。
- 工作流变量保持不变。
- 每个工作流最多保留最近的 100 个步骤。关闭工作流或重启引擎会清空这些步骤。

撤销操作在修改工作流时，不会逐条发送当初修改它的那些请求的返回结果。当你所展示的工作流收到 `UndoResultSuccess` 或 `RedoResultSuccess` 时（无论是由哪个客户端发出的），请重新读取该工作流。对于设置了 `workflow_rebuilt` 的 `UndoResultFailure` 或 `RedoResultFailure`，也请同样重新读取：此时撤销未能完成，因此引擎按之前的状态重建了工作流，且其节点丢失了原有的计算结果。节点会保留其名称，参数也会保留其元素 ID（element id），因此你可以保留与之前相同的读取状态。如果你发送某项更改仅仅是为了让引擎与你界面展示的状态保持同步（例如你测量出的尺寸），则该请求不应放入任何 `undo_group` 中。请仅在该值与引擎持有的值不同时才发送，因为任何修改工作流的请求都会丢弃可重做的历史记录。

### 跟踪工作流动态 (Following a workflow) {: #following-a-workflow }

连接只会收到它所订阅主题（Topic）上的消息：

| 主题 (Topic) | 承载内容 |
| :--- | :--- |
| 你所指定的 `response_topic` | 你自己发出的请求的结果 |
| `sessions/<session_id>/clients/<client_id>/response` | 将此主题用作 `response_topic` 的客户端的结果（`gtn request` 和 `RequestClient` 默认采用此方式） |
| `sessions/<session_id>/response` | 引擎事件（如 `WorkflowOpenedEvent`）、执行事件以及 Worker 引擎发送的结果 |

`AppGetSessionRequest` 会报告 `session_id`，`EngineHeartbeatRequest` 会报告 `engine_id`。在没有会话的情况下，会话主题会改为以 `engines/<engine_id>/` 开头，而不知道会话的客户端则使用 `clients/<client_id>/response`。

会话主题承载了所有已打开工作流的执行事件。若只展示某一个工作流，请保留 `open_workflow_id` 为该工作流 ID 或为 `null` 的消息，并跳过其余消息。若还想看到其他客户端请求的结果，请将会话主题指定为你的 `response_topic`，并以同样的方式过滤结果。

## 实用示例 (Examples) {: #examples }

### 从终端发送请求 (Send a request from the terminal) {: #send-a-request-from-the-terminal }

使用 `local_socket` 最简单的方式是通过 `gtn request` 命令。对于你自己编写的脚本和应用程序，`websocket_direct` 连接起来更加简单直观。

`gtn request` 命令会通过 `local_socket` 向本机运行的引擎发送单条请求并打印结果。它会自动为你查找引擎并处理订阅，无需任何配置：

```bash
gtn request '{"request_type": "ListFlowsInCurrentContextRequest"}'
```

将请求的字段直接放在 `request_type` 旁边即可。这是在将请求写入脚本之前进行测试的最简方式，非常适合在 Shell 脚本和本地智能体中使用。

### 从管线脚本触发工作流 (Kick off a workflow from a pipeline script) {: #kick-off-a-workflow-from-a-pipeline-script }

渲染农场的作业后处理脚本、发布钩子（publish hook）或 Webhook 通常只需要发出“开始运行”的指令。开启 `http_direct` 后，只需一次 `curl` 调用即可完成（关于 `<token>`，请参阅[凭据](#credentials)）：

```bash
curl -X POST http://127.0.0.1:18126/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
        "type": "EventRequest",
        "payload": {
          "event_type": "EventRequest",
          "request_type": "StartFlowRequest",
          "request_id": "farm-job-1042",
          "response_topic": "farm/response",
          "request": {}
        }
      }'
```

引擎一旦收到请求就会立即回复 `202`：

```json
{"denials": []}
```

这会运行引擎中当前打开的流。若要运行另一个已加载的流，请使用从 `ListFlowsInCurrentContextRequest` 获取的名称，将其添加到 `request` 中，如 `{"flow_name": "..."}`。

`202` 表示**已接受 (accepted)**，而非**已完成 (finished)**。如果流无法启动，失败消息会发送到 `farm/response`；因此如果脚本需要获知最终结果，请让另一个程序通过 `websocket_direct` 或 `local_socket` 订阅 `farm/response`。

### 连接 DCC 面板或自定义前端 (Connect a DCC panel or custom frontend) {: #connect-a-dcc-panel-or-custom-frontend }

Nuke、Maya、Houdini 内部的面板或你自己的应用程序可以保持一个 `websocket_direct` 长连接，发送请求并实时接收结果和进度。下面是一个使用 `websockets` 包并在升级请求中附带[凭据](#credentials)的最小化 Python 客户端。`additional_headers` 需要 `websockets` 14 或更高版本；在 DCC 内嵌 Python 中仍很常见的旧版本请改用 `extra_headers`：

```python
import asyncio
import json

import websockets


async def main():
    async with websockets.connect(
        "ws://127.0.0.1:18125",
        additional_headers={"Authorization": "Bearer <token>"},
    ) as ws:
        await ws.send(json.dumps({"type": "subscribe", "topic": "my-panel/response", "payload": {}}))
        await ws.send(
            json.dumps(
                {
                    "type": "EventRequest",
                    "payload": {
                        "event_type": "EventRequest",
                        "request_type": "ListFlowsInCurrentContextRequest",
                        "request_id": "panel-1",
                        "response_topic": "my-panel/response",
                        "request": {},
                    },
                }
            )
        )
        async for raw in ws:
            message = json.loads(raw)
            if message.get("payload", {}).get("request_id") == "panel-1":
                print(message)
                break


asyncio.run(main())
```

请先开启 `websocket_direct`。[本地编辑器](local_editor.md)和 Griptape Nodes Desktop 均使用此传输层。Desktop 每次启动引擎时都会根据其 **Direct Engine WebSocket URL** 设置（请参阅[应用设置](desktop/app_settings.md)）来配置 `host` 和 `port`，且这些值会覆盖你的配置文件。若要自行选择主机和端口（例如监听 `0.0.0.0`），请改用 `gtn` 命令直接运行引擎。

### 从网页调用 (Calling from a web page) {: #calling-from-a-web-page }

浏览器页面（例如带有 "Run" 按钮的小型工作室监控面板）可以向 `http_direct` 发送 POST 请求。浏览器仅允许来自引擎所信任的源（origins）发起此类请求。Griptape Nodes 编辑器始终受信任；请将你自己页面的源添加到 `transport_allowed_origins` 中：

```json
{
    "transports": {
        "http_direct": {"enabled": true}
    },
    "transport_allowed_origins": ["http://localhost:3000", "https://dashboard.example.com"]
}
```

源（origin）仅由协议方案（scheme）、主机和端口组成（例如应写为 `https://dashboard.example.com`，而不是 `https://dashboard.example.com/admin/`）。不允许使用 `*`，因为这会让任何你访问的网页都能向你的引擎发送请求。任何不是纯源格式的条目（包括 `*` 或带有路径的条目）都会被排除并在日志中记录错误，因此不会放行任何请求；列表中的其余合法条目仍然生效。

在页面中，附带[凭据](#credentials)中的凭据发起调用：

```javascript
await fetch("http://127.0.0.1:18126/events", {
  method: "POST",
  headers: {"Content-Type": "application/json", "Authorization": "Bearer <token>"},
  body: JSON.stringify({
    type: "EventRequest",
    payload: {
      event_type: "EventRequest",
      request_type: "StartFlowRequest",
      request_id: "dashboard-1",
      response_topic: "dashboard/response",
      request: {},
    },
  }),
});
```

引擎会以 `403` 拒绝来自任何其他源的页面。浏览器会向页面将其报告为网络错误；浏览器的开发者工具中会显示 `403` 状态码以及放行该页面所需的配置项。浏览器外部的脚本和程序（如 `curl`）不受 `transport_allowed_origins` 的影响，但仍然需要[凭据](#credentials)中所述的凭据。

### 访问另一台机器上的引擎 (Reach an engine on another machine) {: #reach-an-engine-on-another-machine }

若要从别处的编辑器驱动工作站或服务器上的引擎，请使用 `websocket_api`。两端都会向外连接到 Griptape Cloud 并由其在中间进行中继转发，因此无需开放任何入站端口。当引擎配置了 Griptape Cloud API 密钥时，该传输层会自动开启。请参阅[架构说明](../architecture.md#editor-and-engine-on-different-machines)。

## `http_direct` 参考 (`http_direct` reference) {: #http_direct-reference }

`http_direct` 接受带 `Content-Type: application/json` 的 `POST /` 或 `POST /events` 请求。请求体必须是[发送请求](#sending-requests)中所示的完整请求消息，而不是 `gtn request` 所接受的简写形式。其他格式的请求体虽然仍会收到 `202`，但不会执行任何操作，且引擎会在日志中记录错误。

| 响应状态码 | 含义 |
| :--- | :--- |
| `202` | 已接受。响应体以 `{"denials": [...]}` 的形式列出被你的许可证拒绝的所有请求。 |
| `400` | 请求体不是合法的 JSON、不是 JSON 对象，或者是仅双向传输层才接受的 `subscribe` 消息。 |
| `401` | 凭据缺失或无效。请参阅[凭据](#credentials)。响应中会附带 `WWW-Authenticate: Bearer`。 |
| `403` | 已拒绝。页面的源不在 `transport_allowed_origins` 中；连接授权（connect grant）已过期、属于其他引擎或组织，或尚无法核验；或者你的许可证拒绝了该连接，或拒绝了消息中的每一个请求。 |
| `404` | 请求路径不是 `/` 或 `/events`。 |
| `405` | 请求方法不是 `POST`。 |
| `408` | 请求体送达耗时超过 30 秒。 |
| `413` | 请求体大于 64 MiB。 |
| `415` | `Content-Type` 不是 `application/json`。 |
| `503` | 引擎当前无法处理该请求，请稍后重试。 |

## 相关页面 (Related pages) {: #related-pages }

- [引擎配置](configuration.md)涵盖配置文件与环境变量覆写机制。
- [架构](../architecture.md)展示了编辑器、引擎和 Griptape Cloud 是如何连接的。
- [MCP](mcp/index.md) 涵盖引擎向外连接到 MCP 服务器（即反向连接）。
