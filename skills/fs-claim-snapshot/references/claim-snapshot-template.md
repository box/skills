# Claim snapshot template

## The claim snapshot

Use this structure, these section names and these columns exactly. Don't rename, merge or add sections. Output it as normal markdown, not inside a code block. Text in square brackets is an instruction: replace it, never print it.

~~~markdown
## Claim snapshot: [claim number]

Prepared [today's date] from [n] documents [in [Box folder path] | attached in chat]. Read [n] as text, [n] as images or with Box AI, [n] not read. [If documents were matched in a shared folder: "Documents were matched by claim number in a shared folder; [n] other files were left out." Don't name other claims, people or files.] [If a carrier checklist was used: "Checklist: [name]."]
Draft for claims adjuster review. Not a coverage, liability, reserve, settlement or fraud determination.

### 1. Summary
[Three to five sentences, 100 words at most not counting citations, on what happened and where the claim stands. Name only the two or three most important gaps or differences; the sections below hold the rest. Where documents conflict on a figure, give both values or leave it out. End each sentence with its citation. Leave out facts from documents marked Needs a human look.]

### 2. Key facts
| Fact | Value | Source |
|---|---|---|
| Claim number | | |
| Policy number | | |
| Line of business | | |
| Named insured | | |
| Claimant, if different | | |
| Date of loss | | |
| Date reported | | |
| Loss location | | |
| How the loss happened, as reported | | |
| Policy period | | |
| Vehicles or property involved | | |
| Injuries reported | | |
| Police or incident report number | | |
| Latest estimate total | | |
| Final invoice total | | |
| Payments documented | | |
| Attorney involved | | |
[Leave out facts from documents marked Needs a human look. If the policy period doesn't include the date of loss, add "Does not include the date of loss; see check 2" to that row.]

### 3. Timeline
| Date | Event | Source |
|---|---|---|
[Up to 15 rows, oldest first. Events are things that happened on the claim: the loss, the report, treatment, inspections, estimates, invoices, payments, letters and requests. Policy dates and document issue dates aren't events, and a disputed date belongs in check 1. Use dates written in documents. Use a Box upload date only when a document has no date, and label it "added to Box". If there are more than 15 events, keep the loss, the report, inspections, estimates, payments and the most recent events, and say how many were left out.]

### 4. Document checklist
| Document | Status | Notes | Source |
|---|---|---|---|
[One row per required document from Step 3, then one row per other document present.]

### 5. Cross-document checks
| Check | Result | Details |
|---|---|---|
[All 12 checks, in order. Leave Details blank for Agrees, except checks 2 and 3, which always show the dates and the math, and any check where only part could run.]

### 6. Open questions
[No more than five, numbered. Each asks one specific thing the claims adjuster can act on and ends with its source file names in parentheses. Order: missing documents, then differences between documents, then anything else.]

### 7. Open Box tasks and comments
| File | Task or comment | From | Date | Text |
|---|---|---|---|---|
[If there are none, write "None found." in place of the table. Leave this section out for files attached in chat.]

**Not read:** [file names. Leave this line out if every file was read.]
~~~
