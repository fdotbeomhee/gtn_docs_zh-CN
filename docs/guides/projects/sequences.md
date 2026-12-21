# 序列 (Sequences) {: #sequences }

Griptape Nodes 可以将带有编号的文件目录作为**序列 (sequences)** 读取——例如像 `render.0001.exr`、`render.0002.exr`……`render.0100.exr` 这样的渲染输出，也可以是对话录音条 (`take_##.wav`)、文本分块 (`chapter_###.md`)，或者任何通过文件名中的数字键将各个项目组织为有序集合的文件。您只需将支持序列的节点指向一个*路径或模式*（带有数字占位符的文件名，或仅仅是一个普通的文件路径），引擎就会在磁盘上查找匹配的项目、处理缺失帧间隔，并向您返回一个包含整数编号和零填充字符串形式的条目列表。

本页说明路径/模式语法、处理缺失项的策略，以及在编写序列模式前应了解的规范。

## 模式语法 (Pattern syntax) {: #pattern-syntax }

序列模式看起来就像一个用占位标记代替了编号的文件名。系统支持四种标记形式：

| 标记   | 宽度 | 说明                                                            |
| ------ | ---- | --------------------------------------------------------------- |
| `####` | 4    | 每个 `#` 代表一位数字。`##` = 2 位数字，`####` = 4 位数字，依此类推。 |
| `%04d` | 4    | C 风格 printf 格式。`%04d` = 4 位零填充数字。                   |
| `@@@@` | 4    | Houdini/RV 风格。含义与 `####` 相同。                           |
| `$F4`  | 4    | Houdini 变量。含义与 `####` 相同。                              |

这四种写法完全等效；您可以任选一种符合您流水线习惯的写法。对于新建模板，我们推荐使用 `####` 或 `%04d`——它们在各类 DCC 工具中最广为人知。

几个示例：

```
render.####.exr             item 5 → render.0005.exr
render.%04d.png             item 12 → render.0012.png
take_##.wav                 item 7 → take_07.wav
```

占位标记必须始终位于**文件名**中。不支持将标记放在目录部分中（例如 `render/####/beauty.exr`）——请确保数字仅出现在文件名部分。

## 当路径不包含序列标记时 (When the path has no sequence token) {: #when-the-path-has-no-sequence-token }

不包含序列标记的路径（如 `/work/photo.png`、`{inputs}/poster.png`、`render.0002.png`）具有*歧义*。创作者的意图可能是：

1. **某个特定文件的字面名称** —— 我需要的就是 `render.0002.png` 这一个文件；
1. **隐式序列中的某一帧** —— fileseq 识别出其中的数字，并将找到的所有 `render.NNNN.png` 归入同一个序列；
1. **疏忽遗漏** —— 创作者忘了输入 `####`，此时正确的处理方式是显式报错以便及时修正。

引擎通过 `NoTokenBehavior`（位于 `griptape_nodes.common.sequences` 中）让调用方指定采用哪种解释方式：

| 值                        | 结果                                                                                                                                                                                                 |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SINGLE_FILE` *（默认）*  | 将整个文件名视为字面量。如果文件存在，则返回包含 1 个项目的序列 (`first=last=1, padding=0`)；如果不存在，则返回空结果。同一目录下的同级文件会被忽略——即使旁边有 `0001..0005`，`render.0002.png` 也只返回 `render.0002.png`。 |
| `EXPLORE_SEQUENCE`        | 允许 fileseq 将文件名中的数字读取为隐式序列标记。`render.0002.png` 会成为推断出的 `render.####.png` 序列中的一帧；扫描操作会遍历所有匹配的同级文件。当下游工具只给出了单个文件名、但您希望读取整条序列时非常实用。 |
| `REJECT`                  | 立即以 `INVALID_TEMPLATE` 失败并返回提示消息，请创作者添加序列标记。适用于绝不应静默扩大创作者意图的严格流水线模式。                                                                                 |

默认使用 `SINGLE_FILE` 保持了“我选了一个文件”直觉上所期望的“路径 → 单项序列”映射。需要隐式分组行为的工作流可以显式选择开启。

## 与宏结合使用 (Combining with macros) {: #combining-with-macros }

序列路径可以与项目的[宏语言 (macro language)](macros.md) 配合使用。宏前缀会在内部先行解析，以便引擎能够从磁盘读取正确的目录，但引擎输出的路径仍保持您传入时的形式：

```
input  : {inputs}/shot_a/render.####.exr
output : Sequence(directory="{inputs}/shot_a",
                  entries=[{path: "{inputs}/shot_a/render.0001.exr"},
                           {path: "{inputs}/shot_a/render.0002.exr"}, ...])
```

这正是让扫描结果具备可移植性的关键。在 `{inputs}` 解析为 `/Volumes/Renders` 的计算机上构建的工作流，其生成的序列路径仍然写着 `{inputs}`——在 `{inputs}` 解析为 `C:\renders` 的另一台计算机上重新打开该工作流时依然能够正常工作，因为下游的每个使用方都会根据各自的项目重新解析该宏。

普通绝对路径（不含 `{...}` 片段）在往返传递时完全保持原样——传入 `/work/render.####.png`，返回的就是 `/work/render.0001.png`。

**相对路径。** 不以 `/` 开头且不含宏前缀的路径（例如 `shot_a/render.####.png`）会被解释为相对于项目工作区目录的路径。引擎在列出目录前会自动前置拼接工作区路径，因此 `shot_a/render.####.png` 和 `{workspace_dir}/shot_a/render.####.png` 的解析结果完全一致。您可以选用在工作流中读起来更自然的形式。

`{...}` 内部的宏变量与序列标记完全独立——它们不共享语法，且在不同的阶段进行解析。

## 严格匹配数字宽度 (Width matching is strict) {: #width-matching-is-strict }

`#` 字符的数量（或 `%0Nd` 的宽度）声明了要匹配的**确切**数字位数。如果您的模式写的是 `####`，引擎就只会匹配在该槽位上恰好有 4 位数字的文件——`render.0001.exr` 会匹配，而 `render.001.exr`（3 位数字）和 `render.12345.exr`（5 位数字）则不会匹配。

这与 Nuke 的行为一致。如果您的序列中包含超出声明填充宽度的编号（例如 4 位模式但实际帧号超过了 9999），请使用更宽的模式 (`#####`) 来捕获它们。

如果某个目录中包含混合了不同填充宽度的文件（例如同时存在 `render.0001.png` 和 `render.001.png`），它们会被视为**各自独立的序列**。引擎仅匹配填充宽度与您声明的模板一致的那个序列；其余文件会被静默忽略。

## 缺失项处理策略 (Missing-item policies) {: #missing-item-policies }

实际生产中的序列经常存在缺失间隔 (gaps)——例如在第 47 帧崩溃的渲染任务、每隔一条才保存一次的稀疏导出，或尚未撰写的章节。扫描序列时，您可以选择一种**策略 (policy)** 来决定如何处理这些缺失间隔：

| 策略                | 结果                                                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ABORT`             | 立即失败。在 `[first, last]` 范围内遇到第一个缺失间隔时即返回失败，并附带缺失的项目编号。不返回任何 Sequence。                                     |
| `SPLIT` *（默认）*  | 每段**连续存在**的项目各生成一个独立的序列。包含项目 1–5、8–12、15 的序列会产生三个独立的序列。                                                    |
| `SKIP`              | 返回仅包含实际存在项目的单个序列。缺失间隔不会出现在输出条目中（但可通过序列的 `missing_numbers` 集合查看）。                                      |
| `FILL_NEAREST`      | 返回覆盖完整 `[first, last]` 范围的单个序列。每个缺失项都会使用最近的**前一个**存在项的路径进行填充（如果没有前邻项，则使用最近的后一个存在项）。 |

当缺失帧应当直接使工作流报错终止时（例如崩溃的渲染绝不应静默跳过），请选择 `ABORT`。当您希望*保留*间隔结构（每段连续片段本身具有独立意义）时，请选择 `SPLIT`。无论磁盘上实际缺失了什么，当您希望得到单个稀疏序列时请选择 `SKIP`，希望得到单个密集无间断序列时请选择 `FILL_NEAREST`。

**特定领域的缺失帧渲染属于节点的职责，而非引擎的职责。** 如果您希望用黑帧占位符、品红/黄棋盘格、静音音频片段、空文本块或任何其他合成内容来替代缺失项，请使用 `SKIP` 策略进行扫描，然后在您的节点中遍历 `missing_numbers` 并根据您的业务领域需求进行渲染。引擎刻意止步于报告“该编号不在磁盘上”；其余处理均由节点自行掌控。

## 子集裁剪 (Subset clipping) {: #subset-clipping }

支持序列的节点接受可选的 `start` 和 `end` 边界参数。提供这些参数时，扫描结果会被裁剪到该范围内：

- 低于 `start` 和高于 `end` 的项目会从输出中移除。
- 磁盘上的原始起止范围仍会通过 `discovered_first` / `discovered_last` 报告出来，方便您了解裁剪前实际存在哪些文件。
- 如果子集边界完全落在磁盘实际发现的范围之外，则会产生空结果（或失败）。

## 返回数据结构 (What you get back) {: #what-you-get-back }

`Sequence` 是一个 Pydantic 模型——可通过属性直接读取字段（如 `seq.first`、`seq.entries[0].number`）。操作序列的节点应将其输入声明为 `type="Sequence"`；引擎会按类型名称验证连接。

每个 `Sequence` 包含以下字段：

- **`first`** / **`last`** — 有效活动范围（经过子集裁剪后的范围）。
- **`discovered_first`** / **`discovered_last`** — 磁盘上实际存在的范围（忽略任何子集裁剪）。
- **`padding`** — 声明的零填充宽度（例如 `####` 对应 4）。
- **`pattern`** — 规范化后的序列模式（例如 `render.####.exr`）。
- **`directory`** — 您提供的路径中的目录部分，保持相同的形式（传入宏时为宏形式，否则为普通绝对路径）。
- **`policy`** — 实际应用的缺失项策略。
- **`entries`** — 有效活动范围内的每个项目各对应一个 `SequenceEntry`。每个条目包含：
    - `number` — 整数键（例如 5）。
    - `padded_number` — 零填充字符串形式（例如 `0005`）。
    - `path` — 字符串形式的文件路径，保持与您传入时相同的形式。宏形式的输入在往返后仍保留宏前缀 (`{inputs}/render.0005.exr`)；普通绝对路径输入则保持原样 (`/work/render.0005.exr`)。在 `FILL_NEAREST` 策略下，缺失位置的条目会携带最近相邻存在项的路径；可通过交叉检查 `entry.number in seq.present_numbers` 来区分实际存在的项与填充的项。
- **`present_numbers`** — 在 `[first, last]` 范围内磁盘上实际存在的编号集合。
- **`missing_numbers`** — 由 `present_numbers` 推导得出：在有效活动范围内但不在磁盘上的编号集合（在任何策略下都可用于诊断分析）。

## 刻意不支持的情况 (Cases that are intentionally not supported) {: #cases-that-are-intentionally-not-supported }

以下几种情况被刻意排除在支持范围之外：

- **负数与帧范围**：连字符 (`-`) 始终被视为文件名的一部分，因此 `render.-0005.exr` 是 `render.-####.exr` 序列的第 5 项，而不是 `render.####.exr` 的第 -5 帧。
- **目录部分中的序列标记**：不支持匹配像 `render/####/beauty.exr` 这样的模式。请将数字放在文件名中。
- **多标记模式**：包含多个序列标记的模板（例如 `v##_f####.exr`、`render.##.##.exr`）会在扫描时被拒绝并返回明确的错误。每个模式请只使用单个标记。
- **时间码 (Time codes)**：暂不支持。

## 底层实现来源 (Where this comes from) {: #where-this-comes-from }

序列处理构建在 [`fileseq`](https://github.com/justinfx/fileseq) 之上，这是 VFX 行业用于解析帧范围的事实标准 Python 库。我们将它用作解析器和数字计算库；所有的文件系统目录列表操作仍然通过引擎的请求总线流转，因此管理其他文件操作的同一套工作区权限、路径规范化以及 Windows 长路径处理机制在此处同样适用。fileseq 内部通篇使用“帧 (frame)”这一术语——这只是内部实现细节；我们的公共 API 统一使用“项目 (items)”和“编号 (numbers)”，以便同一套代码可以服务于任何编号文件序列，而不仅限于图像。

## 公共入口点：`ScanSequencesRequest` (Public entry point: `ScanSequencesRequest`) {: #public-entry-point-scansequencesrequest }

扫描操作通过引擎的事件总线派发，而不是通过直接导入函数调用。发送一个 `ScanSequencesRequest`（定义在 `griptape_nodes.retained_mode.events.os_events` 中）并调用 `await GriptapeNodes.ahandle_request(...)`；处理程序会解析任何项目宏、执行目录列表，并在工作线程中运行 fileseq 解析，从而避免在深层目录上进行耗时较长的扫描时阻塞事件循环。

该请求接受单个 `path` 字段。示例：

```python
# Macro-form pattern. The {inputs} head is preserved on every emitted path.
ScanSequencesRequest(path="{inputs}/shot_a/render.####.exr")

# Plain absolute pattern. Round-trips identically.
ScanSequencesRequest(path="/work/render.####.png", policy=MissingItemPolicy.SKIP)

# Token-less path. Default `no_token_behavior=SINGLE_FILE` returns a one-item
# sequence containing exactly that file (or empty if it doesn't exist).
ScanSequencesRequest(path="/work/photo.png")

# Token-less path, but treat it as one frame of an implicit sequence and
# walk every matching sibling.
ScanSequencesRequest(
    path="/work/render.0002.png",
    no_token_behavior=NoTokenBehavior.EXPLORE_SEQUENCE,
)

# Strict mode: fail with INVALID_TEMPLATE if the path has no token.
ScanSequencesRequest(
    path="/work/render.0002.png",
    no_token_behavior=NoTokenBehavior.REJECT,
)

# Active range subset.
ScanSequencesRequest(path="{inputs}/render.####.exr", start_number=10, end_number=50)
```

成功时返回 `ScanSequencesResultSuccess`，携带以下字段：

- **`sequences: list[Sequence]`** — 应用策略后推断出的序列列表。每个 `Sequence.directory` 和 `entry.path` 都保持与您传入时相同的路径形式（宏形式输入，则宏形式输出）。
- **`has_entries: bool`** — 当且仅当至少有一个 Sequence 包含至少一个条目时为 `True`。正常执行完毕但未找到任何文件的扫描属于*带有 `has_entries=False` 的成功结果*，而非失败——需要在结果为空时立即报错的调用方可以自行检查 `has_entries`。
- **`directory_had_matching_files: bool`** — 当且仅当目录列表中至少有一个文件的基本名称 + 扩展名与目标形态匹配（即预过滤器接受了至少一个文件）时为 `True`。结合 `has_entries` 使用时，它可以告诉您扫描结果为空的*原因*：为 `False` 表示路径错误，或者基本名称/扩展名与任何文件都不匹配；为 `True` 但 `has_entries=False` 则表示文件确实存在，但零填充宽度对不上，*或者*有效子集范围将它们全部裁剪掉了。
- **`discovered_first: int | None`** / **`discovered_last: int | None`** — 在应用子集裁剪*之前*，磁盘上推断出的编号范围。只要 fileseq 从目录中推断出了至少一个编号，这两个字段就会被填充；如果目录列表没有产生任何匹配填充宽度的编号，则为 `None`。这使调用方无需猜测即可直接诊断出子集裁剪导致为空的情况——例如“请求了 90..100，但磁盘上只有 1..7”可以直接从这两个字段中得出。

这三个诊断字段使调用方无需解析 `result_details` 字符串即可区分路径错误、填充宽度错误和范围裁剪错误。当您获得了至少一个序列时，每个 `Sequence` 对象上的 `discovered_first`/`discovered_last` 仍然是读取范围的首选字段；顶层的这两个字段专门用于诊断结果为空的情况。

失败时返回 `ScanSequencesResultFailure`，其 `failure_reason` 要么是 `SequenceScanFailureReason`（`INVALID_TEMPLATE`、`INVALID_BOUNDS`、`ABORTED_AT_GAP`），要么是操作系统层的 `FileIOFailureReason`。失败专门保留给扫描根本无法继续进行的情况：

- `INVALID_TEMPLATE` — 无法解析路径字符串（宏语法错误、多标记模式、缺少文件名部分、包含无法解析的宏变量等）。当路径不包含任何序列标记且 `no_token_behavior` 为 `REJECT` 时，也会返回此原因。
- `INVALID_BOUNDS` — `start_number < 0` 或 `end_number < start_number`。
- `ABORTED_AT_GAP` — `ABORT` 策略在有效活动范围内遇到了至少一个缺失间隔。失败结果会在 `missing_item_numbers: list[int]` 中按升序填入所有缺失的整数键——UI 调用方可以一次性向创作者展示*所有*缺失的槽位，而无需每次重新运行只修复一个。
- `FileIOFailureReason` 值 — 底层目录列表操作失败（目录不存在、权限被拒绝等）。这些错误会通过 `FileIOFailureReason` 显式返回，而不会被归入空成功结果中。

### 节点级别：`fail_on_empty_result` (Node-level: `fail_on_empty_result`) {: #node-level-fail_on_empty_result }

标准节点库的 `ScanSequenceNode` 和 `ScanSplitSequenceNode` 均暴露了一个顶层参数 `fail_on_empty_result: bool = True`。当设为 `True`（默认）时，空的扫描结果会使节点走其 Failure 控制流分支，并附带根据上述诊断字段生成的详细状态消息。当设为 `False` 时，节点会以空输出成功完成，并在状态中注明已选择忽略空结果——适用于合理允许空扫描结果的工作流（例如可能什么都扫不到的轮询清理任务）。

### 节点级别：*当没有序列标记时* (Node-level: *When there's no sequence marker*) {: #node-level-when-theres-no-sequence-marker }

这两个扫描节点还在折叠的 *Advanced Sequence Control* 参数组内，将 `NoTokenBehavior` 选项暴露为一个名为 **When there's no sequence marker (e.g., ###)** 的友好下拉菜单。三个选项与引擎枚举的对应关系如下：

| 下拉菜单标签                       | 引擎枚举值         |
| ---------------------------------- | ------------------ |
| *Treat as a single file*（默认）   | `SINGLE_FILE`      |
| *Treat as part of a sequence*      | `EXPLORE_SEQUENCE` |
| *Fail unless a token is present*   | `REJECT`           |

同一个下拉菜单还驱动节点内部的相对边界发现探测（当 *Start at* / *End at* 设置为 *Relative …* 时），因此普通单文件路径不会仅仅因为节点在嗅探偏移量就被意外展开为序列。

节点库和节点代码绝不应直接导入底层的扫描器模块——请求总线是唯一的公共调用路径。
