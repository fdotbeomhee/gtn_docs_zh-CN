# 测试版功能 (Beta Features) {: #beta-features }

测试版功能 (Beta features) 是尚未准备好向所有人默认开启的新功能。您可以开启它们以便提前体验，也可以随时将其关闭。它们在编辑器设置中的 **Beta Features** 页面集中管理。

![Beta Features](images/beta_features.png)

## 开启或关闭测试版功能 (Turning a beta feature on or off) {: #turning-a-beta-feature-on-or-off }

打开编辑器顶部栏的 **Settings** 菜单，选择 **All Settings**，然后点击左侧列表底部的 **Beta Features**。每个功能都会列出一句简短的说明，指出它改变了什么以及作用于何处，并带有一个用于开启或关闭它的开关。您的选择会与其他设置一起保存，因此下次打开编辑器时仍保持不变。

功能按其来源分组：

- **Editor** 功能会改变编辑器的外观或行为。
- **Engine** 功能会改变后台的运行方式，例如工作流的执行方式。它们来自您当前连接的引擎，因此不同引擎和不同引擎版本之间的列表可能会有所不同。

节点库也可以提供测试版功能。这些功能会列在 **Engine** 组中，紧邻引擎自身的功能。它们通常会在该节点库的节点上添加或修改某些内容，具体改动会在其说明中指出。当加载该节点库时它们就会出现，移除该节点库时则会消失。

若要将所有项目恢复为标准行为，请点击 **Reset all**。每个功能都会恢复为其默认设置（几乎总是关闭状态）。

### 一次性关闭所有测试版功能 (Turning all beta features off at once) {: #turning-all-beta-features-off-at-once }

**Enable beta features** 开关可以一步关闭所有测试版功能，包括编辑器、引擎和节点库功能。您可以在 **Beta Features** 页面顶部以及点击编辑器顶部栏中的烧瓶图标后打开的弹出面板中找到它。

关闭此总开关不会遗忘您此前的单项选择。每个功能仍保留您为其设置的开关状态，重新打开总开关即可全部恢复。当总开关处于关闭状态时，每一个测试版功能都会被关闭，包括少数默认开启的功能。当出现意外行为且您希望排除测试版功能的影响、又不想逐个修改每项开关时，可以使用此总开关。

### 画布上已有的节点 (Nodes already on the canvas) {: #nodes-already-on-the-canvas }

在节点上添加或隐藏设置的节点库功能，会在您开启或关闭该功能后新添加的节点上显示变化。画布上已有的节点会保留创建它们时的设置。若要更新已有节点，请刷新该节点、将其删除后重新添加，或者保存并重新打开工作流。

### 当开关无法修改时 (When a toggle can't be changed) {: #when-a-toggle-cant-be-changed }

当您自身设置之外的配置决定了某项功能的值时，对应的开关会变灰禁用。当项目、工作区或环境变量设置了该功能时就会出现这种情况。开关下方的提示会说明具体是由哪一项设置的。请在对应位置修改或移除该值，即可恢复在此页面上控制该功能。

## 测试版功能的使用须知 (What to expect from a beta feature) {: #what-to-expect-from-a-beta-feature }

- **测试版功能可能会发生变化或被移除。** 每一项功能都会在几个月内转正成为 Griptape Nodes 的标准功能，或者被移除。届时，它会从此页面消失，且您为它保存的开关选择将不再产生任何影响。
- **无论开启与否，您的工作流都是安全的。** 测试版功能绝不会改变工作流文件中保存的数据格式。无论某项功能是开启还是关闭，工作流都以完全相同的方式打开，因此您可以与开启了不同测试版功能的人正常共享工作流。
- **可能存在未打磨完善之处。** 如果某处行为出现异常，关闭该功能即可恢复标准行为。

## 不通过编辑器设置测试版功能 (Setting beta features without the editor) {: #setting-beta-features-without-the-editor }

您的选择保存在 `griptape_nodes_config.json` 文件的 `beta_features` 部分中，以每项功能的 ID 作为键名：

```json
{
    "beta_features": {
        "canvas_toolbar_placement_button": true
    }
}
```

节点库功能保存在 `library_beta_features` 中，位于将空格和标点符号替换为下划线的小写节点库名称键下。例如，对于名为“Acme Image Tools”的节点库：

```json
{
    "library_beta_features": {
        "acme_image_tools": {
            "sharpen_after_upscale": true
        }
    }
}
```

只有布尔值 `true` 或 `false` 有效。任何其他值（例如 `"yes"`）都会被忽略，并在引擎日志中记录一条警告，同时该功能将使用其默认设置。此处的配置错误绝不会影响您的其他设置。

**Enable beta features** 开关保存在同一个 `beta_features` 部分中的 `enabled` 键下。只有设置为 `false` 才会关闭所有功能。如果省略该键或将其设置为任何其他值，则每项功能都遵循其自身的设置：

```json
{
    "beta_features": {
        "enabled": false
    }
}
```

您也可以使用环境变量为单次会话开启某项功能。将功能 ID 以全大写形式放在 `GTN_CONFIG_BETA_FEATURES__` 之后：

```bash
GTN_CONFIG_BETA_FEATURES__PARALLEL_BRANCH_RESOLUTION=true gtn
```

对于节点库功能，请使用 `GTN_CONFIG_LIBRARY_BETA_FEATURES__`，后跟全大写的节点库键名、两个下划线以及功能 ID：

```bash
GTN_CONFIG_LIBRARY_BETA_FEATURES__ACME_IMAGE_TOOLS__SHARPEN_AFTER_UPSCALE=true gtn
```

若要为单次会话关闭所有测试版功能：

```bash
GTN_CONFIG_BETA_FEATURES__ENABLED=false gtn
```

上方使用的功能和节点库名称均为示例。若要为您正在构建的节点库添加测试版功能，请参阅[编写节点库 (Authoring Libraries)](../../development/custom_nodes/authoring_libraries.md#beta-features)。有关配置文件和环境变量的加载方式，请参阅[引擎配置 (Engine Configuration)](../configuration.md)。
