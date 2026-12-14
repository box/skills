# Outside counsel guidelines review

For law-firm legal ops, billing, risk and relationship partners checking a client's OCGs (billing guidelines, panel terms) against the firm's playbook. Followed from `contract-review`; its shared rules apply.

Pipeline: resolve the OCG and basis → read both → classify each requirement → cited issue register with owners → comments when asked.

## 1. OCG and assessment basis (one turn)

**OCG:** a link or id, or flat searches in parallel (`<Client> AND "outside counsel guidelines"`, `<Client> AND OCG`, `<Client> AND "billing guidelines"`; `{ "limit": 10, "fields": ["modifiedAt","pathCollection","extension","size"] }`), merged by id. Prefer the latest effective version; two plausible: list with dates, ask.

**Basis** (decide before analysis): **Playbook comparison**: the user named or supplied a playbook, or search the same turn `"OCG playbook" OR "outside counsel guidelines playbook" OR "billing guidelines playbook" OR "OCG positions" OR "client guidelines standards"`, drop drafts; one clear playbook: use and name it. **OCG-only assessment**: the user said there's no playbook or not to use one (that is the confirmation). **Neither clear:** ask once ("Which playbook? I found <A>. Or say there isn't one and I'll assess the OCG alone: obligations, approvals, deadlines, ambiguities, no firm-policy variances"). Never pick silently.

`get_file_details` on the OCG `fields: ["file_version","size","classification","has_collaborations"]`: the register applies to that version.

## 2. Read (parallel)

`get_file_content` on the OCG and playbook. If comments may be posted: `list_item_collaborations` `{ "items": [{ "id", "type": "file" }] }` and `who_am_i` (different login domain = external, often the client).

**Very long OCGs** (cut-off text or 80+ pages): `ai_qa_multi_file` `{ "file_ids": [OCG, playbook], "question": "For OCG sections <range>: list each requirement with section number, and quote the playbook position on the same topic with its section number, or say the playbook is silent." }`, one range per call, in sequence. *Without Box AI:* work through the text in the same ranges; unread sections are *not assessable*.

## 3. Make sense of it

**Review every section, schedule and appendix** with an internal ledger (section, locator, requirements, status assessed / issue raised / no issue / not assessable, issue ids). Check `references/ocg-taxonomy.md` (Coverage topics) for skipped typical topics; a topic the OCG doesn't address isn't an issue but goes in coverage. Return a compact summary ("41 sections assessed, 2 appendices unreadable") unless the full ledger is asked for.

**Label each issue with the narrowest type** from the taxonomy: playbook variance, process change, approval or exception, deadline or reporting duty, ambiguity, internal conflict, uncovered requirement, attorney decision. **Playbook variance** only when a cited OCG term differs from a cited playbook position; playbook silent → **uncovered requirement**. In OCG-only mode never use *playbook variance* or say the firm is non-compliant.

**Split** requirements whose impact, owner or fix differ (a 0.1-hour increment rule and a block-billing ban; an invoice deadline and an e-billing format); keep together when splitting misleads (a rate cap and its exception process).

**First in the register (real money and risk):** invoice deadlines with forfeiture ("over 90 days not paid"), rate freezes and caps, staffing limits (no first-year associates, timekeeper approval), non-billable categories, expense bans, budget approval and overrun rules, security and breach-notice hours, audit rights over billing records, unilateral changes, conflicts waivers and positional conflicts, anything conflicting with the engagement letter. **Internal conflicts** (two invoice deadlines) are their own type; cite both locations.

**Citations:** section number and heading, page or paragraph, short exact excerpt; cite the OCG and playbook, never the AI answer.

**Owner:** the playbook's ownership map, else the fallback in the taxonomy; the team with the first concrete action, plus a supporting team only if needed. A recommendation, not an assignment; name a person only if the firm's map does.

**Each issue:** id (`OCG-01`…), type, citations, requirement, variance or concern, concrete impact (unpaid invoices, write-offs, breach), suggested resolution (accept and implement, seek exception, clarify, escalate), owner, attorney decision if any. Keep source facts, supported impact, labelled inference and attorney decisions apart; no final legal advice, deviation approval, binding risk rating or assignment.

## 4. Show it

If your client renders pages, build the **issue register page** (`references/register-page.md`; it holds playbook positions, say so once). In chat two sentences: the headline ("14 issues; the 60-day invoice forfeiture and no-first-year rule need Billing and the matter team first") and the comment offer. Text:

```
**<Client> OCG (v<version>) vs <playbook | OCG-only>: <n> issues · <n> approvals · <n> deadlines**
Coverage: <n> sections assessed · <gaps>
| ID | Type | OCG cite | Requirement / concern | Impact | Resolution | Owner |
| OCG-01 | Deadline or reporting duty | §5.2 Invoicing | Invoices over 60 days old not paid; playbook allows 90 (Playbook §3.1) | Write-offs | Calendar 45-day internal deadline; seek 90-day exception | Billing Operations |
By owner: Billing Operations 5 · Matter Team 3 · … · Attorney decisions: <one line each>
```

## 5. Comment on the OCG (only when asked)

A review request alone shows the register and posts nothing. A request for comments covers all issues: one self-contained comment per independent issue. *Without `create_file_comment`:* give every comment in register order, in this format (external-safe if applicable), with section and OCG link.

1. **Audience:** external collaborators on the OCG → **external-safe** form (no playbook text, internal positions or privileged analysis) and the card below.
2. **Format** (≤1000 chars; shorten wording before dropping an element):
   ```
   OCG-03 · Approval or exception
   Citation: §4.1 Staffing ("no first-year associates without prior written approval")
   Risk/impact: unapproved timekeepers' time may be written off
   Suggested resolution: request standing approval for named associates
   Recommended owner: Matter Team (support: Legal Operations)
   ```
   External-safe keeps the citation, a neutral description and the owner label; the playbook comparison and impact become "Internal review item".
3. `create_file_comment` `{ "file_id": "<OCG id>", "message" }`, one at a time in register order.
4. Verify with `list_file_comments` `{ "file_id", "limit": 100 }` (page by `offset`); report "Posted 14 of 14" or name failures.

A plain comment doesn't @mention or notify a team; don't say it does.

## Confirm before writing

No card for requested comments on an OCG with internal collaborators only. **One card, then go** when the file has **external collaborators**: name the external domains, say every comment is visible to them, show the external-safe wording of the first. **Ask one question** if intent is unclear ("Post one comment per issue on the OCG in Box?").

## Next step and edge cases

Many billing issues → offer a one-page billing checklist for the matter team; OCG conflicts with the engagement letter → `compare-documents`. Scanned OCG: OCR from `get_download_url` if a shell and OCR tool exist (say so), else ask for a searchable copy. Several versions: use the latest effective, mention the older, offer compare. Classified file: note it in the register header and before posting.
