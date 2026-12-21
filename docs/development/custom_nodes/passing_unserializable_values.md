# 传递不可序列化的值 (Passing Values That Cannot Be Serialized) {: #passing-values-that-cannot-be-serialized }

有些值无法转换为纯数据。例如 diffusers 管道 (pipeline)、潜空间张量 (latent tensor)、已打开的文件句柄、活跃的底层驱动——它们都没有对应的 JSON 表示。如果你的节点库在独立 Worker 子进程中执行节点（参见 [使用 Worker 实现节点隔离](node_isolation_with_workers.md)），参数值会在主编排进程 (orchestrator) 与 Worker 之间以 JSON 形式传输，因此将这类对象从一个节点传递到下一个节点需要引擎协助。

简明结论：**将产出该对象的输出参数标记为 `serializable=False`，并直接把对象赋给它。消费端无需任何特殊声明，按常规方式读取对象即可。**

```python
class LoadPipeline(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)
        self.add_parameter(
            Parameter(
                name="pipeline",
                output_type="Pipeline",
                tooltip="The loaded pipeline",
                serializable=False,
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

    def process(self) -> None:
        self.parameter_output_values["pipeline"] = load_pipeline(...)


class Generate(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)
        # No declaration needed on the consuming side.
        self.add_parameter(Parameter(name="pipeline", input_types=["Pipeline"], tooltip="Pipeline to run"))

    def process(self) -> None:
        pipeline = self.get_parameter_value("pipeline")  # the real object
        ...
```

## 底层实际发生了什么 (What actually happens) {: #what-actually-happens }

对象始终留在构建它的进程中。当该值即将跨越进程边界时，引擎会将其替换为一个不透明的**键 (key)**——一段简短的字符串——并发送该键。当下游消费节点读取其参数时，该键会再次还原为真实对象。

有三个值得牢记的结论：

- **节点自身的字典中始终持有真实对象。** 将管道赋给 `parameter_output_values["pipeline"]` 后立即读回，你拿到的是管道本身而非键。写入时不会发生任何替换。
- **从未离开当前进程的图完全不会执行这些转换。** 如果你的节点库没有声明任何执行依赖 (execution dependencies)，值会像往常一样按引用直接传递。
- **只有生产端需要声明。** 键会沿着连线传递给完全未做特殊声明的消费节点，因此上方示例中的消费端参数只是一个普通的 `Parameter`。

## `serializable=False` 的含义 (What `serializable=False` means) {: #what-serializable-false-means }

它有两个作用：

- **值不会被保存。** 它会被排除在保存的工作流文件之外，因此当工作流重新打开时，其所在节点会重新运行。
- **值留在创建它的进程中。** 在 Worker 中执行的节点输出端上，引擎会持有该值并改为发送一个键。纯数据（例如文本、数字以及由它们组成的列表和字典）仍按原样发送。

只有当输出端的值确实无法序列化时（例如管道、张量或驱动句柄），才应将其标记为 `serializable=False`。

## 在多次运行间复用高开销资源 (Reusing an expensive resource across runs) {: #reusing-an-expensive-resource-across-runs }

以上内容涵盖了节点之间流转的值。对于希望构建一次并重复复用的*资源*——例如加载耗时 30 秒的管道——你需要一个可以再次推导出来的键，为此节点上提供了专属的轻量 API：

```python
def process(self) -> None:
    key = self.local_objects.key_for(self._config_hash())
    pipeline = self.local_objects.get(key)
    if pipeline is None:
        pipeline = build_pipeline(...)
        self.local_objects.put(pipeline, key=self._config_hash(), on_drop=release_vram)
    ...
```

| 调用 | 作用 |
| ------------------------------------------------ | ---------------------------------------------------------------------------- |
| `local_objects.put(value, *, key, on_drop=None)` | 在你的键下持有 `value`，返回完整的带命名空间键 |
| `local_objects.get(key)` | 返回该对象；如果当前进程未持有该对象则返回 `None` |
| `local_objects.key_for(suffix)` | 根据你选择的后缀计算完整键名，但不存入任何对象 |
| `local_objects.drop(key)` | 释放单个对象；返回此前是否持有该对象 |
| `local_objects.drop_all()` | 释放你的节点库在当前进程中持有的全部对象；即“清理缓存”节点所调用的方法 |

使用已用过的键调用 `put` 会先释放原先持有的对象（除非新旧是同一个对象）——因此在哈希值未变的情况下重新构建不会导致旧对象滞留泄露。

`drop` 与 `drop_all` 会立即释放对象，即使在运行中途也是如此，因此你可以在加载下一个模型之前先释放上一个模型。请仅释放没有任何正在运行的节点仍在使用的对象：引擎无法自动判断这一点。

## 释放对象持有的底层资源 (Freeing what the object holds) {: #freeing-what-the-object-holds }

丢弃最后一个 Python 引用并不会自动释放显存 (VRAM)。在参数上传入 `on_local_object_drop`（或在调用 `put` 时传入 `on_drop`），当对象被释放时引擎会自动调用该回调：

```python
Parameter(
    name="pipeline",
    output_type="Pipeline",
    tooltip="The loaded pipeline",
    serializable=False,
    allowed_modes={ParameterMode.OUTPUT},
    on_local_object_drop=lambda pipeline: pipeline.to("cpu"),
)
```

该钩子归属于缓存管理，因此当缓存释放对象时触发：

- **你的节点再次运行**，且缓存为该参数接收了新对象——原先持有的对象被释放；
- **你的节点被删除**，且没有任何其他地方继续引用该对象；
- **你的节点库被卸载**，或所有节点库被重新加载；
- **工作流被关闭或清空。**

每个对象只会触发一次该回调，即使同一个对象同时赋给了两个输出端。

它*不*涵盖从未进入缓存的对象。如果你的节点库没有声明任何执行依赖，就不存在进程边界，因此任何内容都不会被缓存，值只会像往常一样按引用传递——缓存无物可释放，释放工作仍由你像以前一样自行处理。在运行中途被覆盖的对象也是如此：只有节点完成执行时参数最终持有的对象才会进入缓存。另外还有两种情况不会触发该钩子：目前单独更新某个节点库或切换其 git 引用不会重启其 Worker，因此该 Worker 持有的对象会保留到新代码中。

## 不支持的操作 (What you cannot do) {: #what-you-cannot-do }

**列表或字典参数无法持有不可序列化值。** `ParameterList` 和 `ParameterDictionary` 的值是由其子元素动态组装的，因此不存在可供持有的单一对象，也无处挂载释放钩子。在它们上面声明 `serializable=False` 仍具有原本的效果——防止列表被写入保存的工作流文件——但不会增加任何缓存能力。

请改用标记为 `serializable=False` 的普通 `Parameter` 输出整个批次——就缓存持有而言，由多个张量组成的列表是一个整体对象，这样可以正常工作。而使用 `ParameterList` *消费*已持有的值是完全可以的：每一行各自携带自己的键，在容器上调用 `get_parameter_value` 即可拿到真实对象列表。对于持有的值，请优先使用 `get_parameter_value` 而非 `get_parameter_list_value`，因为后者会展平任何可迭代对象，从而把张量列表拆散成单行。

**对象无法离开构建它的进程。** 缓存归属于 Worker 进程而非你的节点库：一个 Worker 可以托管多个节点库并共享该缓存，因此同处一个 Worker 的其他节点库收到键后可以正常解析。但从*不同*进程（另一个 Worker 或主编排进程）读取键则会失败：

> Attempted to read the value for parameter 'pipeline' on node 'Generate'. Failed
> due to: it is held in another process, and an object cannot leave the process
> that built it. Read it from a node that runs in the same place as the one that
> made it, or have that node output a saved file instead.

两个节点库只有在都未声明各自独立的执行虚拟环境 (execution venv) 时才会共享同一个 Worker，而这一点对于工作流作者是不可见的。因此，如果你发布的节点库需要将对象传递给*另一个*节点库的节点，请不要依赖共驻进程——请写入文件并传递文件路径或 URL。在你自己的节点库内部，所有节点始终处于同一个 Worker 中。

通过 `put` 选择的键在 Worker 内部会按你的节点库进行命名空间隔离，因此共驻同一 Worker 的其他节点库即便使用相同的字符串作为缓存键，也不会与你的键发生冲突。

**输入端绝不会被缓存。** 若对输入端进行缓存，会在远端生成一个无处解析的键：当节点在另一进程运行时，真实对象仍留在发送方进程中。只有输出端会进入缓存，因此作为输入值传给 Worker 节点的普通对象仍按传输层的常规方式处理，与以往完全一致。如果你需要在 Worker 端使用该对象，请让生成它的节点运行在同一个节点库中，或者写出为文件。

**重新加载后不会保留任何对象。** 键指向的是正在运行的进程中的内存。

## 常见报错及其含义 (Errors you may see, and what they mean) {: #errors-you-may-see-and-what-they-mean }

| 错误消息包含 | 含义 |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `it is no longer available, which happens after the workflow is reloaded or the node that made it is re-run` | 该键是在当前进程中生成的，但它所指向的对象此后已被释放。重新运行上游生产节点即可；这是预期的正常行为，并非对象丢失故障 |
| `held in another process` | 你正在从构建该对象之外的进程读取它——最常见于校验函数或值钩子中，因为它们运行在主编排进程而非你的 Worker 中 |
| `nothing is connected to it` | 该输入端未连接任何连线 |

第二项报错实际上是一项保护特性。每次赋值生成的键都是唯一的，因此持有上一轮运行旧键的消费节点会发现该键已失效，而不会静默地错误解析到它从未接收过的*更新*对象上。

## 保存与元数据 (Saving and metadata) {: #saving-and-metadata }

被缓存持有的值绝不会写入保存的工作流文件中，携带该值的节点在重新加载工作流时会恢复为 **UNRESOLVED** 状态，从而促使其上游生产节点重新运行并替换该值。工作流元数据与图像伴随文件 (sidecar) 会将该参数报告为已省略 (omitted)，而不会记录无意义的键字符串。你无需为此编写任何额外代码；同一个声明会自动完成所有这些工作。

## 检查清单 (Checklist) {: #checklist }

- 生产端输出参数声明了 `serializable=False`；如果释放资源除了丢弃引用外还需要额外操作，则配置 `on_local_object_drop`。
- 消费端参数无需任何特殊声明。
- 生产节点与消费节点运行在同一个 Worker 中（在同一个节点库内部会自动满足）。
- 只有其值确实无法序列化的输出端才标记为 `serializable=False`。
- 如果你的节点库没有声明任何执行依赖，请不要依赖释放钩子：进程内不会进行缓存，因此也不会触发释放回调。
- 批量数据请通过普通参数输出，不要使用 `ParameterList` 输出。
