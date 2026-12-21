# 使用管理服务器 (Using the Admin Server) {: #using-the-admin-server }

当您的[管理服务器 (Admin Server)](admin_server.md) 启动并运行后，用户在 Griptape Nodes 桌面应用程序中通过许可证激活（而非登录 Griptape Cloud）来连接到该服务器。本页面从用户的角度逐步介绍这一激活流程。

## 开始之前 {: #before-you-start }

每位用户需要：

- 已安装 **Griptape Nodes 桌面应用程序**。
- **许可证密钥 (License key)。** 密钥签发给您的组织；用户应向其组织管理员申请。
- **Admin Server 地址。** 您的 Admin Server 在内网中的可访问 URL，例如 `http://admin.internal.example.com:8080`。您的 Admin Server 运维人员可提供此地址。

## 使用许可证激活 {: #activate-with-a-license }

### 1. 打开许可证表单 {: #1-open-the-license-form }

启动桌面应用程序。在登录界面上，不要使用 Griptape Cloud 登录，而是点击 **Activate with a License**。

![Login or Sign-Up 按钮下方带有 Activate with a License 按钮的登录界面](../assets/img/enterprise/admin_server-login.png)

### 2. 粘贴许可证密钥 {: #2-paste-your-license-key }

在 **License Key** 字段中，粘贴您从组织管理员处收到的许可证密钥。

![包含 License Key 字段和 Griptape Server Endpoint 字段的许可证激活表单](../assets/img/enterprise/admin_server-license_form.png)

### 3. 指向 Admin Server {: #3-point-at-the-admin-server }

在 **Griptape Server Endpoint** 字段中，将默认的 Griptape Cloud 地址（`https://cloud.griptape.ai`）替换为您的 Admin Server 地址：

```text
http://admin.internal.example.com:8080
```

这会将应用程序的 Griptape Cloud API 请求通过 Admin Server 进行路由。仅靠该端点不会路由下载或预览流量。请参阅[通过 Admin Server 路由 HTTPS 流量](#route-https-traffic-through-the-admin-server)以启用桌面端 HTTPS 路由。

![已粘贴许可证密钥且服务器端点指向内网 Admin Server 的许可证表单](../assets/img/enterprise/admin_server-license_filled.png)

### 4. 激活 {: #4-activate }

点击 **Activate License**。应用程序会校验许可证并正常启动引擎，带您进入编辑器界面。许可证验证、会话以及允许的 Cloud API 请求都将使用已配置的 Admin Server 端点。

## 通过 Admin Server 路由 HTTPS 流量 {: #route-https-traffic-through-the-admin-server }

**Route HTTPS traffic through this server** 会将 HTTPS 下载和预览流量通过 Admin Server 进行路由。请向您的运维人员确认服务器运行的是 Admin Server 0.4.0 或更高版本，并且已在 [`tunnel.allowed_hosts`](admin_server.md#tunnel) 中配置了所需的目标主机。

端点和复选框仅在许可证处于活动状态时显示。路由功能默认关闭，且要求使用除 `https://cloud.griptape.ai` 以外的 Admin Server 端点。

1. 打开右上角的账号或许可证菜单，然后选择 **App Settings**。
1. 在 **License** 部分中，检查 **Griptape Server Endpoint**。如果更改了该值，请点击 **Save**。
1. 启用 **Route HTTPS traffic through this server**。
1. 重启正在运行的引擎。

## 复用已保存的许可证 {: #reusing-a-saved-license }

您之前激活过的许可证会被系统记住。如果您退出登录（或许可证被停用），点击 **Activate with a License** 后登录界面会显示 **Saved licenses** 部分。点击已保存许可证旁边的 **Use** 即可重新激活，无需再次粘贴密钥。已配置的服务器端点也会被记住，因此您只需输入一次 Admin Server 地址。

## 故障排查 {: #troubleshooting }

- **激活立即失败。** 请检查许可证密钥是否粘贴完整且尚未过期。如果密钥无误，请确认 **Griptape Server Endpoint** 是否正确，以及本机是否能够访问该地址——可尝试在浏览器中打开 `http://<admin-server-address>/health`；健康的服务器会返回 `{"status":"ok"}`。
- **之前可以激活但现在失败。** 许可证可能已过期。请向您的组织管理员申请新的许可证。
- **激活后某些功能返回错误。** 如果 Admin Server 配置了[转发规则 (forwarding rules)](admin_server.md#forwarding)，不被允许的路径会以 `403 {"error":"path not permitted"}` 被拒绝。请咨询您的 Admin Server 运维人员，确认该功能所需的路由是否允许出站。
- **激活成功，但下载或预览失败。** 请检查是否已启用 **Route HTTPS traffic through this server** 并重启引擎。请让您的运维人员确认使用的是 Admin Server 0.4.0 或更高版本，且已配置允许的隧道目标主机。请参阅[通过 Admin Server 路由 HTTPS 流量](#route-https-traffic-through-the-admin-server)。
- **下载报错 `tunnel host not permitted` 或 `tunnel host unreachable`。** 请将错误信息及显示的目标主机名提供给您的运维人员。这些错误表示隧道目标被阻断或 Admin Server 连接失败，而非许可证问题。请参阅 [Admin Server 故障排查](admin_server.md#troubleshooting)。
- **所有操作都返回错误。** 如果每个请求都失败，可能是 Admin Server 自身无法连接到 Griptape Cloud。这是运维人员侧的问题——请参阅 [Admin Server 故障排查部分](admin_server.md#troubleshooting)。
