# Checklist explorer page

Load `box-brand-kit` first. Embed every row as data; the page doesn't call Box. Design the one view someone would forward to the approver: "here's the Northwind file, and these four things are holding it up".

1. **Hero band (Navy):** wordmark **box**; "<Folder>: completeness check"; "<Checklist> · <default rules | your rules: <file>> · <n> files read · as of <date, time>" (say so if an as-of date other than today was used: closing, submission deadline); the summary sentence.
2. **Three tiles:** **Complete** ("<pct>%", "<present> of <applicable> items", thin Box Blue bar); **Missing** (count, "<n> unsigned · <n> to review" muted); **Expired** (count, "<n> expiring in 30 days" muted). The accent goes on the first the approver must act on: Missing, else Expired, else Complete ("Ready for review").
3. **Toolbar:** status chips (All · Missing · Expired · Unsigned · Needs review · Present · Not applicable, with counts); search across items, evidence file names and notes; group by section (default) or status; "Download CSV" of the current view (item id, item, section, status, evidence file, Box link, document date, expiry, signed, entity, note; dates `YYYY-MM-DD`); "Showing 18 of 42".
4. **Checklist,** grouped by section with "<present>/<applicable>": item id · item (requirement muted, e.g. "per beneficial owner") · status chip (label plus colour, never colour alone) · evidence (files linked to `https://app.box.com/file/<id>`, several if several instances) · key date ("expires in 12 days") · note ("older than 3 months", "1 of 3 owners"). Per-instance items show chips per expected instance ("J. Doe ✗", "Q2 ✗"). Sort within a group: Missing, Expired, Unsigned, Needs review, Present. Sticky header; scroll inside the table only at 375px.
5. **Row drawer** (click or Enter; Esc closes): the rule applied ("Proof of address within 3 months: default rule"), each candidate file with extracted values, confidence and cited passage with page, and for Needs review the exact question a person must answer. Buttons "Open in Box" and "Copy note".
6. **Collapsible lists:** unmatched files (linked, with extracted type and date: the missing item is often here under an odd name); not applicable (with reasons); not yet due.
7. **Notes** (one line each, only if true): default rules in use, files skipped, unreadable scans, values read from text without confidence, files possibly past Box AI's first 1 MB.
8. **Footer:** "Generated from your Box content · as of <time> · for review by <role>". "Private until you share it. This file contains personal data." (when it does).

Empty: "No documents found in <folder>." plus what was there. Filter with no rows: "No items match these filters." with "Clear filters". Everything present: "All <n> items present. Ready for <role> review."

Don't: draw "Save to Box", "Mark as reviewed" or "Request document" buttons (recording happens in the conversation), show placeholder rows, or print ID numbers, account numbers or dates of birth; the file link is enough.
