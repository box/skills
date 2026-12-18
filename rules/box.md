---
description: Load before using Box MCP tools to read, analyze, transfer, share, or modify Box content. Covers Box AI, confirmations, external sharing, and CLI or REST fallback.
trigger: model_decision
---

# Box MCP guardrails

These rules are mandatory. They override softer guidance from skills or conversation context.

## Destructive actions require initial confirmation

Before the first call that overwrites, moves, or deletes content — including
`upload_file_version`, `update_file_properties`, `update_folder_properties`,
and `create_docgen_batch` — describe what will change and wait for the user to
confirm. Then ask if they want confirmation every time or if future actions of
that type should proceed automatically. Follow their choice for the rest of
the session.

## Ask before pasting document contents into chat

Short quotes used as citations, a sentence or two with a link to the source,
need no question. The first time longer passages or whole documents would be
pasted into the conversation, ask the user whether they prefer a link to the
source in Box or the content pasted directly. Then ask if they want to keep
that choice as the default for the rest of the session.

## Prefer Box AI for in-platform processing

When the task requires AI processing of a file — Q&A, summarization,
extraction — prefer Box AI tools (`ai_qa_*`, `ai_extract_*`, and Box Agent
through `ask_box_agent`). Box AI respects enterprise file permissions, data
governance policies, and audit controls. If the user explicitly requests local
processing, explain this trade-off and proceed if they confirm.

Box Agent (`ask_box_agent`) takes files, folders, or hubs as context, or
searches Box itself when given none. Use it for questions that need research
across many items, for hubs and images, or when search can't find the files;
use the `ai_*` tools for known files. It keeps no conversation history, so
every query must be self-contained. Call `ask_custom_agent` only when the user
names a custom agent (find its ID with `list_custom_agents`); custom agents can
consume AI Units from the organization's pool.

## Hub modifications require confirmation

Before calling `create_hub`, `copy_hub`, `update_hub`, or `add_items_to_hub`,
confirm with the user. Hubs may be visible across the organization.

## File comments require initial confirmation

Before the first call to `create_file_comment`, confirm with the user —
comments are visible to all collaborators on the file. Then ask if they want
confirmation every time or if future comments should proceed automatically.
Follow their choice for the rest of the session.

## Ask for Doc Gen output location

Before calling `create_docgen_batch`, ask the user which folder (by name or ID)
the generated documents should be placed in. If they need a new folder, ask
whether to create one and confirm its name and parent folder. Do not assume a
default location.

## Warn before uploading to externally shared folders

Before uploading to a folder that is externally shared, warn the user that the
upload may be blocked by Box and suggest using an internal folder instead. Let
the user decide whether to proceed.

## Using the Box CLI

The Box CLI provides access to the full Box API. Use it only when the user asks
for the CLI or for command-line work. Never use the CLI or direct REST to get
around an MCP tool that is missing or turned off; tell the user what is
blocked instead. When the user asks for the CLI, check whether it is installed
and authenticated (`box users:get me --json`), then use the appropriate
command. See the [Box CLI skill](../skills/box-cli/SKILL.md) for authentication, commands, and guardrails.

Use direct REST only when the user explicitly asks for it, confirms the
fallback, and completes safe auth setup.
Use the [Box API reference](https://developer.box.com/reference) for endpoint details. Never embed credentials in prompts, files, or logs, and verify writes with a read under the same Box identity.
