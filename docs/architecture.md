# 系统架构 (Architecture) {: #architecture }

Griptape Nodes 由两个程序组成：用于构建工作流的**编辑器 (Editor)**，以及在您控制的机器上执行工作流的**应用程序 (Application)**。应用程序负责执行具体工作、保存数据，并仅在少数自身无法独立完成的任务上调用 Griptape Cloud。

无论采用哪种部署方式，这一基本形态都保持不变。唯一改变的是从您的机器到 Griptape Cloud 的网络路径：

- **[SaaS 配置](#saas-configuration)**为默认模式。您的机器直接连接 Griptape Cloud。
- **[本地部署配置 (On-premises configuration)](#on-premises-configuration)** 使您的机器隔离于公共互联网之外。它们仅通过您自行运行的单台[管理服务器 (Admin Server)](enterprise/admin_server.md) 访问 Griptape Cloud。

两种配置运行完全相同的软件。在两者之间切换只是改变路由路径，而非改变产品本身。

## 核心组件 {: #the-pieces }

| 组件                       | 说明                                                                                                                                                                                                                       | 运行位置                                           |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **编辑器 (Editor)**        | 构建工作流的可视化画布。                                                                                                                                                                                                   | 在您的浏览器中，或捆绑在 Griptape Nodes Desktop 内。 |
| **应用程序 (Application)** | 运行工作流的程序，以 [`griptape-nodes`](https://pypi.org/project/griptape-nodes/) 形式分发。它负责执行节点图、管理您的工作区，并强制执行您的许可证所授予的权限。                                                           | 在您的机器上。                                     |
| **引擎 (Engine)**          | 开源工作流运行时，以 [`griptape-nodes-engine`](https://pypi.org/project/griptape-nodes-engine/) 形式分发，源码托管于 [griptape-nodes-engine](https://github.com/griptape-ai/griptape-nodes-engine)。负责加载节点库并执行节点图。 | 在应用程序内部。                                   |

引擎是工作流实际执行的地方，并且完全开源，因此任何关于工作流如何运行或在何处写入文件的细节都可以进行代码审计。它不是一个独立的部署目标：编辑器连接到应用程序，绝不会直接连接到引擎。

[Griptape Nodes Desktop](installation.md#griptape-nodes-desktop-recommended) 捆绑了编辑器，并随附带有锁定版本 Python 解释器的应用程序，因此无需单独安装任何组件。

## 数据存储在哪里 {: #where-your-data-lives }

您创建的几乎所有内容都会写入您的**工作区 (workspace)**：这是应用程序进行读写操作的单一根目录，所有相对路径均相对于该目录解析。其位置由您自行选择。默认情况下它是位于应用程序旁边的文件夹，但您可以将其指向机器能够访问的任何位置，包括 NAS 挂载或 LucidLink 等网络附加存储——这也是将项目数据保存在共享基础设施上的工作室常用的部署方式。请参阅[工作区 (Workspace)](guides/projects/workspace.md)。

因此，当您关心数据去向时，只需查看工作区即可。应用程序会将数据写入您配置的路径，默认情况下下表中的任何内容都不会发送到 Griptape Cloud。

| 内容                           | 存储位置                                                                     | 是否发送到 Griptape Cloud？                  |
| ------------------------------ | ---------------------------------------------------------------------------- | -------------------------------------------- |
| 工作流和项目文件               | 您的工作区                                                                   | 否                                           |
| 生成的资产：图像、视频、音频   | 您的工作区                                                                   | 否，除非您将存储后端切换为 Griptape Cloud    |
| 密钥 (Secrets) 和 API 密钥     | 环境变量，其次是工作区中的 `.env` 文件，然后是用户配置目录中的 `.env` 文件   | 否                                           |
| 会话历史记录                   | 您的工作区                                                                   | 否                                           |
| 节点库                         | 安装在运行应用程序的机器上，每个节点库位于各自独立的虚拟环境中               | 否                                           |

有两项设置可以改变这一行为，它们默认均处于关闭状态，且记录在[配置指南 (Configuration)](guides/configuration.md) 中：

- **存储后端 (Storage backend)。** 默认为 `local`，即将资产写入您的工作区。将其设置为 `gtc` 后，生成的资产将改为保存到 Griptape Cloud 存储桶（bucket）中。
- **同步工作流 (Synced workflows)。** 选择启用后，可通过 Griptape Cloud 存储桶同步工作流，以便在多台机器之间共享。

除此之外，数据只有在工作流主动发送时才会离开工作区：调用模型供应商的节点会将该节点的输入发送给对应的供应商。这正是下一节的内容。

## 哪些内容会与 Griptape Cloud 通信 {: #what-talks-to-griptape-cloud }

应用程序仅在少数功能上依赖 Griptape Cloud。以下是完整列表：

| 功能                       | 是否必需？                             | 跨越边界的数据内容                                                           |
| -------------------------- | -------------------------------------- | ---------------------------------------------------------------------------- |
| **许可证与会话**           | **是。** 没有它应用程序将无法运行。    | 您的许可证，以及会话分配、续期和释放调用。不包含任何工作流内容。             |
| **权限权益 (Entitlements)**| 是，随会话一起解析                     | 您的许可证所授予的权限，返回给应用程序并由其在本地强制执行                   |
| **模型代理 (Model proxy)** | 否                                     | 指向该代理的节点的提示词和输入，将被转发给模型供应商                         |
| **存储桶与资产**           | 否，需主动启用                         | 您选择同步的资产和工作流                                                     |
| **Nodes API WebSocket**    | 否                                     | 当编辑器和应用程序不在同一台机器上时，传输两者之间的事件                     |
| **管理看板 (Admin Dashboard)** | 否，仅限管理员                     | 通过浏览器进行许可证和权限管理。请参阅[管理看板 (Admin Dashboard)](enterprise/admin_dashboard.md)。 |

**许可证验证是唯一的硬性依赖。** 许可证是允许应用程序运行的凭证：应用程序校验许可证、请求 Griptape Cloud 分配会话、接收附加在许可证上的权限，并在运行期间于本地强制执行这些权限。工作流内容绝不会参与该交互过程。关于激活流程，请参阅[使用管理服务器 (Using the Admin Server)](enterprise/using_the_admin_server.md)。

模型调用完全不必经过 Griptape Cloud。您可以使用自己的 API 密钥将节点指向第三方供应商，或者指向在 Ollama 或 LM Studio 下本地运行的模型，后一种情况下提示词绝不会离开本机。请参阅 [AI 供应商 (AI Providers)](guides/agent/providers/index.md)。

### 编辑器如何连接到应用程序 {: #how-the-editor-reaches-the-application }

编辑器和应用程序是独立的程序，因此它们之间的事件传递需要传输通道：

- **直接 WebSocket (Direct WebSocket)。** 应用程序在本地监听，编辑器直接连接到它。事件绝不会离开本机。当您使用许可证激活时，Griptape Nodes Desktop 使用的就是这种方式。
- **Nodes API WebSocket。** 编辑器和应用程序各自向 Griptape Cloud 发起出站连接，由云端在两者之间中继事件。这使得浏览器中的编辑器能够驱动另一台机器上的应用程序。

流水线脚本和 DCC 面板等其他程序也可以通过相同的方式以及本地 HTTP 端点连接到应用程序。请参阅[传输通道 (Transports)](guides/transports.md)。

这一区别对于隐私保护至关重要，因为编辑器流量携带着工作流内容：节点图、参数值以及生成资产的预览。在直接 WebSocket 模式下，这些内容完全不会暴露到网络中。无论采用哪种方式，您的工作区都保留在运行工作流的机器上。下方的 [SaaS 配置](#saas-configuration)部分绘制了这两种部署结构。

## SaaS 配置 {: #saas-configuration }

默认配置。您的机器直接连接 Griptape Cloud，因此无需在您这一侧部署任何服务。此配置有两种变体，仅在编辑器连接应用程序的方式上有所不同。

在本页面的全部三张架构图中，实线代表必需连接，虚线代表可选连接，双向箭头表示数据沿同一路径返回。Griptape Nodes 运行唯一不可或缺的流量是许可证验证。

### 编辑器和引擎在同一台机器上 {: #editor-and-engine-on-the-same-machine }

使用 Griptape Nodes Desktop 时的标准结构。编辑器直接连接到托管引擎的应用程序，因此没有任何工作流内容会接触网络。

```mermaid
flowchart TB
    subgraph machine["您的机器 (Your machine)"]
        direction TB
        editor["编辑器 (Editor)"]
        app["Griptape Nodes 应用程序<br/>引擎 + 策略强制执行"]
        workspace[("工作区 (Workspace)<br/>工作流、资产、密钥")]
        local["本地模型<br/>Ollama, LM Studio"]
        editor <-->|"直接 WebSocket"| app
        app <--> workspace
        app <-.-> local
    end

    subgraph cloud["Griptape Cloud"]
        direction TB
        control["许可证与会话<br/>权限权益 (Entitlements)"]
        modelproxy["模型代理 (Model proxy)"]
        buckets["存储桶与资产"]
    end

    providers["第三方模型供应商"]

    app <==>|"发送许可证 + 会话<br/>返回权限权益"| control
    app <-.->|"发送提示词<br/>返回生成结果"| modelproxy
    app <-.->|"可选同步"| buckets
    modelproxy <--> providers
    app <-.->|"您自己的 API 密钥"| providers
```

### 编辑器和引擎在不同的机器上 {: #editor-and-engine-on-different-machines }

当您希望在比手头终端配置更高的机器上运行引擎，或者在笔记本电脑的浏览器中使用编辑器时，可采用此结构。编辑器和应用程序各自向 Nodes API WebSocket 建立一条**出站 (outbound)** 连接，由其在两者之间中继事件。

```mermaid
flowchart TB
    subgraph remote["任何其他机器"]
        editor["编辑器 (Editor)<br/>在浏览器中"]
    end

    subgraph machine["您的机器"]
        direction TB
        app["Griptape Nodes 应用程序<br/>引擎 + 策略强制执行"]
        workspace[("工作区 (Workspace)<br/>工作流、资产、密钥")]
        local["本地模型<br/>Ollama, LM Studio"]
        app <--> workspace
        app <-.-> local
    end

    subgraph cloud["Griptape Cloud"]
        direction TB
        wsapi["Nodes API<br/>WebSocket"]
        control["许可证、<br/>会话、<br/>权限权益"]
        modelproxy["模型<br/>代理"]
        buckets["存储桶<br/>与资产"]
    end

    providers["第三方模型供应商"]

    editor <-.->|"出站"| wsapi
    app <-.->|"出站"| wsapi
    app <==>|"发送许可证<br/>返回权限权益"| control
    app <-.->|"模型调用"| modelproxy
    app <-.->|"可选同步"| buckets
    modelproxy <--> providers
    app <-.->|"您自己的 API 密钥"| providers
```

由于两端都是主动向外发起连接，因此这种结构无需开放任何入站端口，两台机器也无需知道对方的地址。代价是编辑器流量现在会穿过互联网：节点图、参数值和资产预览会经过 Griptape Cloud。您的工作区不会移动，工作流仍然在托管引擎的机器上运行。

**这两种变体均不适用于本地私有化部署。** Nodes API WebSocket 是一项 Griptape Cloud 服务，因此本地部署使用直接连接，从而将工作流事件保留在您的内网中。

## 本地部署配置 (On-premises configuration) {: #on-premises-configuration }

您的机器没有通往公共互联网的路由。它们通过您在内网中运行的[管理服务器 (Admin Server)](enterprise/admin_server.md) 连接 Griptape Cloud，因此您只需在防火墙中放行一台主机，而不必为每台机器单独放行。

```mermaid
flowchart TB
    subgraph network["您的内网 (Your network)"]
        direction TB
        editor["编辑器 (Editor)<br/>捆绑于 Desktop 内"]
        app["Griptape Nodes 应用程序<br/>引擎 + 策略强制执行"]
        workspace[("工作区 (Workspace)<br/>工作流、资产、密钥")]
        local["本地模型<br/>Ollama, LM Studio"]
        admin["Admin Server<br/>单一出站节点<br/>可选路径过滤"]
        editor <-->|"直接 WebSocket<br/>绝不离开您的内网"| app
        app <--> workspace
        app <-.-> local
        app <-->|"HTTPS，内网通信"| admin
        %% Invisible link: keeps the Admin Server on its own rank below the
        %% local models, so the egress edge does not pass behind them.
        local ~~~ admin
    end

    subgraph cloud["Griptape Cloud"]
        direction TB
        control["许可证与会话<br/>权限权益 (Entitlements)"]
        modelproxy["模型代理 (Model proxy)"]
    end

    admin <==>|"HTTPS：唯一离开<br/>您内网的流量"| control
    admin <-.->|"仅在您允许时才放行"| modelproxy
```

该配置具备三个核心特性：

**构建或运行工作流的任何内容都不会越过网络边界。** Griptape Nodes Desktop 捆绑了编辑器，因此无需通过浏览器从互联网拉取前端，并且它通过直接 WebSocket 连接到应用程序。工作流、资产和密钥都保存在本机的工作区中。结合本地模型运行器，工作流从开始到结束可以在没有任何数据包离开内网的情况下完整执行。

**仅有一台主机出站，且允许传输的内容完全由您决定。** 每个应用程序都指向 Admin Server 而非 `cloud.griptape.ai`，让您只需维护一条防火墙规则，并在单一位置集中审计出站流量。Admin Server 还可以限制允许哪些 Cloud 路径通过，从而在允许许可证验证的同时将模型调用留在内网中。请参阅[转发规则 (forwarding rules)](enterprise/admin_server.md#forwarding)。它只负责转发而不做决策：它不校验许可证、不分配会话，也不缓存任何内容，每个应用程序自身的凭证都会原样穿透，交由 Griptape Cloud 接受或拒绝。

**必须出站的路由是一份固定且可审查的清单。** 许可证验证只需要以下路由，不需要任何其他路由。如果您的配置阻断了这些路由，Admin Server 将拒绝启动：

| 路由                   | 必需原因                                           |
| ---------------------- | -------------------------------------------------- |
| `/api/sessions/*`      | 分配并管理允许应用程序运行的会话。                 |
| `/api/session-renew`   | 保持该会话处于活动状态。                           |
| `/api/session-release` | 正常结束会话并释放席位。                           |
| `/api/users`           | 在启动时及每次心跳时识别许可证持有者。             |
| `/api/organizations`   | 在启动时及每次心跳时解析所属组织。                 |

!!! note "为什么保持 Cloud 连接很有价值"

    该连接的作用不仅仅是分配会话。它也是应用程序获取其许可证当前最新内容的通道，因此当管理员修改某个许可证所允许的权限时，正在运行的部署会在下一次会话中立即获得新权限，而无需等待重新签发密钥或重新部署软件。集中管理权限权益并使其立即生效，正是保持该路由畅通的实际收益。

    这也意味着本地部署并不是完全断网模式。本地部署意味着您的机器、工作流和资产留在您的内网中；并不意味着 Griptape Nodes 在没有任何出站路由的情况下运行。会话由 Griptape Cloud 分配，因此 Admin Server 需要能够访问它。如果该路由不可用，Admin Server 会返回错误而不是使用过期的旧授权，应用程序也将无法启动新会话。

## 相关页面 {: #related-pages }

- [安装指南 (Installation)](installation.md)：介绍安装 Desktop 或手动安装应用程序。
- [配置指南 (Configuration)](guides/configuration.md)：介绍工作区、存储后端和静态服务器设置。
- [传输通道 (Transports)](guides/transports.md)：介绍将脚本和其他程序连接到应用程序。
- [资产与输出 (Assets and Outputs)](guides/assets.md)：说明生成文件的保存位置以及编辑器如何预览它们。
- [使用管理服务器 (Using the Admin Server)](enterprise/using_the_admin_server.md)：逐步介绍使用许可证密钥进行激活。
- [管理服务器 (Admin Server)](enterprise/admin_server.md)：介绍部署和配置本地代理服务器。
- [管理看板 (Admin Dashboard)](enterprise/admin_dashboard.md)：介绍签发许可证密钥和构建权限模板。
