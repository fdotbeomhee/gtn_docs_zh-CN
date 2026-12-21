# 卸载 Griptape Nodes (Uninstalling Griptape Nodes) {: #uninstalling-griptape-nodes }

请先从与您当初安装方式一致的章节开始：

- **[Griptape Nodes Desktop](#griptape-nodes-desktop)** —— 您从 [griptapenodes.com](https://griptapenodes.com) 下载的桌面应用程序。
- **[手动安装引擎](#manual-engine-install)** —— 您使用 `uv tool install griptape-nodes` 自行安装的引擎。

然后通过[残留文件清理](#whats-left-behind)完成卸载。

!!! warning "您的工作流不会被自动移除"

    没有任何卸载程序会触碰您的工作区目录，因此您的项目、工作流和生成的资产都会保留在磁盘上，直到您自行删除它们。在执行[移除您的工作区](#remove-your-workspace)*之前*，请将任何想要保留的内容复制到安全的位置。

## Griptape Nodes Desktop {: #griptape-nodes-desktop }

桌面应用程序捆绑了引擎，并在其自身的数据文件夹内管理引擎的各个目录。

### macOS {: #macos }

1. 退出 Griptape Nodes。
1. 在 Finder 中打开**应用程序 (Applications)**，将 **Griptape Nodes** 拖入废纸篓。
1. 清空废纸篓。

此操作会将数据文件夹留在原处。请参阅[移除应用程序的数据](#remove-the-applications-data-macos-and-linux)。

### Windows {: #windows }

1. 退出 Griptape Nodes。
1. 打开**设置 → 应用 → 安装的应用 (Settings → Apps → Installed apps)**。
1. 找到 **Griptape Nodes**，打开其 **...** 菜单，然后选择**卸载 (Uninstall)**。

Windows 卸载程序会移除：

- 位于 `%LOCALAPPDATA%\ai.griptape.nodes.desktop` 的应用程序，包括保存在其旁边的任何已下载更新包。
- “开始”菜单和桌面快捷方式。
- **安装的应用**列表中的条目。
- 应用程序的两个数据文件夹：`%APPDATA%\Griptape Nodes` 和 `%LOCALAPPDATA%\Griptape Nodes`。这涵盖了应用程序的设置和日志，以及引擎写入的所有内容（包括您的 API 密钥）。

继续阅读[残留文件清理](#whats-left-behind)。

### Linux {: #linux }

Griptape Nodes Desktop 以 AppImage 格式提供：这是一个不会安装到特定固定位置的单文件程序。

1. 退出 Griptape Nodes。
1. 删除您下载的 `.AppImage` 文件。
1. 如果您曾使用 AppImageLauncher 等辅助工具注册过该 AppImage，请改为通过该工具将其移除，以便一并清理 `~/.local/share/applications` 下的启动器条目。

然后继续执行[移除应用程序的数据](#remove-the-applications-data-macos-and-linux)。

### 移除应用程序的数据（macOS 和 Linux） {: #remove-the-applications-data-macos-and-linux }

在 macOS 和 Linux 上，删除应用程序后会留下其数据。请同时删除以下文件夹。在 Windows 上，卸载程序已经自动移除了对应的文件夹。

| 内容               | macOS                                                 | Linux                           |
| ------------------ | ----------------------------------------------------- | ------------------------------- |
| 应用程序数据       | `~/Library/Application Support/Griptape Nodes`        | `~/.config/Griptape Nodes`      |
| 日志文件           | `~/Library/Logs/Griptape Nodes`                       | `~/.config/Griptape Nodes/logs` |
| 已下载的更新包     | `~/Library/Caches/velopack/ai.griptape.nodes.desktop` | —                               |

应用程序数据文件夹保存着应用设置、登录会话、您激活过的任何许可证密钥，以及引擎写入的文件：`griptape_nodes_config.json`、包含 API 密钥和其他机密信息的 `.env` 文件、智能体对话线程、模型下载记录，以及引擎为视频预览下载的 ffmpeg 二进制文件。您的节点库不在这里；它们位于您的工作区中，需[单独处理](#remove-your-workspace)。在 Linux 上，更新暂存在临时目录中，因此无需清理。

!!! tip "从应用内部查找确切路径"

    在卸载之前，打开 **App Settings** 并滚动到 [App Data Locations](guides/desktop/app_settings.md#app-data-locations)。它会显示当前机器上的应用程序数据文件夹，并提供 **Open** 按钮以便在 Finder 或文件管理器中直接打开它。日志文件和更新包未在那里列出，请参考上方表格中的路径。

然后继续阅读[残留文件清理](#whats-left-behind)。

## 手动安装引擎 {: #manual-engine-install }

运行卸载命令：

```bash
gtn self uninstall
```

当打印 `When done, press Enter to exit.` 时按 Enter 键，以便完成移除可执行文件。它会移除：

- 引擎的**配置**和**数据**目录：`~/.config/griptape_nodes` 和 `~/.local/share/griptape_nodes`（或者设置了 `GTN_ENGINE_CONFIG_DIR` 和 `GTN_ENGINE_DATA_DIR` 时对应的路径），包括含有您的 API 密钥和其他机密信息的 `.env` 文件。
- 通过运行 `uv tool uninstall griptape-nodes` 移除 `griptape-nodes` 和 `gtn` 命令。

如果终端打印了 **Caveats**（注意事项）部分，请仔细阅读。它会列出保留未动的配置文件（位于您的工作区和项目文件夹内），以及任何未能成功删除、需要您手动移除的内容。

!!! note "Windows 上这些文件夹的位置"

    引擎在所有平台上使用相同的目录结构，因此在 Windows 上这两个文件夹分别是 `%USERPROFILE%\.config\griptape_nodes` 和 `%USERPROFILE%\.local\share\griptape_nodes`。两者都位于您的用户主文件夹下，而不是在 `AppData` 中。

如果 `gtn` 已无法运行（通常是因为先前的卸载留下了损坏的虚拟环境），请手动执行相同的清理工作：

```bash
uv tool uninstall griptape-nodes
rm -rf ~/.config/griptape_nodes ~/.local/share/griptape_nodes
```

在 Windows 的 PowerShell 中：

```powershell
uv tool uninstall griptape-nodes
Remove-Item -Recurse -Force "$env:USERPROFILE\.config\griptape_nodes"
Remove-Item -Recurse -Force "$env:USERPROFILE\.local\share\griptape_nodes"
```

然后继续阅读[残留文件清理](#whats-left-behind)。

## 残留文件清理 {: #whats-left-behind }

### 移除您的工作区 {: #remove-your-workspace }

您的[工作区目录 (workspace directory)](guides/projects/workspace.md) 保存着您的项目、工作流、生成的资产和节点库，绝不会被自动删除。其默认位置为：

- 如果您使用的是桌面应用程序：`Documents/GriptapeNodes`。
- 如果您是自行安装的引擎：首次运行 `gtn` 时所在目录内的 `GriptapeNodes` 文件夹。

您可能已将其指向其他位置，请在卸载前记下该路径。

将任何想要保留的内容复制出来，然后删除该文件夹。

### 移除已下载的模型 {: #remove-downloaded-models }

节点从 Hugging Face Hub 拉取的模型会保存在共享的 Hugging Face 缓存中，而不是保存在 Griptape Nodes 目录中。

| 平台          | 路径                                   |
| ------------- | -------------------------------------- |
| macOS / Linux | `~/.cache/huggingface/hub`             |
| Windows       | `%USERPROFILE%\.cache\huggingface\hub` |

如果您机器上的其他程序也会从 Hugging Face 下载模型，请不要删除整个文件夹。对于手动安装的引擎，您可以在卸载前仅清理 Griptape Nodes 下载的模型：

```bash
gtn models list
gtn models delete <model_id>
```

在尚未卸载 Griptape Nodes 时，您也可以从编辑器的 **Model Management** 窗口中执行此操作。请参阅[管理模型和节点库 (Managing models and libraries)](guides/editor/managing_models_and_libraries.md)。

### 移除 uv {: #remove-uv }

Griptape Nodes 使用 [uv](https://docs.astral.sh/uv/) 为节点库构建虚拟环境，而 uv 会保留自己的缓存和 Python 解释器。如果您只是因为安装 Griptape Nodes 才在机器上安装了 uv，请按照 uv 的[卸载说明](https://docs.astral.sh/uv/getting-started/installation/#uninstallation)将这些内容连同 uv 本身一并移除。

那些说明不会修改您的 `PATH`。uv 的安装程序曾将其可执行文件目录（`~/.local/bin`，在 Windows 上为 `%USERPROFILE%\.local\bin`）添加到了 `PATH` 中，因此在移除 uv 后您可以删掉该条目：在 macOS 和 Linux 上删除 uv 添加到您 shell 配置文件中的那一行，在 Windows 上则前往**设置 → 系统 → 系统信息 → 高级系统设置 → 环境变量**中将其移除。

## 重新安装 {: #reinstalling }

若要重新使用，请再次按照[安装 Griptape Nodes (Installing Griptape Nodes)](installation.md) 进行操作。如果您保留了原有的工作区，只需将新安装的程序指向该工作区，您的项目和工作流就会完好如初。
