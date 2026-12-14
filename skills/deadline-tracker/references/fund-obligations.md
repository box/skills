# Fund and side-letter obligations

Type steps for `deadline-tracker` (common flow, saving and confirmation in its `SKILL.md`). **Save template:** display name "Investor side letter", key `investorSideLetter`; fields: investor, MFN (yes/no), reporting summary, next due.

## 1. Scope

`search_folders_by_name` for the fund or investor folder; list it two levels down (`list_folder_content_by_folder_id`, `limit` 1000). Keep side letters, amendments and the governing agreement for the fund; drop drafts and redlines by name (count them). **Cap 40 documents**; beyond that ask which investors or fund to start with.

Link each side letter to its investor by the name in the document, not the file name, and to its date. Where an amendment restates a side letter, the later signed document governs; keep both and flag the pair.

## 2. Extract (one file per call, 10 in parallel)

`ai_extract_structured_from_fields` with `{ "file_ids": ["<one id>"], "fields": [...] }`. Fields: investor name; document type and date; fee or expense terms that differ from the standard; MFN right (yes/no, scope, election period); reporting obligations (what, how often, within how many days); excuse or exclusion rights; transfer or withdrawal rights; key-person terms; co-investment rights; advisory-committee seat; confidentiality or disclosure limits; anything described as "notwithstanding" the main agreement. Add a `reference` for each value (clause number and a short quote) where the tool returns one.

**Without Box AI:** `get_file_content` on each side letter (cap 15), same fields with a ≤20-word quote and clause number, "not stated" otherwise; mark "from file text".

## 3. Build the register

One row per investor per obligation: investor, obligation, trigger or frequency, deadline rule ("within 45 days of quarter-end"), clause, source link. Then:

- **Next due:** turn recurring deadlines into the next date from today (state the quarter-end or year-end you assumed), rank soonest first, and group by investor so one report can serve several.
- **MFN map:** investors with MFN rights, against the terms others negotiated that are better than the standard (lower fee, extra reporting, excuse rights). **List the pairs and the clause quotes; don't conclude that an election right is triggered.** That is for counsel.
- **Conflicts:** an obligation that sits against the main agreement or another side letter ("notwithstanding"), shown with both quotes.
- **Not stated:** fields blank in a side letter are "not stated", not "none".

## 4. Show it

```
**<Fund>: <n> investors · <n> side letters · <n> obligations**
From the documents in <folder> · as of <date> · for review by fund counsel

Next due: <date> · <investor> · quarterly report (45 days after quarter-end) · [Side letter §4.2](https://app.box.com/file/<id>)

| Investor | Obligation | Frequency / deadline | Clause |
|---|---|---|---|
| Northwind Pension | Quarterly look-through report | within 45 days of quarter-end | §4.2 |
```

If your client renders pages, build a register board with filters by investor and obligation type (`box-brand-kit`); every row links to its clause source.

## Edge cases

- **Side letter missing for an investor in the register:** list as "no side letter found", not "no special terms".
- **Scanned signature pages only:** "not read" with the link.
