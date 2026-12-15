# Intake brief page (legal-intake)

Load `box-brand-kit` first and use its tokens, type and footer. Embed all data at render time; the page doesn't call Box. Pattern: brief / one-pager. It should read in ninety seconds and print cleanly on two pages.

## Layout, top to bottom

1. **Hero band (Navy).** Wordmark **box**. Title: "<Client>: intake brief". Subline: "<Matter description, short> · intake folder <name> · checked against <checklist name | generic starting list> · as of <date, time>". Link to the folder (`https://app.box.com/folder/<id>`).
2. **Three stat tiles.** Requirements met (n of N) · Missing · Needs a human look (Present but not assessed). The **Missing** tile carries the accent; if zero, move it to Needs a human look; if both are zero, say "Complete on the checklist" with no accent.
3. **Urgent band** (only when a cited deadline is within 30 days): the date, "in <n> days", what it is, and the citation. Warning status colour plus the word "Urgent".
4. **Checklist table.** Requirement · Status chip (Present and assessed / Present but not assessed / Missing / Not applicable, text label always) · Evidence (file link and page) · Limitation · Next action. Sort: Missing, Present but not assessed, then the rest in checklist order.
5. **Matter facts.** Two-column definition list: client, aliases, type, jurisdiction, beneficial owners, matter type, venue, value, nearest deadline, fee arrangement, billing contact. Each value has a superscript source link; conflicting values shown together with both sources and a "Conflict" chip.
6. **Risk indicators.** One card per indicator: what was observed, the citation, and why it matters (one line). Heading note: "Observations for the reviewing attorney; not a risk rating."
7. **Screening names.** Table: Name · Role (client, owner, affiliate, adverse, counsel) · Where it appears · "Copy all names" button (copies a plain list for the conflicts system). Note: "Run these through the firm's conflicts and sanctions systems. No clearance is made here."
8. **Routing suggestion.** Practice group, the reason in one line, and whether it came from the firm's map or the generic fallback.
9. **Engagement letter.** Link to the generated draft with "Draft, not approved" chip and any unfilled tags; or "Not generated yet".
10. **Footer.** "Generated from your Box content · as of <time>". "Private until you share it. Contains screening information."

## Don't

- No accept or reject button, no risk score, no "cleared" label.
- No sample rows; every value comes from the run.
