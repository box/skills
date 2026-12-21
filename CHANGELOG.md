# Changelog

All notable changes to the Box Agent Skills (`box/skills`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project aims to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Antigravity plugin manifest at `.antigravity-plugin/plugin.json`, with the Box MCP server in `mcp_config.json` and the Box MCP guardrails in `rules/box.md` (Antigravity) and `rules/box.mdc` (Cursor). Skills stay in the shared root `skills/` directory.
- `assets/logo-padded.svg`, the Box logo with a 10% transparent margin for Antigravity's Marketplace. The other plugins keep using `assets/logo.svg`.

### Changed

- Shorten Antigravity's always-on Box rule while retaining its confirmation requirements. Cursor's rule still uses `alwaysApply: true` and no longer declares an Antigravity trigger.
- Put confirmation requirements for destructive actions, hub changes, and first file comments directly in `box-mcp` so they apply in every client that uses the skill.
- Clarify skill descriptions to distinguish connector setup from first-use guidance, document comparison from proposal scoring, and generic checklists from clinical site readiness.
- `fs-claim-snapshot` and `fs-underwriting-submission-review` move their output template, document-type list and document checklist into `references/` files, and the underwriting skill moves its saving steps there too. The rules, checks and edge cases are unchanged, and both skill bodies now fit Antigravity's 24,000-byte limit.
- Move all 13 underwriting consistency checks into `references/consistency-checks.md` without changing them.

## [2.0.0] - 2026-12-14

Added general skills for everyday Box work and industry skills for legal, financial services, and life sciences teams, and consolidated the legal workflow skills.

### Added

- Gemini plugin manifest at `.gemini-plugin/plugin.json`, alongside the Claude, Cursor, and Codex plugin folders. Skills stay in the shared root `skills/` directory.
- `box-integration-best-practices` — guidance for efficient, reliable Box API integrations and repeatable agent workflows, including bulk operations and 429 handling.
- `box-cli` as an independently installable, single-file skill for verified Box CLI operations, automation, bulk recovery, and narrow REST fallback.
- `box-mcp` as an independently installable, single-file skill for hosted Box MCP setup, tool discovery, verified operations, and permitted content analysis when Box AI is unavailable.
- General skills for everyday Box work: `configure`, `ask-box`, `catch-me-up`, `compare-documents`, `folder-to-table`, `share-safely`, `tidy-folder`, `deadline-tracker`, `completeness-check`, `policy-gap-check`, `proposal-evaluation`, `records-request`, and `box-brand-kit` for rendered pages.
- Industry skills for legal teams: `contract-review`, `legal-intake`, and `deal-room`.
- Industry skills for financial services: `fs-credit-memo`, `fs-client-review-prep`, `fs-underwriting-submission-review`, and `fs-claim-snapshot`.
- Industry skills for life sciences: `lifesci-cra-monitoring`, `lifesci-startup-edl-review`, `lifesci-site-feasibility`, and `lifesci-gxp-qc-review`.
- General and industry skills share one set of rules: they check which Box tools are available, ask before reading file text when Box AI is off or refuses, hand changes back on read-only connections, confirm before widening access (including moves and copies into more widely shared folders), and cite their sources.
- Box Agent (`ask_box_agent`) support. The shared rules, `box-mcp`, and the Box MCP guardrails explain when to use it: research across files, folders, or hubs, items without text, and finding content keyword search misses. `ask-box` and `deal-room` use it for whole-folder and hub questions, and `ask-box` also uses it as a search fallback.
- `box-mcp` guidance for agents working in a local Box Drive folder: read and write files locally, and use MCP for search, metadata, sharing, and other server-side work.

### Changed

- Box MCP guardrails (`rules/box.mdc`) now match the skills' shared rules: short quotes used as citations no longer trigger the link-or-paste question, and the Box CLI and direct REST are used only when the user asks, never to get around a missing MCP tool.
- Claude and Cursor plugin descriptions mention the general and industry skills.

### Removed

- Retired the generic `box` skill. Install `box-mcp` for Box operations over MCP, `box-cli` for command-line work, `box-sdk-development` for application code, or `box-integration-best-practices` for integration reviews. The legal workflow skills now use `box-mcp`.
- Retired `box-legal-workflows`, `box-legal-workflows-intake`, `box-legal-workflows-contract`, and `box-legal-workflows-ma`. Use `legal-intake`, `contract-review` (with `deadline-tracker` for renewals), and `deal-room` instead.

## [0.3.0] - 2026-06-30

Restructured the plugin into a layered architecture with a foundation skill that routes to focused reference files and workflow skills. MCP capability content (previously planned as separate Layer 2 skills) was flattened into reference files within the foundation skill for better retrieval — no separate install step, no cross-skill prerequisite chaining, and lower total context usage since references load on demand.

### Changed

- **Foundation (`box`)** — reframed from a monolithic skill into a foundation and routing skill (auth/setup, MCP vs. CLI vs. REST selection, rate limits, troubleshooting). MCP capability guidance lives in focused reference files loaded selectively via the domain routing table: `references/content-workflows.md`, `references/mcp-search.md`, `references/collaboration.md`, `references/ai-and-retrieval.md`, `references/mcp-hubs.md`, and `references/mcp-doc-gen.md`.
- **Legal workflow skills** — reworked into a leaner shared-foundation model that defers judgment calls to the firm and its attorneys. `box-legal-workflows` now holds shared building blocks; intake, contract, and M&A skills each declare explicit prerequisites and point to reference files for Box tool mechanics. (~1,000 → ~280 lines total)

Previous "Layer 2 Skills" were merged into the foundation skill as references.

### Added

- `references/collaboration.md` — new standalone reference for sharing, collaborator roles, shared links, and external-sharing rules (split from `content-workflows.md` + new MCP tool guidance).
- `references/mcp-search.md` — keyword, folder-name, and metadata search via MCP.
- `references/mcp-hubs.md` — Box Hubs creation, item management, and hub-level Q&A.
- `references/mcp-doc-gen.md` — Doc Gen template registration and document generation.

### Removed

- `examples/box-prompts.md` — worked into the existing references.

## [0.2.0] - 2026-05-05

Added the legal workflow skills on top of the foundation.

### Added

- `box-legal-workflows` — shared legal concepts referenced by the other legal skills (risk rating, human-in-the-loop requirements, confidentiality, Box AI governance, collaboration roles, and metadata strategy).
- `box-legal-workflows-intake` — client intake and onboarding automation.
- `box-legal-workflows-contract` — contract review and monitoring automation.
- `box-legal-workflows-ma` — M&A virtual data room setup and management.

## [0.1.0]

Initial public release of the Box Agent Skills plugin.

### Added

- `box` foundation skill covering Box integrations, content workflows, webhooks, and Box AI retrieval, with `references/` deep dives and example prompts.
- Platform plugin packaging for Codex, Cursor, and Claude Code.
