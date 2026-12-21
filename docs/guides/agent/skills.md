# 技能 (Skills) {: #skills }

技能 (Skills) 是为智能体提供额外指令或领域知识的 Markdown 文件——在启动时自动加载，并在每次运行时重新加载，因此修改后无需重启引擎即可立即生效。

Griptape Nodes 内置了一项用于构建和运行工作流的技能。您可以在其旁边添加自己的自定义技能。

## 技能文件的存放位置 (Where to put skills) {: #where-to-put-skills }

在您的工作区目录下创建一个 `.agents/skills/` 文件夹，并为每个技能创建一个单独的子文件夹，其中包含一个 `SKILL.md` 文件：

```
<workspace_directory>/
└── .agents/
    └── skills/
        ├── my-skill/
        │   └── SKILL.md
        └── another-skill/
            └── SKILL.md
```

默认工作区目录是您启动引擎所在目录下的 `GriptapeNodes/`。您可以在 **Settings → File System → Workspace Directory** 中查看确切路径。

## 技能文件格式 (Skill file format) {: #skill-file-format }

每个 `SKILL.md` 都是一个带有 YAML 前置元数据 (frontmatter) 块的 Markdown 文件：

```markdown
---
name: my-skill-name
description: What this skill does and when the agent should use it.
---

# Skill title

Instructions, reference material, or domain knowledge the agent should apply
when this skill is relevant. Write in plain English — the agent reads this as
part of its context.
```

`name` 必须与该技能所在的文件夹名称一致，`description` 则告知智能体何时应该使用该技能。正文内容长短不限——代码片段、分步说明、参考表格等均可。

如果某个 `SKILL.md` 的前置元数据有误，智能体会跳过该技能并在日志中记录一条包含该文件名的警告。您的其他技能仍会正常加载。

在前置元数据中添加 `disable-model-invocation: true` 可以将技能保留在文件夹中而不提供给智能体调用。但智能体在使用其他技能时仍然可以读取该技能的文件，因此若要将其完全设为私有，请将该技能移出该文件夹。

## 附带文件 (Bundled files) {: #bundled-files }

技能文件夹中除了 `SKILL.md` 外还可以包含更多文件，例如参考文档、模板或数据文件。请在技能的说明中提及它们：

```
my-skill/
├── SKILL.md
└── references/
    └── color-palette.md
```

当智能体使用该技能时，它会获知该技能文件夹所在的位置，并可以浏览和读取其中的文件，包括脚本、图像和 PDF。请使用文件在技能文件夹内的相对路径（如 `references/color-palette.md`）来引用它们。智能体只能读取文件，无法修改它们。

只要符号链接 (symlink) 指向技能文件夹内部的位置，文件就可以是符号链接。智能体看不到指向技能文件夹外部的链接，因此技能无法读取您计算机上的其他文件。技能文件夹本身也可以是一个符号链接。

## 不支持的功能 (What isn't supported) {: #what-isnt-supported }

Griptape Nodes 遵循 [Agent Skills 规范](https://agentskills.io/specification)，但有以下例外：

- 智能体可以读取技能的脚本，但无法运行它们。如果某个技能的说明中要求“运行 `scripts/extract.py`”，则该操作不会生效。
- 智能体可以读取图像和 PDF，但无法读取其他二进制文件。
- 改变技能运行方式的前置元数据字段（例如 `allowed-tools` 和 `model`）会被忽略。引擎会在日志中记录一条警告，指明该技能和被忽略的字段。
- 超过 1,024 个字符的 `description` 仍会加载，但会在日志中记录一条警告。
- `license`、`compatibility` 和 `metadata` 会被接受，但不会被检查或使用。

## 示例：内部写作风格指南 (Example: a house style guide) {: #example-a-house-style-guide }

```markdown
---
name: writing-style
description: Apply our house style when drafting or editing text.
---

# Writing Style Guide

- Use sentence case for headings, not title case.
- Prefer active voice.
- Avoid jargon; explain technical terms on first use.
- Maximum sentence length: 25 words.
```

## 热重载 (Hot reload) {: #hot-reload }

!!! tip

    技能会被自动识别——无需重启引擎。在 `.agents/skills/` 下添加一个新的技能文件夹后，您发送的下一条消息即可立即使用它。

## 相关资源 (Related) {: #related }

- [Agent Skills 文档](https://agentskills.io/home) — 技能格式与功能的完整参考指南
