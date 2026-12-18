# Clinical review log

This log records outside reviews of the case content and the commits that applied them. Each correction commit's message describes the changes in detail.

The December 9, 2026 OpenEvidence review outputs are Word files kept privately by the case author, not in this public repo: `bed1-septic-shock-review-corrections-decisions-1-12.docx`, `bed1-decision13-corrections-addendum.docx`, `bed2-ards-case-review-corrections.docx`, `bed3-euglycemic-dka-case-review-corrections.docx` and `bed-4-case-review-corrections.docx`. (An earlier version of this log said they had not been saved; that was wrong.) The December 18 change files, one per bed, repeat each December 9 review as their body and add the faculty feedback on top. This folder is public, so remove anything that should not be published before adding any of these files here.

| Date | Reviewer | Scope | Commit | Summary |
|------|----------|-------|--------|---------|
| 2026-12-09 | OpenEvidence | Bed 1 (septic shock), decisions 1–12 | b90dad7 | Added hypertension to the history, fixed internal inconsistencies, tightened source attributions and certainty labels, regraded Decision 12 Option D |
| 2026-12-09 | OpenEvidence | Bed 2 (ARDS) | a1a8dd2 | Fixed PEEP/FiO2 table labels, ARDSNet pH rule and recruitment-maneuver option; added oseltamivir and infusions; replaced uncitable sources |
| 2026-12-09 | OpenEvidence | Bed 3 (euglycemic DKA) | 4a8b139 | Restored the full resolution rule; fixed phosphate units and fluid line; added insulin/potassium plan, C-peptide timing, ADA 2026 SGLT2 position, metformin |
| 2026-12-09 | OpenEvidence | Bed 4 (variceal bleed) | 9df58e2 | Added data needed to recompute Child-Pugh and MELD; made balloon tamponade the US bridge; added TIPS futility thresholds, lactulose and thiamine; corrected trial and medication wording |
| 2026-12-09 | OpenEvidence (addendum) | Bed 1, decision 13 | 1abb2a1 | Rewrote the discharge medication restart plan with criteria, dates and owners; updated distractors, key point and sources |
| 2026-12-18 | Faculty feedback, consolidated with the earlier OpenEvidence corrections | Bed 1, whole case (now 12 decisions) | ae75885 | Followed faculty direction: MAP target of at least 65; removed passive leg raise, VTI, CO₂ gap and troponin; deleted the 15-hour decision; rebuilt 14 hours around a diuretic challenge (dobutamine now a distractor); rebuilt Day 4 around an ICU-PAUSE handoff with a worked example; AF shown on the monitor at 8–14 hours; removed dobutamine from later infusions; labeled the isolate ESBL; balanced option lengths across all 12 decisions; updated the evidence-uncertain list |
| 2026-12-18 | Faculty feedback, on top of the December 9 OpenEvidence corrections | Bed 2 (ARDS), 5 decisions | 042a8d2 | New title and ED course; blood gases unflagged with FiO2 shown; ICU arrival options as a table; generated ventilator screen at 4 hours with answer callouts; options shortened to a shared pattern; ECMO selection criteria added |
| 2026-12-18 | Faculty feedback, on top of the December 9 OpenEvidence corrections | Bed 3 (euglycemic DKA), now 6 decisions | 042a8d2 | Medicine consult framing with bare diagnosis options; venous blood gases with PCO2; 20 minutes and ICU day 2 as select-all; new 30-minute select-all on lab monitoring; ADA 2027 citations |
| 2026-12-18 | Faculty feedback, on top of the December 9 OpenEvidence corrections | Bed 4 (variceal bleed), now 6 decisions | 042a8d2 | New title; last drink in the patient line; parallel option sets; withdrawal monitoring and thiamine from 30 minutes; Day 2 as select-all; Day 4 split into rebleeding/transplant and a new select-all on alcohol withdrawal and alcohol use disorder |

The December 18 change file (`bed1-consolidated-corrections.docx`) holds the faculty feedback and the author's choices. It is kept privately, not in this public repo. Choices made by the case author when applying it:

- 14 hours: the faculty's diuretic-first best answer was kept as built, even though it differs from the 2026 Surviving Sepsis guideline's suggestion of dobutamine. The guideline point appears only in the evidence-uncertain list.
- All nine of the file's stated assumptions (A1–A9), including its scripted values, were accepted as written.
- Day 4: the ICU-PAUSE note for this patient is shown to learners as a worked example.
- Options for six decisions (15 min, 20 min, 3 h, 8 h, 10 h, 40 h) were rewritten for length by Claude Code under rule G1 and still need the author's review.

Bed 1 has not yet had a full faculty review of the final text.

The December 18 change files for Beds 2–4 (`bed2-ards-case-review-corrections.docx`, `bed3-euglycemic-dka-case-review-corrections.docx`, `bed-4-case-review-corrections.docx`, the December 18 versions) are also kept privately. Choices made by the case author when applying them:

- Unit board: the teaching focus is hidden on all four cards, including Bed 1, and shown only in the end-of-case summary. The suggested new titles for Beds 2 and 4 were accepted.
- Bed 2: the faculty's starting PEEP of 10–14 was kept as built (flag R2-AF1); the best-answer explanation calls it a first step before table titration. The ventilator screen is a schematic drawn from the file's specification, not a licensed recorded tracing (flag R2-AF3).
- Bed 3: the empagliflozin hint was moved from the patient line into a home-medicines line in Decision 1 (flag R2-AF4), and the ADA citations were updated to the 2027 Standards (flag R2-AF2).
- Bed 4: the massive transfusion protocol stays "partly right" (flag R2-AF1). Withdrawal monitoring by objective signs and IV thiamine were added to the 30-minute best-answer explanation and key point, not to the option text (flag R2-AF2).
- All other stated assumptions in the three files were accepted as written.

Small changes made by Claude Code while applying the files, for the author to check:

- "Select all that apply" appears once as a note above each checkbox list rather than inside the question text.
- Bed 2: "The settings below are the ED's" reads "The ventilator settings on the monitor are the ED's", to match the site layout. The 4-hour explanation adds one sentence about the volume trace, as the file's rendering notes ask.
- Bed 3: the ICU day 2 values moved from the scene text into the lab grid. Item explanations were assembled from the body changes the file names; some were trimmed so that two items do not repeat each other.
- Bed 4: the Day 4 rebleeding decision is now tagged as hepatology rather than transitions. Short lead sentences were added to two remapped explanations (30-minute B and D, 2-hour D) so they match the new option text. The acamprosate item notes that his estimated creatinine clearance is above 50.
- High and low flags were removed only where the faculty asked: all Bed 2 blood gases, and the Bed 3 venous gases and presentation labs. Other lab flags remain.

Beds 2–4 have not yet had a faculty review of the final text.
