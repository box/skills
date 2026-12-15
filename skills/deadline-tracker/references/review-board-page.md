# Review board page

Load `box-brand-kit` first.

- **Hero band (Navy):** wordmark **box**; "<Library>: documents due for review"; "<n> documents · dates from <template | the documents (Box AI) | the documents (read from the file text) | both> · default cycle <n> months (<your rule | default>) · as of <date>"; the summary sentence.
- **Tiles:** Overdue (accent above zero), Due in 30 days, Due in 31–90 days; "No date found: <n>" muted under the third.
- **Board:** a column per bucket (stacked at phone width). Row: document number and title linked to `https://app.box.com/file/<id>`, version, owner, due ("41 days overdue" / "in 12 days"), basis chip ("metadata", "stated", "effective + 24 mo", "estimated"), tags ("changed in Box since", "dates disagree", "check owner"), one-line change summary.
- **Controls:** filter by owner, subfolder and tag; search; a **default cycle** selector (12 / 24 / 36 months) that recomputes "+ cycle" and "estimated" rows client-side while keeping baseline counts visible; Download CSV of the current view (document number, title, link, version, owner, effective, last reviewed, due, basis, bucket, tags, change summary).
- **Row drawer:** each date with its source and cited passage, the revision-history entries, "Open in Box".
- **Lists below:** No date found; Housekeeping (superseded files in the live folder); Later (count and toggle).
- **Footer:** "Generated from your Box content · as of <time>". Nothing due: "Nothing is overdue or due in the next 90 days. Next due: <title>, <date>."
- No buttons that write to Box or notify owners.
