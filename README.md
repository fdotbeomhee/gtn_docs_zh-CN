<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/griptape-ai/griptape-nodes-engine/raw/main/docs/assets/img/griptape_nodes_from_foundry_white.svg">
  <img alt="Griptape Nodes" src="https://github.com/griptape-ai/griptape-nodes-engine/raw/main/docs/assets/img/griptape_nodes_from_foundry_black.svg" width="600">
</picture>

# Griptape Nodes 简体中文技术指南文档 (zh-CN)

Griptape Nodes 是一款专为专业艺术家、技术美术与创意工作者打造的强大可视化节点式 AI 工作流构建器。通过直观的拖拽式云端界面 [Griptape Nodes IDE](https://app.nodes.griptape.ai/)，轻松编排并运行复杂的多模态 AI 工作流。

本仓库收录了经过系统性深度本地化的 **Griptape Nodes 官方技术文档全量简体中文版**，并基于 MkDocs Material 构建了完备的离线与在线文档服务。

---

## ✨ 核心特性

- **100% 官方原文档全量汉化**：涵盖快速上手、完整教程、用户指南、自定义算子开发、企业级私有化部署及底层配置参考（共 260+ 篇 Markdown 文档）。
- **专业工业级术语对齐**：采用 `中文名 (English)` 标准双语标注，无缝衔接英语原生软件界面。
- **锚点全量兼容**：通过 `attr_list` 扩展实现所有底层技术锚点（Anchor Slug）的 100% 互通，零死链，零构建警告。
- **独立部署与双语并行**：默认配置端口 `8001`，可与韩语版（端口 `8000`）及其他语言版本在单机无缝并行预览。

---

## 🚀 本地极速预览

### 1. 准备环境与安装依赖
确保系统已安装 Python 3.10+：

```bash
# 进入仓库目录
cd gtn_docs_zh-CN

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境 (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# 激活虚拟环境 (macOS / Linux)
source venv/bin/activate

# 安装 MkDocs 相关依赖
pip install -r requirements.txt
```

### 2. 启动本地文档服务
为了避免与默认端口 8000 冲突，中文文档推荐使用端口 **8001**：

```bash
python -m mkdocs serve -a 127.0.0.1:8001
```

启动成功后，在浏览器中打开：[http://127.0.0.1:8001/zh-CN/](http://127.0.0.1:8001/zh-CN/)

### 3. 构建静态站点
```bash
python -m mkdocs build --clean
```
构建产物将输出至 `site/` 目录中，可直接发布至 GitHub Pages、Nginx 或任何静态托管平台。

---

## 📂 文档结构目录

```text
docs/
├── index.md                 # 文档首页总览
├── installation.md          # 桌面端与 CLI 引擎安装全量指南
├── architecture.md          # SaaS 与企业私有化部署拓扑架构
├── tutorials/               # 官方经典案例实战教程
├── guides/                  # 核心功能使用指南 (配置、变量、项目、多媒体)
├── enterprise/              # 企业管理看板、Admin Server 与 Cedar 访问控制
├── development/             # 自定义算子节点开发、Worker 隔离与严格模式
└── reference/               # 引擎系统配置与 CLI 命令完全参考
```

---

## 📜 开源协议

本项目文档遵循 [Apache License 2.0](LICENSE) 协议发布。
原始英文文档版权归 [Griptape, Inc.](https://www.griptape.ai/) 所有。
