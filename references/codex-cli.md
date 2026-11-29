# Codex CLI

Install the skill in `.agents/skills/prompt-super/` in the project, then type `$prompt-super` in the Codex conversation. Use `/skills` to check which copy is active if a personal copy has the same name. The Codex personal directory is `~/.agents/skills/`; other tools use different personal directories.

## Example: adapting an Antigravity task

A developer wants to move an expired-session fix to Codex. Antigravity was set up for noninteractive edits and plain text output. The developer approved changes to two files only and wants the existing focused test run. The prompt for Codex could read:

> Fix the expired-session redirect loop. Edit only `src/auth/session.ts` and `tests/auth/session.test.ts`. Preserve the public API. Do not add dependencies, use the network, or commit. Find the existing test for expired sessions and run it if these restrictions allow it. Report the change, the command you ran, and its result. If you could not run the test, say why.

The names above belong to this example. For a different project, use paths the user supplied or let Codex find them. The two-file limit belongs in the prompt even if the shell can write elsewhere in the workspace.

## Command-line settings

Use `codex exec` for a noninteractive run. In Codex, `-p` selects a profile; in Antigravity and Claude Code, it means print. Keep the launch command separate from the text you want the model to follow.

| Setting | What to preserve when adapting a prompt |
| --- | --- |
| `--cd` | The working directory. Files in another session are not automatically available. |
| `--sandbox read-only` or `--sandbox workspace-write` | The shell's access policy. Neither option defines a list of individual files the user approved. |
| `--json` | A stream of CLI events. Use `--output-schema` when a schema is required for the final answer. |
| `--output-last-message` | A write to a file. Leave it out if the task forbids writes. |
| `--ephemeral` | Session persistence. It does not prevent changes to project files. |

Check `codex exec --help` for the installed CLI before specifying exact options. If an access restriction cannot be enforced in the target environment, explain that before recommending a launch command. For the reverse direction, see [Antigravity CLI](antigravity-cli.md).

Source: [OpenAI's Codex skills guide](https://developers.openai.com/codex/skills/).
