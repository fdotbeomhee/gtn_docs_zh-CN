# 键盘快捷键 (Keyboard Shortcuts) {: #keyboard-shortcuts }

本页按操作意图分类整理了编辑器中的所有快捷键。在修饰键有所不同的地方，macOS 和 Windows/Linux 快捷键分别列在不同的列中。

!!! note "输入文本时绝不会误触快捷键"

    当您在文本字段、节点参数或 Code（代码）面板中输入文字时，大多数单键画布快捷键（如 `R` 或 `N`）都会被忽略，因此普通字母始终会正常输入到文本框中，而不会意外触发快捷键。

有关这些快捷键所作用的界面区域概览，请参阅[编辑器 (The Editor)](index.md)。

## 添加与编辑节点 (Adding & editing nodes) {: #adding-editing-nodes }

| 操作                                                 | macOS              | Windows / Linux    |
| ---------------------------------------------------- | ------------------ | ------------------ |
| 在光标处添加节点（仅限画布区域）                     | Tab                | Tab                |
| 在光标处添加节点；若光标不在画布上则全选             | Shift+A            | Shift+A            |
| 在光标处创建 Note（便签）节点                        | N                  | N                  |
| 重命名所选节点                                       | R                  | R                  |
| 复制并创建所选节点的副本 (Duplicate)                 | Cmd+D              | Ctrl+D             |
| 锁定 / 解锁所选节点                                  | L                  | L                  |
| 删除所选节点或连接线                                 | Delete / Backspace | Delete / Backspace |

## 选择操作 (Selection) {: #selection }

| 操作                                     | macOS                  | Windows / Linux        |
| ---------------------------------------- | ---------------------- | ---------------------- |
| 全选所有节点                             | Cmd+A                  | Ctrl+A                 |
| 清除当前选择                             | Escape                 | Escape                 |
| 将节点加入当前选择或从中移除             | 按住 Shift 点击节点    | 按住 Shift 点击节点    |
| 在多个节点周围绘制框选框                 | 在空白画布上按住并拖曳 | 在空白画布上按住并拖曳 |
| 将选择焦点移动到指定方向上最近的节点     | 方向键 (Arrow keys)    | 方向键 (Arrow keys)    |

## 剪贴板 (Clipboard) {: #clipboard }

| 操作                                         | macOS | Windows / Linux |
| -------------------------------------------- | ----- | --------------- |
| 复制所选节点                                 | Cmd+C | Ctrl+C          |
| 粘贴节点，或从剪贴板粘贴图像/媒体文件        | Cmd+V | Ctrl+V          |

## 导航与视图 (Navigation & view) {: #navigation-view }

| 操作                                                             | macOS               | Windows / Linux     |
| ---------------------------------------------------------------- | ------------------- | ------------------- |
| 聚焦框显所选节点（若未选中任何节点则框显整个节点图）             | F                   | F                   |
| 使所选节点组自适应包裹其内部节点（否则聚焦框显当前选择）         | Shift+F             | Shift+F             |
| 平移画布（即使光标位于节点上方也可平移）                         | 按住 Space + 拖曳   | 按住 Space + 拖曳   |
| 平移画布                                                         | 鼠标中键点击 + 拖曳 | 鼠标中键点击 + 拖曳 |
| 滑动缩放 (Scrubby zoom) — 向右拖曳放大，向左拖曳缩小             | 按住 Z + 拖曳       | 按住 Z + 拖曳       |
| 放大视图                                                         | Cmd+=               | Alt+=               |
| 缩小视图                                                         | Cmd+-               | Alt+-               |
| 放大 / 缩小视图                                                  | 滚轮滚动或双指捏合  | 滚轮滚动或双指捏合  |

## 节点组与布局 (Groups & layout) {: #groups-layout }

| 操作                                         | macOS       | Windows / Linux |
| -------------------------------------------- | ----------- | --------------- |
| 根据所选节点创建节点组（使用默认组类型）     | Cmd+G       | Ctrl+G          |
| 创建节点组，并始终弹出类型选择菜单           | Shift+Cmd+G | Shift+Ctrl+G    |
| 自动排列节点图布局                           | Shift+G     | Shift+G         |

有关节点组类型的含义以及自动排列如何布局节点图，请参阅[节点组 (Node Groups)](node_groups.md)。

## 连接线 (Connections) {: #connections }

| 操作                                               | macOS    | Windows / Linux |
| -------------------------------------------------- | -------- | --------------- |
| 切换显示/隐藏已建立连接的参数端口                  | Shift+H  | Shift+H         |
| 在悬停或选中的连接线上插入圆点（转接/reroute）节点 | I        | I               |
| 悬停在连接线上时显示其操作按钮                     | 按住 Cmd | 按住 Ctrl       |

## 工作流与文件 (Workflow / file) {: #workflow-file }

| 操作                            | macOS           | Windows / Linux  |
| ------------------------------- | --------------- | ---------------- |
| 撤销 (Undo)                     | Cmd+Z           | Ctrl+Z           |
| 重做 (Redo)                     | Shift+Cmd+Z     | Shift+Ctrl+Z     |
| 保存 (Save)                     | Cmd+S           | Ctrl+S           |
| 另存为 (Save As)                | Shift+Cmd+S     | Shift+Ctrl+S     |
| 另存为新版本                    | Option+Shift+S  | Alt+Shift+S      |
| 打开工作流                      | Cmd+O           | Ctrl+O           |
| 新建工作流                      | Shift+Cmd+O     | Shift+Ctrl+O     |
| 运行至所选节点                  | Cmd+Enter       | Ctrl+Enter       |
| 运行整个工作流                  | Shift+Cmd+Enter | Shift+Ctrl+Enter |
| 将工作流下载为图像              | Cmd+I           | Ctrl+I           |
| 切换显示/隐藏右侧边栏           | Cmd+B           | Ctrl+B           |
| 切换显示/隐藏左侧边栏           | Shift+Cmd+B     | Shift+Ctrl+B     |
| 显示此快捷键参考面板            | Shift+?         | Shift+?          |
