# Gap register page

Load `box-brand-kit` first. Embed every row as data; the page doesn't call Box. Design the view a head of compliance forwards to policy owners: "here's what the new rule asks, where we stand, and who should fix what".

1. **Hero band (Navy):** wordmark **box**; "<Requirement>: gap register"; "<n> obligations · checked against <library> (<n> files) · requirement effective <date, if stated> · as of <date, time>"; the summary sentence.
2. **Three tiles:** **Coverage** ("<pct>% covered", "<n> partial" muted); **Gaps and conflicts** (count, "<n> gaps · <n> conflicts" muted); **High severity** (count; takes the accent when above zero, else the accent moves to gaps and conflicts; if both are zero Coverage reads "No gaps found").
3. **Coverage bar:** one stacked bar (covered · partial · conflicting · gap), segments labelled with counts, text legend; clicking a segment filters.
4. **Toolbar:** chips for status, severity (High · Medium · Low) and strength (Must · Should · May) with counts; dropdowns for suggested owner and policy document; search across obligations, references and passages; "Download CSV" of the filtered view (ref, obligation, strength, subject, status, severity, policy file, Box link, cited passage, what's missing, suggested owner, policy version, effective date); row count.
5. **Register,** sorted severity, then status (Conflicting, Gap, Partial, Covered), then requirement order: severity chip · ref · obligation (quoted, two lines, expands in the drawer) · status chip (text plus colour) · policy (linked to `https://app.box.com/file/<id>`, version muted) · what's missing or different (one line) · suggested owner. Group toggle: subject, owner (what people forward) or policy.
6. **Row drawer** (Esc closes): full obligation and specifics; cited passage(s) with file and page beside the requirement wording; for conflicts both passages in the same layout; for gaps the files checked; drafts or superseded files that mention it; owner source ("policy header" or "Box owner"); "Open policy in Box", "Copy row".
7. **By owner:** owner · High · Medium · Low · policies affected; clicking filters the register.
8. **Notes** (only if true): 60-obligation cap, provisions skipped, drafts excluded from coverage, judged from file text without Box AI, files possibly past Box AI's first 1 MB, classified files cited.
9. **Footer:** "Generated from your Box content · as of <time> · a mapping for review, not a compliance determination". "Private until you share it."

Everything covered: "All <n> obligations are covered by approved policies." with citations still shown. Filter with no rows: "No obligations match these filters." with "Clear filters".

Don't: draw "Assign", "Notify owner" or "Update policy" buttons (notes and comments are made from the conversation), sample rows, or paraphrase in the quote columns.
