# ICU Bedside Practice

Interactive, case-based ICU practice for senior residents. Seven fictional patients and 51 decisions, with an explanation for every option, the bedside consequences of wrong choices, sources for each key point, and a debrief at the end of each case.

Also includes three learning modules, on fluids and access, heparin-induced thrombocytopenia and acute aortic dissection (short sections, each with check questions), a step-by-step blood gas interpreter, ventilator, shock, sodium/water/bicarbonate, HIT (4Ts score and anticoagulant dosing) and aortic dissection (ADD-RS, arm difference and infusion rates) calculators, and a FAST HUGS BID rounds checklist.

**Live site:** https://bdfsbrichards.github.io/icu-curriculum/

## Cases

The Focus column gives away each case's main teaching point. The site itself keeps it hidden until the end-of-case summary.

| Bed | Patient | Focus |
|-----|---------|-------|
| 1 | Flank pain, fever, and a penicillin allergy on the banner | Septic shock from an obstructed, infected kidney |
| 2 | Flu, falling oxygen, and a ventilator that keeps alarming | Ventilator troubleshooting in severe ARDS |
| 3 | Two days after surgery, breathing fast with a normal-looking glucose | Euglycemic DKA from an SGLT2 inhibitor |
| 4 | Cirrhosis and vomiting blood | Refractory variceal bleeding |
| 5 | Pneumonia, low pressure, and a 22-gauge in the hand | Fluids and access: a fast line, the right fluid, when to stop, bicarbonate, and maintenance fluid |
| 6 | A falling platelet count and a swollen leg, six days after a hip replacement | Heparin-induced thrombocytopenia: recognition, the 4Ts score and testing, a non-heparin anticoagulant, platelets, the oral switch, and future heparin |
| 7 | Tearing chest pain, then a facial droop | Type A aortic dissection presenting as a stroke: stopping thrombolysis, rate-then-pressure control with aortic regurgitation, the pressure target when the brain is underperfused, surgery after a stroke, tamponade, malperfusion and follow-up |

## Learning modules

| Module | Sections | Practice patient |
|--------|----------|------------------|
| Fluids and access | Vascular access, choosing a fluid, how much and when to stop, bicarbonate, maintenance fluid, severe hyponatremia, hypernatremia, albumin in cirrhosis | Bed 5 |
| Heparin-induced thrombocytopenia | The differential for a low ICU platelet count, timing and exposures, the 4Ts score (interactive), laboratory testing, choosing an anticoagulant, the oral switch and duration, platelets, refractory HIT and future heparin | Bed 6 |
| Acute aortic dissection | Classification, risk factors and presentation, diagnosis and the ADD-RS (interactive), the first hour (thrombolysis, rate and pressure, infusions), surgery for type A, tamponade, malperfusion and follow-up, type B dissection, and a second patient with type B | Bed 7 |

## Using it

Open the site in any modern browser, on desktop or phone. There's no login and nothing is stored; progress resets when the page is closed. Most decisions have one best answer, and keys A to D also choose it. Some are select-all-that-apply; those are scored by how many items you classify correctly.

## Clinical content

All patients are fictional. This is for education and practice only, not for decisions about real patients. Content reflects guidance current to December 2026, including the Surviving Sepsis Campaign 2026, the IDSA 2025 complicated UTI guideline, the ATS 2024 ARDS update, the 2024 hyperglycemic crises consensus, the ADA 2027 Standards of Care, Baveno VII and VIII, the ASH 2018 and British Society for Haematology 2024 guidelines on heparin-induced thrombocytopenia, the ACC/AHA 2022, ESC 2024 and EACTS/STS 2024 aortic guidelines, and the AHA/ASA 2026 acute ischemic stroke guideline. Before using it for teaching, have the cases reviewed by faculty at your institution, and follow local protocols.

## Editing

The whole site is one self-contained file, `index.html`, with no build step or dependencies. Case content lives in the `CASES` array near the top of the script, and learning modules in the `MODULES` array (each section has an HTML `body`, `checks` in the same option format as a single-best-answer step, a `key` point and `refs`; widgets and calculator links are written into a body as `{{flow}}`, `{{fourTs}}`, `{{addrs}}` or `{{calc:hypo}}`, and tables with the `tbl()` helper). When you change a case, update its `updated` date (YYYY-MM-DD) so the unit board shows when it was last revised. A step is single-best-answer by default (options with `v: 'best' | 'partial' | 'alt' | 'wrong'`). Add `multi: true` for select-all-that-apply (options with `ok: true | false`), `table: [column names]` to lay options out as rows (options with `cells`), or `figure: 'vent2'` to show a generated image from `FIGURES`. Edit, commit, and GitHub Pages updates within a minute or two.

## Reviews

Outside clinical reviews and the commits that applied them are logged in [`reviews/`](reviews/README.md).

## License

[CC BY-NC 4.0](LICENSE). You may share and adapt it with credit, for non-commercial use.
