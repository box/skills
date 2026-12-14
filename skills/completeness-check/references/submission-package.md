# Checklist: regulatory submission or study-report package (life sciences research)

For a submission folder before filing. Regional requirements and the application type decide what's required: **use the user's table of contents or tracker when given (a file in Box or pasted), or the folder's own module structure; otherwise use the skeleton below, labelled "common technical document skeleton, replace with your submission plan"** and never add sections from memory. The skill inventories and checks consistency; it never says the package is compliant, complete for filing or acceptable to an authority. That's the regulatory lead's call.

Work module by module on large packages and say which were done. Scans and image-only PDFs: "not read", status from the name only.

## Extra extraction fields

- `version` (string) and `status` (enum: Draft, Final, Approved, Not stated): "Document version and the status it states."
- `studyNumber` (string) and `productName` (string): "The study or protocol number and product name as stated."
- `placeholders` (string): "Any placeholder text left in (TBD, [insert]) or mention of tracked changes or comments."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| M1 | Regional and administrative information | Required | cover letter, forms, labelling, Module 1 | Signed where signatures are called for |
| M2 | Summaries and overviews (quality, nonclinical, clinical) | Required | overview, summary, Module 2 | Final, no placeholders |
| M3 | Quality | Required | CMC, drug substance, drug product, Module 3 | Final; version matches the summary |
| M4 | Nonclinical study reports | Required | nonclinical, toxicology, pharmacology, Module 4 | Final; study numbers match the summary |
| M5 | Clinical study reports and appendices | Required | clinical study report, CSR, Module 5 | Final and signed; study numbers match the summary |

Break a module into sections when the user's list does. Use `list_file_versions` on a Draft or Check file to see whether a later version exists in Box.

## Beyond present or missing

- **Status:** Ready (final, signed or approved, current), Draft (stated draft, placeholders, unsigned approval page), Missing, Check (several candidates, or the version looks old). Map Ready to Present, Draft to Needs review, per the status table.
- **Consistency across the package** (where late errors hide): compare study numbers, product names, strengths, indications, dates and version numbers that appear in more than one document. Report only differences you can quote as pairs ("Summary: ABC-201; report: ABC-210"). Cross-references to appendices or tables not in the folder are findings too.
- **Blockers first:** missing required sections, unsigned approvals, identifier or number mismatches. Cosmetic items (file naming, version suffixes) last.
