# Griptape Nodes 保留模式脚本编程 (Griptape Nodes Retained Mode Scripting) {: #griptape-nodes-retained-mode-scripting }

“保留模式 (Retained Mode)”提供了用于与 Griptape Nodes 交互的 Python 脚本接口。通过这套简洁的 Python API，用户可以创建、修改并管理节点、参数、连接与工作流。

> **注意：** `RetainedMode` 的实际导入命令为：
>
> ```python
> from griptape_nodes.retained_mode import RetainedMode as cmd
> ```
>
> 不过为了方便起见，在图形界面 (GUI) 的脚本编辑器中，系统已经自动为你完成了该导入，因此你可以直接使用 `cmd.`。

## 使用脚本 (Working with Scripts) {: #working-with-scripts }

开发和运行脚本主要有两种方式：

1. **使用脚本编辑器 (Using the Script Editor)** - 直接在 Griptape Nodes 脚本编辑器中编写脚本并立即执行，以修改或控制你的工作流。
1. **导入外部脚本 (Importing External Scripts)** - 将可复用的脚本模块保存在外部文件中，在脚本编辑器里通过 Python 的导入系统导入它们，并从那里运行导入的功能。

脚本编辑器是所有脚本操作的主要入口。

脚本非常适合用于自动化重复性任务：连同属性与连接一起复制节点、导出节点值并将其导入到其他工作流中、使用预定义的节点和连接以编程方式创建完整的工作流，或者在循环中跨多个节点执行批量操作。你还可以将保留模式与其他 Python 库（如 `pandas`、`numpy`、`requests` 等）结合使用，以扩展脚本的功能边界。

本页面的其余部分是 API 参考手册：涵盖工作流管理、节点操作、参数管理、连接以及工作流执行。

## 工作流操作 (Flow Operations) {: #flow-operations }

### create_flow {: #create_flow }

在 Griptape 系统中创建一个新工作流。

```python
cmd.create_flow(flow_name=None, parent_flow_name=None)
```

#### 参数 {: #arguments }

| 名称 | 参数类型 | 是否必填 |
| ---------------- | :-----------: | :------: |
| flow_name | string | ⚪ |
| parent_flow_name | string | ⚪ |

#### 返回值 {: #return-value }

包含工作流创建状态的 `ResultPayload` 对象

#### 说明 {: #description }

使用指定名称创建一个新工作流。如果提供了 `parent_flow_name`，新工作流将作为指定父工作流的子工作流创建。

______________________________________________________________________

### delete_flow {: #delete_flow }

```python
cmd.delete_flow(flow_name)
```

删除现有工作流。

#### 参数 {: #arguments_1 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_1 }

包含工作流删除状态的 `ResultPayload` 对象

#### 说明 {: #description_1 }

从系统中移除指定的工作流。

______________________________________________________________________

### get_flows {: #get_flows }

```python
cmd.get_flows(parent_flow_name=None)
```

列出父工作流中的所有工作流。

#### 参数 {: #arguments_2 }

| 名称 | 参数类型 | 是否必填 |
| ---------------- | :-----------: | :------: |
| parent_flow_name | string | ⚪ |

#### 返回值 {: #return-value_2 }

包含工作流列表的 `ResultPayload` 对象

#### 说明 {: #description_2 }

返回指定父工作流中的所有工作流。如果未提供 `parent_flow_name`，则返回所有顶层工作流。

______________________________________________________________________

### get_nodes_in_flow {: #get_nodes_in_flow }

```python
cmd.get_nodes_in_flow(flow_name, node_types=None)
```

列出工作流中的所有节点，并支持按 Python 类名进行可选过滤。

#### 参数 {: #arguments_3 }

| 名称 | 参数类型 | 是否必填 |
| ---------- | :------------------: | :------: |
| flow_name | string | 🟢 |
| node_types | list[string] \| None | 🔴 |

#### 返回值 {: #return-value_3 }

包含节点名称列表的 `ResultPayload` 对象

#### 说明 {: #description_3 }

返回指定工作流中的所有节点。当提供了 `node_types` 时，仅返回 Python 类名与列表中某一项匹配的节点（例如 `["StartFlow", "Agent"]`）。省略 `node_types` 或传入 `None` 则返回所有节点。

______________________________________________________________________

### run_flow {: #run_flow }

```python
cmd.run_flow(flow_name)
```

执行工作流。

#### 参数 {: #arguments_4 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_4 }

包含工作流执行状态的 `ResultPayload` 对象

#### 说明 {: #description_4 }

启动指定工作流的执行。

______________________________________________________________________

### reset_flow {: #reset_flow }

```python
cmd.reset_flow(flow_name)
```

将工作流重置为其初始状态。

#### 参数 {: #arguments_5 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_5 }

包含工作流重置状态的 `ResultPayload` 对象

#### 说明 {: #description_5 }

取消解析工作流中的所有节点，使其恢复到初始状态。

______________________________________________________________________

### get_flow_state {: #get_flow_state }

```python
cmd.get_flow_state(flow_name)
```

返回工作流的当前状态。

#### 参数 {: #arguments_6 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_6 }

包含工作流状态信息的 `ResultPayload` 对象

#### 说明 {: #description_6 }

获取指定工作流的当前执行状态。

______________________________________________________________________

### cancel_flow {: #cancel_flow }

```python
cmd.cancel_flow(flow_name)
```

取消工作流的执行。

#### 参数 {: #arguments_7 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_7 }

包含工作流取消状态的 `ResultPayload` 对象

#### 说明 {: #description_7 }

停止指定工作流的执行。

______________________________________________________________________

### single_step {: #single_step }

```python
cmd.single_step(flow_name)
```

在工作流中单步执行单个节点步骤。

#### 参数 {: #arguments_8 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_8 }

包含单步执行状态的 `ResultPayload` 对象

#### 说明 {: #description_8 }

在指定工作流中执行单个节点。

______________________________________________________________________

### single_execution_step {: #single_execution_step }

```python
cmd.single_execution_step(flow_name)
```

在工作流中执行单个执行步长。

#### 参数 {: #arguments_9 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_9 }

包含执行步长状态的 `ResultPayload` 对象

#### 说明 {: #description_9 }

在指定工作流中执行单个执行步长。

______________________________________________________________________

### continue_flow {: #continue_flow }

```python
cmd.continue_flow(flow_name)
```

继续执行已暂停的工作流。

#### 参数 {: #arguments_10 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| flow_name | string | 🟢 |

#### 返回值 {: #return-value_10 }

包含工作流继续执行状态的 `ResultPayload` 对象

#### 说明 {: #description_10 }

继续执行先前暂停的工作流。

## 节点操作 (Node Operations) {: #node-operations }

### create_node {: #create_node }

```python
cmd.create_node(node_type, specific_library_name=None, node_name=None, parent_flow_name=None, metadata=None)
```

创建一个新节点。

#### 参数 {: #arguments_11 }

| 名称 | 参数类型 | 是否必填 |
| --------------------- | :-----------: | :------: |
| node_type | string | 🟢 |
| specific_library_name | string | ⚪ |
| node_name | string | ⚪ |
| parent_flow_name | string | ⚪ |
| metadata | dict | ⚪ |

#### 返回值 {: #return-value_11 }

节点名称或包含节点创建状态的 `ResultPayload` 对象

#### 说明 {: #description_11 }

创建指定类型的新节点。可选参数允许指定节点库、节点名称、父工作流和元数据。

______________________________________________________________________

### delete_node {: #delete_node }

```python
cmd.delete_node(node_name)
```

删除现有节点。

#### 参数 {: #arguments_12 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |

#### 返回值 {: #return-value_12 }

包含节点删除状态的 `ResultPayload` 对象

#### 说明 {: #description_12 }

从系统中移除指定的节点。

______________________________________________________________________

### run_node {: #run_node }

```python
cmd.run_node(node_name)
```

执行单个节点。

#### 参数 {: #arguments_13 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |

#### 返回值 {: #return-value_13 }

包含节点执行状态的 `ResultPayload` 对象

#### 说明 {: #description_13 }

解析并执行指定的节点。

______________________________________________________________________

### get_resolution_state_for_node {: #get_resolution_state_for_node }

```python
cmd.get_resolution_state_for_node(node_name)
```

返回节点的解析状态。

#### 参数 {: #arguments_14 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |

#### 返回值 {: #return-value_14 }

包含节点解析状态的 `ResultPayload` 对象

#### 说明 {: #description_14 }

获取指定节点的当前解析状态。

______________________________________________________________________

### get_metadata_for_node {: #get_metadata_for_node }

```python
cmd.get_metadata_for_node(node_name)
```

返回节点的元数据。

#### 参数 {: #arguments_15 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |

#### 返回值 {: #return-value_15 }

包含节点元数据的 `ResultPayload` 对象

#### 说明 {: #description_15 }

获取与指定节点关联的元数据。

______________________________________________________________________

### set_metadata_for_node {: #set_metadata_for_node }

```python
cmd.set_metadata_for_node(node_name, metadata)
```

设置节点的元数据。

#### 参数 {: #arguments_16 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |
| metadata | dict | 🟢 |

#### 返回值 {: #return-value_16 }

包含元数据更新状态的 `ResultPayload` 对象

#### 说明 {: #description_16 }

为指定节点设置元数据。

______________________________________________________________________

### exists {: #exists }

```python
cmd.exists(node)
```

检查节点是否存在。

#### 参数 {: #arguments_17 }

| 名称 | 参数类型 | 是否必填 |
| ---- | :-----------: | :------: |
| node | string | 🟢 |

#### 返回值 {: #return-value_17 }

指示节点是否存在的布尔值

#### 说明 {: #description_17 }

如果指定节点存在则返回 `True`，否则返回 `False`。

______________________________________________________________________

### ls {: #ls }

```python
cmd.ls(**kwargs)
```

列出系统中的对象。

#### 参数 {: #arguments_18 }

| 名称 | 参数类型 | 是否必填 |
| ---------- | :-----------: | :------: |
| \*\*kwargs | dict | ⚪ |

#### 返回值 {: #return-value_18 }

符合过滤条件的对象名称列表

#### 说明 {: #description_18 }

列出系统中的对象，并可根据提供的条件进行可选过滤。

## 参数操作 (Parameter Operations) {: #parameter-operations }

### list_params {: #list_params }

```python
cmd.list_params(node)
```

列出节点上的所有参数。

#### 参数 {: #arguments_19 }

| 名称 | 参数类型 | 是否必填 |
| ---- | :-----------: | :------: |
| node | string | 🟢 |

#### 返回值 {: #return-value_19 }

参数名称列表

#### 说明 {: #description_19 }

返回指定节点上所有参数的列表。

______________________________________________________________________

### add_param {: #add_param }

```python
cmd.add_param(
    node_name,
    parameter_name,
    default_value,
    tooltip,
    type=None,
    input_types=None,
    output_type=None,
    edit=False,
    tooltip_as_input=None,
    tooltip_as_property=None,
    tooltip_as_output=None,
    ui_options=None,
    mode_allowed_input=True,
    mode_allowed_property=True,
    mode_allowed_output=True,
    **kwargs,
)
```

向节点添加参数。

#### 参数 {: #arguments_20 }

| 名称 | 参数类型 | 是否必填 |
| --------------------- | :----------------: | :------: |
| node_name | string | 🟢 |
| parameter_name | string | 🟢 |
| default_value | any | 🟢 |
| tooltip | string or list | 🟢 |
| type | string | ⚪ |
| input_types | list of strings | ⚪ |
| output_type | string | ⚪ |
| edit | boolean | ⚪ |
| tooltip_as_input | string or list | ⚪ |
| tooltip_as_property | string or list | ⚪ |
| tooltip_as_output | string or list | ⚪ |
| ui_options | ParameterUIOptions | ⚪ |
| mode_allowed_input | boolean | ⚪ |
| mode_allowed_property | boolean | ⚪ |
| mode_allowed_output | boolean | ⚪ |

#### 返回值 {: #return-value_20 }

包含参数添加状态的 `ResultPayload` 对象

#### 说明 {: #description_20 }

使用给定配置向指定节点添加参数。如果 `edit=True`，则改为修改现有参数。

______________________________________________________________________

### del_param {: #del_param }

```python
cmd.del_param(node_name, parameter_name)
```

从节点移除参数。

#### 参数 {: #arguments_21 }

| 名称 | 参数类型 | 是否必填 |
| -------------- | :-----------: | :------: |
| node_name | string | 🟢 |
| parameter_name | string | 🟢 |

#### 返回值 {: #return-value_21 }

包含参数移除状态的 `ResultPayload` 对象

#### 说明 {: #description_21 }

从节点中移除指定的参数。

______________________________________________________________________

### param_info {: #param_info }

```python
cmd.param_info(node, param) or cmd.param_info("node.param")
```

获取参数的相关信息。

#### 参数 {: #arguments_22 }

| 名称 | 参数类型 | 是否必填 |
| ----- | :-----------: | :------: |
| node | string | 🟢 |
| param | string | 🟢 |

#### 返回值 {: #return-value_22 }

包含参数详细信息的 `ResultPayload` 对象

#### 说明 {: #description_22 }

返回指定参数的详细信息。支持分别传入独立的 `node` 和 `param` 参数，或传入单个 `"node.param"` 字符串。

______________________________________________________________________

### get_value {: #get_value }

```python
cmd.get_value(node, param) or cmd.get_value("node.param")
```

获取参数的值。

#### 参数 {: #arguments_23 }

| 名称 | 参数类型 | 是否必填 |
| ----- | :-----------: | :------: |
| node | string | 🟢 |
| param | string | 🟢 |

#### 返回值 {: #return-value_23 }

参数的值或失败结果

#### 说明 {: #description_23 }

返回指定参数的当前值。对容器类型支持索引访问（例如 `"node.param[0]"`）。

______________________________________________________________________

### set_value {: #set_value }

```python
cmd.set_value(node, param, value) or cmd.set_value("node.param", value)
```

设置参数的值。

#### 参数 {: #arguments_24 }

| 名称 | 参数类型 | 是否必填 |
| ----- | :-----------: | :------: |
| node | string | 🟢 |
| param | string | 🟢 |
| value | any | 🟢 |

#### 返回值 {: #return-value_24 }

包含值更新状态的 `ResultPayload` 对象

#### 说明 {: #description_24 }

设置指定参数的值。对容器类型支持索引访问（例如 `"node.param[0]"`）。

## 连接操作 (Connection Operations) {: #connection-operations }

### connect {: #connect }

```python
cmd.connect(source, destination)
```

在两个参数之间创建连接。

#### 参数 {: #arguments_25 }

| 名称 | 参数类型 | 是否必填 |
| ----------- | :-----------: | :------: |
| source | string | 🟢 |
| destination | string | 🟢 |

#### 返回值 {: #return-value_25 }

包含连接创建状态的 `ResultPayload` 对象

#### 说明 {: #description_25 }

创建从源参数到目标参数的连接。两个参数均应采用 `"node.param"` 格式。

______________________________________________________________________

### exec_chain {: #exec_chain }

```python
cmd.exec_chain(*node_names)
```

在一系列节点之间创建执行流连接。

#### 参数 {: #arguments_26 }

| 名称 | 参数类型 | 是否必填 |
| ------------ | :-----------: | :------: |
| \*node_names | string(s) | 🟢 |

#### 返回值 {: #return-value_26 }

包含每次连接尝试结果的字典

#### 说明 {: #description_26 }

在一系列节点之间创建 `exec_out -> exec_in` 连接，将它们串联起来按顺序执行。

______________________________________________________________________

### delete_connection {: #delete_connection }

```python
cmd.delete_connection(source_node_name, source_param_name, target_node_name, target_param_name)
```

删除参数之间的连接。

#### 参数 {: #arguments_27 }

| 名称 | 参数类型 | 是否必填 |
| ----------------- | :-----------: | :------: |
| source_node_name | string | 🟢 |
| source_param_name | string | 🟢 |
| target_node_name | string | 🟢 |
| target_param_name | string | 🟢 |

#### 返回值 {: #return-value_27 }

包含连接删除状态的 `ResultPayload` 对象

#### 说明 {: #description_27 }

移除指定源参数与目标参数之间的连接。

______________________________________________________________________

### get_connections_for_node {: #get_connections_for_node }

```python
cmd.get_connections_for_node(node_name)
```

列出节点的所有连接。

#### 参数 {: #arguments_28 }

| 名称 | 参数类型 | 是否必填 |
| --------- | :-----------: | :------: |
| node_name | string | 🟢 |

#### 返回值 {: #return-value_28 }

包含连接信息的 `ResultPayload` 对象

#### 说明 {: #description_28 }

返回涉及指定节点的所有连接（包括传入连接和传出连接）。

## 节点库操作 (Library Operations) {: #library-operations }

### get_available_libraries {: #get_available_libraries }

```python
cmd.get_available_libraries()
```

列出所有可用的节点库。

#### 参数 {: #arguments_29 }

无

#### 返回值 {: #return-value_29 }

包含节点库名称列表的 `ResultPayload` 对象

#### 说明 {: #description_29 }

返回系统中所有已注册的节点库。

______________________________________________________________________

### get_node_types_in_library {: #get_node_types_in_library }

```python
cmd.get_node_types_in_library(library_name)
```

列出节点库中的所有节点类型。

#### 参数 {: #arguments_30 }

| 名称 | 参数类型 | 是否必填 |
| ------------ | :-----------: | :------: |
| library_name | string | 🟢 |

#### 返回值 {: #return-value_30 }

包含节点类型名称列表的 `ResultPayload` 对象

#### 说明 {: #description_30 }

返回指定节点库中所有可用的节点类型。

______________________________________________________________________

### get_node_metadata_from_library {: #get_node_metadata_from_library }

```python
cmd.get_node_metadata_from_library(library_name, node_type_name)
```

获取节点类型的元数据。

#### 参数 {: #arguments_31 }

| 名称 | 参数类型 | 是否必填 |
| -------------- | :-----------: | :------: |
| library_name | string | 🟢 |
| node_type_name | string | 🟢 |

#### 返回值 {: #return-value_31 }

包含节点类型元数据的 `ResultPayload` 对象

#### 说明 {: #description_31 }

返回给定节点库中指定节点类型的元数据。

## 配置操作 (Config Operations) {: #config-operations }

### get_config_value {: #get_config_value }

```python
cmd.get_config_value(category_and_key)
```

获取配置项的值。

#### 参数 {: #arguments_32 }

| 名称 | 参数类型 | 是否必填 |
| ---------------- | :-----------: | :------: |
| category_and_key | string | 🟢 |

#### 返回值 {: #return-value_32 }

包含配置值的 `ResultPayload` 对象

#### 说明 {: #description_32 }

返回指定配置键的值。

______________________________________________________________________

### set_config_value {: #set_config_value }

```python
cmd.set_config_value(category_and_key, value)
```

设置配置项的值。

#### 参数 {: #arguments_33 }

| 名称 | 参数类型 | 是否必填 |
| ---------------- | :-----------: | :------: |
| category_and_key | string | 🟢 |
| value | any | 🟢 |

#### 返回值 {: #return-value_33 }

包含配置更新状态的 `ResultPayload` 对象

#### 说明 {: #description_33 }

为指定的配置键设置值。

______________________________________________________________________

### get_config_category {: #get_config_category }

```python
cmd.get_config_category(category=None)
```

获取某个分类下的所有配置值。

#### 参数 {: #arguments_34 }

| 名称 | 参数类型 | 是否必填 |
| -------- | :-----------: | :------: |
| category | string | ⚪ |

#### 返回值 {: #return-value_34 }

包含分类配置值的 `ResultPayload` 对象

#### 说明 {: #description_34 }

返回指定分类中的所有配置值。如果未提供分类，则返回所有配置值。

______________________________________________________________________

### set_config_category {: #set_config_category }

```python
cmd.set_config_category(category=None, contents={})
```

设置某个分类的配置值。

#### 参数 {: #arguments_35 }

| 名称 | 参数类型 | 是否必填 |
| -------- | :-----------: | :------: |
| category | string | ⚪ |
| contents | dict | ⚪ |

#### 返回值 {: #return-value_35 }

包含分类配置更新状态的 `ResultPayload` 对象

#### 说明 {: #description_35 }

使用提供的内容设置指定分类下的所有配置值。

## 实用工具操作 (Utility Operations) {: #utility-operations }

### run_arbitrary_python {: #run_arbitrary_python }

```python
cmd.run_arbitrary_python(python_str)
```

执行任意 Python 代码。

#### 参数 {: #arguments_36 }

| 名称 | 参数类型 | 是否必填 |
| ---------- | :-----------: | :------: |
| python_str | string | 🟢 |

#### 返回值 {: #return-value_36 }

包含执行状态和结果的 `ResultPayload` 对象

#### 说明 {: #description_36 }

在 Griptape 环境中执行所提供的 Python 代码字符串。

## 示例 (Examples) {: #examples }

### 创建工作流与节点 (Creating a Flow and Nodes) {: #creating-a-flow-and-nodes }

```python
# Create a new flow
flow = cmd.create_flow(flow_name="MyFlow")

# Create two nodes in the flow
node1 = cmd.create_node(node_type="CreateText", node_name="MyText", parent_flow_name="MyFlow")
node2 = cmd.create_node(node_type="RunAgent", node_name="MyAgent", parent_flow_name="MyFlow")
```

### 设置参数值与创建连接 (Setting Parameter Values and Creating Connections) {: #setting-parameter-values-and-creating-connections }

```python
# Set a parameter value
cmd.set_value("MyText.text", "This is a sample text to summarize.")

# Connect two nodes
cmd.connect("MyText.text", "MyAgent.prompt")
```

### 运行工作流 (Running a Flow) {: #running-a-flow }

```python
# Run the flow
cmd.run_flow("MyFlow")

# Get the result
summary = cmd.get_value("MyAgent.output")
print(summary)  # <whatever that summary would be!>
```

### 操作参数 (Working with Parameters) {: #working-with-parameters }

```python
# Add a new parameter to a node
cmd.add_param(
    node_name="MyAgent",
    parameter_name="sunglasses",
    default_value=100,
    tooltip="The coolness of sunglasses",
    type=["int"],
)

# Set the value of the new parameter
cmd.set_value("MyAgent.sunglasses", 50)

# Change the parameter
cmd.add_param(node_name="MyAgent", parameter_name="sunglasses", tooltip="The coolness of sunglasses if halved", edit=1)
```

### 列出与查询 (Listing and Querying) {: #listing-and-querying }

```python
# List all nodes in a flow
nodes = cmd.get_nodes_in_flow("MyFlow")
print(nodes)  # ["MyText","MyAgent"]

# List all parameters on a node
params = cmd.list_params("MyAgent")
print(params)  # ["agent", "prompt_driver", "tools", "rulesets", "prompt", "prompt_context", "output"]

# Check if a node exists
if cmd.exists("MyText"):
    print("MyText node exists")  # True
```
