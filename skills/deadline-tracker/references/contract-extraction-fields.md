# Path B extraction fields

Pass this array as `fields` to `ai_extract_structured_from_fields`. Without Box AI, read the contract text for exactly these keys, types and prompts. The keys are stable so they can become metadata field keys later (step 7). The prompts settle what a paralegal would otherwise ask.

```json
[
  { "key": "counterparty", "displayName": "Counterparty", "type": "string",
    "description": "The other party to the agreement",
    "prompt": "The legal name of the party other than our company (the vendor, supplier, customer or landlord). If there are several, give the main one." },
  { "key": "documentType", "displayName": "Document type", "type": "enum",
    "options": [ { "key": "MSA" }, { "key": "SOW" }, { "key": "Order form" }, { "key": "Subscription agreement" }, { "key": "Lease" }, { "key": "Amendment" }, { "key": "Renewal letter" }, { "key": "Other agreement" } ],
    "prompt": "What kind of agreement this document is. Choose Amendment or Renewal letter if it changes or extends another agreement." },
  { "key": "effectiveDate", "displayName": "Effective date", "type": "date",
    "prompt": "The date the agreement takes effect (not the signature date unless they are the same)." },
  { "key": "endDate", "displayName": "End date", "type": "date",
    "prompt": "The date the current term ends or expires, as stated. If the document only gives a term length, leave this empty." },
  { "key": "initialTermMonths", "displayName": "Initial term (months)", "type": "float",
    "prompt": "The length of the initial term in months (one year = 12). Empty if not stated." },
  { "key": "autoRenew", "displayName": "Auto-renews", "type": "enum",
    "options": [ { "key": "Yes" }, { "key": "No" } ],
    "prompt": "Yes if the agreement renews automatically unless a party gives notice; No if it simply ends or needs a signed renewal." },
  { "key": "renewalTermMonths", "displayName": "Renewal term (months)", "type": "float",
    "prompt": "The length of each automatic renewal term in months (successive one-year terms = 12). Empty if it doesn't auto-renew." },
  { "key": "nonRenewalNoticeDays", "displayName": "Non-renewal notice (days)", "type": "float",
    "prompt": "How many days before the end of the term a party must give notice to stop the renewal. Convert months to days (1 month = 30, 3 months = 90). Empty if not stated." },
  { "key": "terminationForConvenienceDays", "displayName": "Termination for convenience notice (days)", "type": "float",
    "prompt": "If either party (or our company) may terminate for convenience at any time, the notice period in days. Empty if there's no termination for convenience." },
  { "key": "contractValue", "displayName": "Contract value", "type": "float",
    "prompt": "The annual fee or annual contract value as a number. If only a total value is given, give the total and say so in the cited text." },
  { "key": "currency", "displayName": "Currency", "type": "string",
    "prompt": "The ISO currency code of the contract value (USD, EUR, GBP)." },
  { "key": "noticeClause", "displayName": "Notice clause", "type": "string",
    "prompt": "The section number and the method and address for giving notice (e.g. '§12.2, written notice by courier to Legal Department, 100 Main St')." }
]
```

## Reading the results

- Enum values come back as the option key; dates as `YYYY-MM-DD`; numbers as numbers.
- `confidence_score[key].level` LOW on `endDate` or `nonRenewalNoticeDays` is a row flag; show `reference[key][0].text` and its page in the row drawer.
- `documentType` Amendment or Renewal letter: pair it with the agreement for the same counterparty; the later document's dates win.
- A value of "not found" or empty is missing, not zero.
