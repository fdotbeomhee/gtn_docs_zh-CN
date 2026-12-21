# 为您的节点库编写文档 (Writing Docs for Your Library) {: #writing-docs-for-your-library }

节点库可以附带自己的文档。只需在节点库 JSON 文件同级的 `docs/` 文件夹中添加 Markdown 文件即可。编辑器的 **Docs** 面板会显示这些文档，智能体（Agent）也可以读取它们。

您完全可以从零文档开始。系统会根据每个节点的描述和参数自动为其生成一个页面，并根据每个 MCP 工具的描述和输入自动为其生成一个页面。只需在自动生成的页面不够用时编写自定义文档页面即可。

## 文档目录结构 (What goes where) {: #what-goes-where }

`docs/` 下的四个特定文件夹用于存放节点库所注册各项内容的专属页面（每项对应一个页面）。`docs/` 下的其余所有文件则是关于整个节点库的通用文档。

| 文件夹                 | 每个页面对应                  | 页面命名规则                                                                                   |
| ---------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------- |
| `docs/nodes/`          | `nodes` 中的节点              | 节点的类名（`LoadAudio.md`），或带下划线的显示名称（`load_audio.md`）                          |
| `docs/workflow_nodes/` | `workflow_nodes` 中的节点     | 节点类型（node type）                                                                          |
| `docs/workflows/`      | `workflows` 中的模板          | 去掉 `.py` 后缀的模板文件名                                                                    |
| `docs/mcp_tools/`      | `get_mcp_tools` 中的 MCP 工具 | 工具的请求类型，例如 `SearchDocsRequest.md`                                                    |

```text
my-library/
  griptape_nodes_library.json
  docs/
    index.md                  # 节点库的概览页面
    guides/
      getting-started.md      # 关于整个节点库的文档页面
    nodes/
      LoadAudio.md            # LoadAudio 节点的文档
    workflows/
      color_managed_load.md   # workflows/templates/color_managed_load.py 的文档
    mcp_tools/
      SearchDocsRequest.md    # MCP 工具 SearchDocsRequest 的文档
    .agents/skills/           # 供使用该节点库的智能体调用的技能（见下文）
```

所有页面均遵循以下规则：

- 文件名是连接文档页面与其所描述对象的唯一纽带。清单文件（manifest）中没有专门指定文档的字段，因此重命名时不会导致清单与文档脱节。
- 页面可以放在子文件夹中，例如 `docs/nodes/audio/LoadAudio.md`。文件夹结构由您自行决定。
- 请准确拼写类名及其大小写。`loadaudio.md` 在不区分大小写的磁盘上可以工作，但在其他磁盘上会失败。
- 如果两个页面指向同一个节点，嵌套文件夹层数最少的页面优先生效；若层数相同，则按路径排序靠前的优先生效。
- 未匹配到任何对象的页面不会显示。如果某个页面没有出现，请检查其文件名。
- 以显示名称命名的页面在节点显示名称更改后会失效；而以类名命名的页面在显示名称更改后依然有效。

`docs/` 下除上述四个文件夹之外的所有内容都是节点库通用页面。文件夹和页面会按照它们在磁盘上的位置以字母顺序排列，`index.md` 始终排在第一位。若要自定义排序，请在文件名前加上数字前缀（如 `01-getting-started.md`），该数字不会显示在界面上。以点号（`.`）开头的文件夹不会作为文档页面显示。

如果没有 `index.md`，编辑器会在该位置显示节点库的 README。由于 README 通常是面向开发者编写的，因此该行会标记为 **README** 而非 **Overview**。若要显示 **Overview** 标签，请添加 `docs/index.md`。这里所说的 README 是指与节点库 JSON 文件同级的 README，或者当 JSON 文件位于包文件夹内部时，位于其上一级文件夹中的 README。无论节点库是否有 `docs/` 文件夹，该 README 都会生效。而 `docs/README.md` 则会被视为普通文档页面。

## 前置元数据 (Frontmatter) {: #frontmatter }

每个页面的开头都可以包含几个可选字段。

```yaml
---
title: Shown instead of the default title
description: One or two sentences on what the page covers.
when_to_use: When to pick this over something else.
---
```

- `title` 用于替换默认标题。未设置 `title` 时，节点页面使用节点的显示名称，MCP 工具页面使用请求类型，节点库通用页面则使用其第一个标题。
- `description` 是显示在标题下方的一行说明。在节点或 MCP 工具页面上，它会替换节点库注册时提供的描述。
- `when_to_use` 是为智能体选择要打开哪个页面时提供的指导说明。

未知字段会被忽略。

## 优秀的节点文档页面包含哪些内容 (What a good node page has) {: #what-a-good-node-page-has }

请保持节点文档页面简短精炼。包含两个小节的框架通常就足够了：

```markdown
## When to use it

You need a whole-number age and don't want someone typing 400.

## Example

In [Getting started](../guides/getting-started.md), the age feeds the introduction node.
```

不要手动列出参数。面板会在您的页面下方自动显示参数表格。如果参数提示框（tooltip）不足以说明问题，可以添加一个 `## Parameters` 小节，每个参数使用一个 `###` 标题，面板会将每段详细说明显示在表格中对应参数的旁边。

```markdown
## Parameters

### age

The slider runs from 1 to 98. A value typed in is held inside that range.
```

### 将参数提示框作为最基础的文档 (Write tooltips as the minimum docs) {: #write-tooltips-as-the-minimum-docs }

没有独立文档页面的节点完全依赖其参数提示框（tooltips）来提供说明，因此提示框最为重要。请使用句子大小写格式（首字母大写）编写，并说明该参数值的作用。“How many steps to run. More steps look better and take longer.”（运行多少步。步数越多效果越好，耗时也越长。）能为创作者提供有效信息，而仅仅写“Steps”则毫无帮助。

## MCP 工具文档页面 (Pages for MCP tools) {: #pages-for-mcp-tools }

节点库可以通过 `get_mcp_tools` 向智能体暴露请求类型（请参阅[高级节点库 (Advanced Libraries)](advanced_libraries.md#get_mcp_tools)）。编辑器会将您的节点库作为 MCP 服务器提供，无论该节点库是否包含节点，Docs 面板都会在 **MCP server** 下列出其工具。

如果没有专属文档页面，工具的文档将由以下内容自动生成：

- **文档字符串（docstring）。** 请求类的 docstring 会成为工具描述。请面向需要在多个工具间做选择的智能体来编写：说明该工具的功能以及何时应该使用它。
- **字段（fields）。** 输入参数表格源自请求的各个字段。字段的描述就是表格中解释该字段的部分，因此请为每个字段添加描述。
- **只读标志（read-only flag）。** `MCPTool(request, read_only=True)` 会显示“only reads”。如果不设置该标志，面板会提示该工具可能会修改内容。

若要补充更多说明，请添加 `docs/mcp_tools/<RequestType>.md`。该文件中的 `title` 和 `description` 会替换自动生成的内容，且正文会显示在输入参数表格上方。请将篇幅用在 docstring 无法承载的内容上：完整的使用示例、调用多个工具的先后顺序，以及返回结果的结构。

## 工作流模板文档页面 (Pages for workflow templates) {: #pages-for-workflow-templates }

没有专属文档页面的工作流模板依然会显示缩略图和描述。这两项内容均来自模板文件的元数据头部，因此请在那里设置 `description` 和 `image`。`image` 可以是模板文件旁边的相对路径或网络地址（不存在的路径会被忽略）。`docs/workflows/` 中的文档页面会在缩略图和描述下方添加作者编写的正文，且页面中的 `description` 优先级高于模板文件中的描述。

## 链接、图片与格式 (Links, images and formatting) {: #links-images-and-formatting }

文档页面采用纯 Markdown 格式，在 GitHub 和编辑器中都能获得良好的阅读体验。

- 支持表格、围栏代码块（fenced code blocks）以及 `> [!NOTE]` 和 `> [!WARNING]` 提示框。原始 HTML 标签会被移除。
- 使用相对路径链接到其他页面，例如 `../guides/color-management.md#aces`。编辑器会在面板中直接打开它。链接到节点页面则会打开该节点及其参数表。
- `node:LoadImage` 可链接到同一节点库中的节点，且在移动文件位置后依然有效。但 GitHub 无法渲染这种语法，因此在需要兼顾 GitHub 读者的地方请使用相对路径。
- 请将图片放在节点库内部并使用相对路径引用，例如 `![The node](assets/load-audio.png)`。网络图片在离线环境下无法加载。
- 每个页面聚焦一个核心主题，每个主题使用同一层级的标题。简短的句子在较窄的侧边面板中更容易阅读。

## 面向智能体的技能 (Skills for agents) {: #skills-for-agents }

使用您的节点库构建工作流的智能体会读取 `docs/.agents/skills/` 中的技能（Skills）。每个技能都是一个包含 `SKILL.md` 的文件夹。Docs 面板会在 **Skills** 下列出这些技能及其 `description`，方便创作者查看随节点库附带了哪些技能并阅读其内容。请以人类也能看懂并照着操作的标准来编写技能。

```text
docs/.agents/skills/color-managed-workflow/SKILL.md
```

```markdown
---
name: color-managed-workflow
description: Build a workflow that keeps colors correct from load to save.
---

1. Start with Load Image set to its original colorspace.
2. ...
```

面向开发维护节点库代码的人员或智能体的技能不应放在这里。请将那类开发技能放在仓库根目录的 `.agents/skills/` 中，并将开发者文档放在 `dev/docs/` 中。引擎绝不会读取这两个位置的内容。

## 将清单文件与文档分离存放 (Keeping the manifest and the docs apart) {: #keeping-the-manifest-and-the-docs-apart }

清单文件（manifest）中只有一个与文档相关的可选字段：

```json
{
  "documentation_path": "../docs"
}
```

该字段默认值为 `docs`。当清单文件位于包的子文件夹中、而 `docs/` 位于仓库根目录时，请设置此字段。与前端小部件（widget）的路径一样，它是相对于清单文件所在位置的相对路径。

## 动手试试 (Try it) {: #try-it }

1. 添加一个以某个节点命名的文档页面，然后重新加载该节点库。
1. 打开编辑器右侧边栏中的 **Docs** 面板，选择您的节点库。
1. 您编写的页面就会显示在该节点下方，页面底部则是参数表格。

新添加的页面会在重新加载节点库后显示。对已有页面文本的修改则会在下次打开该页面时直接生效。

[节点库模板 (library template)](https://github.com/griptape-ai/griptape-nodes-library-template) 提供了上述所有文件夹（包括 MCP 工具页面）的完整可用示例。
