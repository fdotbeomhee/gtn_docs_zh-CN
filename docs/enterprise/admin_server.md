# 管理服务器 (Admin Server) {: #admin-server }

Admin Server（管理服务器）运行在您的内网中，代表您的 Griptape Nodes 应用程序实例转发 Griptape Cloud 请求。您的实例不再直接指向 `cloud.griptape.ai`，而是指向 Admin Server。当您配置了允许的目标主机和客户端代理设置后，它还可以为存储和模型下载等其他 HTTPS 流量提供隧道转发。结合防火墙控制，您可以让各个应用程序实例完全隔离于公共互联网之外。

## 为什么使用它 {: #why-use-it }

在本地部署（On-premises）Griptape Nodes 的工作室通常不希望每个应用程序实例都自行连接公共互联网。Admin Server 为您提供了一个集中管理该连接的统一节点：

- **锁定实例。** 配置应用程序使用 Admin Server 处理 Cloud 请求和允许的 HTTPS 下载，然后利用防火墙规则阻止直接访问互联网。
- **单一出站节点。** 无需为每个实例开放互联网访问，只需在防火墙中放行 Admin Server 主机，并在该处集中审计出站流量。
- **集中化配置。** 统一选择允许哪些 Cloud 路径和 HTTPS 目标地址通过 Admin Server 离开您的内网。

如果您的应用程序实例已经可以直接访问 `cloud.griptape.ai`，且这符合您的环境安全要求，则无需部署 Admin Server。

关于 Admin Server 所处位置及流经流量的架构图，请参阅[系统架构 (Architecture)](../architecture.md#on-premises-configuration)。

## 获取 Admin Server {: #getting-the-admin-server }

Admin Server 面向企业客户提供。请[联系 Foundry](https://www.foundry.com/products/griptape/request-demo) 获取适用于您部署环境的程序包。

## 功能特性 {: #capabilities }

- **转发 Cloud 请求。** 将应用程序的 Griptape Cloud 请求转发至配置的上游地址（默认为 `https://cloud.griptape.ai`），并原样保留调用方的 `Authorization` 请求头，从而使许可证验证和会话管理通过它继续正常工作。Griptape Cloud 仍然是身份验证和授权的最终权威。
- **启动时校验。** 在启动时对运维人员的 Griptape Cloud API 密钥进行一次校验，使配置错误的部署在启动阶段立即快速失败，而不是在后续运行时才出问题。
- **出站过滤 (Egress filtering)。** 您可以精确选择允许哪些 Cloud 路径离开您的内网（可选，请参阅 [`forwarding`](#forwarding)）。
- **HTTPS 隧道转发。** 将发往允许目标地址的 HTTPS 流量进行隧道转发。
- **健康检查端点。** 本地 `GET /health` 端点返回 `{"status":"ok"}`，供存活（liveness）和就绪（readiness）探针使用。
- **结构化日志。** 每个 Cloud 请求在完成时记录一次（包含请求方法、路径、状态码、延迟、客户端 IP、写入字节数），支持 JSON 或文本格式以便审计。隧道在关闭时会记录其目标地址、字节计数和持续时间。

## 配置说明 {: #configuration }

Admin Server 从 `config.yaml` 文件读取设置。配置按以下顺序解析，排在后面的配置源会覆盖前面的配置源：

1. 内置默认值
1. `config.yaml` 文件（默认路径；启动时可指定其他路径）
1. 环境变量

!!! note "超时默认值与隧道支持"

    此处展示的服务器超时默认值适用于 Admin Server 0.3.0 及更高版本。运行 `./server -version` 可检查您的版本。在早期版本中，`read_timeout` 和 `write_timeout` 默认为 `30s`，这会导致流式回复在中途被截断；具体设置方法请参阅[下方警告](#server)。

    HTTPS 隧道功能需要 Admin Server 0.4.0 或更高版本。

包含默认值的完整 `config.yaml` 如下所示：

```yaml
server:
  host: "0.0.0.0"
  port: 8080
  read_header_timeout: "10s"
  write_stall_timeout: "60s"
  idle_timeout: "120s"
  shutdown_timeout: "10s"

upstream:
  base_url: "https://cloud.griptape.ai"
  timeout: "120s"
  # Name of the environment variable that holds the Griptape Cloud API key.
  # The key value is never stored here — only the variable name.
  api_key_env: "GT_CLOUD_API_KEY"

logging:
  level: "info"   # debug | info | warn | error
  format: "json"  # json | text

forwarding:
  mode: "allow_all"  # allow_all | allow | deny
  rules: []

tunnel:
  allowed_hosts: []  # Empty disables HTTPS tunnels.
  idle_timeout: "5m"
```

### server {: #server }

| 键名                  | 默认值     | 说明                                                                                                                         |
| --------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `host`                | `0.0.0.0`  | 服务器监听的地址。                                                                                                           |
| `port`                | `8080`     | 服务器监听的端口。                                                                                                           |
| `read_header_timeout` | `10s`      | 请求头到达的截止时间（时长字符串，例如 `10s`）。                                                                             |
| `write_stall_timeout` | `60s`      | 单次向客户端写入在连接被断开前允许阻塞的最长时间。每次写入前都会重新计时，因此不会限制整个响应的总耗时。设为 `0` 表示禁用。 |
| `idle_timeout`        | `120s`     | 请求之间保持空闲 keep-alive 连接打开的时间。                                                                                 |
| `shutdown_timeout`    | `10s`      | 优雅停机期间等待进行中的请求和隧道完成的截止时间。                                                                           |
| `read_timeout`        | `0` (关闭) | **已弃用。** 读取*整个*请求的截止时间，因此会限制上传操作允许花费的总时间。请改用 `read_header_timeout`。                    |
| `write_timeout`       | `0` (关闭) | **已弃用。** 写入*整个*响应的截止时间——任何大于 `0` 的值都会在中途截断流式响应。请改用 `write_stall_timeout`。               |

!!! warning "`write_timeout` 会截断流式响应"

    本页面及示例配置的早期版本曾提供 `read_timeout: "30s"` 和 `write_timeout: "30s"`。如果您的 `config.yaml` 包含其中任意一行，**请将其设为 `"0"`**：

    ```yaml
    server:
      read_timeout: "0"
      write_timeout: "0"
    ```

    在所有版本中设为 `"0"` 都是正确的。*删除*这两行仅在默认值已改为 `0` 的 0.3.0 及更高版本中有效——在早期版本中，删除配置行会回退到该版本内置的 `30s` 默认值，导致回复继续被截断。当所有部署都升级到 0.3.0 或更高版本后，您就可以彻底删除这两行。

    `write_timeout` 是从请求到达那一刻起计算的整个响应的截止时间，而不是空闲超时。智能体回复是逐个令牌（token）流式传输的，耗时经常超过 30 秒，因此一旦超过截止时间，服务器就会在回复中途切断连接。在 Griptape Nodes 中，这表现为聊天回复在句子中间突然停止，而在应用程序日志中则显示为：

    ```text
    httpx.RemoteProtocolError: peer closed connection without sending complete message body
    ```

    `write_stall_timeout` 取代了它：它仅限制单次写入操作允许阻塞的时间，因此停滞卡死的客户端仍会被断开，而健康的流式传输则可以根据需要一直运行下去。

    您无需编辑配置文件即可测试此设置——环境变量优先于 `config.yaml`：

    ```bash
    export SERVER_WRITE_TIMEOUT=0
    # then restart the Admin Server
    ```

### upstream {: #upstream }

| 键名          | 默认值                      | 说明                                                                                                                                                                                             |
| ------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `base_url`    | `https://cloud.griptape.ai` | 服务器转发到的 Griptape Cloud 根地址。                                                                                                                                                           |
| `timeout`     | `120s`                      | 等待 Griptape Cloud *开始*响应的最长时间。它绝不会限制整个响应的持续时间，因此流式回复不受影响。**非**流式请求在完整答案准备好之前不会发送任何数据，因此该默认值设得较为宽裕——如果耗时较长的生成任务返回 `502 Bad Gateway`，请调高此值。 |
| `api_key_env` | `GT_CLOUD_API_KEY`          | 保存 Griptape Cloud API 密钥的环境变量**名称**。                                                                                                                                                 |

Admin Server 需要一个 Griptape Cloud API 密钥，并在启动时对其进行校验，以确认运维人员拥有 Griptape 组织。该密钥**不会**用于请求转发路径——您的应用程序仍然发送各自的 `Authorization` 请求头，且该请求头会被原样转发。

密钥值绝不会存储在 `config.yaml` 中。相反，`api_key_env` 用于指定从中读取密钥的环境变量名称（默认为 `GT_CLOUD_API_KEY`），您只需在环境中设置该密钥：

```bash
export GT_CLOUD_API_KEY="gt-..."
```

若要使用其他变量名称，请设置 `api_key_env` 并以该名称导出密钥。

!!! warning "切勿将 API 密钥提交到版本控制"

    请将 API 密钥保存在环境变量中，而不要写入 `config.yaml`。配置文件只记录用于读取密钥的环境变量名称，因此密钥本身绝不需要出现在可能会被提交到版本控制系统的文件中。

### logging {: #logging }

| 键名     | 默认值 | 说明                                                |
| -------- | ------ | --------------------------------------------------- |
| `level`  | `info` | 日志详细级别：`debug`、`info`、`warn` 或 `error`。 |
| `format` | `json` | 日志输出格式：`json` 或 `text`。                    |

Admin Server 将日志写入标准输出（stdout）和标准错误（stderr）——它不会直接写入日志文件。如果您需要日志文件，请在启动时进行重定向（`./server -config config.yaml > admin-server.log 2>&1`），或由容器运行时或服务管理器收集输出流。如果您打算人工阅读日志而不是将其接入日志收集器，请设置 `format: "text"`。

以下日志行在诊断请求和隧道问题时非常有用：

| 日志行                                      | 含义                                                                                                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `starting server`                           | 列出已应用 `config.yaml` 和环境变量覆盖后的服务器及上游超时设置。                                                                                            |
| `response stream aborted before completion` | 响应未能完成传输。包含 `bytes_out`（已发送字节数）和 `request_id`。记录为警告（warn），因为常见原因是用户在回复中途关闭了标签页；另一个原因则是写入截止时间已到。 |
| `panic recovered`                           | Admin Server 内部错误（Bug）。调用方收到了 `500`。建议向官方报告。                                                                                           |
| `tunnels configured`                        | 列出启动时生效的允许目标主机列表及隧道空闲超时设置。                                                                                                         |
| `tunnel closed`                             | HTTPS 隧道已结束。以 `info` 级别记录，包含 `target`、`client_ip`、`bytes_up`、`bytes_down` 和 `duration`。                                                   |
| `tunnel rejected`                           | 隧道无法打开。以 `warn` 级别记录，包含 `reason` 和 `target`。                                                                                                |

### forwarding {: #forwarding }

`forwarding` 配置块控制允许哪些 Cloud 路径通过 Admin Server 出站。这是针对您内网的出站控制，叠加在上游自身的访问控制之上。它仅适用于 Cloud 反向代理请求，不适用于 HTTPS 隧道；隧道的目标地址由 [`tunnel.allowed_hosts`](#tunnel) 控制。

| 键名    | 默认值      | 说明                                                                               |
| ------- | ----------- | ---------------------------------------------------------------------------------- |
| `mode`  | `allow_all` | `allow_all`、`allow` 或 `deny`（见下文）。                                         |
| `rules` | _(空)_      | 要允许或拒绝的路径列表。每条规则为一个绝对路径；末尾带有 `/*` 时表示前缀匹配。     |

三种模式说明：

- **`allow_all`**（默认）— 转发所有路径；忽略 `rules`。
- **`deny`** — 转发**除**匹配路径之外的所有请求。最适合仅需排除少数例外路径的场景。
- **`allow`** — **仅**转发匹配的路径。提供显式、最小化暴露面的锁定姿态。

每条规则都是一个绝对路径。末尾的 `/*` 使其成为前缀匹配（`/api/proxy/*` 匹配 `/api/proxy` 及其下的所有路径）；否则为精确匹配。不被允许的路径会在本地直接返回 `403 {"error":"path not permitted"}`，绝不会到达上游。

例如，若要将 Griptape Cloud 模型代理拦截在内网，同时转发其他所有请求：

```yaml
forwarding:
  mode: "deny"
  rules:
    - "/api/proxy/*"
```

若要实现最严格的管控姿态，请使用 `allow` 模式并仅列出应用程序在运行时必需的 Cloud 路由。其他任何 Cloud 路径均不会被转发。以下是必需路由——如果 `allow` 模式遗漏了其中任何一条，Admin Server 将拒绝启动。每一条都必须写成以 `/*` 结尾的前缀规则；诸如 `"/api/users"` 或 `"/api/users/"` 之类的精确匹配规则不计入有效配置：

```yaml
forwarding:
  mode: "allow"
  rules:
    - "/api/sessions/*"        # session allocation and lifecycle, including /api/sessions/{id}
    - "/api/session-renew/*"   # keep a session alive
    - "/api/session-release/*" # end a session
    - "/api/users/*"           # fetched on startup and on every heartbeat
    - "/api/organizations/*"   # fetched on startup and on every heartbeat
```

这是产品运行不可或缺的最小路由集合。仅针对您希望允许的 Cloud 功能添加额外规则（例如模型代理所需的 `/api/proxy/*`）。

!!! note "这是出站控制，而非身份验证"

    转发规则决定哪些路径可以离开您的内网——它们不是身份验证；Griptape Cloud 仍然是决定谁可以调用什么资源的最终权威。应用程序在运行时所需的核心路由（会话生命周期、用户和组织路由）绝不能被阻断：如果您的配置会阻断这些路由，Admin Server 将拒绝启动并指出存在问题的路由名称。这意味着您可以安全地收紧出站规则，而不会意外破坏产品的基础运行。

### tunnel {: #tunnel }

`tunnel` 配置块控制与 Cloud 请求相同监听地址和端口上的 HTTPS `CONNECT` 请求。空的 `allowed_hosts` 列表会禁用隧道功能。设置仅在启动时读取，因此在更改后请重启 Admin Server。

| 键名            | 默认值 | 说明                                                                                                     |
| --------------- | ------ | -------------------------------------------------------------------------------------------------------- |
| `allowed_hosts` | _(空)_ | 允许的目标主机名列表，每个主机名可附带可选端口。未指定端口的条目仅允许 `443` 端口。                      |
| `idle_timeout`  | `5m`   | 当双方在此时间内均未发送数据时关闭隧道。设为 `0` 表示禁用。隧道的总持续时间没有限制。                    |

请使用主机名，而不要使用 URL 或路径规则。在 `allowed_hosts` 中，请按如下方式编写条目：

| 不要使用                     | 请改用               | 允许的范围                                                                                                |
| ---------------------------- | -------------------- | --------------------------------------------------------------------------------------------------------- |
| `"https://github.com"`       | `"github.com"`       | 仅允许 `github.com:443`。请省略 URL 协议头（scheme）。                                                    |
| `"github.com/downloads/*"`   | `"github.com"`       | 允许 `github.com:443` 上的所有路径，而不仅是 downloads。不支持路径限制。                                  |
| `"https://example.com:8443"` | `"example.com:8443"` | 仅允许 `8443` 端口上的 `example.com`。保留端口号，但省略 URL 协议头。                                     |
| `*.hf.co`（未加引号的 YAML） | `"*.hf.co"`          | 允许 `hf.co` 的任意子域名（包括多层嵌套子域名），但不包括裸域名 `hf.co`。通配符条目在 YAML 中必须加引号。 |

仅支持前导 `*.` 通配符。无效条目会阻止服务器启动。由于 TLS 保持端到端加密，Admin Server 无法限制隧道内的路径或检查其内容。

!!! warning "限制对监听端口的访问"

    请将对 Admin Server 的访问限制在受信任的内网客户端范围内。任何能够访问它的客户端都可以向配置的目标地址打开隧道。

    仅在您信任其 DNS 运营商时才允许通配符域名。Admin Server 会连接到允许的主机名所解析出的任何地址；主机名白名单并不是 IP 地址限制。

## 环境变量覆盖 {: #environment-variable-overrides }

每一项服务器设置都可以通过环境变量进行覆盖，且环境变量的优先级高于 `config.yaml`。

| 变量名                       | 默认值                      | 说明                                                                   |
| ---------------------------- | --------------------------- | ---------------------------------------------------------------------- |
| `GT_CLOUD_API_KEY`           | _(必填)_                    | Griptape Cloud API 密钥（或由 `upstream.api_key_env` 指定的变量）。    |
| `SERVER_HOST`                | `0.0.0.0`                   | 监听地址。                                                             |
| `SERVER_PORT`                | `8080`                      | 监听端口。                                                             |
| `SERVER_READ_HEADER_TIMEOUT` | `10s`                       | 请求头截止时间。                                                       |
| `SERVER_WRITE_STALL_TIMEOUT` | `60s`                       | 客户端停止读取时的单次写入截止时间。                                   |
| `SERVER_IDLE_TIMEOUT`        | `120s`                      | 空闲 keep-alive 连接截止时间。                                         |
| `SERVER_SHUTDOWN_TIMEOUT`    | `10s`                       | 优雅停机截止时间。                                                     |
| `SERVER_READ_TIMEOUT`        | `0` (关闭)                  | **已弃用。** 整个请求的读取截止时间；会限制上传持续时间。              |
| `SERVER_WRITE_TIMEOUT`       | `0` (关闭)                  | **已弃用。** 整个响应的写入截止时间；会截断流式回复。                  |
| `UPSTREAM_BASE_URL`          | `https://cloud.griptape.ai` | 上游 Griptape Cloud 根地址。                                           |
| `UPSTREAM_TIMEOUT`           | `120s`                      | 上游响应头超时时间。                                                   |
| `UPSTREAM_API_KEY_ENV`       | `GT_CLOUD_API_KEY`          | 保存 API 密钥的环境变量名称。                                          |
| `LOG_LEVEL`                  | `info`                      | 日志详细级别。                                                         |
| `LOG_FORMAT`                 | `json`                      | 日志输出格式。                                                         |
| `FORWARDING_MODE`            | `allow_all`                 | `allow_all`、`allow` 或 `deny`。                                       |
| `FORWARDING_RULES`           | _(空)_                      | 以逗号分隔的允许或拒绝路径列表。                                       |
| `TUNNEL_ALLOWED_HOSTS`       | _(空)_                      | 以逗号分隔的允许隧道目标主机列表（可带可选端口）。                     |
| `TUNNEL_IDLE_TIMEOUT`        | `5m`                        | 隧道无活动超时时间；设为 `0` 表示禁用。                                |

时长值必须携带单位——例如 `30s`、`2m`——设为 `0` 表示禁用超时。不带单位的值（如 `SERVER_READ_TIMEOUT=30`）会使 Admin Server 直接拒绝启动，而不是以与您预期不符的超时值静默运行。

## 运行方法 {: #running-it }

1. 在环境中设置 Griptape Cloud API 密钥：

    ```bash
    export GT_CLOUD_API_KEY="gt-..."
    ```

1. 提供 `config.yaml`（请参阅[配置说明](#configuration)）并启动 Admin Server。默认情况下，它监听 `0.0.0.0:8080` 并转发至 `https://cloud.griptape.ai`。

1. 将您的 Griptape Nodes 应用程序实例指向 Admin Server 的地址，而非 `cloud.griptape.ai`。对于其他 HTTPS 流量，请同时遵循[路由其他 HTTPS 流量](#routing-other-https-traffic)。

如果 API 密钥缺失或无效，或者无法连接到上游，Admin Server 会记录原因并直接退出而不提供服务——因此配置问题会在启动阶段立即暴露。

## 路由其他 HTTPS 流量 {: #routing-other-https-traffic }

Admin Server 可以为节点库安装、模型下载、资产传输以及工作流所需的其他服务提供 HTTPS 连接隧道。此功能需要 Admin Server 0.4.0 或更高版本。仅设置 Cloud 端点并不会路由这些流量。

将目标主机添加到服务器的 `config.yaml` 中，然后重启服务器。以下是针对常见 Griptape Nodes 任务的推荐初始配置：

```yaml
tunnel:
  allowed_hosts:
    - "gtcazureservicesaprod.blob.core.windows.net"  # Griptape Cloud asset uploads and downloads
    - "github.com"                                 # GitHub repositories for node libraries
    - "pypi.org"                                   # Python package index for library dependencies
    - "files.pythonhosted.org"                     # Python package files downloaded from PyPI
    - "huggingface.co"                             # Hugging Face model repositories
    - "*.hf.co"                                    # Hugging Face subdomains serving model files
  idle_timeout: "5m"
```

请移除您的部署不需要的目标主机。重定向以及工作流所使用的供应商可能需要额外的主机；请仅添加您打算允许的主机。

### 桌面应用程序 {: #desktop-application }

关于桌面端 HTTPS 路由的前提条件和操作步骤，请参阅[通过 Admin Server 路由 HTTPS 流量](using_the_admin_server.md#route-https-traffic-through-the-admin-server)。

### 独立引擎 (Standalone engine) {: #standalone-engine }

对于在桌面应用之外启动的引擎，请在其**启动环境**中设置以下变量，并将 `admin-server` 替换为您实际的 Admin Server 主机名：

```bash
export GT_CLOUD_BASE_URL=http://admin-server:8080
export HTTPS_PROXY=http://admin-server:8080
export NO_PROXY=localhost,127.0.0.1,admin-server
```

`GT_CLOUD_BASE_URL` 设置引擎的 Cloud API 端点。`HTTPS_PROXY` 告知支持代理的客户端通过 Admin Server 对其他 HTTPS 请求进行隧道转发。`NO_PROXY` 确保本地请求和发往 Admin Server 的请求不走隧道。

从该环境中启动引擎，或者在引擎的服务或容器配置中设置这些变量。引擎以及任何执行下载的子进程都必须继承这些变量。并非所有客户端都遵循代理环境变量，因此请检查您的工作流所使用的客户端。

切**勿**将 `HTTP_PROXY` 指向 Admin Server。它不支持明文 HTTP 正向代理流量；此类请求会被转发到配置的 Cloud 上游，而不是其原本的目标地址。

### 托管桌面设置 {: #managed-desktop-settings }

使用 `GTN_DESKTOP_SERVER_URL` 和 `GTN_DESKTOP_ROUTE_TRAFFIC_THROUGH_SERVER` 可以覆盖已保存的桌面端设置。关于具体取值和启动说明，请参阅[桌面环境变量](../guides/desktop/environment_variables.md)。

这些设置并非防火墙强制管控。请使用防火墙规则来阻止忽略代理设置的客户端直接访问互联网。

## 故障排查 {: #troubleshooting }

- **聊天回复在句子中间停止**，或者应用程序记录 `peer closed connection without sending complete message body`。说明流式回复被截断了。这几乎总是因为您的 `config.yaml` 中设置了 `write_timeout`——请参阅[上方警告](#server)。将其设为 `"0"`（或执行 `export SERVER_WRITE_TIMEOUT=0` 覆盖配置文件）并重启。

    Admin Server 自身的日志可以证实这一点。`starting server` 日志行会报告当前生效的每一项超时值，请先在该行检查 `write_timeout`；`response stream aborted before completion` 警告则表明服务器主动结束了响应以及当时已发送的字节数。如果 `write_timeout=0s` 但回复仍然被截断，说明截断发生在其他位置——请检查 Admin Server 前方是否存在负载均衡器、Ingress 控制器或 TLS 终结器，它们各自都有独立的响应超时设置。

- **非流式的长耗时生成任务返回 `502 Bad Gateway`。** `upstream.timeout` 限制了 Griptape Cloud *开始*响应所允许的最大耗时，而非流式生成在完整答案准备好之前不会发送任何数据。请调高该值。

- **大文件上传在中途失败。** `read_timeout` 限制了请求体到达所需的总时间，这在实际上限制了上传文件的大小。在 0.3.0 及更高版本中该项默认关闭；如果您的 `config.yaml` 设置了该项，请将其设为 `"0"`。

- **服务器无法启动。** 请确认已设置有效的 `GT_CLOUD_API_KEY`；Admin Server 会在启动时对其进行校验，若无法通过校验则会安全退出（fail closed）。如果启动报错指出了某个环境变量（如 `invalid SERVER_WRITE_TIMEOUT: "30" is not a duration`），说明时长值缺少单位——请使用 `30s`。

- **每个请求都返回 `502`。** Admin Server 无法连接到上游。请检查到 `upstream.base_url` 的网络出站连接、DNS 解析以及企业代理的 TLS 拦截情况。

- **`403 {"error":"path not permitted"}`。** 某条 `forwarding` 规则阻断了该路径。如果该路径应当允许出站，请调整 `forwarding.mode` / `forwarding.rules`。

- **`403 {"error":"tunnel host not permitted"}`。** 请将 `tunnel rejected` 日志中的 `target`（包括端口号）与 `tunnel.allowed_hosts` 进行比对。空列表会禁用隧道，且通配符不包含裸域名。重定向可能会跳转到另一个主机。修改白名单后请重启服务器，并检查是否存在 `TUNNEL_ALLOWED_HOSTS` 环境变量覆盖。

- **`502 {"error":"tunnel host unreachable"}`。** 目标地址已被允许，但 Admin Server 无法连接到它。请检查 Admin Server 到日志所记录主机和端口的 DNS 解析及出站防火墙权限。

- **HTTPS 隧道在静默一段时间后关闭。** `tunnel.idle_timeout` 默认为 `5m`。如果客户端需要更长的暂停时间，请调高该值，或将其设为 `"0"` 以禁用空闲关闭。此超时不会限制活跃下载任务的总持续时间。
