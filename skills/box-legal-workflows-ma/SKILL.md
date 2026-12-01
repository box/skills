---
name: box-legal-workflows-ma
description: Build and manage M&A virtual data rooms with Box MCP — create secure due-diligence folder structures, scope role-based access for internal teams and external parties, validate permissions before sharing, and answer cross-document due-diligence questions with Box AI. Use this skill when the user mentions M&A, deal rooms, data rooms, VDRs, due diligence, or mergers and acquisitions.
---

# M&A Deal Room Management

> **PREREQUISITES:**
> - Use `box-mcp` for authentication, runtime tool discovery, and verification. Install it with `npx skills add box/skills --skill box-mcp`.
> - Use the `box-legal-workflows` skill for Box collaboration role definitions, Box AI usage boundaries, and reusable confirmation phrasings. If it is not installed, run: `npx skills add box/skills --skill box-legal-workflows`

Build and run an M&A data room *in Box*: create the folder hierarchy, scope role-based access with Box collaborations, validate permissions before sharing, and answer due-diligence questions with Box AI plus citations. Deal risk, materiality, and terms are attorney calls. Not legal advice.

## Folder structure

Create the tree top-down with `create_folder`. On a `409` name conflict, verify that the existing folder under the intended parent is the folder to reuse. Confirm the firm's template first. Example numbered structure — numeric prefixes keep ordering consistent and segregate external submissions:

```
[Deal Name] M&A Deal Room/
├── 01 - Financial Statements/
├── 02 - Legal Documents/
├── 03 - HR & Employment/
├── 04 - Intellectual Property/
├── 05 - Commercial Contracts/
├── 06 - Real Estate & Assets/
├── 07 - IT & Cybersecurity/
└── 08 - External Submissions/
```

## Access model

Grant the least privilege on specific folders. Follow the role and external-sharing guidance in `box-legal-workflows`. Example deal-room mapping (confirm with the user):

- Internal: Deal Lead → Editor/Co-Owner on root; Finance → Viewer on Financial Statements; Legal → Editor on Legal Documents.
- External: External Counsel → Uploader on their own folder; Auditors → Viewer on Financial Statements; Prospective Buyer → Viewer on a curated subset, not the full room.

## Tool selection

| Deal-room task | Tool | Notes |
|------|------|-------|
| Create folders | `create_folder` | Batch the hierarchy, top-down |
| Add files | `upload_file` / `copy_file` | New uploads or copy existing Box files |
| Grant access | `create_collaboration` | Confirm first for any external party |
| Shared link | `add_folder_shared_link` | Confirm audience/expiration |
| Audit/verify access | `list_item_collaborations` | Before and after external changes |
| Find docs | `search_files_keyword` | Scope with `ancestor_folder_id` |
| Due-diligence Q&A | `ai_qa_multi_file` | Cross-document; surface citations |
| Extract terms | `ai_extract_structured_from_fields` | Persist with `set_file_metadata` |
| Classify submissions | `ai_qa_single_file` | Then `copy_file` into the right folder |

## Workflow

1. **Setup**: create the folder tree → grant internal access with `create_collaboration`. **[CONFIRM: structure, emails/roles]**
2. **Populate**: `upload_file`/`copy_file`; classify submissions with `ai_qa_single_file`, then `copy_file` into the right category folder.
3. **External access**: Inspect direct and inherited collaborations and current shared links on the target folder. Confirm the bidder's Box identity, target folder, role, and expiration. Before granting access, check that the active tools can enforce the approved expiration. If expiration is set separately, use the returned collaboration ID and the runtime tool's item-collaboration kind for a folder. Read back the role, expiration, and link settings before reporting success. Resolve any broader exposure before reporting that access is limited to the approved audience.
4. **Due diligence**: Run folder-scoped search and use `ai_qa_multi_file` to compare the sources with citations. Flag truncated or unprocessed files. Extract terms with `ai_extract_structured_from_fields`, then persist verified findings with `set_file_metadata`.

## Legal guardrails

Use `box-mcp` for tool inputs, limits, and write verification. Apply the sharing and AI guardrails in `box-legal-workflows`.

- Deal risk, materiality, and term interpretation are attorney calls, never the agent's.
- Validate permissions with `list_item_collaborations` before *and* after external changes — a folder grant exposes everything inside it, including files added later.
- Audit trail: record returned folder/file/collaboration IDs and write DD summaries back to Box.
