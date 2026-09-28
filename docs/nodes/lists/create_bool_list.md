# Create Bool List 布尔值列表创建节点

**Create Bool List** 节点允许创作者在工作流画布中快速创建并配置一个纯布尔值（Boolean）列表。

## 输入引脚与面板属性 (Inputs)

- **Items**（`bool[]`）：一组包含在目标输出列表中的布尔真假值序列（`True` 或 `False`）。

## 输出引脚规范 (Outputs)

- **Output**（`list`）：构建生成的纯布尔值列表对象工件。

## 使用示例 (Example)

```python
# 示例 1: 三项布尔状态列表
# Items: [True, False, True]
# Output: [True, False, True]

# 示例 2: 状态开关列表
# Items: [False, True]
# Output: [False, True]
```

## 关键技术特性 (Notes)

- 列表中的所有子项必须为布尔类型值；
- 元素的先后次序在生成的输出列表中严格保持一致；
- `Items` 参数同时支持外部引脚动态连接输入（Input）以及本地节点面板交互式配置（Property）双重模式。
