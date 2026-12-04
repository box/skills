---
name: box-legal-workflows
description: Shared building blocks for Box-based legal workflows — Box collaboration role definitions, Box AI usage boundaries (what AI must not decide), and reusable human-in-the-loop confirmation phrasings. Referenced by box-legal-workflows-ma, box-legal-workflows-intake, and box-legal-workflows-contract skills.
---

# Shared Legal Concepts

> **PREREQUISITE:** Use `box-mcp` for authentication, runtime tool discovery, and verification. Install it with `npx skills add box/skills --skill box-mcp`.

Shared building blocks used by the legal skills (M&A, Intake, Contract Review): Box collaboration role definitions, the boundaries of where Box AI must not be the decision-maker, and reusable confirmation phrasings. Risk frameworks, metadata fields, workflows, and decision-transparency requirements live in the individual legal skills.

## Box Collaboration Roles

**[CONFIRM: What permission level is appropriate?]**

Use the [Box collaborator permission matrix](https://support.box.com/hc/en-us/articles/360044196413-Understanding-Collaborator-Permission-Levels) to match the role to the collaborator’s task. Have the human confirm the role before granting access.

Apply least privilege: default to the most restrictive role that still lets the collaborator do their job, prefer specific folders over root access, and set expiration dates on external collaborations. Before external sharing or creating an open link, summarize what will be exposed and confirm the audience, scope, and expiration. For open links, confirm password requirements. Before replacing an existing link, show its current settings and confirm the change.

---

## Box AI Boundaries

Box AI informs; a human attorney decides. Do **NOT** use Box AI for:

- Final legal advice or decisions (human attorney only)
- Access-control decisions (human approves permissions)
- Client conflict checks (use the firm's conflict system)
- Privilege determinations (attorney judgment)
- Settlement negotiations or strategy

Box AI is appropriate for *informing* humans — completeness checks, risk-factor flagging, metadata extraction, contract comparison, and due-diligence Q&A — always with citations surfaced and a human making the final call.

Use the active MCP tool schemas and [Box MCP tool documentation](https://docs.box.com/en/box-mcp/tools) for Box AI inputs and limits. Start with standard extraction unless the user explicitly requests Enhanced Extract. Flag partial or unprocessed inputs when a tool reports truncation or incomplete coverage.

---

## Common Confirmation Patterns

Reusable phrasings for the human-in-the-loop confirmations the legal skills require.

### Risk Rating
"Here are the factors I found: [...], with citations from Box. Under your firm's criteria, which rating applies?" (The agent presents facts; the firm's criteria and attorney determine the rating.)

### Permissions
"I'll grant [person] [role] access to [folder/file]. They can [permissions]. Proceed?"

### Routing
A Box file comment is visible to collaborators. Confirm the file and comment text. A plain comment does not prove that the attorney received a notification. Use an available, approved assignment or mention action when notification is required, or report that notification remains unverified.

"Based on [practice area/risk/type], I recommend routing to [attorney]. Correct, or assign to someone else?"

### Document Completeness
"Firm requires: [list]. Found: [list]. Missing: [list]. Proceed with assessment?"

### Metadata Template
"Do you have a Box metadata template for [type]? If yes, scope and template key?"

### Thresholds
"What is your firm's threshold for [matter value/expiration alert/risk escalation]?"

### External Sharing
"Before sharing with [external party], confirm: (1) Permission level? (2) Folders? (3) Expiration? (4) Link or collaboration?"
