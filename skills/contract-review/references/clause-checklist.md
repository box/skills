# Clause checklist (contract-review)

Use the playbook's clause list when it has one; this fills gaps and sets report order. Review only the groups that fit the contract type; each line says where variances hide.

## Core clauses (every commercial contract)

| # | Clause | Look at |
|---|---|---|
| 1 | Parties and recitals | Legal entity names; affiliates bound or benefiting; signatory matches the counterparty |
| 2 | Definitions | Scope of key terms (Confidential Information, Affiliate, Losses, Fees, Deliverables); defined but unused, used but undefined |
| 3 | Term | Start trigger (signature vs effective date), initial term length |
| 4 | Renewal | Automatic vs by agreement; renewal term; non-renewal notice period and how notice must be given |
| 5 | Termination | For convenience (who, notice), for cause (cure period), insolvency, effect of termination, survival list |
| 6 | Fees and payment | Amounts, payment terms (net days), late interest, price increases on renewal, taxes, set-off |
| 7 | Limitation of liability | Cap amount and basis (paid vs payable, period), indirect-damages exclusion, carve-outs (confidentiality, IP, data, indemnity, gross negligence), super-caps |
| 8 | Indemnities | Who indemnifies whom, for what (IP infringement, third-party claims, data breach), procedure, cap interaction |
| 9 | Warranties and disclaimers | Performance, conformity to documentation, remedies (re-perform, refund), warranty period, disclaimer breadth |
| 10 | Confidentiality | Mutual vs one-way, standard of care, permitted disclosures, duration, return or destruction |
| 11 | Intellectual property | Ownership of deliverables and improvements, licences granted, feedback clauses, background IP |
| 12 | Data protection and security | DPA reference, security standards, breach notice period, sub-processors, data location, audit rights |
| 13 | Assignment and change of control | Consent requirements, affiliate or successor carve-outs, change of control as deemed assignment or termination trigger |
| 14 | Insurance | Types and minimum limits, certificates, additional insured |
| 15 | Governing law and disputes | Law, venue or seat, arbitration rules, jury waiver, injunctive relief |
| 16 | Notices | Method (email allowed?), addresses, deemed receipt |
| 17 | Boilerplate | Entire agreement, order of precedence, amendment in writing, force majeure, severability, third-party beneficiaries |
| 18 | Execution | Signed by both, signatory authority, dates, missing exhibits |

## By contract type (add these)

**NDA:** purpose limitation; residuals clause (memory carve-out); standstill or non-solicit hidden in the NDA; trade-secret survival beyond the term; compelled-disclosure notice; no-licence and no-obligation-to-proceed language; affiliates and representatives as recipients.

**MSA / services:** statements of work and change control; acceptance criteria and deemed acceptance; personnel and subcontracting; service levels and credits (sole remedy?); non-solicitation of staff.

**SaaS / subscription:** usage limits and overage fees; uptime SLA and credits; suspension rights; data export and deletion on termination; price caps on renewal; publicity and logo use.

**DPA:** roles (controller/processor); processing instructions; sub-processor approval and objection; transfer mechanism; breach notice hours; deletion or return; audit frequency and cost.

**Supply / purchase:** delivery terms (Incoterms), title and risk, inspection and rejection, warranties on goods, recalls, minimum purchase commitments, exclusivity.

**Licence (inbound or outbound):** scope (field, territory, users), exclusivity, sublicensing, royalties and audits, source-code escrow, open-source obligations.

## Metadata fields (when no contract template exists)

Use these with `ai_extract_structured_from_fields`, or fill them yourself from the file text when Box AI is off. Keys stay stable so they can become template field keys later.

```json
[
  { "key": "counterparty", "displayName": "Counterparty", "type": "string", "prompt": "Legal name of the party other than our company, as written in the preamble." },
  { "key": "contractType", "displayName": "Contract type", "type": "string", "prompt": "NDA, MSA, SOW, SaaS subscription, DPA, supply, licence, amendment, or other." },
  { "key": "effectiveDate", "displayName": "Effective date", "type": "date", "prompt": "The stated effective date; if none, the date of last signature." },
  { "key": "endDate", "displayName": "End date", "type": "date", "prompt": "The date the current term ends. Compute from effective date plus initial term only if the contract states both." },
  { "key": "renewalType", "displayName": "Renewal", "type": "enum", "options": [{ "key": "Auto-renew" }, { "key": "By agreement" }, { "key": "None" }], "prompt": "Whether the term renews automatically, only by agreement, or not at all." },
  { "key": "noticePeriodDays", "displayName": "Non-renewal notice (days)", "type": "float", "prompt": "Days of notice required to stop renewal. Convert months to days (1 month = 30)." },
  { "key": "contractValue", "displayName": "Contract value", "type": "float", "prompt": "Total stated fees or annual contract value as a number, no currency symbol." },
  { "key": "currency", "displayName": "Currency", "type": "string", "prompt": "ISO currency code of the contract value." },
  { "key": "governingLaw", "displayName": "Governing law", "type": "string", "prompt": "The governing law jurisdiction." },
  { "key": "liabilityCap", "displayName": "Liability cap", "type": "string", "prompt": "The general cap as written, e.g. '12 months fees paid'." }
]
```

Never extract or write a risk rating, approval status or review disposition; those come from the firm's process.
