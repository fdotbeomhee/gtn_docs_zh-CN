# 项目 (Projects) {: #projects }

项目模板 (project template) 是一套定义文件如何组织和保存的配置。它是每个节点在需要保存文件时都会查询的[场景策略 (situations)](situations.md)、[目录 (directories)](directories.md) 和[环境变量 (environment variables)](environment.md) 的组合。

默认情况下，Griptape Nodes 内置了一个处理常见情况的默认项目模板——将图像、音频和其他输出保存到工作区中的 `outputs` 文件夹。项目文件允许您修改其中的任何设置：重定向特定类型文件的保存位置、添加新的命名位置（如 `renders/4k`），或者注入特定于项目的环境变量。您只需写下想要修改的内容；其余所有设置将继续使用[默认场景策略](situations.md#default-situations)和[默认目录](directories.md#default-directories)。

## 项目文件 (The project file) {: #the-project-file }

工作区级别的自定义配置保存在名为以下名称的文件中：

```
griptape-nodes-project.yml
```

请将该文件放置在您的工作区目录中。它是可选的——如果不存在，则应用[系统默认配置](#the-system-defaults)。

## 项目文件结构 (Project file structure) {: #project-file-structure }

```yaml
project_template_schema_version: "1.0.0"
name: "My Project"
description: "Optional description"

directories:
  outputs:
    path_macro: "renders"       # override the outputs directory path
  renders_4k:                   # add a new directory
    path_macro: "renders/4k"

situations:
  save_node_output:             # override an existing situation
    macro: "{outputs}/{workflow_name?:_}{file_name_base}{_index?:03}.{file_extension}"
  archive_render:               # add a new situation
    macro: "{renders_4k}/{workflow_name?:_}{file_name_base}.{file_extension}"
    policy:
      on_collision: overwrite
      create_dirs: true

environment:
  PROJECT_CODENAME: "aurora"

file_extension_directories:
  png: "images"
  mp4: "{outputs}/videos"
```

### 字段参考 (Fields reference) {: #fields-reference }

| 字段                              | 是否必填 | 说明                                                                                                                                                                                                                                   |
| --------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `project_template_schema_version` | 是       | 项目的架构版本。其**主版本号 (major)** 用于选择默认配置的基线（请参阅[架构版本](#schema-versions)）；新项目默认按最新版本 (`"1.1.0"`) 创建。较旧的主版本（如 `"0.5.1"`）仍会基于其各自的基线加载。                                     |
| `name`                            | 是       | 此项目的易读名称                                                                                                                                                                                                                       |
| `description`                     | 否       | 可选的项目说明                                                                                                                                                                                                                         |
| `parent_project_path`             | 否       | 指向父项目 YAML 的路径；父项目合并后的模板将成为当前项目的基础模板。请参阅[父项目](#parent-projects)。                                                                                                                                 |
| `workspace_dir`                   | 否       | 此项目用作其工作区的目录；优先级最高的工作区来源。可以是字符串（绝对路径或相对于此 YAML 的路径）或按平台区分的映射。不会从父项目继承。请参阅[工作区目录](#workspace-directory)。                                                       |
| `libraries_dir`                   | 否       | 此项目安装和解析其节点库的目录。可以是字符串（绝对路径或相对于此 YAML 的路径）或按平台区分的映射。会沿着父项目链向下**继承**（与 `workspace_dir` 不同），因此子项目可以共享父项目的节点库。请参阅[节点库目录](#libraries-directory)。 |
| `situations`                      | 否       | 场景策略覆盖项与新增项的字典                                                                                                                                                                                                           |
| `directories`                     | 否       | 目录覆盖项与新增项的字典                                                                                                                                                                                                               |
| `environment`                     | 否       | 自定义键值对变量的字典                                                                                                                                                                                                                 |
| `file_extension_directories`      | 否       | 扩展名到文件夹的路由配置；请参阅[文件扩展名目录 (File Extension Directories)](file_extension_directories.md)                                                                                                                           |
| `provenance`                      | 否       | 针对每种类型的文件，溯源记录所保存的内容；请参阅[溯源设置 (Provenance settings)](customization.md#provenance-settings)                                                                                                                 |

### 场景策略字段 (Situation fields) {: #situation-fields }

`situations` 下的每个条目都以场景策略名称作为键名。您可以提供以下字段的任意子集：

| 字段                  | 新增时是否必填 | 说明                                             |
| --------------------- | -------------- | ------------------------------------------------ |
| `macro`               | 是             | 文件路径的宏模板字符串                           |
| `policy`              | 是             | 必须同时包含 `on_collision` 和 `create_dirs`     |
| `policy.on_collision` | 是             | 可选值之一：`create_new`、`overwrite`、`fail`    |
| `policy.create_dirs`  | 是             | 设为 `true` 时自动创建缺失的目录                 |
| `fallback`            | 否             | 当此场景策略失败时改用的另一个场景策略名称       |
| `description`         | 否             | 易读的说明文字                                   |

当*修改*现有场景策略时，您只需提供想要更改的字段。当*新增*场景策略时，`macro` 和 `policy` 为必填项。

### 目录字段 (Directory fields) {: #directory-fields }

`directories` 下的每个条目都以逻辑名称作为键名：

| 字段         | 新增时是否必填 | 说明                                                                                                                           |
| ------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `path_macro` | 是             | 路径字符串（可包含宏或环境变量引用），或按平台区分的映射。请参阅[目录 (Directories)](directories.md#per-platform-paths)。 |

## 合并模型 (The merge model) {: #the-merge-model }

项目系统采用分层合并模型：

1. **系统默认配置 (System defaults)** — Griptape Nodes 随附的完整内置项目模板。它定义了所有默认场景策略和目录，并且始终最先加载。

1. **父项目链 (Parent chain)**（可选） — 当项目声明了 `parent_project_path` 时，系统会递归加载父项目合并后的模板，并取代系统默认配置作为当前项目的基础模板 (base)。请参阅[父项目](#parent-projects)。

1. **当前项目的覆盖配置 (This project's overlay)** — 当前 `griptape-nodes-project.yml` 的内容。它会合并覆盖到上方解析出的基础模板*之上*。

合并行为是增量式的且精确到字段级别：

- 来自覆盖配置的场景策略和目录会合并到基础模板中。与基础模板中同名的覆盖场景策略仅会修改您指定的字段（例如仅修改宏，或仅修改冲突策略）。具有新名称的覆盖场景策略则会添加到基础模板旁边。
- 覆盖配置中的 `environment` 条目会覆盖基础模板中的同名键。新键则会被添加进去。
- `file_extension_directories` 条目与 `environment` 条目一样按单个键合并。将值设为 `null` 会以墓碑标记 (tombstone) 删除基础模板中的对应条目。
- `name` 字段始终取自当前项目的覆盖配置（必填）。

您永远无需重复编写继承而来的值。您的项目文件只需包含您想要更改的内容。

## 父项目 (Parent projects) {: #parent-projects }

一个项目可以将另一个项目声明为其父项目。父项目完全合并后的模板（在父项目解析完其*自身的*父项目链之后）将成为当前项目的基础模板，当前项目的覆盖配置则应用在其之上。这使您能够将共享的基础配置集中保存在一处（如团队统一的目录布局、固定的一组环境变量、自定义场景策略），并让派生项目直接继承它，而无需重复编写每个字段。

```yaml
project_template_schema_version: "1.0.0"
name: "Marketing Renders"
parent_project_path: "../team-base/griptape-nodes-project.yml"

# Only the diffs against the parent need to be listed.
directories:
  outputs:
    path_macro: "renders/marketing"
```

### 路径形式 (Path forms) {: #path-forms }

`parent_project_path` 接受两种形式：

| 形式     | 示例                                                         | 说明                                                                                                     |
| -------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| 相对路径 | `../team-base/griptape-nodes-project.yml`                    | 推荐使用。相对于*当前*项目 YAML 文件所在的目录进行解析，因此在跨计算机和跨操作系统迁移时链接依然有效。   |
| 绝对路径 | `/Users/alice/projects/team-base/griptape-nodes-project.yml` | 硬编码了单机路径；在本地可用，但无法随项目跨机迁移。                                                     |

`parent_project_path` 内部不会展开任何宏。诸如 `{workspace_dir}`、`{project_dir}` 和 `{outputs}` 之类的标记在此处不会被替换。宏只能用于 `path_macro` 和 `situations.*.macro` 字段。但 `~` 和环境变量*会*被展开——请参阅[路径值](#path-values-in-workspace_dir-libraries_dir-and-parent_project_path)。

### 继承与墓碑删除 (Inheritance and tombstones) {: #inheritance-and-tombstones }

父项目链会在合并前先行解析。孙项目 → 子项目 → 父项目 → 系统默认配置链条的组合方式，与工作区覆盖配置叠加到默认配置之上的方式完全相同：每一层的字段都会覆盖或扩展其下一层。

若要**移除 (drop)** 某个继承而来的条目而不是覆盖它，请将其值设置为 `null`：

```yaml
directories:
  scratch: null   # remove the parent's `scratch` directory entirely
```

显式设置 `parent_project_path: null` 会清除继承链接，使项目回退为以系统默认配置作为其基础模板。完全省略该字段则会沿用父项目链设置（通常您只需在每个子项目上显式设置 `parent_project_path`）。

基础模板*就是*系统默认配置的项目应完全省略 `parent_project_path`——不写该字段本身就代表“以系统默认配置为基础模板”，无需指向任何文件。仅当父项目是*另一个*项目文件时才设置该字段。这对于项目共享非常重要：在保存到共享或同步存储的项目文件中写入父路径会固化特定于某台机器的链接，导致在其他人的机器上无法解析，因此直接派生自默认配置的项目根本不应携带父路径。

### 父项目随子项目一起加载 (Parents load with their children) {: #parents-load-with-their-children }

您无需单独注册父项目。加载子项目会自动加载其继承链上的每一个项目，因此仅由 `parent_project_path` 引用的父项目也会成为引擎已知的项目，并与其子项目一起显示在项目列表中——即使您只打开了子项目或仅将 `project_file` 指向了子项目。

父项目是被*加载*而非被*永久添加*：它们不会写入您已保存的项目列表中，因此打开子项目不会在配置中永久堆积其祖先项目。如果您此前已经手动注册过该父项目，则会保留其原有的注册条目。

这一行为仅在子项目自身成功加载时发生。如果子项目不可用，或者您没有权限打开它，其继承链上的任何项目都不会留在项目列表中。

### 循环引用与缺失父项目 (Cycles and missing parents) {: #cycles-and-missing-parents }

引擎拒绝加载父项目链中存在循环引用的项目。无论是直接自引用、A → B → A 还是更长的循环，都会被捕获并作为正在加载的子项目上的验证错误报告出来。

无法读取或解析的父项目同样会作为子项目上的验证错误浮现。子项目不会静默降级为系统默认配置——加载会直接失败，以便让问题清晰可见。

### 跨计算机共享 (Sharing across machines) {: #sharing-across-machines }

只要使用相对路径引用父项目，并且父项目与子项目一起保存在工作区内部随包迁移，在一台计算机上打包压缩并在另一台计算机上解压的工作区就能保持父项目链接完好无损。绝对路径在跨计算机时会失效（因为主目录不同、盘符不同）；相对路径形式才是让父项目链具备可移植性的关键。

## `workspace_dir`、`libraries_dir` 和 `parent_project_path` 中的路径值 (Path values in `workspace_dir`, `libraries_dir`, and `parent_project_path`) {: #path-values-in-workspace_dir-libraries_dir-and-parent_project_path }

这三个字段都接受路径，并且都按以下完全相同的顺序读取和解析路径：

1. **首先展开 `~` 和环境变量。** `~` 会变成您的用户主目录，`${NAME}`（或在 Windows 上为 `%NAME%`）会被替换为该变量的值。
1. **展开后仍为相对路径的值**会相对于声明它的项目文件所在的目录进行解析，从而使该值能够随项目一起迁移。
1. 解析结果会进行规范化处理，因此指向同一个文件夹的两种不同写法会被视为同一个文件夹。

正是因为展开操作发生在*第一步*，以下写法才能正常工作：一旦填入 `STUDIO_LIBS`，`${STUDIO_LIBS}/griptape-libraries` 就会成为一个绝对路径，并被直接当作绝对路径处理，而不会被拼接到项目文件夹后面。

```yaml
libraries_dir: "${STUDIO_LIBS}/griptape-libraries"   # absolute once STUDIO_LIBS is set
workspace_dir: "~/Projects/marketing"                # your home directory
```

**哪些环境变量有效。** 仅限启动引擎时所携带的环境变量——即您的 shell、启动器或工作室流水线在 Griptape Nodes 启动前导出的变量。此处特意**不**查询项目自身的 `environment:` 块：那些变量是在项目*被激活*时才应用的，而此时上述路径字段早已解析完毕。如果项目自身的 `environment` 能够改变其工作区和节点库文件夹的含义，那么字段的含义就会取决于当时碰巧打开了哪个项目。

**不会展开 `{macro}` 标记。** `{workspace_dir}`、`{project_dir}`、`{outputs}` 以及任何其他宏标记都会被拒绝而不会被替换——引擎会报告该字段无法解析，而不是创建一个字面名称叫作 `{outputs}` 的文件夹。宏只能用于 `path_macro` 和 `situations.*.macro` 字段，因为宏需要针对运行时状态进行解析，而上述三个顶层路径字段不能依赖运行时状态。

**有一个变量始终可用：`${GTN_DEFAULT_LIBRARIES_ROOT}`。** 引擎会在启动时自动发布该变量，因此与上方的 `${STUDIO_LIBS}` 不同，它在任何计算机上都无需手动设置。它保存了节点库默认安装目录的绝对路径——即 `griptape-nodes init` 放置标准节点库的位置——这使得它成为将项目指向当前引擎现有节点库目录树（而无需重复下载第二份副本）的可移植方式：

```yaml
libraries_dir: "${GTN_DEFAULT_LIBRARIES_ROOT}/shared"
```

它不会跟随项目自身的 `libraries_dir`，因为后者正是读取它的字段。请参阅[引擎发布的变量 (Variables the engine publishes)](../configuration.md#variables-the-engine-publishes)。

在依赖环境变量之前，有三点需要了解：

- `%NAME%` **仅在 Windows 上**展开。若要编写在所有平台上都能工作的配置，请使用 `${NAME}` 或按平台区分的映射形式。
- 不带花括号的裸 `$NAME` 在此处**不是**变量。因为无法将它与诸如 `$Recycle.Bin` 之类的真实文件夹名称区分开，所以它会保持为字面量——请始终写成 `${NAME}`。
- 环境变量只有在每台计算机都定义了它时才能让路径具备可移植性。相对路径不需要这种额外约定，因此当目标文件夹随项目一起迁移时，请优先使用相对路径。

### 无法解析的路径会被视为错误 (A path that cannot be resolved is an error) {: #a-path-that-cannot-be-resolved-is-an-error }

**省略**这些字段中的任何一个始终是允许的——项目只需回退到下一个配置来源（父项目的值、引擎配置、全局默认值）。但如果某个字段*已经填写*却无法解析出有效路径，说明该项目请求了当前计算机无法提供的资源，此时引擎不会静默将其替换为其他位置。**该项目将加载失败**，状态报告为 [`UNUSABLE`](#validation-status)，并在验证问题列表中指明具体的字段、行号和原因。任何将其列为父项目的子项目也会一并失败，并报告指向其 `parent_project_path` 的问题。

以下三种情况会触发此错误：

- 当未设置 `STUDIO_LIBS` 时使用了 `${STUDIO_LIBS}/libraries` —— 不会创建字面名为 `${STUDIO_LIBS}` 的文件夹。
- 使用了 `{outputs}/libraries` 或任何其他 `{macro}` 标记。
- 使用了按平台区分的映射，但既没有当前操作系统对应的条目，也没有设置 `default`。

最后一种情况值得提前规划，而添加 `default` 就是解决方法。仅指定了 `windows` 的映射没有说明使用 Linux 的团队成员应该使用什么路径，因此在他们的机器上直接报告加载失败比盲目猜测更稳妥：

```yaml
libraries_dir:
  windows: "D:/shared-libraries"      # the fast local volume, Windows only
  default: "./libraries"              # everyone else: beside the project
```

这种失败是刻意设计为显式报错的，因为静默回退的后果更糟：如果一个锁定了 `${STUDIO_LIBS}` 的共享项目对每个未设置该变量的团队成员都静默回退加载，就会在他们从未选择过的位置悄悄下载安装第二份所有节点库的副本。请设置对应的环境变量、添加 `default` 分支，或者移除该字段。

## 工作区目录 (Workspace directory) {: #workspace-directory }

可选的 `workspace_dir` 字段指定了此项目用作其[工作区 (workspace)](workspace.md) 的目录。设置后，它是**最高优先级**的工作区来源——会覆盖单用户的 `project_workspaces` 映射、`GTN_CONFIG_WORKSPACE_DIRECTORY` 环境变量、项目邻近配置、父项目继承以及全局默认值。

当您创建一个 **v1** 项目时，创建 UI 会向其中写入 `workspace_dir: "./"`，从而使其成为自包含项目：工作区直接解析为该项目自身的文件夹。它仍然是一个普通的可选字段——清空它（或将其设为 `null`）即可回退为从父项目继承工作区或使用全局默认值。**v0** 项目不会默认写入 `workspace_dir`。（引擎的默认模板本身在所有主版本中都将 `workspace_dir` 保持为未设置状态；`./` 是在创建项目时写入的，并非继承自默认模板。）

该值接受两种形式之一：

```yaml
# A string: absolute, or relative to this project file's directory.
workspace_dir: "./workspace"

# Or a per-platform mapping with optional linux / darwin / windows / default keys.
workspace_dir:
  darwin: "/Volumes/fast/ProjectA"
  windows: "D:/ProjectA"
  default: "./workspace"
```

相对路径相对于*当前*项目 YAML 文件所在的目录进行解析——与 `parent_project_path` 使用的规则相同——因此相对路径值可以随项目跨计算机和跨操作系统迁移。`~` 和环境变量会被展开（请参阅[路径值](#path-values-in-workspace_dir-libraries_dir-and-parent_project_path)）。原始值会原样保存，仅在工作区解析时才解析为绝对路径；保存时绝不会将其改写为绝对路径。目标目录中不需要包含 `griptape_nodes_config.json`；空目录也是完全合法的。

对于按平台区分的形式，引擎会选择与当前平台匹配的条目。当未设置当前平台的键时，会回退到 `default`。如果既未设置当前平台的键也未设置 `default`，则该项目无法在该平台上加载——请参阅[无法解析的路径会被视为错误](#a-path-that-cannot-be-resolved-is-an-error)。否则，解析出的值会作为最高优先级来源传入[工作区解析 (Workspace resolution)](workspace.md#workspace-resolution)。

与大多数其他字段不同，`workspace_dir` **不会**通过合并模型从父项目继承。它描述的是当前项目自己的工作区，仅取自当前项目自身的覆盖配置——子项目不会在合并模板时采用父项目的 `workspace_dir`。（跨项目的工作区继承由工作区解析阶梯中的父项目链步骤单独处理，而不是由模板合并模型处理。）设置 `workspace_dir: null` 或省略该字段都会使该项目保持为未声明工作区的状态。

## 节点库目录 (Libraries directory) {: #libraries-directory }

可选的 `libraries_dir` 字段指定了此项目安装和解析其节点库的目录，与工作区解耦。使用它可以让一组相关的项目共享同一个节点库安装位置——节点库只需下载一次，指向同一目录的每个项目都会直接复用它，而无需重复下载。

该值接受两种形式之一：

```yaml
# A string: absolute, or relative to this project file's directory.
libraries_dir: "./libraries"

# Or a per-platform mapping with optional linux / darwin / windows / default keys.
libraries_dir:
  darwin: "/Volumes/fast/shared-libraries"
  windows: "D:/shared-libraries"
  default: "./libraries"
```

相对路径相对于*当前*项目 YAML 文件所在的目录进行解析——与 `parent_project_path` 和 `workspace_dir` 使用的规则相同——因此相对路径值可以随项目跨计算机迁移。`~` 和环境变量会被展开（请参阅[路径值](#path-values-in-workspace_dir-libraries_dir-and-parent_project_path)）。原始值会原样保存，仅在解析时才转换为绝对路径；保存时绝不会将其改写为绝对路径。对于按平台区分的形式，引擎会选择与当前平台匹配的条目，未设置时回退到 `default`；如果两者均未提供，该项目将无法在该平台上加载（请参阅[无法解析的路径会被视为错误](#a-path-that-cannot-be-resolved-is-an-error)）。

### 继承与解析顺序 (Inheritance and resolution) {: #inheritance-and-resolution }

`libraries_dir` 按以下顺序解析，**优先级从高到低**：

1. 项目**自身的** `libraries_dir` 字段。
1. 沿着[父项目链](#parent-projects)向上查找，最近一个声明了 `libraries_dir` 的祖先项目——并相对于**该祖先项目所在的**目录进行解析。正是这一机制让子项目能够采用父项目的节点库目录树。
1. 如果整个继承链上均未声明任何值：节点库将回退为使用相对于工作区的 `libraries_directory` 配置值（默认为 `libraries`，即 `<workspace>/libraries`）。请参阅[引擎配置 (Configuration)](../configuration.md#separating-libraries-from-the-workspace)。

这是它**与 `workspace_dir` 的关键区别**：`workspace_dir` 绝不从父项目继承，而 `libraries_dir` **会从父项目继承**。自身未声明 `libraries_dir` 的子项目会采用最近一个声明了该字段的祖先项目的值（只有*显式声明*的值才可被继承——未设置该字段的父项目不会提供任何值，查找会继续向上跨过它）。这就是为什么创建项目的 UI 会在**顶层**项目（其父模板为系统默认配置）中写入 `libraries_dir: "./libraries"`，而在创建子项目时将其留空：顶层项目显式声明了一个可被继承的节点库根目录，其下的每个子项目默认都会共享该根目录。子项目仍然可以声明自己的 `libraries_dir` 以退出共享，或者设置 `libraries_dir: null` 以通过墓碑标记屏蔽继承的值并回退到相对于工作区的默认位置。

与 `workspace_dir` 一样，`libraries_dir` 也**不是通过模板合并继承的 (not merge-inherited)**：它仅取自当前项目自身的覆盖配置，子项目不会通过[合并模型](#the-merge-model)获取基础模板的值。跨项目继承是由上方的解析顺序（遍历父项目链）处理的，而不是由模板合并处理的。

### 查看路径的最终解析结果 (Seeing where the paths ended up) {: #seeing-where-the-paths-ended-up }

由于最终路径可能来自上述三个来源中的任何一个，您无需自己手动推算。`ListProjectTemplatesRequest` 会将每个项目最终生效的 `workspace_dir` 和 `libraries_root` 作为绝对路径报告出来，其解析方式与激活该项目时的解析方式完全一致——包括从父项目继承的结果，因此父项目及其子项目会显示相同的节点库根目录。

对于从文件成功加载的每一个项目，这两个字段都会正常报告；仅当某个条目没有对应的项目文件（即系统默认配置）或加载失败时，它们才为 `null`。它们绝不会因为解析中途放弃而变为 `null`：声明的路径无法解析的项目根本不会被加载。

## 验证状态 (Validation status) {: #validation-status }

加载项目文件时，它会获得以下四种状态之一：

| 状态       | 含义                                                                       |
| ---------- | -------------------------------------------------------------------------- |
| `GOOD`     | 已加载且完全有效                                                           |
| `FLAWED`   | 已加载但带有警告（例如落后于其主版本的最新次要版本）——仍然可以正常使用     |
| `UNUSABLE` | 存在阻止该模板被使用的错误                                                 |
| `MISSING`  | 未找到该项目文件                                                           |

当项目文件处于 `UNUSABLE` 或 `MISSING` 状态时，Griptape Nodes 会回退为使用系统默认配置。您可以检查具体的验证问题（包含字段路径和行号）以诊断错误原因。

## 系统默认配置 (The system defaults) {: #the-system-defaults }

系统默认配置开箱即用地定义了标准的场景策略和目录。完整详情请参阅[场景策略 (Situations)](situations.md) 和[目录 (Directories)](directories.md)。

## 架构版本 (Schema versions) {: #schema-versions }

`project_template_schema_version` 按[语义化版本 (semantic version)](https://semver.org) 进行读取；其**主版本号 (major)** 决定了该项目合并到哪个默认配置基线之上。这使得新主版本可以在默认配置中引入破坏性更改，同时让现有项目继续保持编写它们时所依据的行为：

- **v0 (`0.x`)** — 旧版基线。文件保存目标默认相对于工作区根目录，且默认不会按文件类型路由到子文件夹中。
- **v1 (`1.x`)** — 当前基线。文件保存目标相对于当前工作流所在目录，输出文件通过[文件扩展名目录 (file-extension directories)](file_extension_directories.md) 进行路由，且新建项目**默认是自包含的**——创建 UI 会在新建的 v1 项目中写入 [`workspace_dir`](#workspace-directory): `./`，使其将工作区解析为其自身的文件夹（该字段只是一个普通的、可移除的覆盖项，并未硬编码在默认模板中）。新建的**顶层** v1 项目还会写入 [`libraries_dir`](#libraries-directory): `./libraries`，以便其子项目可以继承并共享其节点库目录树。新建项目默认按 `1.1.0` 创建。

项目始终合并到**其自身主版本号**对应的基线之上，因此打开旧主版本的项目绝不会静默改变其目录布局。

### 保存与版本号自动前滚 (Saving and version roll-forward) {: #saving-and-version-roll-forward }

保存项目会将其版本号前滚到**其自身主版本内的**最新版本（属于增量式兼容更新——例如 `0.4.0` 项目在保存时会变为 `0.5.2`）。保存操作绝不会跨越主版本号：v0 项目绝不会被静默转换为 v1，因为那会改变其文件的保存位置。落后于其所属主版本最新版本的项目在加载时会带有 `FLAWED` 警告（但仍然完全可用）。

### 跨主版本升级 (Upgrading across a major) {: #upgrading-across-a-major }

将项目迁移到新的主版本是**显式且由用户主动触发的**（在 GUI 中对应[管理项目 (Manage Projects)](gui_guide.md) 中的“Upgrade schema”操作）。升级会将项目的基准重置为新主版本的默认配置：只有您显式覆盖过的值会保留下来；其余所有设置都会采用新的默认值。这是一项**破坏性 (breaking)** 更改——项目最终生效的工作区、节点库和文件位置都可能随之改变——这也是它绝不会自动发生的原因。
