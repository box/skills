# Report layout

Sections in this order. Cite or link every Box file with `https://app.box.com/file/<id>` or the url Box returned; never guess a link.

1. **Advisory notice.** One or two sentences: guidance for a human reviewer, who makes the activation decision. Say if the ICH E6(R3) fallback was used.
2. **Site summary.** Study/protocol, site number and name, PI, country, linked EDL, applicability column, review date. Mark values from content "not in folder metadata". Include material conflicts and access limits.
3. **Status counts.** ✅, ⚠️, ❌, ➖ and total. The total equals the number of EDL rows.
4. **Document assessment.** Table with exactly these columns: `EDL ID | Requirement | Status | Documents (linked) | Notes`. One row per EDL row, spreadsheet order. Primary documents first, then "(supporting)" ones. Notes explain ⚠️, ❌, ➖ and supporting files, and say what is needed. Leave Notes blank for ✅ unless a short clarification is essential.
5. **Action items.** Numbered, grouped by owner: Site, Sponsor/CRO, Other. Start each with the status emoji it resolves and cite the exact EDL ID. Only actions supported by findings. Before an SIV, add a "Can close at SIV" group. None: "None identified."
6. **Metadata discrepancies.** What metadata says (or that it is absent) and what content shows. Group files that share the same gap. Omit if none.
7. **Unrelated documents.** Only files that relate to no EDL row. Omit if none.
8. **Review limitations.** Anything not accessed or fully read, and its effect. Omit if none.
