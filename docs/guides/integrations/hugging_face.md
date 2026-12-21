# 使用 Hugging Face 的节点设置指南 (Setup for Nodes that use Hugging Face) {: #setup-for-nodes-that-use-hugging-face }

## 账户与令牌创建 (Account and Token Creation) {: #account-and-token-creation }

本指南将引导您完成注册 Hugging Face 账户、创建访问令牌 (Access Token) 以及安装 Griptape Nodes 所需模型的全过程。

!!! info

    如果您已经拥有账户，请直接跳至[步骤 2](#2-create-an-access-token)

### 1. 在 Hugging Face 上创建新账户 {: #1-create-a-new-account-on-hugging-face }

1. 访问 [https://huggingface.co/](https://huggingface.co/)
1. 点击右上角的 **Sign Up**
1. 完成人机验证步骤

<p align="center">
    <img src="../assets/huggingface_00_MainPage.png" alt="HF Site" width="500"/>
  </p>

<p align="center">
    <img src="../assets/huggingface_01_signup.png" alt="Signup" width="300"/>
  </p>

### 2. 创建访问令牌 (Create an Access Token) {: #2-create-an-access-token }

1. 进入您的账户设置

1. 登录您的 Hugging Face 账户

1. 点击右上角的个人头像图标

1. 从下拉菜单中选择 **Settings**（或直接访问 [Settings](https://huggingface.co/settings/profile/)）

    <p align="center">
    <img src="../assets/huggingface_02_Settings.png" alt="Settings" width="500"/>
    </p>

!!! warning "需要验证电子邮箱"

    如果您在创建令牌期间遇到问题，请确保您已验证电子邮箱地址。请先完成邮箱验证流程，然后再继续。

1. 在设置菜单中导航至 **Access Tokens**

<p align="center">
  <img src="../assets/huggingface_03_AccessTokens.png" alt="Access Tokens" width="500"/>
</p>

1. 点击右上区域的 **Create new token**

1. 选择 **Read** 作为所需的访问令牌类型

<p align="center">
  <img src="../assets/huggingface_04_TokenRead.png" alt="Token Read" width="500"/>
</p>

1. 为您的令牌指定一个描述性名称（例如 GriptapeNodes）
1. 点击 **Create Token**。这会弹出一个显示新令牌的窗口。请仔细阅读并理解其中的提示信息；这是您唯一一次能够查看或复制此密钥的机会。

<p align="center">
  <img src="../assets/huggingface_05_SaveToken.png" alt="Save Token" width="400"/>
</p>

1. 复制并安全地保存您的令牌
1. 点击 **Done** 关闭令牌窗口。

!!! danger "安全提示"

    建议将此令牌保存在密码管理器或加密备忘录应用中，以便日后查找并确保其安全。

    您的访问令牌是向 Hugging Face 服务发起请求时的个人身份凭证。切勿与任何人分享，并注意避免在屏幕截图、视频录制或屏幕共享期间将其暴露出来。

    请像对待信用卡号一样妥善保管它。

## 安装所需文件 (Install Required Files) {: #install-required-files }

获得与账户关联的令牌后，您就可以安装 Hugging Face CLI（命令行界面），以便从命令行与 Hugging Face 交互。

### 1. 安装 Hugging Face CLI {: #1-install-the-hugging-face-cli }

打开终端并运行：

```bash
pip install -U "huggingface_hub[cli]"
```

欲了解更多信息，请访问[官方 CLI 文档](https://huggingface.co/docs/huggingface_hub/main/en/guides/cli)。

### 2. 使用您的令牌登录 {: #2-login-with-your-token }

在终端中，使用您刚才创建的访问令牌进行身份验证：

```bash
huggingface-cli login
```

系统会提示您输入令牌。

### 3. 按需安装模型 (Install Models as Required) {: #3-install-models-as-required }

每个 Hugging Face 节点都设计为与特定模型配合使用。有些节点仅支持单一模型，而另一些节点则兼容多个模型选项。下表列出了各个节点可使用的模型：

| 节点              | 兼容模型                   |
| ----------------- | -------------------------- |
| SPAN Upscale      | 4x-ClearRealityV1.pth      |
| Flux              | FLUX.1-dev, FLUX.1-schnell |
| Flux Post Upscale | FLUX.1-dev, FLUX.1-schnell |

## 模型安装注意事项 (Model Installation Considerations) {: #model-installation-considerations }

您有两种模型安装方案可供选择，具体取决于您的工作流需求、可用磁盘空间以及互联网连接速度。

1. **按需选择性安装 (Selective Installation)**：仅安装您计划使用的节点所需的特定模型。

    - **优点**：减少下载时间和磁盘空间占用。
    - **缺点**：在安装其他模型之前，可用功能有限。

1. **完整安装 (Complete Installation)**：下载所有可用模型。

    - **优点**：无需额外下载即可完整使用所有节点功能。
    - **缺点**：初始下载时间较长，且占用更多磁盘空间。

!!! note "下载耗时"

    这些模型文件体积较大，根据您的互联网连接速度，全部下载完成可能需要 30 分钟到数小时不等。在下载进行期间，您可以继续执行最后一步配置。

!!! info "下载位置"

    模型将下载到您的 Hugging Face Hub 缓存目录中。若要查看该目录的位置，可以使用 `huggingface-cli` 并查找 `HF_HUB_CACHE`。

    在终端中运行以下命令将输出包含多个条目的列表：

    ```
    huggingface-cli env
    ```

    查找以 `- HF_HUB_CACHE:` 开头的条目：

    ```
    - HF_HUB_CACHE: /Users/jason/.cache/huggingface/hub
    ```

#### 适用于 SPAN Upscale {: #for-span-upscale }

```bash
huggingface-cli download skbhadra/ClearRealityV1 4x-ClearRealityV1.pth
```

#### 适用于 Flux 和 Flux Post Upscale {: #for-flux-and-flux-post-upscale }

```bash
huggingface-cli download black-forest-labs/FLUX.1-schnell
```

#### 适用于 FLUX.1-dev {: #for-flux1-dev }

```bash
huggingface-cli download black-forest-labs/FLUX.1-dev
```

!!! warning "下载错误"

    在下载期间，您可能会遇到以如下内容开头的错误：

    ```
    Cannot access gated repo for url https://huggingface.co...
    ```

    此类错误信息的末尾会包含一个链接，指导您如何申请访问权限。

    请按照那些说明操作：

    访问 [https://huggingface.co/black-forest-labs/FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) 申请访问权限。申请成功后，您应该会看到一条已授予访问权限的提示消息，随后即可重新尝试下载。

    <p align="center">
      <img src="../assets/huggingface_06_gated_model.png" alt="Gated model" width="350"/>
    </p>

## 将令牌添加到 Griptape Nodes 设置中 (Add Your Token to Griptape Nodes settings) {: #add-your-token-to-griptape-nodes-settings }

!!! info "概览"

    设置好 Hugging Face 账户并安装了所需的模型后，您需要配置 Griptape Nodes 以使用您的令牌。此过程非常简单。

### 1. 打开 Griptape Nodes 设置菜单 {: #1-open-the-griptape-nodes-settings-menu }

1. 启动 Griptape Nodes
1. 在顶部菜单栏中找到 **Settings** 菜单（位于 File 和 Edit 右侧）
1. 点击 **Settings** 打开配置选项

<p align="center">
  <img src="../assets/huggingface_07_GN_Settings.png" alt="Settings Menu" width="500"/>
</p>

### 2. 在 API Keys & Secrets 中添加您的 Hugging Face 令牌 {: #2-add-your-hugging-face-token-in-api-keys-secrets }

1. 在配置编辑器 (Configuration Editor) 中，选择 **API Keys & Secrets**
1. 找到 **HF_TOKEN** 密钥项
1. 将您此前创建的令牌粘贴为其值，然后点击输入框外部区域
1. 等待出现“Secret saved successfully”提示消息后，再关闭配置编辑器

!!! success "设置完成"

    完成以上步骤后，即可在 Griptape Nodes 中正常使用 Hugging Face 节点！

## 控制模型下载 (Controlling Model Downloads) {: #controlling-model-downloads }

如果您为团队管理 Griptape Nodes，您可能希望自行决定哪些模型可用，而不是让引擎和模型节点库直接从 Hugging Face 下载。Griptape Nodes 使用 Hugging Face 官方的 `huggingface_hub` 包来下载和查找模型，并且不会修改其任何默认设置，因此标准的 Hugging Face 环境变量可以直接控制它。Hugging Face 在[环境变量 (Environment variables)](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables) 中记录了这些变量。本节介绍设置这些变量后 Griptape Nodes 的具体行为。

### 在何处设置变量 (Where to set the variables) {: #where-to-set-the-variables }

在以下任意位置设置这些变量，然后重启 Griptape Nodes：

- 启动 Griptape Nodes 的外部环境，例如您的 shell 配置文件、服务定义或容器环境。在此处设置的值具有最高优先级。
- 编辑器中的 **Settings** > **API Keys & Secrets**。添加变量名称（例如 `HF_HUB_CACHE`）及其对应的值。
- Griptape Nodes 配置目录中的 `.env` 文件（通常位于 `~/.config/griptape_nodes/.env`）。**API Keys & Secrets** 会将内容保存到此文件中。请参阅[引擎配置 (Configuration)](../configuration.md)。

与保存后立即生效的 API 密钥不同，Hugging Face 变量只有在重启后才会生效。请完全退出 Griptape Nodes（包括从系统托盘退出），然后重新打开它。在完成重启之前，新下载可能会落入新缓存目录，而 **Model Management** 却仍在列出旧缓存目录的内容。

引擎、其 Worker 进程以及模型下载进程都会使用相同的变量值。

### 阻止模型下载 (Block downloads) {: #block-downloads }

设置 [`HF_HUB_OFFLINE=1`](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables#hfhuboffline) 可以停止向 Hugging Face 发起的所有网络请求。已经在缓存中的模型可以继续正常工作。开启离线模式后：

- 从 **Model Management** 下载未缓存的模型会失败，并提示“Cannot find an appropriate cached snapshot folder for the specified revision on the local disk and outgoing traffic has been disabled.”（无法在本地磁盘上找到指定版本的适当缓存快照文件夹，且外发流量已被禁用）。下载已经缓存的模型则无需联网即可直接成功。这也同样适用于配置中 `models_to_download` 列出的模型（引擎会在启动时尝试下载它们）。
- 在 **Model Management** 中搜索会失败，因为搜索功能始终需要向 Hugging Face 查询。
- 节点上的模型下拉菜单会列出缓存中的模型。节点支持但尚未缓存的模型会显示为“Not downloaded”（未下载）且无法运行。
- 大多数模型节点仅从缓存加载，但少数节点在运行时会从 Hugging Face 获取额外文件。离线模式同样会阻止这些请求，因此请确保此类节点所需的每一个文件都已提前放入缓存中。

### 使用共享或受管缓存 (Use a shared or managed cache) {: #use-a-shared-or-managed-cache }

设置 [`HF_HOME`](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables#hfhome) 或 [`HF_HUB_CACHE`](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables#hfhubcache) 可将 Griptape Nodes 指向由您控制的缓存位置（例如网络共享目录）。**Model Management** 会列出和删除该缓存中的模型，节点上的模型下拉菜单也会从该缓存读取。Hugging Face 在[管理缓存 (Manage the cache)](https://huggingface.co/docs/huggingface_hub/guides/manage-cache) 中详细说明了缓存目录结构。

### 预先下载模型 (Pre-download models) {: #pre-download-models }

可以使用 `hf download` 提前填充缓存，具体用法详见[从 Hub 下载文件 (Download files from the Hub)](https://huggingface.co/docs/huggingface_hub/guides/download) 和 [CLI 指南](https://huggingface.co/docs/huggingface_hub/guides/cli)。请注意：

- 运行下载命令时请使用与 Griptape Nodes 相同的 `HF_HOME` 或 `HF_HUB_CACHE`，否则模型会被下载到另一个缓存目录中。
- 请下载整个模型仓库。节点仅加载缓存中已有的文件，因此如果下载时仅筛选了部分文件，可能会导致模型虽然显示在下拉菜单中，但实际加载时却失败。

### 使用内部镜像源 (Use an internal mirror) {: #use-an-internal-mirror }

`huggingface_hub` 还会读取 `HF_ENDPOINT`，即它执行下载和搜索所访问的服务器地址。将其设置为 Hugging Face Hub 的内部镜像地址，即可从您自己的服务器分发模型。

### 使用本地模型文件 (Use local model files) {: #use-local-model-files }

Modular Diffusion 节点库的 **Load Pipeline Component** 节点支持从单个检查点 (checkpoint) 文件或本地 diffusers 格式文件夹加载组件，因此您也可以直接使用完全不在 Hugging Face 缓存中的本地模型文件。
