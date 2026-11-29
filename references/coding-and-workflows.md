# Coding and workflows

## Repository and editor work

For a coding agent such as Claude Code, Cursor, Windsurf, Cline, Devin or SWE-agent, distinguish what it can inspect from what it may change. Describe what happens now and what should happen instead. Use filenames the user knows; let the tool find the rest. Keep any limits on which files it may edit.

Brief: “Write a prompt to stop a second click from sending a second invoice. Use the existing app. No schema changes.”

> In the existing app, trace what happens when someone clicks Send invoice twice before the first request finishes. Fix the duplicate send without changing the database schema. Use the project's existing checks to verify that a double click sends one invoice and a normal click still works. Report what you verified.

For inline completion such as Copilot, the recipient may see only the selected function and nearby code. Provide the existing signature and expected behavior if known. For UI generators such as v0, Lovable, Bolt, Figma Make or Stitch, describe the visible result and interactions. “Mock up the receipt screen” does not imply building authentication, a payment service or a database.

## Browser tasks and automation

For a browser task, specify the last action the user authorized. “Compare two refundable fares; do not book either” should not become “choose the cheapest and ask before checkout.” If the target tool cannot see the signed-in page, say which part of the comparison it cannot complete. Do not request credentials in the prompt.

For Zapier, Make or n8n, trace one real example from trigger to destination. Keep the field mapping and the distinction between drafting and sending. Refer to existing connections by name; leave out credentials. Check whether the existing connection supports the requested action before naming an endpoint.

> When an approved expense arrives in the connected expense sheet, draft an email to the address in its Approver column. Include that row's Amount and Currency. Leave the message in Drafts; do not send it.

A straightforward task does not need a new helper, script, agent team or MCP server. If an existing tool cannot meet a stated requirement, describe the gap and the smallest workable alternative. A proposal to build infrastructure belongs outside the prompt unless it is part of the user's assignment.
