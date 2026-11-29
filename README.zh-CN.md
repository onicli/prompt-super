[English](README.md) | [Tiếng Việt](README.vi.md) | **简体中文**

# prompt-super

一个用于编写、修订、精简、评审、拆分以及跨工具迁移 AI 提示词（Prompt）的 Agent Skill。

`prompt-super` 可以将零散的需求转化为可直接粘贴到新对话中的高质量提示词——严格保留原有的约束、数字、例外情况、执行顺序与目标工具语义，不添加冗余废话或未经要求的基础设施建议。

> 上游来源：基于 [`nidhinjs/prompt-master`](https://github.com/nidhinjs/prompt-master)（`49b3a72469b1e7287d66387004ccfcca90e5968a`）。

## 核心特性

- **明确交付物边界**：准确区分“直接执行任务”与“为其他 AI 工具编写提示词”，绝不用提示词替代用户已授权的实际工作。
- **高保真修订与精简**：保留名称、数值、例外条款、必需顺序、输出格式与修改限制；精简时优先删去重复指令，再做压缩。
- **精准评审反馈**：直接引用容易产生歧义的表述并说明两种可能的不同理解，除非用户要求，否则不擅自重写。
- **克制澄清缺失信息**：优先复用已有上下文；仅在答案会实质性改变结果时才分组提问。
- **跨工具迁移适配**：支持在 **Claude Code**、**Codex CLI**、**Antigravity CLI**、编程助手、自动化流程、写作/调研工作流以及图像/音频/视频/3D 生成工具之间无损迁移提示词，并将命令行与沙盒权限配置放在提示词正文之外。
- **多语言支持**：支持按要求使用英语、越南语、中文等任意语言编写与回复；未指定语言时默认使用用户的提问语言。

## 安装指南

### 方式一：使用 `npx skills` 安装（推荐）

需要 **Node.js 22.20 及以上版本**，支持 Antigravity、Claude Code、Codex、Cursor、OpenCode、Gemini CLI 等主流 Agent。

```bash
# 安装前预览仓库中包含的 Skill
npx skills add onicli/prompt-super --list

# 安装到当前项目（交互式选择 Agent）
npx skills add onicli/prompt-super

# 全局安装（所有项目可用）
npx skills add onicli/prompt-super -g
```

按指定 Agent 进行非交互式快速安装：

```bash
# Antigravity / Antigravity CLI
npx skills add onicli/prompt-super -g -a antigravity -y
npx skills add onicli/prompt-super -g -a antigravity-cli -y

# Claude Code
npx skills add onicli/prompt-super -g -a claude-code -y

# Codex CLI 与 Cursor
npx skills add onicli/prompt-super -g -a codex -a cursor -y
```

免安装单次试用：

```bash
npx skills use onicli/prompt-super@prompt-super
```

### 方式二：手动安装（Git Clone）

将本仓库直接克隆到对应 Agent 的技能目录中：

| Agent | 项目级目录 | 全局目录 |
| --- | --- | --- |
| **Antigravity / Antigravity CLI** | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` |
| **Claude Code** | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` |
| **Codex CLI / 通用规范** | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` |

示例（为 Antigravity 全局安装）：

```bash
git clone https://github.com/onicli/prompt-super.git ~/.gemini/config/skills/prompt-super
```

示例（为 Claude Code 全局安装）：

```bash
git clone https://github.com/onicli/prompt-super.git ~/.claude/skills/prompt-super
```

### 管理与更新 Skill

```bash
# 查看已安装的 Skill
npx skills list

# 检查是否有更新
npx skills check

# 更新 prompt-super
npx skills update prompt-super

# 卸载 prompt-super
npx skills remove prompt-super
```

## 使用方法

在支持的工具中显式调用该 Skill，或直接用自然语言提出需求：

- **Antigravity / Claude Code**：`/prompt-super`
- **Codex CLI**：`$prompt-super`

### 使用示例

```text
/prompt-super 为 Claude Code 编写一条提示词，用于检查已暂存的文档变更中是否存在失效的相对路径链接，严禁修改任何文件。
```

```text
/prompt-super 精简下面这条提示词，必须保留所有排除条件与输出格式要求：[粘贴提示词]
```

```text
/prompt-super 将这条 Codex CLI 只读审查提示词迁移到 Antigravity CLI，并单独说明沙盒权限差异。
```

```text
/prompt-super 评审这条提示词，指出哪些表述容易让不同读者产生歧义：[粘贴提示词]
```

## 仓库结构

```text
prompt-super/
├── SKILL.md                             # Skill 核心指令与工作流规范
├── LICENSE                              # MIT 开源协议
├── README.md                            # 英文文档 (English)
├── README.vi.md                         # 越南语文档 (Tiếng Việt)
├── README.zh-CN.md                      # 简体中文文档
└── references/
    ├── antigravity-cli.md               # Antigravity CLI 路径与参数参考
    ├── claude-code.md                   # Claude Code 安装与迁移参考
    ├── codex-cli.md                     # Codex CLI 安装与参数参考
    ├── coding-and-workflows.md          # 代码代理、UI 生成与自动化工作流规则
    ├── media.md                         # 图像、视频、音频与 3D 提示词规范
    └── text-and-research.md             # 文本写作、调研与结构化输出规范
```

## 开源协议

[MIT](LICENSE)
