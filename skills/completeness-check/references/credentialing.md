# Checklist: provider credentialing file (healthcare)

For a provider's initial or re-credentialing file before committee. Defaults are common practice; the organisation's policy, the payer and the accreditor decide. **Use the user's own checklist when given (a file in Box or pasted); otherwise label the page "default rules, replace with your policy".** The skill inventories evidence in the folder; primary-source verification is recorded in the credentialing system, so say "evidence in this folder", never "verified". Never say a provider is eligible or approved: that's the committee's decision.

For a group, treat each subfolder as one provider (cap 25 per run). Show personal identifiers as the last 4 characters only. Never copy or share a credentialing file from here.

## Extra extraction fields

- `holderName` (string): "The person the document is issued to."
- `identifier` (string): "Licence, registration, certificate or policy number."
- `issuer` (string): "The issuing board, agency, insurer or institution."
- `coverageLimits` (string): "For insurance, the per-claim and aggregate limits."
- `queryResult` (enum: Clear, Match found, Not stated): "For a data-bank or sanctions query result, the outcome stated."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | Application and attestation | Required | application, attestation | Signed and dated by the provider |
| 1.2 | CV with work history | Required | CV, curriculum vitae | Covers training to present; gaps over 6 months have a written explanation in the file |
| 2.1 | State licence(s) | Required, one per state | licence, license | Current; expiry not passed; name and number match the application |
| 2.2 | DEA and state controlled-substance registration | When the provider prescribes controlled substances | DEA, controlled substance | Current; matches licence state |
| 2.3 | Board certification or training evidence | Required | board certification, residency, fellowship | Current, or training completion evidence |
| 3.1 | Malpractice insurance certificate | Required | certificate of insurance, malpractice, professional liability | Current; limits at or above the policy minimum **if the user states one** |
| 3.2 | NPI | Required | NPI | Present and matches the application |
| 4.1 | Hospital privileges or verification letters | When the provider holds privileges | privileges, appointment letter | Current |
| 4.2 | Peer references | Policy-dependent | reference, peer reference | Count meets policy; dated within the policy window |
| 5.1 | Practitioner data bank query | Required | NPDB, data bank query | Dated within the policy window; **any "match found" result is listed first, quoted** |
| 5.2 | Sanctions and exclusion list checks | Required | OIG, SAM, exclusion, sanctions | Dated within the policy window; any match listed first |
| 6.1 | Immunisation or health clearance | Only where policy requires | immunization, health clearance | Current |

## Beyond present or missing

- **Expiring soon:** valid but expiring within 90 days (a default) stays Present with "expires <date>".
- **Name and identifier match** across documents; maiden or hyphenated names are flagged, not rejected. A licence number that differs between the application and the certificate is a finding.
- **Unsigned or undated** applications and attestations count as missing.
