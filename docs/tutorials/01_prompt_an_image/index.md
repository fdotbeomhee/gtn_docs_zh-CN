# 第 2 课：提示词生图实战 (Lesson 2: Prompt an Image)

欢迎来到 Griptape Nodes 系列教程的第二课！本篇指南专注于带你熟悉图像生成的核心算子：**GenerateImage**。

虽然本示例工作流本身非常简单（仅由这单一节点组成），但 GenerateImage 将成为你早期项目中图像生成工作的主力军。这个功能完备的节点确实是创作各种丰富视觉内容的核心基石。

## 本节学习要点

在本篇教程中，你将：

- 学习如何从首页打开已保存或官方预设的工作流模板；
- 深入认识 GenerateImage 图像生成算子的结构；
- 掌握使用自然语言提示词 (Prompts) 生成 AI 图像。

## 返回首页概览

开始本节教程前，我们需要先返回系统主首页。点击编辑器左上角的导航区域，即可回到展示所有官方模板与本地已保存工作流的首页界面。

<p align="center">
  <img src="assets/nav_bar.png" alt="顶部导航栏" width="300">
</p>

## 打开生图示例模板

在欢迎首页中，找到并点击 **"Prompt an Image"（提示词生图）** 卡片，以载入该预设范例工作流。

<p align="center">
  <img src="assets/prompt_image_example.png" alt="Prompt an Image 示例模板">
</p>

## 认识 GenerateImage 算子节点

工作流载入后，你会发现画布中仅包含一个独立的节点。切莫因其形态简洁而小觑它——它是 Griptape Nodes 中最强劲的视觉工具之一，在后续的高阶复杂流程中也会频繁亮相。

<p align="center">
  <img src="assets/generate_image_node.png" alt="GenerateImage 节点" width="300">
</p>

该节点内部已做高度工程化封装，自动处理了通常需要多个复杂节点拼接才能完成的底层多模态通信，非常适合初学者快速开启 AI 视觉创作之旅。

## 使用文本提示词生成图像

与该节点交互的核心枢纽是它的文本提示词 (`prompt`) 输入框，在此处你可以尽情用语言描述希望 AI 绘制的画面细节。

生成你的第一幅图像：

1. 定位到节点卡片中的文本提示词输入区；
2. 键入你构思的画面英文或中文描述。

<p align="center">
  <img src="assets/text_prompt_field.png" alt="文本提示词输入框" width="300">
</p>

接下来执行节点计算。编辑器界面提供了三个可点击的运行按钮，但它们在底层其实对应两种维度的运行操作：

<p align="center">
  <img src="assets/ways_to_run.png" alt="运行工作流的方式" width="300">
</p>

1. **运行整个工作流 (Run the whole workflow)**：
    - 点击编辑器顶部工具栏正中的 **Run Workflow（运行工作流）** 按钮。这将从头到尾完整执行整个图中的所有节点，所有节点将按照连线拓扑依赖次序依次处理。

2. **仅运行选中的单个节点 (Run a single node)**（以下两种方式等效）：
    - 点击特定节点右上角的 **Run Node（运行该节点）** 快捷播放按钮；
    - 或者选中该节点后，点击顶部工具栏的 **Run Selected（运行所选）** 按钮。

仅运行单一节点对于针对性测试、局部调试或快速迭代非常有用；当你不希望重新触发图中其它耗时模块时，可显著提升验证效率。

两者的核心差异在于作用域——前者全局通跑，后者仅触发目标节点及其正常产出结果所必需的上游依赖链。

!!! warning "图像生成的运算耗时提醒"

    对于初次接触生图的开发者：生成高精度图像需要调用远端 GPU 算力，通常需要几秒到十几秒不等的计算时间。请留意节点外框出现的黄色高亮轮廓以及右上角旋转中的 **Running（运行中）** 状态图标。这些视觉动效直观展示了当前正在计算的节点，表明后台服务一切正常运转。

    <p align="center">
      <img src="assets/node_running.gif" alt="节点运行中状态展示" width="300">
    </p>

## 尝试不同的提示词效果

让我们通过替换不同的提示词来观察图像的变化：

1. **示例一**：模板打开时默认预置了 `"A potato making an oil painting"`（一只正在画油画的土豆）。直接运行该工作流：

    <p align="center">
    <img src="assets/potato_painting.png" alt="画油画的土豆生成结果" width="300">
    </p>

2. **示例二**：将提示词修改为 `"A potato doing aerobics in 70s workout attire"`（一只穿着70年代健美服跳健美操的土豆），然后再次点击运行：

    <p align="center">
    <img src="assets/potato_aerobics.png" alt="跳健美操的土豆生成结果" width="300">
    </p>

请仔细观察：仅仅修改提示词中的几个词汇，AI 生成的画面氛围、服装特征与构图内容就发生了翻天覆地的精妙变化。这淋漓尽致地展现了 GenerateImage 算子的艺术张力与灵活性——只要你能清晰描述出来的概念，AI 都能为你生动呈现。

## 课程总结

在本篇教程中，我们学习了：

- 如何在欢迎首页中打开预设模板与工作流资产；
- GenerateImage 核心生图算子的参数与职责；
- 如何通过编写文本提示词驱动 AI 生成高精度图像；
- 编辑器全局运行与局部单节点运行的操作差异。

GenerateImage 算子是构建 Griptape Nodes 各类创意流水线的核心积木。随着学习的深入，你将掌握如何将它与其它算子深度联动，孵化出更具工业级表现力的自动化应用。

## 下一课预告

在接下来的下一课中：[第 3 课：多智能体链式协同](../02_coordinating_agents/index.md)，我们将学习如何组织多个 AI 智能体组团协同，在流水线中建立起高效的“接力式”协作！
