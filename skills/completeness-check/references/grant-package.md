# Checklist: grant proposal package

For a research or program grant proposal before submission, or a received application being screened. **The funding notice (NOFO, FOA, solicitation, program guidelines) is the authority:** if the user links it or it's in the folder (search `NOFO OR "funding opportunity" OR solicitation OR "program announcement" OR guidelines` with the folder as ancestor; a flat OR list, no parentheses), read it with `get_file_content` and build the checklist from its required components, page limits, formats and deadlines. The list below is the common shape of a proposal and is used only where the notice is silent; label the page accordingly. The research administrator or authorised organisational representative decides readiness.

## Extra extraction fields

- `pageCount` (float): "Number of pages in this document."
- `personName` (string): "For a biosketch, other-support or commitment letter, the person it belongs to."
- `letterhead` (enum: Yes, No, Unclear): "For a letter, whether it is on the signer's organisational letterhead."
- `amountRequested` (float) and `budgetPeriods` (float): "For a budget, the total amount requested and the number of budget periods/years."

## Items

| Id | Item | Requirement | Recognise by | Checks (default rule) |
|---|---|---|---|---|
| 1.1 | Cover sheet / application form | Required | cover sheet, SF-424, application form | Signed or certified by the authorised organisational representative before submission |
| 1.2 | Project summary / abstract | Required | abstract, project summary | Within the notice's length limit |
| 1.3 | Project narrative / research strategy / project description | Required | narrative, research strategy, project description, technical approach | Within page limit; dated close to the deadline (not an old draft) |
| 1.4 | Specific aims / objectives | Notice-dependent | specific aims, objectives | Within page limit (one page is common) |
| 1.5 | References cited / bibliography | Usually required | references, bibliography, literature cited | Present |
| 2.1 | Budget | Required | budget, budget form, R&R budget | Every budget period present; total within the notice's cap |
| 2.2 | Budget justification | Required | budget justification, budget narrative | Covers each budget category; totals match 2.1 |
| 2.3 | Subaward budgets and justifications | When there are subawards | subaward, subrecipient, consortium budget | One per subrecipient named in 2.1 |
| 2.4 | Subrecipient commitment letters / forms | When there are subawards | letter of intent, subrecipient commitment | Signed by the subrecipient's authorised official |
| 2.5 | Indirect cost rate agreement | When indirect costs are charged (policy-dependent) | NICRA, F&A rate agreement, indirect cost rate | Not expired |
| 3.1 | Biosketches for senior / key personnel | One per person named in the budget or narrative | biosketch, biographical sketch, CV | In the notice's required format; within page limit; dated within the last 12 months |
| 3.2 | Current and pending / other support | One per senior / key person (notice-dependent) | current and pending, other support | Signed or certified where required; dated within the last 3 months |
| 4.1 | Letters of support / commitment | As the notice requires or the narrative promises | letter of support, letter of commitment, collaboration letter | Signed; on letterhead; addressed to this proposal; one for each collaborator the narrative names |
| 5.1 | Data management (and sharing) plan | Usually required | data management plan, data sharing plan, DMP, DMSP | Within page limit |
| 5.2 | Facilities and other resources | Usually required | facilities, resources, equipment | Present |
| 5.3 | Postdoctoral / student mentoring plan | When the budget includes postdocs or students (notice-dependent) | mentoring plan | Present |
| 6.1 | Human subjects documentation (IRB approval or exemption, protection plan) | When human subjects are involved | IRB, human subjects, protection of human subjects | Approval not expired, or a pending-approval note |
| 6.2 | Vertebrate animals / IACUC documentation | When animals are involved | IACUC, vertebrate animals | Approval not expired, or pending note |
| 6.3 | Conflict of interest disclosures | Institution-dependent | conflict of interest, COI disclosure | One per investigator; dated within 12 months |
| 6.4 | Institutional certifications / assurances | Notice-dependent | certifications, assurances, debarment, lobbying disclosure | Signed |
| 6.5 | Internal routing / institutional approval | Institution-dependent | routing form, proposal approval, department sign-off | Signed by chair / dean / research office before submission |

## Judgment notes

- **Promises in the narrative create requirements.** Every collaborator, site or partner the narrative names should have a letter (4.1); every person in the budget needs a biosketch (3.1). Name each one that's missing.
- **Page and format limits** are the most common reason applications are returned without review. Use the notice's limits; flag anything over as Needs review with the page count, never as a pass.
- **Old drafts.** In a busy proposal folder, several narratives may exist. The latest dated, non-"draft" version is the candidate; list the others so the user can confirm.
- **Deadline as the as-of date.** Expiry and recency checks run against the submission deadline if the user or the notice gives one.
- **Budget arithmetic:** if 2.1 and 2.2 totals differ, show both figures.
