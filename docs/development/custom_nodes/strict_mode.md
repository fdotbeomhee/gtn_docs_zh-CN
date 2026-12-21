# 严格模式参考 (Strict Mode Reference) {: #strict-mode-reference }

> 有关何时以及如何将你的节点库放在独立 Worker 子进程中隔离执行节点，请参见 [使用 Worker 实现节点隔离](node_isolation_with_workers.md)。本页面是用于捕获隔离不兼容问题的规则目录。
>
> 在本页面中，“`aprocess`”指的是框架围绕你在节点上实现的 `process` 方法所构建的异步包装器。当某条规则提到“在 `aprocess` 期间”时，意思是“在节点执行期间，包括在你编写的 `process` 方法内部”。

严格模式 (Strict mode) 是一项运行时契约，规定了节点代码跨越主编排进程 (orchestrator) 与 Worker 子进程之间允许执行的操作。当节点违反该契约时，框架会记录一条具名违规项并将其路由到节点的结果载荷中，使作者在编辑器中看到明确的修复指引，而不是遭遇静默无操作、死锁或指向错误层级的堆栈跟踪。

严格模式始终处于开启状态。没有任何配置开关、环境变量或运行时切换选项。严重级别按规则设定：正确性规则 (correctness rules) 在任何地方都会直接导致执行失败；易用性规则 (ergonomics rules) 在主编排进程上发出警告，并在 Worker 上使节点执行失败（除非该规则选择退出升级）。

## 违规如何呈现 (How it surfaces) {: #how-it-surfaces }

违规项会附加到传出 `ResultPayload` 上的 `ResultDetails` 中。在编辑器里，节点的输出面板会显示规则 ID、严重级别和修复建议。在 Worker 端，任何解析为 ERROR 的违规都会将成功的 `ExecuteNodeResultSuccess` 提升为 `ExecuteNodeResultFailure`——这既涵盖升级后的易用性规则，也涵盖正确性规则，因此下方目录中的每一条规则在 Worker 上都会使节点执行失败。

违规项同时也会通过 `griptape_nodes.strict_mode` 日志记录器输出。将其设置为 `WARNING` 或更低级别即可在控制台中查看每一条违规记录。

## 规则目录 (Rule catalog) {: #rule-catalog }

每条规则要么是**正确性 (correctness)** 规则（在主编排进程和 Worker 上均会导致失败），要么是**易用性 (ergonomics)** 规则（在主编排进程上发出警告，在 Worker 上升级为失败，除非该规则选择退出升级）。

框架会在以下时机检查规则：节点执行期间、节点创建或应用其已保存状态期间（加载工作流、粘贴节点，或 Worker 加载其节点副本），以及编辑操作运行节点的 `after_value_set` 或连接钩子时。发生在节点执行之外的违规会记录到日志中；对于加载阶段发生的违规，还会附加到加载该节点的请求结果上。

不触发任何以下规则的节点，在 Worker 中的行为与在进程内运行时完全一致。请参见 [使用 Worker 实现节点隔离](node_isolation_with_workers.md#the-rules-that-keep-a-worker-identical-to-running-in-process)。

### `parameter-mutation-during-aprocess` {: #parameter-mutation-during-aprocess }

一项易用性规则。节点在 `aprocess` 期间调用了 `add_parameter` 或 `remove_parameter_element`。在 Worker 上，这些变更仅作用于 Worker 持有的节点副本，不会同步回主编排进程。

在 `before_value_set` / `after_value_set` 中进行的变更（标准的动态参数模式）**不会**触发此规则。这些钩子会在编辑参数值时运行在主编排进程上，而 Worker 的节点副本会接收到它们所添加的参数。

**修复方法 (Remediation)**：发送 `AddParameterToNodeRequest` 或 `RemoveParameterFromNodeRequest`，以便将参数变更传播到主编排进程侧的权威节点上。

### `graph-access-while-loading` {: #graph-access-while-loading }

一项易用性规则。当节点正在应用其已保存状态时——即在带有 `initial_setup` 的 `before_value_set` 或 `set_parameter_value` 中，或在节点创建并设置其状态时——该节点发送了读取或修改连接、所属工作流或工作流变量，或者其他节点的请求。正在加载的节点周围的图是不完整的：加载工作流时会先建立连接再设置值，粘贴节点时则是先设置值再建立连接，而 Worker 的节点副本根本没有任何连接或其他节点。因此查询结果会取决于节点的加载方式。`__init__` 不在此检查范围内：无论通过何种方式创建节点，在 `__init__` 期间节点都不属于任何工作流，因此在所有地方的结果都是一致的。

**修复方法 (Remediation)**：当设置了 `initial_setup` 时，只修改节点自身（其参数、类型和可见性），不要触碰连接和其他节点；加载器会负责建立连接。请将涉及图结构的操作留到用户编辑参数值时再执行。

### `state-read-bypassing-requests` {: #state-read-bypassing-requests }

一项易用性规则。当节点运行时，它通过 `GriptapeNodes` 直接访问了管理器（例如 `GriptapeNodes.ConfigManager()`），而不是通过发送请求来查询。在进程内运行时，管理器返回的答案是正确的，因此仅发出警告。而在 Worker 中，该管理器持有的是当前子进程自己的状态副本，因此该访问会被拒绝。

**修复方法 (Remediation)**：使用 `GriptapeNodes.handle_request(...)` 发送对应的请求，这样在进程内和在 Worker 中都能得到一致的结果。

### `state-outside-parameters` {: #state-outside-parameters }

一项易用性规则。节点的 `after_value_set` 或连接钩子在节点实例上新增或替换了某个属性。节点加载时不会运行 `after_value_set`，因此重新打开的工作流永远不会拥有该属性；同时 Worker 的节点副本既没有连接，也不会运行这两类钩子。任何读取该属性的代码在这些场景下都会表现出不一致的行为。

框架会在钩子执行前后按对象标识 (identity) 比较属性，因此就地修改（例如向节点已持有的列表中追加元素）不会被检测到。每个节点从 `BaseNode` 继承的固有属性不在检查范围内。如果某个节点类出于设计意图在参数之外保存某个属性，且运行节点的任何逻辑都不会读取它，可以将其列入 `attributes_outside_parameters`。

**修复方法 (Remediation)**：将状态保存在参数中（如果不面向用户展示，可将其设为隐藏），或者在需要使用时根据节点的参数值动态推导。
