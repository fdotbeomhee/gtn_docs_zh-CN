# 常见问题解答 (Frequently Asked Questions) {: #frequently-asked-questions }

!!! tip

    正在排查某个特定问题或错误？请参阅[故障排查 (Troubleshooting)](troubleshooting.md)，了解常见问题及其恢复方法。

## 我的工作区在哪里（我的文件保存在哪里）？ {: #where-is-my-workspace-where-do-my-files-save }

已保存的工作流等文件均保存在工作区目录（Workspace Directory）中。

您可以在 Griptape Nodes 编辑器中找到工作区目录的路径：

1. 打开 Griptape Nodes 编辑器。
1. 打开现有工作流或创建一个空白工作流。
1. 点击“Settings”。
1. 选择“Configuration Editor”。
1. 点击最左侧一列中的“Griptape Nodes Settings”（若尚未选中）。
1. 路径列在“Workspace Directory”下方。

如果您未运行编辑器，请运行以下命令，它会报告您的工作区目录：

```bash
gtn config show | grep workspace
```

## 我可以在与编辑器不同的机器上运行引擎吗？ {: #can-i-run-the-engine-on-a-different-machine-than-the-editor }

引擎（Engine）和编辑器（Editor）可以运行在完全不同的机器上。请记住，您保存的任何文件或注册的节点库都将存储在运行引擎的机器上。因此，如果您在查找文件时没有立即找到，请再次确认引擎当前运行在哪台机器上。

## Griptape Nodes 安装在哪里？ {: #where-is-griptape-nodes-installed }

想查找 Griptape Nodes 的确切安装位置？以下命令将为您显示其精确安装路径：

=== "macOS / Linux"

    ```bash
    dirname $(dirname $(readlink -f $(which griptape-nodes)))
    ```

=== "Windows (PowerShell)"

    ```powershell
    Split-Path (Split-Path (Get-Command griptape-nodes).Source)
    ```

## 我可以查看或编辑配置文件吗？ {: #can-i-see-or-edit-my-config-file }

要获取配置文件路径，请前往编辑器顶部的 Settings 菜单，然后选择 **Copy Path to Settings**。这会将配置文件路径复制到您的剪贴板中。

如果您习惯在命令行中工作，也可以使用：

```
gtn config show
```

<a id="initial-setup"></a>
## 初始设置后如何安装 Advanced Media Library？ {: #how-do-i-install-the-advanced-media-library-after-initial-setup }

关于安装和管理节点库（包括非 Advanced-Media 库）的完整说明，请参阅[节点库 (Libraries)](guides/libraries.md)。

如果您在初始设置期间选择跳过了安装 Advanced Media Library，但现在希望添加它，可以通过运行以下命令进行安装：

```bash
gtn init
```

这将重新启动设置流程。您可以按 Enter 键保留现有的工作区和 Griptape Cloud API Key 设置。当出现以下提示时：

```
Register Advanced Media Library? [y/n] (n):
```

按 **y** 安装 Advanced Media Library，或按 **n** 跳过安装。

!!! note

    Advanced Media Library 中的某些节点需要特定模型才能正常运行。您需要单独安装这些模型。

    请查阅各节点的文档以确定哪些节点需要哪些模型；每篇文档都包含指向具体依赖要求的链接。

## Advanced Media Library 中已弃用的节点去哪里了？ {: #what-happened-to-deprecated-nodes-from-the-advanced-media-library }

0.64.0 版本移除了 Advanced Media Library 中已弃用的节点。这些节点此前已被标记为弃用，并已替换为更灵活的替代节点。

如果您的工作流使用了已弃用的节点，请参阅 [MIGRATION.md](https://github.com/griptape-ai/griptape-nodes-engine/blob/main/MIGRATION.md) 迁移指南。该综合指南提供了：

- 已移除节点及其对应替代节点的完整列表
- 分步迁移说明
- 替代节点的可视化示例
- 关于全新 Diffusion Pipeline Builder 系统的详细信息

迁移指南涵盖了所有已弃用的图像处理、扩散流水线（diffusion pipeline）、超分辨率放大（upscaling）和 LoRA 节点的替代方案。

## 如何卸载 Griptape Nodes？ {: #how-do-i-uninstall-griptape-nodes }

请参阅[卸载 Griptape Nodes (Uninstalling Griptape Nodes)](uninstalling.md)。

## 如何更新 Griptape Nodes？ {: #how-do-i-update-griptape-nodes }

Griptape Nodes 每次运行时都会自动检查是否需要更新。如果需要，系统会提示您输入 (y/n) 进行确认。回答 y 即可自动更新到最新版本的引擎。

如果您希望*手动*更新，可以随时使用以下任一命令组合：

```bash
griptape-nodes self update
griptape-nodes libraries sync
```

或

```bash
gtn self update
gtn libraries sync
```

## 在哪里可以提供反馈或提问？ {: #where-can-i-provide-feedback-or-ask-questions }

您可以通过以下多个渠道与我们联系：

- [官方网站 (Website)](https://www.griptape.ai) - 访问我们的主页了解常规信息
- [Discord](https://discord.com/invite/rpWWNmgGv9) - 加入我们的社区进行提问和讨论
- [GitHub](https://github.com/griptape-ai/griptape-nodes) - 提交问题（Issues）或为代码库做出贡献

每个文档页面页脚（右下角）的三个图标也提供相同的链接。

## 如何测试尚未发布的功能？ {: #how-can-i-test-out-unreleased-features }

如果您有兴趣测试尚未发布的功能，可以安装 Griptape Nodes 的预发布构建版本（pre-release builds）。

!!! warning

    预发布构建版本不保证稳定性，可能包含错误或尚未完成的功能。请自行承担使用风险。

如果您使用 Griptape Nodes Desktop，请在[应用设置 (App Settings)](guides/desktop/app_settings.md#release-channels) 中将 **Release Channel** 切换为 **Nightly**。Nightly 构建版本每天发布，随应用一起捆绑预发布版本的引擎和编辑器构建。您可以随时切回 **Stable**，无需重新安装。

如果您自行安装引擎，预发布版引擎每天会向 [latest](https://github.com/griptape-ai/griptape-nodes-engine/releases/tag/latest) 标签发布两次。

若要切换到预发布更新通道，请运行以下命令：

```
uv tool uninstall griptape-nodes
uv tool install git+https://github.com/griptape-ai/griptape-nodes.git@latest --reinstall --force --python 3.12
```

这将卸载当前版本的 Griptape Nodes，并从 GitHub 仓库安装最新的预发布构建版本。

!!! info

    使用 `uv tool uninstall griptape-nodes` 进行卸载不会移除您现有的项目或设置。它仅移除 Griptape Nodes 引擎本身。

您可以通过运行 `gtn self version` 确认是否切换成功。您的版本号应显示对某个 git commit 的引用：

```
gtn self version
v0.31.0 (git - e172e80)
```

若要切换回稳定发布通道，请运行以下命令：

```
uv tool uninstall griptape-nodes
uv tool install griptape-nodes
```
