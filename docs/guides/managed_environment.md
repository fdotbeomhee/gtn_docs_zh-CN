# 在受管环境中运行 (Running in a Managed Environment) {: #running-in-a-managed-environment }

通常情况下，引擎会自行管理其算子库：下载算子库、为每个库构建独立的 Python 环境，并安装各个库所需的软件包。但有些工作室更倾向于使用他们管理其他应用程序所用的相同工具（如 Rez 或 Conda 等包管理器、容器镜像或内部启动器）来亲自完成这些工作。本页面面向负责搭建此类环境的人员。如果你是创作者（Artist），可以直接跳到文末阅读简明说明：[创作者看到的效果](#what-artists-see)。

在受管环境中：

- 由环境决定加载哪些算子库，以及加载哪个版本。
- 引擎绝不下载、更新或安装算子库，也绝不构建 Python 环境。
- 每个算子库的 Worker 进程都可以在该库所需的环境中启动。

## 三项核心设置 (The three settings) {: #the-three-settings }

| 配置项 | 设置方式 | 用途 |
| :--- | :--- | :--- |
| `GTN_LIBRARY_PATHS` | 环境变量 | 环境所提供的算子库列表。 |
| `library.provisioned_by` | 配置项，或 `GTN_CONFIG_LIBRARY__PROVISIONED_BY=environment` | 告知引擎由外部环境提供算子库及其依赖包。 |
| `worker.command_prefix` | 配置项，或 `GTN_CONFIG_WORKER__COMMAND_PREFIX`（JSON 列表） | 在各个算子库各自所需的环境中启动其 Worker 进程。 |

### `GTN_LIBRARY_PATHS` {: #gtn_library_paths }

算子库清单文件（`griptape_nodes_library.json`）或用于搜索它们的文件夹列表，采用操作系统分隔 `PATH` 条目的相同方式进行分隔（macOS 与 Linux 使用 `:`，Windows 使用 `;`）：

```bash
export GTN_LIBRARY_PATHS="/studio/libs/lib_foo/griptape_nodes_library.json:/studio/libs/lib_bar"
```

每个条目都会像 `libraries_to_register` 中的条目一样处理，并且这些算子库会在 `libraries_to_register` 中的库之前加载。相对路径会相对于工作区（workspace）进行解析。无论由谁提供算子库，此变量均会生效；只有 `environment` 模式会将加载范围严格限制在此列表内。请在启动引擎的环境中设置该变量：项目的环境设置不会改变它。

### `library.provisioned_by` {: #libraryprovisioned_by }

`engine`（默认值）是引擎的常规行为：由引擎自行调配管理算子库。当引擎在已经包含其所需的全部算子库和软件包的环境中启动时，请将其设置为 `environment`：

```bash
export GTN_CONFIG_LIBRARY__PROVISIONED_BY=environment
```

除 `engine` 或 `environment` 之外的任何值都会被视为 `environment` 并在日志中记录为错误，因此拼写错误的值绝不会触发任何下载、构建或安装操作。修正该值即可恢复引擎自身的调配机制。

使用 `environment` 时：

- 仅加载 `GTN_LIBRARY_PATHS` 中的算子库。所有其他已配置的算子库（`libraries_to_register` 中的条目以及沙盒库 Sandbox Library）都会列出问题提示："This library was not loaded because the engine is running in an environment that provides its libraries, and this library is not one of them."（由于引擎运行在提供算子库的环境中，且此库不在其中，因此未加载此库。）
- `libraries_to_download` 会被忽略，不会下载、更新或同步任何内容。下载、更新、切换版本或同步算子库的请求均会失败，并提示由环境管理算子库。
- 检查算子库更新时会报告没有可用更新，并说明更新来自外部环境，而不会连接其 Git 远程仓库。
- 不会扫描或加载沙盒库（Sandbox Library），从文件添加沙盒节点也会失败并提示由环境管理算子库，除非环境显式允许使用沙盒（请参阅 [`library.sandbox_enabled`](#librarysandbox_enabled)）。
- 不会创建 `.venv` 或 `.venv-exec` 文件夹，也不会使用先前运行遗留下的这些文件夹。
- 声明了依赖另一个算子库的库，只能由 `GTN_LIBRARY_PATHS` 中的算子库来满足。如果环境未提供该依赖库，算子库会报告缺失依赖，而不是去下载它。引擎会将依赖项的仓库名称与每个库路径中的文件夹名称进行匹配（忽略字母大小写，并将 `-` 和 `_` 视为相同），因此请在路径中保留以仓库命名的文件夹（例如，`griptape-nodes-library-openexr` 对应 `.../griptape_nodes_library_openexr/griptape_nodes_library.json`）。
- 创作者自己的配置文件会保持原样：未加载的算子库条目不会被移除。

### `library.sandbox_enabled` {: #librarysandbox_enabled }

有些工作室希望允许创作者开发自己的节点，同时将其他所有内容保持在受管环境的控制之下。`library.sandbox_enabled`（或 `GTN_CONFIG_LIBRARY__SANDBOX_ENABLED`）用于开启或关闭沙盒库（即 **Settings → Library → Sandbox Settings** 中的文件夹）：

| 取值 | 当由引擎调配算子库时 (`engine`) | 在环境模式下 (`environment`) |
| :--- | :--- | :--- |
| 未设置（默认） | 开启 (On) | 关闭 (Off) |
| `true` | 开启 (On) | 开启 (On) |
| `false` | 关闭 (Off) | 关闭 (Off) |

若要在环境模式下允许创作者保留沙盒功能：

```bash
export GTN_CONFIG_LIBRARY__PROVISIONED_BY=environment
export GTN_CONFIG_LIBRARY__SANDBOX_ENABLED=true
```

设置后：

- 会扫描并加载沙盒库（Sandbox Library），并且可以添加沙盒节点。
- 不会为沙盒库构建虚拟环境。沙盒节点导入的所有内容必须已经存在于当前环境中；导入缺失包的节点会直接报告导入错误。
- 仅放行沙盒库。环境未列出的所有其他算子库仍会被拒绝。

当沙盒关闭时，不会扫描或加载它，添加沙盒节点也会失败并说明原因。该设置接受任意大小写形式的 `true` 或 `false`；环境变量传入的任何其他值都会在引擎日志中报告并被忽略，从而继续沿用默认值。

`ReloadSandboxLibraryRequest` 仅重新加载沙盒库，因此新增或修改的节点文件无需重启引擎即可显示。其他算子库保持已加载状态，其 Worker 进程也继续运行。在编辑器中，点击 **Refresh Sandbox** 即可发送该请求（参阅 [griptape-vsl-gui#3130](https://github.com/griptape-ai/griptape-vsl-gui/pull/3130)）。工作流中已存在的节点会保留其创建时的版本，直到你重新创建它们。如果重新加载中途失败（例如某个节点文件存在拼写错误），沙盒将保持未加载状态，直到后续重新加载成功。沙盒重新加载与全量算子库重新加载绝不会重叠执行：后启动的操作会等待先启动的操作完成。当沙盒处于关闭状态时，该请求会失败并说明原因。

### `worker.command_prefix` {: #workercommand_prefix }

在独立 Worker 进程中运行的算子库会使用引擎自身的 Python 解释器（通过其完整路径）启动：`/path/to/python -m griptape_nodes.worker --library-name "Foo Library"`。`worker.command_prefix` 是放置在该命令前的一组词（列表），以便你的工具可以先准备好环境，然后在其中运行 Worker。该环境只需要与引擎版本一致的 `griptape-nodes-engine` 包以及该算子库的依赖项，不需要完整的 Griptape Nodes 应用。

```bash
export GTN_CONFIG_WORKER__COMMAND_PREFIX='["env-tool", "run", "engine=={engine_version}", "python-{python_version}", "{library_request}", "--"]'
```

系统会为每个 Worker 填充以下占位符：

| 占位符 | 填充内容 |
| :--- | :--- |
| `{library_request}` | 该算子库在 `GTN_LIBRARY_WORKER_REQUESTS` 中的条目（见下文）。 |
| `{library_name}` | 算子库在其清单中编写的 `name` 名称。 |
| `{engine_version}` | 当前运行引擎的版本号，例如 `0.103.0`。 |
| `{python_version}` | 引擎运行所使用的 Python 版本（主版本号.次版本号），例如 `3.12`。 |

完全等于 `{library_request}` 的单个词会按条目中以空格分隔的各个部分拆分为多个词，因此一个条目可以指定多个软件包。如果嵌在更长的词内部，则会直接作为普通文本替换。

命令前缀无法改变运行 Worker 的 Python 解释器：它始终是引擎自身的解释器。请针对该 Python 版本准备每个 Worker 的环境，例如向你的环境工具请求 `python-{python_version}`。否则，包含编译组件的软件包可能会针对不同的 Python 版本构建，导致导入失败。请从准备好的环境中（而不是从某个虚拟环境中）启动引擎本身，以免 Worker 混入来自该虚拟环境的软件包。

`GTN_LIBRARY_WORKER_REQUESTS` 用于声明每个算子库的 Worker 需要什么。条目格式为 `<library name>=<request>`，以类似 `PATH` 条目的方式分隔，其中库名称为算子库清单中的 `name`：

```bash
export GTN_LIBRARY_WORKER_REQUESTS="Foo Library=lib_foo==1.4.2:Bar Library=lib_bar==2.0.1"
```

由于各条目采用与 `PATH` 相同的方式分隔，因此在 macOS 和 Linux 上 `<request>` 不能包含 `:`，在 Windows 上不能包含 `;`。与 `GTN_LIBRARY_PATHS` 一样，请在启动引擎的环境中设置它：项目的环境设置不会改变它。

如果前缀使用了 `{library_request}`，而某个算子库没有对应的条目：

- 当 `library.provisioned_by` 设为 `environment` 时，不会启动该算子库的 Worker。其节点仍可编辑，但在运行节点时会提示环境未指明其 Worker 需要哪些软件包。由于引擎自身的环境并未为该库做好准备，因此绝不会在不带前缀的情况下直接启动 Worker。
- 当设为 `engine` 时，Worker 会像未配置前缀一样，在不带前缀的情况下启动。

如果设置了前缀但无法使用（例如 `GTN_CONFIG_WORKER__COMMAND_PREFIX` 不是由词组成的 JSON 列表），引擎日志中会报告该错误。当 `library.provisioned_by` 设为 `environment` 时，所有 Worker 都会因该原因被拒绝启动，而不会在不带前缀的情况下启动。

Worker 会继承引擎启动时所处的环境变量，外加引擎按名称设置的少数几个变量（`PYTHONUNBUFFERED`、静态文件服务器地址，以及 Worker 用于连接引擎的两个 `GTN_WORKER_CHANNEL_` 变量）。引擎会排除 `GRIPTAPE_NODES_LICENSE` 和 `GT_CLOUD_API_KEY`：Worker 改为向引擎请求所需的所有密钥。引擎不会复制其他变量，也不会修改你的环境工具所设置的任何变量，因此由你的工具决定 Worker 环境中包含哪些内容。

如果 Windows 机器会使用该前缀，请保持前缀中不包含带引号的参数：Windows 上的部分 Shell 会丢弃参数内部的双引号。

## 在不遮蔽引擎包的前提下添加导入文件夹 (Adding import folders without shadowing the engine) {: #adding-import-folders-without-shadowing-the-engine }

Python 会在引擎自身的软件包之前优先搜索 `PYTHONPATH` 中的文件夹，因此如果其中包含引擎所用软件包（如 `pydantic`）的不同版本副本，可能会导致引擎无法启动。若要让模块能够从节点中导入且不冒这一风险，请改将它们的文件夹列在 `GTN_APPEND_PYTHONPATH` 中。引擎会将它们追加到搜索路径的末尾（即引擎自身软件包及各个算子库软件包之后）。请按照系统分隔 `PATH` 条目的方式分隔多个文件夹：

```bash
export GTN_APPEND_PYTHONPATH="/opt/pipeline/python:/opt/tools/python"
```

## 只读文件夹中的算子库 (Libraries in read-only folders) {: #libraries-in-read-only-folders }

你可以从创作者无写入权限的文件夹（例如网络驱动器）共享算子库。此机制在 `library.provisioned_by` 为默认值 `engine` 时适用；当设为 `environment` 时，引擎根本不会构建任何 Python 环境。

对于按路径注册的每个算子库，引擎会构建两个 Python 环境：用于编辑的 `.venv` 和用于运行节点的 `.venv-exec`。按路径注册的算子库是指列在 `GTN_LIBRARY_PATHS` 或 `libraries_to_register` 中，或通过 **Add Library** 添加的库。默认情况下，这两个环境都会生成在算子库的 `griptape_nodes_library.json` 旁边。

### 选择环境的存放位置 (Choose where environments go) {: #choose-where-environments-go }

将 `library.environments_directory` 设置为引擎具有写入权限的文件夹：

```bash
export GTN_CONFIG_LIBRARY__ENVIRONMENTS_DIRECTORY=/local/gtn_environments
```

每个算子库都会在该文件夹内拥有自己的子文件夹，名称由算子库名加上根据其位置派生的简短代码组成。相对路径会相对于工作区（workspace）解析。修改后请重启引擎以使其生效。

引擎此前已在算子库旁边构建好的环境会保留在原处。重置（Reset）算子库不会移除它们，因此一旦不再需要，请自行手动删除。按包名安装的算子库不受此设置影响，它们存放在引擎数据目录中（可通过 `GTN_ENGINE_DATA_DIR` 移动）。

### 未设置此项时的行为 (Without the setting) {: #without-the-setting }

在 macOS 和 Linux 上，引擎会自动检测到算子库所在的文件夹为只读状态。此时它会改为在引擎数据目录内的 `library_environments/<library>-<code>/` 中构建环境，并在日志中记录环境的生成位置。在 Windows 上不会执行此自动回退，因此请显式设置 `library.environments_directory`。

### 预先构建好的环境 (Environments built ahead of time) {: #environments-built-ahead-of-time }

如果有人已经在只读算子库旁边预先构建好了可用的 `.venv`，只要其中已经包含了该算子库所需的全部软件包，引擎就会直接使用它。引擎在不向文件夹写入任何内容且不联网的情况下检查这一点。如果缺少某个软件包，算子库将加载失败，并在错误消息中提示你设置 `library.environments_directory`。

如果你的外部环境中已经包含了各个算子库所需的全部软件包，请按照 [`library.provisioned_by`](#libraryprovisioned_by) 中的说明，改将 `library.provisioned_by` 设置为 `environment`。

## 启动器脚本示例 (Example launcher) {: #example-launcher }

启动器只需设置好上述变量，并在准备好的环境内部启动引擎即可：

```bash
#!/bin/sh
export GTN_LIBRARY_PATHS="/studio/libs/lib_foo/griptape_nodes_library.json:/studio/libs/lib_bar/griptape_nodes_library.json"
export GTN_LIBRARY_WORKER_REQUESTS="Foo Library=lib_foo==1.4.2:Bar Library=lib_bar==2.0.1"
export GTN_CONFIG_LIBRARY__PROVISIONED_BY=environment
export GTN_CONFIG_WORKER__COMMAND_PREFIX='["env-tool", "run", "engine=={engine_version}", "{library_request}", "--"]'
exec gtn
```

大多数包管理器都可以代你设置这些变量：每个算子库的包将自身添加到 `GTN_LIBRARY_PATHS` 和 `GTN_LIBRARY_WORKER_REQUESTS` 中，而启动包则统一设置 `library.provisioned_by` 和 `worker.command_prefix`。

## 创作者看到的效果 (What artists see) {: #what-artists-see }

- 编辑器中显示的算子库即工作室环境所提供的库。你自行在 **Settings → Library** 下添加的算子库仍会显示，但会标记为未加载（not loaded），并附带说明指出当前环境未提供该库。请联系负责管理工作室环境的人员将其加入。
- 无法从编辑器中安装、更新或切换算子库版本；这些变更均由工作室的环境统一提供。
- 沙盒库（Sandbox Library）仅在工作室允许时可用。启用时，刷新沙盒仅会重新加载沙盒本身；若要加载工作室自有算子库的变更，则需要重新启动引擎。
- 如果运行节点时提示其 Worker 无法启动，原因是环境未指明它需要哪些软件包，则说明环境中缺少该算子库的配置条目。此时编辑该节点和保存工作流仍然可以正常进行。

有关所有配置项及其对应的环境变量，请参阅[配置参考手册](../reference/configuration_reference.md)。
