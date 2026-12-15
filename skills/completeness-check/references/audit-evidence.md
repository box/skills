# Checklist: audit evidence (control → evidence, period coverage)

For internal audit, SOX, SOC 2, ISO 27001 or regulatory exam preparation: is there evidence for every control, for every period the audit covers? Unlike the other checklists, **the items come from the user's control list** (a control matrix, RCM, PBC/request list, or a list they paste). If they don't give one, ask for it: there is no generic control set worth defaulting to. The skill reports what evidence is filed; the control owner and the auditor decide whether a control operated effectively.

## Build the checklist from the control list

Read the control list with `get_file_content`. For each control keep:

- `controlId` (e.g. "AC-03", "ITGC-07"), the description, the owner if stated;
- **frequency**: annual, semi-annual, quarterly, monthly, weekly, daily, per event (e.g. "each new hire", "each change");
- **evidence expected** (the artefact: an access review sign-off, a reconciliation with reviewer initials, a change ticket with approval);
- **audit period** (from the list, or ask once: "Which period: Jan 1 to Dec 31, 2026?").

Expected instances per control in the period: annual 1, semi-annual 2, quarterly 4, monthly 12, weekly ≈52, daily: sample. For weekly, daily and per-event controls, the evidence is usually a sample selected by the auditor; if the user gives the sample list, check those instances; otherwise check that evidence exists in each month and say so.

## Extra extraction fields

- `controlReference` (string): "The control id or name this evidence relates to, if the document states one."
- `periodStart` and `periodEnd` (date): "The period the evidence covers (for example the quarter reviewed, the month reconciled). Not the date it was prepared."
- `preparedBy` (string) and `reviewedBy` (string): "Who prepared the evidence and who reviewed or approved it."
- `reviewDate` (date): "The date of the review or approval sign-off."

Make `documentType` a `string` listing the evidence types from the control list, since control lists are often long.

## Statuses for controls

- **Present:** every expected period has evidence with a reviewer sign-off.
- **Missing:** no evidence at all, or specific periods missing (name them: "Q2 and Q3 missing").
- **Unsigned:** evidence exists but has no reviewer or approval (`reviewedBy` empty, `signed` No). For review controls the sign-off *is* the control.
- **Needs review:** evidence date outside the period; review dated long after the period end (more than 30 days after a quarterly period end is a common timeliness flag); preparer and reviewer are the same person (segregation of duties); the control id can't be determined.
- **Expired** applies only to point-in-time evidence with a validity (a certificate, a pen test or SOC report older than 12 months at period end).

## Judgment notes

- **Period covered, not file date.** A Q3 reconciliation saved in January is Q3 evidence. Match on `periodStart`/`periodEnd`, and fall back to the file date only when the document doesn't state its period (and mark it Needs review).
- **Preparer = reviewer** is the single most useful flag for an auditor; surface it on the page even when everything else is Present.
- **One file, many controls:** an access review workbook may cover several applications or controls; credit it to each control it names.
- **Evidence that's really a policy** (the access control policy itself) doesn't evidence that the control operated; mark it Needs review with "policy, not operating evidence".
- Page grouping: by control family or process (from the control list), with one row per control and the period strip (Q1 ✓ Q2 ✗ Q3 ✓ Q4 ✓, each a labelled chip, not colour alone) in the row.
