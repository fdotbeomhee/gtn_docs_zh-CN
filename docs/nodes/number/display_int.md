# DisplayInteger 整数值可视化监看与探针检视节点

## 节点核心功能 (What is it?)

**DisplayInteger** 节点用于在工作流画布中可视化直观展示输入的整数数值。

## 典型适用场景 (When would I use it?)

在以下情况下使用该节点：

- 在复杂拓扑图中挂载探针，随时检视某个计算阶段的整数结果；
- 监视 Token 消耗统计、循环计数器（Loop Counter）或图像批次索引；
- 调试上游算术节点的中间整数状态。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **DisplayInteger** 节点。
2. 将任何输出整数的上游节点引脚连接至该节点的 `integer` 输入插槽。
3. 节点卡片面板将即时显示出该数值。

### 参数输入插槽 (Parameters)

- **integer**：待展示的目标整型数值（默认值为 0）。

### 输出引脚 (Outputs)

- **无 (None)**：该节点作为终点型显示构件，不向外输出引脚。

## 典型工作流示例 (Example)

实时监视大模型会话中的 Token 使用量：

1. 添加一个 **DisplayInteger** 节点至画布。
2. 将上游 Agent 节点的 `token_count`（Token 计数）输出引脚连接至该节点。
3. 节点面板即可动态呈现当前流程实际消耗的准确整型数值。

## 关键技术特性 (Important Notes)

- **纯显示用途 (Visualization Only)**：该节点仅在画布界面上进行渲染呈现，不产生额外的计算开销。
- **无感接入调试**：随时可作为拓扑旁路探针插拔，对主工作流管线无任何侵入性。
