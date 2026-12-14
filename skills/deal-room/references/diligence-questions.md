# Diligence question catalogue (deal-room)

For portfolio questions, extract with `ai_extract_structured_from_fields`, one file per call (10 in parallel per wave; a multi-file call returns one merged answer that can't be attributed to files), so every file gets a row and coverage is countable. Field definitions below; add `quote` fields where the attorney needs the language. Without Box AI, fill the same fields from the file text yourself (see the skill's step 7), with a quote per value; where the table below says `ai_qa_multi_file`, read that file with `get_file_content` instead.

## Contracts (03)

```json
[
  { "key": "changeOfControl", "displayName": "Change of control", "type": "enum",
    "options": [{ "key": "Consent required" }, { "key": "Notice required" }, { "key": "Termination right" }, { "key": "None found" }],
    "prompt": "Does a change of control or merger of a party require the other party's consent, require notice, or give a termination right? Choose None found if the contract is silent." },
  { "key": "changeOfControlQuote", "displayName": "CoC language", "type": "string", "prompt": "Quote the change-of-control or deemed-assignment sentence with its section number." },
  { "key": "assignment", "displayName": "Assignment", "type": "enum",
    "options": [{ "key": "Free" }, { "key": "Consent required" }, { "key": "Affiliates only" }, { "key": "Prohibited" }, { "key": "Silent" }],
    "prompt": "Can our party assign the contract, and on what condition?" },
  { "key": "exclusivity", "displayName": "Exclusivity / non-compete", "type": "string", "prompt": "Any exclusivity, non-compete or restriction on doing business with others, with section." },
  { "key": "mfn", "displayName": "Most-favoured terms", "type": "string", "prompt": "Any most-favoured-customer or price-parity clause, with section." },
  { "key": "termination", "displayName": "Termination for convenience", "type": "string", "prompt": "Who can terminate for convenience and on what notice." },
  { "key": "endDate", "displayName": "End date", "type": "date", "prompt": "End of the current term." },
  { "key": "counterparty", "displayName": "Counterparty", "type": "string", "prompt": "The other party's legal name." }
]
```

## Other common questions

| Question | Section | Approach |
|---|---|---|
| Which key employees have retention, severance or change-of-control payments? | 04 | Extract `cocPayment` (yes/no), `amount`, `trigger` per agreement |
| Do all employees and contractors assign IP to the company? | 04, 05 | Extract `ipAssignment` enum (Present / Missing / Partial) per agreement |
| What open-source licences are in use, and any copyleft? | 05 | `ai_qa_multi_file` on the open-source report or SBOM |
| What litigation is pending or threatened, and the amounts? | 07 | `ai_qa_multi_file` on the litigation schedule and letters |
| What debt has change-of-control or prepayment triggers? | 02.03 | Extract per facility: `cocDefault`, `prepayment`, `amount` |
| Which leases need landlord consent on assignment or change of control? | 03.04 | Same fields as contracts |
| What permits or licences are non-transferable? | 08 | Extract `transferable` enum per permit |

## Judgment

- "None found" from extraction is a finding only for files that were readable; list unreadable and image-only files as not assessed.
- Deemed-assignment language ("a change of control shall be deemed an assignment") is change-of-control even when the clause is titled Assignment. Ask for both fields.
- Amendments and side letters can change a contract's answer; when a counterparty has several files, report them together.
- Whether a clause is triggered by this deal's structure (share vs asset deal) is the attorney's call; report the language, not the conclusion.
