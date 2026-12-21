# 故障排查 (Troubleshooting) {: #troubleshooting }

本页面汇总了用户最常遇到的问题与异常状态，以及导致这些问题的原因和恢复方法。如果您遇到的问题未在此列出，请查看[常见问题解答 (FAQ)](faq.md)，或通过 [FAQ 底部](faq.md#where-can-i-provide-feedback-or-ask-questions)的任一渠道与我们联系。

## 编辑器中不显示图像或视频 {: #images-or-videos-arent-showing-in-the-editor }

**症状**

- Load Image、Save Image 或媒体预览节点显示空白区域，而不是图像。

- 文件确实存在于磁盘上（例如位于 `{outputs}/images/...` 中），但编辑器无法显示它。

- 上传新图像失败，并出现类似以下的错误：

    ```
    Error: CreateStaticFileUploadUrl Failed
    Description: Failed to create presigned URL for file ...: Client error
    '404 Not Found' for url 'http://localhost:8124/static-upload-urls'
    ```

**原因**

编辑器中的媒体由引擎在端口 `8124` 上启动的本地**静态文件服务器 (static file server)** 提供服务。如果该端口已被占用（通常是因为**第二个或残留的 Griptape Nodes 引擎仍在后台运行**），新引擎的静态服务器就会回退到由操作系统分配的另一个端口。此时媒体请求会被拆分到两个引擎之间：残留引擎占用着默认端口，而您实际正在使用的引擎则在另一个端口上提供服务，从而导致预览加载失败且上传报错 `404`。

**解决方法**

1. 先按 Ctrl+R（Windows/Linux）或 Cmd+R（macOS）刷新编辑器。这可以清除简单的显示异常。
1. 如果媒体仍未显示，请确保**只有一个引擎在运行**。完全退出 Griptape Nodes，然后检查是否有残留的引擎进程：
    - **Windows**：打开任务管理器，查找残留的 `Python` 进程并将其结束。
    - **macOS / Linux**：在终端中运行 `pgrep -fl griptape`（或查找运行引擎的 `python` 进程）并停止残留进程。
1. 如果找不到或无法停止残留进程，请**重启计算机**。这可以可靠地清除占用端口的任何残留引擎。
1. 重新启动 Griptape Nodes。在干净的启动状态下应该只有一个引擎进程，媒体将恢复正常显示。

!!! tip

    重启后，在重新打开工作流之前请确认只有一个引擎进程在运行。来自上一次会话（尤其是在更新之后）的单个残留引擎是导致此问题最常见的原因。

!!! note "在远程机器上运行引擎？"

    如果您的引擎运行在与编辑器不同的机器上（或位于隧道或反向代理之后），在您将编辑器指向正确的地址之前，无法显示媒体是正常现象。请按照[静态文件服务器配置 (Static File Server Configuration)](guides/configuration.md#static-file-server-configuration) 中的说明设置 `static_server_base_url`。

## 导入的图像或视频为 0 字节 {: #imported-images-or-videos-are-0-bytes }

**症状**

- 导入的图像和视频保存在 `{inputs}/images/` 或 `{inputs}/videos/` 中时为 **0 字节**（文件资源管理器显示 `0 KB`）。
- 媒体不在编辑器中显示，重新打开工作流也不显示媒体。
- 退出并重新打开 Griptape Nodes 无济于事。

**原因**

将文件导入项目分为两步完成。引擎首先通过创建一个空文件来预留目标文件名，然后编辑器将文件内容发送到引擎在端口 `8124` 上运行的本地静态文件服务器。当第二步未能完成时，磁盘上就只剩下预留的空文件。

该问题已追踪为机器上的浏览器级故障，且仅在 Windows 10 上出现过。重启应用程序无法清除该故障。

**解决方法**

- 重启计算机。仅重启 Griptape Nodes 本身是不够的。

<a id="address-already-in-use-engine-wont-start"></a>
## "Address already in use" / 引擎无法启动 {: #address-already-in-use-the-engine-wont-start }

**症状**

启动时看到类似以下的错误：

```
The 'websocket_direct' driver could not start: its address is already in use.
Another Griptape Nodes engine is probably already running.
Stop the other engine (or change this driver's port) and try again.
```

**原因**

另一个 Griptape Nodes 引擎已经在运行，并占用了当前引擎所需的端口。

**解决方法**

1. 停止另一个引擎。退出所有其他 Griptape Nodes 窗口，并使用[上方媒体部分](#images-or-videos-arent-showing-in-the-editor)中的步骤检查残留的引擎进程。
1. 如果您有意在同一台机器上运行多个引擎，请参阅[在一台机器上运行多个引擎](#running-multiple-engines-on-one-machine)。

## "The requested address is not valid in its context" / 引擎无法启动 {: #the-requested-address-is-not-valid-in-its-context-the-engine-wont-start }

**症状**

在 Windows 上，引擎在启动期间退出并报错：

```
IPCManager: Driver 'websocket_direct' failed to start:
Failed to bind to 192.168.1.20:18125: The requested address is not valid in its context. (os error 10049)
```

**原因**

`websocket_direct` 被设置为监听当前计算机并不拥有的 IP 地址，通常是已发生变化的局域网地址或属于另一个网络适配器的地址。

**解决方法**

1. 将 `transports.websocket_direct.host` 设置为计算机当前拥有的地址，或设置为 `0.0.0.0` 以监听所有地址。请参阅[传输通道 (Transports)](guides/transports.md#settings)。
1. 在 Griptape Nodes Desktop 下，该地址来自其 **Direct Engine WebSocket URL** 设置，而非您的配置文件。请在[应用设置 (App Settings)](guides/desktop/app_settings.md) 中修改它。

## "cannot import name 'config' from 'griptape_nodes.cli.commands'" / `gtn` 无法启动 {: #cannot-import-name-config-from-griptape_nodesclicommands-gtn-wont-start }

**症状**

运行 `gtn` 时立即失败并报错：

```
ImportError: cannot import name 'config' from 'griptape_nodes.cli.commands' (unknown location)
```

**原因**

通过 `uv tool` 安装的 Griptape Nodes 混入了来自两个不同版本的包，通常发生在升级未完整完成之后。

**解决方法**

从头重新安装：

```bash
uv tool install --force --reinstall griptape-nodes
```

## 在一台机器上运行多个引擎 {: #running-multiple-engines-on-one-machine }

**症状**

当同一台机器上运行两个或更多引擎时，您会看到大量奇怪且看似无关的错误：请求被错误的引擎响应（或被响应两次）、不同编辑器会话之间的工作流和状态发生串扰、多个引擎在编辑器中看起来像同一个引擎、出现类似[上方地址已被占用](#address-already-in-use-the-engine-wont-start)的端口错误，或者出现类似[上方图像问题](#images-or-videos-arent-showing-in-the-editor)的媒体加载失败。

**原因**

这里叠加了两个独立的问题：

- **共享身份 (Shared identity)。** 当未设置 `GTN_ENGINE_ID` 时，在该机器上启动的每个引擎都会解析为同一个默认引擎身份。共享同一身份的引擎会监听相同的请求并共享相同的会话状态，因此它们都会尝试响应原本只发给其中一个引擎的请求。这正是产生大量古怪错误的原因。
- **端口冲突 (Port conflicts)。** 第一个引擎占用了默认端口（例如静态文件服务器的 `8124`）；后续引擎会回退到其他端口，这会导致所有仍指向默认端口的功能中断。MCP 服务器不会自动回退端口：使用默认 `GTN_MCP_SERVER_PORT` 的第二个引擎会直接因 "Address In Use" 启动失败，因此请为它指定独立的 `GTN_MCP_SERVER_PORT`。

**解决方法**

为每一个额外的引擎**分配各自独立的身份和独立的端口**：

```bash
GTN_ENGINE_ID=second-engine \
GTN_CONFIG_TRANSPORTS__WEBSOCKET_DIRECT__PORT=18126 \
STATIC_SERVER_PORT=9000 \
GTN_MCP_SERVER_PORT=9928 \
gtn engine
```

每个端口都必须与另一个引擎不同。其他传输通道设置请参阅[传输通道 (Transports)](guides/transports.md#settings)。

如果您并非有意运行多个引擎，请使用[上方媒体部分](#images-or-videos-arent-showing-in-the-editor)中的步骤查找并停止多余的引擎。

## "No sessions available" —— 许可证用户的引擎无法启动 {: #no-sessions-available-the-engine-wont-start-for-license-users }

**症状**

您使用许可证进行了激活（而非通过 Griptape Cloud 登录），启动时引擎在许可证分配阶段失败，并报错 `No sessions available`。

**原因**

您的组织拥有固定数量的许可证会话池（席位）。只要引擎处于运行状态就会占用一个席位，并在引擎正常关闭时释放该席位。`No sessions available` 意味着池中的每个席位当前均被占用——可能是正常使用（所有人都在使用自己的席位），也可能是因为存在**陈旧僵尸会话 (stale session)**：崩溃、被强制终止或仍在后台孤立运行的引擎会一直占用（并续期）其席位。

**解决方法**

1. 使用[上方媒体部分](#images-or-videos-arent-showing-in-the-editor)中的步骤检查本机是否存在孤立的残留引擎（尤其是在崩溃或强制退出之后）。停止该进程即可释放您的席位。
1. 如果某个席位被卡住，组织所有者可以释放它：在[管理看板 (Admin Dashboard)](enterprise/admin_dashboard.md#sessions) 中打开 **Sessions** 模态框，并对该陈旧会话点击 **Release** 以腾出席位。
1. 否则，陈旧会话在过期后会自动释放——当停止续期后席位会超时释放，因此等待几分钟后再试同样有效。

!!! note

    另一个相关错误 `No session pool configured` 表示您的组织根本没有配置许可证会话池——请联系负责管理您 Griptape Nodes 许可证的管理员。

## 编辑器黑屏或空白 {: #the-editor-is-black-or-blank }

**症状**

编辑器窗口变为黑屏或空白，通常发生在机器空闲或休眠之后，或者经历短暂的网络中断之后。

**解决方法**

- 按 Ctrl+Shift+R（Windows/Linux）或 Cmd+Shift+R（macOS）刷新编辑器。硬刷新会重新加载编辑器并重新连接到引擎。

## 节点库或节点缺失，或看到来自另一个引擎的错误 {: #libraries-or-nodes-are-missing-or-you-see-errors-from-another-engine }

**症状**

- 没有显示任何节点库，或者您预期的某个节点（例如 Agent 节点）消失了。
- 编辑器显示的错误引用了与当前所看内容不同的另一个引擎或工作流。

**原因**

通常由以下原因之一引起：

- **某些问题阻止了节点库加载。** 当节点库加载失败时（缺少依赖项、节点文件损坏、导入错误等），其节点会静默消失。**此时日志是唯一的事实依据。** 请导出或打开引擎日志，查找启动时与节点库加载相关的错误。
- **Libraries To Register 设置与预期不符。** 引擎只会加载 **Libraries To Register** 设置（位于 **Configuration Editor → Libraries → Library Registration**，在 `griptape_nodes_config.json` 中存储为 `app_events.on_app_initialization_complete.libraries_to_register`）中列出的节点库。如果某个节点库不在该列表中、被关闭，或其条目已失效，它的节点就不会显示。
- 您也可能只是连接到了与预期不同的另一个引擎，编辑器显示的是那个引擎的节点库和错误。

**解决方法**

1. **首先检查日志。** 查找启动期间加载节点库时输出的错误。报告的错误通常会指明节点库名称及其失败原因。请参阅[导出引擎日志](#exporting-engine-logs)。
1. 确认编辑器连接到的是哪个引擎。如果您在多台机器上运行了引擎，编辑器可能连接到了错误的引擎。
1. 打开 **Configuration Editor**，前往 **Libraries** 视图，检查 **Library Registration → Libraries To Register**。如果您需要的节点库缺失、被关闭或指向失效位置，请修正该条目，或通过 **Manage → Library Management → Add Library** 重新添加该节点库。请参阅[启用、禁用与移除节点库](guides/libraries.md#toggling-and-removing-libraries)和[安装节点库](guides/editor/managing_models_and_libraries.md#installing-a-library)。
1. 在 **Libraries** 面板中将过滤器设置为 **Errors**，检查安装或加载失败的节点库。请参阅[“我安装了节点库但看不到它的节点”](guides/libraries.md#i-installed-the-library-but-i-dont-see-its-nodes)。
1. 确保您的节点库保持最新。打开 **Manage → Library Management**，展开对应节点库并点击 **Check for Updates**，有可用更新时点击 **Update**。请参阅[更新节点库](guides/editor/managing_models_and_libraries.md#updating-a-library)。若要更新引擎本身，请参阅 [FAQ](faq.md#how-do-i-update-griptape-nodes)。

## "failed to locate pyvenv.cfg" / 引擎无法启动 {: #failed-to-locate-pyvenvcfg-the-engine-wont-start }

**症状**

启动时，引擎无法启动并报错：

```
failed to locate pyvenv.cfg: The system cannot find the file specified.
```

**原因**

先前的卸载操作未完全完成，导致 Griptape Nodes 的虚拟环境处于损坏状态。

**解决方法**

1. 再次卸载 Griptape Nodes 以清除损坏的安装：

    ```bash
    griptape-nodes self uninstall
    ```

    由于 `griptape-nodes` 命令本身也是在该虚拟环境中运行的，损坏的虚拟环境可能也会阻止 `griptape-nodes` 启动。如果在尝试卸载时遇到相同的错误，请按照[卸载 Griptape Nodes (Uninstalling Griptape Nodes)](uninstalling.md#manual-engine-install) 中的步骤手动移除安装文件。

1. 按照[安装指南 (installation)](installation.md) 重新安装。

## "Attempted to create a Flow with a parent 'None'" / 通常无害 {: #attempted-to-create-a-flow-with-a-parent-none-usually-harmless }

**症状**

您会看到此错误，通常出现在加载或构建工作流时：

```
Attempted to create a Flow with a parent 'None', but no parent with that name could be found.
```

**原因**

一个已知的偶发性错误。在几乎所有情况下它都是无害的，不会影响您的工作。

**解决方法**

1. 通常可以忽略它并继续工作。
1. 如果它阻碍了您的操作，重启引擎即可消除。
1. 如果您能够稳定复现该问题，非常感谢您[提交缺陷报告](https://github.com/griptape-ai/griptape-nodes-engine/issues/new?template=bug_report.yml&title=Attempted%20to%20create%20flow%20with%20a%20parent%20%27None%27)并附上触发该问题的上下文背景。

## "ssl.SSLCertVerificationError" / 引擎无法运行 {: #sslsslcertverificationerror-the-engine-wont-run }

**症状**

当您尝试运行 Griptape Nodes 时，看到：

```
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1000)
```

**原因**

您机器上的 Python 安装环境无法访问经验证的 SSL 证书。

**解决方法**

1. 使用 [python.org](https://www.python.org/downloads/) 安装程序重新安装 Python。Griptape Nodes 需要 Python 3.12。
1. 在安装结束时，选择 **Install Certificates**。
    - 如果安装程序未提供该选项，请运行 `/Applications/Python\ 3.12/Install\ Certificates.command`。

## 导出引擎日志 (Exporting engine logs) {: #exporting-engine-logs }

当您报告问题（或自行深入排查问题）时，引擎日志通常是首先要查看的内容。不过，仅凭日志本身往往难以说明全部情况——加载了哪些节点库、哪些设置处于生效状态以及设置了哪些 API 密钥同样重要。诊断包（diagnostics bundle）可以一步收集所有这些信息。

### 一次性收集所有信息 {: #collecting-everything-at-once }

**诊断包 (diagnostics bundle)** 是一个包含以下内容的 zip 压缩文件：

| 包内文件           | 为查看者提供的信息                                                                   |
| ------------------ | ------------------------------------------------------------------------------------ |
| `logs/*.log`       | 保存在磁盘上的日志文件，按时间由新到旧排列。最上面的文件涵盖您生成诊断包时的当前会话 |
| `logs/session.log` | 引擎在本次会话中记录在内存中的所有内容。仅当没有任何日志写入日志文件时才会包含       |
| `report.json`      | 运行的引擎版本、所在机器、生效的设置，以及每个节点库和项目加载时的状态               |
| `doctor.json`      | [`doctor`](reference/command_line_interface.md#doctor) 健康检查结果：存在什么问题以及每项问题的处理方法 |
| `workflow/`        | 当前打开的工作流（最后一次保存的状态）。仅当从编辑器生成诊断包时才会包含             |
| `manifest.json`    | 上述所有文件的清单，以及出于安全考虑被移除的所有内容的计数                           |
| `README.md`        | 针对以上所有内容的通俗说明指南                                                       |

生成诊断包：

```bash
gtn diagnostics collect
```

通过这种方式生成的诊断包不包含 `workflow/` 文件夹：因为该命令会启动一个独立的引擎，而该引擎没有打开任何工作流。若要包含您正在编辑的工作流，请改为从编辑器中生成诊断包。

该命令会在当前目录下写入 `griptape-nodes-diagnostics-<version>-<timestamp>.zip`。若要将其保存到更容易找到的位置：

```bash
gtn diagnostics collect --output ~/Desktop
```

将该文件附加到您的缺陷报告中即可。系统不会自动上传任何内容——诊断包写入在您的本机上，是否分享完全由您决定。

!!! note "哪些内容会被移除，以及分享前需要检查什么"

    诊断包由引擎写入，引擎知道自己的 API 密钥，因此它会搜索所收集的每一个文件并将这些密钥连同任何具有凭证格式的内容一并移除。主目录路径会替换为 `~`，您的用户名会替换为 `<user>`；如果您希望保留它们，可传入 `--show-identity`。所有被移除的内容都会显示为 `<redacted>`，且 `manifest.json` 会统计每一处移除，从而能够区分本来就为空的设置与被隐藏的设置。

    它无法找到的是从未告知过引擎且不具备标准凭证格式的机密信息——例如输入到节点文本字段中的密码，或某个节点库以自有格式写入其自身日志中的令牌。在将诊断包附加到任何公开位置之前，请先快速浏览 `logs/` 下的文件和工作流文件，因为保留下来的内容取决于您机器上原有的内容。

如果您只需要查看健康检查结果而不需要生成待发送的文件，请运行：

```bash
gtn doctor
```

它会打印出一张检查结果表格，并为任何需要处理的项目提供修复方法。

### 从桌面应用程序导出 {: #from-the-desktop-application }

桌面应用程序为其管理的本地引擎保留独立的日志文件，并且可以按时间范围导出日志，而不仅限于当前会话。当问题发生在一段时间之前或跨越了引擎重启时，这尤其有用。

1. 点击顶部标题栏中的 **Engine**（显示引擎状态的按钮）以打开引擎弹出框。
1. 在 **Managed Engine** 下方，点击 **Logs** 打开引擎日志窗口。
1. 点击 **Export**。
1. 在 **Export Logs** 对话框中，选择：
    - **Current Engine Session** —— 自引擎上次启动以来的日志。
    - **Time Range** —— 特定时间戳之间的日志，可设置 **From** 时间以及 **To** 时间或勾选 **Now** 复选框。当问题刚刚发生时，导出最近半小时左右的日志通常比导出整个会话更有用。
1. 选择 `.txt` 文件的保存位置。

!!! note

    导出功能需要启用桌面应用程序[应用设置 (App Settings)](guides/desktop/app_settings.md#logging-and-diagnostics) 中的 **Write engine logs to file** 设置。该设置默认启用；如果 **Export** 按钮处于禁用状态，请使用其旁边的 **Manage** 链接跳转到该设置项。

### 从终端获取 {: #from-the-terminal }

如果您手动运行引擎（使用 `gtn` 或 `gtn engine`），日志会直接打印到该终端中。向上滚动并从那里复制相关部分即可。

引擎也会保留自己的日志文件，因此您不必非得在终端仍打开时捕捉问题。每个引擎进程都会在引擎状态目录（`<XDG_STATE_HOME>/griptape_nodes`，或者设置了 `GTN_ENGINE_STATE_DIR` 时对应的路径）的 `logs` 文件夹中写入一个文件，在达到 10 MB 时进行滚动切分，并删除一周内未被修改过的文件。有三个设置项控制此行为：`logging.log_to_file`、`logging.log_directory` 和 `logging.log_retention_days`（请参阅[配置参考 (Configuration Reference)](reference/configuration_reference.md)）。`gtn diagnostics collect` 会为您收集这些文件。

如果日志显示的细节不够充分，可以提高引擎的日志级别：打开配置编辑器（**Settings → All Settings**），搜索 "log level"，将其设置为 `DEBUG`，然后复现问题（请参阅[在编辑器中编辑设置](guides/configuration.md#editing-settings-in-the-editor)）。在未连接编辑器的无头（headless）模式下运行时，可以通过环境变量进行设置：

```bash
GTN_CONFIG_LOG_LEVEL=DEBUG gtn
```

!!! tip

    引擎会在内存中保留最近 5,000 行日志，因此即使关闭了日志文件写入，在问题发生后立即生成诊断包也能捕获到现场日志——它们会作为 `logs/session.log` 打包进来。当引擎写入了日志文件时，该文件中已经包含了相同的行以及更多内容，因此诊断包会直接打包该日志文件而省略 `session.log`。无论哪种情况，日志行都只包含当前日志级别所允许记录的内容，因此如果您需要调试细节，请在复现问题之前将日志级别设置为 `DEBUG`。`logging.session_log_buffer_lines` 用于控制内存中保留的行数。
