# Calculator 智能体数学计算工具节点

## 节点核心功能 (What is it?)

**Calculator** 工具节点是一个专用的精确数学运算扩展构件，可作为 Tool 外挂赋能给 AI 智能体（Agent），辅助大语言模型克服幻觉，进行 100% 确定性的高精度数学计算。

## 典型适用场景 (When would I use it?)

在以下情况下使用该节点：

- 赋能 AI Agent 具备执行精准复杂数学运算的能力；
- 在自动化工作流中求解复杂的代数、统计或几何数学问题；
- 无需手写任何 Python 运算代码即可在智能体对话中直接处理数值数据。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **Calculator** 节点。
2. 将该节点的 `tool` 输出引脚连接至需要计算能力的智能体（例如 `Agent` 节点的 `tools` 插槽）。

### 输出引脚 (Outputs)

- **tool**：封装配置完成的计算器工具对象工件（供下游 Agent 节点注册并挂载为可用工具）。

## 典型工作流示例 (Example)

构建一个具备高精度算术能力的财务问答智能体：

1. 在工作流画布中添加一个 **Calculator** 节点。
2. 添加一个 `Agent` 节点，并为其编写处理复杂财务报表或数值核算的 System Prompt。
3. 将 **Calculator** 的 `tool` 输出引脚连接至 `Agent` 的 `tools` 输入端。
4. 在与用户的多轮对话中，当遇到除法、复利或长数值运算时，Agent 将自动自主触发调用该工具获得绝对精准的数值答案。

## 实现细节 (Implementation Details)

**Calculator** 工具底层依托 Griptape 原生 `CalculatorTool` 类实现，为 Agent 暴露了安全且经过沙箱隔离的数学求解接口。它专为保障 Agent 远离大模型浮点计算误差而设计，兼具执行高精度与高效率。
