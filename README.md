**English** | [Tiếng Việt](README.vi.md) | [简体中文](README.zh-CN.md)

# prompt-super

An Agent Skill for writing, revising, shortening, critiquing, splitting, and adapting prompts across AI tools and workflows.

`prompt-super` turns rough requirements into a clean, ready-to-paste prompt for a fresh conversation—preserving your exact constraints, numbers, exceptions, and target tool semantics without adding filler or unrequested infrastructure.

> Upstream attribution: Derived from [`nidhinjs/prompt-master`](https://github.com/nidhinjs/prompt-master) (`49b3a72469b1e7287d66387004ccfcca90e5968a`).

## Key Capabilities

- **Deliverable clarity**: Distinguishes between doing a task directly and writing a prompt for another AI tool, keeping authorized work separate from prompt output.
- **Faithful revision & shortening**: Keeps names, numbers, exceptions, required order, output format, and change limits intact while removing redundant wording first.
- **Targeted critique**: Quotes ambiguous phrasing and explains competing interpretations without rewriting unless asked.
- **Minimal clarification**: Uses provided context first and groups questions only when answers would materially change the result.
- **Cross-tool adaptation**: Adapts prompts cleanly between **Claude Code**, **Codex CLI**, **Antigravity CLI**, coding agents, automation tools, research/writing workflows, and visual/audio/video/3D generators—keeping CLI/sandbox setup outside the prompt text.
- **Multilingual output**: Responds and drafts prompts in the requested language (English, Vietnamese, Chinese, etc.), defaulting to the user's language when unspecified.

## Installation

### Option 1: Install via `npx skills` (Recommended)

Requires **Node.js 22.20+** and works across supported agents (Antigravity, Claude Code, Codex, Cursor, OpenCode, Gemini CLI, and more).

```bash
# Preview skills in this repository without installing
npx skills add onicli/prompt-super --list

# Install to the current project (interactive agent selection)
npx skills add onicli/prompt-super

# Install globally for all projects
npx skills add onicli/prompt-super -g
```

Install non-interactively for specific agents:

```bash
# Antigravity / Antigravity CLI
npx skills add onicli/prompt-super -g -a antigravity -y
npx skills add onicli/prompt-super -g -a antigravity-cli -y

# Claude Code
npx skills add onicli/prompt-super -g -a claude-code -y

# Codex CLI & Cursor
npx skills add onicli/prompt-super -g -a codex -a cursor -y
```

Try once without installing:

```bash
npx skills use onicli/prompt-super@prompt-super
```

### Option 2: Manual Installation (Git Clone)

Clone this repository directly into your agent's skill directory:

| Agent | Project Path | Global Path |
| --- | --- | --- |
| **Antigravity / Antigravity CLI** | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` |
| **Claude Code** | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` |
| **Codex CLI / Universal** | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` |

Example (global install for Antigravity):

```bash
git clone https://github.com/onicli/prompt-super.git ~/.gemini/config/skills/prompt-super
```

Example (global install for Claude Code):

```bash
git clone https://github.com/onicli/prompt-super.git ~/.claude/skills/prompt-super
```

### Managing the Installed Skill

```bash
# List installed skills
npx skills list

# Check for updates
npx skills check

# Update prompt-super
npx skills update prompt-super

# Remove prompt-super
npx skills remove prompt-super
```

## Usage

Invoke the skill explicitly in supported tools, or describe your prompt task naturally:

- **Antigravity / Claude Code**: `/prompt-super`
- **Codex CLI**: `$prompt-super`

### Example Requests

```text
/prompt-super Write a prompt for Claude Code to review staged documentation changes for broken relative links only. Do not edit any files.
```

```text
/prompt-super Shorten this prompt without losing any exclusion rules or output format requirements: [paste prompt]
```

```text
/prompt-super Adapt this Codex CLI read-only review prompt for Antigravity CLI and note any sandbox differences separately.
```

```text
/prompt-super Critique this prompt and point out where two readers might interpret the scope differently: [paste prompt]
```

## Repository Structure

```text
prompt-super/
├── SKILL.md                             # Core skill instructions and workflow rules
├── LICENSE                              # MIT License
├── README.md                            # English documentation
├── README.vi.md                         # Vietnamese documentation (Tiếng Việt)
├── README.zh-CN.md                      # Simplified Chinese documentation (简体中文)
└── references/
    ├── antigravity-cli.md               # Antigravity CLI paths & flags guide
    ├── claude-code.md                   # Claude Code installation & adaptation guide
    ├── codex-cli.md                     # Codex CLI installation & adaptation guide
    ├── coding-and-workflows.md          # Coding agents, UI tools & automation rules
    ├── media.md                         # Image, video, audio & 3D prompting rules
    └── text-and-research.md             # Writing, research & structured output rules
```

## License

[MIT](LICENSE)
