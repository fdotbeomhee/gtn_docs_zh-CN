# Cedar 策略 (Cedar Policies) {: #cedar-policies }

Griptape Nodes 权限模板使用 Amazon 开源的授权策略语言 [Cedar](https://www.cedarpolicy.com/)。在[权限编辑器 (Permission Editor)](admin_dashboard.md#permission-editor) 中，**Permission Builder** 会将您的选择转换为 Cedar 语句。当您需要编写 **Raw Cedar**（原生 Cedar）模板或审计由构建器生成的 Cedar 代码时，请参考本页面。

仅当构建器的能力目录无法表达您所需的规则时，才选择使用 Raw Cedar。

## 策略输入 {: #policy-inputs }

Cedar 根据四个输入做出每项判定：`(principal, action, resource, context)`。Griptape Nodes 将每个授权检查点及其许可证数据映射到这些 Cedar 输入中：

| 组成部分    | 包含内容                                                     | 用途                                       |
| ----------- | ------------------------------------------------------------ | ------------------------------------------ |
| `principal` | 固定占位符 `User::"<anonymous>"`。                           | 无需使用。请保持无约束状态。               |
| `action`    | 授权检查点，例如 `Action::"LoadLibrary"`。                   | 指定规则所涵盖的操作名称。                 |
| `resource`  | 检查点解析出的节点库、节点类型、项目、模型或编解码器。       | 匹配特定目标对象，或匹配该对象的某项属性。 |
| `context`   | 当前活动项目、引擎、节点库以及许可证事实信息。               | 将规则范围限定到某个项目或某种许可证类型。 |

## 合并判定规则 {: #combining-decisions }

Cedar 在合并多个模板时遵循以下两条规则：

1. 必须至少有一条匹配的 `permit` 语句允许该操作。
1. 匹配的 `forbid` 语句会覆盖所有 `permit`，包括来自其他模板的 permit。

`RecordArtifactProvenance` 是第一条规则的例外：它不需要您的模板提供 permit。请参阅[溯源 (Provenance)](#provenance)。

构建器会生成以下 Cedar 模式：

- **Exploration (Allow all)** 以 `permit(principal, action, resource);` 开头，随后针对例外情况添加 `forbid` 语句。
- **Production (Deny All)** 省略通配 permit，仅针对允许的操作添加 `permit` 语句。

!!! warning "默认拒绝与硬性阻断"

    除非至少有一条语句允许某项操作，否则 Cedar 默认拒绝该操作。因此，仅包含 `forbid` 语句的策略集实际上会拒绝除 `RecordArtifactProvenance`（请参阅[溯源 (Provenance)](#provenance)）之外的所有操作，而不仅仅是那些语句所匹配的操作。若要构建黑名单，请将 forbid 语句与一条通配 permit 搭配使用：

    ```cedar
    permit(principal, action, resource);

    forbid(principal, action, resource)
    when { resource has lifecycle_stage && resource.lifecycle_stage == "LABS" };
    ```

    省略 permit 并不是硬性阻断。来自另一个模板的 permit 仍可能允许该操作。当不允许任何 permit 覆盖拒绝决定时，请使用 `forbid`。Cedar 会将附加到某个许可证密钥的所有模板作为一个整体策略集进行求值，因此 permit 和 forbid 可以分别位于不同的模板中。

## 检查点 (Checkpoints) {: #checkpoints }

下表中的每个动作（Action）标识了受引擎把关的一项操作。拒绝的具体表现取决于对应的检查点。

| 动作 (Action)                        | 触发时机                                                                     | 资源 (Resource) | 拒绝时的表现                                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------ |
| `Action::"LoadLibrary"`              | 节点库加载越过其元数据阶段时。                                               | `Library`       | 该节点库被标记为不可用，其错误图标上会显示原因。                                                                   |
| `Action::"InstantiateNode"`          | 创建节点时。                                                                 | `NodeType`      | 使用 Error Proxy 节点代替真实节点。被拒绝的节点类型也会提前列在节点库面板中。                                      |
| `Action::"LoadProject"`              | 读取项目模板时。                                                             | `Project`       | 项目加载失败。                                                                                                     |
| `Action::"ActivateProject"`          | 项目即将成为当前活动项目时。                                                 | `Project`       | 切换失败，仍停留在当前项目。                                                                                       |
| `Action::"OfferModel"`               | 构建模型选择器时。                                                           | `Model`         | 该模型从选择器中被过滤掉。                                                                                         |
| `Action::"InvokeModel"`              | 节点调用模型时。                                                             | `Model`         | 调用失败。                                                                                                         |
| `Action::"ReadVideoCodec"`           | 即将读取视频以及构建选择器时。                                               | `VideoCodec`    | 拒绝读取，或将该编解码器从选择器中过滤掉。                                                                         |
| `Action::"WriteVideoCodec"`          | 即将写入视频以及构建选择器时。                                               | `VideoCodec`    | 拒绝写入，或将该编解码器从选择器中过滤掉。                                                                         |
| `Action::"RecordArtifactProvenance"` | 节点即将保存需要生成溯源记录的文件时（针对每个捕获级别各检查一次）。         | `Artifact`      | 文件的溯源记录包含更少的内容，或者不写入记录。文件本身仍会正常保存。请参阅[溯源 (Provenance)](#provenance)。       |
| `Action::"InvokeMCPTool"`            | MCP 客户端调用 Griptape Nodes MCP 服务器上的工具时（批处理中的每个请求各一次）。 | `MCPTool`       | 调用失败并返回策略给出的原因。在批处理中，仅该请求失败。                                                           |

## 资源属性 (Resource attributes) {: #resource-attributes }

除非表格另有说明，否则每个资源属性均为可选属性。读取可选属性之前请使用 `has`。必需的写法模式请参阅[保护可选属性](#guard-optional-attributes)。

### `Library` {: #library }

| 属性              | 类型   | 存在条件                 |
| ----------------- | ------ | ------------------------ |
| `id`              | string | 始终存在。节点库名称。   |
| `lifecycle_stage` | string | 节点库声明了生命周期阶段。 |

### `NodeType` {: #nodetype }

| 属性                      | 类型        | 存在条件                                                       |
| ------------------------- | ----------- | -------------------------------------------------------------- |
| `id`                      | string      | 始终存在。节点类型名称。                                       |
| `executes_arbitrary_code` | bool        | 始终存在。当节点的库声明标记了执行任意 Python 代码时为 `true`。 |
| `lifecycle_stage`         | string      | 节点声明了生命周期阶段，或从其所属节点库继承了阶段。           |
| `model_ids`               | set<string> | 节点声明了模型使用情况。                                       |
| `provider_ids`            | set<string> | 节点声明了模型或供应商使用情况。                               |
| `model_families`          | set<string> | 节点声明的模型在节点库的模型目录中解析到了模型家族。           |

### `Project` {: #project }

| 属性   | 类型   | 存在条件                                                     |
| ------ | ------ | ------------------------------------------------------------ |
| `id`   | string | 始终存在。项目的不透明 ID，对于在编辑器中创建的项目为 GUID。 |
| `name` | string | 项目模板已加载到足以获知其名称的阶段。                       |

编写便于人类阅读的规则时可使用 `name`，需要精确匹配时请使用 `id`。在 `permit` 中请优先使用 `id`。项目名称只有在模板加载完成后才可用，而未命中的 permit 会导致直接被拒绝。

### `Model` {: #model }

| 属性                                                                         | 类型        | 存在条件                                             |
| ---------------------------------------------------------------------------- | ----------- | ---------------------------------------------------- |
| `id`                                                                         | string      | 始终存在。稳定的目录模型键名。                       |
| `provider_id`                                                                | string      | 该键名在模型目录中成功解析。                         |
| `model_families`                                                             | set<string> | 解析出的模型声明了所属模型家族。包含该单一家族名称。 |
| 若要匹配整个供应商而非单个模型，请参阅[实体层级结构](#entity-hierarchy)。 |             |                                                      |

### `VideoCodec` {: #videocodec }

| 属性               | 类型   | 存在条件                                   |
| ------------------ | ------ | ------------------------------------------ |
| `id`               | string | 始终存在。探测到的编解码器名称，如 `h264`、`hevc`。 |
| `container_format` | string | 已知容器封装格式时，如 `mp4`、`mov`。      |

### `Artifact` {: #artifact }

节点即将保存的文件，在写入任何字节之前进行检查。

| 属性             | 类型   | 存在条件                                                                            |
| ---------------- | ------ | ----------------------------------------------------------------------------------- |
| `capture_policy` | string | 始终存在。正在检查的捕获级别：`producing_node_only` 或 `full_workflow_snapshot`。   |
| `artifact_type`  | string | Griptape Nodes 检查的每一次保存。Schema 将其标记为可选，因此请使用 `has` 进行保护。 |

`artifact_type` 表示文件类型：`image`、`video` 或 `audio`。

### `MCPTool` {: #mcptool }

Griptape Nodes MCP 服务器上的工具，对所有调用方均进行检查：包括编辑器的聊天智能体以及 Claude Code、Cursor 等外部客户端。用户在 **Settings > MCP Servers** 下自行添加的 MCP 服务器上的工具会直接连接，不经过此检查。

| 属性          | 类型   | 存在条件                                                                                             |
| ------------- | ------ | ---------------------------------------------------------------------------------------------------- |
| `id`          | string | 始终存在。格式为 `<server id>/<tool name>`，例如 `engine/CreateNodeRequest` 或 `library:acme_render/StartRender`。 |
| `name`        | string | 始终存在。MCP 客户端调用该工具时使用的名称。                                                         |
| `server_id`   | string | 始终存在。该工具所属服务器的 ID。请参阅 [`MCPServer`](#mcpserver)。                                  |
| `server_kind` | string | 始终存在。Griptape Nodes 自身的工具为 `engine`，节点库的工具为 `library`。                           |
| `read_only`   | bool   | 引擎和节点库的工具始终存在此属性。仅当工具被声明为只读时为 `true`。                                  |

`read_only` 是工具作者的声明，而非引擎执行的检查。未声明该属性的工具其值为 `false`。该属性在 Schema 中为可选，以便声明不可信的服务器可以省略它。针对只读工具编写的规则必须使用 `has` 进行保护。

只读工具不会更改工作流或已保存文件中的任何内容。但在读取过程中它仍然可以运行节点库代码，例如转换节点的值以生成响应。

## 实体层级结构 (Entity hierarchy) {: #entity-hierarchy }

### `ModelProvider` {: #modelprovider }

每个 `Model` 都位于提供它的供应商之下，因此使用 `in` 即可涵盖某供应商的所有模型，而无需逐一指定模型名称。

例如：

```cedar
forbid(principal, action, resource)
unless { resource in ModelProvider::"anthropic" };
```

供应商 ID 即为节点库 [`model_catalog`](../development/custom_nodes/authoring_libraries.md#model_catalog) 中的供应商键名，例如 `anthropic` 或 `ollama`。

### `MCPServer` {: #mcpserver }

每个 `MCPTool` 都位于其所属的服务器之下，因此使用 `in` 可以涵盖某台服务器上的所有工具。

| 服务器 ID        | 所属工具                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| `engine`         | Griptape Nodes 自身的工具：构建和运行工作流。                                                            |
| `library:<slug>` | 已加载节点库的工具。`<slug>` 是转为小写并将空格和标点替换为下划线的节点库名称，例如 `library:acme_render`。 |

前缀指明了服务器的来源，因此针对一种类型的服务器编写的规则绝不会误匹配到同名的另一种服务器。

```cedar
forbid(principal, action == Action::"InvokeMCPTool", resource in MCPServer::"library:acme_render");
```

## 上下文事实 (Context facts) {: #context-facts }

!!! warning "保护上下文事实"

    所有上下文事实均为可选。Griptape Nodes 会包含它能够解析出的事实并省略其余部分，因此在读取任何一项之前请先使用 `has` 进行检查。

    先保护外层记录，然后再读取内部属性：

    ```cedar
    when {
      context has loaded_libraries &&
      context.loaded_libraries.names.contains("My Library")
    }
    ```

| 事实                     | 类型        | 说明                                                   |
| ------------------------ | ----------- | ------------------------------------------------------ |
| `active_project.id`      | string      | 用作引擎注册表键的不透明项目 ID。                      |
| `active_project.name`    | string      | 模板加载完成后的项目显示名称。需要单独使用 `has` 保护。 |
| `engine.id`              | string      | 当前活动引擎的 ID。                                    |
| `loaded_libraries.names` | set<string> | 截至目前已加载的节点库名称集合。                       |
| `license_id`             | string      | 许可证密钥的 ID。                                      |
| `org_id`                 | string      | 许可证所属的组织。                                     |
| `license_type`           | string      | `"headless"` 或 `"interactive"`。                      |

## 项目范围 (Project scope) {: #project-scope }

构建器会使用关联的项目，为 Project-scoped（项目范围）模板中的每一条语句添加以下条件：

```cedar
when { context has active_project && context.active_project.id == "<project id>" }
```

Griptape Nodes 会针对当前活动项目继承链中的每一个项目评估策略。这会带来两个结果：

**包含祖先项目。** 当一个项目继承自父项目时，策略会针对继承链中的每个项目依次运行：首先是当前活动项目，然后是每个祖先项目。每一次运行都必须允许该操作。因此，限定在父项目上的 `forbid` 会阻断其子项目，而项目白名单则必须包含继承链中的每一个项目。

例如，假设 **Shot 42** 继承自 **Studio Defaults**。要在 Shot 42 中允许加载节点库，需要同时为这两个项目 ID 提供 permit：

```cedar
permit(principal, action == Action::"LoadLibrary", resource)
when {
  context has active_project &&
  context.active_project.id == "<Shot 42 id>"
};

permit(principal, action == Action::"LoadLibrary", resource)
when {
  context has active_project &&
  context.active_project.id == "<Studio Defaults id>"
};
```

如果只有第一条 permit，Shot 42 的检查会通过，但 Studio Defaults 的检查会被拒绝。匹配 Studio Defaults 的 `forbid` 同样会在 Shot 42 中拒绝该操作。

**考虑默认项目。** 除非另有设置，否则引擎启动时会进入[默认项目](../guides/projects/projects.md#the-system-defaults)，其 ID 为 `<system-defaults>`。您无需显式 permit 该 ID。但显式的 `forbid` 规则仍然会对它生效。

## 溯源 (Provenance) {: #provenance }

`RecordArtifactProvenance` 决定[产物溯源 (artifact provenance)](../guides/provenance.md) 记录包含多少内容。它遵循与其他检查点不同的规则，因为溯源功能是由 Griptape 授予的，您的模板只能对其进行限制：

- **您的 permit 不会授予任何权限。** 当套餐包含溯源功能时，该功能即处于开启状态；请参阅[产物溯源](../guides/provenance.md)。对于不包含该功能的套餐，模板中的 `permit` 无法将其开启。
- **省略它不会将其关闭。** 默认拒绝（default deny）不适用于此动作。不包含 `RecordArtifactProvenance` 的 permit 的 Production 模板仍会保持套餐所设定的溯源状态，因此您永远不需要显式 permit 它。
- **求值报错会将其关闭。** 求值失败的检查会拒绝对应的捕获级别。如果某条语句适用于所有动作，且在未使用 `has` 的情况下直接读取了某个资源属性（例如 `Artifact` 并不具备的 `resource.id`），那么它在每次溯源检查时都会报错失败，导致无法记录任何内容。请为此类语句明确指定适用的动作，或使用 `has` 保护属性。
- **`forbid` 会限制它。** 与任何其他检查点一样，匹配的 `forbid` 会拒绝相应的捕获级别。
- **在作用域中指名它会接管项目设置。** 一旦您的模板中有语句在其作用域内指名了该动作（`action == Action::"RecordArtifactProvenance"` 或 `action in [...]`），项目自身的溯源设置就会被忽略，且每次保存均从 `full_workflow_snapshot` 开始检查。即使该语句的 `when` 条件不匹配（例如限定到另一个项目的语句），这一接管规则同样生效。适用于所有动作的语句（例如通配 `permit`）不计入此触发条件。没有位置存放记录的项目（例如基于 0.x 模板的项目）随后将无法保存需要溯源记录的文件。

对于每次保存，Griptape Nodes 会按级别逐一检查该动作，`resource.capture_policy` 中携带级别，`resource.artifact_type` 中携带文件类型。它从 `producing_node_only` 开始，如果您的模板指名了该动作，则会继续向上检查到 `full_workflow_snapshot`，否则检查到项目所要求的级别为止。遇到第一个被拒绝的级别时即停止，并按其下一级别进行记录。因此，某个级别被拒绝也会同时阻断其之上的所有级别：禁止 `producing_node_only` 将导致不记录任何内容，即使并未禁止 `full_workflow_snapshot`。

| 您的 `forbid` 匹配的内容                                   | 记录包含的内容               |
| ---------------------------------------------------------- | ---------------------------- |
| 无匹配                                                     | 完整工作流。                 |
| `capture_policy == "full_workflow_snapshot"`               | 仅生成节点，不包含工作流。   |
| `capture_policy == "producing_node_only"`，或所有级别      | 无：不写入任何记录。         |

完整模板示例请参阅[限制溯源记录](#limit-provenance-records)。

## 拒绝注解 (Denial annotations) {: #denial-annotations }

Cedar 能够标识出拒绝某项操作的规则，但无法解释用户缺少什么权限。Griptape Nodes 使用三个注解来补充这些信息。这三个注解均为 Griptape 约定，Cedar 在评估策略时会忽略它们。

| 注解                    | 用途                                                       |
| ----------------------- | ---------------------------------------------------------- |
| `@id("<slug>")`         | 规则的稳定名称。在拒绝消息中显示，以替代基于位置的回退名称。 |
| `@capability("<name>")` | 用户缺少的能力项，例如 `arbitrary-code-execution`。        |
| `@advice("<text>")`     | 应对建议。这是用户直接看到的提示句子。                     |

```cedar
@id("nodes/no-arbitrary-code")
@capability("arbitrary-code-execution")
@advice("Nodes that run arbitrary code are not available on this license. Ask your studio admin to enable them.")
forbid(principal, action == Action::"InstantiateNode", resource)
when { resource has executes_arbitrary_code && resource.executes_arbitrary_code };
```

请为您编写的每一条 `forbid` 添加这些注解。如果没有 `@advice`，用户只能看到策略 ID，却不知道该如何解决被拒绝的问题。

`@capability` 的值为自由格式，Cedar 不会对其进行校验。建议复用由构建器生成的名称，以保持不同模板之间拒绝提示的一致性：

- `library`
- `library-lifecycle`
- `node-lifecycle`
- `arbitrary-code-execution`
- `project`
- `model`
- `model-provider`
- `model-family`
- `video-codec`
- `image-provenance`
- `video-provenance`
- `audio-provenance`
- `mcp-server`
- `mcp-tool`
- `mcp-changes-state`

请勿使用 `artifact-provenance` 作为标签：该名称专用于表示 Griptape 套餐对该功能的授权。

## 示例 {: #examples }

以下每个示例都是完整的 Raw Cedar 策略。

### 阻断执行任意代码的节点 {: #block-arbitrary-code-nodes }

此示例包含通配 permit，使其成为一个完整的黑名单模板：

```cedar
permit(principal, action, resource);

@id("nodes/no-arbitrary-code")
@capability("arbitrary-code-execution")
@advice("Nodes that run arbitrary code are not available on this license.")
forbid(principal, action == Action::"InstantiateNode", resource)
when { resource has executes_arbitrary_code && resource.executes_arbitrary_code };
```

### 阻断不稳定的节点库和节点 {: #block-unstable-libraries-and-nodes }

请对节点库和节点分别使用独立的语句。这样每次拒绝都能准确指明用户缺少的能力项。

```cedar
permit(principal, action, resource);

@id("lifecycle/no-experimental-libraries")
@capability("library-lifecycle")
@advice("Experimental libraries are blocked on this license. Ask your studio admin which libraries are approved.")
forbid(principal, action == Action::"LoadLibrary", resource)
when {
  resource has lifecycle_stage &&
  (resource.lifecycle_stage == "LABS" || resource.lifecycle_stage == "ALPHA")
};

@id("lifecycle/no-experimental-nodes")
@capability("node-lifecycle")
@advice("Experimental nodes are blocked on this license. Use a STABLE or BETA alternative.")
forbid(principal, action == Action::"InstantiateNode", resource)
when {
  resource has lifecycle_stage &&
  (resource.lifecycle_stage == "LABS" || resource.lifecycle_stage == "ALPHA")
};
```

### 仅允许两个模型供应商 {: #allow-two-model-providers }

`unless` 子句反转匹配逻辑，阻断除下方指定的两个供应商之外的所有供应商。当资源没有匹配的祖先时，`in` 运算符返回 false 而不是报错，因此不需要 `has` 保护。

限制模型时请同时指定两个模型检查点。`OfferModel` 会将受拒模型从选择器中移除。`InvokeModel` 会阻断已绑定到这些模型的节点。

```cedar
permit(principal, action, resource);

@id("models/approved-providers")
@capability("model-provider")
@advice("Only Anthropic and OpenAI models are approved on this license.")
forbid(principal, action in [Action::"OfferModel", Action::"InvokeModel"], resource)
unless { resource in ModelProvider::"anthropic" || resource in ModelProvider::"openai" };
```

### 阻断某个模型家族 {: #block-a-model-family }

由于 `model_families` 是集合（set），请使用 `contains` 匹配值：

```cedar
permit(principal, action, resource);

@id("models/no-claude-3")
@capability("model-family")
@advice("Claude 3 models are retired on this license. Use Claude 4.")
forbid(principal, action in [Action::"OfferModel", Action::"InvokeModel"], resource)
when { resource has model_families && resource.model_families.contains("Claude 3") };
```

### 允许特定项目 {: #allow-specific-projects }

引擎分别对项目加载和激活进行把关，因此该规则同时指定了这两个检查点。

```cedar
permit(principal, action, resource);

@id("projects/approved")
@capability("project")
@advice("This project is not on your license. Ask your studio admin for access.")
forbid(principal, action in [Action::"LoadProject", Action::"ActivateProject"], resource)
unless {
  resource has id &&
  (resource.id == "8f2c1a04-9d3e-4b7a-9f10-2c5d6e8a1b33" || resource.id == "c07b5e91-4a2d-4f88-bd63-1e9f7a205c48")
};
```

### 限制视频编解码器写入 {: #restrict-codec-writes }

此语句仅指定写入检查点。

```cedar
permit(principal, action, resource);

@id("video/no-prores-writes")
@capability("video-codec")
@advice("Writing ProRes is not permitted on this license. Render to H.264 instead.")
forbid(principal, action == Action::"WriteVideoCodec", resource)
when { resource has id && resource.id == "prores" };
```

### 仅允许某个节点库的只读工具 {: #allow-only-read-only-tools-from-one-library }

智能体可以查看节点库的状态，但不能修改它。哪些工具算作只读由节点库自身的声明决定。

```cedar
@id("mcp/acme-render-read-only")
@capability("mcp-changes-state")
@advice("Agents may only read from Acme Render on this license.")
permit(principal, action == Action::"InvokeMCPTool", resource in MCPServer::"library:acme_render")
when { resource has read_only && resource.read_only };
```

此 permit 在打开项目期间限制智能体。当未打开任何项目时，Griptape Nodes 会允许未被任何 `permit` 指名的操作，只有 `forbid` 会阻断它们。若要在未打开项目时也禁止智能体通过 Acme Render 修改任何内容，请添加一条 `forbid`：

```cedar
@id("mcp/acme-render-no-changes")
@capability("mcp-changes-state")
@advice("Agents may only read from Acme Render on this license.")
forbid(principal, action == Action::"InvokeMCPTool", resource in MCPServer::"library:acme_render")
unless { resource has read_only && resource.read_only };
```

### 在所有位置阻断单个 MCP 工具 {: #block-one-mcp-tool-everywhere }

```cedar
permit(principal, action, resource);

@id("mcp/no-python")
@capability("mcp-tool")
@advice("Running Python through an agent is not permitted on this license.")
forbid(principal, action == Action::"InvokeMCPTool", resource)
when { resource.name == "make_python_call" };
```

### 将规则限定到单个项目 {: #scope-a-rule-to-one-project }

Cedar 使用逻辑 AND 组合多个 `when` 子句，因此您可以将项目范围条件与资源条件分开编写：

```cedar
permit(principal, action, resource);

@id("show-a/no-experimental-nodes")
@capability("node-lifecycle")
@advice("Show A is locked to stable nodes.")
forbid(principal, action == Action::"InstantiateNode", resource)
when {
  context has active_project &&
  context.active_project has name &&
  context.active_project.name == "Show A"
}
when { resource has lifecycle_stage && resource.lifecycle_stage == "LABS" };
```

### 限制溯源记录 {: #limit-provenance-records }

每条语句涵盖一种文件类型，与 Permission Editor 中的 Provenance 行一致。`artifact_type` 是可选属性，因此读取它的语句需使用 `has` 进行保护。`capture_policy` 始终存在。

```cedar
permit(principal, action, resource);

// Video records the producing node, but not the workflow.
@id("provenance/video-node-only")
@capability("video-provenance")
@advice("Video provenance records on this license don't include the workflow.")
forbid(principal, action == Action::"RecordArtifactProvenance", resource)
when { resource has artifact_type && resource.artifact_type == "video" }
when { resource.capture_policy == "full_workflow_snapshot" };

// Audio records nothing.
@id("provenance/no-audio")
@capability("audio-provenance")
@advice("Audio files don't get provenance records on this license.")
forbid(principal, action == Action::"RecordArtifactProvenance", resource)
when { resource has artifact_type && resource.artifact_type == "audio" };
```

若要彻底关闭溯源记录，请不带任何条件地禁止该动作：

```cedar
permit(principal, action, resource);

@id("provenance/off")
@capability("artifact-provenance-off")
@advice("Provenance records are turned off on this license.")
forbid(principal, action == Action::"RecordArtifactProvenance", resource);
```

### 限制无头 (Headless) 许可证 {: #restrict-headless-licenses }

```cedar
permit(principal, action, resource);

@id("headless/no-model-invocation")
@capability("model")
@advice("Headless licenses cannot call models on this plan.")
forbid(principal, action == Action::"InvokeModel", resource)
when { context has license_type && context.license_type == "headless" };
```

## 常见陷阱 (Gotchas) {: #gotchas }

### 保护可选属性 {: #guard-optional-attributes }

读取缺失的属性会产生错误。Cedar 会将包含错误的条件视为未满足，而引擎则会拒绝任何无法干净求值的操作。因此，未加保护的读取可能会使 `forbid` 漏掉没有该属性的资源，并阻断不携带该事实的合法操作。

```cedar
// Wrong. Denies every node type with no declared lifecycle stage.
forbid(principal, action == Action::"InstantiateNode", resource)
when { resource.lifecycle_stage == "LABS" };

// Right.
forbid(principal, action == Action::"InstantiateNode", resource)
when { resource has lifecycle_stage && resource.lifecycle_stage == "LABS" };
```

由于 `&&` 具有短路求值特性，请将 `has` 保护放在最前面。

请逐层保护嵌套事实。`context has active_project` 并不能保证当前活动项目一定具有 `name` 属性：

```cedar
when {
  context has active_project &&
  context.active_project has name &&
  context.active_project.name == "Show A"
}
```

### 检查名称拼写错误 {: #check-names-for-typos }

引擎不会对照 Schema 校验 Cedar 策略。诸如 `resource.lifecycle_stge` 或 `Action::"LoadLibrry"` 之类的拼写错误可以正常通过语法解析，但不会匹配任何内容，从而导致规则看似不起作用。

### 允许每一个必需的检查点 {: #permit-every-required-checkpoint }

如果一个 Production 模板仅允许了 `LoadLibrary`，则节点库加载可以正常工作，但默认拒绝机制会阻断其他受检查点管控的操作。请指明工作流所需的每一项操作，或者附加另一个允许这些操作的模板。`RecordArtifactProvenance` 是例外：它永远不需要 permit（请参阅[溯源 (Provenance)](#provenance)）。

```cedar
// Permits only library loading.
permit(principal, action == Action::"LoadLibrary", resource);

// Broad permit covering every current checkpoint.
permit(principal, action in [
  Action::"LoadLibrary",
  Action::"InstantiateNode",
  Action::"LoadProject",
  Action::"ActivateProject",
  Action::"OfferModel",
  Action::"InvokeModel",
  Action::"ReadVideoCodec",
  Action::"WriteVideoCodec",
  Action::"InvokeMCPTool"
], resource);
```
