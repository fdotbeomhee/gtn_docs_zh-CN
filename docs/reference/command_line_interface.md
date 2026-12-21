# Griptape Nodes 命令行界面 (CLI) {: #griptape-nodes-command-line-interface-cli }

如果您是第一次接触命令行界面 (CLI)，CLI 是一种通过输入文本命令（而不是点击图形界面中的按钮）与软件交互的方式。Griptape Nodes 通过 `griptape-nodes`（或简写别名 `gtn`）命令提供 CLI，使您能够在终端中与 Griptape Nodes 进行交互。

`griptape-nodes`（或其简写别名 `gtn`）是专为启动和管理您计算机上的 Griptape Nodes 引擎安装环境而设计的命令行工具。该工具负责处理诸如初始化工作区、管理配置设置以及启动驱动基于网页的 Griptape Nodes 编辑器的引擎等任务。工作流的实际创建和编辑则是在运行引擎后打开的网页界面中完成的。

## 基本用法 (Basic Usage) {: #basic-usage }

```
griptape-nodes [options] [COMMAND]
```

如果未指定子命令，该工具默认执行 `engine` 命令。

## 命令 (Commands) {: #commands }

### `engine`（默认命令） {: #engine-default-command }

运行 Griptape Nodes 引擎。

```
griptape-nodes engine
```

这将启动 Griptape Nodes 引擎，并在 https://nodes.griptape.ai 打开网页界面。

### `init` {: #init }

为 Griptape Nodes 初始化一个新工作区：设置您的 API 密钥、工作区目录、存储后端以及（可选的）额外节点库。再次运行它会重新执行相同的交互提示，方便您日后修改其中的任何设置。

```
griptape-nodes init [options]
```

选项：

- `--api-key` - 直接指定您的 Griptape API 密钥，跳过交互提示
- `--workspace-directory` - 直接指定您的工作区目录，跳过交互提示
- `--storage-backend` - 设置存储后端（`local` 或 `gtc`），跳过交互提示
- `--bucket-name` - 当设置了 `--storage-backend gtc` 时，指定要使用的存储桶名称（现有或新建）
- `--register-diffusers-library` / `--no-register-diffusers-library` - 安装（或跳过）Griptape Nodes Diffusers Library
- `--no-interactive` - 在不弹出任何交互提示的情况下运行初始化，仅使用传入的标志和默认值
- `--hf-token` - 设置用于下载受限模型的 Hugging Face 令牌
- `--config key=value` - 设置任意配置值；可重复传入该标志以设置多个值（例如 `--config log_level=DEBUG --config workspace_directory=/tmp`）
- `--secret key=value` - 设置任意密钥值；可重复传入该标志以设置多个值（例如 `--secret MY_API_KEY=abc123`）

### `config` {: #config }

管理您的 Griptape Nodes 配置。

```
griptape-nodes config SUBCOMMAND
```

子命令：

- `show [config_path]` - 显示当前配置。不带参数时，以 JSON 格式打印整个合并后的配置；传入点分路径（例如 `workspace_directory`）时，仅打印该配置项的值
- `list` - 按优先级顺序引出构成当前配置的所有配置文件
- `reset` - 将您的配置重置为默认值

有关可通过此方式读取或设置的完整配置项列表，请参阅[配置参考 (Configuration Reference)](configuration_reference.md)。

### `self` {: #self }

管理 CLI 安装环境本身。

```
griptape-nodes self SUBCOMMAND
```

子命令：

- `uninstall` - 卸载 CLI，移除其配置目录、数据目录以及已安装的可执行文件
- `version` - 显示 CLI 的当前版本
- `info` - 打印用于调试的系统信息报告：包含引擎版本和安装来源、平台和 Python 详情、配置路径、配置层级堆栈（包含每一层对应的文件及任何解析错误）、当前生效的设置、已设置哪些 API 密钥、每个已注册的节点库及其版本，以及任何项目模板。该输出可以安全地直接粘贴到 Bug 报告中——API 密钥和其他凭据均已被脱敏移除，主目录路径会替换为 `~`，您的用户名会替换为 `<user>`。末尾还会打印移除项的数量统计，以便区分本身为空的设置与被脱敏隐藏的设置
    - `env` 和 `runtime` 层没有对应的实体文件：`env` 会列出已设置的 `GTN_CONFIG_*` 变量名称（省略其值，因为下方合并后的配置已经显示了每个变量的最终解析值），而 `runtime` 则显示由当前活动项目锁定的工作区目录
    - `--show-identity` - 保留真实的主目录路径和您的用户名，而不替换为 `~` 和 `<user>`。凭据信息仍会被移除
    - 若要将相同的信息*连同*您的日志文件一起收集为单个可分享的文件，请使用 [`diagnostics collect`](#diagnostics)

### `libraries` {: #libraries }

管理本地节点库。有关安装和管理节点库的完整指南，请参阅[节点库 (Libraries)](../guides/libraries.md)。

```
griptape-nodes libraries SUBCOMMAND
```

子命令：

- `sync` - 将每个已注册的节点库更新到其最新版本
    - `--overwrite` - 在更新之前丢弃节点库克隆目录中任何未提交的本地更改
- `download <git_url>` - 从 Git 克隆一个节点库并将其注册
    - `--branch` - 要检出的分支、标签或提交
    - `--target-dir` - 要克隆到的目标目录名称
    - `--download-dir` - 节点库克隆所在的父目录
    - `--overwrite` - 如果该节点库的目录已存在，则将其覆盖

### `models` {: #models }

管理从 Hugging Face Hub 下载的 AI 模型——即运行工作流时本地扩散模型节点或 LLM 节点所调用的模型。

```
griptape-nodes models SUBCOMMAND
```

子命令：

- `download <model_id>` - 从 Hugging Face Hub 下载模型（例如 `microsoft/DialoGPT-medium`）
    - `--local-dir` - 将模型下载到的本地目录
    - `--revision` - 要下载的 Git 版本引用（默认为 `main`）
- `list` - 列出当前本地缓存中的所有模型文件及其磁盘占用大小
- `delete <model_id>` - 从本地缓存中删除某个模型的文件
- `search [query]` - 在 Hugging Face Hub 上搜索模型
    - `--task` - 按任务类型筛选结果（例如 `text-generation`）
    - `--limit` - 返回的最大结果数量（默认为 20，上限为 100）
    - `--sort` - 结果排序依据的字段（默认为 `downloads`）
    - `--direction` - 排序方向（默认为 `desc`）
- `downloads status [model_id]` - 显示单个模型的下载进度/状态；如果未指定模型，则显示所有已跟踪模型的下载状态
- `downloads list` - 列出所有已跟踪的模型下载任务及其状态
- `downloads delete <model_id>` - 删除某个模型的下载状态跟踪记录（不会删除模型文件本身；删除模型文件请使用 `models delete`）

### `doctor` {: #doctor }

检查您的 Griptape Nodes 安装环境，并以表格形式打印检查结果，同时为需要修复的问题提供修复建议。

```
griptape-nodes doctor
```

每项检查的结果会显示为 **PASS**（通过）、**WARN**（警告：当前可用，但日后可能会引发问题）或 **FAIL**（失败：当前已损坏）。检查项目包括：

- **Workspace** - 您的工作区目录存在且可写入
- **Disk Space** - 工作区所在驱动器有足够的空间用于保存工作流和安装节点库
- **Libraries** - 每个已注册的节点库均成功加载，且没有任何节点库出现节点缺失
- **Secrets** - 节点库要求的每个 API 密钥均已设置值
- **Log Capture** - 引擎日志正在正常写入文件，以便日后收集排查
- **Cloud Connection** - 当前计算机可以访问 Griptape Cloud（编辑器需要通过它与引擎通信）

当有检查项为 **FAIL** 时，命令会以非零状态码退出，因此可以安全地在自动化脚本中使用。仅有警告时退出状态码仍为零。

相同的检查结果也会作为 `doctor.json` 保存在诊断包内部，以便查阅您 Bug 报告的技术人员看到与您所见完全一致的结果。

### `diagnostics` {: #diagnostics }

将排查当前安装环境问题所需的所有信息收集打包为一个独立的 zip 文件，方便您作为附件添加到 Bug 报告中。

```
griptape-nodes diagnostics SUBCOMMAND
```

子命令：

- `collect` - 生成一份诊断包：包含您的日志文件、当前生效的设置、每个节点库和项目及其加载状态，以及来自 [`doctor`](#doctor) 的健康检查结果
    - `--output`, `-o` - 诊断包的写入位置。如果指定目录，则会在该目录下自动生成文件名；默认为当前目录
    - `--skip-logs` - 不将引擎的日志文件包含在诊断包中
    - `--skip-libraries` - 不事先加载节点库。速度更快，但诊断包将无法指明哪些节点库加载失败
    - `--show-identity` - 保留真实的主目录路径和您的用户名，而不替换为 `~` 和 `<user>`

不会向任何地方上传任何数据。该文件仅写入您的本地计算机，完全由您自行决定是否分享。

诊断包由知晓自身 API 密钥的引擎直接生成，因此它会在收集的每一个文件中查找并移除这些密钥——以及任何具有凭据特征的内容。诊断包内的 `manifest.json` 会统计每一处脱敏移除记录，`README.md` 则用通俗易懂的语言说明了每个文件的用途。

有关编辑器和桌面应用中的等效功能，请参阅[导出引擎日志 (Exporting engine logs)](../troubleshooting.md#exporting-engine-logs)。

## 配置存储位置 (Configuration) {: #configuration }

Griptape Nodes 将其配置文件存储在以下位置：

- 配置目录：`~/.config/griptape_nodes` (macOS/Linux) 或 `%USERPROFILE%\.config\griptape_nodes` (Windows)
- 数据目录：`~/.local/share/griptape_nodes` (macOS/Linux) 或 `%USERPROFILE%\.local\share\griptape_nodes` (Windows)
- 配置文件：配置目录下的 `griptape_nodes_config.json`
- 环境变量文件：配置目录下的 `.env`

将 `GTN_ENGINE_CONFIG_DIR` 或 `GTN_ENGINE_DATA_DIR` 设置为绝对路径，即可使用其他配置目录或数据目录。请参阅[引擎配置 (Configuration)](../guides/configuration.md)。

Griptape Nodes Desktop 将这两个目录保存在其自身的应用程序数据文件夹内，以免与手动安装的引擎发生冲突。有关具体路径，请参阅[卸载 Griptape Nodes (Uninstalling Griptape Nodes)](../uninstalling.md#griptape-nodes-desktop)。

## 基本工作流程 (Workflow) {: #workflow }

典型使用流程：

1. 运行 `griptape-nodes init` 设置您的工作区和 API 密钥
1. 运行 `griptape-nodes` 启动引擎
1. 使用打开的网页界面创建和管理您的工作流
