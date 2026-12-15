# Checklist: system authorisation package (federal)

For an agency system's authorisation package (security plan, assessment report, plan of action and milestones, and supporting plans). The framework, baseline and contents are the agency's: **use the agency's package checklist when given; otherwise label the page "default rules, replace with your agency's list"** and never add requirements from memory. The skill inventories evidence and checks consistency; it never says a system is authorised, compliant or ready for authorisation, and never rates risk. The assessor and the authorising official decide.

Check each file's classification with `get_file_details` (`fields` including `classification`). **Note any controlled or restricted label; don't copy, share or summarise such files beyond what the user asks.** If the user says the package can't leave Box, use Box AI only; without it, say this check needs Box AI. One result block per system.

## Extra extraction fields

- `systemName` (string) and `systemId` (string): "The system's name and identifier as stated."
- `impactLevel` (enum: Low, Moderate, High, Not stated): "The system's stated security impact level."
- `boundary` (string): "One sentence describing the system boundary."
- `controlCount` (float): "Number of controls stated as implemented or assessed."
- `nextReview` (date): "Next review, test or expiry date stated."
- `decision` (string): "For an authorisation letter, the decision and its expiry date."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | System security plan | Required | SSP, system security plan | Current version; signed by the required roles |
| 1.2 | Security assessment report | Required | SAR, assessment report | Dated after the SSP version it assesses |
| 1.3 | Plan of action and milestones | Required | POA&M, plan of action | See POA&M checks below |
| 2.1 | Contingency plan and test results | Required | contingency plan, CP test | Test date within the agency's interval, if stated |
| 2.2 | Incident response plan | Required | incident response | Reviewed within the interval |
| 2.3 | Configuration management plan | Required | configuration management | Current |
| 3.1 | Privacy assessment | When the system handles personal data | privacy impact, privacy threshold | Current |
| 4.1 | Interconnection or data-sharing agreements | One per connected system | interconnection, ISA, MOU | Signed; not expired |
| 5.1 | Authorisation decision letter | When one exists | authorization to operate, ATO letter | Expiry date and days left shown |

## Beyond present or missing

- **Consistency:** the same `systemName`, `systemId`, `impactLevel`, `boundary` and `controlCount` across the SSP, assessment report and POA&M. Report only differences you can quote as pairs ("SSP: moderate; report: high").
- **POA&M checks:** count open items; list those past their scheduled completion date; list those with no date or no owner; show the oldest. Quote each identifier and weakness text; don't re-rate severity. Parse a spreadsheet with `get_download_url` if a shell can reach Box download hosts; otherwise read it with `get_file_content`.
