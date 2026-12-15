# Loan covenants and reporting deliverables

Type steps for `deadline-tracker` (common flow, saving and confirmation in its `SKILL.md`).

**Save template:** display name "Loan covenants", key `loanCovenants`; fields: borrower, facility, maturity, next deliverable, due date, covenant summary.

## 1. Scope

`search_folders_by_name` for the portfolio, borrower or facility folder; list two levels down (`list_folder_content_by_folder_id`, `limit` 1000). Per borrower keep: the credit or loan agreement and its amendments, the latest compliance certificates and financial statements. **Cap 30 agreements**; beyond that ask which portfolio segment to start with.

The agreement with the latest signed amendment governs a covenant: extract from the agreement and each amendment, and show the amendment's value with the original beside it.

## 2. Extract (one file per call, 10 in parallel)

`ai_extract_structured_from_fields` with `{ "file_ids": ["<one id>"], "fields": [...] }`: borrower; facility and commitment; maturity; **financial covenants** (name, definition in a few words, threshold, direction, test frequency, first test date); **reporting deliverables** (what, frequency, days after period end); **negative or affirmative covenants** with dates (insurance evidence, appraisal updates); cure or grace periods; equity cure rights; default notice terms. Add the clause reference for each.

**Without Box AI:** read agreements with `get_file_content` (cap 10; offer the rest) and fill the same fields with a ≤20-word quote and clause number. For long agreements, read the definitions, covenant and reporting articles first, and say which articles you read.

## 3. Latest figures

For each borrower, find the newest compliance certificate and financial statements (by date inside the document, not just file date) and read the figures the covenants use: stated ratio values, or the inputs (EBITDA, debt, fixed charges, liquidity). Show:

- the **stated** figure and the threshold, with citations;
- if only inputs are stated, the **arithmetic** result labelled "calculated from the stated figures; the agreement's definitions (adjustments, add-backs) may differ".

**Never state that a borrower is in or out of compliance, in default or in breach.** Show headroom as a number and leave the conclusion to the credit officer.

## 4. Calendar and ranking

Turn frequencies into the next dates from today (state the fiscal year-end you assumed). Buckets: **Overdue deliverable** (due date passed, no later certificate or statement in the file), **Due in 30 days**, **Due in 31 to 90**, **Later**. Within a bucket rank by days, then by thinnest headroom. "No document found" for a deliverable is a finding, shown as "not found in folder"; the document may sit in another system.

## 5. Show it

```
**<Portfolio>: <n> borrowers · <n> overdue deliverables · <n> due in 30 days · <n> thin headroom**
From the agreements in <folder> · figures as stated in the latest certificates · as of <date>

| Due | Borrower | Deliverable or covenant | Threshold | Latest | Source |
|---|---|---|---|---|---|
| 12 days overdue | Contoso Logistics | Q2 compliance certificate | within 45 days of quarter-end | none after Q1 | [Loan agreement §6.1](https://app.box.com/file/<id>) |
| in 20 days | Fabrikam Foods | Min. fixed charge cover | ≥ 1.20x, tested quarterly | 1.31x stated (headroom 0.11x) | [Certificate Q2](…) |
```

If your client renders pages, build a calendar board (`box-brand-kit`). For more than 25 rows show overdue and the next 30 days in full and the rest as counts.

## Edge cases

- **Amendments that restate the whole agreement:** use the restated one; show the superseded value only if it matters.
- **Borrower with no agreement in the folder:** list it as "agreement not found".
