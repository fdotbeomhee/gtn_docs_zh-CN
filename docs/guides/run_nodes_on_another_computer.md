# 在另一台计算机上运行节点 (Running Nodes on Another Computer) {: #running-nodes-on-another-computer }

您可以继续在自己计算机上的编辑器中工作，同时让某个节点库的节点在另一台计算机（例如配备更强大 GPU 的计算机）上运行。当您运行工作流时，这些节点会在那台计算机上运行，而它们的结果、进度、日志和预览会显示在您的编辑器中，就像在您自己的计算机上运行一样。

本页面将您的计算机称为**工作站 (workstation)**，将另一台计算机称为**远程计算机 (remote computer)**。每台计算机都运行各自的 Griptape Nodes 引擎。

有关通过 Griptape Cloud 进行分步配置的指南，请参阅[通过 Griptape Cloud 在远程引擎上运行节点库](remote_engine_through_cloud.md)。本页面解释其工作原理以及每项设置的作用。

## 工作原理 {: #how-it-works }

部分节点库在称为**工作进程 (worker)** 的独立进程中运行其节点。通常情况下，您的引擎会在工作站上启动该工作进程。当您将某个节点库发送到远程计算机时，您的引擎会改为请求远程引擎在远程计算机上启动该工作进程。远程引擎运行该工作进程并将其执行的所有内容传回您的引擎，因此您的工作流会以与往常相同的方式运行。只有两个引擎之间会相互连接；工作进程只连接远程引擎，不连接其他任何对象。

每个引擎都有一个**引擎 ID (engine ID)**，即类似 `3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70` 的长字符串。您通过将每个节点库的名称与远程引擎的 ID 配对，来告知您的引擎将哪些节点库发送到哪里。您的引擎会在**引擎注册表 (engine registry)**（由 Griptape Cloud 或您工作室的管理服务器维护的运行中引擎列表）中查找该 ID。`GT_CLOUD_BASE_URL` 设置决定了引擎使用哪一个注册表。由于是通过 ID 进行查找，您无需输入远程计算机的地址。

## 开始之前 {: #before-you-start }

请检查以下每一项。如果有任何一项不满足，运行该节点库的节点时就会失败，并显示说明问题原因的消息。

- **相同版本的 Griptape Nodes。** 两台计算机运行相同的引擎版本。
- **相同的节点库。** 远程计算机已安装并加载了您发送给它的每个节点库，且版本与工作站相同。
- **共享工作区。** 两台计算机打开同一个工作区文件夹（例如位于共享网络驱动器上）。文件绝不会在两个引擎之间传输；每个引擎都读写该共享文件夹。
- **相同的引擎注册表。** 两个引擎使用相同的 `GT_CLOUD_BASE_URL`。
- **远程计算机上的凭据。** 与任何引擎一样，远程引擎在 `GRIPTAPE_NODES_LICENSE` 或 `GT_CLOUD_API_KEY` 中使用其自己的 Griptape Nodes 许可证或 Griptape Cloud API 密钥运行。您在那里运行的节点绝不会使用它的许可证。请参阅[您的节点使用您的许可证运行](#your-nodes-run-on-your-license)。
- **连接方式。** 您的工作站可以通过网络访问远程计算机，或者两个引擎都连接到 Griptape Cloud。请参阅[使远程引擎可被访问](#make-the-remote-engine-reachable)。
- **远程引擎通过 `gtn` 运行。** Griptape Nodes 桌面版 (Griptape Nodes Desktop) 会自行设置其引擎的传输协议设置并覆盖配置文件，因此由桌面版启动的远程引擎会忽略下述设置。
- **两台计算机上都有模型。** 您的工作站在发送节点之前会根据自己的缓存检查节点的 Hugging Face 模型，而远程引擎则会从它自己的缓存中加载模型。请在两台计算机上都下载每个模型，或者将两台计算机指向同一个共享的 `HF_HOME`。

## 查找远程引擎的 ID {: #find-the-remote-engines-id }

在远程计算机上运行：

```bash
gtn self info
```

复制 `Engine ID:` 后面的值。

引擎重启后，该 ID 保持不变。只有在删除引擎的数据目录或将 `GTN_ENGINE_ID` 设置为其他 ID 时，它才会改变。

## 使远程引擎可被访问 {: #make-the-remote-engine-reachable }

您的工作站会根据远程引擎的配置方式选择连接途径：

- 如果远程引擎设置了 `advertise_url`，您的工作站会通过本地网络直接连接到它。
- 否则，它会通过 Griptape Cloud 进行连接。

工作站不会在这两种方式之间自动切换。如果直连失败，节点就会报错失败并说明原因，而不会改为尝试通过 Griptape Cloud 连接。

### 通过本地网络直连 {: #direct-over-your-network }

当您的工作站可以直接访问远程计算机时，请使用此方式。它无需 Griptape Cloud 即可工作，且流量保留在您的本地网络内。

在**远程计算机**上，让引擎监听其他计算机可以访问的地址，并在 `advertise_url` 中发布该地址：

```json
{
  "transports": {
    "websocket_direct": {
      "enabled": true,
      "host": "0.0.0.0",
      "port": 18125,
      "advertise_url": "ws://render-01:18125"
    }
  }
}
```

- 将 `render-01` 替换为您的工作站访问远程计算机时所使用的主机名或 IP 地址。
- `advertise_url` 必须以 `ws://` 开头并包含端口，不能包含路径。
- 在远程计算机的防火墙中允许该端口的入站连接。
- 直连未加密。您的节点发送和接收的所有内容都会原样通过您的网络传输，包括当节点请求其 Griptape Cloud 凭据时您的工作站的许可证会话。请仅在您信任的网络上使用此方式，否则请改为通过 Griptape Cloud 连接。

有关这些设置的更多信息，请参阅[传输协议 (Transports)](transports.md)。

### 通过 Griptape Cloud 连接 {: #through-griptape-cloud }

当您的工作站无法直接访问远程计算机时（例如因为它位于另一个网络中），请使用此方式。

- 在远程计算机上保持 `advertise_url` 未设置状态。
- 确保两个引擎都启用了 `websocket_api` 传输协议。请参阅[传输协议 (Transports)](transports.md)。
- 使用来自同一组织的凭据将两个引擎连接到 Griptape Cloud：两个引擎都使用 Griptape Nodes 许可证，或者都使用 Griptape Cloud API 密钥。两个 API 密钥不必是同一个密钥。当您登录桌面版时，其密钥属于在其中所选的组织。使用许可证连接的引擎无法找到使用 API 密钥连接的引擎，反之亦然。

## 将节点库发送到远程计算机 {: #send-a-library-to-the-remote-computer }

在您的**工作站**上，将该节点库添加到您的 `griptape_nodes_config.json` 中的 `distributed_execution.library_engines` 下，并与远程引擎的 ID 配对：

```json
{
  "distributed_execution": {
    "library_engines": {
      "Griptape Modular Diffusion Nodes Library": "3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70"
    }
  }
}
```

- 请严格按照编辑器的 Libraries 列表中显示的名称使用节点库名称。名称区分大小写。
- 请在配置文件中设置此项，而不要在环境变量中设置。环境变量名称会被转换为小写，这会改变节点库的名称。
- 您可以列出多个节点库，每个节点库配对各自的引擎 ID。您未列出的节点库将照常在您的工作站上运行。

## 加载节点库并运行工作流 {: #load-the-library-and-run-your-workflow }

当您的引擎加载该节点库时，它会请求远程计算机启动该节点库的工作进程。如果该节点库有庞大的依赖项需要加载，这可能需要一些时间。如果您在工作进程准备就绪之前运行其中的某个节点，该节点会等待工作进程就绪，最长等待时间为 `worker.library_load_timeout_s`。

然后像往常一样运行您的工作流。该节点库的节点会在远程计算机上运行，其结果会传回您的编辑器。

对 `distributed_execution.library_engines` 的更改会在该节点库的工作进程下次启动时生效：即在编辑器中点击 **Refresh Libraries** 或重启引擎之后。

## 多人共享同一台远程计算机 {: #sharing-one-remote-computer-between-people }

多个人可以将各自的节点库发送到同一台远程计算机。它每次只运行一个人的运行任务 (run)，因此两个人的节点绝不会同时共享其 GPU。

- **运行任务按请求顺序轮流执行。** 当您的运行任务的第一个节点到达时，如果其他人的运行任务正在占用远程计算机，您的节点就会等待。与此同时，编辑器中的运行工具栏会将您的运行任务显示为排队状态，并显示其排队位置。
- **运行任务会一直占用远程计算机直到结束。** 一旦您的运行任务获得远程计算机的使用权，该运行任务后续在那里执行的节点就会立即启动，即使其他人正在等待。当您的运行任务结束时（包括您取消它时），使用权会移交给下一个运行任务。暂停的运行任务会一直占用远程计算机，直到您继续运行至结束或将其取消。如果您的引擎停止运行或失去与远程计算机的连接，远程计算机会将使用权移交给下一个运行任务。
- **远程计算机决定节点何时运行。** 它仅在您的运行任务持有使用权期间运行节点。在您的运行任务释放使用权之后才到达的节点（例如在您取消运行的同时发送的节点）会直接报错失败，而不会与下一个人的任务一起运行。
- **当其他人正在使用远程计算机时，请勿在远程计算机本机上直接运行工作流。** 远程计算机本机的运行任务不会在此队列中等待，因此它们会与当前持有使用权的运行任务共享 GPU。
- **前一个人的模型会先被释放。** 当远程计算机从一个人的运行任务切换到另一个人的运行任务时，它会按照其 `distributed_execution.release` 设置所指定的方式释放模型：

| 设置 | 值 | 效果 |
| --------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `release.which` | `others`（默认值） | 释放除即将开始运行任务的人之外的所有人的工作进程，因此您自己的模型在您自己的多次运行之间保持已加载状态。 |
| `release.which` | `all` | 释放所有人的工作进程，包括您自己的。 |
| `release.which` | `none` | 不释放任何内容。适用于仅运行单一流水线的远程计算机。 |
| `release.how` | `drop_cache`（默认值） | 每个工作进程丢弃其节点库在多次运行之间保留的内容（例如已加载的模型）。同一运行任务的后续节点所需的值会保留。 |
| `release.how` | `recycle` | 停止每个工作进程。工作进程会在该节点库的下一个节点运行前重新启动，耗时与加载该节点库相同。 |

如果使用 `recycle`，已停止的工作进程还会丢失您的节点留在其中且无法传回工作站的内容（例如从一个节点传递到下一个节点的已加载流水线）。如果您的下一次运行任务在不运行生成该值的节点的情况下重用此类值，读取该值的节点就会失败，并提示重新运行生成该值的节点。重新运行该节点后，运行任务即可继续。

若要限制远程计算机同时运行的工作进程数量，请在远程计算机上设置 `distributed_execution.max_workers`。超出限制的启动请求会被拒绝，且需要该工作进程的节点会显示相应提示。来自该节点库的下一个节点会再次发起请求。例如，在**远程计算机**上：

```json
{
  "distributed_execution": {
    "max_workers": 4,
    "release": { "which": "others", "how": "drop_cache" }
  }
}
```

## 您的节点使用您的许可证运行 {: #your-nodes-run-on-your-license }

在远程计算机上运行的节点是为您的工作站服务的，因此它使用您的工作站的许可证会话运行，而不是远程计算机的许可证：

- **您的许可证决定它可以执行的操作。** 您的工作站会根据您的许可证检查节点请求的每一项操作（例如创建受您的许可证限制的节点类型），这与检查工作站本地节点的方式完全相同。
- **其 Griptape Cloud 调用使用您的会话。** 如果您的工作站拥有 Griptape Nodes 许可证，调用 Griptape Cloud 的节点会使用您的工作站当前的许可证会话进行身份验证：当它查找其 Griptape Cloud 凭据时，您的工作站会返回该会话（该会话随您的会话结束而结束），而不是返回其许可证或 API 密钥。如果您的工作站的许可证没有活动会话，则这些调用没有 Griptape Cloud 凭据。
- **如果没有许可证，它会使用远程计算机的 API 密钥。** 如果您的工作站使用 Griptape Cloud API 密钥且没有许可证运行，节点的 Griptape Cloud 调用会使用远程计算机的 `GT_CLOUD_API_KEY`，而绝不会使用其许可证。
- **远程计算机的许可证仅涵盖远程引擎本身**，例如接受来自您的工作站的连接。

## 实用须知 {: #good-to-know }

- **只有部分节点库可以在其他计算机上运行。** 只有当节点库的节点在工作进程中运行时，该节点库才能在另一台计算机上运行，这取决于节点库的作者。具有重型依赖项（例如机器学习模型）的节点库通常都是如此。如果您列出了不支持在工作进程中运行的节点库，不会发生任何错误：其节点会继续在您的工作站上运行。
- **密钥来自您的工作站。** 除上述 Griptape Cloud 凭据查找外，当节点查找密钥（例如提供商 API 密钥）时，它获取的是您的工作站的值。工作进程本身在远程计算机的环境中运行，因此在那里设置的环境变量（例如由其 IT 团队设置的变量）会应用于该工作进程。
- **仅使用您信任的远程计算机。** 在那里运行的节点代表您的工作站执行操作：它们可以读取您的密钥和工作区文件，并像您的引擎一样工作。因此，您是在信任远程计算机、任何可以连接到其 Griptape Nodes 端口的人，以及任何在其上运行节点的人（例如共享该计算机的其他人）。请将其保存在只有您的团队可以访问的网络上。
- **两台计算机可以互相为对方运行节点库。** 您的工作站可以将一个节点库发送到远程计算机，同时远程计算机也可以将另一个节点库发送到您的工作站，无论哪一方先建立连接。
- **如果远程计算机更换了新地址**，请在您的工作站上重启 Griptape Nodes，以便它重新查找远程引擎。
- **您可以通过项目共享 `library_engines`。** 与引擎自身的 ID 配对列出的节点库会在该引擎本机上运行。因此，打开同一个项目的计算机可以共享位于其 `griptape-nodes-project.yml` 旁边的 `griptape_nodes_config.json`：远程计算机自行运行其节点库，而您的工作站将这些节点库发送到那里。两个引擎仅在项目打开期间读取该文件。不过，请勿将传输协议设置放在该文件中。项目配置会覆盖每台计算机自己的配置，因此其中的 `host` 或 `advertise_url` 会同时应用于两台计算机。

## 故障排除 {: #troubleshooting }

下表中的每条消息都是错误信息的开头部分，或者是您会在节点错误中看到的一部分内容。

| 错误信息内容 | 解决方法 |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Failed because the engine registry has no engine with that ID | 对照远程计算机上的 `gtn self info` 检查 `distributed_execution.library_engines` 中的引擎 ID，并确认两个引擎使用相同的 `GT_CLOUD_BASE_URL`。如果通过 Griptape Cloud 连接，还需检查两个引擎是否使用来自同一组织的同一种凭据类型。 |
| Engine ... is not running: it stopped reporting to the engine registry | 在远程计算机上启动 Griptape Nodes。 |
| Both engines must run the same engine version | 更新 Griptape Nodes，使两台计算机运行相同的版本。 |
| the library is not installed on it | 在远程计算机上安装该节点库。 |
| Both engines must have the same version | 在两台计算机上安装相同版本的该节点库。 |
| the library is not loaded on it | 打开远程引擎的 Libraries 列表，启用或修复该节点库。 |
| cannot be reached from this engine: it publishes no address for a direct connection | 在远程计算机上设置 `advertise_url`，或者将两个引擎都连接到 Griptape Cloud。消息末尾会说明哪一方未连接到 Griptape Cloud。 |
| advertise_url must look like ws://host:port, with no path | 修正远程计算机的 `advertise_url`。 |
| Failed to connect | 检查 `advertise_url` 指定的是否是您的工作站可以访问的地址，以及远程计算机的防火墙是否允许该端口。 |
| did not answer within ... seconds | 检查远程引擎是否正在运行且可被访问。如果消息补充说明两个引擎必须以相同身份连接，请将两个引擎都使用同一组织的 Griptape Nodes 许可证连接，或者都使用同一组织的 Griptape Cloud API 密钥连接。 |
| stopped while starting up | 远程引擎的日志中包含详细信息，通常是某个依赖项安装失败。 |
| the most its distributed_execution.max_workers setting allows | 提高远程计算机上的 `distributed_execution.max_workers`，或等待使用人数减少后再试。 |
| is not holding itself for engine ...'s run now | 在节点于远程计算机上启动之前，您的运行任务已结束或已被取消。请重新运行工作流。 |
| no project registered on this machine has that id | 您的工作站当前的项目未在远程引擎上注册。请使用远程计算机可读取的路径，将该项目的路径或包含它的文件夹添加到远程计算机上 `gtn config list` 显示的配置文件中的 `projects_to_register` 下。 |
| Model '...' not found in available models!, or not in the local HF cache | 该模型不在您的工作站的 Hugging Face 缓存中。请在您的工作站和远程计算机上都下载该模型，或者将两台计算机指向同一个共享的 `HF_HOME`。 |
