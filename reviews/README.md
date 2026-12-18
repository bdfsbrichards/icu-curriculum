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

The December 18 change file (`bed1-consolidated-corrections.docx`) holds the faculty feedback and the author's choices. It is kept privately, not in this public repo. Choices made by the case author when applying it:

- 14 hours: the faculty's diuretic-first best answer was kept as built, even though it differs from the 2026 Surviving Sepsis guideline's suggestion of dobutamine. The guideline point appears only in the evidence-uncertain list.
- All nine of the file's stated assumptions (A1–A9), including its scripted values, were accepted as written.
- Day 4: the ICU-PAUSE note for this patient is shown to learners as a worked example.
- Options for six decisions (15 min, 20 min, 3 h, 8 h, 10 h, 40 h) were rewritten for length by Claude Code under rule G1 and still need the author's review.

Bed 1 has not yet had a full faculty review of the final text.
