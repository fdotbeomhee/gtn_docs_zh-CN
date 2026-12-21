# 编写节点库 (Authoring Libraries) {: #authoring-libraries }

节点以节点库 (libraries) 的形式进行分发。本页面涵盖节点库清单 (`griptape_nodes_library.json`)、声明 (declarations)、依赖项管理、文档编写规范，以及向标准库贡献节点的流程。

## 创建节点库 (Creating Node Libraries) {: #creating-node-libraries }

将节点打包为节点库以便共享。创建 `griptape_nodes_library.json`：

```json
{
  "name": "Library Name",
  "library_schema_version": "0.11.0",
  "settings": [
    {
      "description": "API keys required by nodes in this library",
      "category": "app_events.on_app_initialization_complete",
      "contents": {
        "secrets_to_register": ["MY_SERVICE_API_KEY", "MY_OTHER_API_KEY"]
      }
    }
  ],
  "metadata": {
    "author": "Author Name",
    "description": "Library description",
    "library_version": "1.0.0",
    "engine_version": "0.55.0",
    "tags": ["AI", "Image Processing"],
    "dependencies": {
      "pip_dependencies": ["pillow", "requests"],
      "pip_install_flags": ["--upgrade"]
    },
    "declarations": [
      { "type": "lifecycle_stage", "stage": "STABLE" },
      {
        "type": "model_catalog",
        "providers": {
          "anthropic": {
            "display_name": "Anthropic",
            "terms_url": "https://www.anthropic.com/legal/commercial-terms",
            "models": {
              "claude_opus_byok": {
                "display_name": "Claude Opus 4 (BYOK)",
                "family": "Claude 4",
                "provider_model_id": "claude-opus-4",
                "key_support": "REQUIRES_CUSTOMER_KEY"
              }
            }
          }
        }
      }
    ]
  },
  "widgets": [
    {
      "name": "MyWidget",
      "path": "widgets/MyWidget.js",
      "description": "Custom UI component for the node"
    }
  ],
  "categories": [
    {
      "image": {
        "title": "Image Processing",
        "description": "Image manipulation nodes",
        "color": "border-purple-500",
        "icon": "Image"
      }
    }
  ],
  "nodes": [
    {
      "class_name": "MyImageNode",
      "file_path": "image/my_image_node.py",
      "metadata": {
        "category": "image",
        "description": "Process images with AI",
        "display_name": "AI Image Processor",
        "icon": "image",
        "group": "processing",
        "declarations": [
          { "type": "model_usage", "model_ids": ["claude_opus_byok"] }
        ]
      }
    }
  ],
  "workflow_nodes": [
    {
      "node_type": "UpscaleAndTag",
      "workflow_path": "workflows/upscale_and_tag.py",
      "metadata": {
        "category": "image",
        "description": "Upscales an image and tags it",
        "display_name": "Upscale and Tag"
      }
    }
  ],
  "workflows": ["workflows/example_workflow.py"],
  "is_default_library": false
}
```

### 节点库结构 (Library Structure) {: #library-structure }

- **settings**：注册节点库中各节点使用的密钥/API 密钥
    - 使用 `secrets_to_register` 数组声明所需的密钥
    - `category` 应设置为 `app_events.on_app_initialization_complete`
    - 密钥通过 `GriptapeNodes.handle_request(GetSecretValueRequest(key=...))` 进行读取
- **metadata.dependencies**：节点库加载时安装的 PIP 包
- **metadata.declarations** / 单节点 **metadata.declarations**：带类型的身份属性（生命周期阶段、任意 Python 执行）以及节点库级别的模型目录加上各节点对该目录的引用。请参阅下方的[节点库与节点声明](#library-and-node-declarations)。
- **beta_features**：用户可以从编辑器的 Beta Features 页面开启的实验性功能。请参阅下方的 [Beta 功能](#beta-features)。
- **widgets**：注册自定义 JS 小组件（请参阅[自定义小组件 (Custom Widgets)](custom_widgets.md)）
- **categories**：在 UI 中使用颜色和图标对节点进行分组
- **nodes**：列出节点类、文件路径和元数据
- **advanced_library_path**：可选的 Python 文件，用于声明 `AdvancedNodeLibrary` 子类，适用于需要在加载和卸载时运行代码、拥有自定义请求类型或注册未在清单中列出的节点类型的节点库（请参阅[高级节点库 (Advanced Libraries)](advanced_libraries.md)）
- **workflow_nodes**：从已保存的工作流文件而非 Python 类生成的节点。请参阅下方的[来自工作流文件的节点](#nodes-from-workflow-files)。
- **workflows**：模板工作流文件

**重要提示：** `secrets_to_register` 数组会告知系统您的节点库需要哪些密钥。系统会提示用户通过界面或环境变量配置这些密钥。

请使用扁平的目录结构。引擎会自动注册并加载节点库。

### 来自工作流文件的节点 (Nodes From Workflow Files) {: #nodes-from-workflow-files }

节点不一定是 Python 类。将 `workflow_nodes` 条目指向一个已保存的工作流，引擎就会为您生成对应的节点类型：

```jsonc
"workflow_nodes": [
  {
    "node_type": "UpscaleAndTag",
    "workflow_path": "workflows/upscale_and_tag.py",
    "metadata": {
      "category": "image",
      "description": "Upscales an image and tags it",
      "display_name": "Upscale and Tag"
    }
  }
]
```

| 字段            | 含义                                                                                 |
| --------------- | ------------------------------------------------------------------------------------ |
| `node_type`     | 节点注册时使用的名称。该名称会出现在已保存的工作流中。                               |
| `workflow_path` | 已保存的工作流 `.py` 文件的路径，相对于 `griptape_nodes_library.json`。              |
| `metadata`      | 与 `nodes` 数组使用的节点元数据块相同：包含分类 (`category`)、描述、显示名称等。     |

**该工作流需要包含一个 Start Flow 节点和一个 End Flow 节点。** 它们定义了该节点的参数：

- **Start Flow** 节点上的每一个非控制参数都会变成该节点的**输入 (input)**。
- **End Flow** 节点上的每一个非控制参数都会变成该节点的**输出 (output)**。
- 该节点本身提供自己的 Flow In 和 Flow Out，因此工作流内部的控制参数不会暴露出来。
- End Flow 节点内置的 **Status** 参数（`was_successful`、`result_details`）也不会暴露出来。它们报告的是 End Flow 节点自身的运行状态，而不是您所暴露的内容。如果您自定义的参数使用了这些名称之一，只有当您同时将其放入名为 `Status` 的参数组时，它才会被丢弃。

仅由单个 Start Flow 或 End Flow 节点使用的参数名称会保留其原始名称。如果两个 Start Flow 节点都暴露了 `prompt`，这两个参数都会冠以各自的节点名称进行限定（`Start_Flow.prompt`、`Start_Flow_2.prompt`），以确保不会丢失任何一个。节点名称中的空格会变成下划线，因为参数名称不能包含空白字符。同时出现在 Start Flow 节点和 End Flow 节点上的名称会合并为一个既可输入又可输出的参数。

当该节点运行时，引擎会将该工作流作为节点所属工作流的子流 (child subflow) 进行加载，将节点的输入值复制到各个 Start Flow 节点上，运行子流，然后将 End Flow 的值作为节点的输出复制回来。该子流在同一会话的后续运行中会被复用，且永远不会写入已保存的工作流中，因此用户的文件中只保存该节点本身，而不会保存其背后工作流的副本。

工作流可以包含直接或通过另一个工作流指回自身的 Workflow 节点。只有当该节点实际运行时才会发生递归，因此请将其放在能够终止递归的分支之后。超过 `max_workflow_recursion_depth` 层后运行会失败；层级计数在单个引擎进程内进行，因此设置为“隔离执行 (Isolated Execution)”的群组或循环会重新开始计数。请参阅[工作流节点递归深度 (Workflow Node Recursion Depth)](../../guides/configuration.md#workflow-node-recursion-depth-max_workflow_recursion_depth)。

**在发布之前，请先从编辑器中保存该工作流。** 参数结构是从工作流文件顶部的元数据头部读取的，而该头部由编辑器在保存时写入。没有已保存参数结构的工作流（没有 Start Flow 和 End Flow 节点，或者没有头部的手写文件）会被报告为节点库问题，且其对应的节点不会被注册。

该工作流本身也会作为一个独立的工作流进行注册，因此一旦节点库加载完成，它就会与 `workflows` 列表中的工作流一起，显示在编辑器的工作流选择器中您的节点库下方。若要将其设为模板，请在其元数据头部中设置 `is_template = true`。若要将仅用于支撑节点的工作流排除在选择列表之外，请改设为 `is_internal = true`。

### 节点库与节点声明 (Library and Node Declarations) {: #library-and-node-declarations }

声明 (Declarations) 用于将带类型的元数据附加到节点库或单个节点上。`declarations` 数组中的每个条目都是一个带有 `type` 鉴别器字段的对象，用于选择对应的声明类。目前的词汇表涵盖生命周期阶段属性、带有单节点引用的节点库级模型目录，以及任意 Python 执行属性；未来的引擎版本将在同一字段下增加更多声明类型。

`metadata.declarations`（节点库级）和单节点的 `metadata.declarations` 均接受一个列表。列表中的顺序无关紧要。该字段默认为空列表 `[]`，因此使用旧版模式版本（`0.6.0`、`0.4.0`、`0.1.0`）的节点库可以原样加载。

#### `lifecycle_stage` {: #lifecycle_stage }

节点库或特定节点的生命周期阶段。可选值如下：

| 值           | 含义                                             |
| ------------ | ------------------------------------------------ |
| `STABLE`     | 成熟稳定；适用于生产环境。                       |
| `BETA`       | 功能完整，但仍在加固完善中。                     |
| `ALPHA`      | 早期实现；可能会发生破坏性变更。                 |
| `LABS`       | 探索性阶段；未来可能会被移除。                   |
| `DEPRECATED` | 计划移除；现有用法应迁移至替代方案。             |

语义规则：

- **节点库级别缺失声明与 `STABLE` 有着明确的区分。** 没有 `lifecycle_stage` 声明的节点库属于“未声明 (unstated)”状态——使用方（如界面）应显式呈现这一状态（`<No lifecycle stage provided by library author>`），而不是静默假定为 `STABLE`。
- **节点级别缺失声明意味着“继承所属节点库的阶段”。** 节点级别的 `lifecycle_stage` 会覆盖节点库级别的值。

##### 弃用节点 (Deprecating a node) {: #deprecating-a-node }

若要淘汰某个节点，请将其保留在清单中以确保已保存的工作流仍能正常打开，并在其 `metadata` 中添加 `deprecation` 条目：

```json
{
  "class_name": "SeedanceVideoGeneration",
  "file_path": "video/seedance_video_generation.py",
  "metadata": {
    "category": "video",
    "description": "Generates a video with the Seedance 1.x models.",
    "display_name": "Seedance Video Generation",
    "deprecation": {
      "deprecation_message": "Use Seedance 2.0 Video Generation instead.",
      "removal_version": "2.0.0"
    }
  }
}
```

这两个字段均为可选项。请在消息中指明替代节点的名称。编辑器会在该节点的 Deprecated（已弃用）徽章及其文档页面上显示此消息。

将节点级别的 `lifecycle_stage` 设置为 `DEPRECATED` 也会将节点标记为已弃用，但不会附带提示消息。建议优先使用 `deprecation`，因为它能明确告知创作者应改用哪个替代节点。

引擎会将已弃用的节点放在 `LoadLibraryMetadataFromFileResultSuccess` 的 `deprecated_nodes` 列表中发送，而不是归入节点库的问题 (problems) 列表。因此，如果一个节点库仅包含已弃用的节点而无其他问题，它仍会以健康 (healthy) 状态加载，客户端可以将已弃用节点作为通知而非错误来展示。仅继承了已弃用节点库阶段的节点不会列入其中，因为节点库本身的阶段已经表明了这一点。

#### `model_catalog` {: #model_catalog }

在节点库级别声明该节点库中的节点可以使用的第三方模型，按 `provider → model` 注册表的形式组织。两个层级的标识符均为字典的键（该键*即是*节点引用和管理员策略所使用的稳定句柄）；每个条目都包含用于界面显示的 `display_name` 以及可选的 `terms_url` 和 `notes`。每个 `Model` 还必须额外声明 `key_support`（必填）、可选的 `family` 分组标签，以及可选的上游 `provider_model_id`。

`key_support` 的值用于告知管理员哪种类型的 API 密钥可以为调用授权：

| 值                                      | 含义                                                             |
| --------------------------------------- | ---------------------------------------------------------------- |
| `REQUIRES_CUSTOMER_KEY`                 | 仅限客户提供自己的 API 密钥 (BYOK)。                             |
| `SUPPORTS_CUSTOMER_KEY_OR_GRIPTAPE_KEY` | 客户密钥或 Griptape 提供的密钥均可使用。                         |
| `REQUIRES_GRIPTAPE_KEY`                 | 仅限 Griptape 提供的密钥。                                       |
| `NO_KEY_REQUIRED`                       | 模型在本地运行或不需要 API 密钥（例如由 Ollama 托管的模型）。    |

`notes`（在提供商和模型级别均可用）是随条目一起渲染的自由格式作者指南。可用它来编写无法归入其他字段的注意事项，例如 "BYOK requires injecting a provider-specific prompt driver."。

```jsonc
{
  "type": "model_catalog",
  "providers": {
    "anthropic": {
      "display_name": "Anthropic",
      "terms_url": "https://www.anthropic.com/legal/commercial-terms",
      "models": {
        "claude_opus_byok": {
          "display_name": "Claude Opus 4 (BYOK)",
          "family": "Claude 4",
          "provider_model_id": "claude-opus-4",
          "key_support": "REQUIRES_CUSTOMER_KEY"
        },
        "claude_opus_griptape": {
          "display_name": "Claude Opus 4 (Griptape Key)",
          "family": "Claude 4",
          "provider_model_id": "claude-opus-4",
          "key_support": "REQUIRES_GRIPTAPE_KEY"
        }
      }
    },
    "kling": {
      "display_name": "Kling",
      "terms_url": "https://app.klingai.com/global/about/terms",
      "models": {
        "kling_v2": {
          "display_name": "Kling v2",
          "provider_model_id": "kling-v2-master",
          "key_support": "REQUIRES_GRIPTAPE_KEY"
        }
      }
    },
    "ollama": {
      "display_name": "Ollama",
      "key_support": "NO_KEY_REQUIRED",
      "notes": "Local runtime; models enumerated at runtime, none declared here."
    }
  }
}
```

需要了解的几条规则：

- **`family` 只是一个标签。** 它将相关模型聚合在一起以便展示（例如上面的两个 Claude 4 条目）。它不是容器，也不是模型身份标识的一部分，因此没有有意义系列划分的提供商直接省略它即可。
- **`key_support` 默认定义在模型上。** 每个 `Model` 都声明自己的值。具有两种不同密钥要求的同一个上游模型会成为两个不同字典键下的两个模型条目（参见上面的 `claude_opus_byok` 和 `claude_opus_griptape`）。`ModelProvider` 也接受可选的 `key_support`，但仅在其完全未声明任何模型时使用（例如像 Ollama 这样的本地运行时提供商，此时 `key_support=NO_KEY_REQUIRED` 是唯一有意义的信号）。
- **模型 ID 在整个节点库范围内必须唯一。** Pydantic 会自动保证每个提供商的 `models` 字典内部的键唯一；跨提供商的键名冲突会在节点库加载时被捕获并报告为 `DuplicateModelIdProblem`。
- **每个节点库最多只能有一个 `model_catalog`。** 声明两个会在验证阶段被拒绝；请将它们的提供商合并到一个目录中。

节点的模型选择下拉菜单存储的是提供商自身的模型 ID（如 `kling-v2-master`，而非 `Kling v2`），`ModelAccessComponent` 会将其解析为权限层用于门控的目录键。如果改为存储显示名称，则意味着所选项无法被解析，从而无法对照许可证策略进行检查。如果某个下拉菜单过去曾存储过其他内容，请使用该组件的 `deprecated_values` 映射来迁移那些已保存的值，而不要为了迎合旧值去重命名目录条目：

```python
self._model_access = ModelAccessComponent(
    node=self,
    parameter=model_param,
    model_choices=["kling-v2-master", "kling-v2-1-master"],
    default_model="kling-v2-master",
    deprecated_values={"Kling v2": "kling-v2-master", "Kling v2.1": "kling-v2-1-master"},
)
```

在任何赋值的地方（包括工作流加载时），每个旧键都会被接受并迁移为其映射的目标选项。旧键绝不会出现在下拉菜单的选项中，因此淘汰一个模型就意味着将其从 `model_choices` 移入 `deprecated_values` 并指向其替代模型。每个映射的目标值都必须是 `model_choices` 中的一员，且任何旧键都不能已经是当前选项之一；违反任一规则都会在构造节点时引发异常。如果您正在淘汰的模型同时也是 `default_model`，请在同一次修改中将 `default_model` 指向其替代模型——`default_model` 必须始终指定一个当前的有效选项，绝不能是已淘汰的旧键，否则组件会引发异常。

已保存的工作流还会存储保存时的下拉菜单选项列表。当打开这样的工作流时，`ModelAccessComponent` 会检查该存储的下拉列表是否仍然列出了现已成为 `deprecated_values` 键的模型，并且没有列出任何既不是当前选项也不是 `deprecated_values` 键的项。如果符合条件，组件会根据节点当前的 `model_choices` 重新构建下拉菜单，从而无需在节点中编写任何修复代码即可让已淘汰的模型自动消失。引擎会记录一条指明这些已淘汰模型名称的警告日志，节点上也会显示一条同样指明它们名称的 "Model list updated" 消息（下次重新设置模型时会再次隐藏），并且已保存的选择会自动切换到 `deprecated_values` 中的替代模型。组件会将该消息作为名为 `<parameter name>_model_list_updated` 的隐藏 `ParameterMessage` 添加到节点自身。在创作者保存工作流之前，工作流文件不会被重写。请勿为此自行添加转换器 (converter)。因此，淘汰的模型必须移入 `deprecated_values`，修复逻辑才能识别它。对于您的节点有意动态填充的下拉菜单（例如第三方提供商的模型列表），只要其中包含至少一个不在 `model_choices` 和 `deprecated_values` 键中的模型，组件就会保持其原样不动。

在工作流加载时，任何其他不在 `model_choices` 内的已保存值都会被替换为第一个选项。如果您的节点列表过去是开放式的（例如从提供商动态获取），您就无法枚举映射它可能保存过的每一个值。此时请传入 `keep_unlisted_values=True` 以按原样保留已保存的值：该参数会显示一个指明该模型名称的 "Model Not Available" 徽章，并且现有的选择门控机制（`query_for_denial` / `raise_if_denied` / `selection_denial` / `raise_if_selection_denied`）会指名报告该模型，使运行直接报错并指出该模型名称，而不是悄无声息地改用另一个模型。除了已经为许可证拒绝所调用的方法外，您无需在 `validate_before_workflow_run` 或 `process` 中额外调用任何内容。如果您原本围绕 `denial.reason()` 构建了自己的错误消息（例如 "Model 'x' is not permitted. ..."），请改用 `selection_denial_message()`：它会返回完整的句子，并且仅在拒绝原因是许可证限制时才使用许可证相关的措辞。

下拉菜单仍然只提供 `model_choices` 中的选项，且 `deprecated_values` 键仍然会迁移到其替代模型。

如果您的节点移除了 `Options` 特征（例如在连接了驱动程序期间）并在稍后恢复它，请调用 `reinstall_options()`。它会替换参数上已有的任何 `Options` 特征，因此您无需事先手动移除。

##### `model_usage` {: #model_usage }

节点通过字典键引用目录中的一个或多个模型。当节点绑定到一组特定的具名模型时使用此声明。每个条目在节点库加载时都必须能解析为目录中的某个模型；无法解析的引用会表现为 `UnresolvedModelUsageReferenceProblem`。

```jsonc
{ "type": "model_usage", "model_ids": ["claude_opus_byok", "kling_v2"] }
```

##### `model_provider_usage` {: #model_provider_usage }

节点引用一个或多个完整的提供商。当节点在运行时动态枚举某个提供商提供的所有模型时使用此声明。每个条目都必须能解析为目录中已声明的提供商；无法解析的引用会表现为 `UnresolvedModelProviderUsageReferenceProblem`。

```jsonc
{ "type": "model_provider_usage", "provider_ids": ["anthropic", "ollama"] }
```

这两种使用声明是相互独立的。一个节点可以携带任意组合——例如，“该提供商提供的所有模型，外加来自另一个提供商的这两个特定模型”。

#### `arbitrary_python_execution` {: #arbitrary_python_execution }

声明节点会执行在运行时提供的任意 Python 代码（例如创作者编写的脚本）。仅限节点级别使用。这是一项与安全相关的身份属性：使用方（界面）可以在节点运行前向创作者发出警告。缺少此声明意味着该节点不会执行任意 Python 代码。

| 字段                        | 含义                                                       |
| --------------------------- | ---------------------------------------------------------- |
| `executes_arbitrary_python` | 当节点运行未经审查、在运行时提供的 Python 代码时为 `true`。 |

```jsonc
"declarations": [
  { "type": "arbitrary_python_execution", "executes_arbitrary_python": true }
]
```

#### 组合多个声明 (Combining declarations) {: #combining-declarations }

一个节点可以携带任意声明组合。例如，一个使用两个模型的 Labs 节点：

```jsonc
"metadata": {
  "category": "labs",
  "description": "Labs node demonstrating multiple declarations.",
  "display_name": "Labs Node",
  "declarations": [
    { "type": "lifecycle_stage", "stage": "LABS" },
    { "type": "model_usage", "model_ids": ["claude_opus_byok", "kling_v2"] }
  ]
}
```

未来引擎版本中新增的声明类型将以增量方式添加到同一个 `declarations` 字段下，无需升级模式版本号。

### Beta 功能 (Beta Features) {: #beta-features }

Beta 功能允许您在节点库中发布新内容，但在用户选择尝试之前将其保持关闭状态。您的功能会显示在编辑器 [Beta 功能 (Beta Features)](../../guides/editor/beta_features.md) 设置页面的 **Engine** 分组下，用户可以在那里开启或关闭它们。请在每个功能的 `description` 中写明您的节点库节点名称，以便用户分辨它属于哪个节点库。

请在 `griptape_nodes_library.json` 顶层的 `beta_features` 列表中声明每个功能，与 `name`、`metadata` 和 `nodes` 并列。它不属于 `metadata` 的一部分：

```jsonc
"beta_features": [
  {
    "id": "sharpen_after_upscale",
    "name": "Sharpen after upscaling",
    "description": "Adds a Sharpen setting to the Upscale Image node.",
    "owner": "@your-github-handle",
    "remove_by": "2027-03-31"
  }
]
```

请将 `remove_by` 设置为您自己的日期，从添加该功能之日起算不得超过 180 天。

| 字段          | 含义                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------- |
| `id`          | 由小写字母和数字组成的单词，以单个下划线连接，且以字母开头。在您的节点库内部必须唯一。       |
| `name`        | 显示在 Beta Features 页面上的简短标签。                                                      |
| `description` | 用一两句话告诉用户哪些地方发生了什么变化。                                                   |
| `default`     | 可选。对于尚未做出选择的用户，该功能是否默认开启。默认为 `false`。                           |
| `owner`       | 负责完成或移除该功能的负责人。                                                               |
| `remove_by`   | 您将该功能转为正式标准功能或将其移除的截止日期（格式为 `YYYY-MM-DD`）。距添加之日最多 180 天。 |

在节点中使用 `self.is_beta_feature_enabled("<id>")` 检查功能状态。它会返回用户的选择，如果用户尚未选择则返回 `default`。**请始终创建功能所使用的参数，仅根据功能开关状态隐藏或显示它们。** 这样一来，开启该功能的用户所保存的工作流在关闭该功能的用户那里依然能够正常打开，反之亦然。

```python
from typing import Any

from griptape_nodes.exe_types.core_types import Parameter
from griptape_nodes.exe_types.node_types import DataNode


class UpscaleImage(DataNode):
    def __init__(self, name: str, metadata: dict[str, Any] | None = None) -> None:
        super().__init__(name, metadata)

        self.add_parameter(
            Parameter(name="image", input_types=["ImageArtifact"], type="ImageArtifact", tooltip="Image to upscale")
        )
        self.add_parameter(Parameter(name="upscaled_image", output_type="ImageArtifact", tooltip="The upscaled image"))

        # Created for everyone, shown only to users who turned the beta feature on.
        self.add_parameter(
            Parameter(
                name="sharpen",
                input_types=["float"],
                type="float",
                default_value=0.0,
                tooltip="How much to sharpen the image after upscaling",
            )
        )
        if not self.is_beta_feature_enabled("sharpen_after_upscale"):
            self.hide_parameter_by_name("sharpen")

    def process(self) -> None:
        image = self.get_parameter_value("image")
        upscaled = upscale(image)

        if self.is_beta_feature_enabled("sharpen_after_upscale"):
            upscaled = sharpen(upscaled, self.get_parameter_value("sharpen"))

        self.parameter_output_values["upscaled_image"] = upscaled
```

需要了解的几条规则：

- **单个条目的错误不会阻止您的节点库加载。** 缺少字段、无效的 `id` 或重复的 `id` 会被报告为节点库问题，且该功能会被忽略。您的其他功能和节点仍然正常工作。
- **检查未声明的 id 会返回 `false`**，并记录一条指明该功能名称的警告日志。
- **只要用户通过 Enable beta features 总开关关闭了所有 Beta 功能，`is_beta_feature_enabled` 就会返回 `false`**，即使某个功能的 `default` 设置为 `true` 也是如此。用户针对您的功能所做的单独选择会被保留，并在他们重新打开总开关时再次生效。
- **`__init__` 中的检查仅在创建节点时运行。** 如果用户开启或关闭了该功能，画布上已有的节点会保持最初显示的参数状态，直到用户刷新节点、重新添加节点或重新打开工作流。而在 `process` 中的检查则会在下一次运行时看到新值。
- **过了 `remove_by` 日期后，该功能将始终使用其 `default` 值。** 它会从 Beta Features 页面消失，并且节点库会持续报告问题，直到您将该功能转为标准功能或将其移除。设置超过 180 天的 `remove_by` 日期同样会被报告为问题。
- **用户的选择按节点库存储在各自配置的 `library_beta_features` 下**，其键名是将您的节点库名称转为小写并将空格和标点符号替换为下划线后的字符串。例如 "Acme Image Tools" 会变成 `library_beta_features.acme_image_tools.sharpen_after_upscale`。只有字母 a 到 z 和数字会被保留，因此不包含任何此类字符的节点库名称无法使用 Beta 功能；如果两个已加载节点库的名称转换成了相同的键名，也会被报告为节点库问题。
- **在节点库模式版本 `0.14.0` 之前发布的引擎会忽略 `beta_features`。** 添加 Beta 功能时，请将 `library_schema_version` 设置为 `0.14.0` 或更高版本。

## 使用 uv 依赖项管理的节点库结构 (Library Structure with uv Dependency Management) {: #library-structure-with-uv-dependency-management }

**现代方法**：遵循 Minimax 节点库模式，使用 `uv` 实现快速、可复现的依赖项管理。

### 目录结构 (Directory Structure) {: #directory-structure }

```
library-name/
├── pyproject.toml              # uv configuration
├── uv.lock                     # Lock file (generated)
├── LICENSE                     # License file
├── README.md                   # Documentation
├── CHANGELOG.md                # Version history
├── .gitignore                  # Ignore rules
└── library_name/
    ├── griptape_nodes_library.json  # Library metadata
    └── node_file.py
```

### pyproject.toml 配置 (pyproject.toml Configuration) {: #pyprojecttoml-configuration }

```toml
[project]
name = "library-name"
version = "1.0.0"
description = "Description of your library"
authors = [
    {name = "Your Name", email = "email@example.com"}
]
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "requests",
    # Add other packages your nodes import at runtime
]

[dependency-groups]
dev = ["griptape-nodes-engine", "pytest", "pyright", "ruff"]

[tool.uv.sources]
griptape-nodes-engine = { git = "https://github.com/griptape-ai/griptape-nodes-engine", rev = "latest" }

[tool.hatch.build.targets.wheel]
packages = ["library_name"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

#### 请勿将引擎列为运行时依赖项 (Do not list the engine as a runtime dependency) {: #do-not-list-the-engine-as-a-runtime-dependency }

引擎是加载您节点库的宿主，而不是您的节点库所拉取的普通包。请将 `griptape-nodes-engine` 排除在 `[project] dependencies` 之外：

- 否则安装您的节点库时会安装**第二个引擎副本**。引擎会将节点库的虚拟环境放在其自身导入路径的最前面，因此第二个副本可能会遮蔽当前正在运行的真实引擎，而由此产生的错误看起来像引擎本身的 Bug 而非节点库的问题。
- `[dependency-groups] dev` 仍然可以为您的测试、类型检查器和编辑器提供用于解析的引擎环境，因为 `uv sync` 默认会安装 dev 依赖组。您的开发工作流不会受到任何影响。
- 您的节点库所需的引擎版本应当写在节点库 JSON 清单的 `engine_version` 中。这才是引擎在加载您的节点库时实际检查的值；`pyproject.toml` 中的版本说明符在加载时永远不会被参考。

在两个地方同时声明意味着需要将同一事实维护两次，而且两者很容易发生偏离。

!!! note "这一点将在节点库打包机制推出后改变"

    一旦节点库作为包被解析到各自独立的环境中，引擎就会变成一个普通的限定范围依赖项（`griptape-nodes-engine>=X,<Y`），并且该单一解析机制将取代 `engine_version` 检查。在该机制发布之前，请使用上方的配置布局。

### 节点库配置（位于子目录内） (Library Configuration (inside subdirectory)) {: #library-configuration-inside-subdirectory }

将 `griptape_nodes_library.json` 放置在节点库子目录内部：

```json
{
  "name": "Library Name",
  "library_schema_version": "0.1.0",
  "settings": [
    {
      "description": "API keys required by nodes",
      "category": "app_events.on_app_initialization_complete",
      "contents": {
        "secrets_to_register": ["API_KEY_NAME"]
      }
    }
  ],
  "nodes": [
    {
      "class_name": "NodeClassName",
      "file_path": "node_file.py", // Relative to library subdirectory
      "metadata": {
        "category": "category_name",
        "description": "Node description",
        "display_name": "Node Display Name"
      }
    }
  ]
}
```

### README 中的安装说明 (Installation Instructions in README) {: #installation-instructions-in-readme }

同时提供 uv（推荐）和 pip（备用）两种安装方式：

````markdown
## Installation

### Option 1: Using uv (Recommended)

1. Clone or download this library

2. Install dependencies:

   ```bash
   cd library-name
   uv sync
   ```

3. Place in Griptape Nodes libraries directory

### Option 2: Automatic Installation

1. Place folder in libraries directory
2. Dependencies install automatically via pip
````

### 生成锁文件 (Generate Lock File) {: #generate-lock-file }

```bash
cd library-name
uv sync
```

**优势：**

- 安装速度快（基于 Rust）
- 通过锁文件实现可复现的构建
- 原生支持 griptape-nodes 的直接 GitHub 集成
- 向后兼容 pip 安装

## 节点库文档编写规范 (Documentation Patterns for Node Libraries) {: #documentation-patterns-for-node-libraries }

节点库可以附带在编辑器 Docs（文档）面板中展示的文档。请参阅[为您的节点库编写文档 (Writing Docs for Your Library)](library_documentation.md)。以下模式适用于 README 文件。

### 完整的 README 结构 (Comprehensive README Structure) {: #comprehensive-readme-structure }

```markdown
# Library Name

Brief description and key features.

## Features

- Bullet list of main capabilities
- Include model options
- Highlight unique features

## Installation

### Option 1: Using uv (Recommended)

Steps for uv installation

### Option 2: Automatic Installation

Steps for pip installation

## Getting Started

### Simple Mode (Recommended for First-Time Users)

Minimal example with explanations

### Custom Mode (Advanced)

Advanced example showing all features

## Parameters

### Basic Parameters

Table with Name, Type, Description

### Advanced Parameters (Hidden by Default)

Table with Name, Type, Default, Description

### Output Parameters

Table with outputs

## Model Comparison

Table comparing models:
| Model | Max Duration | Quality | Speed | Character Limits |

## Character Limits

Clear tables showing limits by model/mode

## API Rate Limits

Document:

- Concurrency limits
- Generation time expectations
- File retention policies

## Example Workflows

3-5 complete examples covering common use cases

## Error Handling

Common errors and solutions

## Troubleshooting

FAQ-style troubleshooting guide

## API Reference

Link to official API docs

## Best Practices

Tips for optimal usage

## Support

Where to get help

## Version History

Link to CHANGELOG
```

### 值得记录的故障排查条目 (Troubleshooting Entries Worth Documenting) {: #troubleshooting-entries-worth-documenting }

有两个错误出现频率很高，节点库 README 的故障排查部分应当涵盖它们：

#### 错误："Missing required variables: file_extension, file_name_base" (Error: "Missing required variables: file_extension, file_name_base") {: #error-missing-required-variables-file_extension-file_name_base }

**完整错误信息：**

```text
ERROR: Attempted to resolve macro path. Failed because missing required variables: file_extension, file_name_base
ERROR: Attempted to create download URL. Failed with file_path='{outputs}/{node_name?:_}{file_name_base}{_index?:03}.{file_extension}'
```

**原因：** 未捕获 `write_bytes()` 的返回值。使用了 `dest.location` 而不是 `saved.location`。

**错误代码：**

```python
dest = self._output_file.build_file()
dest.write_bytes(video_bytes)  # ❌ Return value not captured
artifact = VideoUrlArtifact(dest.location)  # Using dest, not saved file
```

**解决方案：**

```python
dest = self._output_file.build_file()
saved = dest.write_bytes(video_bytes)  # ✅ Capture the saved file
artifact = VideoUrlArtifact(saved.location)  # Use saved file's resolved location
```

**说明：** 宏变量是在 `write_bytes()` 实际保存文件时填充的。`write_bytes()` 返回的 `saved` 对象才包含完全解析后的路径。

#### 错误：图像参数的类型转换问题 (Error: Type Conversion Issues with Image Parameters) {: #error-type-conversion-issues-with-image-parameters }

**症状：** 图像参数无法一致地处理不同的输入类型，或者在节点之间传递 URL、文件路径或工件 (artifacts) 时发生错误。

**问题：** 使用通用的 `Parameter` 并手动配置类型无法使类型转换逻辑标准化：

```python
# ❌ Inconsistent type handling
Parameter(
    name="image",
    input_types=["ImageArtifact", "ImageUrlArtifact", "str"],
    type="ImageArtifact",
)
```

**解决方案：** 使用 `ParameterImage` 实现标准化的类型转换：

```python
# ✅ Standardized type handling
ParameterImage(
    name="image",
    tooltip="Input image",
    allow_output=False,
)
```

**优势：**

- 声明 `ImageUrlArtifact` 而非 `ImageArtifact`，使参数值保持较小体积——请参阅[参数有效负载大小 (Parameter Payload Size)](error_handling.md#parameter-payload-size)
- 一致地处理 ImageArtifact、ImageUrlArtifact 和字符串
- 内置对 URL、文件路径和 data URI 的支持
- 对各种输入格式提供优雅的错误处理
- 减少复杂工作流中的类型转换错误

### 模型对比表 (Model Comparison Table) {: #model-comparison-table }

对于提供多个模型的服务，请始终包含一张对比表：

```markdown
| Model | Max Duration | Quality  | Speed   | Character Limits          |
| ----- | ------------ | -------- | ------- | ------------------------- |
| V5    | 4 min        | Superior | Fastest | Prompt: 5000, Style: 1000 |
| V4_5  | 8 min        | High     | Fast    | Prompt: 5000, Style: 1000 |
| V4    | 4 min        | Best     | Medium  | Prompt: 3000, Style: 200  |
```

## 向标准库贡献节点 (Contributing to the Standard Library) {: #contributing-to-the-standard-library }

当向核心 `griptape_nodes_library` 添加节点（而非创建独立节点库）时，请遵循以下流程：

### 1. 创建功能分支 (Create a Feature Branch) {: #1-create-a-feature-branch }

```bash
cd griptape-nodes
git checkout -b feature/add-color-match-node
```

### 2. 添加节点文件 (Add the Node File) {: #2-add-the-node-file }

将您的节点放置在对应的分类子目录中：

```
libraries/griptape_nodes_library/griptape_nodes_library/
├── image/
│   ├── color_match.py      # New node file
│   ├── load_image.py
│   └── save_image.py
├── text/
├── audio/
└── ...
```

### 3. 更新 griptape_nodes_library.json (Update griptape_nodes_library.json) {: #3-update-griptape_nodes_libraryjson }

对 `libraries/griptape_nodes_library/griptape_nodes_library.json` 进行三项更新：

#### a. 递增节点库版本号 (Increment the library version) {: #a-increment-the-library-version }

```json
{
  "metadata": {
    "library_version": "0.59.0" // Was 0.58.0
  }
}
```

#### b. 添加新的 pip 依赖项 (Add any new pip dependencies) {: #b-add-any-new-pip-dependencies }

```json
{
  "metadata": {
    "dependencies": {
      "pip_dependencies": [
        "existing-dep",
        "color-matcher" // New dependency
      ]
    }
  }
}
```

#### c. 添加节点条目 (Add the node entry) {: #c-add-the-node-entry }

```json
{
  "nodes": [
    {
      "class_name": "ColorMatch",
      "file_path": "griptape_nodes_library/image/color_match.py",
      "metadata": {
        "category": "image",
        "description": "Transfer color characteristics from a reference image to a target image",
        "display_name": "Color Match",
        "icon": "palette",
        "group": "edit"
      }
    }
  ]
}
```

### 4. 添加文档 (Add Documentation) {: #4-add-documentation }

在 `docs/nodes/<category>/<node_name>.md` 创建文档页面：

```markdown
# Color Match

Transfer color characteristics from a reference image to a target image.

## What It Does

Applies the color palette from a reference image to a target image...

## Parameters

### Inputs

| Parameter       | Type             | Description                 |
| --------------- | ---------------- | --------------------------- |
| reference_image | ImageUrlArtifact | Source of the color palette |
| target_image    | ImageUrlArtifact | Image to apply colors to    |

### Outputs

| Parameter    | Type             | Description          |
| ------------ | ---------------- | -------------------- |
| output_image | ImageUrlArtifact | Color-matched result |

## Example Usage

1. Connect a reference image with desired colors
2. Connect the target image to transform
3. Run the node

## Technical Details

Uses the color-matcher library with histogram matching...
```

### 5. 更新 mkdocs.yml 导航 (Update mkdocs.yml Navigation) {: #5-update-mkdocsyml-navigation }

将您的文档页面添加到 `mkdocs.yml` 的导航配置中：

```yaml
nav:
  - Nodes Reference:
      - Image:
          - Load Image: nodes/image/load_image.md
          - Save Image: nodes/image/save_image.md
          - Color Match: nodes/image/color_match.md # New entry
```

### 6. 运行质量检查 (Run Quality Checks) {: #6-run-quality-checks }

在提交之前，运行格式化和代码检查：

```bash
make format        # Auto-format code
make check/lint    # Check for linting issues
make check/types   # Check for type errors
```

先修复出现的所有问题，然后再继续。

### 7. 提交并创建 PR (Commit and Create PR) {: #7-commit-and-create-pr }

```bash
git add .
git commit -m "feat(image): add ColorMatch node for color transfer"
git push -u origin HEAD
gh pr create --title "Add ColorMatch node" --body "## Summary
- Adds ColorMatch node for transferring colors between images
- Uses color-matcher library
- Includes documentation

## Test plan
- [ ] Load two images
- [ ] Run color match
- [ ] Verify output has reference colors"
```

### 标准库与外部节点库对比 (Standard Library vs External Library) {: #standard-library-vs-external-library }

| 维度     | 标准库 (Standard Library)                   | 外部节点库 (External Library)       |
| -------- | ------------------------------------------- | ----------------------------------- |
| 位置     | `griptape-nodes` 仓库                       | 独立仓库                            |
| 安装方式 | 默认内置包含                                | 用户自行安装                        |
| 审核机制 | 需要 PR 审批                                | 自行发布                            |
| 依赖管理 | 添加到核心 `griptape_nodes_library.json`    | 独立的 `griptape_nodes_library.json`|
| 版本控制 | 跟随核心节点库版本                          | 独立版本控制                        |
| 文档     | 添加到主文档站点                            | 节点库内的 README                   |

**何时向标准库贡献：**

- 节点对众多用户具有广泛的通用价值
- 没有专有/付费 API 依赖
- 实现稳定且经过充分测试
- 遵循所有代码质量标准

**何时创建外部节点库：**

- 垂直小众的使用场景
- 需要付费 API 密钥
- 处于实验性阶段或快速变更中
- 希望拥有独立的发布周期
