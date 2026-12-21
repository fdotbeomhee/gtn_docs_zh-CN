# 禁用应用更新 (Disabling App Updates) {: #disabling-app-updates }

管理员可以通过机器级别的 `policy.json` 文件禁用 Griptape Nodes Desktop 更新。当您的组织统一分发经批准的应用版本、而不是让每个安装实例自行更新时，请使用此功能。

此功能需要 Griptape Nodes Desktop 0.24.0 或更高版本。早期版本会忽略该文件。

## 创建策略文件 {: #create-the-policy-file }

创建包含以下内容的 `policy.json`：

```json
{ "disableUpdates": true }
```

将其放置在目标机器操作系统对应的路径下：

| 平台    | 路径                                                                 |
| ------- | -------------------------------------------------------------------- |
| macOS   | `/Library/Application Support/ai.griptape.nodes.desktop/policy.json` |
| Windows | `%ProgramData%\GriptapeNodes\policy.json`                            |
| Linux   | `/etc/griptape-nodes-desktop/policy.json`                            |

应用程序不会自动创建该目录或文件。请在用户首次启动应用之前，手动或通过系统镜像、设备管理系统创建目录和文件。如果应用已在运行，请先将其退出。

应用在启动时会读取一次该策略。对文件的修改将在应用下次启动时生效。

若仅需在单次运行中禁用更新，请使用 [`GTN_DESKTOP_DISABLE_UPDATES`](../guides/desktop/environment_variables.md)。它无法重新启用已被 `policy.json` 禁用的更新。

## 用户看到的界面 {: #what-users-see }

![App Settings 的 Updates 部分，在已禁用的 Check for Updates 按钮、Update Behavior 菜单和 Release Channel 菜单上方显示“Updates are disabled by your organization”消息](../assets/img/enterprise/disabling_app_updates-updates_disabled.png)

App Settings（应用设置）会显示 **Updates are disabled by your organization**。以下控件将被禁用：

- **Check for Updates**
- **Update Behavior**
- **Release Channel**

**Show release notes after updates** 保持可用，并会在管理员安装新版本后显示发行说明。

如果用户在 macOS 的应用菜单或 Windows 和 Linux 的 **Help** 菜单中选择 **Check for Updates…**，应用会显示 **Updates are managed by your organization**。

在策略启用期间，应用不会运行自动或用户发起的更新检查，也不会向更新源发送任何请求。

## 安装应用更新 {: #install-app-updates }

禁用内置更新程序后，请将经批准的安装程序分发到受管机器。策略文件位于应用安装目录之外，因此在现有版本之上覆盖安装新版本不会移除该策略文件。安装后更新功能仍然保持禁用状态。

用户仍然可以在应用内部安装和更新节点库及模型。每个应用版本继续使用与该版本捆绑的引擎。

## 重新启用应用更新 {: #re-enable-app-updates }

删除 `policy.json` 或将 `disableUpdates` 更改为 `false`，然后重启应用。Updates 部分将恢复使用该机器先前的 **Update Behavior** 和 **Release Channel** 设置。

只有字面量 `true` 才会禁用更新。文件缺失、无效的 JSON 或任何其他值都会将更新保留为用户自主控制状态。非受管机器不需要策略文件。

## 相关文档 {: #related }

- [应用设置：更新 (App Settings: Updates)](../guides/desktop/app_settings.md#updates)：更新行为和发布通道
- [管理服务器 (Admin Server)](admin_server.md)：使受管机器隔离于公共互联网之外
