# Claude Code CLI

Use `/prompt-super` in Claude Code to draft the instructions. In the conversation where you want the work done, paste the finished prompt without the slash command.

## Project installation

Copy the skill folder to `.claude/skills/prompt-super/` in the project. For a personal installation, use `~/.claude/skills/prompt-super/`. Start Claude Code in the project and enter your request in the conversation:

```text
/prompt-super Write a prompt for Claude Code to review the staged documentation changes. Flag broken relative links only. Do not edit any files.
```

A suitable answer to paste into the review session:

```text
Review the staged documentation changes for broken relative links. Report each broken link with its file, line and destination. If none are broken, say so. Do not edit any files.
```

If the target session cannot see the staged changes, attach the diff or start it in the correct checkout. Leave copyedits and link fixes out of the review.

## Moving a prompt to Claude Code

Write the task in ordinary language and move shell options into a separate setup note. Pay particular attention to these differences:

- `-p` or `--print` runs a noninteractive request in Claude Code. Codex uses `-p` for a profile.
- Claude Code uses `--permission-mode plan`; Antigravity uses `--mode plan`. Neither spelling establishes that the environment enforces filesystem or network restrictions. If the user requires that protection, confirm it before starting.
- A final JSON answer and a stream of CLI events serve different consumers. Check which one the user needs before translating an output option.

If the skill does not appear, check the installation folder first. The `--disable-slash-commands` and `--safe-mode` options disable custom skills. Leave permissions unchanged while troubleshooting; `command claude --help` in sh avoids shell aliases.

Sources: [Anthropic's skills guide](https://code.claude.com/docs/en/skills) and [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference).
