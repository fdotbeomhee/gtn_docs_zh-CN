# 工程配置与继承合并 (Projects)

**工程模板 (Project Template)** 是一套用于掌控物理资产如何被组织与落盘的顶层配置规范。它有机融合了 [写入场景 (Situations)](situations.md)、[逻辑目录 (Directories)](directories.md) 与 [环境变量 (Environment Variables)](environment.md)——画布上凡是涉及文件写入的每一个算子节点都会在底层咨询这套配置以决定资产归宿。

Griptape Nodes 出厂时常驻内置的默认模板，负责处理最通用的基础场景（例如将图像、音频等生成物统一存入工作空间下的 `outputs` 文件夹）。你可以通过自定义的工程文件自由重定向特定类型文件的归档路径、追加全新的物理存储目录（例如 `renders/4k`），或注入工程专属的定制环境变量。你**只需写下希望做出改变的差异项**即可；其余所有未提及的内容将自动无缝沿用出厂默认规范。

---

## 工程文件命名与存放规范 (The project file)

工作空间级别的工程定制规范集中记录在名为以下格式的文件中：

```text
griptape-nodes-project.yml
```

将其放置在你的工作空间物理根目录下。该文件为可选文件——若磁盘上不存在该文件，系统会自动应用出厂默认基准。

---

## 工程配置文件核心结构范例

```yaml
project_template_schema_version: "1.0.0"
name: "My Project"
description: "可选的工程业务说明文档"

directories:
  outputs:
    path_macro: "renders"       # 重写系统默认的 outputs 输出目录
  renders_4k:                   # 追加全新的逻辑目录
    path_macro: "renders/4k"

situations:
  save_node_output:             # 重写系统默认的渲染输出场景
    macro: "{outputs}/{workflow_name?:_}{file_name_base}{_index?:03}.{file_extension}"
  archive_render:               # 追加全新的写入场景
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

### 核心字段规格说明 (Fields reference)

| 字段名称 | 是否必填 | 规范与功能说明 |
| :--- | :--- | :--- |
| `project_template_schema_version` | 是 | 工程架构规范版本。其**主版本号 (Major)** 决定了继承合并的系统基准（详见下文架构版本章节）；新建工程默认采用最新版（`"1.0.0"`）。旧版规范（如 `"0.5.1"`）依然可以稳定加载在各自的历史基准之上。 |
| `name` | 是 | 在图形化界面与日志中呈现的人类可读工程名称。 |
| `description` | 否 | 阐述工程资产规格与用途的文本说明。 |
| `parent_project_path` | 否 | 声明父级工程 YAML 文件的路径；父级工程的完整合并模板将作为本工程的基底。详见下文父工程继承章节。 |
| `workspace_dir` | 否 | 显式指定该工程的工作空间根目录——**优先级最高的工作空间来源**。可为字符串或跨平台字典。该字段**不会被子工程继承**。详见下文。 |
| `libraries_dir` | 否 | 显式指定该工程安装与解析第三方算子库的物理根目录。可为字符串或跨平台字典。与工作空间不同，该字段**会被子工程递归继承**。 |
| `situations` | 否 | 场景覆盖与新场景追加字典。 |
| `directories` | 否 | 逻辑目录覆盖与新目录追加字典。 |
| `environment` | 否 | 自定义键值对环境变量字典。 |
| `file_extension_directories` | 否 | 按文件扩展名自动分流路由规则字典，详见 [按扩展名自动分流目录](file_extension_directories.md)。 |

### 场景配置细分项 (Situation fields)

以场景唯一名称作为键名：
- `macro`：生成物理文件路径的宏模板字符串（新建场景必填）；
- `policy`：包含 `on_collision`（碰撞冲突策略：`create_new`、`overwrite`、`fail`）与 `create_dirs`（是否自动递归创建中间目录：布尔值）（新建场景必填）；
- `fallback`：主场景解析失败时的容错兜底场景名称（可选）；
- `description`：人类可读的业务说明（可选）。

在**修改**已有场景时，仅需书写需要覆盖的字段即可；在**追加**新场景时，`macro` 与 `policy` 为必填项。

### 目录配置细分项 (Directory fields)

以逻辑短名称作为键名：
- `path_macro`：具体物理路径字符串（支持波浪号展开、宏插值与环境变量）或按操作系统分流的平台字典（新建目录必填）。

---

## 增量继承与字段级合并模型 (The merge model)

工程项目系统采用高度优雅的分层增量合并模型：

1. **System defaults (系统出厂基线)**：Griptape Nodes 内核随附的完备出厂工程模板，定义了所有的标准场景与基础目录，始终最先加载；
2. **Parent chain (父工程链，可选)**：当工程显式声明了 `parent_project_path` 时，系统会递归加载父工程的完整合并产物，并用其**替代**系统默认基线作为当前工程的底板；
3. **This project's overlay (当前工程差异层)**：当前 `griptape-nodes-project.yml` 中的内容，以增量方式**叠加合并 (Overlay)** 在上述底板之上。

合并表现遵循**增量追加与字段级覆盖**原则：
- **同名场景/目录**：仅覆盖你在当前 YAML 中显式指定的属性（例如只重写了 `macro`，而保留底板原有的 `policy` 策略）；新名称的场景/目录则无损并排追加；
- **环境变量与扩展名分流**：按键名逐一合并，同名键覆盖，新键追加；若显式将某个键的值设为 `null`，代表将其**墓碑化擦除 (Tombstone)**，彻底移除该项；
- **工程名称 (`name`)**：始终无条件采用当前工程 YAML 中声明的名称。

你永远无需机械复制或重复声明继承而来的内容，你的工程文件只需专注于记录差异。

---

## 父级工程继承机制 (Parent projects)

一个工程可以通过 `parent_project_path` 将另一个工程声明为其父级。父工程在完全解析其自身祖先链条后的最终成果，会成为当前子工程的坚实底座。

这使得团队可以在顶层统一维护一套全局标准配置（例如制片厂级统一的目录骨架、固定环境变量、核心审批场景），而各部门或具体剧集的分支工程只需轻量继承即可：

```yaml
project_template_schema_version: "1.0.0"
name: "Marketing Renders"
parent_project_path: "../team-base/griptape-nodes-project.yml"

# 仅需声明与父级工程不同的特异性差异项
directories:
  outputs:
    path_macro: "renders/marketing"
```

### 路径写法规范

- **相对路径 (推荐)**：如 `../team-base/griptape-nodes-project.yml`。相对路径始终基于**当前工程 YAML 所在的物理文件夹**进行解析。这使得整个项目工程树无论在不同团队成员的机器之间迁移、还是在不同操作系统之间流转，均能绝对保证链接有效；
- **绝对路径**：如 `/Users/alice/projects/team-base/griptape-nodes-project.yml`。硬编码本机路径，无法跨机器便携流转。

注意：`parent_project_path` **不支持宏插值替换**（大括号 `{...}` 语法在此处会被直接拦截拒绝），但支持波浪号 `~` 主目录展开与系统环境变量 `${VAR}` 插值。

### 继承与墓碑化移除 (Tombstones)

若希望彻底丢弃某个从父工程继承而来的目录或规则，而不是重写它，将其值显式设为 `null` 即可将其彻底抹除：

```yaml
directories:
  scratch: null   # 彻底擦除父工程中定义的 scratch 目录
```

### 循环引用防御与级联加载

- **防死锁环路拦截**：引擎在加载时会自动构建并遍历依赖有向图，严格禁止循环继承（如 A $\rightarrow$ B $\rightarrow$ A）。一旦检测到环路，会在子工程加载期直接报错拦截；
- **自动级联加载**：加载子工程时，引擎会自动沿链条递归加载所有祖先工程，无需手动单独在系统中逐个注册父工程。

---

## 环境变量展开与解析规则

在 `workspace_dir`、`libraries_dir` 与 `parent_project_path` 这三个核心路径字段中，路径的解析遵循严谨的三步决策：

1. **优先展开 `~` 与系统环境变量**：`~` 替换为用户家目录；`${NAME}` 替换为对应的环境变量；
2. **相对路径解析锚定**：若展开后仍为相对路径，统一基于**声明该字段的工程 YAML 文件所在的物理文件夹**进行绝对化解析；
3. **标准化路径**：消除多余斜杠并统一跨平台规范。

!!! warning "仅生效引擎启动前导出的系统环境变量"

    此处仅能读取启动 Griptape Nodes 前在终端、桌面快捷方式或操作系统中导出的环境变量。工程自身 `environment:` 代码块中定义的变量**绝不会参与此阶段的解析**——因为工程变量是在工程成功激活后才生效，如果工程变量能篡改工作空间路径，会导致路径语义依赖于当前恰巧打开的工程，引发灾难性状态混乱。

**引擎全局内置变量 `${GTN_DEFAULT_LIBRARIES_ROOT}`**：引擎在冷启动时会自动广播该变量，它指向引擎出厂默认的算子库物理根目录——通过在 `libraries_dir` 中引用该变量，可以优雅地让新建工程直接复用本机已经安装好的庞大标准算子库，免去二次重复下载。

---

## 工程自包含工作空间 (`workspace_dir`)

`workspace_dir` 用于将工作空间物理路径直接硬绑定。**它是优先级最高的工作空间来源**：超越一切本地映射、环境变量与全局默认值。

```yaml
# 相对路径：基于当前工程 YAML 所在的文件夹解析
workspace_dir: "./workspace"

# 跨平台自适应字典：
workspace_dir:
  darwin: "/Volumes/fast/ProjectA"
  windows: "D:/ProjectA"
  default: "./workspace"
```

现代 v1 工程在新建时默认写入 `workspace_dir: "./"`，确保工程生来就是绿色自包含的便携式资产单元。

**与普通字段的核心差异**：`workspace_dir` **不会被子工程通过合并模型继承**。它仅声明当前工程自身的落盘根基。

---

## 算子库独立目录 (`libraries_dir`) 与跨工程复用 {: #libraries-directory }

`libraries_dir` 用于将第三方算子库的存放目录与工作空间彻底解耦。它既可以是一个相对/绝对路径，也可以是跨平台字典：

```yaml
libraries_dir:
  darwin: "/Volumes/fast/shared-libraries"
  windows: "D:/shared-libraries"
  default: "./libraries"
```

### 继承与解析优先级

与 `workspace_dir` 截然不同，`libraries_dir` **具备天然的父子继承能力**！解析顺序如下（高优先级优先）：

1. 当前工程**自身显式声明**的 `libraries_dir`；
2. 沿父工程链回溯，距离当前工程**最近且显式声明了该字段的祖先工程**的目录配置（基于该祖先工程自身所在的物理路径解析）；
3. 全局回退：若全链条均未声明，默认回退至当前工作空间相对路径下的 `<workspace>/libraries` 目录。

这使得顶级父工程可以统一下载管理大模型与复杂算子库，麾下成百上千个衍生子工程无需任何额外配置，即可自动无缝共享同一套底层算子库资产。

---

## 校验与健康状态标识 (Validation status)

当引擎加载一个工程配置文件时，会对其赋予四种严谨的状态标识：

| 状态标识 | 语义说明与运行表现 |
| :--- | :--- |
| `GOOD` | 加载成功，语法完备，无任何潜在风险。 |
| `FLAWED` | 加载成功但存在次要警告（例如当前规范版本略落后于同主版本下的最新小版本），**依然可正常使用**。 |
| `UNUSABLE` | 存在阻断性致命错误（如格式损坏、必填字段缺失或路径无法解析），系统拒绝加载该工程并回退至系统默认基线。 |
| `MISSING` | 磁盘上找不到该工程文件。 |

---

## 系统默认配置基线 (The system defaults) {: #the-system-defaults }

系统默认基线预置定义了开箱即用的场景（Situations）与目录映射规则。详见 [场景配置深度参考 (Situations)](situations.md) 与 [目录映射完全参考 (Directories)](directories.md)。

---

## 架构规范版本演进 (Schema versions)

`project_template_schema_version` 遵循严格的语义化版本号 (SemVer) 规范。其**主版本号 (Major)** 锁定了该工程应当以哪个系统默认底板进行增量合并：

- **v0 (`0.x`)**：早期传统基线。文件存储路径以工作空间物理根目录为基准，默认不按扩展名细分子文件夹；
- **v1 (`1.x`)**：现代标准基线。输出路径具备工作流局部感知能力，输出资产默认通过 [按扩展名自动分流目录 (File Extension Directories)](file_extension_directories.md) 智能归档；且新建工程**默认完全自包含**（自动写入 `workspace_dir: ./"` 与 `libraries_dir: ./libraries`）。

### 版本的防突变安全承诺

在编辑器中常规保存工程时，版本号只会在**当前的主版本内向前自增小版本**（例如 `0.4.0` 升级为 `0.5.2`），**绝对不会在未经创作者授权的情况下跨越主版本号**！

跨主版本升级（例如从 0.x 升级为 1.x）是一项具有潜在路径变动影响的操作，必须由创作者在管理界面中显式点击 **Upgrade schema** 并在详细阅读变动弹窗后手动审批确认方可执行。
