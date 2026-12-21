# 在本地运行编辑器 (Running the Editor Locally) {: #running-the-editor-locally }

!!! note

    本页面适用于通过命令行使用 `gtn` 运行 Griptape Nodes 的场景。如果您使用的是 [Griptape Nodes 桌面版 (Griptape Nodes Desktop)](desktop/app_settings.md)，请跳过本页：桌面应用默认已在本地运行编辑器。

引擎可以自行提供编辑器服务，因此您无需打开 [nodes.griptape.ai](https://nodes.griptape.ai) 上的托管编辑器即可构建工作流。编辑器会从您的本机加载，并通过[直连 WebSocket (direct WebSocket)](transports.md) 与引擎通信，因此编辑器流量绝不会离开本机。

![引擎在 127.0.0.1:8126 提供的编辑器](../assets/img/local_editor/local-editor.png)

## 配置步骤 {: #set-it-up }

1. 安装带有 `editor` 附加组件的 Griptape Nodes，该组件会添加编辑器文件：

    ```bash
    uv tool install 'griptape-nodes[editor]'
    ```

    如果已安装 Griptape Nodes，请添加 `--force` 以包含该附加组件重新安装。每个版本的 Griptape Nodes 都会安装与其匹配的唯一编辑器版本。

1. 启用本地编辑器用于连接引擎的 `websocket_direct` 传输协议。将以下内容添加到您的 `griptape_nodes_config.json` 中（文件位置请参阅[引擎配置 (Engine Configuration)](configuration.md)）：

    ```json
    {
        "transports": {
            "websocket_direct": {
                "enabled": true
            }
        }
    }
    ```

    与其他本地传输协议一样，`websocket_direct` 仅在引擎拥有许可证或 Griptape Cloud API 密钥时才会启动。

1. 使用 `gtn` 启动引擎。准备就绪后，它会打印出编辑器的地址：

    ```text
    Engine is ready to receive events
    Open: http://127.0.0.1:8126/ to access the Workflow Editor
    ```

1. 在浏览器中打开该地址。

## 更改地址 {: #change-the-address }

编辑器默认在 `http://127.0.0.1:8126/` 提供服务。若要使用其他端口，请在配置文件中进行设置：

```json
{
    "editor_server": {
        "port": 9000
    }
}
```

| 设置 | 默认值 | 环境变量 | 说明 |
| -------------------- | ----------- | ---------------------------- | ------------------------------ |
| `editor_server.host` | `127.0.0.1` | `GRIPTAPE_NODES_EDITOR_HOST` | 编辑器监听的地址。 |
| `editor_server.port` | `8126` | `GRIPTAPE_NODES_EDITOR_PORT` | 编辑器监听的端口。 |

环境变量的优先级高于配置文件。更改任一设置后请重启引擎。

引擎会严格使用您设置的端口。如果其他程序已占用该端口，引擎会记录错误、跳过本地编辑器并继续运行。常见原因是在同一台计算机上运行了第二个引擎实例。

!!! warning "请仅在本机上公开"

    编辑器服务器没有登录验证。请将 `editor_server.host` 保持为 `127.0.0.1`，以便仅允许本机上的程序访问。若要从另一台计算机使用编辑器，请参阅[访问另一台计算机上的引擎 (Reach an engine on another machine)](transports.md#reach-an-engine-on-another-machine)。

## 当编辑器无法启动时 {: #when-the-editor-doesnt-start }

如果引擎的就绪消息显示 `Return to: https://nodes.griptape.ai` 而不是本地地址，则说明本地编辑器未能启动。请检查引擎日志：

- **"Not starting the local editor server: it needs the 'websocket_direct' transport"**：按照[配置步骤](#set-it-up)中的说明启用 `websocket_direct`。
- **"Editor server could not bind"**：端口已被占用。请停止占用该端口的其他程序或[选择其他端口](#change-the-address)。
- **没有任何关于编辑器的日志**：未安装 `editor` 附加组件。请使用 `uv tool install --force 'griptape-nodes[editor]'` 重新安装。
