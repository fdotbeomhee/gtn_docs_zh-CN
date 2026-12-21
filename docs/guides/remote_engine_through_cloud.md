# 通过 Griptape Cloud 在远程引擎上运行节点库 (Running a Library on a Remote Engine Through Griptape Cloud) {: #running-a-library-on-a-remote-engine-through-griptape-cloud }

本指南将配置第二台计算机（例如配备大容量 GPU 的 Windows 计算机），以便为您运行某个节点库的节点。您继续在自己的计算机上使用 Griptape Nodes 桌面版 (Griptape Nodes Desktop) 进行工作，两个引擎通过 Griptape Cloud 连接，因此它们无需通过您的本地网络相互访问。本示例使用 Diffusion 节点库 (Diffusion Library)，但对于任何在工作进程 (worker) 中运行节点的节点库，步骤都是相同的。

您自己的计算机是**工作站 (workstation)**，另一台计算机是**远程计算机 (remote computer)**。[在另一台计算机上运行节点 (Running Nodes on Another Computer)](run_nodes_on_another_computer.md) 解释了其工作原理以及每项设置的作用。本页面介绍具体的操作顺序。

```mermaid
flowchart LR
    subgraph WS["Workstation"]
        D["Griptape Nodes Desktop<br/>editor and engine"]
        WC[("Hugging Face cache")]
    end
    subgraph GC["Griptape Cloud"]
        R["Engine registry<br/>and relay"]
    end
    subgraph RC["Remote computer"]
        E["gtn engine"]
        W["Library worker"]
        RCache[("Hugging Face cache")]
    end
    S[("Shared storage<br/>workspace and projects")]

    D -- "library's nodes, results" --- R
    R --- E
    E -- starts --> W
    D -. checks models .-> WC
    W -. loads models .-> RCache
    D --- S
    W --- S
```

您的工作站通过 Griptape Cloud 将该节点库的节点发送到远程引擎，远程引擎在工作进程中运行这些节点。每台计算机从各自的缓存中读取模型，并从共享工作区中读取文件。

开始之前，请将两台计算机都要使用的工作区放在共享存储（例如网络驱动器）上，并确保两台计算机都能打开它。文件不会在两个引擎之间直接传输。

## 在远程计算机上 {: #on-the-remote-computer }

### 1. 从命令行安装 Griptape Nodes {: #1-install-griptape-nodes-from-the-command-line }

安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)，然后执行：

```bash
uv tool install griptape-nodes
```

请安装与您的工作站所运行版本相同的 Griptape Nodes。使用 `gtn` 运行远程引擎，而不要在 Griptape Nodes 桌面版下运行。桌面版每次启动引擎时都会自行设置引擎的连接设置，并且这些设置会覆盖您的配置文件，从而导致您为远程引擎所做的设置被忽略。

### 2. 登录到与工作站相同的组织 {: #2-sign-in-to-the-same-organization-as-your-workstation }

两个引擎只能在同一个 Griptape Cloud 组织内相互发现，因此远程引擎的凭据必须属于您的工作站所使用的组织。当您使用 Griptape 账户登录桌面版时，即为桌面版中所选的组织。来自该组织的任何 API 密钥都可以使用，不必与桌面版使用的密钥相同。如果您的工作站使用 Griptape Nodes 许可证运行，请也为远程引擎配置许可证。

如果使用 API 密钥，可通过一条命令同时设置密钥和共享工作区：

```bash
gtn init --no-interactive --api-key <your-api-key> --workspace-directory <path-to-shared-workspace>
```

如果使用许可证，请运行 `gtn init --no-interactive --workspace-directory <path-to-shared-workspace>`，然后在启动远程引擎的环境中将 `GRIPTAPE_NODES_LICENSE` 设置为您的许可证密钥。

远程引擎还必须知晓您将与该节点库配合使用的每个项目，因为它的工作进程会切换到您的工作站当前打开的任何项目（包括在您切换项目之后）。如果某个项目的 `griptape-nodes-project.yml` 位于共享工作区文件夹本身中，上述命令即可涵盖。对于任何其他项目，请在远程引擎配置文件的 `projects_to_register` 下列出这些项目或包含它们的文件夹，路径请使用远程计算机视角下的路径。`gtn config list` 会显示该配置文件的位置：

```json
{
  "projects_to_register": ["<path-to-shared-projects-folder>"]
}
```

如果某个项目有父项目，请同时注册其父项目。

### 3. 安装节点库并下载其模型 {: #3-install-the-library-and-download-its-models }

```bash
gtn libraries download https://github.com/griptape-ai/griptape-nodes-library-diffusers
gtn models download <hugging-face-model-id>
```

请使用与工作站相同的节点库版本。下载您的工作流所使用的每一个模型；`gtn models list` 会显示远程计算机的 Hugging Face 缓存中的内容。远程引擎仅从该缓存加载模型，绝不会在工作流运行期间下载模型。您的工作站也需要这些模型；请参阅[步骤 8](#8-download-the-same-models)。

### 4. 将连接设置保持为默认值 {: #4-leave-the-connection-settings-at-their-defaults }

通过 Griptape Cloud 连接时，远程引擎不需要任何传输协议设置。只要拥有凭据，其 `websocket_api` 传输协议就会默认启用，且 `transports.websocket_direct.advertise_url` 必须保持未设置状态。如果设置了 `advertise_url`，您的工作站会尝试直接连接到它，而不是通过 Griptape Cloud。

如果您确实更改了任一计算机上的传输协议设置，请将它们放在该计算机自己的配置文件中（通常为 `~/.config/griptape_nodes/griptape_nodes_config.json`；`gtn config list` 会显示其位置）。共享项目中的配置文件在项目打开期间会被两台计算机同时读取，并且会[覆盖每台计算机自己的设置](configuration.md#configuration-loading)。

### 5. 复制远程引擎的 ID {: #5-copy-the-remote-engines-id }

`gtn self info` 会打印关于引擎的完整报告，并且会先加载其节点库，因此需要一点时间。若要仅获取 ID：

```bash
# macOS and Linux
gtn self info | grep "Engine ID"
```

```powershell
# PowerShell: print the line
gtn self info | Select-String "Engine ID"
# PowerShell: copy only the ID to the clipboard
(gtn self info | Select-String "Engine ID").Line.Split(":")[1].Trim() | Set-Clipboard
```

```bat
:: Command Prompt
gtn self info | findstr /C:"Engine ID"
```

引擎重启后，该 ID 保持不变。

### 6. 启动引擎并保持运行 {: #6-start-the-engine-and-leave-it-running }

```bash
gtn
```

请在启动桌面版之前启动远程引擎，并在您的工作站运行该节点库的节点期间始终保持其运行状态。如果在桌面版启动时远程引擎尚未运行，请在远程引擎启动后点击编辑器中的 **Refresh Libraries**。

## 在工作站上 {: #on-the-workstation }

### 7. 登录桌面版 {: #7-sign-in-to-desktop }

打开 Griptape Nodes 桌面版并登录（或使用许可证激活），请使用您在[步骤 2](#2-sign-in-to-the-same-organization-as-your-workstation) 中使用的同一个组织。桌面版会自行将其引擎连接到 Griptape Cloud；您无需在此处更改任何连接设置。请安装相同版本的同一节点库。

### 8. 下载相同的模型 {: #8-download-the-same-models }

您的工作站在将节点发送到远程计算机之前会检查该节点的模型，而且检查的是其自身的 Hugging Face 缓存。如果模型不在其中，节点会在您的工作站上报错失败，提示 "Model '...' not found in available models!" 或 "not in the local HF cache"，且不会向远程计算机发送任何内容。**Model Management** 窗口和节点的模型列表显示的也是您的工作站的缓存。

因此，请在两台计算机上都下载每个模型。或者，通过在每台计算机上将 `HF_HOME` 设置为共享存储上的同一个文件夹，让两台计算机指向同一个缓存，具体请参阅[使用共享或受管缓存 (Use a shared or managed cache)](integrations/hugging_face.md#use-a-shared-or-managed-cache)。

### 9. 将节点库发送到远程引擎 {: #9-send-the-library-to-the-remote-engine }

在 `griptape_nodes_config.json` 中将该节点库添加到 `distributed_execution.library_engines` 下，并与步骤 5 中获取的 ID 配对：

```json
{
  "distributed_execution": {
    "library_engines": {
      "Griptape Modular Diffusion Nodes Library": "3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70"
    }
  }
}
```

节点库名称必须与编辑器的 Libraries 列表完全一致。不匹配任何已加载节点库的名称会被忽略且不会报错，此时该节点库会在您的工作站上运行。

请将该设置放在您的工作站自己的配置文件中。桌面版将其引擎的配置保存在自己的应用数据文件夹中，而不是 `~/.config/griptape_nodes` 中：

- macOS：`~/Library/Application Support/Griptape Nodes/xdg_config_home/griptape_nodes/griptape_nodes_config.json`
- Windows：`%APPDATA%\Griptape Nodes\xdg_config_home\griptape_nodes\griptape_nodes_config.json`
- Linux：`~/.config/Griptape Nodes/xdg_config_home/griptape_nodes/griptape_nodes_config.json`

若要改为通过项目共享该设置，请将其放在项目的 `griptape-nodes-project.yml` 旁边的 `griptape_nodes_config.json` 中。在项目打开期间，两个引擎都会读取该文件；远程计算机在其中看到自己的 ID 后就会自行运行该节点库。如果没有打开的项目，两个引擎都不会读取工作区中的配置文件。正如步骤 4 所述，请勿将传输协议设置放在共享文件中。

### 10. 刷新节点库并验证是否生效 {: #10-refresh-the-libraries-and-check-it-works }

在编辑器中点击 **Refresh Libraries**，或重启桌面版。随后您的工作站引擎日志会显示如下内容：

```text
Asking 3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70 to start worker ... for library 'Griptape Modular Diffusion Nodes Library'.
```

运行一个使用该节点库的工作流。其节点将在远程计算机上运行，而结果、进度和预览则会显示在您的编辑器中。第一个节点会等待远程计算机加载该节点库，对于像 Diffusers 这样庞大的节点库，这可能需要一些时间。

如果未出现该行日志，说明该节点库仍在您的工作站上运行：请按照步骤 9 中的说明检查节点库名称以及该设置所在的配置文件。

如果某个节点运行失败，请在[故障排除 (Troubleshooting)](run_nodes_on_another_computer.md#troubleshooting) 中查找其错误消息。
