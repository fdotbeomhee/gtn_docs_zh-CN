# 自定义小部件 (Custom Widgets) {: #custom-widgets }

节点可以使用自定义 JavaScript 小部件组件来提供超越标准参数控件的丰富交互式界面 (UI)。小部件是渲染到容器元素中的独立 `.js` 文件，并通过回调函数将值更改传递回框架。

## 小部件架构 (Widget Architecture) {: #widget-architecture }

一个自定义小部件包含三个部分：

1. **小部件 JS 文件** (`widgets/MyWidget.js`) — UI 组件
1. **节点 Python 文件** — 通过参数上的 `Widget` 特征 (trait) 引用小部件
1. **节点库 JSON** (`griptape_nodes_library.json`) — 注册小部件以便框架能够找到它

```
library_name/
├── griptape_nodes_library.json
├── my_node.py
└── widgets/
    └── MyWidget.js
```

## 注册小部件 (Registering a Widget) {: #registering-a-widget }

在 `griptape_nodes_library.json` 中添加一个 `"widgets"` 数组：

```json
{
  "name": "My Library",
  "widgets": [
    {
      "name": "MyWidget",
      "path": "widgets/MyWidget.js",
      "description": "Description of the widget"
    }
  ],
  "nodes": [ ... ]
}
```

`name` 必须与 Python 端 `Widget` 特征中使用的名称一致，且 `library` 参数必须与 JSON 顶层的 `"name"` 字段一致。

## 将小部件附加到参数 (Attaching a Widget to a Parameter) {: #attaching-a-widget-to-a-parameter }

使用 `Widget` 特征将参数绑定到你的自定义小部件。参数的值作为 `props.value` 传递给小部件，而更改则通过 `props.onChange` 传回：

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.traits.widget import Widget

self.add_parameter(
    Parameter(
        name="my_data",
        input_types=["list"],
        type="list",
        output_type="list",
        default_value=[],
        tooltip="Data managed by custom widget",
        allowed_modes={ParameterMode.PROPERTY, ParameterMode.OUTPUT},
        traits={Widget(name="MyWidget", library="My Library")},
    )
)
```

## 小部件 JS 函数签名 (Widget JS Function Signature) {: #widget-js-function-signature }

小部件是 ES 模块的默认导出 (`default export`)。该函数接收一个容器 DOM 元素和一个 props 对象，并且必须返回一个清理 (`cleanup`) 函数。要在小部件挂载后接收更改，请改为返回一个包含 `cleanup` 和 `update` 的对象（参见[实时参数同步](#live-parameter-sync)）：

```javascript
export default function MyWidget(container, props) {
  const { value, onChange, disabled, height } = props;

  // Build your UI inside `container`
  // Call `onChange(newValue)` when the user changes data
  // Respect `disabled` to prevent interaction when appropriate

  // Return a cleanup function
  return () => {
    // Remove event listeners, dispose resources
  };
}
```

**Props：**

| Prop       | 类型       | 说明                                             |
| ---------- | ---------- | ------------------------------------------------ |
| `value`    | `any`      | 当前参数值（与 Python 默认值一致）               |
| `onChange` | `function` | 将更新后的值发送到框架的回调函数                 |
| `disabled` | `boolean`  | 小部件是否应为只读状态                           |
| `height`   | `number`   | 建议高度（以像素为单位，可能为 0 或缺省）        |

## 实时参数同步 (Live Parameter Sync) {: #live-parameter-sync }

许多小部件编辑的值在节点上也有各自独立的参数。例如，裁剪编辑器编辑的 `left`、`top`、`width` 和 `height` 与节点显示为滑块的参数相同。将这些参数列在 `Widget` 特征的 `synced_parameters` 中，小部件即可直接读写它们。这样每个值都只有一个副本（即该参数本身），因此节点无需将值复制到小部件或从小部件复制回来，当用户拖动任意一方时，小部件和滑块都会彼此跟随变化。

### 声明同步参数 (Declaring Synced Parameters) {: #declaring-synced-parameters }

```python
from griptape_nodes.exe_types.param_types.parameter_dict import ParameterDict
from griptape_nodes.traits.widget import Widget

self.add_parameter(
    ParameterDict(
        name="my_editor",
        default_value={"image_url": ""},
        traits={
            Widget(
                name="MyEditorWidget",
                library="My Library",
                synced_parameters=["left", "top", "width", "height"],
            )
        },
    )
)
```

- `synced_parameters` 中的每个名称都是同一节点上的参数，可以是任意类型。在此示例中，节点还具有 `left`、`top`、`width` 和 `height` 参数（例如滑块）。
- 小部件自身的参数仅保存不属于独立参数的内容（例如节点为显示而准备的图像 URL）。不要将同步参数复制到其中。如果小部件值中的键与同步参数同名，则以同步参数的值为准。
- 节点不需要连接钩子或锁定状态处理逻辑。编辑器会自动判断哪些同步参数具有传入连接，并将它们作为 `props.locked` 传递给小部件。

### 读写同步参数 (Reading and Writing Synced Parameters) {: #reading-and-writing-synced-parameters }

| Prop           | 说明                                                                                                                                                                                                 |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value`        | 小部件自身的值，其中每个同步参数的当前值都按其名称合并进来。当拖动控件时，正在进行中的值也会合并进来。这在小部件的值为字典 (`dict`) 时适用。任何其他值类型都会原样传递给小部件。                     |
| `onChange`     | 照常提交更改。指定了同步参数名称的键会设置到对应的参数上，效果与通过该参数自身的控件设置相同。其余键值保存到小部件自身的参数中。未更改的值和已锁定的参数会被跳过。                                   |
| `onLiveChange` | 接收一个包含同步参数名称和进行中值的字典 (`dict`)。节点上对应参数的控件会随拖动同步移动。这些值仅保留在编辑器中，不会发送到引擎。下一次调用 `onChange` 时才会正式提交它们。                          |
| `locked`       | 具有传入连接的同步参数的 `string[]`。当设置了 `synced_parameters` 时始终存在。它是编辑器状态，不属于值的一部分，且绝不会随工作流一起保存。                                                           |

返回 `{ cleanup, update }` 的小部件在以下任一内容发生变化时都会被调用 `update`：小部件自身的值、同步参数的已提交值或进行中值，或者锁定列表 (`locked`)。

```javascript
export default function MyEditorWidget(container, props) {
  let { value, onChange, onLiveChange } = props;
  let locked = props.locked || [];
  let left = value.left ?? 0;
  let dragging = false;

  function handleUpdate(newProps) {
    value = newProps.value || {};
    onChange = newProps.onChange;
    onLiveChange = newProps.onLiveChange;
    locked = newProps.locked || [];
    // During a drag the incoming value is this widget's own live value, so keep the local one.
    if (!dragging && "left" in value) left = value.left;
    render();
  }

  handle.addEventListener("pointerdown", () => {
    dragging = !locked.includes("left");
  });

  handle.addEventListener("pointermove", (e) => {
    if (!dragging) return;
    left = positionFrom(e);
    onLiveChange?.({ left });
    render();
  });

  handle.addEventListener("pointerup", () => {
    if (!dragging) return;
    dragging = false;
    // Pass the whole value: keys left out are removed from the widget's own parameter.
    onChange({ ...value, left });
  });

  // ... setup, render() ...

  return { cleanup, update: handleUpdate };
}
```

**小部件要求：**

1. **返回 `{ cleanup, update }`。** 仅返回清理函数或不返回任何内容的小部件将保持挂载时的初始值。
1. **向 `onChange` 传递完整的值。** 同步键会路由到它们各自的参数，其余所有内容都会替换小部件自身的值，因此遗漏的键会从小部件自身参数中移除。
1. **保持 `update` 轻量高效。** 它在拖动的每一帧都会运行。仅更新发生变化的部分，而不是重建整个 DOM。
1. **遵守 `props.locked`。** 锁定的参数由连接驱动，因此应禁用对它的直接操作（例如在锁定的控制柄上显示 `not-allowed` 光标）。编辑器会忽略锁定参数的实时值和已提交值。

同步参数需要支持该特性的编辑器。旧版编辑器会忽略 `synced_parameters`，此时小部件只能看到其自身的值。

## 关键模式与常见陷阱 (Critical Patterns and Pitfalls) {: #critical-patterns-and-pitfalls }

### 谨慎触发更改 — 不要在每次按键时触发 (Emit Changes Sparingly — Not on Every Keystroke) {: #emit-changes-sparingly-not-on-every-keystroke }

调用 `onChange` 会触发框架状态更新，从而夺走当前活动元素的焦点。对于文本输入框，这意味着每次按键后 `textarea` 都会失去焦点，导致无法正常输入。这并非自定义小部件特有——Griptape Nodes 编辑器内置的 `TextComponent` 也采用了相同的模式：

- **本地状态**（内部数据数组、计数器、边框颜色）在每次 `input` 事件时立即更新。
- **`onChange`** 仅在 `blur`（当用户点击输入框外部或按 Tab 键离开字段）时调用。
- **离散控件**（按钮、步进器、拖动结束）不保持焦点，因此可以立即调用 `onChange`。

```javascript
// Local state updates on every keystroke — UI stays responsive
textarea.addEventListener("input", (e) => {
  localData[index].text = e.target.value;
  // Update character counters, border colors, etc. here
});

// Emit to framework only when the user leaves the field
textarea.addEventListener("blur", () => {
  localData[index].text = textarea.value;
  onChange(structuredClone(localData));
});

// Discrete controls (buttons, steppers) can emit immediately
button.addEventListener("pointerdown", (e) => {
  e.stopPropagation();
  localData[index].value++;
  onChange(structuredClone(localData));
  render();
});
```

> **为什么不用 `requestAnimationFrame` 来恢复焦点？** 尝试在每次按键时调用 `onChange` 然后通过 `requestAnimationFrame` 恢复焦点并不可靠——框架的 React 渲染周期可能是异步完成的，焦点恢复操作会与之发生竞态冲突。

### 防止节点拖动干扰 (Prevent Node Drag Interference) {: #prevent-node-drag-interference }

节点画布会处理拖动事件以进行画布平移和节点移动。小部件内部的交互元素必须阻止事件冒泡，并使用 `nodrag` / `nowheel` CSS 类：

```javascript
// On the outermost wrapper
const wrapper = document.createElement("div");
wrapper.className = "my-widget nodrag nowheel";

// On interactive child elements (textareas, sliders, etc.)
textarea.addEventListener("pointerdown", (e) => e.stopPropagation());
textarea.addEventListener("mousedown", (e) => e.stopPropagation());
```

### 防止键盘快捷键干扰 (Prevent Keyboard Shortcut Interference) {: #prevent-keyboard-shortcut-interference }

节点编辑器在画布级别绑定了键盘快捷键——例如按下 `Delete` 键会删除选中的节点。当小部件内的文本输入框获得焦点时，由于键盘事件会向上冒泡，这些快捷键仍然会被触发。请在 `keydown` 事件上阻止冒泡以隔离文本输入框：

```javascript
textarea.addEventListener("keydown", (e) => e.stopPropagation());
```

这可以防止用户在编辑文本时按 Delete 键误删节点，并阻止其他画布级快捷键（节点级别的复制、粘贴、撤销）干扰正常的文本编辑。

### 为文本输入覆盖 `user-select: none` (Override `user-select: none` for Text Inputs) {: #override-user-select-none-for-text-inputs }

小部件外层容器通常会设置 `user-select: none` 以防止拖动操作期间意外选中文本。这会级联影响到子元素并阻碍 `textarea` 编辑。请显式覆盖该样式：

```css
textarea {
  user-select: text;
  -webkit-user-select: text;
}
```

### 发送前克隆值 (Clone Values Before Emitting) {: #clone-values-before-emitting }

始终向 `onChange` 传递一份全新的副本，而不是内部状态的引用。否则框架与小部件会共享同一个对象，导致难以排查的隐蔽错误：

```javascript
onChange(localData.map((item) => ({ ...item })));
```

### 清理文档级事件监听器 (Clean Up Document-Level Listeners) {: #clean-up-document-level-listeners }

如果你在 `document` 上附加了监听器（例如用于拖放或点击外部关闭），请在清理函数中将其移除：

```javascript
document.addEventListener("pointerdown", onDocumentClick, true);

return () => {
  document.removeEventListener("pointerdown", onDocumentClick, true);
};
```

### 为列表项分配稳定的 ID (Assign Stable IDs to List Items) {: #assign-stable-ids-to-list-items }

在构建管理可重排列表的小部件（例如拖放式镜头编辑器）时，请为每个列表项分配一个与数组索引解耦的唯一 ID。如果没有稳定的 ID，由于小部件会从头重新渲染且元素标识与位置绑定，在拖放重排期间诸如文本字段内容之类的项属性可能会丢失。

```javascript
let nextItemId = 1;

function assignId(item) {
  if (!item.id) {
    item.id = `item-${nextItemId++}`;
  } else {
    const num = parseInt(item.id.replace("item-", ""), 10);
    if (!isNaN(num) && num >= nextItemId) {
      nextItemId = num + 1;
    }
  }
  return item;
}

// On initialization — preserve existing IDs from saved data
let items = value.map((v) => assignId({ ...v }));

// When adding new items
items.push(assignId({ name: "New Item", text: "" }));
```

该 ID 在重新排序、重新渲染以及通过 `onChange` 往返传递时均保持不变。显示名称（例如 "Shot1"、"Shot2"）可以根据视觉位置重新编号，而 `id` 保持稳定。

### 在 DOM 辅助函数中正确处理 `disabled` 属性 (Handle the `disabled` Attribute Correctly in DOM Helpers) {: #handle-the-disabled-attribute-correctly-in-dom-helpers }

如果你编写了根据属性对象创建元素的 DOM 辅助函数，请特别注意 `disabled` 属性。使用 `setAttribute("disabled", false)` **不会**移除禁用状态——只要该属性以任何形式存在，元素就会被禁用。请改为使用 DOM 属性 (`property`)：

```javascript
if (key === "disabled") {
  element.disabled = !!val;
}
```

### 在列表末尾显示拖放指示器 (Show Drop Indicators at End of List) {: #show-drop-indicators-at-end-of-list }

在实现拖放重排时，当拖动越过列表中的最后一项时，也必须显示放置目标指示器（例如蓝色边框）。常见做法是：当拖动位置低于所有项时，在最后一项上显示 `border-bottom`，而不是在并不存在的下一项上显示 `border-top`：

```javascript
if (dragOverIndex === items.length && item.index === lastIndex) {
  item.el.style.borderBottom = "2px solid #4a9eff";
} else if (item.index === dragOverIndex) {
  item.el.style.borderTop = "2px solid #4a9eff";
}
```

### 强制执行总计约束（最小/最大总和） (Enforce Aggregate Constraints (Min/Max Totals)) {: #enforce-aggregate-constraints-minmax-totals }

当列表项具有必须加总在某个范围内的数值（例如总时长 3–15 秒）时，请在两个方向上强制执行该约束：

- **上限 (Ceiling)：** 当总和将超过最大值时，禁用增加步进器和“添加”按钮。
- **下限 (Floor)：** 当减少任意项会导致总和低于最小值时，禁用减少步进器。
- **删除时自动补偿：** 当移除某一项会导致总和低于最小值时，增加最后一个剩余项的值以弥补差额。

```javascript
const MIN_TOTAL = 3;
const MAX_TOTAL = 15;

// Disable decrease if total would go below minimum
const wouldGoBelow = totalValue() - 1 < MIN_TOTAL;
const canDecrease = !disabled && item.value > MIN_VALUE && !wouldGoBelow;

// On delete — auto-compensate to maintain minimum total
trash.addEventListener("pointerdown", (e) => {
  e.stopPropagation();
  if (items.length <= 1) return;
  items.splice(index, 1);
  const total = totalValue();
  if (total < MIN_TOTAL) {
    const lastItem = items[items.length - 1];
    lastItem.value += MIN_TOTAL - total;
  }
  emitChange();
  render();
});
```

在状态栏中同时显示上下界，以便用户了解有效范围：`"8s (3–15s)"`。超出范围时以红色高亮显示。

## 示例：基于列表的编辑器小部件 (Example: List-Based Editor Widget) {: #example-list-based-editor-widget }

一种常见模式是管理结构化项列表的小部件，支持添加、删除、重排和内联编辑。关键实现细节如下：

- **稳定 ID：** 为每一项分配一个在重新排序和通过 `onChange` 往返传递后仍然保留的唯一 `id`。
- **拖放重排：** 在拖动控制柄上附加 `pointerdown`，创建浮动克隆以提供视觉反馈，通过 `pointermove` 跟踪插入位置，并在 `pointerup` 时完成重排。仅在放置完成后调用 `onChange`。在列表中间和末尾位置均显示放置指示器。
- **步进器控件：** 对于受约束的数值（例如时长 1–15 秒），使用 ▲/▼ 步进按钮代替下拉菜单。当按钮操作会违反约束（单项最小/最大值、所有项的最小/最大总和）时将其禁用。
- **总计约束：** 对所有项强制执行最小和最大总和限制。删除时自动补偿以维持下限（参见[强制执行总计约束](#enforce-aggregate-constraints-minmax-totals)）。
- **验证约束：** 通过禁用添加按钮和步进器箭头来强制执行限制（最大项数、最大总和值、最大文本长度），而不是静默忽略输入。
- **状态反馈：** 显示一个包含当前数量与限制对比的小型状态栏（例如 `"3 / 6 shots"`、`"8s (3–15s)"`），以便用户理解有效范围以及控件被禁用的原因。
- **文本输入隔离：** 在 `pointerdown`、`mousedown` 和 `keydown` 上阻止事件冒泡，以防止节点拖动和键盘快捷键干扰。仅在 `blur` 时触发 `onChange`。

```python
# Python side — list parameter with widget
self.add_parameter(
    Parameter(
        name="items",
        input_types=["list"],
        type="list",
        output_type="list",
        default_value=[{"name": "Item1", "duration": 2, "description": ""}],
        allowed_modes={ParameterMode.PROPERTY, ParameterMode.OUTPUT},
        traits={Widget(name="MyListEditor", library="My Library")},
    )
)
```

```javascript
// JS side — skeleton for a list editor widget
export default function MyListEditor(container, props) {
  const { value, onChange, disabled } = props;

  // Stable ID assignment
  let nextId = 1;
  function assignId(item) {
    if (!item.id) item.id = `item-${nextId++}`;
    return item;
  }

  let items = Array.isArray(value)
    ? value.map((v) => assignId({ ...v }))
    : [assignId({ name: "Item1", duration: 2, description: "" })];

  function emitChange() {
    if (!disabled && onChange) {
      onChange(items.map((item) => ({ ...item })));
    }
  }

  function render() {
    container.innerHTML = "";
    const wrapper = document.createElement("div");
    wrapper.className = "nodrag nowheel";

    items.forEach((item, index) => {
      // ... build item row with drag handle, stepper, textarea, trash ...

      // Text input — local update on input, emit on blur
      textarea.addEventListener("input", (e) => {
        items[index].description = e.target.value;
      });
      textarea.addEventListener("blur", () => {
        items[index].description = textarea.value;
        emitChange();
      });

      // Isolate text input from node-level events
      textarea.addEventListener("pointerdown", (e) => e.stopPropagation());
      textarea.addEventListener("mousedown", (e) => e.stopPropagation());
      textarea.addEventListener("keydown", (e) => e.stopPropagation());
    });

    container.appendChild(wrapper);
  }

  render();

  return () => { /* cleanup document-level listeners */ };
}
```

## 小部件测试台 (Widget Testbed) {: #widget-testbed }

**widget-testbed** 是一个独立的 React + Vite 应用程序，用于在完整的 Griptape Nodes 环境之外测试和开发自定义小部件组件。它提供了一个支持热重载的轻量级开发环境，让你能够快速迭代小部件的 UI 和行为。

### 用途 (Purpose) {: #purpose }

Griptape Nodes 的自定义小部件是管理自身 DOM 和状态的命令式 JavaScript 函数。widget-testbed 允许你：

- **快速原型设计**：在开发期间通过即时热重载测试小部件行为
- **隔离测试**：无需启动完整的 Griptape Nodes 应用程序即可开发小部件 UI/UX
- **状态管理验证**：测试复杂的状态转换和用户交互
- **跨小部件开发**：在不同小部件的测试之间轻松切换
- **调试 UI 问题**：在干净的环境中检查小部件的渲染输出和状态

### 何时使用 (When to Use) {: #when-to-use }

在以下情况下使用 widget-testbed：

- 从头创建新的自定义小部件组件
- 调试小部件行为问题（焦点丢失、拖放、事件处理）
- 测试小部件状态管理和 `onChange` 回调模式
- 在不受节点编辑器干扰的情况下验证小部件外观和布局
- 开发管理复杂内部状态的小部件（列表、编辑器、多步骤表单）

### 文件结构 (File Structure) {: #file-structure }

```
widget-testbed/
├── index.html              # Entry HTML with minimal styling
├── package.json            # Dependencies (React 19, Vite 6)
├── vite.config.js          # Vite configuration with React plugin
├── src/
│   ├── main.jsx            # React app entry point
│   ├── App.jsx             # Main test harness with controls
│   └── WidgetHost.jsx      # React wrapper for imperative widgets
└── node_modules/           # Dependencies
```

### 核心组件 (Key Components) {: #key-components }

#### WidgetHost.jsx {: #widgethostjsx }

`WidgetHost` 组件是一个 React 包装器，它使用与 Griptape Nodes 小部件相同的 `(container, props)` 签名来托管命令式小部件函数。它负责处理小部件的挂载、更新和卸载生命周期，同时防止不必要的重新渲染。

**主要特性：**

- **命令式小部件支持**：使用容器元素和 props 调用你的小部件函数
- **智能重新挂载**：仅当值从外部更改（例如点击 Reset 按钮）时才重新挂载小部件
- **onChange 来源区分**：跟踪更改是源于小部件内部还是父组件
- **清理管理**：在卸载或重新挂载时正确调用小部件的清理函数

**Props：**

| Prop       | 类型       | 说明                                                        |
| ---------- | ---------- | ----------------------------------------------------------- |
| `widgetFn` | `function` | 要渲染的小部件函数 `(container, props) => cleanup`          |
| `value`    | `any`      | 当前小部件值                                                |
| `onChange` | `function` | 小部件触发更改时的回调函数                                  |
| `disabled` | `boolean`  | 小部件是否应为只读状态（默认：`false`）                     |
| `height`   | `number`   | 建议高度，以像素为单位（默认：`0`）                         |

**实现模式：**

```javascript
import WidgetHost from "./WidgetHost";
import MyWidget from "../../path/to/widgets/MyWidget.js";

export default function App() {
  const [value, setValue] = useState(initialValue);
  const [disabled, setDisabled] = useState(false);

  return (
    <WidgetHost
      widgetFn={MyWidget}
      value={value}
      onChange={setValue}
      disabled={disabled}
    />
  );
}
```

#### App.jsx {: #appjsx }

主测试套件提供以下功能：

- **小部件挂载**：通过 `WidgetHost` 导入并渲染小部件
- **状态控制**：用于切换禁用 (`disabled`) 状态的复选框
- **调试面板**：当前小部件状态的 JSON 视图（通过复选框切换显示）
- **重置功能**：将小部件重置为初始状态的按钮
- **视觉布局**：契合 Griptape Nodes 视觉风格的简洁深色主题界面

### 测试小部件 (Testing a Widget) {: #testing-a-widget }

**1. 安装依赖：**

```bash
cd widget-testbed
npm install
```

**2. 更新 App.jsx 以导入你的小部件：**

```javascript
import MyWidget from "../../my-library/widgets/MyWidget.js";

const INITIAL_VALUE = { /* your initial state */ };

export default function App() {
  const [value, setValue] = useState(INITIAL_VALUE);
  const [disabled, setDisabled] = useState(false);
  const [showDebug, setShowDebug] = useState(true);

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 24 }}>
      <h1 style={{ fontSize: 18, fontWeight: 600, color: "#eee" }}>
        MyWidget Testbed
      </h1>

      <div style={{ display: "flex", gap: 12, alignItems: "center" }}>
        <label style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13 }}>
          <input
            type="checkbox"
            checked={disabled}
            onChange={(e) => setDisabled(e.target.checked)}
          />
          Disabled
        </label>
        <label style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13 }}>
          <input
            type="checkbox"
            checked={showDebug}
            onChange={(e) => setShowDebug(e.target.checked)}
          />
          Show JSON
        </label>
        <button
          onClick={() => setValue(INITIAL_VALUE)}
          style={{
            padding: "4px 12px",
            fontSize: 12,
            background: "#333",
            border: "1px solid #555",
            borderRadius: 4,
            color: "#ccc",
            cursor: "pointer",
          }}
        >
          Reset
        </button>
      </div>

      <div
        style={{
          border: "1px solid #333",
          borderRadius: 8,
          overflow: "hidden",
        }}
      >
        <WidgetHost
          widgetFn={MyWidget}
          value={value}
          onChange={setValue}
          disabled={disabled}
        />
      </div>

      {showDebug && (
        <pre
          style={{
            background: "#1a1a1a",
            border: "1px solid #333",
            borderRadius: 8,
            padding: 12,
            fontSize: 11,
            color: "#8c8",
            overflow: "auto",
            maxHeight: 300,
          }}
        >
          {JSON.stringify(value, null, 2)}
        </pre>
      )}
    </div>
  );
}
```

**3. 启动开发服务器：**

```bash
npm run dev
```

**4. 在浏览器中打开：**

访问 `http://localhost:5173`（或终端中显示的端口）。

### 开发工作流 (Development Workflow) {: #development-workflow }

**典型开发周期：**

1. **编写小部件代码**：创建或修改你的小部件 `.js` 文件
1. **更新测试台**：在 `App.jsx` 中导入该小部件
1. **运行开发服务器**：执行 `npm run dev` 开启热重载
1. **测试交互**：点击、输入、拖动并与小部件进行交互
1. **验证状态**：查看 JSON 调试面板以观察状态变化
1. **测试边界情况**：使用 Reset 按钮和 Disabled 开关测试边界情况
1. **迭代**：修改小部件代码并即时查看更新效果

**常见测试场景：**

- **焦点管理**：在文本字段中输入内容，确保在触发 `onChange` 时焦点不会丢失
- **拖放操作**：测试重新排序，确保列表项标识得以保留
- **状态转换**：添加/移除项，验证状态更新是否正确
- **禁用模式**：切换 `disabled` 开关，确保小部件变为只读状态
- **外部状态更改**：使用 Reset 按钮验证小部件能否正确处理外部更新
- **事件冒泡**：确保点击/拖动不会干扰父容器（使用 `nodrag` 类）
- **键盘快捷键**：测试 Delete、Ctrl+C 等按键不会触发节点级操作

### WidgetHost 模式详解 (WidgetHost Pattern Details) {: #widgethost-pattern-details }

`WidgetHost` 组件解决了一个关键问题：**防止小部件自身触发 `onChange` 时发生不必要的小部件重新挂载**。如果没有这一机制，小部件会在每次按键时被销毁并重建，从而丢失焦点和内部状态。

**工作原理：**

1. **基于标志的更改跟踪**：`isWidgetChangeRef` 跟踪当前更改是否源于小部件自身
1. **条件性重新挂载**：仅当 `value` 从外部发生更改（而非来自 `onChange`）时才重新挂载小部件
1. **稳定的 onChange 回调**：使用 `useCallback` 防止触发不必要的副作用 (`effect`)
1. **卸载时清理**：当小部件被销毁或值从外部更改时，调用小部件的清理函数

**核心实现：**

```javascript
const isWidgetChangeRef = useRef(false);

const stableOnChange = useCallback(
  (newValue) => {
    isWidgetChangeRef.current = true;  // Mark as widget-originated change
    onChange?.(newValue);
  },
  [onChange],
);

useEffect(() => {
  if (isWidgetChangeRef.current) {
    isWidgetChangeRef.current = false;  // Clear flag and skip re-mount
    return;
  }

  // External value change: re-mount widget
  const cleanup = widgetFn(container, { value, onChange: stableOnChange, disabled, height });
  return cleanup;
}, [widgetFn, value, disabled, height, stableOnChange]);
```

这一模式确保小部件在跨 `onChange` 调用期间维持其内部 DOM 和状态，防止焦点丢失及其他重新挂载问题。

### 最佳实践 (Best Practices) {: #best-practices }

**使用 widget-testbed 时：**

- **保持与生产环境一致的 props**：使用与 Griptape Nodes 相同的属性名称（`value`、`onChange`、`disabled`、`height`）
- **测试禁用状态**：始终验证你的小部件是否正确响应 `disabled` 属性
- **验证清理逻辑**：检查小部件的清理函数是否正确移除了事件监听器
- **测试边界情况**：使用 Reset 按钮测试小部件如何处理外部值更改
- **检查状态**：保持 JSON 调试面板可见，以便随时了解状态流转
- **测试键盘事件**：确保 `keydown` 上的 `stopPropagation` 能够阻止节点级快捷键
- **测试鼠标事件**：确保 `pointerdown`/`mousedown` 上的 `stopPropagation` 能够阻止节点拖动
- **验证克隆**：确认 `onChange` 接收的是克隆后的数据，而非内部状态的引用

**注意事项：**

- 不要将 `widget-testbed/` 提交到你的节点库仓库中（它只是一个开发工具）
- 不要在测试台中测试生产环境特有的功能（如节点连接、工作流执行）
- 不要假设测试台的行为与生产环境完全一致（最终务必在 Griptape Nodes 中进行实际测试）

### 示例：MultiShotEditor 测试台 (Example: MultiShotEditor Testbed) {: #example-multishoteditor-testbed }

当前的测试台配置用于测试来自 Kling 节点库的 `MultiShotEditor` 小部件：

```javascript
import MultiShotEditor from "../../kling/widgets/MultiShotEditor.js";

const INITIAL_SHOTS = [{ name: "Shot1", duration: 2, description: "" }];

export default function App() {
  const [shots, setShots] = useState(INITIAL_SHOTS);
  // ... controls and debug UI ...

  return (
    <WidgetHost
      widgetFn={MultiShotEditor}
      value={shots}
      onChange={setShots}
      disabled={disabled}
    />
  );
}
```

这展示了针对复杂小部件的测试台模式，该小部件管理一个支持拖放重排、添加/删除功能以及多个文本输入框的镜头对象数组。
