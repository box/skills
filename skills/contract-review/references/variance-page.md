# Variance report page

Load `box-brand-kit` first. Embed every issue as data; the page doesn't call Box. Design the one view an attorney forwards to the deal lead: "here's where the Northwind MSA sits against our playbook, and these four need a decision."

1. **Hero band (Navy):** wordmark **box**; "<Contract>: variance report"; "Against <playbook> and <template> · version <id> · reviewed <date, time>"; a classification chip if classified; the summary ("4 issues outside fallback. Start with the liability cap and the auto-renewal.").
2. **Three tiles:** **Outside fallback or walk-away** (accent; if zero, "None outside fallback" and the accent moves to Uncovered); Within fallback; Uncovered.
3. **Toolbar:** severity chips (All · Outside fallback · Walk-away · Within fallback · Uncovered · Not rated) with counts; type chips (Changed · Missing · Added · Definition); search over clauses and excerpts; "Show matching clauses" toggle (off by default) for a full clause walk.
4. **Issue table:** # · clause · template/playbook position (with locator) · contract position (with locator) · type · severity chip (text plus colour) · playbook fallback (✓ when text is supplied). Sort Walk-away, Outside fallback, Within fallback, Uncovered, Not rated, then clause order. Sticky header; scroll inside the card at 375px.
5. **Issue drawer** (click or Enter; Esc closes): contract and playbook/template excerpts side by side (stacked on phones) with sections; the factual difference in a sentence; "Preliminary under playbook: <tier, quoting the criterion>"; "Decision needed: <…>"; the playbook's fallback text in a quote block with "Copy fallback text" (only when supplied); "Open contract in Box" (`https://app.box.com/file/<id>`).
6. **Captured terms:** counterparty, type, effective, end, renewal, notice, value, governing law, liability cap, each with confidence (Low as a chip) and page; a line saying whether they were saved to Box metadata (template) or not yet.
7. **Coverage** (only if true): exhibits not attached; unreadable pages; text possibly past Box AI's first 1 MB; baseline silent on <n> clauses.
8. **Boundary line:** "Preliminary analysis for attorney review. Severity follows <playbook>; risk, materiality and approval are attorney decisions."
9. **Footer:** "Generated from your Box content · as of <time>". "Private until you share it. Contains internal playbook positions."

No differences: "This contract matches <playbook> on every clause we checked." with the full clause table. Filter with no rows: "No issues match these filters." with "Clear filters".

Don't: add "Post to Box" or "Save metadata" buttons, invent fallback text, rate a row the playbook doesn't cover, or show sample rows.
