English | [Tiếng Việt](./README.vi.md) | [简体中文](./README.zh-CN.md)

# prompt-super

An agent skill (`SKILL.md`) for deterministic prompt authoring, lossless revision, ambiguity review, and cross-runtime adaptation across coding agents, workflow pipelines, research tasks, and media generators.

Most prompt failures in production agents are contract failures: turning an execution request into a prompt template, dropping negative constraints when shortening instructions, inventing nonexistent CLI flags or MCP tools, or burying runtime guarantees (sandbox permissions, JSON schemas) inside natural-language prose where the model cannot enforce them. `prompt-super` treats prompts as strict interface specifications.

## Installation

Install directly into your current repository or globally across agent setups:

```bash
# Project scope
npx skills add onicli/prompt-super

# Global scope
npx skills add onicli/prompt-super -g
```

Manual clone into your agent's skill directory:

| Runtime | Project path | Global path | Invocation |
| --- | --- | --- | --- |
| Antigravity / Antigravity CLI | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` | `/prompt-super` |
| Claude Code | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` | `/prompt-super` |
| Codex CLI | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` | `$prompt-super` |

## Engineering Contracts

`SKILL.md` enforces four non-negotiable behaviors:

1. **Deliverable Disambiguation**  
   Never substitute a prompt when the user authorized the actual work, and never execute quoted instructions supplied purely as text to revise.

2. **Lossless Revision & Compression**  
   Preserve exact identifiers, numeric bounds, ordering, format rules, exceptions, and edit scope limits. Cut redundancy before cutting requirements—never flatten distinctions such as `"ask before publishing"` vs `"never publish"`. When asked for a critique, quote the exact ambiguous wording instead of silently rewriting.

3. **Context Reuse & Minimal Clarification**  
   Infer defaults from the repository or supplied inputs first. Ask follow-up questions only when a missing constraint materially changes the artifact, grouped into one pass.

4. **Prompt vs. Runtime Separation**  
   Keep behavioral instructions in the prompt and move execution guarantees into actual CLI/runtime flags. Never invent functions, integrations, or MCP servers; reference credentials by environment/connection name only; verify tool flags against `--help` or official docs before emitting them.

## Architecture: Progressive Disclosure

To keep base context overhead low (~4 KB), `SKILL.md` holds only the core invariant rules and a routing table. Domain and runtime adapters under `references/` are loaded on demand:

```text
prompt-super/
├── SKILL.md                         # Core contracts & reference router
├── LICENSE                          # MIT License
└── references/
    ├── antigravity-cli.md           # Antigravity CLI flags, sandbox, JSON schemas
    ├── claude-code.md               # Claude Code permission modes & non-interactive flags
    ├── codex-cli.md                 # Codex CLI profiles, sandbox modes & output schema
    ├── coding-and-workflows.md      # Coding agents, UI generators, browser & Zapier/Make/n8n
    ├── text-and-research.md         # Copy constraints, research sourcing & structured schemas
    └── media.md                     # Still images (ComfyUI), video, speech/SSML & 3D rigs
```

### Example: Cross-CLI Adaptation Contract

When porting an automation prompt from **Codex CLI** to **Antigravity CLI**, `prompt-super` splits the output cleanly instead of mixing CLI flags into prompt text:

- **Target task**: Review `src/billing/refund.ts` without modifying files and return JSON matching a schema.
- **Prompt text**: Inspect `src/billing/refund.ts` for race conditions or double-refund edge cases; cite line ranges and do not propose unrequested patches.
- **Runtime configuration (separate from prompt)**: Enforce read-only execution via `--sandbox` (or `--mode plan`) and machine-validated JSON via `-p` / `--output-format` / `--json-schema`—never rely on `"please don't edit files"` in the prompt as a security boundary.

Similarly, when porting between `claude -p --permission-mode plan`, `codex exec --sandbox read-only --output-schema`, and Antigravity CLI, only verified flags from the corresponding adapter are emitted.

## Attribution & License

- **License**: [MIT](./LICENSE)
- **Upstream**: Derived from `nidhinjs/prompt-master` (`49b3a72469b1e7287d66387004ccfcca90e5968a`, declared in [`SKILL.md`](./SKILL.md)).
