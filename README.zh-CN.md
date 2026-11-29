[English](./README.md) | [Tiếng Việt](./README.vi.md) | 简体中文

# prompt-super

面向工程实践的 Agent Skill（`SKILL.md`），用于规范化编写提示词、无损改写与压缩、歧义审查，以及在不同编程 Agent、工作流管道、调研任务和媒体生成工具之间进行运行时适配。

生产环境中大多数 Prompt 失效本质上是契约（Contract）失效：在已授权执行任务时却反过来输出一段 Prompt 模板、精简文本时丢掉否定约束、编造不存在的 CLI 参数或 MCP 服务，或者把必须由运行环境强制执行的限制（如只读沙箱、JSON Schema 校验）写进自然语言里指望模型自觉遵守。`prompt-super` 将 Prompt 视为严格的接口规范。

## 安装

直接在当前项目目录或全局安装本 Skill：

```bash
# 项目级安装
npx skills add onicli/prompt-super

# 全局安装
npx skills add onicli/prompt-super -g
```

或手动克隆到对应 Agent 的 Skill 目录：

| 运行环境 | 项目级路径 | 全局路径 | 调用方式 |
| --- | --- | --- | --- |
| Antigravity / Antigravity CLI | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` | `/prompt-super` |
| Claude Code | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` | `/prompt-super` |
| Codex CLI | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` | `$prompt-super` |

## 核心工程契约

[`SKILL.md`](./SKILL.md) 强制执行四项规则：

1. **交付物消歧（Deliverable Disambiguation）**  
   当用户明确授权执行实际工作时，绝不以一段 Prompt 取而代之；反之，引号内作为待修改文本提供的指令只能被编辑，不得擅自执行。

2. **无损修订与压缩（Lossless Revision）**  
   保留精确标识符、数值边界、步骤顺序、输出格式、例外条件及修改范围限制。压缩篇幅时优先删减重复表达，严禁抹平语义差异（例如 `"publish 前先确认"` 与 `"绝不 publish"` 必须严格区分）。当用户要求评审时，仅引用存在歧义的原句，不擅自重写。

3. **复用上下文与最小化澄清**  
   优先从代码仓库或已提供输入中提取事实；仅在缺失条件会实质改变产物时一次性合并追问。

4. **Prompt 文本与运行时配置分离**  
   Prompt 只保留行为指令，将执行级约束下沉到真实的 CLI 参数或环境设置。绝不虚构函数、外部集成或 MCP 服务；凭据仅按变量名/连接名引用；输出任何 CLI 参数前必须通过 `--help` 或官方文档核验。

## 架构设计：按需渐进加载（Progressive Disclosure）

为控制基础上下文开销（约 4 KB），`SKILL.md` 仅保留核心不变量和路由表，各领域及运行时适配器存放在 `references/` 下按需读取：

```text
prompt-super/
├── SKILL.md                         # 核心契约与参考文件路由
├── LICENSE                          # MIT 许可证
└── references/
    ├── antigravity-cli.md           # Antigravity CLI 参数、沙箱与 JSON Schema 规范
    ├── claude-code.md               # Claude Code 权限模式与非交互参数
    ├── codex-cli.md                 # Codex CLI 配置档、沙箱模式与输出 Schema
    ├── coding-and-workflows.md      # 编程 Agent、UI 生成、浏览器及 Zapier/Make/n8n
    ├── text-and-research.md         # 文案约束、调研信源校验与结构化输出规范
    └── media.md                     # 静态图像（ComfyUI）、视频、语音/SSML 与 3D 绑定
```

### 示例：跨 CLI 运行时适配

将自动化审查任务从 **Codex CLI** 迁移到 **Antigravity CLI** 时，`prompt-super` 会显式拆分提示词文本与运行参数，而非将 CLI 逻辑混入文本：

- **任务目标**：在不修改文件的前提下审计 `src/billing/refund.ts`，并按指定 Schema 返回 JSON。
- **Prompt 文本**：仅聚焦于检查 `src/billing/refund.ts` 中的竞态条件与重复退款边界情况，引用行号范围，不输出未要求的补丁建议。
- **运行时配置（独立于 Prompt）**：通过 `--sandbox`（或 `--mode plan`）强制只读访问，通过 `-p` / `--output-format` / `--json-schema` 约束结构化输出——不依赖 Prompt 中的“请勿修改文件”充当安全边界。

同样地，在 `claude -p --permission-mode plan`、`codex exec --sandbox read-only --output-schema` 与 Antigravity CLI 之间迁移时，仅输出对应适配器中已验证的真实参数。

## 上游归属与许可证

- **许可证**：[MIT](./LICENSE)
- **上游来源**：基于 `nidhinjs/prompt-master`（提交 `49b3a72469b1e7287d66387004ccfcca90e5968a`，见 [`SKILL.md`](./SKILL.md) 声明）。
