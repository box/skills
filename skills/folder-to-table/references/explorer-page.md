# Explorer page

Load `box-brand-kit` first. Embed every row as data; the page doesn't call Box. Design the one view someone would forward: "here are all 48 contracts, and these 3 need a look".

1. **Hero band (Navy):** wordmark **box**; "<Folder or hub> as a table"; "<n> files · <n> fields · extracted with <template | Box AI fields | the file text (Box AI not used)> · as of <date, time>"; the summary sentence.
2. **Three tiles:** files read ("<n> skipped" muted for images, archives, over the cap); complete rows (every field filled at HIGH or MEDIUM); **cells to check** (LOW + missing + outliers), which takes the accent, or "Nothing to check" with the accent on complete rows.
3. **Toolbar:** search across cells and file names; flag chips (All · Needs a look · Missing · Low confidence · Outliers · Drafts) with counts; per-column filters (dropdown for enums, min–max for numbers and dates); "Download CSV" of the **current filtered view** (file name, Box link, each field, a `flags` column; dates `YYYY-MM-DD`, numbers unformatted, currency in its own column; also give the CSV in chat if downloads are blocked); "Showing 12 of 48".
4. **Table:** first column the file name linked to `https://app.box.com/file/<id>` with the parent folder muted; one column per field in the user's order; header click sorts (asc → desc → original) by value, not text; flagged cells get a chip with a text label ("Low", "Missing", "Check") plus colour, missing cells "—"; a last column of row flags ("Lapsed renewal · value 100× median"); sticky header and first column, scroll inside the table only at 375px; default sort needs-a-look first, then the first date column.
5. **Row drawer** (click or Enter; Esc closes): per field the value, confidence and the cited passage from `reference` with page ("p. 4: '…'"), conflicting citations together; "Open in Box", "Copy row" (tab-separated).
6. **Notes** (only if true): the cap ("First 200 of 812 files, most recently modified"), skipped files, values read from text without confidence, files possibly past Box AI's first 1 MB, fields not in the template.
7. **Footer:** "Generated from your Box content · as of <time>". "Private until you share it."

No rows: "No documents to tabulate in <folder>." plus what was found. Filter with no match: "No rows match these filters." with "Clear filters".

Don't: draw a "Save to Box" button (saving happens in the conversation), round or reformat data values, or show placeholder rows.
