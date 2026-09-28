# Create Text List 文本字符串列表创建节点

**Create Text List** 节点允许创作者在工作流画布中快速创建并配置一个纯文本字符串（String / Text）列表。

## 输入引脚与面板属性 (Inputs)

- **Items**（`string[]`）：一组包含在目标输出列表中的文本字符串序列。

## 输出引脚规范 (Outputs)

- **Output**（`list`）：构建生成的纯文本字符串列表对象工件。

## 使用示例 (Example)

```python
# 示例 1: 基础词汇列表
# Items: ["Hello", "World", "!"]
# Output: ["Hello", "World", "!"]

# 示例 2: 序号次序文本列表
# Items: ["First", "Second", "Third"]
# Output: ["First", "Second", "Third"]
```

## 关键技术特性 (Notes)

- 列表中的所有子项必须为文本字符串值；
- 元素的先后排列次序在生成的输出列表中严格保持一致；
- `Items` 参数同时支持通过外部引脚动态连接输入（Input）以及本地节点属性面板直接交互式录入（Property）双重模式。
