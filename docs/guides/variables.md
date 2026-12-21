# 工作流变量 (Workflow Variables) {: #workflow-variables }

**变量 (variable)** 是保存在流 (flow) 上而不是保存在某一个节点上的命名值。只需创建一次，即可在任何需要该值的地方读取或写入它——包括使用 `{variable_name}` 在文本字段内部进行内联替换。

!!! info "与宏路径变量不同"

    [宏 (Macros)](projects/macros.md) 是项目系统用于构建**文件路径**（如 `{outputs}/{file_name_base}.{file_extension}`）的模板语法。工作流变量则是您创建并在工作流的各个节点参数之间存储和复用的值。这两个系统在底层共享相同的 `{name}` / `{name:spec}` 语法和格式说明符，并且当您在文本字段中输入 `{` 时，项目宏（如 `workspace_dir` 和 `workflow_name`）甚至会与您自己的变量一起显示——但宏路径模板描述的是如何构建文件名，而工作流变量则是您在运行期间定义和修改的值。如果您要构建保存路径，请阅读[宏 (Macros)](projects/macros.md)。

## 何时使用变量 (When to use a variable) {: #when-to-use-a-variable }

假设工作流中的三个提示词字段都需要同一个客户名称。从单个源节点向每个需要它的字段连线虽然可行，但会让画布变得杂乱，而且如果您想直接在字段中输入文本而不是拖曳连线，这种方式就会失效。

变量无需任何连线即可解决此问题：只需设置一次，即可在任意数量的文本参数中引用 `{project_name}`。修改变量的值后，所有引用它的字段都会在下次运行时自动获取新值。

## 创建变量 (Creating a variable) {: #creating-a-variable }

节点库中的 **Variables** 类别提供了一组用于创建和管理变量的节点：

<!-- screenshot (#5166): the Variables category in the node library panel, showing Create Variable, Set Variable, Get Variable, Has Variable, Set Variables from Data, and Set Variable Substitution -->

- **Create Variable** — 创建具有指定名称、类型和初始值的变量；如果当前流中已存在同名变量，则更新它。将任意输出连接到其 `value` 输入端口，变量的类型就会根据该连接自动推断出来。
- **Set Variable** — 设置变量的值，如果该变量尚不存在则先创建它。其 `variable_name` 字段是一个下拉菜单，列出了当前作用域内已有的变量，并提供一个 **Create new variable** 选项（选中后会显示名称输入框）。
- **Set Variables from Data** — 一步将字典 (dict)、JSON/YAML 字符串或键值对列表转换为多个变量。当您已经有了一段 JSON 数据（解析后的配置或 API 响应）并希望将每个键都变成独立变量，而不是为每个键分别连接一个 **Set Variable** 节点时，这非常实用。
- **Get Variable** — 将变量的当前值作为普通输出端口读取出来，以便连接到不支持内联 `{name}` 替换的节点。
- **Has Variable** — 检查变量是否存在，以便进行分支控制（例如仅在流第一次运行时创建变量）。

<!-- screenshot (#5166): a Create Variable node configured with variable_name "project_name" and a text value wired into its value input -->

**Create Variable** 和 **Set Variable** 始终在节点自身所在的流中创建变量（流级作用域，详见下文）——目前没有直接创建全局变量的节点。这些节点上的 **scope** 设置（位于 **Advanced** 下）控制的是它们在何处*查找*现有变量，而不是在何处创建新变量。

这些节点将它们操作的变量视为实时状态，而不是只解析一次的值。每当工作流或节点运行时，**Create Variable** 都会强制将自身重置为未解析状态，从而始终重新应用其当前的 `value`。**Get Variable**、**Set Variable** 和 **Has Variable** 在每次被查询解析状态时都会检查变量的实际当前值，如果该值与它们上次读取或写入的值不一致，就会将自身标记为未解析——因此无需手动运行，它们就能感知到其他地方（另一个 **Set Variable** 节点或另一个流）所做的更改。

## 作用域 (Scopes) {: #scopes }

每个变量请求（创建、获取、设置、列出）都接受一个 **scope（作用域）** 参数，用于控制查找范围：

| 作用域                   | 行为                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `hierarchical`（默认）   | 先搜索当前流，然后向上逐层搜索祖先流直到根流，最后搜索全局变量。以第一个匹配项为准。 |
| `current_flow_only`      | 仅搜索节点所在的当前流。完全忽略父流和全局变量。                                     |
| `global_only`            | 仅搜索全局变量——即不属于任何流的变量。                                               |
| `all`                    | 来自所有流的全部变量，主要用于枚举（填充选择器或列表），而不是解析单个值。           |

绝大多数情况下您需要的都是 `hierarchical`：在顶层流中定义一次 `project_name`，嵌套在其中的每个子流都可以直接读取 `{project_name}` 而无需重新声明。如果某个嵌套流定义了自己的 `project_name`，该嵌套定义会在其内部**遮蔽 (shadow)** 父流的定义——父流的值保持不变，并在离开嵌套流后重新生效。

简而言之：距离读取位置最近的定义优先生效，且流级作用域的变量优先于全局变量。

## 变量类型 (Variable types) {: #variable-types }

变量的 `type` 与您在任何节点参数上看到的类型标签相同——`str`、`int`、`float`、`bool`、`json`、图像类型等。**Create Variable** 和 **Set Variable** 会根据您连接到其 `value` 输入端口的内容自动推断类型；除非您不连接 `value` 而直接在节点中输入字面量，否则无需手动设置类型。

只有保存 `str` 或 `int` 值（不含 `bool`）的变量才能内联替换到文本字段的 `{name}` 标记中——详见下文[文本字段中的内联替换](#inline-substitution-in-text-fields)。保存其他类型（JSON、图像、列表）的变量仍然可以正常配合 **Get Variable** / **Set Variable** 使用；只是不能作为裸标记直接放进文本字段中，因为图像无法直接作为纯文本内联渲染。

## 在运行期间设置和读取值 (Setting and reading values during a run) {: #setting-and-reading-values-during-a-run }

在节点之外，如果您直接针对引擎的请求 API 编写脚本，相关的请求包括 `CreateVariableRequest`、`GetVariableValueRequest` 和 `SetVariableValueRequest`——每个请求都接受 `name` 和 `lookup_scope`。`SetVariableValueRequest` 会使下游所有已解析但引用了该变量的节点回退为未解析状态，因此在编辑中途修改变量会使基于旧值计算出的所有结果正确失效。

文本中包含 `{name}` 标记的节点只要其文本解析结果保持不变，就会在下一次运行时保留上一次的运行结果。在每次运行之前，引擎都会将该文本当前的解析结果与节点上次运行时的解析结果进行比较。如果两者不同，该节点及其下游的所有节点都会重新运行。这涵盖了文本可能发生变化的所有情况：变量被设置、创建、重命名或删除，切换了项目，在另一个打开的工作流中修改了项目变量，工作流运行期间由 **Set Variable** 节点写入了新值，或者关闭了内联替换。自工作流打开以来尚未运行过的节点，在首次运行时无论如何都会执行。

对于内联替换，普通变量查找之上还叠加了一层逻辑：当节点运行时，引擎会针对**您的工作流变量加上项目的只读宏值**（`workspace_dir`、`workflow_name` 以及任何项目模板目录）组成的合并集合，解析其参数值中的每一个 `{name}` 标记——如果名称发生冲突，您自己的变量具有更高优先级。正是通过这种合并机制，文本字段才能够并排引用 `{workflow_name}` 和 `{project_name}`，即便前者来自项目，而后者来自您创建的变量。

## 文本字段中的内联替换 (Inline substitution in text fields) {: #inline-substitution-in-text-fields }

在任何支持内联替换的文本参数中输入 `{`，编辑器就会弹出一个变量选择器，按来源分组列出当前作用域内的所有变量和项目宏：

<!-- screenshot (#5166): a text parameter field with the { picker open, showing grouped variables and project macros -->

从中选择一项，或者直接输入名称并补上右花括号（如 `{project_name}`），其值就会在执行时被替换进去。如果该名称在当前作用域内无法解析为任何内容，该标记将原样保留在文本中（或者对于可选标记，会被静默移除——详见下文），因此拼写错误不会静默产生错误的值。

如果您明确希望 `{literal text like this}` 原样传递而不被当作变量标记处理，可以使用 **Set Variable Substitution** 节点按工作流关闭此行为。

### 格式说明符 (Format specs) {: #format-specs }

标记可以在 `:` 之后携带格式说明符，按从左到右的顺序应用，其语法和底层支持的说明符列表与[宏 → 字符串转换 (Macros → String transformations)](projects/macros.md#string-transformations) 中完整记录的完全一致：

| 说明符             | 结果                 |
| ------------------ | -------------------- |
| `:lower`           | 全部小写             |
| `:upper`           | 全部大写             |
| `:title`           | 标题首字母大写       |
| `:snake`           | snake_case           |
| `:pascal`          | PascalCase           |
| `:camel`           | camelCase            |
| `:screaming_snake` | SCREAMING_SNAKE_CASE |
| `:slug`            | url-safe-slug        |
| `:dot`             | dot.case             |
| `:abbrev`          | 每个单词的首字母     |
| `:trim`            | 去除首尾空白字符     |

```
{project_name}            → "Autumn Campaign"
{project_name:lower}      → "autumn campaign"
{project_name:slug}       → "autumn-campaign"
{project_name:snake:upper} → "AUTUMN_CAMPAIGN"
```

还有另外两种语法也同样源自宏系统，且在此处用法相同：

- **可选标记 `?`** — 当找不到变量时，`{project_name?}` 会渲染为空字符串而不是保留字面量标记，因此您可以构建在变量未设置时优雅省略子句的句子。
- **默认值 `|default`** — 如果 `project_name` 不在作用域内，`{project_name|untitled}` 会替换为 `untitled`。

数字填充 (`:03`)、序列槽位 (`{###}`) 和前置分隔符 (`:^prefix`) 同样由同一个引擎解析，在文本字段中在技术上也是合法的，但它们是为构建带自增计数器的文件名而设计的——如果您需要该行为，请参阅[宏 (Macros)](projects/macros.md)。对于普通的文本替换，上文介绍的字符串转换和可选/默认值说明符已涵盖常见场景。

## 实战示例：在多个提示词间复用项目名称 (Worked example: a project name across several prompts) {: #worked-example-a-project-name-across-several-prompts }

假设某个工作流用于生成概念设计图，并且需要在多个提示词字段中使用相同的项目名称。

1. 在流顶部附近放置一个 **Create Variable** 节点。将 `variable_name` 设置为 `project_name`，直接在 `value` 中输入 `Autumn Campaign`（字面量无需连线），并让 `variable_type` 保持自动推断的 `str`。

1. 在构建提示词的节点的文本字段中输入：

    ```
    A cinematic key art poster for {project_name}, dramatic lighting, wide shot
    ```

1. 在流中其他位置的第二个提示词字段中输入：

    ```
    Concept sketch, {project_name:slug} style guide, muted palette
    ```

1. 运行一次流。两个提示词都会获取“Autumn Campaign”（或您输入的任何内容），其中第二个提示词在应用了 slug 说明符的位置会渲染为 `autumn-campaign`。

<!-- screenshot (#5166): the finished flow with a Create Variable node feeding project_name into two prompt fields that show the resolved {project_name} text -->

若要在新一次运行中更改项目名称，只需编辑 **Create Variable** 节点上的值（或将其他数据源连接到该节点）——所有引用 `{project_name}` 的字段都会在流下次执行时自动更新，无需重新连线。
