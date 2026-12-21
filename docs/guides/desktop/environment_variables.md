# 桌面端环境变量 (Desktop Environment Variables) {: #desktop-environment-variables }

使用以下环境变量可在启动时配置 Griptape Nodes Desktop。

## 在何处设置变量 (Where to set them) {: #where-to-set-them }

请在桌面端应用启动之前，通过启动 shell、托管启动器（managed launcher）或用户会话环境设置所需的变量。切勿将仅限桌面端使用的变量放入引擎的 `.env` 文件中。

在 macOS 上，从 Finder 或程序坞（Dock）打开的应用会继承 `launchd` 环境，而非 shell 导出的环境变量（exports）。请使用托管启动器或 LaunchAgent 来提供这些变量。

添加、修改或移除变量后，请完全退出并重新启动桌面端应用。仅重启引擎是不够的。

## `GTN_DESKTOP_SERVER_URL`

使用 `http` 或 `https` 源地址（例如 `http://admin-server:8080`）覆盖已保存的服务器端点。地址中的任何路径部分都会被剥离。有效值优先于已保存的设置；空值或无效值会被忽略，且无效值会记录到日志中。

## `GTN_DESKTOP_ROUTE_TRAFFIC_THROUGH_SERVER`

覆盖已保存的 HTTPS 流量路由设置。使用 `1` 或 `true` 启用路由，使用 `0` 或 `false` 禁用路由（不区分大小写）。空值或无效值会被忽略。路由功能默认关闭。

路由功能仅在配置了许可证凭据且使用了非默认服务器端点时生效。它需要 Admin Server 0.4.0 或更高版本，并已配置允许的目标地址。请参阅[通过 Admin Server 路由 HTTPS 流量](../../enterprise/using_the_admin_server.md#route-https-traffic-through-the-admin-server)。

移除上述任一服务器覆盖变量后，下次启动时将恢复用户已保存的设置。

## `GTN_DESKTOP_DISABLE_UPDATES`

设置为 `1` 或 `true`（不区分大小写）可在当次运行中禁用自动和手动应用更新检查。其他值不会禁用更新。当 `policy.json` 中设置了 `disableUpdates: true` 时，将此变量设为 `0` 或 `false` 也无法重新启用更新。

如需强制执行禁用策略，请使用[机器级更新策略](../../enterprise/disabling_app_updates.md)。环境变量覆盖不具备强制约束力，因为用户可以自行控制其启动环境。

## `GRIPTAPE_NODES_LICENSE`

提供当次运行的许可证令牌（license token），优先于已存储的活动许可证。只要设置了非空值，即使令牌无效，也会禁止在应用内切换活动凭据。无效令牌不会回退到已存储的许可证；空值则会被忽略。

该令牌不会写入已存储的许可证列表或引擎的 `.env` 文件中。移除该变量后，下次启动时将恢复先前保存的许可证选择。请像保护密码一样妥善保管该令牌，切勿将其放入共享脚本或版本控制系统中。
