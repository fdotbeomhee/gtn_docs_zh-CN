# 离线与代理安装 (Offline and Proxy Installs) {: #offline-and-proxy-installs }

本页面介绍如何在仅通过 HTTP(S) 代理访问互联网、使用自签发证书颁发机构 (CA) 检查 TLS，或完全无法访问互联网的网络环境中运行 Griptape Nodes。

Griptape Nodes 自身没有独立的代理设置。它通过内部工具已支持读取的标准环境变量在代理后面工作：包括 Python 的 HTTP 客户端、`uv`（用于安装 Python 包）、`git`（用于下载节点库）以及 Hugging Face 客户端（用于下载模型）。系统不支持完全断开连接的脱机模式：登录或激活许可证始终需要直接或通过 [Admin Server](enterprise/admin_server.md) 连接到 Griptape Cloud。

## 需要访问网络的组件 (What needs the network) {: #what-needs-the-network }

| 项目                                                 | 访问目标                                                   | 触发时机                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| 登录、许可证激活、Griptape Cloud 存储                | `cloud.griptape.ai` 或您的 Admin Server                    | 启动时，以及之后定期连接                                               |
| 引擎事件                                             | `api.nodes.griptape.ai` (WebSocket)                        | 引擎运行期间                                                           |
| 节点库                                               | GitHub 或节点库的 Git URL 指向的地址                       | 首次运行时（标准节点库），以及安装或更新节点库时                       |
| 节点库 Python 依赖项                                 | PyPI 或节点库自身的包索引                                  | 注册节点库时                                                           |
| 节点库环境的 Python 解释器                           | GitHub（由 `uv` 下载的 python-build-standalone）           | 首次创建节点库环境且未找到匹配的 Python 时                             |
| 模型                                                 | Hugging Face                                               | 下载模型时                                                             |
| 桌面端应用更新                                       | Griptape 的更新源                                          | 除非[通过策略禁用](enterprise/disabling_app_updates.md)                |
| 手动安装引擎 (`install.sh` / `install.ps1`)          | `astral.sh`（用于 `uv`）、PyPI 和 GitHub（用于 Python 3.12）| 仅限安装时                                                             |

桌面端应用内置了 Python、引擎、编辑器和 `git`。它不包含节点库、节点库依赖项或模型。

## 在代理后面运行 (Running behind a proxy) {: #running-behind-a-proxy }

在启动 Griptape Nodes 的环境中设置标准代理变量：

```shell
HTTPS_PROXY=http://proxy.example.com:8080
HTTP_PROXY=http://proxy.example.com:8080
NO_PROXY=localhost,127.0.0.1
```

请将 `localhost` 和 `127.0.0.1` 保留在 `NO_PROXY` 中。引擎需要连接它在本地机器上运行的服务器（例如向聊天智能体提供工具的服务器），而代理服务器无法访问这些本地地址。

桌面端应用会将其自身的环境变量传递给引擎，但它不会读取您 shell 配置文件中的变量。请在应用进程可继承的位置进行设置：在 Windows 上设为用户或系统环境变量，在 macOS 上使用 `launchctl setenv`（设置后重启应用），或在 Linux 上设为桌面会话的环境变量。

自 Desktop 0.32.0 起，除非通过 Admin Server 路由流量，否则应用也会通过 `HTTPS_PROXY` 发送其自身的登录和 API 请求，以替代操作系统的代理设置（包括任何 PAC 文件）。此前由操作系统设置直接访问的主机（例如内部网络中的 [Admin Server](enterprise/admin_server.md)）必须添加到 `NO_PROXY` 中，否则请求会发送到代理服务器并可能被拒绝（通常返回 `403`）。您可以直接列出主机名（`admin-server.example.com`）或其域名（`.example.com`，涵盖该域名下的所有主机）。

`git` 也会读取相同的环境变量。如果要为它单独指定代理，请使用 `git config --global http.proxy http://proxy.example.com:8080`。

## TLS 检查与企业证书 (TLS inspection and corporate certificates) {: #tls-inspection-and-corporate-certificates }

如果您的代理使用组织内部的证书颁发机构 (CA) 对 HTTPS 流量重新签名，则每个工具都必须信任该 CA：

- **`uv`（节点库依赖项）。** 桌面端应用已配置 `uv` 使用操作系统的证书存储，因此操作系统信任的 CA 可直接生效。如果是手动安装引擎，请自行设置 `UV_SYSTEM_CERTS=1`。
- **`git`（节点库下载）。** 在 macOS 和 Windows 上，`git` 使用操作系统的证书存储。在 Linux 上，桌面端应用内置的 `git` 使用其自带的 CA 证书包；请将 `GIT_SSL_CAINFO` 指向包含您企业 CA 的 PEM 文件。
- **引擎自身的 HTTPS 和 WebSocket 连接**会根据操作系统的证书存储进行验证。请将您的 CA 安装到操作系统的证书存储中。

提及 `UnknownIssuer` 或 `CERTIFICATE_VERIFY_FAILED` 的证书错误通常意味着缺少上述某项配置。

## 使用内部包索引 (Using an internal package index) {: #using-an-internal-package-index }

节点库依赖项通过 `uv` 安装，`uv` 会读取其专属的环境变量。如果要从内部 PyPI 镜像而非官方 PyPI 进行安装，请设置：

```shell
UV_DEFAULT_INDEX=https://pypi.internal.example.com/simple
```

如果要让 `uv` 从内部 python-build-standalone 镜像获取 Python 解释器，请设置 `UV_PYTHON_INSTALL_MIRROR`。完整列表请参阅 [uv 环境变量参考文档](https://docs.astral.sh/uv/reference/environment/)。

节点库还可以在其清单文件（`pip_install_flags`）中声明自己的包索引；该项由节点库作者设置。

## 无互联网访问环境 (Without internet access) {: #without-internet-access }

工作流在运行时所需的一切都可以部署在本地，但必须先通过可联网的机器将这些内容准备好并放置到位：

- **节点库。** 将各个节点库克隆到本地机器（或内部 Git 服务器）并从磁盘注册：在 **Settings → Libraries** 中，**Libraries To Register** 下方的 **Add Library** 按钮支持导入已有的 `griptape_nodes_library.json` 文件。**Libraries** 面板中的 **Add Library** 也支持使用内部 Git URL。
- **由您自有工具提供的节点库。** 如果您的工作室通过包管理器、容器镜像或启动器自行安装节点库及其依赖包，请设置 `library.provisioned_by = "environment"`。此时引擎仅加载 `GTN_LIBRARY_PATHS` 中列出的节点库，绝不会下载、更新或安装节点库，也不会为其构建 Python 环境。请参阅[在托管环境中运行](guides/managed_environment.md)。
- **节点库依赖项。** 将 `uv` 指向内部索引（见上文），或在联网状态下预先安装一次各节点库的依赖项。之后设置 `UV_OFFLINE=1` 以阻止 `uv` 尝试连接网络；这样当安装过程需要本地缺失的包时，会立即失败而不是一直卡住。
- **模型。** 在联网状态下下载模型，或将 Hugging Face 缓存复制到目标机器上。设置 `HF_HUB_OFFLINE=1` 以阻止 Hugging Face 客户端连接 Hub，或设置 `HF_ENDPOINT` 以使用内部镜像。
- **桌面端应用更新。** 使用[策略文件](enterprise/disabling_app_updates.md)关闭自动更新，并自行分发新版本。

`library.dependency_install_behavior = "never"` 并不会使节点库注册变为离线模式。它只是阻止引擎下载某个节点库所依赖的其他节点库；Python 依赖项仍会通过 `uv` 安装。真正停止所有节点库下载和安装的设置是 `library.provisioned_by = "environment"`。

许可证激活仍然需要连接 Griptape Cloud。在没有直接互联网访问权限的网络中，请将 [Admin Server](enterprise/admin_server.md) 作为唯一可访问外网的主机运行，并参阅[系统架构](architecture.md)以了解跨越网络边界的具体数据内容。
