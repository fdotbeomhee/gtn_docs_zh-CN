# FlipVideo 视频画面镜像与水平垂直翻转节点

## 节点核心功能 (What is it?)

**FlipVideo** 节点能够对输入的视频画面执行水平翻转（Horizontal Mirroring）、垂直翻转（Vertical Inversion）或双向轴对称翻转。它既可用于快速校正摄像机录制时的镜头方向颠倒问题，也可用于制作富于表现力的镜像视觉对称艺术特效。

## 典型适用场景 (When would I use it?)

在以下情况下使用 **FlipVideo** 节点：

- 校正前置摄像头镜像拍摄、特殊吊装机位或倒置录制的错误朝向视频；
- 制作万花筒或轴对称镜像（Mirror Effect）等视觉特效；
- 翻转素材中的人物视线朝向或运动轨迹方向，以匹配多镜头剪辑中的轴线顺滑过渡；
- 为 AI 视频模型训练或推理准备数据增强镜像样本。

## 使用指南 (How to use it)

### 基础配置流程 (Basic Setup)

1. 在工作流画布中添加 **FlipVideo** 节点。
2. 将视频输入源连接至 `video` 输入插槽。
3. 在 `direction` 下拉参数中选择翻转方向（水平、垂直或双向）。
4. 执行工作流，翻转后的视频工件即刻生成。

### 参数输入插槽 (Parameters)

- **video**：待翻转的目标视频流（原生支持 `VideoArtifact` 与 `VideoUrlArtifact`）。
- **direction**：画面翻转方向下拉菜单（默认值：`"horizontal"`）：
    - `horizontal`：水平左右翻转（产生类似照镜子的镜像效果）；
    - `vertical`：垂直上下翻转（画面上下颠倒，头朝下）；
    - `both`：水平与垂直双轴同时翻转（等效于 180 度中心对称旋转）。
- **processing_speed**：转码编码与画质平衡（`fast` / `balanced` / `quality`）。

### 输出引脚 (Outputs)

- **video**：完成翻转处理后的全新视频工件。

## 典型工作流示例 (Example)

制作水平镜像视频：

1. 将 `LoadVideo` 的输出连接至 **FlipVideo** 节点的 `video` 输入插槽。
2. 将 `direction` 保持为默认的 `"horizontal"`。
3. 运行工作流，视频内所有画面的左右空间关系将对称镜像调换。
4. 导出的工件文件名将自动规范化附加后缀：`{original_filename}_flipped_horizontal.{format}`。

## 关键技术特性 (Important Notes)

- 底层使用经过硬件优化的 FFmpeg `hflip` 和 `vflip` 高效滤镜，画面零重采样失真；
- 原视频中的伴音音轨数据 100% 完整保留并保持帧级同步；
- 纯像素矩阵坐标重映射，不改变原视频的物理分辨率、帧率与时长。
