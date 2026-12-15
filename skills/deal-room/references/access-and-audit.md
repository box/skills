# Access matrix, audit flags and pages (deal-room)

## Default access by party (adjust to what the user says)

| Party | Folders | Role | Notes |
|---|---|---|---|
| Deal lead and deal counsel (seller side) | Room root | `editor` | Co-owner can only be set in the Box web app |
| Seller functional owners (finance, HR, IP) | Their section | `viewer uploader` | They add documents, can't reorganise |
| Buyer deal team (competitive phase) | Agreed sections, not 00 internal notes, not 90 | `previewer` | No downloads while other bidders remain |
| Buyer deal team (exclusivity) | Same sections | `viewer` | Only when the user says downloads are allowed |
| Buyer's outside counsel | Legal sections (01, 03, 04, 05, 07, 08) | `previewer` or `viewer` | Same phase rule as the buyer |
| Buyer's financial / tax advisers | 02, 06 | `previewer` or `viewer` | |
| Auditors | 02 and 06 only | `viewer` | |
| Clean team | 90 Clean team only | `previewer` | Named individuals; never the whole buyer group |

Use `can_view_path: false` on every external grant to a subfolder. Grant per section rather than root, because folder access includes everything added later.

## Audit flags (worst first) and why

| Flag | Why it matters |
|---|---|
| Open shared link on any room folder | Anyone with the link can see it, including future uploads |
| Company shared link on a sensitive section (02, 04, 90) | Everyone in the enterprise can open it, beyond the deal team |
| External `editor` | Can delete, move and invite others |
| External access at the room root | Covers internal and future folders |
| Clean-team folder visible to someone not on the clean team | Competitively sensitive data leak; antitrust exposure |
| Buyer with `viewer` (download) during a competitive phase | Documents can leave the room |
| Pending invite older than 7 days | Wrong address or the person isn't on the deal |
| External grant with no expiry after the deal date the user gave | Access outlives the deal |
| Collaboration not restricted to the enterprise | External invites possible by anyone with invite rights |
| Non-owners can invite | Access can spread without the deal lead |

Fix by lowering a role (`update_collaboration` to `previewer`) or narrowing a link (`access: "collaborators"`). Full removal happens in the Box web app; give the folder link.

## Pages (load box-brand-kit first; footer "Generated from your Box content · as of <time>"; private until shared)

**Room page (after a build).** Hero: "<Project> data room", parent path, "<n> folders created". Tiles: folders, parties with access, documents filed. Body: the numbered tree, each folder linked to `https://app.box.com/folder/<id>`, with document counts when populated. Manifest table (number, name, id) with a "Copy manifest" button.

**Access audit page.** Hero: "<Project> data room: who can see what", as of. Tiles: parties with access, external parties, flags; the flags tile carries the accent. Main view: matrix with folders as rows and parties (person, domain or group) as columns; each cell shows the role chip or "—"; flagged cells carry a warning chip with its reason. Toggle "Group by domain". Flags list below the matrix, worst first, each with the folder link and the fix. Note any folders whose collaborations couldn't be listed.

**Diligence findings page.** Hero: the question, scope ("42 files in 03 Material contracts"), as of. Tiles: files checked, files with a hit, not assessed. Table: file (linked), finding, cited passage with section, confidence. "Not assessed" list with reasons. Boundary line: "Findings for attorney review; whether a clause is triggered or material is an attorney decision."

Text fallback for each: the matching table in markdown with links, flags first.
