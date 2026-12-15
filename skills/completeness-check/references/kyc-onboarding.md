# Checklist: KYC / CDD client onboarding (financial services and banking)

For a client onboarding or periodic-review file. Defaults are common practice, not regulatory text: each firm's KYC policy sets its own thresholds, lists and refresh cycles. **Use the user's policy when given and say so; otherwise label the page "default rules, replace with your KYC policy".** The skill inventories evidence; the KYC analyst and compliance officer decide sufficiency.

## Client type first

Read it from the folder's evidence (certificate of incorporation → entity; passport only → individual; trust deed → trust) and say which you assumed. It decides which conditional items apply.

## Extra extraction fields

Add to the core fields:

- `ownershipPercent` (float): "Percentage ownership or control held by the person named, if the document states it."
- `screeningResult` (enum: Clear, Potential match, Confirmed match, Not a screening report): "For a sanctions, PEP or adverse-media screening report, the outcome."
- `riskRating` (enum: Low, Medium, High, Not stated): "The customer risk rating the document assigns, if any."
- `addressStated` (string): "The residential or registered address on the document, if any."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | Client onboarding / account application form | Required | application, onboarding form, client information form | Signed by the client or an authorised signatory; dated |
| 1.2 | Nature and purpose of relationship / source of funds statement | Required | source of funds, source of wealth, purpose of account | Present; for High risk, source of wealth as well |
| 2.1 | Certificate of incorporation / registration | Entity | certificate of incorporation, registry extract, certificate of formation | Entity name matches the client |
| 2.2 | Constitutional documents (articles, bylaws, partnership or trust deed) | Entity / trust | articles of association, bylaws, operating agreement, trust deed | Latest version; matches the client |
| 2.3 | Register of directors / officers, or registry extract listing them | Entity | register of directors, officers list, incumbency certificate | Dated within 12 months |
| 2.4 | Proof of registered address | Entity | registry extract, utility bill, lease | Dated within 3 months, or a current registry extract |
| 2.5 | Board resolution / authorised signatory list | Entity | board resolution, signatory list, authority to open account | Signed; names the people who signed 1.1 |
| 3.1 | Ownership structure chart | Entity with layered ownership | ownership chart, structure chart, org chart | Shows every owner down to natural persons; dated |
| 3.2 | Beneficial ownership declaration | Entity / trust | beneficial ownership, UBO declaration, certification of beneficial owners | Signed; lists every owner at or above 25% (10% for High risk is common) plus at least one controlling person |
| 3.3 | ID for each beneficial owner and controlling person | Per person in 3.2 | passport, national ID, driving licence | Not expired; name matches 3.2; one per person |
| 3.4 | Proof of address for each beneficial owner | Per person in 3.2 (policy-dependent) | utility bill, bank statement, tax notice | Dated within 3 months; name and address match |
| 4.1 | ID for the individual client | Individual | passport, national ID, driving licence | Not expired |
| 4.2 | Proof of address for the individual client | Individual | utility bill, bank statement, tax notice | Dated within 3 months |
| 5.1 | Sanctions screening evidence | Required, per client and each owner/controller | sanctions screening, watchlist, OFAC, World-Check style report | Dated on or before onboarding and within the refresh cycle (Low 3 yrs, Medium 2 yrs, High 1 yr); every person in 3.2 covered |
| 5.2 | PEP screening evidence | Required, per person | PEP screening, politically exposed | As 5.1; a Potential/Confirmed match needs 5.4 |
| 5.3 | Adverse media screening | Required for Medium/High (policy-dependent) | adverse media, negative news | As 5.1 |
| 5.4 | Match disposition / escalation memo | When any screening shows a potential or confirmed match, or a PEP | disposition, false positive, escalation, EDD memo | Signed or approved by compliance |
| 6.1 | Customer risk rating / risk assessment | Required | risk assessment, risk rating, CRA | Rating stated; dated; approved |
| 6.2 | Enhanced due diligence (EDD) memo | High risk or PEP | enhanced due diligence, EDD | Signed by an approver at the level the policy requires |
| 6.3 | Senior management approval | High risk or PEP | senior management approval, MLRO sign-off | Signed; dated before account opening |
| 7.1 | Tax self-certification (W-8/W-9, CRS/FATCA form) | Required (jurisdiction-dependent) | W-8BEN-E, W-9, self-certification, CRS | Signed; W-8 forms valid to the end of the third calendar year after signing |
| 7.2 | Periodic review record | Existing clients | periodic review, KYC refresh | Within the cycle for the risk rating |

## Judgment notes

- **The beneficial owner list drives the "per person" items.** Take the people from 3.2 (or 3.1 if 3.2 is missing) and check 3.3, 3.4, 5.1 and 5.2 for each by name. A missing ID for one of three owners is Missing, named.
- **Screening must cover everyone who matters.** A sanctions report on the company alone, with owners unscreened, is Missing for those owners, not Present.
- **Order of events.** Screening, risk rating and approvals dated after the account opening date (if the file shows one) are Needs review: "screening dated after onboarding".
- **Risk rating sets the refresh cycle:** read it from 6.1; if missing, apply the High-risk cycle and say so (the conservative reading).
- **Name variants** (transliteration, maiden names, "Ltd" vs "Limited"): treat as a match, show both spellings.
- **Certified copies:** if the policy needs them and the scan shows no certification stamp, Needs review, not Present.
