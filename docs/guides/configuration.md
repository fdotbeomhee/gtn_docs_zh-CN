# 引擎配置 (Engine Configuration) {: #engine-configuration }

在本地计算机上运行 Griptape Nodes 引擎时，系统提供了一系列用于管理配置设置的工具。在构建和管理复杂项目或与团队成员共享项目时，理解配置设置的加载方式至关重要。

> 在安装期间，`gtn init` 已自动运行。

> 正在查找特定设置？[配置参考 (Configuration Reference)](../reference/configuration_reference.md) 按类别列出了每个设置及其类型、默认值、环境变量和说明。

## 在编辑器中编辑设置 (Editing Settings in the Editor) {: #editing-settings-in-the-editor }

修改设置的推荐方式是使用编辑器内置的**配置编辑器 (Configuration Editor)**：

1. 打开编辑器顶部栏中的 **Settings** 菜单，然后选择 **All Settings**。同一子菜单中还提供了直接入口（例如 **Engine Settings** 或 **Library Settings**），可在对应类别下直接打开配置编辑器。
1. 在左侧边栏中选择一个类别——**Editor Settings**、**Engine Settings**、**File System**、**Libraries**、**Library Settings**、**MCP Servers**、**API Keys & Secrets**——或者使用顶部的搜索框按名称筛选设置。
1. 修改值。配置编辑器会自动将其写入您的配置文件。

部分设置仅在引擎重启后生效——`static_server_base_url` 便是其中一例（请参阅[静态文件服务器配置](#static-file-server-configuration)）。

本页其余部分将介绍底层机制：配置编辑器写入的文件和环境变量，以及它们的合并规则。仅当您需要自动化部署、无头 (headless) 运行或与团队共享配置时，才需要直接编辑这些文件。

## 配置加载 (Configuration Loading) {: #configuration-loading }

Griptape Nodes 采用特定的搜索顺序从环境变量和配置文件中加载设置。理解这一过程是管理环境配置的关键。

1. **环境变量 (`.env`)**
    环境变量用于安全地存储 API 密钥等敏感机密信息。Griptape Nodes 会自动加载 env 文件，使这些密钥可供应用程序使用。

    - 主 `.env` 文件从引擎配置目录加载：`xdg_config_home() / "griptape_nodes" / ".env"`（通常为 `~/.config/griptape_nodes/.env`），或在设置了 `GTN_ENGINE_CONFIG_DIR` 变量时从 `GTN_ENGINE_CONFIG_DIR/.env` 加载。
    - 该文件用于存放诸如 `GT_CLOUD_API_KEY`、`OPENAI_API_KEY` 之类的机密信息。
    - 若要在不更改引擎启动的每个程序的 `XDG_*` 变量的情况下移动引擎自身的目录，请在引擎启动前将 `GTN_ENGINE_CONFIG_DIR`、`GTN_ENGINE_DATA_DIR` 或 `GTN_ENGINE_STATE_DIR` 设置为绝对路径。每个变量都会替换其所指定的整个 `griptape_nodes` 目录（配置、数据或状态），不会在其后追加任何子路径。相对路径值会被忽略。

    > 您通常无需直接操作这些文件。Griptape Nodes 会通过其 Settings 对话框管理您的环境变量。

1. **配置文件 (`griptape_nodes_config.json`)**
    配置文件保存了 Griptape Nodes 运行所需的重要信息（例如节点库的查找位置）以及用于自定义 Griptape Nodes 体验的用户首选项。

    - 如果未找到任何配置文件，Griptape Nodes 将使用内置默认值运行。
    - 配置文件始终为 JSON 格式 (`griptape_nodes_config.json`)。设置最多从三个此类文件外加运行时覆盖项和环境变量中加载，并按优先级顺序合并：
    - **加载顺序（编号较小的先加载；编号较大的覆盖前者）：**
        1. **内置默认值 (Built-in defaults)** — 内置在应用程序中的默认值。
        1. **用户配置 (User config)** — `~/.config/griptape_nodes/griptape_nodes_config.json`。当前计算机的全局设置。
        1. **项目邻近配置 (Project-adjacent config)** — `<project_dir>/griptape_nodes_config.json`。当某个项目被设为活动状态时加载。可用于随项目文件一起分发共享的默认配置。
        1. **工作区配置 (Workspace config)** — `<workspace_dir>/griptape_nodes_config.json`。在项目处于活动状态且其工作区解析完成后加载。若没有活动项目，则仅应用用户配置和环境变量。可用于配置优先于共享项目配置的单用户覆盖项。当工作区目录与项目目录相同时，该文件与项目邻近配置是同一个文件，不会重复加载两次。
        1. **按项目工作区覆盖 (Per-project workspace override)** — 当活动项目的路径与（用户配置中的）`project_workspaces` 映射中的某个键匹配时，将应用该工作区目录。这仅会设置 `workspace_directory`，并覆盖上述配置文件中的任何值。由于没有文件保存该运行时状态，它在 `gtn self info` 中显示为 `runtime` 层，且在其处于活动状态时，通过设置修改 `workspace_directory` 不会改变它。项目模板自身的 `workspace_dir` 以及从父项目继承的工作区也以同样的方式应用。打开未声明这些内容的项目会锁定用户配置中已指定的值，该值仍显示为用户配置层且保持可编辑，修改后将在下次打开项目时生效。详情请参阅[工作区 (Workspace)](projects/workspace.md#per-project-workspace-overrides)。
        1. **环境变量 (Environment variables)** — `GTN_CONFIG_*` 前缀（最高优先级）。详见下文。
    - **覆盖优先级：** 后加载文件中的设置会覆盖先加载文件中的设置。

1. **默认值与合并 (Defaults and Merging)**
    Griptape Nodes 为各种选项（包括默认工作区目录）提供了内置默认设置。除非被已发现的配置文件中加载的设置覆盖，否则将使用这些默认值。

    - 从第一个找到的配置文件中加载的设置会覆盖内置默认值。
    - 如果在所有搜索路径中均未找到配置文件，应用程序将仅使用内置默认值。
    - 一个关键的默认值是 `workspace_directory`，如果加载的配置文件中未指定，它默认为 `<current_working_directory>/GriptapeNodes`。
    - 空值表示其所在的文件未设置该配置项。清空某个设置等同于将其从该文件中移除，因此列表中的下一个文件（或内置默认值）将代之生效——您无需手动删除该条目。

1. **运行时管理 (`ConfigManager`)**
    初始设置加载完成后，`ConfigManager` 会使用最终解析出的配置（尤其是工作区目录）来处理运行时操作。它负责将用户特定的更改（如已注册的工作流）保存回工作区内的配置文件中。

    - 设置加载完成后，`ConfigManager` 将使用最终解析出的 `workspace_directory`。
    - 运行时所做的修改（例如注册自定义工作流）通常由 `ConfigManager` 保存到位于该已解析 `workspace_directory` 内的 `griptape_nodes_config.json` 文件中。

## 加载示例 (Loading Examples) {: #loading-examples }

以下几个场景展示了配置文件的查找和加载过程：

**场景 1：使用默认设置**

- 您运行 `gtn init` 并接受默认设置。

- `gtn init` 会创建 `~/.config/griptape_nodes/griptape_nodes_config.json` 和 `~/.config/griptape_nodes/.env`。它会将 `.json` 文件中的 `workspace_directory` 设置为指向 `<current_directory_where_init_was_run>/GriptapeNodes`。

- 之后您从 `/home/user/my_project/` 运行 `gtn`。

- **文件结构：**

    ```
    /home/user/
        my_project/          <-- CWD when running 'gtn'
            GriptapeNodes/   <-- Default Workspace (may contain runtime saved config)
            my_flow.graph.json
        .config/
            griptape_nodes/
                .env                     # Loaded for environment variables
                griptape_nodes_config.json # Contains workspace_directory = /home/user/my_project/GriptapeNodes
    ```

- **加载过程：**

    1. 加载内置默认值。
    1. 加载 `~/.config/griptape_nodes/griptape_nodes_config.json`（已找到！），并将其合并覆盖到默认值之上。
    1. **结果：** `workspace_directory` 被设置为 `/home/user/my_project/GriptapeNodes`。随后由 `ConfigManager` 管理的运行时更改将保存到 `/home/user/my_project/GriptapeNodes/griptape_nodes_config.json`。

**场景 2：自定义工作区**

- 您运行 `gtn init --workspace-directory /data/gtn_work`。

- `gtn init` 会创建 `~/.config/griptape_nodes/griptape_nodes_config.json`（设置 `workspace_directory = "/data/gtn_work"`）和 `~/.config/griptape_nodes/.env`。

- 您可能会手动创建 `/data/gtn_work/griptape_nodes_config.json` 来存储工作区特定的设置。

- 您从 `/home/user/some_dir/` 运行 `gtn`。

- **文件结构：**

    ```
    /home/user/
        some_dir/            <-- CWD when running 'gtn'
        .config/
            griptape_nodes/
                .env                     # Loaded for environment variables
                griptape_nodes_config.json # Contains workspace_directory = /data/gtn_work
    /data/
        gtn_work/            <-- Custom Workspace
            griptape_nodes_config.json # Workspace config (also where runtime changes are saved)
            project_flows/
    ```

- **加载过程：**

    1. 加载内置默认值。
    1. 加载 `~/.config/griptape_nodes/griptape_nodes_config.json`（已找到！），并将其合并覆盖到默认值之上。这会将 `workspace_directory` 设置为 `/data/gtn_work`。
    1. 解析工作区并加载 `/data/gtn_work/griptape_nodes_config.json` 作为工作区配置，将其合并覆盖到用户配置之上。
    1. **结果：** `workspace_directory` 为 `/data/gtn_work`。工作区配置中的设置会针对该工作区覆盖用户配置。运行时更改将保存回 `/data/gtn_work/griptape_nodes_config.json`。

**场景 3：无用户配置（内置默认值）**

- 您尚未运行 `gtn init`，或者删除了 `~/.config/griptape_nodes/`。

- 您在没有活动项目的情况下从 `/home/user/my_project/` 运行 `gtn`。

- **文件结构：**

    ```
    /home/user/
        my_project/          <-- CWD when running 'gtn'
            GriptapeNodes/   <-- Default workspace location
            my_flow.graph.json
    ```

- **加载过程：**

    1. 加载内置默认值。
    1. 检查 `~/.config/griptape_nodes/griptape_nodes_config.json`（假设未找到）。
    1. 没有活动项目，因此不加载项目邻近配置。
    1. **结果：** 应用程序使用内置默认值运行。`workspace_directory` 回退到其默认值 `<current_working_directory>/GriptapeNodes` = `/home/user/my_project/GriptapeNodes`，运行时更改将保存到在该工作区内创建的 `griptape_nodes_config.json` 中。

## 环境变量覆盖 (Environment Variable Overrides) {: #environment-variable-overrides }

可以使用带有 `GTN_CONFIG_` 前缀的环境变量来设置或覆盖配置值。键名为大写的配置设置名称：

```
GTN_CONFIG_<SETTING_NAME>=<value>
```

嵌套设置（位于 `worker`、`agent` 或 `library` 等对象内部的设置）使用双下划线 (`__`) 分隔路径的各个层级，同样全部大写：

```
GTN_CONFIG_<PARENT>__<SUB_KEY>=<value>
```

之所以必须使用双下划线而不是单下划线，是因为设置名称本身已经包含下划线。如果使用单下划线，`GTN_CONFIG_WORKER_LIBRARY_LOAD_TIMEOUT_S` 在名为 `worker_library_load_timeout_s` 的顶层设置与 `worker.library_load_timeout_s` 之间会产生歧义。没有任何设置名称包含 `__`，因此它可以明确无误地标记路径向下深入一层的边界。

环境变量覆盖具有**最高优先级**——它们优先于用户配置文件、项目邻近配置文件、按项目工作区覆盖以及内置默认值。

示例：

| 设置                            | 环境变量                                    |
| ------------------------------- | ------------------------------------------- |
| `workspace_directory`           | `GTN_CONFIG_WORKSPACE_DIRECTORY`            |
| `libraries_directory`           | `GTN_CONFIG_LIBRARIES_DIRECTORY`            |
| `project_file`                  | `GTN_CONFIG_PROJECT_FILE`                   |
| `log_level`                     | `GTN_CONFIG_LOG_LEVEL`                      |
| `storage_backend`               | `GTN_CONFIG_STORAGE_BACKEND`                |
| `worker.library_load_timeout_s` | `GTN_CONFIG_WORKER__LIBRARY_LOAD_TIMEOUT_S` |
| `library.lazy_node_loading`     | `GTN_CONFIG_LIBRARY__LAZY_NODE_LOADING`     |
| `agent.system_prompt`           | `GTN_CONFIG_AGENT__SYSTEM_PROMPT`           |

这对于脚本化环境、容器和 CI/CD 流水线非常有用，您可以在不修改任何配置文件的情况下注入配置：

```bash
GTN_CONFIG_PROJECT_FILE=/shared/studio-project.yml gtn
GTN_CONFIG_WORKER__LIBRARY_LOAD_TIMEOUT_S=30 gtn
GTN_CONFIG_LIBRARY__LAZY_NODE_LOADING=false gtn
GTN_CONFIG_AGENT__SYSTEM_PROMPT="Answer tersely." gtn
```

值在生效前会转换为该设置所声明的类型，因此布尔设置的 `false` 表示布尔值 `False`（而不是非空字符串 `"false"`），数值设置的 `30` 表示数字 `30` 而不是文本。这种类型转换不适用于字典映射类型设置中的条目（例如 `GTN_CONFIG_ARTIFACTS__SOME_KEY`）：其值类型被声明为接受任何内容，因此会原样传入；若需要布尔型或数值型的映射条目，请改为使用配置文件。

> **两项限制：**
>
> 1. **列表值设置与任何区分大小写的键。** `Settings` 模型不接受列表的字符串形式，因此保存列表的设置（例如 `app_events.on_app_initialization_complete.libraries_to_register` 或 `mcp_servers`）无法通过环境变量设置。唯一的例外是 `worker.command_prefix`，其环境变量接受 JSON 列表：`GTN_CONFIG_WORKER__COMMAND_PREFIX='["env-tool", "run", "{library_request}", "--"]'`。*映射 (mapping)* 值设置则不同：可以使用 `GTN_CONFIG_<NAME>__<KEY>=<value>` 设置条目，例如 `GTN_CONFIG_ARTIFACTS__SOME_KEY=1`。但整个变量名在转换为配置键之前会被转为小写，因此这只能作用于键名本身已经是小写的条目。这使得 `artifacts` 可以通过这种方式使用，但 `project_workspaces`（键为区分大小写的项目 ID 或文件路径）和 `secrets_to_register`（大写的密钥名称）在实际使用中不可靠，而任何已声明设置之外的区分大小写的路径（如 `nodes.<LibraryName>.<SECRET_NAME>`）则完全无法通过环境变量访问。对于上述情况，请直接编辑 `griptape_nodes_config.json` 文件。
> 1. **无法解析的值通常会回退到配置文件，但有四个设置例外。** 不符合设置类型的值（例如 `GTN_CONFIG_MAX_NODES_IN_PARALLEL=not-a-number`）会被忽略并记录一条警告，改由配置文件层提供该值。`log_level`、`workflow_execution_mode`、`thread_storage_backend` 和 `library.dependency_install_behavior` 是例外：这些设置如果遇到无法识别的值，会静默回退为该设置的内置默认值，不会发出警告，也不会回退到配置文件。
>
> [配置参考 (Configuration Reference)](../reference/configuration_reference.md) 列出了每个支持环境变量的设置所对应的确切环境变量名，包括每个嵌套子键的完整 `__` 路径。

### 递归发现深度 (`discovery_max_depth`) {: #recursive-discovery-depth-discovery_max_depth }

当 `projects_to_register`、`libraries_to_register` 或 `workflows_to_register` 指向某个目录时，引擎会在启动时递归扫描该目录以查找相关文件（分别为项目文件、节点库清单和工作流文件）。该扫描受深度限制，以防止极深的目录树（或符号链接循环）卡住启动过程。`discovery_max_depth` 设置用于控制该上限；其默认值为已注册目录下方的 **5** 层目录，足以覆盖常规目录布局。

作为一个常规设置，它可以在任何配置文件中设置，也可以通过 `GTN_CONFIG_DISCOVERY_MAX_DEPTH` 环境变量进行覆盖：

```bash
GTN_CONFIG_DISCOVERY_MAX_DEPTH=20 gtn   # scan deeper-nested layouts
```

值为 `0` 时仅扫描顶层目录（不扫描子目录）。

### 工作流节点递归深度 (`max_workflow_recursion_depth`) {: #workflow-node-recursion-depth-max_workflow_recursion_depth }

Workflow 节点可在当前流中运行已保存的工作流。只要有分支等机制能够停止递归，该已保存的工作流就可以包含直接或通过另一个工作流指回自身的 Workflow 节点。`max_workflow_recursion_depth` 设置限制了一个工作流在其自身内部最多可以递归运行的次数。超过该次数后，运行将失败并报错，错误中会指明该工作流和此设置项。默认值为 **10**，最小值为 **1**。在配置文件中，小于 1 的整数会被视为 1，非整数值会被忽略并记录警告，同时使用默认值。在环境变量中，小于 1 的值会被忽略并记录警告，同时使用已配置的值。

该限制统计引擎单次运行内的递归层数。设置为“Isolated Execution（隔离执行）”的节点组或循环在每次运行时都会启动一个新进程，因此其内部的计数会从 0 重新开始。启用“Isolated Execution in a worker”测试版功能后，计数会跨进程延续。

每一层都会运行工作流的一个完整副本，因此大幅提高此限制会消耗更多内存和时间。请选择满足工作流需求的最小值。

该设置限制的是递归深度，而不是总工作量。在设置为同时运行所有项的循环中，每一层的每次迭代都会同时启动，因此总工作量会按每层循环项数的深度次幂增长。当递归经过此类循环时，请谨慎提高该设置。

作为一个常规设置，它可以在任何配置文件中设置，也可以通过 `GTN_CONFIG_MAX_WORKFLOW_RECURSION_DEPTH` 环境变量进行覆盖：

```bash
GTN_CONFIG_MAX_WORKFLOW_RECURSION_DEPTH=20 gtn   # allow deeper recursion
```

## 在另一台计算机上运行节点库的节点 (Running a Library's Nodes on Another Computer) {: #running-a-librarys-nodes-on-another-computer }

若要在另一台计算机（例如配备更强大 GPU 的计算机）上运行某个节点库的节点，同时继续在您自己的计算机上使用编辑器工作，请将该节点库与目标计算机的引擎 ID 一起列入 `distributed_execution.library_engines`。有关具体步骤和要求，请参阅[在另一台计算机上运行节点 (Running Nodes on Another Computer)](run_nodes_on_another_computer.md)。

## 工作区目录 (Workspace Directory) {: #workspace-directory }

在运行 `gtn init` 期间，您会指定一个工作区目录 (Workspace Directory)。这是存放项目、已保存的流以及潜在的项目特定设置的根目录。

虽然 `gtn init` 可能会建议将 `<current_working_directory>/GriptapeNodes` 作为默认值，但您可以选择任何位置。Griptape Nodes 会使用您提供的确切路径，并将其存储在系统的 `griptape_nodes_config.json` 中。

它**不会**自动在硬编码的 `GriptapeNodes` 子目录中搜索，而是完全依赖于配置的路径。

### 将节点库与工作区分离 (Separating Libraries from the Workspace) {: #separating-libraries-from-the-workspace }

默认情况下，下载的节点库位于工作区**内部**的 `libraries/` 文件夹中，因为 `libraries_directory` 是相对于 `workspace_directory` 解析的相对路径。如果您的工作区位于慢速或远程驱动器（网络共享、挂载卷）上，将节点库保存在那里可能会降低性能，因为引擎会频繁从磁盘读取节点库代码。

您可以将 `libraries_directory` 指向高速本地存储上的**绝对**路径，同时将工作区（项目、工作流、生成的资产）保留在远程驱动器上。当 `libraries_directory` 为绝对路径时，系统将按原样使用该路径，并在查找节点库时忽略工作区位置：

```json
{
    "workspace_directory": "/Volumes/team-share/GriptapeNodes",
    "libraries_directory": "/Users/me/.griptape-nodes-libraries"
}
```

也可以通过环境变量进行等效设置：

```bash
GTN_CONFIG_LIBRARIES_DIRECTORY=/Users/me/.griptape-nodes-libraries gtn
```

同样的相对路径与绝对路径规则也适用于 `sandbox_library_directory` 和 `static_files_directory`，因此您可以在工作区保留在远程驱动器上的同时，将它们各自独立地迁移到本地存储。

此处的 `libraries_directory` 是整台计算机的默认值。单个项目可以在项目文件中使用其自身的 [`libraries_dir`](projects/projects.md#libraries-directory) 字段覆盖它，该字段优先于此配置值并随项目一起迁移（且由子项目继承）。若要为整个引擎迁移节点库，请使用配置设置；若特定项目或项目树需要其自己的共享节点库位置，请使用项目字段。

## 引擎发布的变量 (Variables the Engine Publishes) {: #variables-the-engine-publishes }

上文介绍的每个变量都是由**您**设置的。引擎还会在启动时向其自身的环境中发布一个供**您读取**的变量：

| 变量                         | 值                                       |
| ---------------------------- | ---------------------------------------- |
| `GTN_DEFAULT_LIBRARIES_ROOT` | 节点库默认安装目录的绝对路径             |

您无需设置该变量。它的作用是让项目文件能够指向当前引擎存放节点库的位置，而无需针对每台计算机硬编码路径：

```yaml
libraries_dir: "${GTN_DEFAULT_LIBRARIES_ROOT}/shared"
```

该路径会解析为 `griptape-nodes init` 安装标准节点库的位置，从而使项目可以共享现有的节点库目录树，而无需下载其自己的副本。由于该值始终为绝对路径，因此可以安全地用于 `libraries_dir`（`libraries_dir` 会将*相对*路径锚定到项目文件所在的目录，而不是工作区）。

发布的值反映了描述当前引擎存放节点库位置的各项设置，包括 `libraries_directory` 和 `GTN_CONFIG_LIBRARIES_DIRECTORY`。它特意**不**跟随项目自身的 `libraries_dir`，因为后者正是读取它的字段。此外，它在启动时仅计算一次，因此在打开项目时重新指向 `libraries_directory` 的项目邻近配置或工作区 `griptape_nodes_config.json` 不会反映在该变量中。

!!! warning

    引用了未设置变量的项目文件会在**加载时被拒绝**，且该项目将无法打开。因此，使用 `${GTN_DEFAULT_LIBRARIES_ROOT}` 的项目文件需要支持发布该变量的引擎版本。

## 传输层 (Transports) {: #transports }

除编辑器外的其他程序（例如流水线脚本、DCC 面板和 `gtn request` 命令）通过 `transports` 键下配置的传输层与引擎通信。有关每种传输层的用途及启用方法，请参阅[传输层 (Transports)](transports.md)。

## 静态文件服务器配置 (Static File Server Configuration) {: #static-file-server-configuration }

运行 Griptape Nodes 时，本地静态文件服务器会托管工作流生成的媒体资产（图像、视频、音频）。`static_server_base_url` 设置控制生成这些文件的链接时所使用的基础 URL。默认情况下，它使用 `http://localhost:8124`，但在使用隧道、代理或容器化部署时，您可以覆盖此设置。

### 何时覆盖此设置 (When to Override This Setting) {: #when-to-override-this-setting }

在以下场景中，您需要配置 `static_server_base_url`：

- **隧道服务 (Tunneling Services)**：使用 ngrok、Cloudflare Tunnel 或类似服务公开本地服务器
- **Docker/Kubernetes**：在内部地址与外部访问端点不同的容器中运行
- **反向代理 (Reverse Proxies)**：在 nginx、Apache 或其他反向代理之后运行
- **远程开发 (Remote Development)**：在远程计算机上工作并通过本地浏览器访问 UI
- **团队协作 (Team Collaboration)**：与需要访问生成媒体的团队成员共享正在运行的实例

### 如何配置 (How to Configure) {: #how-to-configure }

静态服务器基础 URL 通过 Griptape Nodes UI 的 Settings 对话框中的 `static_server_base_url` 设置进行配置。如果未显式设置，它默认为 `http://localhost:8124`（或者在设置了 `STATIC_SERVER_HOST` 和 `STATIC_SERVER_PORT` 环境变量时遵循这些变量）。若要恢复为默认值，请清空该字段——空值会被视为未设置。

更新此设置后，您需要重启 Griptape Nodes 引擎以使更改生效。

### 示例场景 (Example Scenarios) {: #example-scenarios }

**场景 1：使用 ngrok 进行本地开发**

您正在测试需要访问生成媒体文件的 Webhook 集成。

1. 启动 ngrok 隧道：`ngrok http 8124`
1. 复制生成的 URL（例如 `https://abc123.ngrok.app`）
1. 打开 Griptape Nodes UI 的 Settings 对话框
1. 使用您的 ngrok URL 更新 `static_server_base_url` 设置
1. 重启 Griptape Nodes 引擎：`gtn`

现在，当工作流生成媒体时：

- 本地访问：通过隧道 URL 正常工作
- 外部服务：可以通过 ngrok URL 获取媒体
- CORS：自动针对隧道 URL 完成配置
