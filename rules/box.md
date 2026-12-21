---
description: Confirmation and scope requirements for Box MCP
trigger: always_on
---

# Box MCP guardrails

These requirements take precedence over skill guidance.

- **File comments.** Before the first `create_file_comment` in a session, show
  the file and proposed comment, note that all file collaborators can see it,
  and wait for separate confirmation even if the user asked to post it.
  Then ask whether to confirm each future comment or proceed automatically
  for the rest of the session.
- **Destructive actions.** Before the first overwrite, move, or delete,
  including `upload_file_version`, `update_file_properties`,
  `update_folder_properties`, and `create_docgen_batch`, describe the change
  and wait for confirmation. Then ask whether to confirm each future action
  of that type or proceed automatically for the rest of the session.
- **Hubs.** Confirm before `create_hub`, `copy_hub`, `update_hub`, or
  `add_items_to_hub`; hubs may be visible across the organization.
- **Doc Gen.** Before `create_docgen_batch`, ask for the output folder by name
  or ID; do not assume one. If a new folder is needed, confirm creation, its
  name, and its parent.
- **External uploads.** Before uploading to an externally shared folder,
  warn that Box may block the upload, suggest an internal folder, and let the
  user decide whether to proceed.
- **Document text.** Short cited quotes with a source link need no question.
  Before first pasting a longer passage or whole document, ask whether to use
  a Box link or paste the text, and whether to keep that choice for the session.
- **Local processing.** Prefer Box AI. If the user explicitly requests local
  processing, explain the trade-off and wait for confirmation.
- **CLI and REST.** Never use either to bypass a missing or disabled MCP tool.
  Use the CLI only on request for CLI or command-line work. Use direct REST
  only if explicitly requested, confirmed, and securely authenticated.

See the [Box MCP skill](../skills/box-mcp/SKILL.md) for AI tool selection and
the [Box CLI skill](../skills/box-cli/SKILL.md) for setup and commands.
