# Contract renewals and notice deadlines

Type steps for `deadline-tracker` (common flow, saving and confirmation are in its `SKILL.md`). **Save template:** display name "Contract renewals", key `contractRenewals`; fields per `references/contract-extraction-fields.md`.

## 1. Window and scope (no call)

**Window:** next **120 days** unless stated ("next 90 days", "this quarter" = to its last day, "this year"); notice periods run 60–90 days, so 120 shows what's still actionable. **Scope:** a named folder or all their Box; a kind of contract ("vendor agreements", "leases") narrows search terms or the query, not the folder.

## 2. Find the source (one parallel turn)

1. `list_metadata_templates` `{ "scope": "enterprise", "limit": 10 }`, keeping `templateKey`, `displayName`, `hidden`, `scope`, field key/name/type/options; one more page only if none fits.
2. A named folder: `search_folders_by_name` `{ "folder_name", "limit": 10 }` (same names → `get_folder_details` `path_collection`, ask).

**Contract template:** name says contract, agreement, vendor, supplier, lease or procurement, **or** it has an end-date field. Roles by key and name: **End date** (end, expiration, term end, renewal date; required) · **Notice** (notice period/days number, or notice date; strongly) · **Auto-renew** (auto-renew, renewal type, evergreen; strongly) · **Counterparty** (counterparty, vendor, supplier, customer, party) · value, currency, renewal term, owner, status (nice to have). Several fit: the one mapping most roles, say which. Named template: `get_metadata_template_schema`. Skip `hidden` unless named. End-date template → **Path A**; none → **Path B**.

## 3a. Path A: query metadata (parallel)

`search_files_metadata` `"from": "enterprise_<id>.<templateKey>"`, `"ancestor_folder_id": "<id or 0>"`, `"limit": 100`, `"fields"` = every mapped field as `metadata.enterprise_<id>.<templateKey>.<key>` (bare keys return no value), values via `query_params` as RFC3339 (`end`, `notice`, `autoRenew` are the template's keys):

1. **Upcoming:** `end >= :today AND end <= :horizon`, horizon = window end + 180 days (notice falls before the end). Max 100, no paging: query 3 equal date slices in parallel, splitting any that return 100. With a notice-date field: `notice <= :windowEnd AND end >= :today`.
2. **No end date:** `end IS NULL` (can't be ranked; a finding).
3. **Any data:** `end IS NOT NULL`, `limit: 1`. Empty → nothing carries the template: Path B, say so.
4. **Stale auto-renewals** (auto-renew field): `end < :today AND autoRenew = :yes`; metadata often keeps the original end date after renewal; step 4 rolls these forward.

## 3b. Path B: read contracts

1. **Find:** `search_files_keyword` `{ "query": "agreement OR contract OR MSA OR \"master services\" OR SOW OR \"statement of work\" OR \"order form\" OR subscription OR lease OR renewal", "file_extensions": ["pdf","docx","doc"], "limit": 200, "fields": ["modifiedAt","pathCollection","extension","size"], "ancestor_folder_id": "<if any>" }`; for a kind of contract run flat `AND` queries per word in parallel and merge.
2. **Drop by name:** templates, blank forms, drafts, redlines, "for review" copies, and NDAs unless asked (count them). **Cap 200**; at the search limit suggest a folder.
3. **Extract:** `ai_extract_structured_from_fields` `{ "file_ids": ["<one id>"], "fields": <references/contract-extraction-fields.md> }`, **one file per call** (multi-file merges dates and collapses auto-renew and notice), 10 parallel, wait on 429.
4. **Without Box AI:** with a shell reaching Box download hosts, `get_download_url` and search the term, renewal and notice clauses (cap 200); else `get_file_content` in waves of 10, **cap 30** (recent first; offer the next 30). A ≤20-word quote with section replaces the citation; flag "not stated" and conflicting dates instead of confidence.

## 4. Rank

Experts work from the **notice deadline** (last day to stop an auto-renewal or open a renegotiation); the end date is when it's too late.

**Current term end:** an auto-renewing contract whose stated end has passed rolls forward by its renewal term until future ("rolled forward from <date>"). No end date but effective date and initial term: end = effective + term. An ended fixed-term contract stays off the board and isn't mentioned unless the user asked about lapsed contracts.

**Notice deadline** = term end − notice days (calendar); a weekend moves to the prior Friday. Notice must usually be *received* by then: recommend sending 5 business days earlier.

**Buckets** (by bucket, then deadline, then value):

| Bucket | Rule |
|---|---|
| **Missed, auto-renews** | Auto-renew, deadline passed, term not ended: it renews unless the counterparty agrees otherwise; with termination for convenience the earliest exit is today + that notice. |
| **Act now** | Deadline in 0–14 days; or auto-renew, unknown notice, term ending within 90 days. |
| **Plan** | Deadline in 15–45 days: ask the owner "keep, renegotiate or exit?" |
| **Watch** | Deadline over 45 days out, inside the window. |
| **Fixed term ending** | No auto-renew, end in window: risk is a lapse (act within 30 days, plan within 90). |

**Flags, never silently fixed:** no end date; notice not found; LOW confidence on end or notice (show the text); an amendment or renewal letter for the same counterparty (the later document's dates win; link both); two end dates in one contract (later or signature-page one, show both); odd currency.

**Recommended action** in plain words ("Send non-renewal notice by Fri, Nov 6 (60 days' written notice to the address in §12.2)", "Auto-renewal window missed; check §9.3 termination for convenience (30 days)"). Never say a notice is legally effective.

Headline: "12 contracts need attention in the next 120 days. 3 deadlines are in two weeks, the Contoso MSA first, and the Northwind lease auto-renewed Oct 1."

## 5. Show it

First supported form, per `references/renewals-board.md`: (1) **live dashboard** (Path A only, where offered; re-runs the queries); (2) **renewals board page** (Path B, or no dashboards); (3) text:

```
**Renewals, next <n> days (as of <Mon D>): <n> to act on · <n> missed · <n> can't rank**
| Counterparty | Ends | Notice by | Days left | Auto-renew | Value | Action |
| [Contoso MSA](https://app.box.com/file/<id>) | Jan 5, 2027 | Nov 6, 2026 | 14 | Yes, 12 mo | $240,000 | Send non-renewal notice by Oct 30 |
| [Northwind lease](…) | Mar 31, 2027 | ⚑ Oct 1, 2026 | missed | Yes | $96,000 | Check §9.3 termination for convenience |
Can't rank: <n> with no end date: <names>
```

Over 15 rows: Missed and Act now in full, counts for the rest. Then the headline, most urgent row and (Path B) the save offer.

## Next step and edge cases

Act now or Missed row → offer a non-renewal notice draft in chat; a renegotiation → check it against the template first (`contract-review`). Nothing in the window: "Nothing renews or needs notice in the next <n> days. The next is <counterparty> on <date>", or widen. No contracts found (Path B): say what you searched, ask for the folder. Many rows with no end date: that's the finding ("18 of 40 have no end date"); suggest `folder-to-table` or Path B. Long contracts: search the text for term and notice clauses. Freshness: Path A is as current as the metadata, Path B as of this run; say which.
