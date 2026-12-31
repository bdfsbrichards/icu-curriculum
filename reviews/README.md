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
| 2026-12-28 | OpenEvidence | Bed 5 (fluids and access), 7 decisions | 57cfa5a | Applied a full revised case: uses the existing 22-gauge first; narrowed the catheter, connector and sheath flow claims; new 9-hour blood gas with an albumin-corrected gap; vasopressin, hydrocortisone and central access added at 9.5 hours; bicarbonate outcome no longer shows the blood pressure improving, and SODa-BIC and the pH-trigger bias are described; maintenance fluid moved to Day 4 with saline-free diluents, 20–25 mL/kg/day and a diuresis start rule; mesenteric ischemia considered; evidence-uncertain list grown from 6 to 13 items; facilitator notes on two discussion questions |
| 2026-12-30 | OpenEvidence | Bed 6 (heparin-induced thrombocytopenia), decisions 1–4 | 12b88db | Her 4Ts total is now 6–7, measured from the post-heparin peak; separated ASH's advice for high and intermediate scores; ICU argatroban start sourced to NCCN and ACCP; fondaparinux and DOAC reasoning rests on duration of effect, not absorption or the lack of an antidote; LMWH cross-reactivity softened and the label contraindication added; conflicting platelet transfusion evidence described, with NCCN's threshold of 50; aspirin raised at Decision 4; 9 sources added, 1 removed |
| 2026-12-30 | OpenEvidence | Bed 6, decisions 5–7, discussion and uncertainty lists | 12b88db | Provisional "suspected HIT" label until the SRA is back; ELISA specificity and OD bands matched to her IgG test and to what the source reports; ASH's DOAC-over-warfarin suggestion and the 2026 DOAC meta-analysis rates cited; 3 months counted from the start of argatroban; aspirin discussed using the AQUATIC trial; intraoperative heparin after antibodies clear is now "preferred", with which assay must be negative and a platelet check afterward; discharge plan adds the rivaroxaban step-down and aspirin restart dates; facilitator note on the 4Ts baseline question; uncertainty list revised and two items added; 6 sources added |
| 2026-12-30 | OpenEvidence (final consolidation) | Bed 6, follow-up edits | 12b88db | Decision 1 says "studies", not "trials"; Decision 2's key point scans for clot now if there are symptoms or a high score, and in everyone once HIT is confirmed; Decision 3's bivalirudin band reads "0.05 at 30 or below" and cites Rocca and Ten Cate (NEJM 2026) for the andexanet withdrawal; Decision 7's rivaroxaban entry says "by mouth" |
| 2026-12-30 | OpenEvidence (two part reviews plus the final consolidation) | Heparin-induced thrombocytopenia learning module and HIT calculator | d6a77e6 | ASH's advice against testing at low scores, with exceptions for missing data and ECMO after cardiac surgery (2026 AATS consensus); leg scans for symptoms or a high score, and in everyone once HIT is confirmed; a negative immunoassay rechecked at a high score; NCCN named for the bivalirudin bands, the ICU argatroban start and fondaparinux caution at CrCl 30–50; rivaroxaban limits; duration aligned across ASH, the British guideline, NCCN and AATS; heparin limited to cardiac surgery is now "preferred", after retesting; aPTT remains the only argatroban monitoring taught; three check options regraded (Section 2 C to not the best choice; Sections 5 A and 6 A to acceptable alternative); calculator fixes for band gaps, rounding near CrCl 30, dialysis, argatroban concentration and liver dysfunction |
| 2026-12-30 | OpenEvidence (five part reviews, consolidated by the reviewer into one final export) | Bed 7 (aortic dissection), 8 decisions | f14459f | Reviewer decided every open question. No grade changed. Decision 3's beta-blocker answer kept as expert judgment, with AATS and the 2025 blood pressure guideline set against each other in the key point; clinical sign-off still pending. Decision 4 now uses clevidipine, not nicardipine. ADvISED's 4.4% restored with its 5 cases; tenecteplase can't be stopped; the right arm "underestimates" rather than reads "falsely low"; low presenting pressure defined as 80 or below; reasons to reconsider surgery widened (frailty, the patient's wishes; coma alone is not one); cord checks after hemiarch repair; uncertainty list grew from 8 to 13 items; 9 sources added |
| 2026-12-30 | OpenEvidence (same final export) | Aortic dissection learning module and calculator | bdc736e | Section 4 teaches the pressure target in steps (15% fall, then toward 120 only while the exam is stable); drug table adds reversibility and contraindications; transport data reworded; TEM spinal cord note and EACTS/STS grades; risk-factor rows given absolute risks; ADvISED counts and FEU units; mortality table adds the 1996–2018 IRAD report; type B definitions note where guidelines disagree; INSTEAD-XL, Medicare and timing evidence described more fully; key points and uncertainty list revised (11 to 17 items); calculator: target floor of 120 with messages below 120 and below 90, longer esmolol, labetalol, nicardipine and clevidipine warnings, D-dimer in FEU, and a source list |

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

Bed 5 and the Fluids and access learning module (added December 28, 2026) were built from a December 2026 revision of a fluids and access teaching chapter, kept privately by the case author. Neither has yet had a faculty review. The module has not yet had an OpenEvidence review.

The December 28 Bed 5 review output (`icu-case-bed-5-revised (1).docx`) is a complete revised case with a change log, kept privately. Claude Code applied it as written, restored bold emphasis in the key points, and made two related changes outside the case: the calculator's "Bed 5's bicarbonate" example now uses the revised gas (HCO₃⁻ 7 rising to 10), and the maintenance calculator notes NICE's lower range of 20–25 mL/kg/day for older or frail patients and kidney or heart failure. Two discussion questions now carry facilitator notes, which the debrief shows on request.

Items the review left for the case author to decide, with the author's choices (December 28):

- The author accepted as written: vasopressin, hydrocortisone and central and arterial lines at 9.5 hours; every value the review invented or chose for illustration (listed below); and furosemide 40 mg IV.
- Day 4 diuresis start rule: kept, but presented as "one practical approach", with a line telling learners to follow their own unit's criteria where they exist (explanation and key point).
- Day 4 contrast CT: starting furosemide that evening stays the best answer. The explanation now adds that waiting for the morning creatinine is also reasonable.
- NICE CG174 figures: still unverified. The NICE website refused automated access.

The items as the review listed them:

- Decision 1: Option B's consequence now has about 1 L, not 300 mL, given through the 22-gauge.
- Decision 4: new gas values (pH 7.02, PaCO₂ 28, HCO₃⁻ 7, chloride 114, PaO₂ 95) and an added albumin of 2.8 g/dL.
- Decision 5: vasopressin 0.03 units/min and hydrocortisone 50 mg every 6 hours added; the question and hint now cover blood pressure.
- Decision 6: the ventilator rate example (30 to 34) and the post-dose gas (pH 7.21, PaCO₂ 26, HCO₃⁻ 10) are illustrative, not trial data.
- Decision 7: invented values (CT angiogram result, lactate 1.2, bicarbonate 21, magnesium 1.6, no dialysis, 24 hours off vasopressors, capillary refill 2 seconds, no prior diuretic, urine output 130 mL/h after furosemide, Day 6 values).
- Decision 7: the diuresis start rule combines criteria from several studies and hasn't been tested as a set; the stop rules and the 1 L per day target are teaching judgments.
- Decision 7: furosemide 40 mg IV for fluid overload after septic shock is outside the label's named indications.
- Decision 7: he has a contrast CT on the day furosemide starts. Some faculty would wait for the morning creatinine; decide whether to accept that answer.
- Decision 7: the NICE CG174 figures, especially glucose 50–100 g/day, still need checking against the guideline itself.

Bed 6 (heparin-induced thrombocytopenia) and its learning module (added December 29, 2026) were built from a December 2026 OpenEvidence revision of the 2011–2012 HIT chapter, kept privately by the case author. Neither has yet had a faculty review. Both had OpenEvidence reviews on December 30 (below). Choices made by Claude Code when building them, for the author to check:

- The chapter's original authors are not named on the site.
- The patient's stent was moved to 3 years ago (stable disease, on aspirin), and her earlier heparin exposure to a COPD admission 2 months ago. The chapter had an MI with PCI 2 months before an elective hip replacement, which the 2024 ACC/AHA perioperative guideline (reaffirmed 2026) would usually delay.
- The case continues past the chapter's questions: argatroban titration, platelets before a drain removal, the ELISA result (OD 2.4), the switch to rivaroxaban, and a discharge plan. These values were chosen for illustration.
- Baseline aPTT is 28 s (the chapter said 20 s). Fibrinogen, liver tests and the platelet trend were added.
- Left out because they could not be confirmed: the chapter's "42% of patients labeled for suspected HIT did not have it" (attributed to Chatterjee et al., 2026) and the pooled "352 patients, 6.4% thrombosis, 3.9% bleeding" (attributed to Galyfos et al., 2026). Both papers exist; the specific figures were not checked against the full text.
- The chapter's "310-patient cohort" on platelet transfusion was replaced with Goel et al., Blood 2015 (a national cohort).
- "Thompson et al., JACC 2026" is cited as the 2024 ACC/AHA perioperative guideline, reaffirmed in 2026.
- The bivalirudin renal dosing is shown as "one published scheme"; doses differ between protocols.
- New: a HIT calculator (4Ts score, Cockcroft–Gault, argatroban rate, bivalirudin and fondaparinux doses).

The December 30 review of Bed 6, decisions 1–4 (OpenEvidence's reply to `bed6-hit-part1.md`), was pasted into the session as JSON and is kept privately. Claude Code applied all 30 edits as written. Notes for the case author:

- No grading or best answer changed. The general 4Ts band "6–8 (high)" is unchanged; only this patient's total changed, to 6–7.
- Each edit's search text matched once, after treating the review's hyphens in number ranges as the site's en dashes. In D2-11 the export had dropped the key point's bold markup; the edit was applied with the bold kept.
- D4-04 (aspirin) was later replaced by the review of Decisions 5–7 (see below). Decision 4 now says only that she is still on aspirin and that the question comes up again at the oral switch.
- Cross-check: the one mention of her 4Ts total in Decisions 5–7 (Decision 5, best answer) now says 6–7.
- Not yet edited, pending the module review: "LMWH cross-reacts with HIT antibodies" also appears in Decision 2 Option D and Decision 7 (neither review edited them) and in the module's Section 5 check question; "one published scheme" for bivalirudin appears in the module's agent table and the HIT calculator; the module's agent table attributes the 0.5 mcg/kg/min ICU start to "guideline"; the intermediate-score prophylactic-dose wording appears in the module's Section 5 and the 4Ts result text.
- The HIT calculator's 4Ts scorer takes each level from the user, so the 50% rule is applied by whoever scores; its Bed 6 example scores the fall as 1.

The December 30 review of Bed 6, Decisions 5–7 (OpenEvidence's reply to `bed6-hit-part2.md`), also pasted as JSON and kept privately, was applied as written except as noted:

- No grading, best answer or belongs/doesn't-belong status changed. After both reviews, "6–8" appears in the case only as the general high-probability band.
- D5-01 (her 4Ts total in Decision 5) had already been applied as a cross-check from the first review.
- D7-01 (relabel "Infusions" as "Medications" for Decision 7's rivaroxaban) was not applied: "Infusions" is a fixed display label shared by every case. Rivaroxaban still appears under it on Day 13.
- D6-07 and D7-10 matched once after allowing for bold markup that the export had dropped; the bold was kept.
- The Decision 6 scene is back to "Her aspirin has been continued.", the text the reviewer read, now that the revised D4-04 no longer suggests a pause.
- Unverified items: Barouqa et al., Am J Clin Pathol 2024 was confirmed by hand (PubMed 37936260; AJCP 161(2):122–129) and kept. "Reaffirmed 2026" for the perioperative guideline matches the ACC's September 29, 2026 notice that the joint committee reaffirmed the 2024 guideline. The figures for Galyfos 2026 that this log earlier listed as unconfirmed (352 patients; thrombosis about 6%, bleeding about 4%) are now in Decision 6, as reported by the reviewer.
- Module statements this review asked to report, not edit, pending the module review: the OD table's "Below 0.40: near 0%" row (Section 4); "heparin limited to the operation itself is acceptable" (Section 7 body and key point); and "a 2024 multicenter cohort found the score missed 9% of cases" listed under ICU caveats without saying it was not an ICU cohort (Section 3). The module doesn't discuss aspirin or bivalirudin clearance.

The December 30 module reviews (OpenEvidence's replies to `module-hit-part1.md` and `module-hit-part2.md`) and a final consolidation file were pasted into the session as JSON and are kept privately. The final file set the order (the two Bed 6 files, the two module files, then its own edits), replaced the earlier statuses, and recorded the author's decisions: the aPTT stays the only argatroban monitoring method taught, and the reviewer's decision stands on every open question, which approved the three regradings. Claude Code applied every edit, by ID:

- Module part 1, 33 edits (S1-01 to S4-09): all applied.
- Module part 2, 61 edits: D3-08 (Bed 6 Decision 3) and S5-01 to S7-10, KP-01 to KP-05, UN-01 to UN-05 and CALC-01 to CALC-08 all applied. CALC-08 needed no separate change, because the calculator and Section 3 share one 4Ts scorer, so S3-02 and S3-03 already cover it.
- Final file, 9 edits (FD-01 to FD-09): all applied. FD-07 replaced the item UN-05 had just added, so no drug-level monitoring is mentioned.
- Nothing was skipped or not found. No best answer changed; the only grading changes are S2-04, S5-16 and S6-07.

How the search text was matched, for the author to check:

- Hyphens in number ranges matched the site's en dashes (S1-03, S1-04, S3-11, S4-04, S5-01, S5-09, S5-12, S6-04, KP-01, FD-05). "Child-Pugh" became "Child–Pugh" and "x10^9/L" became "×10⁹/L".
- The export had dropped bold markup in S3-05, S3-06, S4-01, S5-03, S5-20 and S7-05. These were matched with the bold in place, and the bold was kept on the equivalent words.
- S3-02's search text lacked the comma the code has ("patients, such as"). S3-03's "scan the legs" appears in both the 4–5 and 6–8 bands; it was applied to the 4–5 band only, as the location says, and the 6–8 band keeps early leg scans, as the final file confirms. CALC-04 matched "One published scheme" with a capital O. FD-03 changed the value only, because the "Rivaroxaban" label is stored separately.

Calculator changes:

- CALC-01: the bivalirudin band uses the unrounded clearance: above 60, 0.15; 45–60, 0.1; 31 to under 45, 0.075; under 31, 0.05.
- CALC-02: fondaparinux already used the unrounded clearance, so its logic didn't change. The display now shows one decimal place within 1 mL/min of 30, as asked, and also within 1 of the other band edges (31, 45, 50 and 60), so 44.6 does not show as 45 next to a 0.075 dose. That extension was Claude Code's choice.
- CALC-05: the dialysis and CRRT note sits under the creatinine clearance result. CALC-06: the concentration warning shows whenever the entry isn't 1 mg/mL. CALC-07: the severe liver dysfunction sentence follows the argatroban maximum.
- All the review's calculator tests passed: CrCl 37.7 shown as 38, bivalirudin 0.075 mg/kg/h, fondaparinux 7.5 mg with the 30–50 caution, argatroban 2.1 and 8.4 mL/h, a dose of 10.1 rejected, and the six band edges from 60.1 to 29.6. The bivalirudin rate shows as 5.3 mg/h (one decimal), where the test lists 5.25. The four 4Ts scorer tests (totals 6, 2, 4 and 2) give the expected bands.

Final-file searches: no "dilute thrombin time" or argatroban "drug level"; no "one published scheme", "prefer a direct thrombin inhibitor", "without waiting for platelet recovery" or "suggests not testing"; no "heparin limited to the operation ... is acceptable". In Bed 6, "6–8" appears only as the general high-probability band.

Not covered by any edit: Bed 6 Decision 2 Option D and Decision 7 item 9 stated flatly that LMWH cross-reacts with HIT antibodies. At the author's request, both now say the antibodies "often" cross-react, matching Decision 3 and the module, and Decision 7 adds the label contraindication. The OD table's "Below 0.40: near 0%" row is unchanged, but S4-03 adds a sentence below the table saying where the figures come from.

Bed 7 (aortic dissection), its learning module and an aortic dissection calculator (added December 30, 2026) were built from a December 2026 OpenEvidence revision of the aortic dissection chapter, pasted into the session as JSON and kept privately by the case author. None of them has yet had a faculty review or an OpenEvidence review of the built text. Choices made by Claude Code when building them, for the author to check:

- The chapter's original authors are not named on the site, and the patient is unnamed.
- Bed 7 follows the chapter's Case One across 8 decisions: arrival (a new select-all built from the chapter's presentation question), the stroke code, initial therapy, the arm and target, the surgery decision, tamponade, malperfusion after repair, and discharge (a new select-all built from the discharge question). Each single-answer decision uses one of the chapter's questions with its keyed answer as best and every other option as wrong; no grade was changed. The module uses the other questions, adapted only to remove the patient's initials or give a stem its context.
- One module check question was written for the site rather than taken from the chapter: Section 4 (adding a vasodilator once the heart rate is controlled). Its grades: nicardipine or clevidipine best; more esmolol partly right; IV diltiazem and accepting 150 wrong.
- Decision 3 (initial therapy, the chapter's question M6) is marked contested in the chapter. Its key point says guidance conflicts and that the keyed answer needs cardiology and cardiac surgery approval before it is taught; the debrief and the uncertainty list repeat this.
- Illustrative values, not from the chapter: weight 80 kg (the chapter's own illustrative value), temperature in °C, SpO₂, respiratory rates and right-arm pressures where the chapter gave none, the infusion rates at 55 minutes, 4 L oxygen in tamponade, the ICU blood pressure of 92/50 (MAP 64, as in the chapter), ventilator settings, propofol and fentanyl, and the consequences shown for some wrong options.
- The monitor can now show a second arm's pressure (`bpSite` and `bp2` in a step's vitals). Only Bed 7 uses it.
- New: an aortic dissection calculator (ADD-RS with D-dimer, the arm-to-arm difference, pressure targets, and esmolol, labetalol, nicardipine and clevidipine rates), and an interactive ADD-RS in the module's Section 3.

A citation check (searches of public abstracts and guideline pages, no chapter text sent) was run before building. Changes made because of it:

- Thrombolysis is cited to the 2026 AHA/ASA stroke guideline itself (Table 8 lists known or suspected aortic arch dissection as an absolute contraindication), not the secondary checklist the chapter used. The July 2026 correction to the guideline was not read.
- The initial 15% reduction is described as the stroke guideline's supporting text, under a Class 1, C-EO recommendation, and the module says it sits uneasily with the aortic target of below 120.
- ADvISED: "missed 4.4%" for an ADD-RS above 1 with a negative D-dimer is given as "about 1 in 22", because the abstract has no rate and a secondary source gives 1 in 22.
- Removed as unverified: the Loeys–Dietz and vascular Ehlers–Danlos figures attributed to Calderon-Martinez 2025 (replaced with the abstract's arterial-event figures by gene); Jiang 2026's 42.3% vs 73.2% for repair within 5 hours (the paper is about malperfusion in general); the 2025 blood pressure guideline's advice against nitroprusside in acute cerebrovascular disease, its "20 minutes", and the C-LD grade for its aortic target; and Mussa and Kougias 2025 for avoiding TEVAR in the first 48 hours.
- Added: Pasternak 2018's combined aneurysm-or-dissection hazard ratio (1.66) next to the dissection-only 0.93; esmolol's 500 mcg/kg load marked optional, as on the label; none of the drugs is labeled for dissection.
- Not checked in full text: Pape 2015's hypertension 77%, medical mortality 57% and normal chest X-ray 29%/36% (the abstract confirms the 25% to 18% fall), and the 2025 blood pressure guideline's class for beta-blockers in pulmonary edema (seen in a snippet only).

Before publishing, the chapter itself asks for: section 4.6 and the contraindication table of the 2026 stroke guideline (now partly done, see above); cardiology and cardiac surgery approval of Decision 3; the ESC 2024 recommendation classes (cited here by text only); the full ESVS 2026 text compared with the type B sections; and trial registries checked for IMPROVE-AD, SUNDAY and EARNEST results.

The December 30 review of Bed 7, the module and the calculator used new prompts (`bed7-aorta-part1.md`, `bed7-aorta-part2.md`, `module-aorta-part1.md` to `part3.md`, made with `tools/export-review-v3.js` and kept privately). The author asked the reviewer to make the final decision on every open question and approved grading changes in advance. The reviewer applied its 205 edits and 10 merge changes itself and returned the final text as one JSON export (kept privately as `aorta-final-export-2026-12-31.json`). Claude Code replaced the Bed 7 and module text with it and changed the calculator to match. Notes for the author:

- No grade or best answer changed.
- Formatting: the export was plain text. Claude Code converted it to the site's typography (en dashes in ranges, ×10⁹/L, subscripts) and restored the bold emphasis, placing it by hand on 14 phrases whose wording had changed. The `updated` dates are December 30 (the export is dated December 31).
- Clinical sign-off is still needed, as the reviewer recorded, from a cardiologist or cardiac surgeon, for Bed 7 Decision 3, module Section 4 and the calculator's esmolol text: low-dose esmolol with moderate aortic regurgitation and pulmonary edema is expert judgment, and guidance conflicts. The line asking for this confirmation is no longer shown to learners; the key point now tells them to decide with the surgeon, cardiac anesthesia and cardiology at the bedside.
- The reviewer restored three claims that the earlier citation check had removed because it couldn't reach the full text: the 2025 blood pressure guideline's Class 1, C-LD grade for its aortic target and "120 or below within 20 minutes", and its advice to avoid nitroprusside in acute cerebrovascular disease. It also restored ADvISED's 4.4% (5 cases; 95% CI 1.9–9.9%). It doesn't list these as unverified.
- The reviewer lists as still not verified: the exact wording of Table 8 in the 2026 stroke guideline and whether the July 2026 version changed it (the site paraphrases it); the ESC 2024 classes (cited as text only); the full ESVS 2026 guideline (further reading only); results from ESCORT, IMPROVE-AD, SUNDAY and EARNEST (the text says none were found); and 22 studies it read only as abstracts.
- Calculator changes went beyond text: the 15% reduction no longer goes below 120, a systolic of 90–120 shows "already at or below the target", and below 90 shows a low-pressure warning. The arm-difference text adds that 19% of emergency patients without dissection had a difference above 20 mmHg (Um et al., 2018).
