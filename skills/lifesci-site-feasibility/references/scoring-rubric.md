# Scoring rubric

Weights come from the feasibility expert. The point anchors inside each criterion, the category floors and the turnaround bands are **defaults**: replace them with your sponsor's or CRO's own rules when you have them.

## A. Disqualifiers (check first)

| Condition | Effect |
|---|---|
| Unresolved Health Authority Warning Letter (site or PI) | Disqualified, flag "High risk: non-compliance" |
| Debarment of the PI or listed study staff | Disqualified |
| No access to the target patient population | Disqualified |
| Closed-out Warning Letter | Category capped at Selection with Reservation, flagged |

Still score a disqualified site so the team can see why. If a letter's status isn't stated, treat it as unresolved and add a follow-up.

## B. Patient population (30)

| Element | Points |
|---|---|
| Eligible pool and estimate against the per-site target: comfortably above 12, meets 8, below 4, none or not provided 0 | 12 |
| Past recruitment in this or a similar population: met or beat target 12, 75 to 99% 8, 50 to 74% 4, under 50% or no history 0 | 12 |
| Estimate source: EMR query or past actuals, checked against key criteria 6; partial source 3; none 0 | 6 |

**Competing studies:** deduct 3 for partial overlap, 6 for direct overlap, 10 for several directly overlapping studies (floor 0). Flag "Sponsor specialist follow-up: competing study" and say so in the narrative. No overlap: note it, no deduction.

## C. Site staff experience (20)

| Element | Points |
|---|---|
| Success in the same indication or therapeutic area (enrollment, quality) | 8 |
| PI experience with sponsored trials and investigator obligations | 6 |
| Protocols of similar complexity | 3 |
| Staff stability and capacity: turnover, hours available, PI's concurrent studies | 3 |

A new site with a new PI: at most 6 of 20, flag "Inexperienced site and PI: deviation and enrollment risk".

## D. Facilities and equipment (20)

For each protocol-required item: met 1.0; met through a documented affiliate or vendor arrangement 0.75; gap with a stated fix 0.25; not met or not provided 0. Points = 20 × (sum ÷ number of required items).

A mandatory item that isn't fully met limits the category to Selection with Reservation. If no fix is described, flag "Mandatory requirement unmet, no remedy stated".

## E. Regulatory compliance (20)

| Reported history | Points |
|---|---|
| Inspected with no action indicated, or no findings | 20 |
| Never inspected, no findings reported | 16 |
| Form 483 or voluntary action, closure documented | 12 |
| Open findings or official action indicated | 5 |
| Closed-out Warning Letter | 4 |
| Unresolved Warning Letter, or not answered | 0 |

Deduct 5 for a critical sponsor or CRO audit finding (floor 0). For non-US sites, apply the same logic to that authority's inspection outcomes.

## F. SSU efficiency (10)

| Measure | Points |
|---|---|
| CDA signature: 5 business days or fewer 5, 6 to 10 3, over 10 1 | 5 |
| Feasibility survey: on or before due date 5, up to 5 business days late 2, later 0 | 5 |

If neither measure is available, leave F out and rescale: score = (B+C+D+E) ÷ 90 × 100. If only one is available, score = (B+C+D+E+that one) ÷ 95 × 100. Say which was used. Missing data in B to E is never rescaled.

Round the final score to a whole number.

## G. Category

Take the most restrictive of:
1. any disqualifier or cap from A;
2. the score floor (85, 70, 55; under 55 is Disqualified);
3. the type of weakness: enrollment or minor operational constraint → at most Secondary; facility or staff deficit → at most Selection with Reservation.

## H. Fields for extraction

`site_name`, `pi_name`, `eligible_patients`, `enrollment_estimate`, `estimate_source`, `past_enrollment`, `competing_studies`, `pi_experience`, `indication_experience`, `staff_turnover_capacity`, `required_equipment_and_storage`, `inspection_history`, `warning_letters_or_debarment`, `audit_findings`, `cda_dates`, `questionnaire_sent_due_returned`, `site_concerns`.

Extraction feeds scoring only. The master table's response columns need every question as written, from the file text.
