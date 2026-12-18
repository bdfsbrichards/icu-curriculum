# ICU Bedside Practice

Interactive, case-based ICU practice for senior residents. Four fictional patients and 28 decisions, with an explanation for every option, the bedside consequences of wrong choices, sources for each key point, and a debrief at the end of each case.

Also includes a step-by-step blood gas interpreter, ventilator and shock calculators, and a FAST HUGS BID rounds checklist.

**Live site:** https://bdfsbrichards.github.io/icu-curriculum/

## Cases

| Bed | Patient | Focus |
|-----|---------|-------|
| 1 | Flank pain, fever, and a penicillin allergy on the banner | Septic shock from an obstructed, infected kidney |
| 2 | Influenza ARDS and a ventilator that keeps alarming | Ventilator troubleshooting in severe ARDS |
| 3 | Two days after surgery, breathing fast with a normal-looking glucose | Euglycemic DKA from an SGLT2 inhibitor |
| 4 | Cirrhosis, massive hematemesis, and banding that doesn't hold | Refractory variceal bleeding |

## Using it

Open the site in any modern browser, on desktop or phone. There's no login and nothing is stored; progress resets when the page is closed. Keys A to D also choose answers.

## Clinical content

All patients are fictional. This is for education and practice only, not for decisions about real patients. Content reflects guidance current to December 2026, including the Surviving Sepsis Campaign 2026, the IDSA 2025 complicated UTI guideline, the ATS 2024 ARDS update, the 2024 hyperglycemic crises consensus, and Baveno VII and VIII. Before using it for teaching, have the cases reviewed by faculty at your institution, and follow local protocols.

## Editing

The whole site is one self-contained file, `index.html`, with no build step or dependencies. Case content lives in the `CASES` array near the top of the script. When you change a case, update its `updated` date (YYYY-MM-DD) so the unit board shows when it was last revised. Edit, commit, and GitHub Pages updates within a minute or two.

## Reviews

Outside clinical reviews and the commits that applied them are logged in [`reviews/`](reviews/README.md).

## License

[CC BY-NC 4.0](LICENSE). You may share and adapt it with credit, for non-commercial use.
