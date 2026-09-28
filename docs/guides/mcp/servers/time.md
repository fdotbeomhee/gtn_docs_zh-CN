# Time 时间日历与时区调度 MCP 服务器 (Time MCP Server)

**[Time MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/time)** 为 AI 智能体提供了处理精准时间、日历调度与时区换算的专业工具集。它彻底弥补了基础大模型无法感知现实真实绝对时间、缺乏动态时间差换算能力的缺陷，是构建自动化日程调度、事件触发与时间序列分析工作流的核心基础算子。

---

## 安装与配置流程 (Installation)

1. 打开 Griptape Nodes，依次点击 **Settings** → **MCP Servers**；
2. 点击 **+ New MCP Server**；
3. 填写服务器参数：
    - **Server Name/ID**：`time`
    - **Connection Type**：`Local Process (stdio)`
    - **Configuration JSON**：

    ```json
    {
      "transport": "stdio",
      "command": "uvx",
      "args": ["mcp-server-time"],
      "env": {},
      "cwd": null,
      "encoding": "utf-8",
      "encoding_error_handler": "strict"
    }
    ```

4. 点击 **Create Server** 完成注册。

---

## 提供的可用工具集 (Available Tools)

- **`get_current_time`** — 获取当前时刻的精准现实日期与高精度时间（支持指定时区）；
- **`parse_date`** — 将自然语言或各种混乱格式的日期字符串解析为严谨的结构化 ISO 8601 时间对象；
- **`format_date`** — 将结构化时间格式化为人类易读的指定风格字符串；
- **`add_time`** — 在基准时间上累加特定时间跨度（年、月、天、小时、分钟等）；
- **`subtract_time`** — 在基准时间上倒减特定时间段；
- **`compare_dates`** — 严谨比对两个时间点的先后顺序，并计算毫秒级的时间差值；
- **`get_timezone_info`** — 检索目标时区的夏令时状态、UTC 偏移量与地理边界；
- **`convert_timezone`** — 将指定时间在不同国际时区（如东八区与美西时间）之间精准换算。

---

## 典型自然语言驱动范例

在工作流的 MCPTask 节点中，可向智能体下达如下指令：

- “*现在是几点？请给出纽约、伦敦与东京对应的当前时间。*”
- “*假设项目定于下周二下午三点上线，距今还有多少天多少小时？*”
- “*将字符串 '2026/09/28 14:30:00 GMT+8' 解析为 ISO 格式并计算出对应的 UTC 时间。*”

---

## 官方资源与仓库链接

- [Time MCP Server 官方仓库与接口规范](https://github.com/modelcontextprotocol/servers/tree/main/src/time)
- [MDN Date 对象操作指南参考](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
- [全球时区数据库清单 (tz database)](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
