# BoolInput 布尔值输入与真假逻辑开关节点

**BoolInput** 节点允许创作者在工作流中创建并输出一个布尔值（Boolean：`True` 或 `False`）。

## 输入参数 (Inputs)

- **Value**（布尔值 `bool`）：要创建的布尔值：
    - 选项：`True`（真）或 `False`（假）；
    - 默认值：`False`。

## 输出引脚 (Outputs)

- **Output**（布尔值 `bool`）：创建并输出的标准布尔工件。

## 典型示例 (Example)

```python
# 输入 Value: True
# 输出 Output: True

# 输入 Value: False
# 输出 Output: False
```

## 关键技术特性 (Notes)

- 该节点的 `Value` 参数同时支持在节点卡片上直接勾选开关（Property 模式），或由上游连线动态注入（Input 模式）；
- 若未明确配置，默认开箱值为 `False`；
- 一旦用户在界面上切换开关状态，最新布尔值会毫秒级瞬时穿透传递至输出端。
