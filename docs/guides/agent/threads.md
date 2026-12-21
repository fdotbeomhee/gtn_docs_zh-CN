# 对话线程 (Threads) {: #threads }

每次对话都是一个**对话线程 (thread)**。线程会自动以创建时的日期和时间命名。

- 点击 **+ New** 开启一个全新的对话
- 历史线程列在消息输入框上方

<!-- TODO(#5095): screenshot of the thread header showing the timestamp name and "+ New" button -->

## 线程的存储位置 (Where threads are stored) {: #where-threads-are-stored }

线程保存在您的本地文件系统中，并在不同会话之间持久保留。每个线程存储为三个文件：

| 文件                    | 内容                                                                           |
| ----------------------- | ------------------------------------------------------------------------------ |
| `thread_{id}.json`      | 完整的消息历史记录                                                             |
| `thread_{id}.meta.json` | 标题、时间戳、消息数量以及[为本次对话批准 (Approve for conversation)](./approvals.md) 的选择 |
| `thread_{id}.runs.json` | 每次运行的模型提供商、模型和 MCP 服务器信息                                    |

运行记录文件 (`runs.json`) 会跟踪线程中每次回复所使用的 AI 提供商、模型和 MCP 服务器。

存储位置遵循 [XDG Base Directory](https://specifications.freedesktop.org/basedir-spec/latest/) 规范。

| 平台          | 路径                                                 |
| ------------- | ---------------------------------------------------- |
| macOS / Linux | `~/.local/share/griptape_nodes/threads/`             |
| Windows       | `%USERPROFILE%\.local\share\griptape_nodes\threads\` |

设置了 `GTN_ENGINE_DATA_DIR` 时，线程会保存在该目录下的 `threads` 文件夹中。

Griptape Nodes Desktop 则会将线程保存在其自身应用程序数据文件夹内的 `xdg_data_home/griptape_nodes/threads/` 文件夹中。打开 **App Settings → App Data Locations** 即可在您的计算机上找到该文件夹。

如果某个历史记录文件损坏，Griptape Nodes 会自动将其移至一旁（重命名为带有 `.corrupt-<timestamp>` 后缀的文件），以确保您的其他对话线程不受影响。
