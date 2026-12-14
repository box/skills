# OCG issue register page

Load `box-brand-kit` first. Embed every issue as data; the page doesn't call Box. Explorer pattern sliced by owner. Design the one view legal ops forwards to the teams: "here's what Acme's new OCG asks of each of us."

1. **Hero band (Navy):** wordmark **box**; "<Client> outside counsel guidelines: issue register"; "Version <id> · against <playbook> | OCG-only assessment · as of <date, time>"; link to the OCG (`https://app.box.com/file/<id>`); classification chip if classified; the summary.
2. **Three tiles:** Issues; **Approvals or exceptions needed** (accent; if zero it moves to deadlines); Deadlines and reporting duties.
3. **Owner chips** with counts (Billing Operations 5, Matter Team 3…), clicking filters, "All" resets; type chips (the eight types) with counts.
4. **Register:** ID · type chip · OCG citation (section and heading) · requirement or concern (one line) · impact · suggested resolution · owner (support team muted) · comment status (Posted ✓ / —). Sort approvals and deadlines first, then OCG section order; search over all text; sticky header; scroll inside the table at 375px.
5. **Issue drawer** (Esc closes): OCG excerpt with locator; playbook excerpt with locator (comparison only); the factual difference; impact (inference labelled "inference"); suggested resolution; attorney decision needed; the exact comment text with "Copy comment".
6. **By owner:** each team's issue ids and first actions, with a "Copy for <team>" button (plain text hand-off).
7. **Coverage:** sections assessed, sections not assessable with reasons, coverage topics the OCG doesn't address.
8. **Boundary line:** "Preliminary review for the responsible attorney. Owners are recommendations, not assignments; no deviation is approved here."
9. **Footer:** "Generated from your Box content · as of <time>". "Private until you share it. Contains internal playbook positions."

No issues: "No issues found against <playbook>." with the coverage summary. Filter with no rows: "No issues match these filters." with "Clear filters". Don't add a "Post comments" button (comments are posted from the conversation), a risk score, an approval control or sample rows.
