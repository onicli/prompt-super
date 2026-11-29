# Antigravity CLI

Install the skill in `.agents/skills/prompt-super/` in the project, then type `/prompt-super` in the Antigravity conversation. Codex can use the same project folder. For a personal installation shared by the Antigravity CLI and app, use `~/.gemini/config/skills/prompt-super/`. If a different copy loads, `/skills` shows its path. Check the [discovery guide](https://antigravity.google/docs/customization-discovery/) for precedence and reload behavior.

## Example: adapting a Codex review

A reviewer uses Codex with `--sandbox read-only` and `--json`. They want the same review in Antigravity: no changes, no network calls, and evidence for each finding. The prompt can carry the review instructions:

> Review `src/billing/refund.ts` for cases where a refund could be issued twice. For each finding, give its severity, the file and line, and the supporting evidence. Do not write files, use the network, install packages, or commit.

Two setup details still matter outside the prompt. First, the reviewer requires *enforced* read-only access. Confirm that the target environment provides it before starting; Antigravity's plan mode and sandbox switch are not proof of equivalent protection. Second, if a program reads the Codex event stream, check whether it can read Antigravity's events. Asking the model to return JSON will not fix a parser expecting a different format.

## Command-line settings

| Setting | What it controls |
| --- | --- |
| `-p` or `--print` | A noninteractive request. In Codex, `-p` selects a profile. |
| `--mode` | The execution mode: `plan`, `auto`, or `accept-edits`. |
| `--sandbox` | A switch for terminal restrictions. It does not take a value such as `read-only`. |
| `--output-format` | `text`, `json`, or `stream-json`. A schema for the final result is a separate setting, `--json-schema`. |
| `--print-timeout` | How long to wait for a response. A timeout is not evidence of a completed answer. |
| `--model`, `--effort`, `--settings` | Session settings. Verify the chosen model and its supported controls before giving launch instructions. |

Use the installed CLI's help for exact syntax. In sh, `command agy --help` runs the executable without applying an alias. For the reverse conversion, see [Codex CLI](codex-cli.md).

Sources: Google's [skill guide](https://antigravity.google/docs/skills/) and [prompting guide](https://antigravity.google/docs/learn/prompting/).
