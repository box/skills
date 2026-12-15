# Checklist: agency contract or acquisition file (federal)

For an agency contract file before audit, closeout or hand-over. Required contents depend on contract type, value and agency policy: **use the agency's file-contents checklist when given; otherwise label the page "default rules, replace with your agency's list"** and never add requirements from memory. The skill inventories evidence and checks consistency; it never says the file complies with acquisition rules, that an award was proper, or what a finding means. Findings go to the contracting officer.

Source selection and other procurement-sensitive material: note the classification and don't quote it into a Box Note others can open. One block per order when several orders sit under one contract. Cap 80 documents.

## Extra extraction fields

- `contractNumber` (string) and `modNumber` (string): "The contract or order number and, if a modification, its number."
- `effectiveDate` (date): "Effective date stated."
- `contractor` (string): "Contractor name and identifier."
- `totalValue` (float) and `previousTotal` (float): "Total value stated, and the previous total if the document states one."
- `popEnd` (date): "End of the period of performance stated."
- `authority` (string): "Authority cited for a modification."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | Acquisition plan or requirement documentation | Required | acquisition plan, requirements | Dated before the solicitation |
| 1.2 | Market research | Required | market research | Present |
| 1.3 | Justification for other than full and open competition | When the award was not competed | justification, J&A, sole source | Signed by the approving official |
| 1.4 | Independent cost estimate | Required | independent cost estimate, IGCE | Dated before offers were received |
| 2.1 | Solicitation and amendments | Required | solicitation, RFP, RFQ, amendment | Amendment numbering has no gaps |
| 2.2 | Offers received | Required | proposal, quote, offer | Present for the awardee |
| 3.1 | Evaluation and source selection record | Required, competed awards | evaluation, source selection | Signed; dated before the award |
| 3.2 | Price or cost analysis | Required | price analysis, cost analysis | Present |
| 3.3 | Determination of responsibility | Required | responsibility, determination | Signed |
| 4.1 | Award document | Required | award, contract, order | Signed by both parties; number matches the file |
| 4.2 | Modifications | One per modification | modification, amendment, mod | Signed; authority cited |
| 5.1 | Invoices and closeout records | When the contract is closing | invoice, closeout | Present |

## Beyond present or missing

- **Modification chain:** order by number and effective date; check each `previousTotal` against the prior stated total, that `popEnd` moves only through a modification that says so, and note gaps in numbering.
- **Consistency:** contract number, contractor and values across the award, modifications, estimate and evaluation. Report only differences you can quote as pairs ("Award $4.20M; Mod 03 previous total $4.25M").
- **Order of events:** a signature dated after work start, an award dated before the evaluation record, an estimate dated after the offers. Show the dates; don't conclude.
