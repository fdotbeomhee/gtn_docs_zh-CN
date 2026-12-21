# Load EXR Sequence {: #load-exr-sequence }

**扫描 EXR 序列的每一帧并输出按顺序排列的部件描述符列表，而不读取像素数据。**

类别：`EXR`

## 核心速查 (TL;DR) {: #tldr }

- 接受一个 `Sequence`（来自 **Scan Sequence** 或 **Scan Split Sequence**），并按帧编号顺序为每一帧输出一个 `EXRPartArtifact`。
- 可直接连接到 **ForEach Start** 循环，以执行诸如 [Display EXR Part](display_exr_part.md) 之类的逐帧工作。
- 仅文件头模式 (Header-only)：无论 `openexr.header_only` 如何设置，始终只读取帧文件头。下游节点自行读取像素。
- 从每一帧中读取相同的部件 (`part_index`)。

## 典型工作流位置 {: #typical-workflow-position }

```text
Scan Sequence → [Load EXR Sequence] → ForEach Start → Display EXR Part → ForEach End
```

## 节点预览 {: #node-preview }

<!-- TODO: add ../assets/load-exr-sequence.png screenshot -->

## 输入 (Inputs) {: #inputs }

| 名称 | 类型 | 必填 | 说明 |
| ---------- | ---------- | -------- | ------------------------------------------ |
| `sequence` | `Sequence` | 是 | 来自 **Scan Sequence** 的 EXR 帧序列。 |

## 参数 (Parameters) {: #parameters }

| 名称 | 类型 | 默认值 | 说明 |
| ------------- | -------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `part_index` | `int` | `0` | 在每一帧中要扫描的从零开始的 EXR 部件索引。 |
| `on_mismatch` | `skip \| fail` | `skip` | 当某一帧扫描失败或与序列的分辨率及通道布局不匹配时的处理方式。`skip` 会丢弃该帧；`fail` 会使整个运行任务失败。 |

### 高级 (Advanced) *(默认折叠)* {: #advanced-collapsed-by-default }

| 名称 | 类型 | 默认值 | 说明 |
| --------- | ----- | ------- | ------------------------------------------------ |
| `threads` | `int` | `4` | 并发文件头扫描工作线程数 (1–16)。 |

## 输出 (Outputs) {: #outputs }

| 名称 | 类型 | 说明 |
| ------------- | ----------------------- | --------------------------------------------------------------------------------------------------------- |
| `parts` | `list[EXRPartArtifact]` | 每个已扫描帧对应一个描述符，按帧编号排序。当使用 `skip` 时，其长度可能小于 `frame_count`。 |
| `frame_count` | `int` | 序列中的总帧数。 |

## 技巧与注意事项 {: #tips-pitfalls }

- **列表位置不是帧编号。** 每个制品 (artifact) 的 `frame_number` 字段携带着真实的序列帧编号；使用 `skip` 时，被丢弃的帧不会在列表中留下空隙。
- **最常见的布局占优。** 系统会将各帧与大多数成功扫描的帧所共有的分辨率和通道布局进行比对，因此像场记板帧 (slate frame) 这样的异类帧会被丢弃（或在 `fail` 模式下被报错）。如果没有任何布局涵盖超过一半的已扫描帧，节点会报错失败。扫描失败的帧不计入多数统计。
- **每次运行仅处理单个部件。** 对于多部件帧，请为您需要的每个 `part_index` 添加一个节点。

## 另请参阅 {: #see-also }

- [Read EXR](read_exr.md) — 直接渲染序列中的某一帧。
- [EXR Sequence to Preview](exr_sequence_to_preview.md) — 将整个序列编码为视频。
- [Display EXR Part](display_exr_part.md) — 在循环内部渲染每一帧的部件。
