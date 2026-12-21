# 安装 Griptape Nodes (Installing Griptape Nodes) {: #installing-griptape-nodes }

运行 Griptape Nodes 有两种方式：

- **[Griptape Nodes Desktop](#griptape-nodes-desktop-recommended)**（推荐）—— 一款完全托管的桌面应用程序，捆绑了引擎和编辑器。它负责处理登录、为您配置 API 密钥，并将所有组件保持在最新状态。无需使用终端。
- **[手动安装引擎](#advanced-manual-engine-install)** —— 面向希望从命令行自行安装和运行引擎、并搭配基于 Web 的编辑器使用的高级用户。

如果您的组织向您提供的是**许可证密钥**而非 Griptape 账号，请参阅下方的[使用许可证激活](#activating-with-a-license)。

## Griptape Nodes Desktop（推荐） {: #griptape-nodes-desktop-recommended }

Griptape Nodes Desktop 是同时包含引擎和编辑器的单一应用程序。它会自动安装和管理引擎、完成登录，并代您配置 Griptape API 密钥——无需手动配置任何内容。

### 1. 下载并安装 {: #1-download-and-install }

从 [griptapenodes.com](https://griptapenodes.com) 下载适用于您操作系统平台的 Griptape Nodes Desktop。支持 macOS、Windows 和 Linux。

### 2. 登录 {: #2-sign-in }

启动应用程序并点击 **Login or Sign-Up**，使用您的 Griptape 账号登录。

<!-- screenshot: the desktop app login screen showing the Login or Sign-Up button and the Activate with a License button -->

> 如果您已经注册过 [Griptape Cloud](https://cloud.griptape.ai)，您现有的凭证可以直接在此使用！

如果您的组织向您签发了许可证密钥而非 Griptape 账号，请改为点击 **Activate with a License**——请参阅[使用许可证激活](#activating-with-a-license)。

### 3. 选择工作区 {: #3-choose-your-workspace }

首次运行时，系统会要求您选择一个*工作区目录 (workspace directory)*。工作区目录是 Griptape Nodes 保存您的[项目文件](./glossary.md#project-files)和[生成的资产](./glossary.md#generated-assets)的位置。您可以接受默认位置，或选择您偏好的任何位置。

<!-- screenshot: the desktop app first-run workspace setup step with the default workspace directory shown -->

这样就完成了！应用程序会处理好其余工作——安装引擎、生成 API 密钥并打开编辑器。您现在可以继续学习[教程 (tutorials)](tutorials/index.md) 了。

您稍后可以在[应用设置 (App Settings)](guides/desktop/app_settings.md) 中更改工作区、管理许可证以及选择应用程序的自动更新方式。

## 进阶：手动安装引擎 {: #advanced-manual-engine-install }

更倾向于自己管理引擎？通过这种方式，您可以从命令行安装引擎，并在 Web 浏览器中通过 [https://nodes.griptape.ai](https://nodes.griptape.ai) 使用编辑器。

编辑器和引擎相互解耦，并通过事件服务进行通信，因此引擎不必与您的浏览器运行在同一台机器上。如果您希望引擎能够使用比笔记本电脑更多的计算资源，可以在另一台独立机器上运行它——以下说明对这两种方式同样适用。

### 1. 注册或登录 {: #1-sign-up-or-log-in }

首先，请访问 [https://griptapenodes.com](https://griptapenodes.com) 并点击登录按钮。

> 如果您已经注册过 [Griptape Cloud](https://cloud.griptape.ai)，您现有的凭证可以直接在此使用！

登录后，编辑器会打开并显示引擎设置对话框（每当没有连接引擎时，该对话框会自动出现）。选择 **Get Started** 选项卡并展开 **Install Engine Manually**，按照以下步骤操作。

<!-- screenshot: the engine setup dialog on the Get Started tab, showing the Griptape Nodes Desktop download card and the Install Engine Manually accordion expanded -->

### 2. 安装引擎 {: #2-install-the-engine }

1. 如果尚未安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)，请先安装它。

1. 运行以下命令安装 Griptape Nodes 引擎：

    ```bash
    uv tool install griptape-nodes
    ```

安装完成后，在终端中*首次*运行 `griptape-nodes`（或简写 `gtn`），系统将引导您完成一系列配置问题。

### 3. 配置 {: #3-configuration }

**首先**，系统会提示您输入 Griptape API Key。该密钥允许引擎与编辑器进行通信。

1. 返回 Web 浏览器中的编辑器标签页。在引擎设置对话框中，于 **Get Started** 选项卡的 **Install Engine Manually** 部分下，打开 **Generate an API Key** 步骤。

1. 点击 **Generate API Key** 按钮。您的新密钥将显示在原来的按钮位置。

1. 复制该密钥并将其粘贴到终端提示符处。该密钥在浏览器中仅显示一次，请在继续之前将其复制下来。

<!-- screenshot: the Generate an API Key step in the Install Engine Manually section, with a generated key shown in place of the button -->

```
╭─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ Griptape API Key                                                                                                        │
│         A Griptape API Key is needed to proceed.                                                                        │
│         This key allows the Griptape Nodes Engine to communicate with the Griptape Nodes Editor.                        │
│         In order to get your key, return to the https://nodes.griptape.ai tab in your browser and click the button      │
│         "Generate API Key".                                                                                             │
│         Once the key is generated, copy and paste its value here to proceed.                                            │
╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
Griptape API Key (YOUR-KEY-HERE):
```

!!! info

    如果您之前运行过 `gtn init`，此对话框中可能会直接显示您原有的密钥。您可以按 Enter 键接受它，或根据需要输入其他值。

**其次**，系统会提示您设置*工作区目录 (workspace directory)*。工作区目录是引擎保存[项目文件](./glossary.md#project-files)和[生成的资产](./glossary.md#generated-assets)的位置。它还将包含用于存放 Griptape Nodes [密钥 (secret keys)](./glossary.md#secret-keys) 的 [.env](./glossary.md#.env) 文件。

```
╭───────────────────────────────────────────────────────────────────╮
│ Workspace Directory                                               │
│     Select the workspace directory. This is the location where    │
│     Griptape Nodes will store your saved workflows.               │
│     You may enter a custom directory or press Return to accept    │
│     the default workspace directory                               │
╰───────────────────────────────────────────────────────────────────╯
Workspace Directory (/Users/user/Documents/GriptapeNodes)
```

按 Enter 键将使用默认路径：`<current_working_directory>/GriptapeNodes`，其中 `<current_working_directory>` 是您运行 `gtn` 命令所在的目录。或者，您也可以指定您偏好的任何位置。

**最后**，系统会提供几个可选配置步骤。每个步骤都可以通过接受默认值来跳过，且所有配置稍后都可以重新修改：

- **Storage backend（存储后端）** —— 将静态文件存储在本地（默认）或存储在 Griptape Cloud 存储桶中。
- **Griptape Cloud bucket（云端存储桶）** —— 用于在多台机器之间同步工作流和资产。
- **Hugging Face token** —— 仅当您计划从 Hugging Face Hub 下载受门禁限制（gated）的模型时才需要。
- **Additional libraries（附加节点库）** —— 可选安装 Diffusers 和 Griptape Cloud 节点库。

> 如果日后需要更改配置，您可以随时使用 `gtn init` 命令重新进入此配置流程。

### 4. 启动引擎 {: #4-start-your-engine }

现在安装已完成，您可以开始创建第一个工作流或试用示例工作流了。首先，在终端中运行 `griptape-nodes`（或 `gtn`），然后返回浏览器。您在 [https://nodes.griptape.ai](https://nodes.griptape.ai) 的浏览器标签页将自动更新并显示 *Create from scratch*（允许您从空白画布开始），同时还会提供多个可供实验的 Griptape Nodes 示例工作流！

<!-- screenshot: the editor after the engine connects, showing Create from scratch and the sample workflows -->

若要改为从本机加载编辑器，请参阅[在本地运行编辑器 (Running the Editor Locally)](guides/local_editor.md)。

## 使用许可证激活 {: #activating-with-a-license }

组织可以使用许可证密钥（而非个人 Griptape 账号）来运行 Griptape Nodes。如果您的组织管理员向您发送了许可证密钥，您无需注册任何账号：

1. 按照上文说明安装 [Griptape Nodes Desktop](#griptape-nodes-desktop-recommended)。
1. 在登录界面上，点击 **Activate with a License**，而不是常规登录。
1. 粘贴您的许可证密钥并完成激活。

如果您的组织运行着本地部署的[管理服务器 (Admin Server)](enterprise/admin_server.md)，您还需要在激活期间将应用程序指向该服务器。关于许可证激活流程的完整说明，请参阅[使用管理服务器 (Using the Admin Server)](enterprise/using_the_admin_server.md)。

希望签发和管理许可证密钥的组织管理员应从[管理看板 (Admin Dashboard)](enterprise/admin_dashboard.md) 指南开始阅读。关于两种部署模型中各组件如何协同工作的架构图，请参阅[系统架构 (Architecture)](architecture.md)。

## 下一步 {: #next-steps }

接下来，开始学习如何在 Griptape Nodes 中实际开展工作！[开始学习](tutorials/index.md)

若需移除 Griptape Nodes，请参阅[卸载 Griptape Nodes (Uninstalling Griptape Nodes)](uninstalling.md)。

处于代理服务器之后、启用了 TLS 检查，或者没有互联网访问权限？请参阅[离线与代理环境安装 (Offline and Proxy Installs)](offline_and_proxy_installs.md)。
