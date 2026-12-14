# Classify by name and extension

Use these first; they settle most files without reading them. Match case-insensitively on the name without its extension; the more specific rule wins ("Contoso MSA invoice dispute.docx" is correspondence, not an invoice: send it to content classification).

## Document types from the name

| Category | Name signals | Usual extensions |
|---|---|---|
| Invoices | `invoice`, `inv-`, `inv_`, `bill`, `INV` followed by digits | pdf, xlsx |
| Receipts and expenses | `receipt`, `expense`, `reimburse`, `uber`, `taxi`, `hotel folio` | pdf, jpg, png, heic |
| Purchase orders | `PO`, `purchase order`, `PO-` followed by digits | pdf, xlsx |
| Contracts | `agreement`, `MSA`, `SOW`, `statement of work`, `NDA`, `contract`, `addendum`, `amendment`, `order form`, `lease`, `terms` | pdf, docx |
| Statements | `statement`, `stmt`, `bank`, `account summary` | pdf, csv |
| Tax and payroll | `W-2`, `1099`, `W-9`, `payslip`, `payroll`, `VAT return`, `tax` | pdf |
| Presentations | `deck`, `slides`, `presentation`, `pitch`, `QBR` | pptx, key, pdf |
| Spreadsheets and exports | `export`, `report`, `data`, a date stamp like `2026-10-01` with csv | xlsx, csv, tsv |
| Meeting notes | `notes`, `minutes`, `agenda`, `1:1`, `standup` | docx, boxnote, md, txt |
| Scans (need content) | `scan`, `scanned`, `img_`, `document (`, `untitled`, all digits | pdf, jpg, png, tiff |
| Screenshots | `screenshot`, `screen shot`, `Screen Recording`, `CleanShot` | png, jpg, mov, mp4 |
| Design, media, archives, installers | — | psd, ai, sketch, fig, svg, mp4, mov, wav, mp3, zip, 7z, rar, tar, gz, dmg, exe, msi, pkg |

## Other signals in a name

- **Party or project:** a word that matches an existing subfolder name (case-insensitive, ignoring "Inc", "Ltd", "LLC") sends the file there, ahead of type. Two subfolders match: use the longer match; still tied, send to review.
- **Dates:** `2026-03-14`, `20260314`, `Mar 2026`, `Q1 2026`, `FY26` give the year for year subfolders.
- **Versions:** `v2`, `v3`, `final`, `final final`, `rev`, `redline`, `draft`, `(1)`, `copy`, `- Copy`. File versions together; tag `draft` on drafts; treat `(1)` and `copy` with an identical size as duplicates.
- **Office lock and temp files** (`~$…`, `.tmp`, `.DS_Store`, `Thumbs.db`): list them as clutter and leave them alone.

## When the name isn't enough

Unsettled files go to content classification (step 3b): generic names, scans, a type signal that conflicts with the extension (an `invoice.pptx`), or a document whose party isn't in the name and the user sorts by party.
