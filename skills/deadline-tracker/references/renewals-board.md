# Renewals board

Load `box-brand-kit` first. Design the view a general counsel would forward: "here's what needs a decision this month, and the one we already missed".

## Live dashboard (metadata path only, where the client offers dashboards)

Each tile and chart is a `search_files_metadata` query (`from` = `enterprise_<id>.<templateKey>`, values via `query_params`, window recomputed from today). Label it "Contract renewals · <template name>". Private until shared; viewers see only contracts their own Box access allows. Elements: tile **Notice deadlines in the next 14 days** (accent; deadline = end − notice, keep 0–14 days); tile **Renewals this quarter** (count, with total value if there is a value field); tile **Missed, auto-renews** (auto-renew yes, end ≥ today, end − notice < today); the ranked table from the Upcoming query; chart **Notice deadlines by month** (next 6 months, auto-renew vs fixed term, current month highlighted). Use the bucket thresholds from the reference so it flags what the board would.

## Page (action board)

Embed every row as data; the page doesn't call Box.

1. **Hero band (Navy):** wordmark **box**; "Contract renewals"; "<scope> · next <n> days · from <template | Box AI reading <n> contracts | the text of <n> contracts> · as of <date, time>"; the one-sentence headline.
2. **Three tiles:** Notice deadlines in 14 days (accent), Renewals this quarter (with value), Missed auto-renews ("None missed" at zero, with the accent staying on the first tile).
3. **Toolbar:** bucket chips with counts (All · Missed · Act now · Plan · Watch · Fixed term · Can't rank); "Auto-renew only"; search; "Download CSV" of the current view (dates `YYYY-MM-DD`, raw numbers, currency column).
4. **Board table** (bucket → deadline → value desc): counterparty linked to `https://app.box.com/file/<id>` (file name muted; amendments as "+ Amendment 2" links); end date (chip "rolled forward" when computed); notice deadline; days left (negative = "missed") with a status chip (Missed danger, Act now warning, Plan, Watch, Fixed term); auto-renew ("Yes, 12 mo" / "No"); value; one-line recommended action; a Copy button with the prompt `Draft a non-renewal notice for <counterparty> under the <file name>, citing the notice clause, to be sent by <send date>.` (fixed term: `Draft a renewal check-in email to the business owner for the <counterparty> agreement ending <end date>.`). Sticky header; scroll inside the table only at 375px.
5. **Row drawer** (click or Enter; Esc closes): every date and number with its source (metadata field, or cited passage, page and confidence), the notice clause text, flags with reasons, "Open in Box".
6. **Can't rank:** contracts with no or unreadable dates, linked, with what's missing.
7. **Notes** (one line each, only if true): search cap, files dropped (drafts, NDAs), contracts already ended, values with no confidence scores, files possibly past Box AI's first 1 MB.
8. **Footer:** "Generated from your Box content · as of <time>". "Private until you share it. Dates are what the contracts say; legal or procurement decides what to do."

Empty: "Nothing needs notice in the next <n> days." plus the next upcoming contract. A filter with no rows: "No contracts match these filters." with a working "Clear filters".

Don't: add "Send notice" or "Save to Box" buttons (the page can't act in Box or send mail), sample rows, or rounded stored values.
