# 本地部署快速入门 (On-Premises Quick Start) {: #on-premises-quick-start }

这是从零搭建一套可用本地部署（On-premises）环境的最短路径：在您的内网中部署一台[管理服务器 (Admin Server)](admin_server.md)，从[管理看板 (Admin Dashboard)](admin_dashboard.md) 签发授权席位，并让桌面应用程序仅通过该服务器访问 Griptape Cloud。各个实例指向 Admin Server 而非 `cloud.griptape.ai`，因此您只需管理一条出站规则，并在单一位置集中审计出站流量。

如果您的实例已经可以直接访问 `cloud.griptape.ai`，且这在您的环境中是可以接受的，则无需执行以下任何步骤。

步骤 1 至 4 由管理员一次性完成。步骤 5 至 7 是面向每位用户的分发流程。

## 开始之前 {: #before-you-start }

您需要准备：

- **Admin Server 二进制程序。** 面向企业客户提供——请[联系 Foundry](https://www.foundry.com/products/griptape/request-demo) 获取。
- **拥有目标部署组织的 Griptape Cloud 账号。** Admin Dashboard 仅对组织所有者显示。
- **内网中的一台主机**，允许向 `cloud.griptape.ai` 发起出站 HTTPS 连接，且您的工作站可以通过其监听端口（默认为 `8080`）访问该主机。其他任何 Griptape Nodes 实例均无需互联网访问权限。
- **一台联网的管理机器。** Admin Dashboard 直接与 Griptape Cloud 通信，因此无法在完全封闭隔离的内网机器上使用——详见步骤 1。

## 1. 创建 Griptape Cloud API 密钥 {: #1-create-a-griptape-cloud-api-key }

Admin Server 需要一个 **Griptape Cloud API 密钥**才能启动。它与您在步骤 5 中签发给用户的**许可证密钥 (license keys)** 不同：API 密钥用于向 Griptape Cloud 验证 Admin Server 自身的身份，只需创建一次，且归属于您而非某个席位。

该密钥来自 **Admin Dashboard**，因此此时尚无需安装任何软件——从任意联网浏览器登录 [nodes.griptape.ai](https://nodes.griptape.ai) 的 Web 编辑器即可。如果您已经在运行桌面应用程序，操作方式完全相同；两者使用相同的界面。

1. 通过 **Login or Sign-Up** 登录。您必须是目标部署组织的所有者。
1. 打开 **Admin Dashboard**：
    - **Web 编辑器** — 左下角的用户菜单。看板会替换编辑器视图；点击 **Back to Editor** 可返回。
    - **桌面应用程序** — 右上角的个人资料菜单。看板会在独立窗口中打开。
1. 看板默认打开 **License Keys** 页面。此时尚无需发放席位，请忽略许可证表格并点击统计栏中的 **API Keys** 磁贴。
1. 创建一个密钥。密钥值**仅显示一次**——请立即复制。

![License Keys 页面统计栏中高亮显示 API Keys 磁贴](../assets/img/enterprise/on_premises_quick_start-api_keys_tile.png)

该密钥不会用于请求转发路径。它仅用于确认运维人员拥有 Griptape 组织——用户应用程序仍然发送各自的 `Authorization` 请求头，Admin Server 会将其原样转发。

## 2. 安装 Admin Server {: #2-install-the-admin-server }

在选定的主机上解压归档包。其中包含：

- `server` — 二进制可执行文件
- `config.example.yaml` — 可供复制、编辑和使用的配置模板
- `README` 和 `LICENSE`

## 3. 配置 Admin Server {: #3-configure-the-admin-server }

唯一必须设置的是 API 密钥环境变量：

```bash
export GT_CLOUD_API_KEY="gt-..."
```

服务器会在启动时校验该密钥，若未设置则无法启动。配置文件只记录用于读取密钥的环境变量名称；密钥本身绝不会写入文件中。

配置文件是**可选的**。不带配置文件直接运行 `./server` 即可正常启动——缺少 `config.yaml` 不会报错，服务器会自动回退使用内置默认值外加任何环境变量覆盖项。如果默认设置符合您的需求，可直接跳至步骤 4 启动服务。

!!! note "信任默认值之前请先检查版本"

    请运行 `./server -version`。只有在 Admin Server 0.3.0 及更高版本中，不配置直接采用默认值才是安全的。早期版本默认将 `read_timeout` 和 `write_timeout` 设为 `30s`，这会导致流式回复在中途被截断——关于应如何修改设置，请参阅[管理服务器：配置说明](admin_server.md#configuration)。

若需修改某项配置，请复制随附的模板，而不必从头编写：

```bash
cp config.example.yaml config.yaml
```

配置按以下顺序解析：内置默认值，然后是配置文件，最后是环境变量。环境变量始终优先。

该文件包含四个配置块——`server`、`upstream`、`logging` 和 `forwarding`（在 0.4.0+ 中还支持 `tunnel`）。关于逐项说明、默认值以及对应的环境变量，请参阅[管理服务器：配置说明](admin_server.md#configuration)。

## 4. 启动并验证 {: #4-start-and-verify }

```bash
./server                      # defaults plus environment overrides
./server -config config.yaml  # if you created a config file
```

服务器将日志输出到 stdout 和 stderr。它不会直接写入日志文件——如果您需要日志文件，请重定向输出流，或交由服务管理器收集。

检查服务是否正常运行：

```bash
curl http://<admin-server-address>:8080/health
# {"status":"ok"}
```

如果 API 密钥缺失或无效，或者无法连接到上游，服务器会记录原因并直接退出而不提供服务。配置问题会在启动时立即暴露。

## 5. 签发许可证密钥 {: #5-issue-license-keys }

回到 **Admin Dashboard**，前往 **License Keys → + Create License Key**：

- **License Name(s)** — 每个席位一个名称。输入多个名称可一步批量创建。
- **License Type** — 在编辑器中操作的真人用户选择 `Interactive`，自动化用途选择 `Headless`。创建后**不可更改**。
- **Expiration Date** — 必填，介于即日起 1 至 730 天之间。
- **Access Groups** — 立即将密钥添加到相应的访问组中。

每个令牌**仅显示一次**。请将其复制并交付给用户。如果令牌遗失，请对该许可证使用 **Reissue** 生成新令牌。

如果您打算限制席位可执行的操作——例如允许使用哪些节点库、节点、项目和模型——请先在侧边栏同名部分中构建您的**权限模板 (permission templates)** 和**访问组 (access groups)**。这两者都可以在创建密钥时直接分配，比事后补配更省力。Griptape 也随附了可直接附加使用的只读托管模板。请参阅[管理看板：权限编辑器](admin_dashboard.md#permission-editor)。

## 6. 将 Griptape Nodes 分发到各工作站 {: #6-roll-out-griptape-nodes-to-workstations }

在每台用户机器上安装**桌面应用程序**——请参阅[安装指南](../installation.md)。

此处必须使用桌面应用，而非可选项。Web 编辑器由云端托管，并通过云端中继连接其引擎，不属于本地部署路径；本地部署运行的是通过直接 WebSocket 连接本地引擎的桌面应用程序。Web 编辑器适合作为管理员签发密钥的管理工具，但在本部署架构中不是供艺术家使用的编辑器。

这些工作站机器**不需要**互联网访问权限。它们只需能够访问 Admin Server 即可。

向每位用户发送两项信息：

1. 他们的许可证令牌。
1. Admin Server 地址，例如 `http://admin.internal.example.com:8080`。

## 7. 在每台工作站上激活 {: #7-activate-on-each-workstation }

1. 启动桌面应用程序。
1. 在登录界面上，点击 **Activate with a License**，而不是常规登录。
1. 将令牌粘贴到 **License Key** 中。
1. 在 **Griptape Server Endpoint** 中，将 `https://cloud.griptape.ai` 替换为您的 Admin Server 地址。正是这一步使部署成为本地私有化部署。
1. 点击 **Activate License**。

端点地址和许可证都会被记住。后续登录时，用户只需从 **Saved licenses** 中选择自己的密钥即可。关于此流程的界面截图，请参阅[使用管理服务器 (Using the Admin Server)](using_the_admin_server.md)。

通过许可证激活的用户仅能获得编辑器。Admin Dashboard 绝不会对他们显示，因为许可证激活创建的会话背后没有云端账号。

## 故障排查 {: #troubleshooting }

**找不到 Admin Dashboard 菜单项。** 您使用的是许可证密钥而非云端账号登录，或者当前活动组织并非您所拥有。请通过 **Login or Sign-Up** 登录并检查组织切换器。

其他所有问题——`502` 响应、`403 {"error":"path not permitted"}`、启动失败、上传失败以及激活问题——均记录在以下文档中：

- [管理服务器：故障排查](admin_server.md#troubleshooting)：运维人员侧
- [使用管理服务器：故障排查](using_the_admin_server.md#troubleshooting)：用户激活侧

## 相关文档 {: #related }

- [安装指南 (Installation)](../installation.md)：安装 Griptape Nodes
- [管理服务器 (Admin Server)](admin_server.md)：配置、环境变量和故障排查
- [管理看板 (Admin Dashboard)](admin_dashboard.md)：许可证密钥、访问组和权限模板
- [使用管理服务器 (Using the Admin Server)](using_the_admin_server.md)：终端用户激活流程
- [系统架构：本地部署配置](../architecture.md#on-premises-configuration)：Admin Server 在架构中的位置
