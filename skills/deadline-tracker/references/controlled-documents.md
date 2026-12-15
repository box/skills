# Controlled documents due for review

Type steps for `deadline-tracker` (common flow, saving and confirmation are in its `SKILL.md`). **Save template:** display name "Controlled document", key `controlledDocument`; fields documentNumber, version, effectiveDate, nextReviewDate, reviewCycleMonths, owner.

## 1. Scope and rules (parallel)

**Scope:** a folder (`search_folders_by_name` `{ "folder_name", "limit": 10 }`; several → `get_folder_details` `path_collection`, ask); a hub (`list_hubs`, match `title`, `get_hub_items` `{ "hub_id", "limit": 100 }`, follow `next_marker` ≤5 pages); else all their Box.

**Templates:** `list_metadata_templates` `{ "scope": "enterprise", "limit": 10 }`, keeping `templateKey`, `displayName`, `scope` (`enterprise_<id>`), field keys, names, types; page only if no candidate. A candidate has a next-review, review-due, last-reviewed, periodic-review, effective or approved date field, ideally with document number, owner, version or status.

**Rules:** the user's cycle wins ("SOPs every 2 years"), then the document's stated cycle, else **24 months for SOPs and work instructions, 12 for policies**, said on the board and adjustable. Windows: overdue, due in 30 days, due in 31–90.

## 2. Path A: dates in metadata

1. `get_metadata_template_schema` `{ "scope": "enterprise", "template_key" }`.
2. `search_files_metadata` `"from": "enterprise_<id>.<templateKey>"`, `"ancestor_folder_id": "<folder id or 0>"`, `"limit": 100`, `"fields": ["metadata.enterprise_<id>.<templateKey>.<field>"…]` (entries already carry id and name; get owner and modified date with `get_file_details` for the documents on the board), with: a next-review field → `"query": "<nextReview> <= :horizon"`, `"query_params": { "horizon": "<today+90d>T23:59:59Z" }`; only an effective or last-reviewed field → `"<lastReviewed> <= :cutoff"` with cutoff = today + 90d − shortest cycle, due = date + cycle; a status field → add `AND <status> = :effective` to keep retired and draft documents out.
3. In parallel `"<dateField> IS NULL"` (a finding: "14 SOPs have the template but no review date").

Queries return ≤100 and don't page: if one returns 100, split into overdue / 0–30 / 31–90 and say "first 100 shown" for any still full. An empty result usually means the template isn't applied here: use Path B, don't report "nothing due".

## 3. Path B: read dates from the documents

No template, not applied here, or the user asked to check the documents.

1. **Inventory:** folder → `list_folder_content_by_folder_id` `{ "limit": 1000, "offset": 0, "fields": ["name","extension","modified_at","owned_by"] }`, subfolders two levels down in parallel; no folder → `search_files_keyword` `{ "query": "SOP OR \"standard operating procedure\" OR policy OR procedure OR \"work instruction\" OR guideline", "limit": 200, "fields": ["modifiedAt","ownedBy","pathCollection","extension"] }`. Drop drafts, templates, forms, training copies by name (count them). **Cap 300**, then ask which subfolders or types first.
2. **Extract:** `ai_extract_structured_from_fields` `{ "file_ids": ["<one id>"], "fields" }`, **one file per call** (multi-file merges dates), 10 parallel, wait on 429:

```json
[
 { "key": "documentNumber", "type": "string", "displayName": "Document number", "prompt": "The controlled document number, e.g. SOP-QA-012." },
 { "key": "version", "type": "string", "displayName": "Version", "prompt": "Current version or revision number." },
 { "key": "effectiveDate", "type": "date", "displayName": "Effective date", "prompt": "Date this version became effective or was approved, not the print date." },
 { "key": "lastReviewedDate", "type": "date", "displayName": "Last reviewed", "prompt": "Most recent periodic review date, if stated apart from the effective date (often revision history 'periodic review, no change')." },
 { "key": "nextReviewDate", "type": "date", "displayName": "Next review", "prompt": "Next review or review-due date, if stated." },
 { "key": "reviewCycleMonths", "type": "float", "displayName": "Review cycle (months)", "prompt": "How often it must be reviewed, in months, if stated (annually = 12)." },
 { "key": "owner", "type": "string", "displayName": "Owner", "prompt": "Owner, author or responsible function in the header or approval block." },
 { "key": "status", "type": "enum", "displayName": "Status", "options": [{"key":"Effective"},{"key":"Draft"},{"key":"Superseded"},{"key":"Retired"},{"key":"Not stated"}], "prompt": "The status stated on the document." }
]
```

**Without Box AI:** read the same fields from header, approval block and revision history. With a shell reaching Box download hosts, `get_download_url` and parse first pages and the revision table (cap 300); else `get_file_content` in waves of 10, **cap 40** (offer the next 40). Keep revision entries for step 4 and a ≤20-word quote per value; "stated in the text" replaces HIGH/MEDIUM confidence.

## 4. Compute and rank

**Due date, in order of trust:** stated next-review → last reviewed + cycle → effective + cycle → Box `modifiedAt` + cycle, marked **estimated** (files get edited or re-uploaded without review). Show each row's basis.

**Buckets:** Overdue (by days) → Due in 30 → Due in 31–90 → Later (count) → **No date found** (itself a finding in a controlled library). Within a bucket rank by days, then names suggesting higher impact (quality manual, CAPA, deviation, batch release, data integrity, safety, AML, privacy, information security), saying impact is inferred from names.

- **Retired, superseded, draft** stay off the list; a superseded version beside its replacement goes under "housekeeping" (someone may still use it).
- **Edited since review:** `modifiedAt` >30 days after the effective or last-reviewed date → "changed in Box since <date>" (uncontrolled edit, or dates not updated).
- **Owner:** document, then metadata, then `ownedBy`; departed owner or a service account on many files → "check owner".
- **Grace periods:** only if the user states one. **Dates disagree** (metadata vs document): show both, use the earlier.
- Fitness for use is the document control owner's call.

**What changed since last review** (Overdue and Due in 30, cap 25): `ai_qa_single_file` `{ "file_id", "question": "List the revision history entries: version, date, author, change. Say which are after <last reviewed or effective date>. If none, say so." }`, one after another; without Box AI use the entries from step 3 or `get_file_content` (same cap). One line each ("v4 (Mar 2026): added remote batch release; v3 periodic review, no change"); no table → "no revision history in the document". This is the document's own record, not a Box version comparison.

Summary: "62 SOPs checked: 7 overdue (oldest 5 months), 4 due in 30 days, 9 in 90. 3 have no review date."

## 5. Show it

Review board per `references/review-board-page.md`; in chat the headline, the most overdue item, the save offer. Text fallback:

```
**<Library>: <n> overdue · <n> due in 30 · <n> due in 90 · <n> no date**
Dates from <source> · cycle <n> months (<rule source>) · as of <date>
| Due | Document | Ver. | Owner | Basis | Since last review |
| 41 days overdue | [SOP-QA-012 Deviation handling](https://app.box.com/file/<id>) | 3.0 | QA Ops | effective + 24 mo | v3 (2024): new CAPA link |
No date found: <linked names> · Housekeeping: <superseded files>
```

Over 25 rows: overdue and due-in-30 in full, the rest as counts, CSV on request.

## Next step and edge cases

New regulation behind the review → `policy-gap-check`; two versions of one SOP → `compare-documents`. Nothing found: ask whether the library is elsewhere. Metadata query fails: check `from` and keys with `get_metadata_template_schema`, then Path B. Scans: "No date found", noted "scan" (without Box AI OCR page one and the revision history if a shell allows). Long manuals: revision histories can sit at either end.
