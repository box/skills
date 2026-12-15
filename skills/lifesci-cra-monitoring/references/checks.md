# Pre-visit checks

Start the full report with a 3-sentence site history. Prefix row ids by table: A, B, C, D, E.

## Finding types

| Type | Meaning |
|---|---|
| Missing | On the expected site file list or role requirements, and not found in the reviewed folder |
| Referenced, not found | Another document mentions or requires it, and it was not found. It may be kept elsewhere |
| Expired | Past its validity date as of today, with no later document replacing it |
| Expires before visit | Valid today, lapses on or before the visit date |
| Watch | Lapses, or a submission is due, after the visit but within 60 days of today |
| Incomplete | Missing signature or date, blank required field, or missing page |
| Duplicate | Two or more copies of the same version (identical sha1, or same artifact, version and date) |
| Superseded | An older version replaced by a newer one. For information only |

Text extraction cannot reliably see wet signatures. Report "no signature found in the text, verify", not "unsigned". Empty spare rows in a log are not blank required fields.

## A. Document completeness and hygiene

| # | Document | Artifact type | Issue type | Notes |

Give the expiry date for anything expired, expiring or on watch.

## B. IRB/IEC approval roll-up

| # | Document | Artifact type | Approval date | Valid until | Continuing review due |

Also list any protocol or amendment version cited in other documents (logs, reports) that has no approval letter in the folder, as "Referenced, not found", with the document that cites it.

Include every IRB/IEC approval letter (artifact type "IRB or IEC Decision" where metadata has it). Use the submission deadline the letter or metadata states. If none is stated, show the expiry and do not calculate a deadline. An approval replaced by a later continuing approval is not Expired. Across a study folder, group by site.

## C. Personnel qualification

| # | Staff name | Delegated role | Delegation dates | Documents found | Missing documents |

Compare the latest Delegation of Authority Log with CVs, training records and other qualification documents. Check active delegations; list ended ones for information. Also compare the delegated sub-investigators with the investigator form (such as FDA Form 1572) and say when one is missing, for the CRA to judge whether an update is needed. Also flag: people named in IP, source or other logs who are not on the delegation log; receipt, review or dispensing recorded before that person's delegation start date; someone who appears in only one version of the log, a delegation that starts before the dated training, and anyone added since the last visit.

## D. IP, storage and equipment records

| # | Record | Period covered | Finding | Source |

Look at shipment and receipt records, accountability logs, temperature logs, storage and equipment calibration records. Check:
- Quantities received, dispensed, returned and on hand agree. Show the arithmetic.
- Lot or kit numbers on dispensing rows appear on a receipt record.
- Gaps in dates, and entries with no initials.
- Temperature readings outside the range stated in the log, protocol or IP manual, and whether a follow-up is recorded. If no range is stated, say "range not found" and do not assume one.
- Dispensing, receipt, review or verification by someone not delegated that task on that date.
- Calibration, use-by or retest dates in the log that have passed as of today or fall before the visit, and whether affected units are on hand or with subjects. Use the log's own dates, not its status column, which may be stale.
- Last entry date on each log against the last activity date elsewhere. A log that stops while dispensing continues is a gap.
- Two logs for different products, or protocol versions or timelines that disagree for the same subject IDs. Say so and ask which is current.
- A shipment referenced in a log with no receipt record.
- Receipt, storage or dispensing records for a product that does not match this study.

## E. Open action items from the last visit

| # | Action item | Date raised | Status | Supporting document |

Also show: days since the last visit report, any visit report referred to but not found (for example the initiation visit), and subjects with source or dispensing records who appear in no visit report's reviewed list.

Read the most recent monitoring visit report and every follow-up letter. Status is Resolved, Unresolved or No evidence found. Resolved needs a document that shows it. Oldest first.

## Change check ("what changed since my last visit?")

Can run any time, without a visit date. Take the last visit date from the latest visit report. If none, ask for a date.

| # | Change | Date | Document | Why it may matter |

Cover: new or changed delegations, new protocol or consent versions, IRB/IEC approvals and deadlines, new safety log entries and safety reports, new IP shipments or temperature entries, and new subjects with uploaded documents. Compare dates inside documents. A file uploaded after the visit but dated before it is "uploaded since", not "changed since". Say plainly if nothing changed.
