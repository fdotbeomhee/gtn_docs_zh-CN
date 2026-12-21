# 使用 Worker 进行节点隔离 (Node Isolation with Workers) {: #node-isolation-with-workers }

本页是将节点库的**节点执行**隔离在专用 Python 子进程中的操作指南，从而确保节点库锁定的依赖项（`torch`、`transformers`、`diffusers`）不会与其他节点库的依赖项发生冲突。只需声明哪些重量级依赖项需要隔离，引擎就会据此路由执行；创作者无需手动选择任何设置。有关捕获执行边界错误的规则目录，请参阅[严格模式参考 (Strict Mode Reference)](strict_mode.md)。

## 术语表 (Vocabulary) {: #vocabulary }

本页中使用的几个核心术语：

- **编排器 (Orchestrator)** — Griptape Nodes 的主 Python 进程。它持有工作流图、连接、参数注册表、配置以及密钥 (Secrets)。编辑器直接与编排器通信。**所有节点库的节点类都在这里导入**，包括你的节点库。
- **Worker 子进程 (Worker subprocess)** — 运行节点库 `process` 方法的独立 Python 进程。具有执行依赖项的节点库会拥有自己专属的 Worker。Worker 通过 WebSocket 连接（**总线 (bus)**）与编排器通信。
- **`pip_dependencies` 与 `pip_dependencies_exec`** — 清单文件中的两个依赖项集合。前者是导入节点模块和构造节点所需的依赖项；后者是仅在 `process` 中需要的依赖项。
- **节点库虚拟环境 (venv) 与 `.venv-exec`** — `pip_dependencies` 安装到编排器使用的节点库虚拟环境（`<library>/.venv`）中。`pip_dependencies_exec` 安装到 `<library>/.venv-exec` 中，该环境仅在 Worker 中位于 `sys.path` 上。
- **`process` 与 `aprocess`** — 节点的执行方法。按常规方式实现 `process(self) -> ...` 即可；框架会将其包装为 `async def aprocess(self) -> None`，以便在 Worker 的事件循环上运行。严格模式规则描述的是“在 aprocess 内部”的行为，但实际上指的就是“在你编写的 `process` 方法内部”。

## 我的节点需要执行虚拟环境吗？ (Do my nodes need an execution venv?) {: #do-my-nodes-need-an-execution-venv }

问题不在于是否要隔离你的节点库，而在于某个依赖项是否*仅*在 `process` 执行阶段才需要。

**在 `pip_dependencies_exec` 中声明**节点在 `process` 内部导入的重量级机器学习包：`torch`、`transformers`、`diffusers`、`accelerate`、`peft`、`controlnet-aux` 以及自定义 CUDA wheel 包。这些正是容易与其他节点库发生冲突的锁定版本，将它们排除在编排器的导入路径之外正是此机制的核心目的。

**保留在 `pip_dependencies` 中**的是导入节点模块和构造节点所需的一切：节点文件在模块作用域导入的包、`Parameter` 默认值或特征 (Trait) 触及的内容，以及值钩子调用的任何内容。编排器会安装此集合，编辑器、工作流加载和参数行为都依赖于它。请保持其轻量。

未声明 `pip_dependencies_exec` 的节点库完全属于编辑时库，直接在编排器中运行，没有 Worker 进程，也没有序列化开销。声明该集合即可换取依赖项隔离，代价则是下文所述的跨进程边界开销。

这种拆分取决于对你自身代码的判断，而非性能调节旋钮。如果某个包在节点文件的模块作用域中被导入，那么无论你意愿如何，它都是编辑时依赖项：没有它，编排器就无法导入该模块。

## 如何声明执行依赖项 (How to declare execution dependencies) {: #how-to-declare-execution-dependencies }

这两个集合都位于 `griptape-nodes-library.json` 的 `metadata.dependencies` 下：

```json
{
    "name": "My Library",
    "library_schema_version": "0.14.0",
    "metadata": {
        "author": "<Your Name>",
        "description": "<Description>",
        "library_version": "0.1.0",
        "engine_version": "0.85.0",
        "tags": ["AI", "Custom"],
        "dependencies": {
            "pip_dependencies": [
                "pillow==11.0.0"
            ],
            "pip_dependencies_exec": [
                "torch==2.4.1",
                "transformers==4.45.2"
            ],
            "pip_install_flags": [
                "--extra-index-url",
                "https://download.pytorch.org/whl/cu121"
            ]
        }
    },
    "categories": [],
    "nodes": []
}
```

只有锁定具体的 wheel 版本，隔离机制才能提供确定的环境控制。宽松的 `torch>=2.0` 会解析为 pip 找到的任何版本，从而导致开发者机器与用户机器之间出现环境漂移。请锁定 `torch==2.4.1`，而非 `torch>=2.0`。`pip_install_flags` 会同时应用于两次安装，是传入索引 URL 及安装过程中合理所需的其他参数的通道。

模式定义请参阅 `library_registry.py` 中的 [`Dependencies`](https://github.com/griptape-ai/griptape-nodes-engine/blob/main/src/griptape_nodes/node_library/library_registry.py)。

较旧的 `worker_mode_compatibility` 和 `suggested_worker_mode` 声明仍然可以解析，因此现有的清单文件不会加载失败，但这两个字段均不再影响节点库中节点的执行位置。可在方便时将其移除。

## 编排器仍为你的节点库执行的操作 (What the orchestrator still does for your library) {: #what-the-orchestrator-still-does-for-your-library }

正是这一事实让本页其余部分非常简短，也是从旧版引擎迁移过来的开发者如果不被明确告知就难以相信的一点：**编排器会真实地导入你的节点模块。** 你的类就是编辑器所持有的类。因此，对于具有执行依赖项的节点库，以下所有内容都与任何其他节点库完全一样，直接在编排器上运行：

- `__init__`，包括每一次 `add_parameter` 调用
- `Parameter` 的 `converters`、`validators` 和 `traits`，包括 `Button` 的点击处理程序
- 当用户编辑值时的 `before_value_set` / `after_value_set`
- 连接钩子：`after_incoming_connection`、`after_outgoing_connection`、`allow_*` 验证器以及 `*_removed` 变体

只有 `process` 会发送到 Worker 执行。

## 付出的代价 (What you give up) {: #what-you-give-up }

跨进程序列化开销。当 Worker 端的节点**在节点执行期间**回调编排器持有的状态（工作流图、连接、参数注册表、配置、密钥）时，该请求会通过 WebSocket 总线转发。每次调用都是一次网络往返，且返回的视图**按调用即过期 (stale-by-call)**——当 Worker 读取它时，编排器可能已经继续向前执行了。

这带来两个实际影响：

- **通过参数将数据传入节点；不要在执行期间获取工作流状态。** 从 `process` 内部读取连接或对端节点状态虽然可行，但每次读取都是与编排器的一次往返，且返回结果在到达瞬间就已过期。
- **请求 (Request) 是唯一受认可的边界**，无论读取还是写入均是如此。发出相应的请求（`SetParameterValueRequest`、`AddParameterToNodeRequest`、`RemoveParameterFromNodeRequest` 等），引擎会正确处理往返通信。

在节点执行**之外**发出的请求不会被转发；Worker 会根据其自身状态进行应答。

## 传递无法序列化的值 (Passing values that cannot be serialized) {: #passing-values-that-cannot-be-serialized }

管线 (Pipeline)、潜空间张量 (Latent Tensor) 或活动驱动器 (Driver) 没有纯数据形式，因此无法作为参数值在 Worker 和编排器之间传输。将生成该对象的输出标记为 `serializable=False`，引擎就会将该对象保留在构建它的进程中，仅发送一个键值；消费端节点无需任何特殊声明即可正常读取该对象。有关完整说明（包括持有 GPU 内存的对象的释放钩子，以及对容器和跨节点库连线的限制），请参阅[传递无法序列化的值 (Passing Values That Cannot Be Serialized)](passing_unserializable_values.md)。

## 需要了解的生命周期变化 (Lifecycle changes you need to know) {: #lifecycle-changes-you-need-to-know }

### 每次 `ExecuteNodeRequest` 都会加载节点的全新副本 (Each `ExecuteNodeRequest` loads a fresh copy of your node) {: #each-executenoderequest-loads-a-fresh-copy-of-your-node }

在 `process` 运行之前，Worker 会像重新打开已保存的工作流一样加载一份节点的副本：

1. 它根据节点的类创建节点，因此 `__init__` 声明的所有内容都会存在。
1. 它应用编排器节点在此之外拥有的结构：用户在编辑器中添加的参数、钩子或请求添加的参数、列表行，以及通过 `AlterParameterDetailsRequest` 所做的类型或模式更改。这些正是已保存工作流所记录的更改。
1. 它使用 `initial_setup=True` 设置节点的值。就像重新打开工作流时一样，`before_value_set` 会运行，而 `after_value_set` 不会运行。重写的 `set_parameter_value` 会以 `initial_setup=True` 运行。

该副本拥有编排器的参数、类型和值。它没有连接，周围也没有其他节点，并且节点代码在加载期间发送的任何内容都不会到达编排器。随后 `process` 开始运行，从那时起请求会像往常一样发送到编排器。执行结束后，该副本即被丢弃。**节点在两次调用之间不会保留任何内存状态**：下一次执行会获得一个全新的副本。

受支持的值传递模式：

- **输入**在每次执行开始时从编排器的节点到达 `self.parameter_values` 中。请在 `process` 内部读取它们；不要假设上一次调用的值仍然存在。
- **输出**放入 `self.parameter_output_values` 中。框架会在 `process` 返回后将这些值发回编排器。请在 `process` 内部设置 `self.parameter_output_values["my_param"] = value`。在 `process` 内部调用 `self.set_parameter_value("my_param", value)` 对于任何允许 OUTPUT 的参数都会到达相同的位置，因此这两种写法都是安全的。不允许 OUTPUT 的参数没有用于发布的端口，在运行期间对其设置的值只是留在 Worker 中的临时数据。
- **必须持久化的跨调用状态**属于编排器。从 `process` 内部发出 `SetParameterValueRequest` 来更新权威值；在下一次执行时，副本将带着该值被加载。不要依赖在执行中途设置 `self.parameter_values[k] = v` 来向后传递状态——这种修改不会传播。对没有 OUTPUT 的参数调用 `self.set_parameter_value` 也是如此：它只会写入 Worker 自己的副本，并在 `process` 返回时被丢弃。

**不可行**的做法：设置 `self.foo = ...` 并期望它保留下来。下一次执行会获得一个全新的副本。

### 使 Worker 与进程内运行保持一致的规则 (The rules that keep a worker identical to running in-process) {: #the-rules-that-keep-a-worker-identical-to-running-in-process }

遵循以下三条规则的节点在 Worker 中的行为与在进程内运行时完全一致。每一条规则也都是已保存的工作流能够正确重新打开所必需的条件，并且严格模式会检查每一条规则（见下文）。

1. **通过请求查询。** `process` 仅通过 `GriptapeNodes.handle_request(...)` 读取引擎和图状态，绝不通过管理器（如 `GriptapeNodes.ConfigManager()` 等）读取。在 Worker 中，请求由编排器应答；而管理器则会根据 Worker 自己的副本进行应答。
1. **状态保存在参数中。** `after_value_set` 和连接钩子仅更改节点的参数和结构，而不更改 `self` 上的属性。这些钩子不会针对 Worker 的副本运行，因此 `process` 所需的任何内容都必须来自参数值或加载过程重建的内容。请将此类状态保存在参数中（如果不面向用户则将其隐藏），或者在需要的地方根据参数值推导出来。
1. **加载过程不触碰图。** 当设置了 `initial_setup` 时以及在 `before_value_set` 中，只更改节点自身（参数、类型、可见性），不要触碰连接和其他节点。加载工作流时先建立连接再设置值，粘贴节点时先设置值再建立连接，而 Worker 的副本则没有任何连接，因此查询连接会得到取决于节点加载方式的不同结果。

### 在执行期间修改参数列表不会传播 (Mutating the parameter list during execute does not propagate) {: #mutating-the-parameter-list-during-execute-does-not-propagate }

从 `process`（或 `aprocess`）内部调用的 `self.add_parameter(...)` 和 `self.remove_parameter_element(...)` 仅作用于 Worker 的副本。编排器的权威节点永远不会看到该更改。

要在执行期间修改参数，请通过请求总线路由：

- 使用 `AddParameterToNodeRequest` 添加参数
- 使用 `RemoveParameterFromNodeRequest` 移除参数

从 `process` 内部通过 `GriptapeNodes.handle_request(...)` 发出请求。处理程序端的路径会将更改传播回编排器。[`parameter-mutation-during-aprocess`](strict_mode.md) 规则会在执行期间发生直接修改时触发，并提示应使用哪个请求。

**更改会落在编排器的节点上，而不是当前正在运行的节点上。** 这与本文其他地方的规则一致——编排器持有权威节点——但它带来了一个需要明确指出的结果：你无法在添加该参数的同一次执行期间将其读回。即使请求已成功且编辑器已经显示了该参数，Worker 中的 `self.get_parameter_by_name("new_param")` 仍会返回 `None`。下一次执行时才会拥有该参数，因为每个副本都是根据当时编排器的节点加载的。

### 值钩子仅在编排器上运行 (Value hooks run on the orchestrator only) {: #value-hooks-run-on-the-orchestrator-only }

当用户编辑值时，`before_value_set` / `after_value_set` 会在编排器上触发，因此响应用户输入而调整参数列表的钩子（例如下拉菜单更改时显示或隐藏字段、扩展列表）在编辑时均可正常工作。Worker 的副本直接从编排器获取生成的参数，而不会再次运行这些钩子。

## 配置、密钥与当前项目会自动传播 (Configuration, secrets, and the current project propagate automatically) {: #configuration-secrets-and-the-current-project-propagate-automatically }

成功修改配置后，编排器会向每个已注册的 Worker 广播 `ReloadConfigRequest`，每个 Worker 随后重新读取共享配置文件。Worker 从编排器读取所有密钥，因此它始终看到当前最新值。你无需手动编写逻辑；这一切都会自动完成。

当前活动的**项目 (Project)** 也会以相同方式传播。Worker 的启动方式与编排器相同：它会根据磁盘上同一份共享配置重新推导当前项目，因此新生成的 Worker 会自动落位到编排器的项目上。启动之后，在编排器中切换项目会将新项目推送到每个正在运行的 Worker，从而使环境变量、目录宏以及场景 (Situation)/路径宏在两个进程中都针对同一个项目进行解析。有两种情况值得了解：

- 更改了节点库配置的切换会重启 Worker，随后 Worker 在启动时重新推导项目。
- “浅层 (shallow)”切换（工作区和节点库配置相同，仅环境、目录或场景不同）**不会**重启 Worker。编排器会广播该切换，Worker 则就地采用新项目。只有当 Worker 采用新项目后切换才算完成，因此随后派发的节点绝不会针对过期的项目运行。

你无需手动连接上述任何流程。Worker 绝不会将项目选择持久化回共享配置中；编排器是唯一真实数据源 (Single Source of Truth)。

### 密钥与 Griptape Cloud 凭据 (Secrets and Griptape Cloud credentials) {: #secrets-and-griptape-cloud-credentials }

- 使用 `GriptapeNodes.SecretsManager().get_secret(...)` 读取密钥。在 Worker 中，它会向编排器查询，并由编排器按其自身的优先级规则返回结果。
- 通过 `resolve_cloud_credential` 获取 Griptape Cloud 凭据，并自行将其传递给驱动器。在 Worker 中，它会返回编排器提供给 Worker 的凭据。
- 不要从 `os.environ` 读取 `GRIPTAPE_NODES_LICENSE` 或 `GT_CLOUD_API_KEY`。它们在 Worker 中为空。当你未传递 `api_key` 时，Griptape 的 Cloud 驱动器会从 `os.environ` 读取 `GT_CLOUD_API_KEY`，因此请务必显式传递 `api_key`。
- 从 Worker 设置密钥会失败。请在编排器上设置密钥。

```python
from griptape.drivers.prompt.griptape_cloud import GriptapeCloudPromptDriver

from griptape_nodes.drivers.cloud_credentials import resolve_cloud_credential
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

api_key = resolve_cloud_credential(GriptapeNodes.SecretsManager())
driver = GriptapeCloudPromptDriver(model="gpt-4.1", api_key=api_key)
```

## 检查清单 (Checklist) {: #checklist }

- [ ] 仅 `process` 需要的重量级包已声明在 `pip_dependencies_exec` 中，而导入节点模块所需的一切保留在 `pip_dependencies` 中
- [ ] 两个依赖项集合均已锁定到具体版本
- [ ] 如果安装需要自定义索引 URL 或其他参数，已设置 `pip_install_flags`
- [ ] `process` 的输入和输出可序列化，或者输出已标记为 `serializable=False`
- [ ] 不在 `process` 内部调用 `add_parameter` / `remove_parameter_element`；改为通过 `GriptapeNodes.handle_request(...)` 使用 `AddParameterToNodeRequest` / `RemoveParameterFromNodeRequest`
- [ ] 跨节点 / 工作流状态通过参数传入，而不是从 `process` 内部获取
- [ ] 在 `process` 中通过请求读取引擎状态，绝不通过管理器读取
- [ ] 不在 `after_value_set` 或连接钩子中向 `self` 设置 `process` 所依赖的属性
- [ ] 在 `initial_setup` 期间，不在 `set_parameter_value` 或 `before_value_set` 中发出有关连接或其他节点的请求

## 严格模式是你的安全网 (Strict mode is your safety net) {: #strict-mode-is-your-safety-net }

在本地使用引擎运行你的节点库，并在正常节点执行期间观察引擎控制台输出中的 `strict-mode` 日志行。Worker 输出会显示在你启动引擎的同一个终端中，并带有 `Worker-<engine-id>` 前缀，以便与编排器输出区分开来。请同时留意 **WARNING** 和 **ERROR** 条目。

共有四条规则。当节点在进程内运行时，每条规则都会发出警告；而在 Worker 中运行时，则会使节点的运行失败：

| 规则                                                   | 检查时机                                     | 编排器       | Worker |
| ------------------------------------------------------ | -------------------------------------------- | ------------ | ------ |
| [`parameter-mutation-during-aprocess`](strict_mode.md) | `process` 运行期间                           | WARNING      | ERROR  |
| [`graph-access-while-loading`](strict_mode.md)         | 节点创建或加载期间                           | WARNING      | ERROR  |
| [`state-read-bypassing-requests`](strict_mode.md)      | `process` 运行期间                           | WARNING      | ERROR  |
| [`state-outside-parameters`](strict_mode.md)           | `after_value_set` 或连接钩子运行期间         | WARNING      | ERROR  |

如果触发了严格模式日志行，规则的修复消息会准确指出违反了上述哪条准则以及如何修复。
