# 管理看板 (Admin Dashboard) {: #admin-dashboard }

Admin Dashboard（管理看板）是内置于 Griptape Nodes 编辑器中的管理界面。组织所有者使用它来签发和管理许可证密钥、将用户划入访问组、控制每位用户可访问的节点库、节点、模型和项目，并根据所属套餐设置积分预算以及审计积分消耗去向。

## 适用对象 {: #who-can-use-it }

Admin Dashboard 通过 Griptape Cloud 管理**您所拥有的组织**。它仅在您**使用 Griptape Cloud 账号登录**时可用。

在桌面应用程序中，这意味着该看板仅对通过 **Login or Sign-Up** 登录的用户显示，而不会对通过许可证密钥激活的席位显示。许可证激活（请参阅[使用管理服务器 (Using the Admin Server)](using_the_admin_server.md)）创建的会话背后没有云端账号：这些用户是被管理的席位，**Admin Dashboard** 菜单项绝不会对他们显示。当您的当前活动组织并非您所拥有时，该菜单项也会隐藏。

如果您拥有多个组织，看板顶部栏中的组织切换器可让您在它们之间切换；您绝无法切换到非您所有的组织。

## 打开管理看板 {: #opening-the-admin-dashboard }

在桌面应用程序中，打开右上角的个人资料菜单（显示您姓名的按钮）并选择 **Admin Dashboard**。

![包含 Admin Dashboard 项的桌面应用个人资料菜单](../assets/img/enterprise/admin_dashboard-open_menu.png)

看板会在独立于编辑器的单独窗口中打开，方便您在处理日常工作的同时并行管理许可证。再次选择 **Admin Dashboard** 会聚焦到现有窗口。关闭该窗口不会影响编辑器。

!!! note "Web 编辑器中同样可用"

    Griptape Nodes Web 编辑器中提供相同的看板：打开左下角的用户菜单并选择 **Admin Dashboard**。在 Web 编辑器中，它会替换编辑器视图，点击顶部栏中的 **Back to Editor** 链接即可返回工作流。

看板包含：

- **顶部栏**：包含 **Back to Editor** 链接、当前活动组织（或组织切换器）以及已登录用户。
- **侧边栏**：包含 **License Keys**、**Access Groups** 和 **Permission Editor** 部分，如果您的组织套餐包含相应功能，还会显示 **Spend & Budgets** 和 **Usage Audit**。
- **Dashboard Settings 菜单**：固定在侧边栏底部，提供新手引导指南和本文档的链接。

### 欢迎对话框 {: #the-welcome-dialog }

首次访问时，欢迎对话框会汇总已分配的许可证、权限模板和活动会话。它还提供三个“Get Started”快捷入口：

1. **为每位用户创建许可证密钥。** 为每个席位生成唯一密钥并发送给用户；用户将其粘贴到 Griptape 中即可激活访问权限。
1. **将许可证密钥集合创建为访问组。** 按部门或项目对密钥分组，然后将权限模板分配给整个组。
1. **按项目自定义权限。** 构建可在整个工作室范围或按项目控制访问权限的权限模板。

勾选 **Don't show this again** 可永久关闭该对话框；您可以随时通过 **Dashboard Settings → Onboarding Guide** 重新打开它。

## 许可证密钥 (License Keys) {: #license-keys }

**License Keys** 部分是看板的首页。您在此处发放席位：每位用户一个许可证密钥，以令牌形式交付给用户并粘贴到桌面应用程序中（用户端激活流程请参阅[使用管理服务器 (Using the Admin Server)](using_the_admin_server.md)）。

![包含统计栏和许可证表格的 License Keys 部分](../assets/img/enterprise/admin_dashboard-license_keys.png)

### 统计栏 {: #the-stats-bar }

顶部的四个磁贴汇总了组织概况：

| 磁贴                     | 显示内容                               | 点击动作               |
| ------------------------ | -------------------------------------- | ---------------------- |
| **Assigned Licenses**    | 许可证密钥总数，以及已吊销的数量。     | 无                     |
| **Permission Templates** | 模板总数，以及已分配的数量。           | 无                     |
| **Sessions**             | 活动会话数，以及可用会话数。           | 打开 Sessions 模态框。 |
| **API Keys**             | API 密钥总数，以及处于活动状态的数量。 | 打开 API Keys 模态框。 |

### 许可证表格 {: #the-license-table }

每一行代表一个许可证密钥，包含：

- **Name**：通常为所属的用户或席位名称。
- **License Type**：`Interactive`（使用编辑器的真人用户）或 `Headless`（自动化或无人值守使用）。
- **Status**：`Active`、`Revoked` 或 `Expired`。
- **Access Groups**：该密钥所属组的行内多选框。选中多行时，更改该值将同时应用到所有选中行。
- **Permissions**：弹出框列出适用于该密钥的所有权限模板，包括直接分配的模板和通过访问组继承的模板。继承项会标明来源组。可直接在此处移除模板。
- **Actions**：Edit（编辑）、Reissue token（重新签发令牌）、Revoke（吊销）和 Delete（删除）。

表格上方的工具栏提供搜索框、状态过滤器和 **+ Create License Key** 按钮。点击列标题可排序；列宽可自由调整。

### 创建许可证密钥 {: #creating-license-keys }

点击 **+ Create License Key**。对话框接受以下输入：

- **License Name(s)**：一个或多个名称。添加多个名称可一步批量创建多个密钥，每个名称对应一个密钥。
- **License Type**：`Interactive` 或 `Headless`。创建后**不可更改**。
- **Expiration Date**：必填；必须介于即日起 1 至 730 天之间。
- **Access Groups**：可选，将新密钥添加到现有组中。

![Create License Key 对话框](../assets/img/enterprise/admin_dashboard-create_license.png)

创建成功后，对话框会**仅展示一次**每个许可证令牌。请复制令牌并交付给用户。之后将无法再次查看。如果遗失令牌，请使用 **Reissue** 生成替代令牌。

![创建密钥后的一次性许可证令牌对话框](../assets/img/enterprise/admin_dashboard-license_token.png)

### 管理许可证密钥 {: #managing-license-keys }

- **Edit**：重命名密钥并更改其访问组成员身份。
- **Reissue token**：为同一许可证生成替代令牌。该令牌仅显示一次。
- **Revoke**：释放该密钥现有的会话并阻止该令牌分配新会话。只有处于活动状态的密钥才能被吊销或重新签发。
- **Delete**：永久删除该密钥。此操作无法撤销。

### 会话 (Sessions) {: #sessions }

点击 **Sessions** 磁贴可打开 Sessions 模态框。它列出了组织的会话，包括会话 ID、持有该会话的许可证密钥、状态、过期时间和创建时间，并支持按状态过滤。在此处您可以：

- **Release**（释放）会话，支持配置宽限期，从而为其他用户腾出席位。
- **Delete**（删除）会话记录。

![列出活动会话的 Sessions 模态框](../assets/img/enterprise/admin_dashboard-sessions.png)

### API 密钥 (API Keys) {: #api-keys }

点击 **API Keys** 磁贴可打开 API Keys 模态框，用于管理组织的 Griptape Cloud API 密钥。例如，[管理服务器 (Admin Server)](admin_server.md) 就需要使用一个密钥。密钥值仅显示一次，请立即复制。您也可以删除不再需要的密钥。

![API Keys 模态框](../assets/img/enterprise/admin_dashboard-api_keys.png)

## 访问组 (Access Groups) {: #access-groups }

访问组按部门、团队或影视项目（Show）汇集许可证密钥，以便对整个集合统一管理权限。分配给访问组的权限模板将应用于组内的每一个许可证密钥。

![Access Groups 部分](../assets/img/enterprise/admin_dashboard-access_groups.png)

每一行代表一个访问组，包含：

- **Access Group Name**
- **License Keys**：组内密钥的行内多选框。
- **Permissions**：分配给该组的自定义模板和 Griptape 托管模板的行内多选框。Griptape 托管模板带有 Managed 徽章。

使用 **+ Add New Access Group** 创建访问组，指定名称并可选择配置初始许可证密钥和权限模板。可在各行中编辑或删除访问组；删除访问组不会删除其中的许可证密钥。

## 支出与预算 (Spend & Budgets) {: #spend-budgets }

!!! note "包含该功能的套餐"

    **Spend & Budgets** 包含在 Enterprise（企业版）套餐中。在其他套餐中，它不会显示在侧边栏中。

**Spend & Budgets** 用于设定组织在 AI 模型上消耗积分的上限。预算（Budget）是针对组织的某一部分（例如某个影视项目、片段序列、艺术家的许可证密钥或某个部门）在特定周期（例如一个月）内设定的积分限额。

Griptape Cloud 会在模型运行**之前**检查涵盖该调用的所有预算。如果该调用会导致某个带有 **Hard Limit**（硬限额）的预算超出限额，调用将被拒绝，不会产生扣费，且运行会在该节点停止。艺术家可以看到是哪个预算拦截了运行；请参阅[预算拦截时艺术家看到的提示](#what-artists-see-when-a-budget-stops-them)。

### 概览 {: #the-overview }

![Spend & Budgets 概览卡片](../assets/img/enterprise/admin_dashboard-spend_overview.png)

| 卡片                             | 显示内容                                                                                                                                                                                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Org Balance**                  | 组织剩余可用的积分余额。                                                                                                                                                                                                                                                  |
| **Monthly Limits**               | 组织的月度总上限（请参阅[组织全局上限](#organization-wide-caps)）及其是否在余额范围内。其下方分别独立汇总项目、访问组、许可证密钥以及 Fallback Budget 的月度限额。高于总上限的汇总会标记为 **above cap**，因为总上限会先一步阻止支出。只有当某类别设有月度限额时才会显示该行。 |
| **Budgets Past Alert Threshold** | 已超过各自告警阈值但尚未达到限额的预算数量。点击箭头可列出这些预算。                                                                                                                                                                                                      |
| **Budget Exhausted**             | 已达到限额的预算数量。点击箭头可列出这些预算。                                                                                                                                                                                                                            |
| **Purchase History**             | 组织最近一次积分购买记录及购买时间。                                                                                                                                                                                                                                      |

**Monthly Limits** 仅统计月度预算，因为余额是按月消耗的。它将四项总计分开显示，是因为单次调用会同时计入其所属项目、许可证密钥和访问组，若将它们相加会导致重复计算。项目总计仅包含顶层项目，因为子项目的支出已包含在其父项目中。

### 预算表格 {: #the-budget-table }

![Spend & Budgets 页面，Organization 部分位于项目上方，包含组织全局上限和 Fallback Budget](../assets/img/enterprise/admin_dashboard-spend_budgets.png)

预算分为四个部分：**Organization**、**Projects**、**License Keys** 和 **Access Groups**。每一行显示：

- **Scope**：预算名称。子项目的预算嵌套在其父项目下方。
- **Spent**：进度条、已用限额百分比以及当前周期的已支出金额。一旦支出超过预算的告警阈值，会出现铃铛图标（请参阅[告警阈值](#alert-thresholds)）。子项目的支出包含在其父项目中。
- **Limit**：该周期内允许支出的最高金额。
- **Enforcement**：**Hard Limit** 或 **Soft Limit**（见下文）。
- **Period**：支出重置的周期频率。
- **Resets In**：距离当前周期结束、支出清零的剩余时间。

表格上方的筛选标签可按部分、按状态（**Past alert threshold**、**Reached 100%**、**Hard Limit**、**Soft Limit**）或按 **Favourites**（收藏）与 **Frozen**（冻结）预算进行过滤。**Total Spent** 是组织的总支出金额。它来自您的积分历史记录，而非将各行相加，因为单次调用会同时计入其所属项目、许可证密钥和访问组。由于取自积分历史记录，它还会排除使用您自带供应商密钥（own provider keys）的调用，而表格各行则会包含这些调用（请参阅[计入预算的调用范围](#what-counts-toward-a-budget)）。搜索框可匹配名称、金额和周期，也支持类似 `over 80%` 的查询。

要编辑、收藏、冻结或删除预算，请将鼠标悬停在对应行上并点击 **⋮**。

### 预算可涵盖的范围 {: #what-a-budget-can-cover }

创建预算时，您需要选择其 **Scope Type**（范围类型）：

- **Organization**：组织的所有支出，无论来自哪个项目、密钥或访问组。请参阅[组织全局上限](#organization-wide-caps)。
- **Projects**：某个项目及其下属的所有内容。先选择一个引擎；系统会列出其项目，供您选择任意层级的项目。针对影视项目（Show）的预算涵盖其中的所有序列（Sequence）和镜头（Shot），您还可以为内部的序列添加独立预算，它们在表格中会嵌套在该影视项目下方。
- **License Keys**：单个许可证密钥的所有支出，无论其在哪个项目中工作。
- **Access Groups**：访问组内各许可证密钥产生的所有支出。同时属于两个组的密钥会同时计入这两个组，因此 **Access Groups** 部分不显示汇总金额。

单次调用通常受多个预算管辖，例如它所属的序列、影视项目、艺术家的密钥以及艺术家所在的部门。**涵盖该调用的每一个硬限额（Hard Limit）预算都必须有剩余额度**，因此最严格的那个预算起决定作用。

### Organization 部分 {: #the-organization-section }

**Organization** 部分位于表格最上方，在 **Projects** 之上。它包含您的组织全局上限和 Fallback Budget（兜底预算）。

#### 组织全局上限 {: #organization-wide-caps }

组织全局上限限制组织的所有支出，无论来自哪个项目、密钥或访问组。可通过 **+ Create Budget** 并选择 **Organization** 范围类型来创建，或者在尚未设置时点击 Organization 部分中的 **Add organization budget** 创建。每个周期类型可以设置一个上限，因此日度上限可以与月度上限同时运行。月度上限即为 **Monthly Limits** 卡片所显示的数值。全局上限不会取代 [Fallback Budget](#the-fallback-budget)：项目预算之外的支出会同时计入这两者。

#### Fallback Budget {: #the-fallback-budget }

每个组织都有一个 **Fallback Budget**，列在 Organization 部分的最后一行。当任何人首次打开组织的预算页面（例如在 Spend & Budgets 中）时，Griptape Cloud 会自动创建它；在此之前，项目预算之外的支出不受限制。它用于限制未被任何项目预算涵盖的支出，包括未携带项目信息的调用，或 Griptape Cloud 无法读取其项目详情的调用。它是一个 **Hard Limit**（硬限额），因此一旦此类支出达到当前周期的限额，这些调用就会停止，直到您提高限额或周期重置。新组织的 Fallback Budget 初始为每月 $100。如果您此前已设置过限额，则会保留原限额。您可以更改其限额和周期、将其切换为 **Soft Limit** 或将其冻结，但不能将其删除。

其他预算不会分担 Fallback Budget 的这部分支出。没有项目的调用，或所属项目没有自身预算的调用，会同时计入 Fallback Budget 以及涵盖它的每一个组织全局预算、许可证密钥预算或访问组预算，其中任何一个预算都可以阻止该调用。因此，如果您的组织不为项目设置预算，即使组织全局上限仍有充裕额度，Fallback Budget 也会限制这些工作。为避免这种情况，请为项目设置独立预算，或提高 Fallback Budget 的限额。

### 创建预算 {: #creating-a-budget }

点击 **+ Create Budget**。

![为 Comp 访问组填写每月 $7,000 预算的 Create New Budget 对话框](../assets/img/enterprise/admin_dashboard-create_budget.png)

- **Scope Type**，然后选择它所涵盖的项目、许可证密钥或访问组。**Organization** 预算无需选择具体对象：它涵盖所有支出。范围在创建后不可更改。
- **Name**：预算在表格中以及拦截艺术家时所显示消息中的名称。默认使用所选范围的名称。
- **Set Budget Limit**：该周期的限额（以美元为单位）。
- **Freeze Budget Limit**：请参阅[冻结预算](#freezing-a-budget)。
- **Limit Enforcement**：
    - **Hard Limit**：会超出限额的调用将不会运行。
    - **Soft Limit**：超出限额后调用仍继续运行，该行会显示已达到限额。适用于只想监控支出而不中断任何人工作的场景。
- **Period**：**Daily**、**Weekly**、**Monthly**、**Yearly** 或 **Lifetime**。周期在日历边界的 UTC 午夜开始；每周从星期一开始。Lifetime（终身）预算永不重置。
- **Alert Thresholds**：限额百分比（75% 至 100% 之间），达到该比例以及达到 100% 时会向组织所有者发送电子邮件（见下文）。

#### 告警阈值 {: #alert-thresholds }

预算的告警阈值显示在 **Spent** 列中。进度条在阈值位置有一个标记，一旦支出超过该阈值，进度条就会变为琥珀色，并在百分比旁边显示一个铃铛图标。将鼠标悬停在铃铛上可查看阈值提示，例如 `"Spend has passed this budget's 90% alert threshold."`。设有多个阈值的预算使用最低的那个阈值。达到 100% 时，整个进度条变为红色，铃铛图标消失。**Past alert threshold** 标签和 **Budgets Past Alert Threshold** 卡片会列出所有显示铃铛图标的预算。

![超过告警阈值的预算：标记之后的进度条变为琥珀色并出现铃铛图标](../assets/img/enterprise/admin_dashboard-alert_threshold.png)

当预算超过阈值时，组织所有者会收到一封电子邮件。这包括因编辑（例如下调限额）而直接进入已超阈值状态的预算。无论您选择了什么阈值、也无论限额是硬限额还是软限额，每个预算在达到 100% 时都会发送电子邮件；此外，拒绝了调用的 **Hard Limit** 预算如果尚未发送过 100% 邮件，也会立即发送。同一时刻跨越多个阈值时，仅针对最高阈值发送一封邮件；在同一周期内稍后跨越更高阈值时，会再发送一封邮件。将限额重新上调至阈值以上会重置该阈值，再次跨越时会发送新的电子邮件。

!!! note "谁会收到告警邮件"

    告警邮件仅发送给组织所有者（即创建该组织的账号）。无法发送给其他人，也无法按预算单独设置收件人。

### 冻结预算 {: #freezing-a-budget }

冻结预算会立即停止其管辖下的所有工作，无论剩余多少额度。可用于暂停某个影视项目或紧急止住失控的支出。从该行的 **⋮** 菜单中选择 **Freeze**，或者在创建或编辑预算时勾选 **Freeze Budget Limit**。该行会变暗并显示 **Frozen** 徽章。选择 **Unfreeze** 可恢复允许工作；限额和已支出金额保持不变。

![已冻结的序列预算，行变暗并带有 Frozen 徽章](../assets/img/enterprise/admin_dashboard-frozen_budget.png)

### 计入预算的调用范围 {: #what-counts-toward-a-budget }

每个预算都会统计两类调用：

- 使用组织的 **Griptape 积分**支付的调用。
- 使用组织自带的供应商 API 密钥但经过 Griptape Cloud 转发的调用。

使用自带密钥的调用按 Griptape 对该模型的定价进行折算（与使用积分时的计价相同），因此它消耗预算的速度会比供应商自身账单所体现的更快。如果自带密钥调用的模型在 Griptape 中没有定价，则按 $0 计入。**Hard Limit** 预算或已冻结的预算会像拦截积分调用一样拦截自带密钥的调用。

直接从引擎发送到供应商、未经过 Griptape Cloud 的调用不计入预算。没有设置项可以更改预算所统计的调用范围。

### 预算拦截时艺术家看到的提示 {: #what-artists-see-when-a-budget-stops-them }

当预算拒绝调用时，节点会失败且运行在该处停止。画布顶部会横跨显示一条 **Run blocked** 提示栏，指出被拦截的节点名称以及拦截它的每一个预算名称，例如：

> Budget stopped this run. 'Hero Plate Upscale' was blocked by the budget "Storm Approach". Contact your Griptape administrator.

当预算拦截智能体回复时，智能体聊天窗口也会显示类似的消息。被拒绝的调用不会产生任何费用。若要让工作继续，请提高预算限额、解除冻结或等待周期重置。关于艺术家端看到的界面表现，请参阅[运行工作流](../guides/editor/running_workflows.md#when-a-budget-stops-a-run)和[智能体指南](../guides/agent/index.md#when-a-budget-stops-a-reply)。

## 用量审计 (Usage Audit) {: #usage-audit }

!!! note "包含该功能的套餐"

    **Usage Audit** 包含在 Professional（专业版）和 Enterprise（企业版）套餐中。在其他套餐中，它不会显示在侧边栏中。

**Usage Audit** 展示组织积分的消耗去向，帮助您了解哪些影视项目、艺术家和模型正在产生支出，并据此制定匹配的预算。

![Usage Audit 概览](../assets/img/enterprise/admin_dashboard-usage_audit.png)

### 选择日期范围 {: #choosing-the-dates }

页面打开时默认显示最近 30 天。点击 **Date Range** 卡片中的按钮（页面打开时显示为 **Last 30 days**）可选择其他日期范围：选择一个快捷范围（**Last 1 day**、**Last 30 days**、**Last 90 days** 或 **This month**）会立即生效，或者自行设置起止日期后点击 **Apply**。页面上的每个图表和总计均使用该日期范围。

![Usage Audit 日期范围选择器](../assets/img/enterprise/admin_dashboard-usage_date_range.png)

### 选项卡 {: #the-tabs }

- **Overview**：所选范围内的总支出，按项目、许可证密钥、访问组和模型供应商划分的支出，以及各类调用（图像、视频、3D、文本）的次数。
- **Projects**：从列表中选择一个项目，查看其随时间变化的支出、所使用的模型以及相对于预算的执行情况。列表的嵌套结构与您的项目结构一致，超过预算告警阈值的项目会带有警告图标。
- **License Keys**：同上，按许可证密钥查看。
- **Access Groups**：同上，按访问组查看。同时属于两个组的密钥会同时计入两个组，因此各组总计相加可能超过组织的实际总支出。
- **Per Model**：按模型供应商划分的支出，以及每个供应商内部按模型划分的支出。

![显示某部电影长片的支出及其预算的 Projects 选项卡](../assets/img/enterprise/admin_dashboard-usage_audit_projects.png)

### 导出用量 {: #exporting-usage }

点击 **Export** 可下载所选日期范围内的每一条支出记录（每次调用一行），用于生成您自己的报表。

![包含 CSV 和 JSON Lines 格式的 Export 菜单](../assets/img/enterprise/admin_dashboard-usage_export.png)

- **Format**：适用于电子表格的 **CSV**，或适用于脚本处理的 **JSON Lines**。
- **Tags**：哪些标签作为列导出，例如 `project`。除非取消勾选，否则默认包含全部标签。

导出文件包含图表所排除的使用自带供应商账号的调用以及被拒绝的调用。文件在服务器端生成，因此您可以关闭菜单或离开页面；准备就绪后会有通知提供下载链接。

## 权限编辑器 (Permission Editor) {: #permission-editor }

Permission Editor 是您编写**权限模板 (permission templates)** 的地方：权限模板是决定许可证密钥被允许执行哪些操作的具名策略。模板可分配给访问组或直接分配给单个许可证密钥；密钥的有效权限是分配给它的所有模板的组合，且显式拒绝（Deny）始终优先于允许（Allow）。

![包含模板列表和模板详情面板的 Permission Editor](../assets/img/enterprise/admin_dashboard-permission_editor.png)

### 模板列表 {: #template-list }

左侧面板在两个选项卡中列出模板：

- **Admin**：由您组织的管理员编写的模板。可完全编辑。
- **Griptape (read-only)**：由 Griptape 编写和维护的模板。您可以将它们附加到访问组或许可证密钥并审计其内容，但不能修改它们。

搜索框可同时过滤这两个选项卡。点击 **+ Create Template** 打开创建对话框。

### 创建模板 {: #creating-a-template }

创建对话框要求填写：

- **Template Name**
- **Authoring mode**：
    - **Permission Builder**：使用下文介绍的可视化构建器配置权限。这是推荐模式。
    - **Raw Cedar**：创建后在 [Cedar](https://www.cedarpolicy.com/) 编辑器中手写策略。原生 Cedar 模板不支持可视化构建器。
- **Scope**（仅构建器模式）：**Studio-wide** 或 **Project-scoped**（见下文）。

![Create Permission Template 对话框](../assets/img/enterprise/admin_dashboard-create_template.png)

### 权限构建器 {: #the-permission-builder }

选择一个构建器模板会打开其详情面板，面板自上而下组织如下：

#### 范围 (Scope) {: #scope }

模板分为两种范围：

- **Studio-wide**：在整个工作室范围内生效，适用于使用该许可证的所有场景。
- **Project-scoped**：关联到引擎上的特定项目模板。其策略语句仅在引擎工作于该项目或其父级项目链中时生效。

范围行还可选择一个 **Engine**。连接引擎会加载一份包含其已安装节点库、项目模板、模型和模型供应商的清单。该清单用于填充构建器的选择器，以便您按名称选择资源。项目范围（Project-scoped）的模板还需要从引擎的项目模板中选择一个 **Linked project**。

#### 默认访问策略 (Default access) {: #default-access }

模板的基础安全姿态决定了未显式配置的任何项目会如何处理：

- **Exploration (Allow all)**：默认允许所有操作；您只需拒绝特定项。适用于前期视觉开发（look-development）和研发（R&D）。
- **Production (Deny All)**：默认拒绝所有操作；您只需允许特定项。适用于进入正式制作的影视项目的锁定姿态。

如果之后切换基础姿态，针对单项权限所做的显式选择仍会保留其原有含义。

#### 分配给 (Assign to) {: #assign-to }

将模板附加到**访问组**和/或直接附加到单个**许可证密钥**。通过访问组进行的分配会覆盖组内的每一个密钥。

#### 权限列表 (Permissions) {: #permissions }

权限列表是按类别分组的能力目录。每一行都可以设置为 **Allow** 或 **Deny**，或者保留为 **Default** 以遵循基础姿态；大多数行还可以**限定到特定资源**（例如仅拒绝某些特定节点库，而非全部拒绝）：

| 类别           | 能力项                                                                    | 控制内容                                                                         | 可限定范围         |
| -------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------ |
| **Libraries**  | Use libraries                                                             | 加载节点库。                                                                     | 特定节点库         |
| **Libraries**  | Use libraries by lifecycle stage                                          | 加载处于特定生命周期阶段（`STABLE`、`BETA`、`ALPHA`、`LABS`、`DEPRECATED`）的库。 | 生命周期阶段       |
| **Nodes**      | Use nodes by lifecycle stage                                              | 使用处于特定生命周期阶段的节点。                                                 | 生命周期阶段       |
| **Nodes**      | Use nodes that run arbitrary code                                         | 节点库声明将其标记为可执行任意 Python 代码的节点。                               | 不可限定范围       |
| **Projects**   | Use projects                                                              | 加载和激活项目。                                                                 | 特定项目           |
| **Models**     | Use model providers                                                       | 某供应商旗下的所有模型。被拒绝的模型会从模型选择器中过滤掉并阻止调用；节点仍可创建。 | 特定供应商         |
| **Models**     | Use model families                                                        | 特定模型家族（如 Claude 4、GPT-4）中的模型。选择器过滤和调用拦截机制与供应商相同。 | 特定模型家族       |
| **Models**     | Use specific models                                                       | 按 ID 指定的单个模型。同样执行选择器过滤和调用拦截。                             | 特定模型           |
| **Video**      | Use video codecs                                                          | 按编解码器读写视频（例如 `h264`、`hevc`、`prores`）。                            | 特定编解码器       |
| **Provenance** | Record image provenance, Record video provenance, Record audio provenance | 保存的每个图像、视频或音频文件如何记录其生成来源信息。这些行有各自的选项；请参阅[溯源 (Provenance)](#provenance)。 | 不可限定范围       |

当某个模板与应用于同一批许可证密钥的另一个模板或访问组发生冲突时，受影响的行会显示警告，列出发生冲突的模板和密钥名称。例如，一个模板可能允许某项能力，而所分配访问组的模板却拒绝该能力。拒绝（Deny）始终优先。

![显示基础姿态、分配对象和权限列表的构建器模板](../assets/img/enterprise/admin_dashboard-permission_builder.png)

#### 溯源 (Provenance) {: #provenance }

!!! note "包含该功能的套餐"

    **Provenance** 行面向可创建和编辑权限模板的 Enterprise（企业版）套餐。Professional（专业版）也包含[产物溯源 (artifact provenance)](../guides/provenance.md)，但它是通过 **Manage Projects** 中的 **Provenance** 卡片按项目进行设置的；请参阅[溯源 (Provenance)](../guides/projects/gui_guide.md#provenance)。

当套餐包含[产物溯源](../guides/provenance.md)功能时，节点通过 Griptape Nodes 保存的每个产物都会获得一条溯源记录，默认情况下该记录保存完整的工作流。目前这涵盖了图像、视频和音频；请参阅[哪些内容会生成记录](../guides/provenance.md#what-gets-a-record)。**Provenance** 行允许您减少记录的内容。每种文件类型各有一行（**Record image provenance**、**Record video provenance** 和 **Record audio provenance**），每行有三个选项：

- **Full workflow**：记录生成每个文件的节点及其设置、所用的源输入文件，以及完整的工作流。这会使记录保持套餐和项目所设定的状态，不会向模板添加额外限制。
- **Producing node only**：仅记录生成该文件的节点、其设置以及所用的源输入文件，不记录整个工作流。
- **Off**：不为此类文件记录任何溯源信息。

![Provenance 类别：图像溯源设为 Producing node only，视频和音频设为 Full workflow](../assets/img/enterprise/admin_dashboard-permission_editor-provenance.png)

这些行的基准为 **Full workflow**，且只能向下收紧：

- **没有 Allow（允许）选项。** 溯源功能随套餐提供，如果套餐本身不包含该功能，任何模板都无法将其开启。
- **Production (Deny All) 不会将其关闭。** 设为 **Production (Deny All)** 的模板仍会使溯源保持套餐所设定的状态。若要停止记录，请将这些行设为 **Off**。
- **限制会叠加。** 当多个模板作用于同一个许可证密钥时，每种文件类型取最低的选项：如果一个模板设为 **Producing node only**，另一个模板设为 **Off**，则最终结果为 **Off**。
- **项目无法更改它。** 一旦任意一行低于 **Full workflow**，项目自身的[溯源设置](../guides/projects/customization.md#provenance-settings)将被忽略，且所有文件类型均以 **Full workflow** 为起点进行扣减。没有位置存放记录的项目（例如基于 0.x 模板的项目）随后将无法保存需要溯源记录的文件。当所有行都保持为 **Full workflow** 时，模板不添加任何规则，各项目自身的设置正常生效。

将全部三行设为 **Off** 会完全停止生成溯源记录。**Project-scoped**（项目范围）模板仅在引擎工作于该项目或继承自该项目的子项目时限制溯源。它的行同样会阻止所有项目自身的设置生效，因此处于该模板范围之外的项目会按 **Full workflow** 进行记录。

溯源记录受到限制的保存操作仍然会正常保存文件本身。只是溯源记录变小，或者不写入记录。

#### 编译后的 Cedar 策略 {: #compiled-cedar }

构建器会将您的选择编译为 [Cedar](https://www.cedarpolicy.com/) 策略语句。Griptape Nodes 会在各个授权检查点评估这些语句。**Compiled Cedar Policy** 部分默认折叠，展开后显示上次保存时生成的 Cedar 代码。详情请参阅 [Cedar 策略 (Cedar Policies)](cedar_policies.md)。

### 原生 Cedar 模板 {: #raw-cedar-templates }

以 **Raw Cedar** 模式创建的模板会跳过构建器，直接提供带有语法校验的 Cedar 编辑器。存在语法错误的模板无法保存。语法校验不会对照引擎的 Cedar Schema 检查动作（Action）或属性名称，因此请仔细核对。编辑器上方的只读语句摘要会按语句拆解策略，并具备相同的 **Assign to** 控件。新建的原生模板默认以 `permit(principal, action, resource);`（允许所有操作）开头，与构建器的 Exploration 默认姿态一致。

当能力目录无法涵盖您所需的规则时，请编写原生模板。[Cedar 策略 (Cedar Policies)](cedar_policies.md) 详细记录了语句可匹配的检查点、资源属性和上下文事实，并附有完整示例。

### Griptape 托管模板 {: #griptape-managed-templates }

在 **Griptape (read-only)** 选项卡中选择模板会显示其描述、逐条语句的权限拆解以及完整的 Cedar 源码。托管模板不可编辑或删除。您只能将其附加到访问组和许可证密钥，或从中移除。

## 整体协作流程 {: #how-it-fits-together }

典型的部署实施流程如下：

1. 在 Permission Editor 中**创建权限模板**。例如，为研发创建一个“Exploration”模板，并创建一个仅允许已批准节点库和模型供应商的锁定版“Production”模板。
1. 为每个团队或影视项目**创建访问组**，并为每个组分配适当的模板。
1. **为每位用户创建一个许可证密钥**，将每个密钥加入相应的访问组，并将令牌发送给对应的用户。
1. 用户将令牌粘贴到桌面应用程序中以**激活**席位。本地私有化部署使用[管理服务器 (Admin Server)](admin_server.md)。通过许可证激活的用户仅能使用编辑器；Admin Dashboard 绝不会对他们显示。
1. 在 License Keys 部分监控和管理席位。查看活动**会话 (sessions)**、**释放 (release)** 卡住的会话、**重新签发 (reissue)** 遗失的令牌，并在人员离职时**吊销 (revoke)** 密钥。
1. 如果您的套餐包含相应功能，可在 [Spend & Budgets](#spend-budgets) 中为每个影视项目、密钥或部门**设置预算**，并在 [Usage Audit](#usage-audit) 中查看积分消耗去向。
