# Data room structures (deal-room)

Start from the base tree, drop what the deal doesn't need, add the sector sections. Number top-level folders `00`–`90` and subfolders `NN.NN`. Folder names: number, space, short name ("03.02 Customer contracts"); no slashes, no trailing dots.

## Base tree (share purchase of an operating company)

```
<Project> Data Room/
├── 00 Process/                 NDA, process letter, bid instructions, Q&A log, room index
├── 01 Corporate/
│   ├── 01.01 Charter and bylaws
│   ├── 01.02 Board and shareholder minutes
│   ├── 01.03 Cap table and equity plans
│   └── 01.04 Subsidiaries and org chart
├── 02 Financial/
│   ├── 02.01 Audited and management accounts
│   ├── 02.02 Budgets and forecasts
│   ├── 02.03 Debt and security
│   └── 02.04 Quality of earnings
├── 03 Material contracts/
│   ├── 03.01 Customer contracts
│   ├── 03.02 Supplier and vendor contracts
│   ├── 03.03 Partnerships, JVs and distribution
│   └── 03.04 Leases
├── 04 Employment/
│   ├── 04.01 Key employee agreements
│   ├── 04.02 Benefit and incentive plans
│   └── 04.03 Policies and disputes
├── 05 Intellectual property/
├── 06 Tax/
├── 07 Litigation and disputes/
├── 08 Regulatory and compliance/
├── 09 Real estate and assets/
├── 10 Insurance/
└── 90 Clean team/              Competitively sensitive data; clean-team members only
```

## Deal-type changes

| Deal type | Change |
|---|---|
| Asset purchase | Replace 01 Corporate with "01 Assets and title"; 03 becomes "03 Assigned contracts" with a consent tracker; drop cap table |
| Merger | Add "11 Integration planning" (internal only) and mirror the tree for both sides if mutual diligence |
| Carve-out | Add "11 Separation and TSA" (transitional services, shared contracts, shared IP, IT separation); flag shared contracts in 03 |
| Minority investment | Lighter tree: 01, 02, 03 (top 20 contracts), 05, 07, plus "11 Investor rights" (shareholder agreement, side letters) |
| Financing / refinancing | 01, 02, 02.03 expanded, 09, 10; drop 04 detail |

## Sector additions

| Sector | Add |
|---|---|
| Software / SaaS | 05.01 Patents and trademarks · 05.02 Software and open source · 05.03 IP assignments · "12 Information security" (SOC reports, pen tests, incidents) · "13 Data privacy" |
| Healthcare / life sciences | "12 Licences and permits" · "13 Reimbursement and payers" · "14 Clinical and product" · patient-data handling under 13 |
| Manufacturing / industrial | "12 Environmental, health and safety" · "13 Product liability and recalls" · "14 Facilities and equipment" |
| Financial services | "12 Regulatory licences and capital" · "13 Compliance and AML" · "14 Customer complaints" |
| Real estate heavy | Expand 09 by property; title, surveys, environmental reports per site |

## Judgment

- A seller's room is curated: only what the seller chooses to disclose. A buyer's internal workspace (analysis, memos, issues list) is a separate folder outside the room, never inside it.
- Put the index and Q&A log in 00 so every party sees the same process documents.
- Keep internal-only folders (integration planning, deal team notes) outside the room tree or excluded from every external grant.
