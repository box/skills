# Grant and award closeout

Type steps for `deadline-tracker` (common flow, saving and confirmation in its `SKILL.md`).

## 1. Scope

`search_folders_by_name` for one grant folder, or list a parent folder of awards (one subfolder per award, `list_folder_content_by_folder_id`, `limit` 1000). **Cap 25 awards**; for more, ask for the funder or end-date range.

Per award, keep: the award or notice of award, amendments and no-cost extensions, the reporting schedule, budget, and everything filed under reports, financials, subawards, equipment and correspondence.

## 2. Read the terms (one file per call, 10 in parallel)

`ai_extract_structured_from_fields` on the award and each amendment: award number; funder and programme; recipient; period of performance start and end (the latest amendment's end date governs, show the original beside it); award amount; closeout deadline rule ("within N days of the end date"); required final reports (financial, performance, inventions, property); record retention period and its starting point; special conditions; subaward flow-down.

**Without Box AI:** `get_file_content` on the award and each amendment (cap 15 awards; offer the rest), with a ≤20-word quote and section for each term.

**Never apply deadlines or retention periods from memory.** Funder terms and uniform requirements differ by award, so use only what the award text and the user's own policy state. If the award doesn't state one, say "not stated in the award" and ask.

## 3. Check the folder

List what exists and label by name and read text: final financial report (signed?), final performance report, equipment or property inventory, subrecipient closeout letters, invention disclosures, time and effort certifications, unspent-balance statement, funder acknowledgement of closeout. Status each required item **Filed** (with date), **Missing**, **Draft or unsigned**, or **Not required** (the award doesn't call for it).

Compute dates from the stated terms: closeout due = end date + the stated number of days; **overdue** when past today; **retention until** = the stated starting point + stated period. Show the arithmetic and its source clause.

**Watch for:** an extension whose letter isn't in the folder, a subaward with no closeout letter, a financial report whose period ends before the award's end, and a balance statement with a non-zero figure (quote it; whether to return funds is the grants officer's call).

## 4. Show it

```
**<n> awards · <n> closing in 90 days · <n> overdue · <n> items missing**
Terms from each award agreement · deadlines as the award states them · as of <date>

| Award | Ends | Closeout due | Missing | Source |
|---|---|---|---|---|
| Riverside Literacy 24-117 | 2026-12-31 (ext. from 2026-06-30) | 2027-03-31 (90 days after end) | final financial report; subaward closeout (Lakeview) | [Award §7.3](https://app.box.com/file/<id>) |
```

If your client renders pages, build a closeout board (`box-brand-kit`) with the nearest deadlines first.

## 5. Save (only when asked)

If `create_box_note` isn't available, give the checklist in chat. Otherwise `create_box_note` with `{ "file_name": "Closeout checklist <award> <date>", "file_content": "<markdown>" }` in the award folder. Never mark an award closed or edit any award file.

## Confirm before writing

- **No card:** the Box Note they asked for.

## Edge cases

- **Awards without an agreement in the folder:** "award terms not found"; don't estimate deadlines.
- **Multi-year awards with annual reports:** show the year's reports separately from closeout items.
