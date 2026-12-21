# 应用设置 (App Settings) {: #app-settings }

Griptape Nodes Desktop 拥有其独立的设置界面，与您从编辑器的 **Settings** 菜单访问的引擎和编辑器设置相互分离。应用设置 (App Settings) 涵盖了桌面应用程序自身所管理的各项配置：关闭方式、界面主题、传递给引擎的工作区、您的许可证、日志文件以及应用程序的自我更新方式。

有关启动时的配置项，请参阅[桌面环境变量 (Desktop Environment Variables)](environment_variables.md)。

## 打开应用设置 (Opening App Settings) {: #opening-app-settings }

点击窗口右上角的您的名称，然后选择 **App Settings**。如果您是通过许可证密钥激活，而不是使用 Griptape 账户登录，该按钮将显示为 **Interactive license**（或您的具体许可证类型）而不是您的名称。

![从账户菜单打开 App Settings](../../assets/img/desktop/app_settings-open_menu.png)

设置完成后，点击左上角的 **Back to editor**。大多数更改在修改后立即自动保存；需要手动确认保存的地方在下文中有专门说明。

!!! note

    应用设置 (App Settings) 与编辑器的 **Settings** 菜单不同。后者用于配置引擎和编辑器——例如画布主题、自动保存、API 密钥和机密信息、MCP 服务器、节点库设置——其详细说明请参阅[编辑器概览 (Editor overview)](../editor/index.md#settings)。只有 Griptape Nodes Desktop 才拥有 App Settings；如果您自行运行引擎并在浏览器中使用编辑器，请改为参阅[引擎配置 (Configuration)](../configuration.md)。

## 常规 (General) {: #general }

![General 部分](../../assets/img/desktop/app_settings-general.png)

**Confirm before closing** 会在您退出应用时显示确认对话框。退出应用会停止引擎，从而取消所有正在运行的任务，因此如果您经常运行耗时较长的工作流，建议保持开启此项。

## 外观 (Appearance) {: #appearance }

![Appearance 部分](../../assets/img/desktop/app_settings-appearance.png)

**Theme** 将应用程序边框设置为 **Light**（浅色）、**Dark**（深色）或 **System**（跟随操作系统设置）。

**Show system monitor** 会在主导航栏下方添加一个状态条，每秒更新显示实时的 CPU、内存和 GPU 利用率。当您运行本地模型并希望查看硬件资源是否还有富余时，这非常实用。

## 工作区与节点库 (Workspace & Libraries) {: #workspace-libraries }

![Workspace & Libraries 部分](../../assets/img/desktop/app_settings-workspace_libraries.png)

**Workspace Directory** 是 Griptape Nodes 存储您的[项目文件 (project files)](../../glossary.md#project-files) 和[生成资产 (generated assets)](../../glossary.md#generated-assets) 的位置。使用 **Browse** 可以选择其他文件夹。更改此目录不会移动您现有的文件，因此请将其指向一个您能够再次找到的文件夹。有关引擎如何使用工作区，请参阅[工作区 (Workspace)](../projects/workspace.md)。

**Import existing configuration** 会打开 **Import Configuration** 对话框，它会在常规位置搜索您此前自行安装和配置的引擎所留下的 Griptape Nodes 配置。在 **Select configuration to import** 下选择所需的配置后，桌面应用就会采用其设置（包括其工作区目录），从而免去您重新输入的麻烦。如果未自动找到任何配置，可以使用 **Browse for config file** 或 **Scan home directory**。

**Additional Libraries** 可在内置节点库之外安装可选的附加节点库：

- **Install Griptape Nodes Diffusers Library** — 使用 Diffusers 进行媒体生成。它需要性能强劲的计算机，且部分模型需要支持 CUDA 的 NVIDIA GPU。

该节点库随后也可以从 **Manage → Library Management** 进行安装；请参阅[节点库 (Libraries)](../libraries.md)。

此部分中的任何更改只有在您点击 **Apply Changes** 后才会生效，该操作会停止引擎、重新配置并再次启动它。请务必先保存您的工作流。

## 引擎 (Engine) {: #engine }

![Engine 部分](../../assets/img/desktop/app_settings-engine.png)

!!! note

    此部分仅在您使用许可证密钥激活时才会显示，此时应用程序处于直接引擎连接模式。如果您使用 Griptape 账户登录，则不会看到此部分——重启和管理引擎的操作位于 Engine 页面中。

**Direct Engine WebSocket URL** 是本地引擎绑定的地址，也是桌面应用直接与引擎通信时拨号连接的地址。默认值 `ws://127.0.0.1:18125` 是一个仅限本机访问的本地回环套接字。仅当您的引擎监听在其他地址时才需要修改它，修改后请重启引擎以使其生效。该连接在引擎端对应的是 `websocket_direct` 传输层；请参阅[传输层 (Transports)](../transports.md)。

## 引擎访问令牌 (Engine Access Token) {: #engine-access-token }

Griptape Nodes Desktop 会生成其所运行引擎接受的访问令牌。与任何引擎一样，它在每个直接连接上都要求提供该令牌或 Griptape Cloud 连接授权：包括编辑器自身、`websocket_direct`、`http_direct` 和 MCP。除非设置了 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`，否则仅凭位于同一台计算机上并不会自动放行连接。复制该令牌即可连接脚本、DCC 面板或 MCP 客户端；有关这些客户端如何使用它，请参阅[连接其他应用 (Connect Other Apps)](../mcp/external_clients.md#token)，有关它涵盖的传输层，请参阅[凭据 (Credentials)](../transports.md#credentials)。

眼睛图标按钮 (**Show token**) 可以显示令牌，**Copy** 可将其复制到剪贴板。**Regenerate** 会替换令牌并重启引擎：正在其上运行的任何工作流都会停止，且仍在使用旧令牌的任何应用都需要换用新令牌才能重新连接。

## 许可证 (License) {: #license }

![License 部分](../../assets/img/desktop/app_settings-license.png)

如果您的组织使用许可证密钥运行 Griptape Nodes，您可以在此部分管理它们。每个已激活的许可证都会显示为一张卡片，包含其所属组织、许可证 ID、类型和到期日期，当前正在使用的许可证还会带有一个 **Active** 徽章。点击铅笔图标可以为它指定一个更易辨识的名称，或点击 **Remove** 在当前计算机上停用它。将另一个许可证设为活动许可证会重启引擎。

当有活动许可证时，会显示 **Griptape Server Endpoint**。它将桌面应用和引擎指向私有化部署 (on-premises) 的 Griptape 服务器以处理云端和许可证请求，而不使用默认的 `https://cloud.griptape.ai`。编辑后请点击 **Save**，然后重启引擎。

当有活动许可证时，还会显示 **Route HTTPS traffic through this server**。该选项默认关闭，开启后会通过非默认的服务器端点路由 HTTPS 流量。有关环境要求和设置步骤，请参阅[通过管理服务器路由 HTTPS 流量 (Route HTTPS traffic through the Admin Server)](../../enterprise/using_the_admin_server.md#route-https-traffic-through-the-admin-server)。

若要添加另一个密钥，请将其粘贴到输入框中并点击 **Add & Activate**。

有关完整的激活演练指南，请参阅[使用管理服务器 (Using the Admin Server)](../../enterprise/using_the_admin_server.md)。负责签发密钥的管理员应从[管理仪表板 (Admin Dashboard)](../../enterprise/admin_dashboard.md) 开始阅读。

## 日志与诊断 (Logging and Diagnostics) {: #logging-and-diagnostics }

![Logging and Diagnostics 部分](../../assets/img/desktop/app_settings-logging.png)

在复现您想要报告的问题之前，请先开启这些选项。

- **Write engine logs to file** — 将引擎输出保存到日志文件中。文件每达到 10MB 会自动轮转。开启此项后，您还可以从 Engine 页面导出引擎日志。
- **Write application logs to file** — 保存桌面应用程序和编辑器日志，同样每 10MB 自动轮转。点击 **Export** 时会询问您是要导出当前会话还是特定时间范围的日志，随后将日志写入文件，方便您作为附件添加到 Bug 报告中。
- **Log Retention** — 在自动删除日志文件之前保留它们的时长。选择一个数字和单位（**Days**、**Months** 或 **Years**）；默认为 7 天。勾选 **Don't delete log files** 可永久保留日志。

获取日志后如何排查问题，请参阅[故障排除 (Troubleshooting)](../../troubleshooting.md)。

## 更新 (Updates) {: #updates }

![Updates 部分](../../assets/img/desktop/app_settings-updates.png)

**Current Version** 显示您当前运行的桌面应用版本，**Check for Updates** 会立即检查是否有新版本，而不必等到下次启动应用。

**Update Behavior** 控制发现更新时的处理方式：

| 设置                  | 作用                                                                     |
| --------------------- | ------------------------------------------------------------------------ |
| **Auto-Update**       | 在启动时自动下载并安装更新。                                             |
| **Prompt for Update** | 当有可用更新时显示通知横幅。这是默认设置。                               |
| **Silence Updates**   | 跳过自动更新检查和通知。您仍然可以手动运行 **Check for Updates**。       |

**Show release notes after updates** 会在应用完成自我更新后显示变更摘要。

!!! note "Updates are disabled by your organization"

    看到此消息意味着管理员已通过[计算机级策略文件 (machine-level policy file)](../../enterprise/disabling_app_updates.md) 禁用了应用更新。此时 **Check for Updates**、**Update Behavior** 和 **Release Channel** 均不可用。**Show release notes after updates** 依然可用。

### 发布通道 (Release channels) {: #release-channels }

**Release Channel** 用于选择桌面应用更新到的构建通道。

![显示 Stable 和 Nightly 的 Release Channel 下拉菜单](../../assets/img/desktop/app_settings-release_channel.png)

| 通道        | 您将获得的版本                                                                                                                               |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stable**  | 经过测试的稳定版。这是默认选项，除非您有特殊理由需要使用 Nightly，否则都应选择此项。                                                         |
| **Nightly** | 每天发布的最新构建版本，随桌面应用一起打包了预发布版的引擎和编辑器构建。版本号形如 `0.22.0-nightly.20260611.123`。                           |

Nightly 构建每天发布一次，且仅保留最近的 14 个构建版本，因此如果某个 Nightly 安装环境搁置超过两周未更新，下次更新时将会直接跨越多个版本。

!!! warning

    Nightly 构建直接切自最新的开发分支，而非经过完整测试的发布版本。它们可能包含 Bug、未完成的功能以及随后可能被回滚的更改。请勿将 Nightly 用于生产工作，如果您确实在运行它，请务必频繁保存您的工作流。

切换通道会在下一次检查更新时生效——无论是下次启动应用、后台每隔几小时运行一次的定期检查，还是您点击 **Check for Updates** 的那一刻。您无需重新安装应用，而且即使 **Stable** 的版本号低于您当前所处的 Nightly 版本，切回 **Stable** 也能正常工作。无论怎样切换，您的工作区、工作流和设置都保持不变。

如果您是自行安装引擎而不是使用桌面应用，与之对应的是 [FAQ](../../faq.md#how-can-i-test-out-unreleased-features) 中介绍的预发布引擎通道。

## Griptape Cloud API 密钥 (Griptape Cloud API Key) {: #griptape-cloud-api-key }

![Griptape Cloud API Key 和 App Data Locations 部分](../../assets/img/desktop/app_settings-api_key_data_locations.png)

这是桌面应用为您自动配置的 API 密钥，默认处于隐藏状态。点击 **Show** 可显示密钥，点击 **Copy** 可将其复制到剪贴板——当您希望在手动安装的引擎或脚本中使用同一个密钥时非常方便。请像保管密码一样妥善保管它。此部分仅在应用为您分配了密钥时才会显示，因此如果您是通过许可证密钥激活而不是登录账户，则不会看到此部分。

## 应用数据位置 (App Data Locations) {: #app-data-locations }

桌面应用存放其自身数据的目录，与您的工作区相互独立。点击 **Open** 可在 Finder、文件资源管理器 (Explorer) 或您的文件管理器中打开对应的文件夹。日志文件不存放在此处；如需导出日志，请从[日志与诊断](#logging-and-diagnostics)导出，或者对于引擎日志，请从 Engine 页面导出。

## 环境信息 (Environment Information) {: #environment-information }

![Environment Information 部分](../../assets/img/desktop/app_settings-environment_info.png)

您当前运行环境的完整快照：包含桌面应用版本和构建号、内置的编辑器版本、Python 解释器及其已安装的包、Griptape Nodes 引擎版本和打包目录，以及您的操作系统平台详情。点击 **Refresh** 可重新读取该信息。

点击 **Copy** 可将整份报告复制到剪贴板，点击 **Export...** 可将其保存为文件。在提交任何 Bug 报告时，请附上该信息。
