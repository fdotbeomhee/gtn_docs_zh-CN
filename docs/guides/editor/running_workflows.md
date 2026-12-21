# 运行工作流 (Running Workflows) {: #running-workflows }

本页涵盖工作流构建完成后实际运行它所涉及的一切操作：启动运行、停止运行、在运行期间查看画布上的执行状态、事后检查日志和错误历史记录，以及保存您的工作成果。

## 运行整个工作流 (Running the whole workflow) {: #running-the-whole-workflow }

位于顶部栏中央的 **Run Workflow** 按钮会从头开始运行当前工作流中的每一个节点。当工作流已在运行中或当前没有打开的工作流时，该按钮处于禁用状态。

<!-- screenshot (#5166): the header's run button group (Run Workflow, Run To Selected, Run From Selected, Cancel Run) -->

| 快捷键                          | 操作         |
| ------------------------------- | ------------ |
| `Shift` + `Cmd/Ctrl` + `Return` | Run Workflow |

## 运行单个节点 (Running a single node) {: #running-a-single-node }

Run Workflow 旁边的另外两个按钮允许您只运行节点图的一部分。这两个按钮要求当前恰好选中一个节点。当工作流已在运行中时，Run From Selected 处于禁用状态，而 Run To Selected 则保持可用——详见下文[在运行期间运行节点](#running-a-node-during-a-run)。

- **Run To Selected** 会解析所选节点——以及其上游尚未解析的所有节点——而不会触及下游的任何节点。这是最常用的迭代调试方式：修改一个参数，运行至您当前正在查看的节点，然后检查结果。
- **Run From Selected** 从所选节点开始执行，并从该节点起沿着流的其余部分继续向下游运行，就像从半途开始的 Run Workflow 一样。

| 快捷键                | 操作            |
| --------------------- | --------------- |
| `Cmd/Ctrl` + `Return` | Run To Selected |

Run From Selected 没有键盘快捷键，请直接使用界面按钮。与界面按钮不同，`Cmd/Ctrl` + `Return` 快捷键在选中多个节点时也可以使用——它会运行至所选的每一个节点。

这两项单节点操作也可以从节点的右键上下文菜单中调用，适用时还可从多节点工具栏中调用。

## 在运行期间运行节点 (Running a node during a run) {: #running-a-node-during-a-run }

您不必等待当前运行完全结束就能测试某个节点。在工作流运行期间，**Run To Selected** 仍然保持可用，点击后该节点会直接加入已经在进行的运行中，而不是启动一次新的运行。其上游尚未解析的任何节点也会被一并拉入同一次运行中并先行解析，就像从静止状态启动时一样。

该节点实际何时开始执行，取决于当前运行中已经有多少任务正在执行：

- 在 **Parallel（并行）** 执行模式下，只要当前运行有空闲槽位，该节点就会开始执行（可能会立即开始）。可同时运行的节点数量由 `max_nodes_in_parallel` 设置决定（默认为 5）。
- 在 **Sequential（顺序）** 执行模式下，每次只运行一个节点，因此您触发的节点会在当前正在运行的节点完成后开始执行。

这两种执行模式均在[引擎配置 (Configuration)](../configuration.md) 中有详细说明。

有两种情况值得注意：

- **如果当前运行处于暂停状态**，该节点会被添加到运行队列中但不会立即启动。当您单步执行或继续运行时，它才会运行。
- **如果该节点已经属于当前运行的一部分**——无论是已经完成、正在运行，还是正在其依赖项之后排队等待——再次触发它会被拒绝，而不会重复运行两次，同时编辑器会提示该节点已在执行中。如果您想重新运行它，请先取消当前运行。

**Run Workflow** 和 **Run From Selected** 仍然要求工作流处于空闲状态；在当前运行结束前，它们会一直保持禁用状态。

## 当另一个运行正在进行时启动新运行 (Starting a run while another is running) {: #starting-a-run-while-another-is-running }

当已有运行正在进行时，通过其他方式（例如从脚本或驱动引擎的其他外部工具）启动的运行会等待当前正在进行的运行完成，然后再开始。多个排队等待的运行会按照它们发起的先后顺序逐个启动。点击 **Cancel Run** 仅会停止当前正在进行的运行；随后下一个排队等待的运行就会开始。

脚本可以通过 `ListRunsRequest` 查看当前正在进行的运行以及在其后排队等待的运行，通过 `CancelRunRequest`（传入从列表中获取的运行 ID）撤回某个排队等待的运行，并通过 `CancelAllRunsRequest` 取消所有运行。运行请求的返回结果中也会通过 `run_id` 字段标明其运行 ID。

## 停止运行 (Stopping a run) {: #stopping-a-run }

当工作流正在运行时，同一个按钮区域会显示 **Cancel Run** 来代替运行按钮。点击它即可取消正在进行的执行。当取消请求正在处理时，按钮会显示 **Cancelling…**。

取消运行也是退出 **Cannot Save While Flow is Running** 对话框的方式（详见下文[保存](#saving)）——该对话框中提供了一个起相同作用的 **Cancel Flow** 按钮。

### 当预算中止运行时 (When a budget stops a run) {: #when-a-budget-stops-a-run }

如果您的组织在 Griptape Cloud 上设置了支出预算，调用会超出该预算的节点将会执行失败，且运行会在该处停止。画布顶部会横跨显示一条 **Run blocked** 提示栏，指明被停止的节点名称以及阻止它的预算名称：

> Budget stopped this run. 'Generate Poster' was blocked by the budget
> "Marketing Q3". Contact your Griptape administrator.

点击提示栏上的 **✕** 可将其关闭。当您再次运行工作流时，它也会自动关闭。

有几点值得了解：

- **Failure（失败）输出端口仍然有效。** 如果该节点的 **Failure** 输出端口连接了后续分支，运行会转入该分支而不是直接停止，就像处理任何其他错误一样。您可以利用这一机制在预算耗尽时自动回退到本地模型。重试不会产生新的费用，因为被拒绝的调用根本没有到达模型。
- **已经在执行途中的任务仍会扣除额度。** 预算是在每次调用发出前检查的，因此当预算耗尽时已经在运行中的调用仍会执行完毕并正常计费。
- **同一个调用可能会被多个预算同时拒绝。** 发生这种情况时，提示栏会列出所有拒绝该调用的预算名称，以便您的管理员可以一次性为所有这些预算扩容。

标有 *(frozen)*（已冻结）的预算无论剩余多少额度都会拒绝所有调用，直到管理员解除冻结。

您所在组织的管理员可以在管理仪表板 (Admin Dashboard) 的[支出与预算 (Spend & Budgets)](../../enterprise/admin_dashboard.md#spend-budgets) 中设置、提高和解冻预算。请将提示栏上显示的预算名称告知他们。

## 查看画布上的执行状态 (Reading execution state on the canvas) {: #reading-execution-state-on-the-canvas }

每个参与当前运行的节点都会在其标题栏中显示一个状态胶囊标签：

| 状态标签                       | 含义                                               |
| ------------------------------ | -------------------------------------------------- |
| **Running**（橙色，旋转图标）  | 该节点当前正在积极解析执行中。                     |
| **Resolved**（绿色）           | 该节点已成功执行完毕。                             |
| **Error**（红色）              | 该节点执行失败。将鼠标悬停在标签上可查看错误消息。 |
| **Unresolved**（蓝色）         | 该节点在本次运行中尚未执行。                       |

节点名称旁边的小星号 (`*`) 也表示该节点处于未解析状态，无论它是否属于当前运行的一部分。运行结束后，出错的节点会保留其红色的 **Error** 标签，方便您随时找到它并检查错误消息，而无需靠记忆回想是哪个节点出了错。

## 日志面板 (The Logs panel) {: #the-logs-panel }

右侧边栏中的 **Execution Log** 面板会收集工作流运行期间引擎记录的所有日志——包括引擎系统消息以及节点自身记录的任何日志（如有节点名称，还会附带节点名称标签）。

<!-- screenshot (#5166): the Execution Log panel showing a mix of INFO/WARNING/ERROR entries with node badges -->

您可以在该面板中执行以下操作：

- **Log Level Visibility** — 用于设置引擎日志详细程度（`DEBUG`、`INFO`、`WARNING`、`ERROR`、`CRITICAL`）的下拉菜单。这会从源头上改变引擎记录哪些级别的日志，而不仅仅是改变界面显示内容。
- **Filter** — 一排日志级别开关（仅可选择等于或高于当前日志详细程度的级别），允许您在不更改引擎日志详细程度的情况下在面板中显示或隐藏特定级别的日志。
- **Download**（下载图标） — 将当前筛选后的日志保存为 `.txt` 文件，每条日志占一行并带有时间戳。
- **Clear**（橡皮擦图标） — 清空日志列表。
- 设置（齿轮）图标可打开 **Log Settings**，您可以在其中修改面板在内存中保留的最大日志条数。

随着新日志的到来，面板会自动滚动到最新的一条记录。

## 错误历史记录 (Error History) {: #error-history }

顶部栏还带有一个 **Error History** 按钮（带有计数角标的三角形/圆形图标），它独立于任何单次运行——会累积您整个会话期间发生的所有错误和权限拒绝记录，而不仅仅局限于当前正在执行的工作流。

点击它会打开一个下拉列表，列出每条错误及其相对时间戳和来源。点击某条记录可在模态框中查看完整的错误详情。点击 **Clear All** 可清空整个列表；点击单条记录旁边的小 `×` 则仅移除该条记录。

<!-- screenshot (#5166): the Error History dropdown open, showing a couple of recorded errors -->

## 保存 (Saving) {: #saving }

每当您有未保存的更改时（无论是因为编辑了节点图，还是因为工作流从未保存到磁盘上），顶部栏中的工作流名称都会显示一个星号 (`*`)。

- **Save**（`Cmd/Ctrl` + `S`）就地保存。对于从未保存过的工作流，这会打开 **Save Workflow** 对话框供您指定名称。
- **Save As**（`Cmd/Ctrl` + `Shift` + `S`）打开 **Save Workflow As…** 对话框，并使用您指定的名称写入一份新的独立副本。Griptape 官方提供的模板始终会走 Save As 流程——您不能直接覆盖模板本身。
- **Save As New Version**（`Option/Alt` + `Shift` + `S`，适用于支持版本化保存的引擎）会将当前状态写入一个新的版本化文件（如 `my_workflow_v002.py` 等）并将您切换到该新版本，同时让磁盘上的旧版本保持原样。

当工作流正在运行时，所有三种保存操作都会被阻止。尝试保存会弹出 **Cannot Save While Flow is Running** 对话框，说明您需要先取消运行或等待运行结束，并在对话框中直接提供了一个用于取消当前流的快捷按钮。

<!-- screenshot (#5166): the Cannot Save While Flow is Running dialog -->

保存进行期间，屏幕底部会短暂显示一个 **Saving workflow…** 浮层。

### 自动保存 (Auto-save) {: #auto-save }

在 **Settings → Editor Settings → Auto-Save Settings** 中可以开启自动保存功能，这样您就不必时刻惦记着按 `Cmd/Ctrl+S`。启用后，您可以设置：

- **Auto-Save Interval (seconds)** — 编辑器尝试自动保存的时间间隔（秒）。
- **Auto-Save Notifications** — 是否弹出轻提示确认每次自动保存。

自动保存仅在当前打开的工作流已经存在于磁盘上且包含未保存更改时才会触发；当工作流正在运行时，它会完全跳过自动保存尝试——阻止手动保存的运行中保护机制在此处同样生效，只是以静默方式跳过而不会弹出对话框。

## 开发者模式 (Developer Mode) {: #developer-mode }

**Settings → Editor Settings → Developer Mode** 提供了一些额外工具，帮助您理解引擎*为什么*以当前方式评估您的工作流，而不仅仅是查看某个节点*是否*成功运行。

<!-- screenshot (#5166): a node with its Developer Mode panel expanded, showing upstream dependency chips -->

启用后，每个节点都会获得一个可折叠的 **Developer Mode** 信息条，列出其上游数据依赖项——即实际向其输送数据的节点，而不包括仅连接了控制流的节点——每个依赖项都带有各自的解析状态图标（`✓` 已解析、`↻` 解析中、`✗` 出错、`○` 未解析）。点击某个依赖项标签会将画布平移到该节点，这在大型节点图中追溯陈旧数据的源头时非常有帮助。

开发者模式还会在节点的右键菜单中添加一项 **Mark as unresolved** 操作。使用它可以在不修改节点本身任何内容的情况下，强制将该节点及其下游的所有节点重置回未解析状态。当节点依赖的外部条件（例如磁盘上的某个文件）修复后，即使节点的输入参数本身没有任何变化，这也是让引擎在下一次执行 Run Workflow 或 Run To Selected 时重新运行该节点的最快方法。
