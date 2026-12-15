# Checklist: trial master file (life sciences research)

For a sponsor TMF, CRO eTMF export or investigator site file (ISF) in Box, organised by TMF reference-model zones and the ICH GCP essential-records idea. Defaults are common sponsor-SOP practice. **The sponsor's TMF plan or index, when the user gives one, replaces this list.** The skill reports what is filed; the TMF owner, clinical QA and the inspection-readiness lead decide what it means.

## Scope first

- **Trial-level vs site-level.** A study folder with site subfolders → check trial-level items once and site-level items per site. A single site folder → site-level items only (say so).
- **Phase of the study** (from the files and dates): start-up (before first patient in), conduct, or close-out. Items expected later in the study aren't Missing before their time; list them as "not yet due".
- **Jurisdiction:** a Form FDA 1572 applies to US IND studies; other regions use their own investigator statements. If it isn't clear, ask through Needs review.

## Extra extraction fields

- `siteNumber` (string): "The site or centre number this document belongs to, if any."
- `studyId` (string): "The protocol or study number stated."
- `version` (string): "The document version or amendment number, e.g. 'v3.0' or 'Amendment 2'."
- `approvesVersion` (string): "For an ethics/IRB or regulatory approval, the protocol, ICF or IB version it approves."
- `personName` (string): "For a CV, licence, training record or 1572, the person it belongs to."

## Items by zone

| Id | Zone | Item | Level · when | Checks (default rule) |
|---|---|---|---|---|
| 01.1 | Trial management | Trial management / monitoring plan | Trial · start-up | Current version approved |
| 01.2 | Trial management | Study team contact list / roles | Trial · start-up | Present |
| 02.1 | Central trial documents | Protocol, signed, every version | Trial · start-up | Signed by sponsor; each amendment present in order |
| 02.2 | Central trial documents | Protocol signature page signed by each PI | Site · start-up | One per site per protocol version |
| 02.3 | Central trial documents | Investigator's Brochure, current and superseded versions | Trial · start-up | Version list continuous; current version dated within 12 months (annual update is common) |
| 02.4 | Central trial documents | Informed consent form master, every version | Trial · start-up | Version matches an ethics approval |
| 02.5 | Central trial documents | Sample CRF / eCRF specification | Trial · start-up | Present |
| 03.1 | Regulatory | Regulatory authority approval / acknowledgement (IND, CTA) | Trial · start-up | Before first patient in; covers each substantial amendment |
| 03.2 | Regulatory | Form FDA 1572 or equivalent investigator statement | Site · start-up (US IND) | Signed by PI; updated when sub-investigators or labs change |
| 03.3 | Regulatory | Financial disclosure forms | Site · start-up (US) | One per investigator on the 1572; signed |
| 04.1 | IRB/IEC & approvals | Ethics / IRB approval of protocol, ICF and other subject materials | Site (or central) · start-up | Approves the versions in use; dated before first subject at that site |
| 04.2 | IRB/IEC & approvals | Ethics approval of each amendment | Site · conduct | One per protocol amendment and ICF version |
| 04.3 | IRB/IEC & approvals | IRB/IEC composition or GCP compliance statement | Site · start-up | Present |
| 04.4 | IRB/IEC & approvals | Continuing review / annual re-approval | Site · conduct | Not expired (approval period stated on the letter; annual is common) |
| 05.1 | Site management | CVs of PI and sub-investigators | Site · start-up | One per person on the delegation log or 1572; signed and dated within 2 years |
| 05.2 | Site management | Medical licences | Site · start-up | Not expired |
| 05.3 | Site management | GCP and protocol training records | Site · start-up | One per delegated person; GCP certificate within 3 years |
| 05.4 | Site management | Delegation of authority log | Site · start-up and conduct | PI-signed; every person with a CV or training record appears |
| 05.5 | Site management | Site qualification / selection visit report | Site · start-up | Present |
| 05.6 | Site management | Site initiation visit report | Site · start-up | Dated before first subject |
| 05.7 | Site management | Monitoring visit reports and follow-up letters | Site · conduct | Roughly per the monitoring plan's frequency; each report has a follow-up letter |
| 05.8 | Site management | Clinical trial agreement and budget | Site · start-up | Signed by all parties |
| 05.9 | Site management | Close-out visit report | Site · close-out | Present at close-out |
| 06.1 | IP & trial supplies | IP shipment records and receipts | Site · conduct | First shipment after ethics + regulatory approval |
| 06.2 | IP & trial supplies | IP accountability / destruction records | Site · conduct and close-out | Present |
| 06.3 | IP & trial supplies | Certificate of analysis / release (QP release where applicable) | Trial · start-up | One per batch shipped |
| 07.1 | Safety reporting | SAE reports and safety notifications to sites/ethics | Trial and site · conduct | Present when the study has had SAEs; notifications acknowledged |
| 07.2 | Safety reporting | Development safety update reports (DSUR) | Trial · conduct | Annual |
| 08.1 | Central & local testing | Lab certifications / accreditation | Site or central lab · start-up | Not expired |
| 08.2 | Central & local testing | Lab normal ranges | Per lab · start-up | Current version; updated when ranges change |
| 09.1 | Third parties | Vendor contracts / transfer of obligations | Trial · start-up | Signed |
| 10.1 | Data management | Data management plan | Trial · start-up | Approved |
| 10.2 | Data management | Database lock documentation | Trial · close-out | Present at close-out |
| 11.1 | Statistics | Statistical analysis plan | Trial · before database lock | Signed before lock |
| 11.2 | Statistics | Randomisation and unblinding records | Trial · conduct | Present (blinded studies: access restricted) |
| 11.3 | Statistics | Clinical study report | Trial · close-out | Present after close-out |

## Judgment notes

- **Version chains are where TMFs fail inspection:** list every protocol, ICF and IB version, then check each version in use at a site has its ethics approval and (protocol) a PI signature page. A gap (v2 and v4, no v3) is Needs review: superseded versions must be kept.
- **People cross-check:** names on the delegation log, 1572, CVs, licences and training records should match. Anyone on the log without a CV is Missing, named; anyone with a CV but not on the log is Needs review.
- **Order of events:** ethics approval after first consent, or IP shipped before approval, is the first finding: Needs review with both dates.
- **Not yet due** is not Missing: list close-out items of an active study separately as "later in the study".
- **Blinded material** (randomisation lists, unblinding records) may be restricted: note "may be held in a restricted area", not Missing.
