# Intake reference lists (legal-intake)

## Generic starting checklist (only when the user chooses it)

Label the result "generic starting list, not your firm's requirements". Conditions in brackets.

1. Completed intake / new matter form (client details, matter description, signed by the requester)
2. Client identity: government ID for individuals [individual]; certificate of incorporation or good standing [entity]
3. Beneficial ownership declaration naming owners of 25% or more [entity]
4. Authority to instruct: board resolution or authorised signatory letter [entity]
5. Contact and billing details, billing contact, invoice address
6. Fee arrangement requested (hourly, fixed, contingency, retainer) and budget expectations
7. Adverse and related parties list (names, affiliates, opposing counsel) [contentious matters]
8. Key documents for the matter (contract, claim, notice, term sheet)
9. Source of funds / source of wealth statement [where the firm's AML policy requires]
10. Prior counsel details and reason for change [if any]
11. Signed engagement letter or terms of business [before work starts]
12. Data protection / privacy notice acknowledgement

## Matter facts (fields for ai_extract_structured_from_fields, or filled from file text without Box AI)

Build each as `{ "key", "displayName", "type", "prompt" }` from this list (`key` (type): what to extract):

- `clientName` (string): full legal name as written, with suffix. `clientAliases` (string): other, former or trading names, comma-separated. `clientType` (enum Individual, Company, Partnership, Trust, Public body, Other). `jurisdiction` (string): where incorporated or resident.
- `beneficialOwners` (string): owners or controllers of 25% or more, with percentages if stated. `relatedParties` (string): parents, subsidiaries, affiliates, co-parties. `adverseParties` (string): opposing parties and their counsel.
- `matterDescription` (string): one sentence on what the client wants. `matterType` (string): litigation, M&A, employment, real estate, IP, regulatory, commercial contracts, other. `matterJurisdiction` (string): court, venue or governing law.
- `amountAtIssue` (float) and `currency` (string, ISO code). `keyDeadline` (date): earliest limitation, hearing, filing, response or closing date.
- `feeArrangement` (string): hourly, fixed, contingency, retainer, with amounts. `billingContact` (string): name and role. `referralSource` (string).

## Risk indicators (cite each one; observations, not determinations)

| Indicator | Why it matters |
|---|---|
| Deadline within 30 days (limitation, hearing, filing, closing) | Acceptance and conflicts need to clear fast; may need an urgent holding step |
| Names inconsistent across documents (spelling, entity number, address) | Identity verification and conflicts searches can miss the real party |
| Entity client with no beneficial ownership information | AML and conflicts checks are incomplete |
| Jurisdictions or parties that may be sanctions-relevant | Needs the firm's sanctions screening before any work |
| Indications a party is a politically exposed person or public official | Enhanced due diligence under most AML policies |
| Third-party payer, cash, crypto or unusual payment route | Source-of-funds review |
| Prior counsel withdrew or was discharged mid-matter | Ask why; fee disputes and conduct issues surface here |
| Adverse party is a large institution or frequent counterparty | Higher chance of a conflict with an existing client |
| Matter outside the firm's stated practice areas or jurisdictions | Competence and insurance considerations |
| Contingency or success fee requested in a matter type where that may be restricted | Fee arrangement needs attorney review |
| Pressure to start before engagement is signed | Scope and liability exposure |
| Personal or sensitive data in the submission beyond what intake needs | Data minimisation; restrict the folder |

## Fallback routing (only when the firm has no map; always "suggested")

| Matter type | Suggested group |
|---|---|
| Litigation, disputes, arbitration | Litigation |
| M&A, financing, corporate governance | Corporate / M&A |
| Commercial contracts, outsourcing, licensing | Commercial |
| Employment, benefits, immigration | Employment |
| Patents, trademarks, copyright, trade secrets | Intellectual Property |
| Property, leasing, construction | Real Estate |
| Investigations, regulatory, compliance | Regulatory / Investigations |
| Privacy, data protection, cybersecurity | Privacy & Data |
| Tax | Tax |
| Anything unclear or spanning several | New Business / Intake committee |
