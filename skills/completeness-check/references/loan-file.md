# Checklist: loan / credit file (banking)

For a commercial loan or credit facility file at approval, closing or annual review. Defaults are common practice, not regulatory text; the bank's credit policy and the facility's terms decide. **Use the user's policy or closing checklist when given; otherwise label the page "default rules, replace with your credit policy".** The skill inventories the file; credit officers decide on credit.

## Extra extraction fields

- `facilityAmount` (float) and `currency` (string): "The committed facility or loan amount stated."
- `partiesSigned` (string): "Names of every party whose signature appears, separated by semicolons."
- `periodEnd` (date): "For financial statements or compliance certificates, the period end date covered."
- `covenantStatus` (enum: Compliant, Breach, Waived, Not stated): "For a compliance certificate, whether it reports covenant compliance."
- `insuredParty` (string): "For an insurance certificate, who is named as loss payee or additional insured."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | Credit application / request | Required | credit application, loan request | Borrower matches |
| 1.2 | Credit memo / credit approval | Required | credit memo, credit approval, approval memorandum | Signed by approvers at the required authority level; dated before closing; amount matches the agreement |
| 1.3 | Risk rating | Required | risk rating, obligor rating, grade | Dated within 12 months |
| 2.1 | Borrower financial statements (3 fiscal years) | Required | annual accounts, audited financial statements, 10-K | Three year-ends present; latest year-end within 15 months; audited or reviewed as the approval requires |
| 2.2 | Interim financial statements | When the latest year-end is more than 6 months old | interim, management accounts, quarterly | Period end within 6 months |
| 2.3 | Tax returns | Policy-dependent (common for private companies and guarantors) | tax return, 1120, 1065 | Latest year present |
| 2.4 | Guarantor financial statements | When there is a guarantor | personal financial statement, guarantor accounts | Dated within 12 months |
| 3.1 | Borrower KYC | Required | KYC, CIP, onboarding | Present (or a pointer to the KYC file; check it with the kyc-onboarding checklist) |
| 3.2 | Authority: board resolution / incumbency / secretary's certificate | Required | board resolution, incumbency, secretary's certificate | Signed; authorises this facility |
| 4.1 | Loan / credit agreement | Required | credit agreement, loan agreement, facility agreement | Signed by every party (borrower, lender, agent); amount matches 1.2 |
| 4.2 | Promissory note | When the structure uses one | promissory note, note | Signed by borrower |
| 4.3 | Guarantee | When there is a guarantor | guaranty, guarantee | Signed by every guarantor named in 1.2 |
| 4.4 | Security agreement / mortgage / charge | Secured facilities | security agreement, mortgage, deed of trust, debenture, pledge | Signed; collateral matches 1.2 |
| 4.5 | Fee letter / term sheet | Policy-dependent | fee letter, term sheet, commitment letter | Signed |
| 5.1 | Collateral valuation / appraisal | Secured facilities | appraisal, valuation report | Dated within 12 months of approval (real estate commonly requires a current appraisal) |
| 5.2 | Title report / lien search / UCC search | Secured facilities | title, lien search, UCC search | Dated within 30 days of closing |
| 5.3 | Perfection evidence (UCC-1 filing, registered charge, recorded mortgage) | Secured facilities | UCC-1, financing statement, registration certificate, recorded | Filing confirmation present |
| 5.4 | Insurance certificate naming the lender | Secured facilities | certificate of insurance, ACORD, evidence of property insurance | Not expired; lender named as loss payee / additional insured |
| 5.5 | Environmental report | Real estate collateral (policy-dependent) | Phase I, environmental site assessment | Dated within 12 months |
| 6.1 | Legal opinion | Policy-dependent (larger or cross-border facilities) | legal opinion, opinion letter | Signed by counsel |
| 6.2 | Covenant compliance certificates | Every reporting period since closing | compliance certificate, covenant certificate | One per period required by the agreement; signed by an officer; report Compliant (Breach or Waived → Needs review) |
| 6.3 | Annual review | Facilities older than 12 months | annual review, credit review | Within the last 12 months |

## Judgment notes

- **The credit memo is the spine.** Read approved amount, structure, collateral and guarantors from 1.2 first; they decide which conditional items apply and what "matches" means for 4.x and 5.x.
- **Signatures by all parties.** Compare `partiesSigned` with the parties in the agreement. A credit agreement signed by the borrower but not the lender is Unsigned, with the missing party named.
- **Covenant period coverage.** Work out the reporting frequency from the agreement (quarterly is common) and list the expected periods since closing; name each missing quarter. A certificate reporting Breach is a finding for the credit officer, never a document gap to "fix".
- **Amounts that disagree** across memo, agreement and note: Needs review with all three figures (an amendment may explain it).
- **Insurance lapses quietly:** tag anything expiring within 30 days.
