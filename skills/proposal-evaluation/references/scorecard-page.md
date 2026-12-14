# Scorecard scenario page

Load `box-brand-kit` first. Embed all scores, weights, facts and evidence as data; recalculation happens in the browser; the page doesn't call Box. Design the view a panel chair puts on screen: "here's how they rank on the published weights, and what happens if we weigh price more".

1. **Hero band (Navy):** wordmark **box**; "<RFP or program>: proposal scorecard"; "<n> proposals · <n> criteria · weights from <RFP file | you | proposed> · as of <date, time>"; the summary sentence; the fixed line "Recommendation for the evaluation panel. The panel makes the award decision."
2. **Three tiles:** **Leading** (bidder and weighted score, live; "baseline: <name> <score>" muted when different); **Non-compliant** (count of bidders failing a mandatory requirement, "<n> need clarification" muted; takes the accent when above zero, else Leading does); **Margin** (first minus second; under 0.3 on the 1–5 scale reads "close: consider the evidence, not the decimals").
3. **Weights panel:** one slider per criterion (0–50, step 5) labelled with name, current and RFP weight; live "Total: 100" (weights normalise automatically, and the page says so); "Reset to RFP weights", "Equal weights"; toggle "Include non-compliant bidders" (default on with their flag; off greys them out, never deletes them). Criteria "not in the RFP" start at 0 and say why.
4. **Scorecard:** criteria (with weight) × bidders, ordered by current rank. Cell: number plus short label ("4 · fully meets"), single-hue shading with the number always visible. Bottom rows: weighted total (bold), rank, change vs baseline ("▲1" with text "up 1"), mandatory chip ("Met", "Not met: insurance", "Clarify"). Bidder headers link to their proposal in Box.
5. **Ranking chart:** a horizontal bar per bidder (weighted total, Box Blue) with a thin baseline marker; bars reorder smoothly; no extra colour on the leader.
6. **Facts table:** bidder × facts (price with currency, pricing model, timeline, key personnel, staffing, certifications, exceptions, validity); lowest price and shortest timeline tagged in text; feasibility flags.
7. **Cell drawer** (click or Enter; Esc closes): criterion text from the RFP, score and rationale, quoted passages with documents linked to `https://app.box.com/file/<id>`, what wasn't addressed; "Open in Box", "Copy rationale".
8. **Mandatory requirements:** requirement × bidder (Met / Not met / Clarify), passage in the drawer.
9. **Notes** (only if true): weights normalised, criteria proposed, addenda applied, facts read from text without Box AI, prices not comparable, files possibly past Box AI's first 1 MB.
10. **Footer:** "Generated from your Box content · as of <time> · recommendation for the evaluation panel". "Private until you share it. Contains bidders' confidential pricing."

Toolbar "Download CSV": one row per bidder × criterion (weight, score, rationale, evidence links) plus a totals row per bidder at the current weights.

Don't: draw "Award", "Notify bidder" or "Save scores" buttons; hide or drop a non-compliant bidder (grey it with the reason); use sample bidders or placeholder scores.
